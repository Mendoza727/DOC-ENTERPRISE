# 05 - Roles y Authorities en Spring Security

## Introducción

**Autorización** es el proceso de determinar si un usuario autenticado tiene permiso para realizar una acción o acceder a un recurso. Spring Security maneja la autorización mediante **Roles** y **Authorities** (permisos granulares).

---

## Roles vs Authorities

```mermaid
graph TD
    A[Autorización] --> B[Roles]
    A --> C[Authorities/Permissions]

    B --> B1["ROLE_ADMIN"]
    B --> B2["ROLE_USER"]
    B --> B3["ROLE_MODERADOR"]

    C --> C1["producto:leer"]
    C --> C2["producto:crear"]
    C --> C3["producto:eliminar"]
    C --> C4["usuario:gestionar"]
```

| Concepto | Descripción | Convención | Ejemplo |
|----------|-------------|-----------|---------|
| **Role** | Agrupación de permisos | Prefijo `ROLE_` | `ROLE_ADMIN`, `ROLE_USER` |
| **Authority** | Permiso individual granular | Sin prefijo obligatorio | `producto:crear`, `usuario:leer` |
| **GrantedAuthority** | Interfaz de Spring Security | Implementa ambos | `SimpleGrantedAuthority` |

> En Spring Security, internamente roles y authorities son lo mismo (`GrantedAuthority`). La diferencia es semántica. `hasRole("ADMIN")` busca `ROLE_ADMIN`.

---

## Modelo de Datos

```java
// Enum de roles
public enum Rol {
    ROLE_USER,
    ROLE_ADMIN,
    ROLE_MODERADOR
}

// Entidad Usuario con roles
@Entity
@Table(name = "usuarios")
public class Usuario implements UserDetails {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(unique = true, nullable = false)
    private String email;

    @Column(nullable = false)
    private String password;

    private String nombre;
    private boolean activo = true;

    // Roles como enum almacenados en tabla intermedia
    @ElementCollection(fetch = FetchType.EAGER)
    @CollectionTable(
        name = "usuario_roles",
        joinColumns = @JoinColumn(name = "usuario_id")
    )
    @Enumerated(EnumType.STRING)
    @Column(name = "rol")
    private Set<Rol> roles = new HashSet<>();

    // Implementación de UserDetails
    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return roles.stream()
            .map(rol -> new SimpleGrantedAuthority(rol.name()))
            .collect(Collectors.toSet());
    }

    @Override
    public String getUsername() { return email; }

    @Override
    public boolean isEnabled() { return activo; }

    @Override
    public boolean isAccountNonExpired() { return true; }

    @Override
    public boolean isAccountNonLocked() { return true; }

    @Override
    public boolean isCredentialsNonExpired() { return true; }

    // Getters y setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    public String getPassword() { return password; }
    public void setPassword(String password) { this.password = password; }
    public String getNombre() { return nombre; }
    public void setNombre(String nombre) { this.nombre = nombre; }
    public boolean isActivo() { return activo; }
    public void setActivo(boolean activo) { this.activo = activo; }
    public Set<Rol> getRoles() { return roles; }
    public void setRoles(Set<Rol> roles) { this.roles = roles; }
}
```

---

