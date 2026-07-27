# 08 - Seguridad Avanzada

## Introducción

Este documento cubre temas avanzados de Spring Security: gestión de sesiones, implementación de `UserDetailsService` personalizado, seguridad de headers HTTP, protección contra ataques comunes, auditoría y autenticación multi-factor.

---

## Custom UserDetailsService

`UserDetailsService` es la interfaz que Spring Security usa para cargar los datos del usuario durante la autenticación.

```mermaid
sequenceDiagram
    participant F as AuthFilter
    participant AM as AuthenticationManager
    participant AP as AuthenticationProvider
    participant UDS as UserDetailsService
    participant DB as Base de Datos
    participant PE as PasswordEncoder

    F->>AM: authenticate(username, password)
    AM->>AP: authenticate()
    AP->>UDS: loadUserByUsername(username)
    UDS->>DB: SELECT * FROM usuarios WHERE email = ?
    DB-->>UDS: Usuario entity
    UDS-->>AP: UserDetails
    AP->>PE: matches(password, hash)
    PE-->>AP: true/false
    AP-->>AM: Authentication (authenticated)
```

### Implementación Completa

```java
/**
 * Servicio personalizado para cargar usuarios desde la base de datos.
 * Spring Security lo usa internamente durante la autenticación.
 */
@Service
@Slf4j
public class CustomUserDetailsService implements UserDetailsService {

    private final UsuarioRepository usuarioRepository;

    public CustomUserDetailsService(UsuarioRepository usuarioRepository) {
        this.usuarioRepository = usuarioRepository;
    }

    /**
     * Carga un usuario por su username (en nuestro caso, email).
     * Spring Security invoca este método automáticamente durante la autenticación.
     *
     * @param username El email del usuario
     * @return UserDetails con los datos del usuario
     * @throws UsernameNotFoundException si el usuario no existe
     */
    @Override
    @Transactional(readOnly = true)
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        log.debug("Cargando usuario por email: {}", username);

        Usuario usuario = usuarioRepository.findByEmail(username)
            .orElseThrow(() -> {
                log.warn("Usuario no encontrado: {}", username);
                return new UsernameNotFoundException(
                    "Usuario no encontrado con email: " + username);
            });

        // Verificar que el usuario esté activo
        if (!usuario.isActivo()) {
            log.warn("Intento de login de usuario inactivo: {}", username);
            throw new DisabledException("La cuenta del usuario está deshabilitada");
        }

        // Verificar bloqueo por intentos fallidos
        if (usuario.isBloqueado()) {
            // Verificar si el tiempo de bloqueo ya pasó
            if (usuario.getFechaBloqueo() != null &&
                usuario.getFechaBloqueo().plusMinutes(30).isBefore(LocalDateTime.now())) {
                // Desbloquear automáticamente
                usuario.setBloqueado(false);
                usuario.setIntentosFallidos(0);
                usuario.setFechaBloqueo(null);
                usuarioRepository.save(usuario);
                log.info("Usuario desbloqueado automáticamente: {}", username);
            } else {
                log.warn("Intento de login de usuario bloqueado: {}", username);
                throw new LockedException("La cuenta está bloqueada. Intente en 30 minutos.");
            }
        }

        log.debug("Usuario cargado exitosamente: {} con roles: {}",
            username, usuario.getRoles());

        // Retornar el usuario (que implementa UserDetails)
        return usuario;
    }
}
```

### Entidad Usuario Completa

