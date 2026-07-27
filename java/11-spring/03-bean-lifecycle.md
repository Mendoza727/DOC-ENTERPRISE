# 03 — Ciclo de Vida del Bean y Scopes

> **Spring Framework 6.x · Java 21**
> Cómo nacen, viven y mueren los beans en el contenedor Spring.

---

## Tabla de Contenidos

1. [Ciclo de vida completo](#1-ciclo-de-vida-completo)
2. [@PostConstruct](#2-postconstruct)
3. [@PreDestroy](#3-predestroy)
4. [InitializingBean y DisposableBean](#4-initializingbean-y-disposablebean)
5. [Scopes de Beans](#5-scopes-de-beans)
6. [@Lazy](#6-lazy)
7. [Orden de inicialización](#7-orden-de-inicialización)
8. [Ejemplo empresarial completo](#8-ejemplo-empresarial-completo)
9. [Errores comunes en entrevistas](#9-errores-comunes-en-entrevistas)
10. [Ejercicios](#10-ejercicios)
11. [FAQ](#11-faq)

---

## 1. Ciclo de Vida Completo

El contenedor Spring gestiona un ciclo de vida detallado para cada bean:

```mermaid
graph TB
    A["1. Instanciación<br/>(constructor)"] --> B["2. Población de propiedades<br/>(inyección de dependencias)"]
    B --> C["3. BeanNameAware<br/>setBeanName()"]
    C --> D["4. BeanFactoryAware<br/>setBeanFactory()"]
    D --> E["5. ApplicationContextAware<br/>setApplicationContext()"]
    E --> F["6. BeanPostProcessor<br/>postProcessBeforeInitialization()"]
    F --> G["7. @PostConstruct"]
    G --> H["8. InitializingBean<br/>afterPropertiesSet()"]
    H --> I["9. @Bean(initMethod)<br/>método personalizado"]
    I --> J["10. BeanPostProcessor<br/>postProcessAfterInitialization()"]
    J --> K["BEAN LISTO"]
    K --> L["... aplicación en ejecución ..."]
    L --> M["11. @PreDestroy"]
    M --> N["12. DisposableBean<br/>destroy()"]
    N --> O["13. @Bean(destroyMethod)<br/>método personalizado"]

    style A fill:#4CAF50,color:#fff
    style K fill:#2196F3,color:#fff
    style O fill:#F44336,color:#fff
```

### Orden de ejecución en la inicialización

| Orden | Mecanismo | Interfaz/Anotación |
|-------|-----------|-------------------|
| 1 | Constructor | — |
| 2 | Inyección de dependencias | `@Autowired` |
| 3 | Aware interfaces | `BeanNameAware`, `ApplicationContextAware` |
| 4 | Pre-inicialización | `BeanPostProcessor.postProcessBeforeInitialization()` |
| 5 | Inicialización (anotación) | `@PostConstruct` |
| 6 | Inicialización (interfaz) | `InitializingBean.afterPropertiesSet()` |
| 7 | Inicialización (personalizada) | `@Bean(initMethod = "init")` |
| 8 | Post-inicialización | `BeanPostProcessor.postProcessAfterInitialization()` |

---

## 2. @PostConstruct

Se ejecuta **después** de que todas las dependencias han sido inyectadas. Ideal para lógica de inicialización.

```java
@Service
public class CacheProductosService {

    private final ProductoRepository productoRepository;
    private Map<String, Producto> cacheProductos;

    public CacheProductosService(ProductoRepository productoRepository) {
        this.productoRepository = productoRepository;
        // Aquí las dependencias YA están inyectadas,
        // pero @PostConstruct aún no se ha ejecutado
    }

    /**
     * Se ejecuta después del constructor y la inyección de dependencias.
     * Carga en memoria los productos más vendidos para acceso rápido.
     */
    @PostConstruct
    public void inicializarCache() {
        // SEGURO usar dependencias aquí — ya están inyectadas
        List<Producto> productosTop = productoRepository.findTopVendidos(100);

        cacheProductos = productosTop.stream()
                .collect(Collectors.toUnmodifiableMap(
                        Producto::getSku,
                        Function.identity()
                ));

        log.info("Cache de productos inicializada con {} entradas", cacheProductos.size());
    }

    public Optional<Producto> buscarPorSku(String sku) {
        return Optional.ofNullable(cacheProductos.get(sku));
    }
}
```

### Ejemplo: Validación de configuración al arrancar

```java
@Component
public class ConfiguracionSistema {

    @Value("${api.key}")
    private String apiKey;

    @Value("${api.url}")
    private String apiUrl;

    @Value("${api.timeout:30}")
    private int timeout;

    /**
     * Valida que la configuración sea correcta al arrancar.
     * Si falla, la aplicación NO arranca — fail-fast.
     */
    @PostConstruct
    public void validarConfiguracion() {
        if (apiKey == null || apiKey.isBlank()) {
            throw new IllegalStateException(
                    "La propiedad 'api.key' es obligatoria. " +
                    "Configúrala en application.properties o como variable de entorno API_KEY"
            );
        }

        if (!apiUrl.startsWith("https://")) {
            throw new IllegalStateException(
                    "La URL de API debe usar HTTPS en producción: " + apiUrl
            );
        }

        if (timeout < 1 || timeout > 120) {
            throw new IllegalStateException(
                    "El timeout debe estar entre 1 y 120 segundos, pero es: " + timeout
            );
        }

        log.info("Configuración del sistema validada correctamente");
        log.info("API URL: {}, Timeout: {}s", apiUrl, timeout);
    }
}
```

---

## 3. @PreDestroy

Se ejecuta **antes** de que el bean sea destruido. Ideal para liberar recursos.

```java
@Service
public class ConexionWebSocketService {

    private final List<WebSocketSession> sesionesActivas = new CopyOnWriteArrayList<>();
    private final ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(2);

    @PostConstruct
    public void iniciar() {
        // Programar heartbeat cada 30 segundos
        scheduler.scheduleAtFixedRate(
                this::enviarHeartbeat,
                30, 30, TimeUnit.SECONDS
        );
        log.info("Servicio WebSocket iniciado con heartbeat cada 30s");
    }

    /**
     * Cierra todas las conexiones y libera recursos antes de la destrucción.
     * Se ejecuta cuando la aplicación se apaga (shutdown graceful).
     */
    @PreDestroy
    public void cerrar() {
        log.info("Cerrando {} sesiones WebSocket activas...", sesionesActivas.size());

        // Cerrar todas las sesiones activas
        sesionesActivas.forEach(sesion -> {
            try {
                sesion.close(CloseStatus.SERVICE_RESTARTED);
            } catch (IOException e) {
                log.warn("Error cerrando sesión {}: {}", sesion.getId(), e.getMessage());
            }
        });

        // Apagar el scheduler de heartbeat
        scheduler.shutdown();
        try {
            if (!scheduler.awaitTermination(10, TimeUnit.SECONDS)) {
                scheduler.shutdownNow();
                log.warn("Scheduler forzado a cerrar tras timeout de 10s");
            }
        } catch (InterruptedException e) {
            scheduler.shutdownNow();
            Thread.currentThread().interrupt();
        }

        log.info("Servicio WebSocket cerrado correctamente");
    }

    private void enviarHeartbeat() {
        sesionesActivas.removeIf(s -> !s.isOpen());
        sesionesActivas.forEach(sesion -> {
            try {
                sesion.sendMessage(new PingMessage());
            } catch (IOException e) {
                log.warn("Error en heartbeat para sesión {}", sesion.getId());
            }
        });
    }
}
```

### Ejemplo con @Bean: initMethod y destroyMethod

```java
@Configuration
public class InfraestructuraConfig {

    @Bean(initMethod = "conectar", destroyMethod = "desconectar")
    public ConexionMensajeria conexionMensajeria(
            @Value("${rabbitmq.host}") String host,
            @Value("${rabbitmq.port}") int port) {
        return new ConexionMensajeria(host, port);
    }
}

// Clase de terceros que no podemos anotar
public class ConexionMensajeria {

    private final String host;
    private final int port;
    private Connection conexion;

    public ConexionMensajeria(String host, int port) {
        this.host = host;
        this.port = port;
    }

    // Spring llama este método después de crear el bean
    public void conectar() {
        ConnectionFactory factory = new ConnectionFactory();
        factory.setHost(host);
        factory.setPort(port);
        this.conexion = factory.newConnection();
    }

    // Spring llama este método antes de destruir el bean
    public void desconectar() {
        if (conexion != null && conexion.isOpen()) {
            conexion.close();
        }
    }
}
```

---

## 4. InitializingBean y DisposableBean

Interfaces de Spring para el ciclo de vida (alternativa programática).

```java
@Component
public class PoolConexiones implements InitializingBean, DisposableBean {

    private final List<DatabaseConnection> pool = new ArrayList<>();
    private final int tamanoPool;

    public PoolConexiones(@Value("${pool.size:10}") int tamanoPool) {
        this.tamanoPool = tamanoPool;
        // Constructor: las dependencias aún podrían no estar listas
    }

    /**
     * Se ejecuta DESPUÉS de @PostConstruct (si hubiera).
     * Crea las conexiones iniciales del pool.
     */
    @Override
    public void afterPropertiesSet() throws Exception {
        for (int i = 0; i < tamanoPool; i++) {
            DatabaseConnection conn = new DatabaseConnection();
            conn.open();
            pool.add(conn);
        }
        log.info("Pool de conexiones inicializado con {} conexiones", tamanoPool);
    }

    /**
     * Se ejecuta DESPUÉS de @PreDestroy (si hubiera).
     * Cierra todas las conexiones del pool.
     */
    @Override
    public void destroy() throws Exception {
        for (DatabaseConnection conn : pool) {
            try {
                conn.close();
            } catch (Exception e) {
                log.warn("Error cerrando conexión: {}", e.getMessage());
            }
        }
        pool.clear();
        log.info("Pool de conexiones cerrado");
    }
}
```

### Orden de ejecución combinado

| Fase | Orden | Mecanismo |
|------|-------|-----------|
| **Inicialización** | 1 | `@PostConstruct` |
| | 2 | `InitializingBean.afterPropertiesSet()` |
| | 3 | `@Bean(initMethod)` |
| **Destrucción** | 1 | `@PreDestroy` |
| | 2 | `DisposableBean.destroy()` |
| | 3 | `@Bean(destroyMethod)` |

> **Buena práctica:** Usar `@PostConstruct` y `@PreDestroy` (estándar Jakarta). `InitializingBean`/`DisposableBean` acoplan tu código a Spring.

---

## 5. Scopes de Beans

El scope define **cuántas instancias** de un bean crea Spring y **cuándo**.

### Tabla de Scopes

| Scope | Instancias | Contexto | Disponible en |
|-------|-----------|----------|---------------|
| `singleton` | 1 por contenedor | Toda la aplicación | Siempre |
| `prototype` | Nueva cada vez | Cada solicitud al contenedor | Siempre |
| `request` | 1 por HTTP request | Request HTTP | Solo Web |
| `session` | 1 por sesión HTTP | Sesión del usuario | Solo Web |
| `application` | 1 por ServletContext | Toda la web app | Solo Web |
| `websocket` | 1 por WebSocket | Sesión WebSocket | Solo WebSocket |

```mermaid
graph LR
    subgraph "singleton (default)"
        S1["Bean A"] --> S2["Todos los que pidan A<br/>reciben la MISMA instancia"]
    end

    subgraph "prototype"
        P1["Solicitud 1"] --> PA["Instancia A-1"]
        P2["Solicitud 2"] --> PB["Instancia A-2"]
        P3["Solicitud 3"] --> PC["Instancia A-3"]
    end

    subgraph "request"
        R1["Request HTTP 1"] --> RA["Instancia A<br/>(vive durante request 1)"]
        R2["Request HTTP 2"] --> RB["Instancia B<br/>(vive durante request 2)"]
    end
```

### Singleton (por defecto)

```java
// SINGLETON — una sola instancia compartida (por defecto)
@Service
// @Scope("singleton") — implícito, no es necesario declararlo
public class ConfiguracionGlobalService {

    private final Map<String, String> configuracion = new ConcurrentHashMap<>();

    @PostConstruct
    public void cargar() {
        // Se ejecuta UNA VEZ al iniciar la aplicación
        configuracion.put("moneda.default", "EUR");
        configuracion.put("idioma.default", "es");
        configuracion.put("timezone", "Europe/Madrid");
    }

    public String obtener(String clave) {
        return configuracion.get(clave);
    }
}
```

### Prototype

```java
// PROTOTYPE — nueva instancia cada vez que se solicita
@Component
@Scope("prototype")
public class InformeGenerador {

    private final List<SeccionInforme> secciones = new ArrayList<>();
    private String titulo;
    private LocalDateTime fechaGeneracion;

    // Cada solicitud crea una instancia NUEVA — seguro para uso concurrente
    public InformeGenerador conTitulo(String titulo) {
        this.titulo = titulo;
        this.fechaGeneracion = LocalDateTime.now();
        return this;
    }

    public InformeGenerador agregarSeccion(SeccionInforme seccion) {
        this.secciones.add(seccion);
        return this;
    }

    public byte[] generar() {
        // Genera el informe PDF con las secciones acumuladas
        return PdfGenerator.crear(titulo, secciones, fechaGeneracion);
    }
}
```

### Problema: Inyectar Prototype en Singleton

```java
// PROBLEMA — el prototype se inyecta UNA VEZ en el singleton
@Service // singleton
public class ReporteService {

    // Esta instancia se crea UNA VEZ y se reutiliza siempre
    private final InformeGenerador generador; // prototype

    public ReporteService(InformeGenerador generador) {
        this.generador = generador; // SIEMPRE la misma instancia
    }
}

// SOLUCIÓN 1: ObjectProvider (recomendada)
@Service
public class ReporteService {

    private final ObjectProvider<InformeGenerador> generadorProvider;

    public ReporteService(ObjectProvider<InformeGenerador> generadorProvider) {
        this.generadorProvider = generadorProvider;
    }

    public byte[] generar(String titulo) {
        // Cada llamada obtiene una NUEVA instancia
        InformeGenerador generador = generadorProvider.getObject();
        return generador.conTitulo(titulo).generar();
    }
}

// SOLUCIÓN 2: @Lookup
@Service
public abstract class ReporteService {

    @Lookup
    protected abstract InformeGenerador crearGenerador();

    public byte[] generar(String titulo) {
        InformeGenerador generador = crearGenerador(); // nueva instancia
        return generador.conTitulo(titulo).generar();
    }
}
```

### Request Scope

```java
// REQUEST — una instancia por cada HTTP request
@Component
@RequestScope // equivale a @Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class ContextoRequest {

    private String usuarioId;
    private String tenantId;
    private Instant inicioRequest;
    private final List<String> operaciones = new ArrayList<>();

    @PostConstruct
    public void inicializar() {
        this.inicioRequest = Instant.now();
    }

    public void setUsuarioId(String usuarioId) {
        this.usuarioId = usuarioId;
    }

    public void setTenantId(String tenantId) {
        this.tenantId = tenantId;
    }

    public void registrarOperacion(String operacion) {
        operaciones.add(operacion);
    }

    public Duration getDuracion() {
        return Duration.between(inicioRequest, Instant.now());
    }

    // Cada request tiene su propia instancia independiente
    // No hay problemas de concurrencia
}
```

### Session Scope

```java
// SESSION — una instancia por sesión HTTP del usuario
@Component
@SessionScope
public class CarritoCompras {

    private final List<ItemCarrito> items = new ArrayList<>();

    public void agregar(Producto producto, int cantidad) {
        items.stream()
                .filter(item -> item.getProductoId().equals(producto.getId()))
                .findFirst()
                .ifPresentOrElse(
                        item -> item.incrementarCantidad(cantidad),
                        () -> items.add(new ItemCarrito(producto, cantidad))
                );
    }

    public void eliminar(Long productoId) {
        items.removeIf(item -> item.getProductoId().equals(productoId));
    }

    public BigDecimal getTotal() {
        return items.stream()
                .map(ItemCarrito::getSubtotal)
                .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    public int getCantidadItems() {
        return items.stream()
                .mapToInt(ItemCarrito::getCantidad)
                .sum();
    }

    // Cada usuario tiene su propio carrito
    // El carrito persiste entre requests de la misma sesión
}
```

---

## 6. @Lazy

Por defecto, los beans **singleton** se crean al arrancar la aplicación. `@Lazy` retrasa la creación hasta que el bean se necesite por primera vez.

```java
// Bean pesado — solo se crea cuando se usa por primera vez
@Service
@Lazy
public class MotorRecomendaciones {

    private ModeloML modelo;

    @PostConstruct
    public void cargarModelo() {
        // Operación costosa: cargar modelo de Machine Learning (500MB)
        log.info("Cargando modelo de recomendaciones...");
        this.modelo = ModeloML.cargarDesdeArchivo("/modelos/recomendaciones-v3.bin");
        log.info("Modelo cargado: {} parámetros", modelo.getNumParametros());
    }

    public List<Producto> recomendar(Long usuarioId, int limite) {
        return modelo.predecir(usuarioId, limite);
    }
}

// El consumidor también debe ser @Lazy, o usar ObjectProvider
@Service
public class ProductoService {

    private final ObjectProvider<MotorRecomendaciones> motorProvider;

    public ProductoService(ObjectProvider<MotorRecomendaciones> motorProvider) {
        this.motorProvider = motorProvider;
    }

    public List<Producto> obtenerRecomendaciones(Long usuarioId) {
        // El motor se crea aquí, la primera vez que se llama
        return motorProvider.getObject().recomendar(usuarioId, 10);
    }
}
```

### @Lazy en inyección

```java
@Service
public class NotificacionService {

    private final EmailService emailService;

    // @Lazy en el parámetro — solo crea EmailService cuando se use
    public NotificacionService(@Lazy EmailService emailService) {
        this.emailService = emailService;
        // emailService es un PROXY en este punto
        // La instancia real se crea al llamar un método
    }

    public void notificar(String mensaje) {
        emailService.enviar(mensaje); // Aquí se crea la instancia real
    }
}
```

---

## 7. Orden de Inicialización

### @DependsOn

```java
// Garantizar que cacheService se inicialice ANTES que catalogoService
@Service
@DependsOn("cacheService")
public class CatalogoService {

    private final CacheService cacheService;

    public CatalogoService(CacheService cacheService) {
        this.cacheService = cacheService;
    }
}
```

### @Order y Ordered

```java
// Controlar el orden de múltiples beans del mismo tipo
@Component
@Order(1)
public class SecurityFilter implements Filter {
    // Se ejecuta primero
}

@Component
@Order(2)
public class LoggingFilter implements Filter {
    // Se ejecuta segundo
}

@Component
@Order(3)
public class CorsFilter implements Filter {
    // Se ejecuta tercero
}
```

---

## 8. Ejemplo Empresarial Completo

```java
/**
 * Servicio de conexión a sistema legacy con ciclo de vida completo.
 * Demuestra @PostConstruct, @PreDestroy, health checks y reconexión.
 */
@Service
public class SistemaLegacyService implements InitializingBean, DisposableBean {

    private static final Logger log = LoggerFactory.getLogger(SistemaLegacyService.class);

    private final LegacyConfig config;
    private LegacyConnection conexion;
    private ScheduledExecutorService healthChecker;
    private final AtomicBoolean conectado = new AtomicBoolean(false);

    public SistemaLegacyService(LegacyConfig config) {
        this.config = config;
        log.info("[1] Constructor ejecutado");
    }

    @PostConstruct
    public void postConstruct() {
        log.info("[2] @PostConstruct ejecutado — validando configuración");
        Objects.requireNonNull(config.getHost(), "Legacy host es obligatorio");
        Objects.requireNonNull(config.getPort(), "Legacy port es obligatorio");
    }

    @Override
    public void afterPropertiesSet() throws Exception {
        log.info("[3] afterPropertiesSet — estableciendo conexión");
        conectar();
        iniciarHealthCheck();
    }

    private void conectar() {
        try {
            this.conexion = LegacyConnectionFactory.create(config.getHost(), config.getPort());
            conectado.set(true);
            log.info("Conexión establecida con sistema legacy en {}:{}", config.getHost(), config.getPort());
        } catch (Exception e) {
            log.error("No se pudo conectar al sistema legacy", e);
            conectado.set(false);
        }
    }

    private void iniciarHealthCheck() {
        healthChecker = Executors.newSingleThreadScheduledExecutor();
        healthChecker.scheduleWithFixedDelay(() -> {
            if (conexion == null || !conexion.isAlive()) {
                log.warn("Conexión legacy perdida — intentando reconectar...");
                conectar();
            }
        }, 60, 60, TimeUnit.SECONDS);
    }

    @PreDestroy
    public void preDestroy() {
        log.info("[4] @PreDestroy — preparando cierre");
    }

    @Override
    public void destroy() throws Exception {
        log.info("[5] destroy() — cerrando recursos");

        if (healthChecker != null) {
            healthChecker.shutdown();
            healthChecker.awaitTermination(5, TimeUnit.SECONDS);
        }

        if (conexion != null && conexion.isAlive()) {
            conexion.close();
        }

        conectado.set(false);
        log.info("Sistema legacy desconectado correctamente");
    }

    public boolean estaConectado() {
        return conectado.get();
    }
}
```

---

## 9. Errores Comunes en Entrevistas

| Error | Realidad |
|-------|---------|
| "Todos los beans son singleton" | Solo por defecto. Existen `prototype`, `request`, `session`, etc. |
| "@PostConstruct se ejecuta antes de la inyección" | No — se ejecuta DESPUÉS de que las dependencias están inyectadas |
| "@PreDestroy se ejecuta para beans prototype" | No — Spring NO gestiona el ciclo de destrucción de beans prototype |
| "@Lazy hace que el bean se cree en cada uso" | No — se crea la PRIMERA vez que se usa, luego se reutiliza (si es singleton) |
| "Singleton en Spring = Singleton del GoF" | No — singleton de Spring es 1 instancia por contenedor, no por JVM |
| "Los beans se crean en el orden del código" | No — Spring resuelve el orden por dependencias, no por orden de declaración |

---

## 10. Ejercicios

### Ejercicio 1: Pool de Recursos

Crear un `ConnectionPoolService` que:
- En `@PostConstruct`, cree 5 conexiones simuladas
- Ofrezca métodos `obtener()` y `devolver(Connection)`
- En `@PreDestroy`, cierre todas las conexiones y muestre un log

### Ejercicio 2: Scope Prototype

Crear un `ReporteBuilder` con scope `prototype` e inyectarlo en un `ReporteService` singleton usando `ObjectProvider`. Verificar que cada llamada produce una instancia diferente.

### Ejercicio 3: Request Scope

Crear un `AuditoriaContext` con `@RequestScope` que almacene el usuario actual, la IP y las operaciones realizadas durante el request.

---

## 11. FAQ

**P: ¿@PostConstruct se ejecuta en cada request?**
R: No. Para beans singleton se ejecuta una sola vez al arrancar. Para beans `request` se ejecuta en cada HTTP request.

**P: ¿Spring destruye beans prototype?**
R: No. Spring crea la instancia y la entrega, pero no la destruye. El código cliente es responsable de liberar recursos de beans prototype.

**P: ¿Puedo tener lógica async en @PostConstruct?**
R: No directamente. `@PostConstruct` es síncrono. Para inicialización async, usa `ApplicationReadyEvent` o `SmartLifecycle`.

**P: ¿Qué pasa si @PostConstruct lanza una excepción?**
R: La aplicación no arranca. Es un patrón **fail-fast** deseable: si un componente crítico no puede inicializarse, es mejor fallar inmediatamente.

---

## Checklist de Aprendizaje

- [ ] Conocer las fases del ciclo de vida de un bean
- [ ] Usar `@PostConstruct` para inicialización
- [ ] Usar `@PreDestroy` para limpieza de recursos
- [ ] Entender la diferencia entre singleton y prototype
- [ ] Resolver el problema de inyectar prototype en singleton
- [ ] Usar `@RequestScope` y `@SessionScope` en aplicaciones web
- [ ] Aplicar `@Lazy` para retrasar la creación de beans pesados
- [ ] Controlar el orden con `@DependsOn` y `@Order`

---

> **Anterior:** [02 - Beans y Componentes](./02-beans-componentes.md) · **Siguiente:** [04 - ApplicationContext](./04-application-context.md)