## Autorización a Nivel de URL (HttpSecurity)

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                // Endpoints públicos
                .requestMatchers("/api/v1/auth/**").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/v1/productos/**").permitAll()

                // hasRole("ADMIN") busca internamente ROLE_ADMIN
                .requestMatchers("/api/v1/admin/**").hasRole("ADMIN")

                // hasAuthority busca el string exacto
                .requestMatchers(HttpMethod.POST, "/api/v1/productos/**")
                    .hasAuthority("ROLE_ADMIN")

                // hasAnyRole - cualquiera de ellos (OR)
                .requestMatchers("/api/v1/moderacion/**")
                    .hasAnyRole("ADMIN", "MODERADOR")

                // hasAnyAuthority
                .requestMatchers(HttpMethod.DELETE, "/api/v1/productos/**")
                    .hasAnyAuthority("ROLE_ADMIN", "producto:eliminar")

                .anyRequest().authenticated()
            );

        return http.build();
    }
}
```

---

## Autorización a Nivel de Método (@PreAuthorize)

### Habilitar Method Security

```java
@Configuration
@EnableMethodSecurity(
    prePostEnabled = true,   // Habilita @PreAuthorize y @PostAuthorize
    securedEnabled = true,   // Habilita @Secured
    jsr250Enabled = true     // Habilita @RolesAllowed (Jakarta)
)
public class MethodSecurityConfig {
    // La configuración se hace con @Enable
}
```

### @PreAuthorize - Verificar ANTES de ejecutar

```java
@RestController
@RequestMapping("/api/v1/productos")
public class ProductoController {

    private final ProductoService productoService;

    public ProductoController(ProductoService productoService) {
        this.productoService = productoService;
    }

    // Solo ADMIN puede crear productos
    @PreAuthorize("hasRole('ADMIN')")
    @PostMapping
    public ResponseEntity<ProductoDTO> crear(
            @Valid @RequestBody ProductoRequestDTO request) {
        return ResponseEntity.status(HttpStatus.CREATED)
            .body(productoService.crear(request));
    }

    // ADMIN o MODERADOR pueden actualizar
    @PreAuthorize("hasAnyRole('ADMIN', 'MODERADOR')")
    @PutMapping("/{id}")
    public ResponseEntity<ProductoDTO> actualizar(
            @PathVariable Long id,
            @Valid @RequestBody ProductoRequestDTO request) {
        return ResponseEntity.ok(productoService.actualizar(id, request));
    }

    // Expresiones SpEL complejas
    // Solo el propio usuario puede ver sus pedidos, o un ADMIN
    @PreAuthorize("#userId == authentication.principal.id or hasRole('ADMIN')")
    @GetMapping("/usuarios/{userId}/pedidos")
    public ResponseEntity<List<PedidoDTO>> pedidosDeUsuario(
            @PathVariable Long userId) {
        return ResponseEntity.ok(pedidoService.listarPorUsuario(userId));
    }

    // Referenciar un bean de seguridad personalizado
    @PreAuthorize("@productoSecurity.esPropietario(#id, authentication.principal)")
    @PutMapping("/{id}/publicar")
    public ResponseEntity<ProductoDTO> publicar(@PathVariable Long id) {
        return ResponseEntity.ok(productoService.publicar(id));
    }
}
```

### @PostAuthorize - Verificar DESPUÉS de ejecutar

```java
@Service
public class UsuarioService {

    /**
     * @PostAuthorize se evalúa DESPUÉS de que el método retorna.
     * Útil para verificar permisos basados en el resultado.
     * returnObject se refiere al valor de retorno del método.
     */
    @PostAuthorize("returnObject.email == authentication.name or hasRole('ADMIN')")
    public UsuarioDTO buscarPorId(Long id) {
        return userRepository.findById(id)
            .map(this::toDTO)
            .orElseThrow(() -> new RecursoNoEncontradoException("Usuario no encontrado"));
    }
}
```

### @PreFilter y @PostFilter

```java
@Service
public class DocumentoService {

    // @PreFilter filtra la colección de ENTRADA
    @PreFilter("filterObject.propietarioId == authentication.principal.id or hasRole('ADMIN')")
    public List<DocumentoDTO> procesarDocumentos(List<DocumentoDTO> documentos) {
        return documentos.stream().map(this::procesar).toList();
    }

    // @PostFilter filtra la colección de SALIDA
    @PostFilter("filterObject.publico or filterObject.propietarioId == authentication.principal.id")
    public List<DocumentoDTO> listarDocumentos() {
        return documentoRepository.findAll().stream()
            .map(this::toDTO).toList();
    }
}
```

---

## Bean de Seguridad Personalizado

```java
/**
 * Bean que encapsula lógica de autorización compleja.
 * Se referencia en @PreAuthorize con @nombreDelBean.
 */
@Component("productoSecurity")
public class ProductoSecurityEvaluator {

    private final ProductoRepository productoRepository;

    public ProductoSecurityEvaluator(ProductoRepository productoRepository) {
        this.productoRepository = productoRepository;
    }

    /**
     * Verifica si el usuario autenticado es propietario del producto.
     * Uso: @PreAuthorize("@productoSecurity.esPropietario(#id, authentication.principal)")
     */
    public boolean esPropietario(Long productoId, UserDetails userDetails) {
        return productoRepository.findById(productoId)
            .map(p -> p.getCreadoPor().equals(userDetails.getUsername()))
            .orElse(false);
    }

    public boolean puedeModificar(Long productoId, UserDetails userDetails) {
        if (userDetails.getAuthorities().stream()
                .anyMatch(a -> a.getAuthority().equals("ROLE_ADMIN"))) {
            return true;
        }
        return esPropietario(productoId, userDetails);
    }
}
```

---

## Comparativa de Anotaciones

| Anotación | Expresiones SpEL | Roles | Authorities | Recomendación |
|-----------|-----------------|-------|-------------|---------------|
| `@PreAuthorize` | Sí | Sí | Sí | **Recomendada** - la más flexible |
| `@PostAuthorize` | Sí | Sí | Sí | Para verificar resultado |
| `@Secured` | No | Sí | Sí | Simple, sin SpEL |
| `@RolesAllowed` | No | Sí | No | Estándar Jakarta |

---

## Jerarquía de Roles

```java
@Configuration
public class RoleHierarchyConfig {