```java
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
    private String apellido;
    private boolean activo = true;
    private boolean bloqueado = false;

    @Column(name = "intentos_fallidos")
    private int intentosFallidos = 0;

    @Column(name = "fecha_bloqueo")
    private LocalDateTime fechaBloqueo;

    @Column(name = "ultimo_login")
    private LocalDateTime ultimoLogin;

    // Proveedor OAuth2 (null si es registro local)
    private String provider;
    private String providerId;

    @ElementCollection(fetch = FetchType.EAGER)
    @CollectionTable(name = "usuario_roles",
        joinColumns = @JoinColumn(name = "usuario_id"))
    @Enumerated(EnumType.STRING)
    @Column(name = "rol")
    private Set<Rol> roles = new HashSet<>();

    @Column(name = "creado_en", updatable = false)
    private LocalDateTime creadoEn;

    @PrePersist
    protected void onCreate() {
        this.creadoEn = LocalDateTime.now();
    }

    // --- Implementación de UserDetails ---

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return roles.stream()
            .map(rol -> new SimpleGrantedAuthority(rol.name()))
            .collect(Collectors.toSet());
    }

    @Override
    public String getUsername() { return email; }

    @Override
    public String getPassword() { return password; }

    @Override
    public boolean isEnabled() { return activo; }

    @Override
    public boolean isAccountNonExpired() { return true; }

    @Override
    public boolean isAccountNonLocked() { return !bloqueado; }

    @Override
    public boolean isCredentialsNonExpired() { return true; }

    // Getters y setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    public void setPassword(String password) { this.password = password; }
    public String getNombre() { return nombre; }
    public void setNombre(String nombre) { this.nombre = nombre; }
    public String getApellido() { return apellido; }
    public void setApellido(String apellido) { this.apellido = apellido; }
    public boolean isActivo() { return activo; }
    public void setActivo(boolean activo) { this.activo = activo; }
    public boolean isBloqueado() { return bloqueado; }
    public void setBloqueado(boolean bloqueado) { this.bloqueado = bloqueado; }
    public int getIntentosFallidos() { return intentosFallidos; }
    public void setIntentosFallidos(int intentos) { this.intentosFallidos = intentos; }
    public LocalDateTime getFechaBloqueo() { return fechaBloqueo; }
    public void setFechaBloqueo(LocalDateTime fecha) { this.fechaBloqueo = fecha; }
    public LocalDateTime getUltimoLogin() { return ultimoLogin; }
    public void setUltimoLogin(LocalDateTime login) { this.ultimoLogin = login; }
    public String getProvider() { return provider; }
    public void setProvider(String provider) { this.provider = provider; }
    public String getProviderId() { return providerId; }
    public void setProviderId(String providerId) { this.providerId = providerId; }
    public Set<Rol> getRoles() { return roles; }
    public void setRoles(Set<Rol> roles) { this.roles = roles; }
}
```

---

## Gestión de Sesiones

### Configuración de Sesiones

```java
@Configuration
@EnableWebSecurity
public class SessionSecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .sessionManagement(session -> session
                // Para APIs REST con JWT: STATELESS
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            );

        // Para aplicaciones web con sesiones:
        // http.sessionManagement(session -> session
        //     .sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED)
        //     .maximumSessions(1)
        //     .maxSessionsPreventsLogin(false)
        //     .expiredUrl("/login?expired=true")
        //     .sessionFixation(fix -> fix.migrateSession())
        //     .invalidSessionUrl("/login?invalid=true")
        // );

        return http.build();
    }

    // Necesario para controlar sesiones concurrentes
    @Bean
    public HttpSessionEventPublisher httpSessionEventPublisher() {
        return new HttpSessionEventPublisher();
    }
}
```

### Políticas de Sesión

| Política | Descripción | Uso |
|----------|-------------|-----|
| `STATELESS` | No crea ni usa sesiones HTTP | APIs REST con JWT |
| `IF_REQUIRED` | Crea sesión solo si es necesario (default) | Apps web |
| `NEVER` | No crea sesión, pero usa si existe | Híbrido |
| `ALWAYS` | Siempre crea sesión | Apps web tradicionales |

---

## Bloqueo de Cuenta por Intentos Fallidos

```java
/**
 * Listener que maneja los intentos de autenticación.
 * Implementa bloqueo automático después de N intentos fallidos
 * con desbloqueo temporal automático.
 */
@Component
@Slf4j
public class AuthenticationEventListener {

    private static final int MAX_INTENTOS = 5;
    private static final int MINUTOS_BLOQUEO = 30;

    private final UsuarioRepository usuarioRepository;

    public AuthenticationEventListener(UsuarioRepository usuarioRepository) {
        this.usuarioRepository = usuarioRepository;
    }

    /**
     * Login fallido: incrementar contador, bloquear si excede límite.
     */
    @EventListener
    @Transactional
    public void onAuthenticationFailure(AuthenticationFailureBadCredentialsEvent event) {
        String email = event.getAuthentication().getName();
        log.warn("Intento de login fallido para: {}", email);

        usuarioRepository.findByEmail(email).ifPresent(usuario -> {
            int intentos = usuario.getIntentosFallidos() + 1;
            usuario.setIntentosFallidos(intentos);

            if (intentos >= MAX_INTENTOS) {
                usuario.setBloqueado(true);
                usuario.setFechaBloqueo(LocalDateTime.now());
                log.warn("Usuario bloqueado por {} intentos fallidos: {}",
                    MAX_INTENTOS, email);
            }

            usuarioRepository.save(usuario);
        });
    }

    /**
     * Login exitoso: resetear contador y registrar último login.
     */
    @EventListener
    @Transactional
    public void onAuthenticationSuccess(AuthenticationSuccessEvent event) {
        String email = event.getAuthentication().getName();
        log.info("Login exitoso: {}", email);

        usuarioRepository.findByEmail(email).ifPresent(usuario -> {
            usuario.setIntentosFallidos(0);
            usuario.setUltimoLogin(LocalDateTime.now());

            if (usuario.isBloqueado()) {
                usuario.setBloqueado(false);
                usuario.setFechaBloqueo(null);
            }

            usuarioRepository.save(usuario);
        });
    }
}
```

