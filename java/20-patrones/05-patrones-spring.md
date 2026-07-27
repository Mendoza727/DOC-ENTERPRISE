# Patrones de Diseno Usados en Spring Framework

## Tabla de Contenidos

- [Introduccion](#introduccion)
- [Singleton](#singleton)
- [Factory Method y Abstract Factory](#factory-method-y-abstract-factory)
- [Proxy](#proxy)
- [Template Method](#template-method)
- [Observer](#observer)
- [Strategy](#strategy)
- [Decorator](#decorator)
- [Adapter](#adapter)
- [Builder](#builder)
- [Chain of Responsibility](#chain-of-responsibility)
- [Front Controller](#front-controller)
- [Resumen](#resumen)

---

## Introduccion

Spring Framework es un ejemplo excepcional de como aplicar patrones de diseno en un framework real. Conocer estos patrones ayuda a entender como funciona Spring internamente y a usar el framework de forma mas efectiva.

---

## Singleton

Spring usa Singleton como scope por defecto para todos los beans. El contenedor IoC garantiza una sola instancia por contexto de aplicacion.

```java
// Todo @Component, @Service, @Repository, @Controller es Singleton por defecto
@Service
public class ProductoService {
    // Spring crea una sola instancia y la inyecta donde se necesite
}

// Para cambiar el scope:
@Component
@Scope("prototype")  // Nueva instancia cada vez
public class ReporteGenerador { }

@Component
@Scope(value = WebApplicationContext.SCOPE_REQUEST, proxyMode = ScopedProxyMode.TARGET_CLASS)
public class RequestContext { }

// Diferencia con Singleton clasico:
// - Singleton clasico: una instancia por JVM
// - Spring Singleton: una instancia por ApplicationContext
// - Puedes tener multiples ApplicationContexts en la misma JVM
```

---

## Factory Method y Abstract Factory

### BeanFactory (Abstract Factory)

`BeanFactory` es la Abstract Factory central de Spring. Crea y gestiona beans.

```java
// BeanFactory es la interfaz raiz
BeanFactory factory = new ClassPathXmlApplicationContext("config.xml");
Object bean = factory.getBean("miServicio");

// ApplicationContext extiende BeanFactory con funcionalidad adicional
ApplicationContext ctx = new AnnotationConfigApplicationContext(AppConfig.class);
ProductoService service = ctx.getBean(ProductoService.class);
```

### FactoryBean (Factory Method)

```java
// FactoryBean permite personalizar la creacion de beans complejos
public class RestTemplateFactoryBean implements FactoryBean<RestTemplate> {

    private Duration timeout;
    private String baseUrl;

    @Override
    public RestTemplate getObject() {
        // Logica de creacion compleja
        RestTemplate template = new RestTemplate();

        // Configurar timeouts
        var factory = new SimpleClientHttpRequestFactory();
        factory.setConnectTimeout(timeout);
        factory.setReadTimeout(timeout);
        template.setRequestFactory(factory);

        // Configurar interceptors
        template.setInterceptors(List.of(
            new LoggingInterceptor(),
            new AuthInterceptor()
        ));

        return template;
    }

    @Override
    public Class<?> getObjectType() {
        return RestTemplate.class;
    }

    @Override
    public boolean isSingleton() {
        return true;
    }

    // Setters para configuracion
    public void setTimeout(Duration timeout) { this.timeout = timeout; }
    public void setBaseUrl(String baseUrl) { this.baseUrl = baseUrl; }
}

// Spring usa FactoryBean internamente para crear:
// - EntityManagerFactory
// - DataSource
// - JmsTemplate
// - SqlSessionFactory (MyBatis)
```

### @Bean como Factory Method

```java
@Configuration
public class AppConfig {

    // Cada metodo @Bean es un Factory Method
    @Bean
    public ObjectMapper objectMapper() {
        return new ObjectMapper()
            .registerModule(new JavaTimeModule())
            .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS)
            .enable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES);
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12);
    }

    @Bean
    @Profile("dev")
    public DataSource devDataSource() {
        return new EmbeddedDatabaseBuilder()
            .setType(EmbeddedDatabaseType.H2)
            .build();
    }

    @Bean
    @Profile("prod")
    public DataSource prodDataSource() {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:postgresql://prod:5432/mydb");
        return new HikariDataSource(config);
    }
}
```

---

## Proxy

Spring usa Proxy extensivamente para implementar AOP (Aspect-Oriented Programming). Hay dos tipos:

### JDK Dynamic Proxy (interfaces)

```java
// Spring crea un proxy JDK cuando el bean implementa una interfaz
public interface UserService {
    User findById(Long id);
}

@Service
@Transactional  // Spring crea un proxy para manejar la transaccion
public class UserServiceImpl implements UserService {
    @Override
    public User findById(Long id) {
        return userRepository.findById(id).orElseThrow();
    }
}

// Lo que Spring hace internamente (simplificado):
UserService proxy = (UserService) Proxy.newProxyInstance(
    UserServiceImpl.class.getClassLoader(),
    new Class[]{UserService.class},
    (proxyObj, method, args) -> {
        // ANTES: abrir transaccion
        TransactionStatus tx = txManager.getTransaction(new DefaultTransactionDefinition());
        try {
            Object result = method.invoke(realService, args);
            // DESPUES: commit
            txManager.commit(tx);
            return result;
        } catch (Exception e) {
            // ERROR: rollback
            txManager.rollback(tx);
            throw e;
        }
    }
);
```

### CGLIB Proxy (clases sin interfaz)

```java
// Cuando no hay interfaz, Spring usa CGLIB para crear un proxy por herencia
@Service
@Transactional
public class ProductoService {  // Sin interfaz
    public Producto buscarPorId(Long id) {
        return productoRepository.findById(id).orElseThrow();
    }
}
// Spring genera: class ProductoService$$EnhancerBySpringCGLIB extends ProductoService
```

### Anotaciones que usan Proxy

```java
@Transactional      // Proxy para gestion de transacciones
@Cacheable           // Proxy para caching
@Async               // Proxy para ejecucion asincrona
@Retryable           // Proxy para reintentos
@PreAuthorize        // Proxy para seguridad
@Validated           // Proxy para validacion de parametros

// CUIDADO: las llamadas internas al mismo bean NO pasan por el proxy
@Service
public class MiService {

    @Transactional
    public void metodoA() {
        // Esta llamada interna NO pasa por el proxy
        // Por lo tanto, @Cacheable NO se aplica
        metodoB();
    }

    @Cacheable("datos")
    public String metodoB() {
        return "dato costoso";
    }
}

// Solucion: inyectar el propio bean o usar AopContext
@Service
public class MiService {

    @Autowired
    @Lazy
    private MiService self;  // Proxy de si mismo

    @Transactional
    public void metodoA() {
        self.metodoB();  // Ahora SI pasa por el proxy
    }

    @Cacheable("datos")
    public String metodoB() {
        return "dato costoso";
    }
}
```

---

## Template Method

Spring usa Template Method en multiples clases `*Template`:

### JdbcTemplate

```java
// JdbcTemplate encapsula: obtener conexion, crear statement, ejecutar,
// mapear resultados, manejar excepciones, cerrar recursos

// El usuario solo define los "pasos variables":
// 1. La query SQL
// 2. Los parametros
// 3. El RowMapper (como convertir filas a objetos)

@Repository
public class ProductoDao {

    private final JdbcTemplate jdbc;

    public List<Producto> findAll() {
        return jdbc.query(
            "SELECT id, nombre, precio FROM productos",  // SQL (paso variable)
            (rs, rowNum) -> new Producto(                 // RowMapper (paso variable)
                rs.getLong("id"),
                rs.getString("nombre"),
                rs.getBigDecimal("precio")
            )
        );
    }

    public void save(Producto p) {
        jdbc.update(
            "INSERT INTO productos (nombre, precio) VALUES (?, ?)",
            p.getNombre(), p.getPrecio()
        );
    }
}
```

### RestTemplate / WebClient

```java
// RestTemplate aplica Template Method para HTTP
RestTemplate rest = new RestTemplate();

// El template se encarga de: crear conexion, serializar, enviar,
// recibir, deserializar, manejar errores
ProductoDTO producto = rest.getForObject(
    "http://api/productos/{id}",  // URL (variable)
    ProductoDTO.class,            // Tipo de retorno (variable)
    42                            // Parametros (variable)
);
```

### TransactionTemplate

```java
// Alternativa programatica a @Transactional
@Service
public class PagoService {

    private final TransactionTemplate txTemplate;

    public Pago procesarPago(PagoRequest request) {
        return txTemplate.execute(status -> {
            // Todo este bloque se ejecuta dentro de una transaccion
            // El template se encarga de begin, commit/rollback
            Pago pago = crearPago(request);
            actualizarBalance(request);
            return pago;
        });
    }
}
```

---

## Observer

Spring implementa Observer a traves del sistema de eventos.

```java
// ApplicationEventPublisher = Subject/Observable
// @EventListener = Observer

// Spring usa este patron internamente para:
// - ContextRefreshedEvent: cuando el contexto se inicializa
// - ContextClosedEvent: cuando el contexto se cierra
// - RequestHandledEvent: cuando se procesa una request HTTP
// - AuthenticationSuccessEvent: cuando un login es exitoso (Spring Security)

@Component
@Slf4j
public class SpringLifecycleObserver {

    @EventListener
    public void onContextRefreshed(ContextRefreshedEvent event) {
        log.info("Contexto de Spring inicializado");
    }

    @EventListener
    public void onContextClosed(ContextClosedEvent event) {
        log.info("Contexto de Spring cerrándose");
    }

    @EventListener
    public void onServletRequestHandled(RequestHandledEvent event) {
        log.debug("Request procesada en {} ms", event.getProcessingTimeMillis());
    }
}

// Eventos personalizados del dominio
@Service
public class PedidoService {

    private final ApplicationEventPublisher publisher;

    @Transactional
    public Pedido crear(CrearPedidoRequest req) {
        Pedido pedido = pedidoRepository.save(/* ... */);

        // Publicar evento (multiples observers pueden reaccionar)
        publisher.publishEvent(new PedidoCreadoEvent(pedido));
        return pedido;
    }
}
```

---

## Strategy

Spring usa Strategy cuando permite inyectar diferentes implementaciones de una interfaz.

```java
// Spring Security: multiples estrategias de autenticacion
public interface AuthenticationProvider {  // Strategy interface
    Authentication authenticate(Authentication authentication);
    boolean supports(Class<?> authentication);
}

// Estrategias concretas:
// - DaoAuthenticationProvider (usuario/password de BD)
// - JwtAuthenticationProvider (JWT tokens)
// - OAuth2LoginAuthenticationProvider (OAuth2)
// - LdapAuthenticationProvider (LDAP)

// Spring MVC: estrategias de resolucion de vistas
public interface ViewResolver {  // Strategy interface
    View resolveViewName(String viewName, Locale locale);
}
// Implementaciones: ThymeleafViewResolver, JsonViewResolver, etc.

// Spring: estrategia de serializacion HTTP
public interface HttpMessageConverter<T> {  // Strategy interface
    boolean canRead(Class<?> clazz, MediaType mediaType);
    boolean canWrite(Class<?> clazz, MediaType mediaType);
    T read(Class<? extends T> clazz, HttpInputMessage inputMessage);
    void write(T t, MediaType contentType, HttpOutputMessage outputMessage);
}
// Implementaciones: MappingJackson2HttpMessageConverter, StringHttpMessageConverter, etc.

// Inyeccion de Strategy por Spring
@Service
public class NotificacionService {

    // Spring inyecta TODAS las implementaciones
    private final Map<String, Notificador> notificadores;

    public NotificacionService(Map<String, Notificador> notificadores) {
        this.notificadores = notificadores;
    }

    public void enviar(String canal, String mensaje) {
        Notificador notificador = notificadores.get(canal);
        notificador.enviar(mensaje);
    }
}
```

---

## Decorator

```java
// Spring usa Decorator en:

// 1. BeanPostProcessor: decora beans despues de su creacion
public interface BeanPostProcessor {
    Object postProcessBeforeInitialization(Object bean, String beanName);
    Object postProcessAfterInitialization(Object bean, String beanName);
}

// Ejemplo: decorar todos los beans de un tipo
@Component
public class LoggingBeanPostProcessor implements BeanPostProcessor {
    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) {
        if (bean instanceof MiServicio) {
            // Decorar con logging
            return new LoggingDecorator((MiServicio) bean);
        }
        return bean;
    }
}

// 2. HandlerInterceptor: decora el manejo de requests HTTP
@Component
public class PerformanceInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response,
                             Object handler) {
        request.setAttribute("startTime", System.currentTimeMillis());
        return true;  // Continuar la cadena
    }

    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response,
                                Object handler, Exception ex) {
        long startTime = (Long) request.getAttribute("startTime");
        long duration = System.currentTimeMillis() - startTime;
        System.out.printf("Request %s procesada en %d ms%n", request.getRequestURI(), duration);
    }
}

// 3. ServerHttpRequestDecorator (WebFlux)
// 4. HttpServletRequestWrapper
```

---

## Adapter

```java
// Spring usa Adapter extensivamente:

// 1. HandlerAdapter: adapta diferentes tipos de handlers a DispatcherServlet
public interface HandlerAdapter {
    boolean supports(Object handler);
    ModelAndView handle(HttpServletRequest request, HttpServletResponse response,
                        Object handler);
}
// RequestMappingHandlerAdapter: adapta metodos @RequestMapping
// SimpleControllerHandlerAdapter: adapta Controllers clasicos

// 2. JpaVendorAdapter: adapta JPA a diferentes proveedores
public class HibernateJpaVendorAdapter extends AbstractJpaVendorAdapter { }
public class EclipseLinkJpaVendorAdapter extends AbstractJpaVendorAdapter { }

// 3. WebMvcConfigurer: adapter para configurar Spring MVC
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**").allowedOrigins("*");
    }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new PerformanceInterceptor());
    }
}
```

---

## Builder

```java
// Spring usa Builder en muchas APIs modernas:

// 1. SecurityFilterChain (Spring Security 6.x)
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    return http
        .csrf(csrf -> csrf.disable())
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/public/**").permitAll()
            .requestMatchers("/api/admin/**").hasRole("ADMIN")
            .anyRequest().authenticated()
        )
        .sessionManagement(session -> session
            .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
        .build();
}

// 2. WebClient (WebFlux)
WebClient client = WebClient.builder()
    .baseUrl("https://api.example.com")
    .defaultHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
    .filter(ExchangeFilterFunctions.basicAuthentication("user", "pass"))
    .build();

// 3. ResponseEntity
return ResponseEntity
    .status(HttpStatus.CREATED)
    .header("X-Custom", "value")
    .body(producto);

// 4. UriComponentsBuilder
String uri = UriComponentsBuilder
    .fromUriString("/api/productos")
    .queryParam("categoria", "ELECTRONICA")
    .queryParam("page", 0)
    .queryParam("size", 20)
    .build()
    .toUriString();
```

---

## Chain of Responsibility

```java
// Spring Security Filter Chain es el ejemplo canonico

// Cada filtro decide si procesa la request o la pasa al siguiente:
// SecurityContextPersistenceFilter
//   -> CsrfFilter
//     -> UsernamePasswordAuthenticationFilter
//       -> BearerTokenAuthenticationFilter
//         -> AuthorizationFilter
//           -> ... (Controller)

// Spring MVC: HandlerInterceptors forman una cadena
// preHandle -> preHandle -> preHandle -> Controller -> postHandle -> postHandle -> afterCompletion

// Servlet Filters: cadena de filtros antes de llegar al DispatcherServlet
@Component
@Order(1)  // Orden en la cadena
public class CorsFilter implements Filter {
    @Override
    public void doFilter(ServletRequest request, ServletResponse response,
                         FilterChain chain) throws IOException, ServletException {
        // Procesar...
        chain.doFilter(request, response);  // Pasar al siguiente
    }
}
```

---

## Front Controller

`DispatcherServlet` es el Front Controller de Spring MVC. Es el punto de entrada unico para todas las requests HTTP.

```mermaid
graph TD
    REQ[HTTP Request] --> DS[DispatcherServlet]
    DS --> HM[HandlerMapping]
    HM --> |Encuentra handler| HA[HandlerAdapter]
    HA --> CTRL[Controller]
    CTRL --> |ModelAndView| VR[ViewResolver]
    VR --> VIEW[Vista HTML/JSON]
    VIEW --> RESP[HTTP Response]

    DS --> |Interceptores| INT[HandlerInterceptor Chain]
    DS --> |Excepciones| EH[ExceptionHandler]
```

---

## Resumen

| Patron | Donde se usa en Spring | Clase/Interfaz principal |
|--------|----------------------|--------------------------|
| **Singleton** | Scope por defecto de beans | `@Component`, `@Service` |
| **Factory Method** | Metodos `@Bean`, `FactoryBean` | `BeanFactory`, `@Bean` |
| **Abstract Factory** | `ApplicationContext` | `BeanFactory`, `ApplicationContext` |
| **Proxy** | AOP, `@Transactional`, `@Cacheable` | `JdkDynamicAopProxy`, `CglibAopProxy` |
| **Template Method** | `JdbcTemplate`, `RestTemplate` | `*Template` classes |
| **Observer** | Eventos de aplicacion | `ApplicationEventPublisher`, `@EventListener` |
| **Strategy** | Inyeccion de implementaciones | `AuthenticationProvider`, `ViewResolver` |
| **Decorator** | `BeanPostProcessor`, Interceptors | `BeanPostProcessor`, `HandlerInterceptor` |
| **Adapter** | `HandlerAdapter`, `JpaVendorAdapter` | `WebMvcConfigurer`, `HandlerAdapter` |
| **Builder** | APIs fluidas, Security DSL | `SecurityFilterChain`, `WebClient.builder()` |
| **Chain of Responsibility** | Filter Chain, Interceptors | `FilterChain`, `HandlerInterceptor` |
| **Front Controller** | `DispatcherServlet` | `DispatcherServlet` |
| **Composite** | `CompositeCacheManager` | `Composite*` classes |

Entender estos patrones permite:
1. Comprender el codigo fuente de Spring cuando se necesita depurar.
2. Extender Spring de forma idiomatica usando los mismos patrones.
3. Anticipar como se comportan las anotaciones magicas de Spring (como `@Transactional`).
4. Evitar errores comunes como las self-invocations en beans con proxy.