    @Bean
    public RoleHierarchy roleHierarchy() {
        return RoleHierarchyImpl.fromHierarchy("""
            ROLE_ADMIN > ROLE_MODERADOR
            ROLE_MODERADOR > ROLE_USER
            """);
    }

    @Bean
    public DefaultMethodSecurityExpressionHandler methodSecurityExpressionHandler(
            RoleHierarchy roleHierarchy) {
        DefaultMethodSecurityExpressionHandler handler =
            new DefaultMethodSecurityExpressionHandler();
        handler.setRoleHierarchy(roleHierarchy);
        return handler;
    }
}
```

```mermaid
graph BT
    A["ROLE_USER<br/>Permisos básicos"] --> B["ROLE_MODERADOR<br/>Hereda USER + extras"]
    B --> C["ROLE_ADMIN<br/>Hereda todo"]
```

> Con jerarquía, un `@PreAuthorize("hasRole('USER')")` permite acceso a MODERADOR y ADMIN automáticamente.

---

## Obtener el Usuario Autenticado

```java
@RestController
@RequestMapping("/api/v1/perfil")
public class PerfilController {

    // Opción 1: @AuthenticationPrincipal
    @GetMapping
    public ResponseEntity<UsuarioDTO> miPerfil(
            @AuthenticationPrincipal UserDetails userDetails) {
        return ResponseEntity.ok(
            usuarioService.buscarPorEmail(userDetails.getUsername()));
    }

    // Opción 2: SecurityContextHolder (en cualquier capa)
    @GetMapping("/info")
    public ResponseEntity<Map<String, Object>> info() {
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        return ResponseEntity.ok(Map.of(
            "username", auth.getName(),
            "authorities", auth.getAuthorities().stream()
                .map(Object::toString).toList()
        ));
    }

    // Opción 3: Authentication como parámetro
    @GetMapping("/completo")
    public ResponseEntity<?> perfilCompleto(Authentication authentication) {
        return ResponseEntity.ok(Map.of(
            "nombre", authentication.getName(),
            "autenticado", authentication.isAuthenticated(),
            "roles", authentication.getAuthorities()
        ));
    }
}
```

---

## FAQ - Preguntas Frecuentes

**¿`hasRole('ADMIN')` o `hasAuthority('ROLE_ADMIN')`?**
Son equivalentes. `hasRole('ADMIN')` agrega automáticamente el prefijo `ROLE_`. Usa `hasRole` por legibilidad.

**¿Autorización en Controller o Service?**
Ambas son válidas. En el **controller** para reglas basadas en URL. En el **service** para reglas de negocio.

**¿@PreAuthorize o HttpSecurity?**
`HttpSecurity` para reglas generales por URL. `@PreAuthorize` para reglas específicas por método con acceso a parámetros.

---

## Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Olvidar `@EnableMethodSecurity` | Sin esta anotación, `@PreAuthorize` no funciona |
| `hasRole('ROLE_ADMIN')` duplica el prefijo | Usar `hasRole('ADMIN')` o `hasAuthority('ROLE_ADMIN')` |
| No configurar jerarquía de roles | Sin jerarquía, ADMIN no hereda permisos de USER |
| Poner autorización solo en el controller | La capa de servicio también debe protegerse |
| No manejar AccessDeniedException | Configurar un AccessDeniedHandler para respuestas 403 |

---

## Ejercicios Prácticos

### Ejercicio 1
Implementa un sistema con tres roles (USER, MODERADOR, ADMIN) con jerarquía donde cada rol tiene permisos diferentes sobre productos.

### Ejercicio 2
Crea un bean de seguridad personalizado que verifique si un usuario es propietario de un recurso.

### Ejercicio 3
Implementa `@PostFilter` para que un endpoint solo devuelva los recursos del usuario autenticado (o todos si es ADMIN).

---

## Enlaces y Referencias

- [Spring Security - Authorization](https://docs.spring.io/spring-security/reference/servlet/authorization/index.html)
- [Spring Security - Method Security](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html)
- [Baeldung - Roles and Authorities](https://www.baeldung.com/spring-security-granted-authority-vs-role)