---

## Security Headers

```java
@Configuration
@EnableWebSecurity
public class SecurityHeadersConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .headers(headers -> headers
                // Prevenir ataques XSS
                .xssProtection(xss -> xss
                    .headerValue(XXssProtectionHeaderWriter.HeaderValue.ENABLED_MODE_BLOCK))

                // Prevenir clickjacking
                .frameOptions(frame -> frame.deny())

                // Prevenir MIME type sniffing
                .contentTypeOptions(Customizer.withDefaults())

                // HSTS - forzar HTTPS
                .httpStrictTransportSecurity(hsts -> hsts
                    .maxAgeInSeconds(31536000)
                    .includeSubDomains(true)
                    .preload(true))

                // Content Security Policy
                .contentSecurityPolicy(csp -> csp
                    .policyDirectives(
                        "default-src 'self'; " +
                        "script-src 'self'; " +
                        "style-src 'self' 'unsafe-inline'; " +
                        "img-src 'self' data:; " +
                        "connect-src 'self' http://localhost:8080"))

                // Referrer Policy
                .referrerPolicy(ref -> ref
                    .policy(ReferrerPolicyHeaderWriter.ReferrerPolicy
                        .STRICT_ORIGIN_WHEN_CROSS_ORIGIN))

                // Permissions Policy
                .permissionsPolicy(perms -> perms
                    .policy("camera=(), microphone=(), geolocation=()"))
            );

        return http.build();
    }
}
```

### Tabla de Security Headers

| Header | Propósito | Valor Recomendado |
|--------|----------|-------------------|
| `X-Content-Type-Options` | Prevenir MIME sniffing | `nosniff` |
| `X-Frame-Options` | Prevenir clickjacking | `DENY` |
| `X-XSS-Protection` | Filtro XSS del navegador | `1; mode=block` |
| `Strict-Transport-Security` | Forzar HTTPS | `max-age=31536000; includeSubDomains` |
| `Content-Security-Policy` | Controlar fuentes de contenido | `default-src 'self'` |
| `Referrer-Policy` | Controlar info del Referer | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | Controlar APIs del navegador | `camera=(), microphone=()` |

---

## Auditoría con Spring Data JPA

```java
/**
 * Configuración de auditoría para rastrear quién crea y modifica entidades.
 */
@Configuration
@EnableJpaAuditing(auditorAwareRef = "auditorProvider")
public class AuditConfig {

    @Bean
    public AuditorAware<String> auditorProvider() {
        return () -> {
            Authentication auth = SecurityContextHolder.getContext().getAuthentication();
            if (auth == null || !auth.isAuthenticated() ||
                auth instanceof AnonymousAuthenticationToken) {
                return Optional.of("SYSTEM");
            }
            return Optional.of(auth.getName());
        };
    }
}

// Clase base para entidades auditadas
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class AuditableEntity {

    @CreatedBy
    @Column(name = "creado_por", updatable = false)
    private String creadoPor;

    @CreatedDate
    @Column(name = "creado_en", updatable = false)
    private LocalDateTime creadoEn;

    @LastModifiedBy
    @Column(name = "modificado_por")
    private String modificadoPor;

    @LastModifiedDate
    @Column(name = "modificado_en")
    private LocalDateTime modificadoEn;

    // Getters y setters
    public String getCreadoPor() { return creadoPor; }
    public LocalDateTime getCreadoEn() { return creadoEn; }
    public String getModificadoPor() { return modificadoPor; }
    public LocalDateTime getModificadoEn() { return modificadoEn; }
}

// Uso: las entidades heredan de AuditableEntity
@Entity
@Table(name = "productos")
public class Producto extends AuditableEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String nombre;
    private BigDecimal precio;
    // Los campos de auditoría se llenan automáticamente
}
```

