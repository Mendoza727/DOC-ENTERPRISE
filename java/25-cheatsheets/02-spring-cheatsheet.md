# Spring Boot 3.x Cheatsheet

## Anotaciones Principales

### Componentes

| Anotacion | Descripcion | Capa |
|-----------|-------------|------|
| `@SpringBootApplication` | Combina @Configuration + @EnableAutoConfiguration + @ComponentScan | Main |
| `@Component` | Bean generico | Cualquiera |
| `@Service` | Bean de logica de negocio | Servicio |
| `@Repository` | Bean de acceso a datos (traduce excepciones SQL) | Persistencia |
| `@Controller` | Bean MVC que retorna vistas | Presentacion |
| `@RestController` | @Controller + @ResponseBody (retorna JSON) | Presentacion |
| `@Configuration` | Clase de configuracion (define @Beans) | Config |

### REST

```java
// Anotaciones de mapping HTTP
@GetMapping("/api/productos")         // GET
@PostMapping("/api/productos")        // POST
@PutMapping("/api/productos/{id}")    // PUT
@PatchMapping("/api/productos/{id}")  // PATCH
@DeleteMapping("/api/productos/{id}") // DELETE

// Parametros
@PathVariable Long id                 // /api/productos/42
@RequestParam String nombre           // /api/productos?nombre=Java
@RequestParam(defaultValue = "0") int pagina
@RequestBody ProductoDTO dto          // Body JSON
@RequestHeader("Authorization") String auth  // Header
```

### Inyeccion de Dependencias

```java
// Recomendado: por constructor (automatico si hay un solo constructor)
@Service
public class PedidoService {
    private final PedidoRepository repository;
    private final EmailService emailService;

    // Spring inyecta automaticamente
    public PedidoService(PedidoRepository repository, EmailService emailService) {
        this.repository = repository;
        this.emailService = emailService;
    }
}

// Otras formas (menos recomendadas)
@Autowired private PedidoRepository repository;  // Campo (no testeable)
@Autowired public void setRepo(PedidoRepository r) { this.repo = r; } // Setter
```

### Validacion (Jakarta Validation)

```java
public record CrearProductoRequest(
    @NotBlank(message = "Nombre obligatorio")
    @Size(min = 2, max = 100)
    String nombre,

    @NotNull
    @DecimalMin("0.01")
    BigDecimal precio,

    @Email
    String emailContacto,

    @Pattern(regexp = "^[A-Z]{2,5}$", message = "Codigo invalido")
    String codigo,

    @Past
    LocalDate fechaLanzamiento,

    @Valid  // Validar objeto anidado
    DireccionDTO direccion
) {}

// En el controller
@PostMapping
public ResponseEntity<?> crear(@Valid @RequestBody CrearProductoRequest req) { }
```

## Spring Data JPA

### Repositorios

```java
// CRUD basico automatico
public interface ProductoRepository extends JpaRepository<Producto, Long> {

    // Query methods (generados automaticamente por el nombre)
    List<Producto> findByNombre(String nombre);
    List<Producto> findByPrecioBetween(BigDecimal min, BigDecimal max);
    List<Producto> findByNombreContainingIgnoreCase(String nombre);
    Optional<Producto> findByCodigoAndActivoTrue(String codigo);
    List<Producto> findByCategoriaOrderByPrecioDesc(String categoria);
    boolean existsByEmail(String email);
    long countByActivoTrue();
    void deleteByActivoFalse();

    // Paginacion
    Page<Producto> findByCategoria(String categoria, Pageable pageable);

    // JPQL custom
    @Query("SELECT p FROM Producto p WHERE p.precio > :precio AND p.activo = true")
    List<Producto> findCaros(@Param("precio") BigDecimal precio);

    // Native query
    @Query(value = "SELECT * FROM productos WHERE LOWER(nombre) LIKE %:term%", nativeQuery = true)
    List<Producto> buscar(@Param("term") String term);

    // Proyeccion
    @Query("SELECT new com.example.dto.ProductoResumen(p.id, p.nombre, p.precio) FROM Producto p")
    List<ProductoResumen> findAllResumen();

    // Modificacion
    @Modifying
    @Query("UPDATE Producto p SET p.activo = false WHERE p.id = :id")
    int desactivar(@Param("id") Long id);
}
```

### Keywords para Query Methods

| Keyword | Ejemplo | JPQL Generado |
|---------|---------|---------------|
| `findBy` | `findByNombre(String)` | `WHERE nombre = ?` |
| `findByAnd` | `findByNombreAndActivo(String, boolean)` | `WHERE nombre = ? AND activo = ?` |
| `findByOr` | `findByNombreOrCodigo(String, String)` | `WHERE nombre = ? OR codigo = ?` |
| `Between` | `findByPrecioBetween(BigDecimal, BigDecimal)` | `WHERE precio BETWEEN ? AND ?` |
| `LessThan` | `findByPrecioLessThan(BigDecimal)` | `WHERE precio < ?` |
| `GreaterThan` | `findByPrecioGreaterThan(BigDecimal)` | `WHERE precio > ?` |
| `Like` | `findByNombreLike(String)` | `WHERE nombre LIKE ?` |
| `Containing` | `findByNombreContaining(String)` | `WHERE nombre LIKE %?%` |
| `In` | `findByCategoriaIn(List<String>)` | `WHERE categoria IN (?)` |
| `OrderBy` | `findByCategoriaOrderByPrecioDesc(String)` | `ORDER BY precio DESC` |
| `IsNull` | `findByEmailIsNull()` | `WHERE email IS NULL` |
| `Top/First` | `findTop5ByOrderByPrecioDesc()` | `LIMIT 5` |

