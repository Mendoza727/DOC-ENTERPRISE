# 02 — Beans y Componentes en Spring

> **Spring Framework 6.x · Java 21**
> Anotaciones de estereotipo, `@Bean`, `@Configuration` y component scanning.

---

## Tabla de Contenidos

1. [¿Qué es un Bean?](#1-qué-es-un-bean)
2. [@Component](#2-component)
3. [Estereotipos especializados](#3-estereotipos-especializados)
4. [@Bean y @Configuration](#4-bean-y-configuration)
5. [Component Scanning](#5-component-scanning)
6. [@Bean vs @Component](#6-bean-vs-component)
7. [Beans condicionales](#7-beans-condicionales)
8. [Buenas prácticas empresariales](#8-buenas-prácticas-empresariales)
9. [Errores comunes en entrevistas](#9-errores-comunes-en-entrevistas)
10. [Ejercicios](#10-ejercicios)
11. [FAQ](#11-faq)

---

## 1. ¿Qué es un Bean?

Un **bean** es un objeto gestionado por el contenedor IoC de Spring. Spring se encarga de:

- **Crearlo** (instanciación)
- **Configurarlo** (inyección de dependencias)
- **Gestionarlo** (ciclo de vida completo)
- **Destruirlo** (liberación de recursos)

```mermaid
graph LR
    subgraph "Contenedor Spring"
        A["Definición del Bean<br/>(Clase + Anotación)"] --> B["Instanciación"]
        B --> C["Inyección de Dependencias"]
        C --> D["Inicialización<br/>(@PostConstruct)"]
        D --> E["Bean Listo para Usar"]
        E --> F["Destrucción<br/>(@PreDestroy)"]
    end
```

### Formas de definir un bean

| Método | Anotación | Uso |
|--------|-----------|-----|
| **Anotación de estereotipo** | `@Component`, `@Service`, `@Repository`, `@Controller` | Clases propias del proyecto |
| **Método @Bean** | `@Bean` en clase `@Configuration` | Clases de terceros o configuración compleja |
| **XML** | `<bean>` en XML | Legacy — no usar en proyectos nuevos |

---

## 2. @Component

`@Component` es la anotación genérica que marca una clase como bean de Spring.

```java
// Bean genérico — Spring lo detecta automáticamente
@Component
public class GeneradorCodigoBarras {

    private static final String PREFIJO_EMPRESA = "EMP";
    private final AtomicLong secuencia = new AtomicLong(0);

    /**
     * Genera un código de barras único para productos.
     * Formato: EMP-{timestamp}-{secuencia}
     */
    public String generar() {
        long seq = secuencia.incrementAndGet();
        long timestamp = Instant.now().toEpochMilli();
        return "%s-%d-%06d".formatted(PREFIJO_EMPRESA, timestamp, seq);
    }

    /**
     * Valida que un código de barras tenga el formato correcto.
     */
    public boolean esValido(String codigo) {
        return codigo != null
                && codigo.startsWith(PREFIJO_EMPRESA + "-")
                && codigo.split("-").length == 3;
    }
}
```

### Nombre del bean

Por defecto, el nombre del bean es el nombre de la clase en **lowerCamelCase**:

```java
@Component // nombre: "generadorCodigoBarras"
public class GeneradorCodigoBarras { }

@Component("miGenerador") // nombre personalizado: "miGenerador"
public class GeneradorCodigoBarras { }
```

---

## 3. Estereotipos Especializados

Las anotaciones de estereotipo son especializaciones de `@Component` que indican el **rol** de la clase en la arquitectura.

```mermaid
graph TB
    Component["@Component<br/>(genérico)"]
    Component --> Service["@Service<br/>(lógica de negocio)"]
    Component --> Repository["@Repository<br/>(acceso a datos)"]
    Component --> Controller["@Controller<br/>(web MVC)"]
    Controller --> RestController["@RestController<br/>(REST API)"]
    Component --> Configuration["@Configuration<br/>(configuración)"]

    style Component fill:#9C27B0,color:#fff
    style Service fill:#4CAF50,color:#fff
    style Repository fill:#FF9800,color:#fff
    style Controller fill:#2196F3,color:#fff
    style RestController fill:#00BCD4,color:#fff
    style Configuration fill:#F44336,color:#fff
```

### @Service — Capa de Negocio

```java
/**
 * Servicio de gestión de empleados.
 * Contiene la lógica de negocio pura, sin dependencias de infraestructura.
 */
@Service
public class EmpleadoService {

    private final EmpleadoRepository empleadoRepository;
    private final DepartamentoRepository departamentoRepository;
    private final NominaCalculador nominaCalculador;

    public EmpleadoService(
            EmpleadoRepository empleadoRepository,
            DepartamentoRepository departamentoRepository,
            NominaCalculador nominaCalculador) {
        this.empleadoRepository = empleadoRepository;
        this.departamentoRepository = departamentoRepository;
        this.nominaCalculador = nominaCalculador;
    }

    /**
     * Registra un nuevo empleado en el sistema.
     * Valida que el departamento exista y calcula el salario neto.
     */
    @Transactional
    public EmpleadoResponse registrar(EmpleadoRequest request) {
        // Verificar que el departamento existe
        Departamento depto = departamentoRepository.findById(request.departamentoId())
                .orElseThrow(() -> new DepartamentoNoEncontradoException(request.departamentoId()));

        // Crear entidad
        Empleado empleado = Empleado.builder()
                .nombre(request.nombre())
                .email(request.email())
                .departamento(depto)
                .fechaIngreso(LocalDate.now())
                .salarioBruto(request.salarioBruto())
                .build();

        // Calcular nómina
        BigDecimal salarioNeto = nominaCalculador.calcularNeto(
                empleado.getSalarioBruto(),
                depto.getPais()
        );
        empleado.setSalarioNeto(salarioNeto);

        // Persistir
        Empleado guardado = empleadoRepository.save(empleado);

        return EmpleadoResponse.from(guardado);
    }

    /**
     * Busca empleados por departamento con paginación.
     */
    @Transactional(readOnly = true)
    public Page<EmpleadoResponse> buscarPorDepartamento(Long deptoId, Pageable pageable) {
        return empleadoRepository.findByDepartamentoId(deptoId, pageable)
                .map(EmpleadoResponse::from);
    }
}
```

### @Repository — Capa de Acceso a Datos

```java
/**
 * Repositorio de productos con acceso a base de datos.
 * @Repository habilita la traducción automática de excepciones
 * de persistencia a excepciones de Spring (DataAccessException).
 */
@Repository
public class JpaProductoRepository implements ProductoRepository {

    private final EntityManager entityManager;

    public JpaProductoRepository(EntityManager entityManager) {
        this.entityManager = entityManager;
    }

    @Override
    public Optional<Producto> findById(Long id) {
        Producto producto = entityManager.find(Producto.class, id);
        return Optional.ofNullable(producto);
    }

    @Override
    public List<Producto> findByCategoria(String categoria) {
        // JPQL — consulta tipada
        return entityManager.createQuery(
                "SELECT p FROM Producto p WHERE p.categoria = :cat ORDER BY p.nombre",
                Producto.class)
                .setParameter("cat", categoria)
                .getResultList();
    }

    @Override
    public List<Producto> findByPrecioEntre(BigDecimal min, BigDecimal max) {
        return entityManager.createQuery(
                "SELECT p FROM Producto p WHERE p.precio BETWEEN :min AND :max",
                Producto.class)
                .setParameter("min", min)
                .setParameter("max", max)
                .getResultList();
    }

    @Override
    @Transactional
    public Producto save(Producto producto) {
        if (producto.getId() == null) {
            entityManager.persist(producto);
            return producto;
        }
        return entityManager.merge(producto);
    }
}
```

**Nota sobre @Repository:** La traducción de excepciones convierte, por ejemplo, `SQLIntegrityConstraintViolationException` a `DataIntegrityViolationException` de Spring. Esto permite manejar errores de forma independiente del proveedor de base de datos.

### @Controller — Capa Web (MVC con vistas)

```java
/**
 * Controlador MVC — devuelve nombres de vistas (Thymeleaf, JSP, etc.)
 */
@Controller
@RequestMapping("/empleados")
public class EmpleadoController {

    private final EmpleadoService empleadoService;

    public EmpleadoController(EmpleadoService empleadoService) {
        this.empleadoService = empleadoService;
    }

    @GetMapping
    public String listar(Model model, Pageable pageable) {
        Page<EmpleadoResponse> empleados = empleadoService.buscarTodos(pageable);
        model.addAttribute("empleados", empleados);
        return "empleados/lista"; // Nombre de la vista Thymeleaf
    }

    @GetMapping("/{id}")
    public String detalle(@PathVariable Long id, Model model) {
        EmpleadoResponse empleado = empleadoService.buscarPorId(id);
        model.addAttribute("empleado", empleado);
        return "empleados/detalle";
    }
}
```

### @RestController — API REST (JSON)

```java
/**
 * Controlador REST — devuelve objetos que se serializan a JSON/XML.
 * @RestController = @Controller + @ResponseBody
 */
@RestController
@RequestMapping("/api/v1/empleados")
public class EmpleadoRestController {

    private final EmpleadoService empleadoService;

    public EmpleadoRestController(EmpleadoService empleadoService) {
        this.empleadoService = empleadoService;
    }

    @GetMapping
    public Page<EmpleadoResponse> listar(Pageable pageable) {
        // El objeto se serializa automáticamente a JSON
        return empleadoService.buscarTodos(pageable);
    }

    @GetMapping("/{id}")
    public EmpleadoResponse buscarPorId(@PathVariable Long id) {
        return empleadoService.buscarPorId(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public EmpleadoResponse crear(@Valid @RequestBody EmpleadoRequest request) {
        return empleadoService.registrar(request);
    }

    @PutMapping("/{id}")
    public EmpleadoResponse actualizar(
            @PathVariable Long id,
            @Valid @RequestBody EmpleadoRequest request) {
        return empleadoService.actualizar(id, request);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void eliminar(@PathVariable Long id) {
        empleadoService.eliminar(id);
    }
}
```

### Tabla comparativa de estereotipos

| Anotación | Capa | Función especial |
|-----------|------|-----------------|
| `@Component` | Cualquiera | Ninguna — bean genérico |
| `@Service` | Negocio | Semántica — indica lógica de negocio |
| `@Repository` | Datos | Traducción de excepciones de persistencia |
| `@Controller` | Web | Habilita mapeo de vistas MVC |
| `@RestController` | Web/API | `@Controller` + `@ResponseBody` automático |
| `@Configuration` | Config | Permite definir `@Bean` methods; se procesa con CGLIB |

---

## 4. @Bean y @Configuration

`@Bean` se usa para definir beans dentro de una clase `@Configuration`, ideal para clases de terceros o configuración compleja.

```java
/**
 * Configuración central de la aplicación.
 * @Configuration indica que la clase contiene métodos @Bean.
 * Spring crea un proxy CGLIB para garantizar que los beans sean singleton.
 */
@Configuration
public class AppConfig {

    /**
     * Configura el ObjectMapper de Jackson para la serialización JSON.
     * No podemos anotar ObjectMapper con @Component porque es de Jackson.
     */
    @Bean
    public ObjectMapper objectMapper() {
        return JsonMapper.builder()
                .addModule(new JavaTimeModule())
                .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS)
                .enable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES)
                .serializationInclusion(JsonInclude.Include.NON_NULL)
                .build();
    }

    /**
     * Pool de conexiones HikariCP.
     * Configuración empresarial con parámetros de producción.
     */
    @Bean
    public HikariDataSource dataSource(
            @Value("${db.url}") String url,
            @Value("${db.username}") String username,
            @Value("${db.password}") String password) {

        HikariConfig config = new HikariConfig();
        config.setJdbcUrl(url);
        config.setUsername(username);
        config.setPassword(password);
        config.setMaximumPoolSize(20);
        config.setMinimumIdle(5);
        config.setIdleTimeout(300_000);       // 5 minutos
        config.setConnectionTimeout(20_000);  // 20 segundos
        config.setMaxLifetime(1_800_000);     // 30 minutos
        config.setPoolName("HikariPool-Principal");

        return new HikariDataSource(config);
    }

    /**
     * RestTemplate preconfigurado para llamadas HTTP internas.
     */
    @Bean
    public RestTemplate restTemplate(RestTemplateBuilder builder) {
        return builder
                .setConnectTimeout(Duration.ofSeconds(5))
                .setReadTimeout(Duration.ofSeconds(10))
                .build();
    }

    /**
     * Password encoder para seguridad.
     */
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12);
    }
}
```

### @Configuration con proxyBeanMethods

```java
// Con proxy (por defecto) — los métodos @Bean se interceptan
// para garantizar singleton
@Configuration(proxyBeanMethods = true) // valor por defecto
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/public/**").permitAll()
                        .requestMatchers("/api/admin/**").hasRole("ADMIN")
                        .anyRequest().authenticated()
                )
                .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
                .sessionManagement(session ->
                        session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .build();
    }
}

// Sin proxy (modo ligero) — más rápido pero sin garantía de singleton
// entre llamadas a métodos @Bean
@Configuration(proxyBeanMethods = false)
public class UtilConfig {

    @Bean
    public Clock clock() {
        return Clock.systemUTC();
    }
}
```

---

## 5. Component Scanning

Spring escanea el classpath buscando clases anotadas con estereotipos. El escaneo parte de un paquete base.

```java
// Spring Boot — escaneo automático desde el paquete de la clase principal
@SpringBootApplication // Incluye @ComponentScan implícitamente
public class AplicacionEmpresarial {
    public static void main(String[] args) {
        SpringApplication.run(AplicacionEmpresarial.class, args);
    }
}

// Personalizar el escaneo
@SpringBootApplication
@ComponentScan(basePackages = {
    "com.empresa.core",
    "com.empresa.modulos",
    "com.empresa.infraestructura"
})
public class AplicacionEmpresarial { }

// Excluir componentes específicos del escaneo
@ComponentScan(
    basePackages = "com.empresa",
    excludeFilters = {
        @ComponentScan.Filter(type = FilterType.ASSIGNABLE_TYPE, classes = LegacyService.class),
        @ComponentScan.Filter(type = FilterType.REGEX, pattern = ".*Test.*")
    }
)
public class AppConfig { }
```

### Estructura de paquetes recomendada

```
com.empresa.aplicacion/
├── AplicacionMain.java              ← @SpringBootApplication aquí
├── config/
│   ├── AppConfig.java               ← @Configuration
│   ├── SecurityConfig.java
│   └── CacheConfig.java
├── empleado/
│   ├── EmpleadoController.java      ← @RestController
│   ├── EmpleadoService.java         ← @Service
│   ├── EmpleadoRepository.java      ← @Repository (o interface JPA)
│   ├── Empleado.java                ← Entidad JPA
│   ├── EmpleadoRequest.java         ← DTO (record)
│   └── EmpleadoResponse.java        ← DTO (record)
├── departamento/
│   ├── DepartamentoController.java
│   ├── DepartamentoService.java
│   └── ...
└── common/
    ├── exception/
    │   └── GlobalExceptionHandler.java
    └── util/
        └── GeneradorCodigoBarras.java ← @Component
```

---

## 6. @Bean vs @Component

| Aspecto | @Bean | @Component |
|---------|-------|-----------|
| **Dónde se usa** | Método dentro de `@Configuration` | Sobre la clase directamente |
| **Clases de terceros** | Sí (no puedes modificar la clase) | No (necesitas acceso al código fuente) |
| **Configuración compleja** | Sí (builder, factory, etc.) | Limitada |
| **Nombre del bean** | Nombre del método | Nombre de la clase en lowerCamelCase |
| **Múltiples beans del mismo tipo** | Fácil (varios métodos) | Necesita varias clases |
| **Dependencias entre beans** | Parámetros del método | Inyección por constructor |

```java
// Ejemplo: crear múltiples beans del mismo tipo con @Bean
@Configuration
public class HttpClientConfig {

    @Bean("clienteInterno")
    public RestClient clienteInterno() {
        return RestClient.builder()
                .baseUrl("http://servicio-interno:8080")
                .defaultHeader("X-Source", "app-principal")
                .build();
    }

    @Bean("clienteExterno")
    public RestClient clienteExterno() {
        return RestClient.builder()
                .baseUrl("https://api.proveedor.com")
                .defaultHeader("Authorization", "Bearer ${api.token}")
                .build();
    }
}
```

---

## 7. Beans Condicionales

Spring permite registrar beans condicionalmente con las anotaciones `@Conditional*`.

```java
@Configuration
public class AlmacenamientoConfig {

    // Solo se registra si la propiedad existe
    @Bean
    @ConditionalOnProperty(name = "storage.type", havingValue = "s3")
    public AlmacenamientoService s3Storage() {
        return new S3AlmacenamientoService();
    }

    @Bean
    @ConditionalOnProperty(name = "storage.type", havingValue = "local", matchIfMissing = true)
    public AlmacenamientoService localStorage() {
        return new LocalAlmacenamientoService();
    }

    // Solo si la clase de Redis está en el classpath
    @Bean
    @ConditionalOnClass(name = "org.springframework.data.redis.core.RedisTemplate")
    public CacheManager redisCacheManager() {
        return new RedisCacheManager(/* ... */);
    }

    // Solo si NO existe otro CacheManager
    @Bean
    @ConditionalOnMissingBean(CacheManager.class)
    public CacheManager defaultCacheManager() {
        return new ConcurrentMapCacheManager("default");
    }
}
```

---

## 8. Buenas Prácticas Empresariales

### Separación clara de capas

```java
// CORRECTO: cada clase tiene un rol claro
@RestController  // Solo maneja HTTP
public class PedidoController { }

@Service         // Solo lógica de negocio
public class PedidoService { }

@Repository      // Solo acceso a datos
public class PedidoRepository { }

// INCORRECTO: mezclar responsabilidades
@Service
public class PedidoService {
    @Autowired
    private EntityManager entityManager; // NO — acceso a datos directo en @Service

    public String generarHtml() { // NO — lógica de presentación en @Service
        return "<html>...</html>";
    }
}
```

### Inmutabilidad en configuración

```java
@Configuration
public class AppConfig {

    // CORRECTO: los beans de configuración deben ser inmutables
    @Bean
    public ObjectMapper objectMapper() {
        ObjectMapper mapper = new ObjectMapper();
        mapper.registerModule(new JavaTimeModule());
        // Configurar UNA VEZ y devolver
        return mapper;
    }
}
```

---

## 9. Errores Comunes en Entrevistas

| Error | Realidad |
|-------|---------|
| "@Service añade funcionalidad de transacciones" | No — es solo semántico. `@Transactional` se agrega aparte |
| "@Repository solo sirve para JPA" | No — sirve para cualquier capa de datos (JDBC, MongoDB, etc.) y traduce excepciones |
| "@RestController y @Controller son intercambiables" | No — `@RestController` añade `@ResponseBody` a cada método |
| "@Configuration es igual que @Component" | No — `@Configuration` crea un proxy CGLIB para los métodos `@Bean` |
| "Component scanning escanea todo el classpath" | No — solo los paquetes configurados (o el paquete de la clase `@SpringBootApplication` y sub-paquetes) |
| "@Bean solo puede ir en @Configuration" | Puede ir en @Component, pero sin garantía de proxy singleton |

---

## 10. Ejercicios

### Ejercicio 1: Arquitectura por Capas

Crear un módulo de **gestión de productos** con:
- `ProductoController` (`@RestController`)
- `ProductoService` (`@Service`) con métodos CRUD
- `ProductoRepository` (`@Repository`) con EntityManager
- DTOs: `ProductoRequest` (record), `ProductoResponse` (record)

### Ejercicio 2: Configuración de Terceros

Crear una clase `@Configuration` que defina:
- Un `ObjectMapper` con soporte de `java.time`
- Un `RestClient` preconfigurado con timeout
- Un `PasswordEncoder` BCrypt con factor 12

### Ejercicio 3: Component Scanning Personalizado

Configurar un `@ComponentScan` que:
- Escanee `com.empresa.core` y `com.empresa.modulos`
- Excluya todas las clases que terminen en `*Legacy*`
- Incluya solo clases anotadas con `@Service` de un paquete externo

---

## 11. FAQ

**P: ¿Puedo tener un `@Service` sin interfaz?**
R: Sí, es perfectamente válido. Las interfaces son recomendables cuando hay múltiples implementaciones o se necesitan proxies JDK, pero no son obligatorias.

**P: ¿Qué pasa si mi `@SpringBootApplication` está en un paquete muy profundo?**
R: El component scanning solo encontrará beans en ese paquete y sub-paquetes. Coloca la clase principal en el paquete raíz del proyecto (ej: `com.empresa.app`).

**P: ¿Puedo combinar `@Component` y `@Bean` para el mismo tipo?**
R: Sí, pero tendrás dos beans del mismo tipo. Usa `@Primary` o `@Qualifier` para desambiguar.

**P: ¿`@Configuration(proxyBeanMethods = false)` es más rápido?**
R: Sí, ligeramente. Se evita la creación del proxy CGLIB. Úsalo cuando los métodos `@Bean` no se invoquen entre sí.

---

## Checklist de Aprendizaje

- [ ] Entender qué es un bean de Spring
- [ ] Usar `@Component` para beans genéricos
- [ ] Usar `@Service`, `@Repository`, `@Controller`, `@RestController` correctamente
- [ ] Definir beans con `@Bean` en clases `@Configuration`
- [ ] Configurar component scanning
- [ ] Conocer la diferencia entre `@Bean` y `@Component`
- [ ] Aplicar beans condicionales (`@ConditionalOn*`)
- [ ] Estructurar paquetes profesionalmente

---

> **Anterior:** [01 - IoC y DI](./01-ioc-di.md) · **Siguiente:** [03 - Bean Lifecycle](./03-bean-lifecycle.md)