---

## Logger de Eventos de Seguridad

```java
/**
 * Logger centralizado de todos los eventos de seguridad.
 */
@Component
@Slf4j
public class SecurityAuditLogger {

    @EventListener
    public void onAuthSuccess(AuthenticationSuccessEvent event) {
        log.info("AUDIT - LOGIN_EXITOSO - usuario: {}",
            event.getAuthentication().getName());
    }

    @EventListener
    public void onAuthFailure(AbstractAuthenticationFailureEvent event) {
        log.warn("AUDIT - LOGIN_FALLIDO - usuario: {} - causa: {}",
            event.getAuthentication().getName(),
            event.getException().getClass().getSimpleName());
    }

    @EventListener
    public void onAccessDenied(AuthorizationDeniedEvent event) {
        log.warn("AUDIT - ACCESO_DENEGADO - {}", event);
    }
}
```

---

## Custom AuthenticationProvider

```java
/**
 * AuthenticationProvider personalizado para lógica de autenticación
 * que va más allá del username/password estándar.
 */
@Component
public class CustomAuthenticationProvider implements AuthenticationProvider {

    private final CustomUserDetailsService userDetailsService;
    private final PasswordEncoder passwordEncoder;

    public CustomAuthenticationProvider(CustomUserDetailsService userDetailsService,
                                        PasswordEncoder passwordEncoder) {
        this.userDetailsService = userDetailsService;
        this.passwordEncoder = passwordEncoder;
    }

    @Override
    public Authentication authenticate(Authentication authentication)
            throws AuthenticationException {

        String username = authentication.getName();
        String password = authentication.getCredentials().toString();

        // Cargar usuario
        UserDetails userDetails = userDetailsService.loadUserByUsername(username);

        // Verificar contraseña
        if (!passwordEncoder.matches(password, userDetails.getPassword())) {
            throw new BadCredentialsException("Credenciales inválidas");
        }

        // Verificaciones adicionales
        if (userDetails instanceof Usuario usuario) {
            // Verificar si requiere 2FA
            if (usuario.isTwoFactorEnabled()) {
                // Lanzar excepción especial que el controller maneja
                // para pedir el código 2FA
                throw new TwoFactorRequiredException(
                    "Se requiere código de verificación");
            }
        }

        return new UsernamePasswordAuthenticationToken(
            userDetails, null, userDetails.getAuthorities());
    }

    @Override
    public boolean supports(Class<?> authentication) {
        return UsernamePasswordAuthenticationToken.class
            .isAssignableFrom(authentication);
    }
}
```

---

## Protección contra Ataques Comunes

| Ataque | Descripción | Mitigación en Spring Security |
|--------|-------------|------------------------------|
| **SQL Injection** | Inyectar SQL malicioso | JPA/Hibernate (queries parametrizadas) |
| **XSS** | Inyectar scripts maliciosos | Headers CSP, validación de entrada |
| **CSRF** | Peticiones forjadas cross-site | CSRF token (apps con sesiones) |
| **Brute Force** | Probar contraseñas masivamente | Bloqueo por intentos, rate limiting |
| **Session Fixation** | Fijar ID de sesión antes del login | `sessionFixation().migrateSession()` |
| **Clickjacking** | Incrustar sitio en iframe | `X-Frame-Options: DENY` |
| **MIME Sniffing** | Interpretar archivos como otro tipo | `X-Content-Type-Options: nosniff` |
| **Man in the Middle** | Interceptar tráfico HTTP | HSTS, HTTPS obligatorio |
| **Password Exposure** | Contraseñas en texto plano | BCrypt/Argon2 |

---

## Rate Limiting con Bucket4j