### Entidad JPA

```java
@Entity
@Table(name = "productos", indexes = {
    @Index(name = "idx_nombre", columnList = "nombre"),
    @Index(name = "idx_categoria", columnList = "categoria_id")
})
public class Producto {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 100)
    private String nombre;

    @Column(precision = 10, scale = 2)
    private BigDecimal precio;

    @Enumerated(EnumType.STRING)
    private Categoria categoria;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "proveedor_id")
    private Proveedor proveedor;

    @OneToMany(mappedBy = "producto", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Review> reviews = new ArrayList<>();

    @CreatedDate
    private LocalDateTime fechaCreacion;

    @LastModifiedDate
    private LocalDateTime fechaModificacion;

    @Version  // Optimistic locking
    private Long version;
}
```

## Spring Security (6.x)

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())  // Deshabilitar CSRF para APIs REST
            .sessionManagement(session ->
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .requestMatchers("/actuator/health").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/productos/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
            .build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

## Configuracion (application.yml)

```yaml
# Perfiles
spring:
  profiles:
    active: dev

  # Datasource
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:5432/mydb
    username: ${DB_USER:admin}
    password: ${DB_PASS:secret}
    hikari:
      maximum-pool-size: 10
      minimum-idle: 5

  # JPA
  jpa:
    hibernate:
      ddl-auto: validate    # none | validate | update | create-drop
    open-in-view: false      # Deshabilitar OSIV (buena practica)
    properties:
      hibernate:
        format_sql: true
        jdbc.batch_size: 25

  # Jackson
  jackson:
    default-property-inclusion: non_null
    serialization:
      write-dates-as-timestamps: false

# Server
server:
  port: 8080
  servlet:
    context-path: /api

# Logging
logging:
  level:
    root: INFO
    com.example: DEBUG
    org.hibernate.SQL: DEBUG

# Actuator
management:
  endpoints:
    web:
      exposure:
        include: health,metrics,prometheus
```

## Manejo de Errores Global

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    record ErrorResponse(String codigo, String mensaje, LocalDateTime timestamp) {}

    @ExceptionHandler(NotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ErrorResponse handleNotFound(NotFoundException e) {
        return new ErrorResponse("NOT_FOUND", e.getMessage(), LocalDateTime.now());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ErrorResponse handleValidation(MethodArgumentNotValidException e) {
        String errores = e.getBindingResult().getFieldErrors().stream()
            .map(f -> f.getField() + ": " + f.getDefaultMessage())
            .collect(Collectors.joining(", "));
        return new ErrorResponse("VALIDATION", errores, LocalDateTime.now());
    }

    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public ErrorResponse handleGeneral(Exception e) {
        return new ErrorResponse("INTERNAL_ERROR", "Error interno", LocalDateTime.now());
    }
}
```

## Transacciones

```java
@Service
public class PedidoService {

    @Transactional                         // Read-write, rollback en RuntimeException
    public Pedido crear(CrearPedidoDTO dto) { }

    @Transactional(readOnly = true)        // Solo lectura (optimiza Hibernate)
    public List<Pedido> listar() { }

    @Transactional(propagation = Propagation.REQUIRES_NEW)  // Nueva transaccion
    public void auditarAccion(String accion) { }

    @Transactional(rollbackFor = Exception.class)  // Rollback en checked exceptions
    public void importar() throws Exception { }
}
```

## Testing

```java
// Unit test (sin Spring)
@ExtendWith(MockitoExtension.class)
class PedidoServiceTest {
    @Mock PedidoRepository repository;
    @InjectMocks PedidoService service;

    @Test
    void debeCrearPedido() {
        when(repository.save(any())).thenReturn(pedido);
        var result = service.crear(dto);
        assertNotNull(result);
        verify(repository).save(any());
    }
}

// Integration test
@SpringBootTest
@AutoConfigureMockMvc
class PedidoControllerTest {
    @Autowired MockMvc mockMvc;

    @Test
    void debeRetornar200() throws Exception {
        mockMvc.perform(get("/api/pedidos"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$").isArray());
    }
}

// Test de repositorio
@DataJpaTest
class ProductoRepositoryTest {
    @Autowired ProductoRepository repository;
    @Autowired TestEntityManager em;

    @Test
    void debeBuscarPorNombre() {
        em.persist(new Producto("Java", BigDecimal.TEN));
        var resultado = repository.findByNombre("Java");
        assertFalse(resultado.isEmpty());
    }
}
```

## Anotaciones de Spring Comunes

| Anotacion | Uso |
|-----------|-----|
| `@Value("${app.name}")` | Inyectar propiedad |
| `@ConfigurationProperties(prefix = "app")` | Clase de configuracion |
| `@Profile("dev")` | Activar solo en perfil especifico |
| `@Scheduled(fixedRate = 5000)` | Tarea programada (cada 5s) |
| `@Async` | Ejecutar en thread separado |
| `@Cacheable("cache")` | Cachear resultado |
| `@CacheEvict("cache")` | Invalidar cache |
| `@EventListener` | Escuchar eventos |
| `@Conditional*` | Creacion condicional de beans |
| `@Order(1)` | Orden de ejecucion |

---

> **Referencia**: [Spring Boot 3.x Docs](https://docs.spring.io/spring-boot/docs/current/reference/html/)