```java
@Component
@Order(1)
public class RateLimitFilter extends OncePerRequestFilter {

    private final Map<String, Bucket> bucketCache = new ConcurrentHashMap<>();

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                     HttpServletResponse response,
                                     FilterChain filterChain)
            throws ServletException, IOException {

        String clientIp = obtenerIpCliente(request);
        Bucket bucket = bucketCache.computeIfAbsent(clientIp, this::crearBucket);

        ConsumptionProbe probe = bucket.tryConsumeAndReturnRemaining(1);

        response.setHeader("X-Rate-Limit-Remaining",
            String.valueOf(probe.getRemainingTokens()));

        if (probe.isConsumed()) {
            filterChain.doFilter(request, response);
        } else {
            long waitSeconds = probe.getNanosToWaitForRefill() / 1_000_000_000;
            response.setHeader("Retry-After", String.valueOf(waitSeconds));
            response.setStatus(HttpStatus.TOO_MANY_REQUESTS.value());
            response.setContentType(MediaType.APPLICATION_JSON_VALUE);
            response.getWriter().write("""
                {
                    "status": 429,
                    "error": "Too Many Requests",
                    "mensaje": "Has excedido el límite. Intenta en %d segundos."
                }
                """.formatted(waitSeconds));
        }
    }

    private Bucket crearBucket(String ip) {
        return Bucket.builder()
            .addLimit(Bandwidth.classic(100,
                Refill.intervally(100, Duration.ofMinutes(1))))
            .addLimit(Bandwidth.classic(10,
                Refill.intervally(10, Duration.ofSeconds(1))))
            .build();
    }

    private String obtenerIpCliente(HttpServletRequest request) {
        String xff = request.getHeader("X-Forwarded-For");
        if (xff != null && !xff.isBlank()) {
            return xff.split(",")[0].trim();
        }
        return request.getRemoteAddr();
    }
}
```

---

## Resumen de Componentes de Seguridad Avanzada

```mermaid
graph TB
    subgraph "Capa de Seguridad"
        A[SecurityFilterChain] --> B[RateLimitFilter]
        B --> C[JwtAuthenticationFilter]
        C --> D[AuthorizationFilter]
    end

    subgraph "Autenticación"
        E[AuthenticationManager] --> F[CustomAuthProvider]
        F --> G[CustomUserDetailsService]
        G --> H[(BD - Usuarios)]
    end

    subgraph "Eventos"
        I[LoginExitoso] --> J[ResetIntentos]
        K[LoginFallido] --> L[IncrementarIntentos]
        L --> M{>=5 intentos?}
        M -->|Sí| N[Bloquear 30 min]
    end

    subgraph "Auditoría"
        O[AuditorAware] --> P[Campos automáticos]
        Q[SecurityAuditLogger] --> R[Logs estructurados]
    end
```

---

## FAQ - Preguntas Frecuentes

**¿UserDetailsService o AuthenticationProvider?**
`UserDetailsService` es suficiente para la mayoría de los casos (cargar usuario de BD y dejar que Spring verifique la contraseña). `AuthenticationProvider` es para lógica de autenticación personalizada (2FA, LDAP, verificaciones adicionales).

**¿Cómo manejar múltiples fuentes de autenticación?**
Puedes registrar múltiples `AuthenticationProvider`. Spring Security los prueba en orden hasta que uno autentique exitosamente.

**¿Cómo implementar "Recuérdame" (Remember Me)?**
Spring Security tiene soporte nativo con `.rememberMe()` en HttpSecurity. Genera un token persistente almacenado en cookie.

---

## Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| No personalizar UserDetailsService | Siempre implementar uno para cargar usuarios de tu BD |
| No bloquear después de intentos fallidos | Implementar bloqueo con contador y desbloqueo temporal |
| No configurar security headers | CSP, HSTS, X-Frame-Options son esenciales |
| No auditar eventos de seguridad | Registrar logins, logouts y accesos denegados |
| Usar STATEFUL con JWT | Si usas JWT, las sesiones deben ser STATELESS |
| No proteger contra Session Fixation | Usar migrateSession() para apps con sesiones |

---

## Ejercicios Prácticos

### Ejercicio 1
Implementa un `UserDetailsService` completo que cargue usuarios de PostgreSQL, incluyendo verificación de cuenta activa, no bloqueada y contraseña no expirada.

### Ejercicio 2
Implementa bloqueo automático después de 5 intentos fallidos con desbloqueo automático después de 30 minutos usando eventos de Spring.

### Ejercicio 3
Configura auditoría con `AuditorAware` para registrar quién crea y modifica cada entidad. Agrega un logger de eventos de seguridad completo.

---

## Enlaces y Referencias

- [Spring Security - UserDetailsService](https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/user-details-service.html)
- [Spring Security - Session Management](https://docs.spring.io/spring-security/reference/servlet/authentication/session-management.html)
- [Spring Security - Security Headers](https://docs.spring.io/spring-security/reference/servlet/exploits/headers.html)
- [OWASP - Security Headers](https://owasp.org/www-project-secure-headers/)
- [Spring Data - Auditing](https://docs.spring.io/spring-data/jpa/reference/auditing.html)

---

> **Fin del módulo 14 - Seguridad.** Siguiente: [15 - Persistencia](../15-persistencia/README.md)
