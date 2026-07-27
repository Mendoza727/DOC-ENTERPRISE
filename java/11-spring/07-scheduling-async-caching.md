# 07 — Scheduling, Async y Caching

> **Spring Framework 6.x · Java 21**
> Tareas programadas, ejecución asíncrona y caché con Spring.

---

## Tabla de Contenidos

1. [@Scheduled — Tareas Programadas](#1-scheduled--tareas-programadas)
2. [Cron Expressions](#2-cron-expressions)
3. [Configuración avanzada de Scheduling](#3-configuración-avanzada-de-scheduling)
4. [@Async — Ejecución Asíncrona](#4-async--ejecución-asíncrona)
5. [Configuración del ThreadPool para @Async](#5-configuración-del-threadpool-para-async)
6. [Manejo de errores en @Async](#6-manejo-de-errores-en-async)
7. [@Cacheable — Caché de Resultados](#7-cacheable--caché-de-resultados)
8. [@CacheEvict y @CachePut](#8-cacheevict-y-cacheput)
9. [Configuración de proveedores de caché](#9-configuración-de-proveedores-de-caché)
10. [Errores comunes en entrevistas](#10-errores-comunes-en-entrevistas)
11. [Ejercicios](#11-ejercicios)
12. [FAQ](#12-faq)

---

## 1. @Scheduled — Tareas Programadas

`@Scheduled` permite ejecutar métodos de forma periódica sin intervención del usuario.

### Habilitar scheduling

```java
@Configuration
@EnableScheduling
public class SchedulingConfig {
}
```

### Tipos de programación

```java
@Component
public class TareasProgramadas {

    private static final Logger log = LoggerFactory.getLogger(TareasProgramadas.class);

    /**
     * fixedRate — se ejecuta cada N milisegundos desde el INICIO de la ejecución anterior.
     * Si la tarea tarda más que el intervalo, se ejecuta inmediatamente al terminar.
     */
    @Scheduled(fixedRate = 60_000) // cada 60 segundos
    public void verificarSaludServicios() {
        log.info("Verificando salud de servicios externos...");
        // Ping a APIs externas, bases de datos, etc.
    }

    /**
     * fixedDelay — se ejecuta N milisegundos después de que TERMINA la ejecución anterior.
     * Garantiza que no hay ejecuciones solapadas.
     */
    @Scheduled(fixedDelay = 30_000) // 30 segundos después de terminar
    public void procesarColaPendientes() {
        log.info("Procesando cola de pendientes...");
        // Procesar elementos uno a uno
    }

    /**
     * initialDelay — espera antes de la primera ejecución.
     * Útil para dar tiempo a que la aplicación arranque completamente.
     */
    @Scheduled(fixedRate = 120_000, initialDelay = 10_000) // Empieza tras 10s
    public void sincronizarCatalogo() {
        log.info("Sincronizando catálogo con ERP...");
    }

    /**
     * Cron — programación avanzada tipo Unix.
     * Formato: segundo minuto hora díaDelMes mes díaDeLaSemana
     */
    @Scheduled(cron = "0 0 2 * * *") // Todos los días a las 2:00 AM
    public void generarReporteDiario() {
        log.info("Generando reporte diario de ventas...");
        // Generar y enviar reporte
    }

    /**
     * Cron con zona horaria.
     */
    @Scheduled(cron = "0 0 9 * * MON-FRI", zone = "Europe/Madrid")
    public void enviarResumenMatutino() {
        log.info("Enviando resumen matutino a gerentes...");
    }

    /**
     * Usar propiedades para configurar el intervalo.
     * Permite cambiar sin recompilar.
     */
    @Scheduled(fixedRateString = "${tarea.sincronizacion.intervalo-ms:300000}")
    public void sincronizarInventario() {
        log.info("Sincronizando inventario...");
    }

    /**
     * Cron desde propiedades — máxima flexibilidad.
     */
    @Scheduled(cron = "${tarea.limpieza.cron:0 0 3 * * SUN}")
    public void limpiarDatosTemporales() {
        log.info("Limpiando datos temporales y archivos huérfanos...");
    }
}
```

---

## 2. Cron Expressions

### Formato: `segundo minuto hora díaMes mes díaSemana`

| Campo | Valores | Caracteres especiales |
|-------|---------|----------------------|
| **Segundo** | 0-59 | `, - * /` |
| **Minuto** | 0-59 | `, - * /` |
| **Hora** | 0-23 | `, - * /` |
| **Día del mes** | 1-31 | `, - * / ? L W` |
| **Mes** | 1-12 o JAN-DEC | `, - * /` |
| **Día de la semana** | 0-7 o SUN-SAT | `, - * / ? L #` |

### Ejemplos prácticos

| Expresión | Descripción |
|-----------|-------------|
| `0 0 * * * *` | Cada hora en punto |
| `0 */15 * * * *` | Cada 15 minutos |
| `0 0 9 * * MON-FRI` | Lunes a viernes a las 9:00 |
| `0 0 2 * * *` | Todos los días a las 2:00 AM |
| `0 0 0 1 * *` | Primer día de cada mes a medianoche |
| `0 0 18 * * FRI` | Cada viernes a las 18:00 |
| `0 0 9,13,18 * * *` | A las 9:00, 13:00 y 18:00 |
| `0 0 0 L * *` | Último día de cada mes |
| `0 0 10 ? * 2#1` | Primer lunes de cada mes a las 10:00 |
| `0 30 10 * * MON` | Cada lunes a las 10:30 |

### Caracteres especiales

| Carácter | Significado | Ejemplo |
|----------|-------------|---------|
| `*` | Todos los valores | `* * * * * *` (cada segundo) |
| `,` | Lista de valores | `0 0 9,12,18 * * *` |
| `-` | Rango | `0 0 9-17 * * *` (9 a 17 h) |
| `/` | Incremento | `0 */10 * * * *` (cada 10 min) |
| `?` | Sin valor específico | Día del mes o día de semana |
| `L` | Último | `0 0 0 L * *` (último día del mes) |
| `W` | Día laborable más cercano | `0 0 0 15W * *` |
| `#` | Enésimo día de la semana | `0 0 0 ? * 5#3` (3er viernes) |

---

## 3. Configuración Avanzada de Scheduling

```java
@Configuration
@EnableScheduling
public class SchedulingConfig implements SchedulingConfigurer {

    /**
     * Configura un thread pool para tareas programadas.
     * Por defecto, Spring usa UN SOLO HILO — las tareas se ejecutan secuencialmente.
     */
    @Override
    public void configureTasks(ScheduledTaskRegistrar taskRegistrar) {
        ThreadPoolTaskScheduler scheduler = new ThreadPoolTaskScheduler();
        scheduler.setPoolSize(5); // 5 hilos para tareas concurrentes
        scheduler.setThreadNamePrefix("scheduled-");
        scheduler.setErrorHandler(throwable ->
                log.error("Error en tarea programada: {}", throwable.getMessage(), throwable));
        scheduler.setWaitForTasksToCompleteOnShutdown(true);
        scheduler.setAwaitTerminationSeconds(30);
        scheduler.initialize();

        taskRegistrar.setTaskScheduler(scheduler);
    }
}
```

### Tarea programada con control de concurrencia

```java
@Component
public class SincronizacionService {

    private final AtomicBoolean enEjecucion = new AtomicBoolean(false);

    /**
     * Evita ejecuciones solapadas si la tarea tarda más que el intervalo.
     */
    @Scheduled(fixedRate = 60_000)
    public void sincronizar() {
        if (!enEjecucion.compareAndSet(false, true)) {
            log.warn("Sincronización anterior aún en curso — saltando esta ejecución");
            return;
        }

        try {
            log.info("Iniciando sincronización...");
            // Lógica de sincronización
            Thread.sleep(90_000); // Simula tarea larga
            log.info("Sincronización completada");
        } catch (Exception e) {
            log.error("Error en sincronización", e);
        } finally {
            enEjecucion.set(false);
        }
    }
}
```

### Programación dinámica (runtime)

```java
@Service
public class TareaDinamicaService {

    private final TaskScheduler taskScheduler;
    private final Map<String, ScheduledFuture<?>> tareasProgramadas = new ConcurrentHashMap<>();

    public TareaDinamicaService(TaskScheduler taskScheduler) {
        this.taskScheduler = taskScheduler;
    }

    /**
     * Programa una tarea en runtime — no necesita anotación.
     */
    public void programarTarea(String id, Runnable tarea, Duration intervalo) {
        cancelarTarea(id); // Cancelar si ya existe

        ScheduledFuture<?> future = taskScheduler.scheduleAtFixedRate(
                tarea, intervalo);

        tareasProgramadas.put(id, future);
        log.info("Tarea '{}' programada cada {}", id, intervalo);
    }

    public void cancelarTarea(String id) {
        ScheduledFuture<?> future = tareasProgramadas.remove(id);
        if (future != null) {
            future.cancel(false);
            log.info("Tarea '{}' cancelada", id);
        }
    }

    public boolean estaActiva(String id) {
        ScheduledFuture<?> future = tareasProgramadas.get(id);
        return future != null && !future.isCancelled();
    }
}
```

---

## 4. @Async — Ejecución Asíncrona

`@Async` ejecuta un método en un **hilo separado**, devolviendo el control inmediatamente al llamador.

### Habilitar async

```java
@Configuration
@EnableAsync
public class AsyncConfig {
}
```

### Uso básico

```java
@Service
public class NotificacionService {

    private static final Logger log = LoggerFactory.getLogger(NotificacionService.class);

    /**
     * Se ejecuta en un hilo separado — no bloquea al llamador.
     * Retorna void — fire-and-forget.
     */
    @Async
    public void enviarEmailBienvenida(String email, String nombre) {
        log.info("[{}] Enviando email de bienvenida a {}",
                Thread.currentThread().getName(), email);

        // Operación lenta — no bloquea al llamador
        emailSender.enviar(email, "Bienvenido " + nombre,
                "Gracias por registrarte en nuestro sistema...");

        log.info("[{}] Email enviado exitosamente a {}",
                Thread.currentThread().getName(), email);
    }

    /**
     * Retorna CompletableFuture — el llamador puede esperar el resultado.
     */
    @Async
    public CompletableFuture<ReporteVentas> generarReporteVentas(
            LocalDate desde, LocalDate hasta) {

        log.info("[{}] Generando reporte de ventas {} - {}",
                Thread.currentThread().getName(), desde, hasta);

        // Operación costosa (consultas a BD, cálculos, etc.)
        ReporteVentas reporte = reporteRepository.generarReporte(desde, hasta);

        return CompletableFuture.completedFuture(reporte);
    }

    /**
     * Múltiples tareas async en paralelo.
     */
    @Async
    public CompletableFuture<List<Producto>> buscarProductosExternos(String query) {
        // Llama a API externa
        return CompletableFuture.completedFuture(
                apiExterna.buscarProductos(query)
        );
    }
}
```

### Composición de tareas async

```java
@Service
public class DashboardService {

    private final NotificacionService notificacionService;
    private final VentasService ventasService;
    private final InventarioService inventarioService;

    public DashboardService(
            NotificacionService notificacionService,
            VentasService ventasService,
            InventarioService inventarioService) {
        this.notificacionService = notificacionService;
        this.ventasService = ventasService;
        this.inventarioService = inventarioService;
    }

    /**
     * Ejecuta múltiples consultas en paralelo y combina resultados.
     * Sin @Async, cada consulta se ejecutaría secuencialmente.
     */
    public DashboardData cargarDashboard() {
        // Lanzar 3 tareas en paralelo
        CompletableFuture<ResumenVentas> ventasFuture =
                ventasService.obtenerResumen(); // async

        CompletableFuture<ResumenInventario> inventarioFuture =
                inventarioService.obtenerResumen(); // async

        CompletableFuture<List<Alerta>> alertasFuture =
                notificacionService.obtenerAlertas(); // async

        // Esperar a que TODAS terminen
        CompletableFuture.allOf(ventasFuture, inventarioFuture, alertasFuture).join();

        // Combinar resultados
        return new DashboardData(
                ventasFuture.join(),
                inventarioFuture.join(),
                alertasFuture.join()
        );
    }
}
```

---

## 5. Configuración del ThreadPool para @Async

```java
@Configuration
@EnableAsync
public class AsyncConfig implements AsyncConfigurer {

    /**
     * Thread pool principal para @Async.
     * Configuración empresarial con parámetros tuneados.
     */
    @Override
    @Bean("taskExecutor")
    public Executor getAsyncExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);        // Hilos mínimos siempre activos
        executor.setMaxPoolSize(20);        // Hilos máximos bajo carga
        executor.setQueueCapacity(100);     // Cola de espera antes de crear más hilos
        executor.setThreadNamePrefix("async-");
        executor.setKeepAliveSeconds(60);   // Tiempo de vida de hilos extra

        // Política cuando la cola está llena
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());

        // Esperar tareas al apagar la aplicación
        executor.setWaitForTasksToCompleteOnShutdown(true);
        executor.setAwaitTerminationSeconds(60);

        executor.initialize();
        return executor;
    }

    /**
     * Thread pool específico para emails (separado del principal).
     */
    @Bean("emailExecutor")
    public Executor emailExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(2);
        executor.setMaxPoolSize(5);
        executor.setQueueCapacity(50);
        executor.setThreadNamePrefix("email-");
        executor.initialize();
        return executor;
    }

    @Override
    public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
        return new CustomAsyncExceptionHandler();
    }
}

// Usar executor específico
@Service
public class EmailService {

    @Async("emailExecutor") // Usa el pool de emails
    public void enviar(String destinatario, String asunto, String cuerpo) {
        // ...
    }
}
```

### Diagrama del ThreadPool

```mermaid
graph TB
    subgraph "ThreadPoolTaskExecutor"
        CORE["Core Pool (5 hilos)<br/>Siempre activos"]
        QUEUE["Queue (100 tareas)<br/>Cola de espera"]
        MAX["Max Pool (20 hilos)<br/>Se crean si la cola está llena"]
        REJECT["RejectedExecutionHandler<br/>CallerRunsPolicy"]
    end

    T1["Tarea 1"] --> CORE
    T2["Tarea 2"] --> CORE
    T6["Tarea 6"] --> QUEUE
    T107["Tarea 107"] --> MAX
    T121["Tarea 121<br/>(cola llena + max pool lleno)"] --> REJECT

    style CORE fill:#4CAF50,color:#fff
    style QUEUE fill:#FF9800,color:#fff
    style MAX fill:#2196F3,color:#fff
    style REJECT fill:#F44336,color:#fff
```

---

## 6. Manejo de Errores en @Async

```java
/**
 * Handler global para excepciones en métodos @Async que retornan void.
 */
public class CustomAsyncExceptionHandler implements AsyncUncaughtExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(CustomAsyncExceptionHandler.class);

    @Override
    public void handleUncaughtException(Throwable ex, Method method, Object... params) {
        log.error("Error no capturado en método async {}.{}(): {}",
                method.getDeclaringClass().getSimpleName(),
                method.getName(),
                ex.getMessage(), ex);

        // Enviar alerta al equipo de operaciones
        // alertaService.enviar("ERROR_ASYNC", ...);
    }
}

// Para métodos que retornan CompletableFuture, manejar con exceptionally
@Service
public class ProcesamientoService {

    @Async
    public CompletableFuture<Resultado> procesar(Datos datos) {
        try {
            Resultado resultado = logicaCompleja(datos);
            return CompletableFuture.completedFuture(resultado);
        } catch (Exception e) {
            return CompletableFuture.failedFuture(e);
        }
    }
}

// El llamador maneja el error
@Service
public class OrquestadorService {

    public void ejecutar() {
        procesamientoService.procesar(datos)
                .thenAccept(resultado -> log.info("Éxito: {}", resultado))
                .exceptionally(error -> {
                    log.error("Error en procesamiento: {}", error.getMessage());
                    return null;
                });
    }
}
```

---

## 7. @Cacheable — Caché de Resultados

`@Cacheable` almacena el resultado de un método y lo devuelve directamente en llamadas futuras con los mismos parámetros.

### Habilitar caching

```java
@Configuration
@EnableCaching
public class CacheConfig {
}
```

### Uso básico

```java
@Service
public class ProductoService {

    private static final Logger log = LoggerFactory.getLogger(ProductoService.class);
    private final ProductoRepository productoRepository;

    public ProductoService(ProductoRepository productoRepository) {
        this.productoRepository = productoRepository;
    }

    /**
     * Primera llamada: ejecuta el método y guarda el resultado en caché.
     * Llamadas siguientes con el mismo ID: devuelve el valor cacheado sin ejecutar.
     */
    @Cacheable(value = "productos", key = "#id")
    public ProductoResponse buscarPorId(Long id) {
        log.info("Consultando BD para producto {} (NO está en caché)", id);
        return productoRepository.findById(id)
                .map(ProductoResponse::from)
                .orElseThrow(() -> new ProductoNoEncontradoException(id));
    }

    /**
     * Caché con clave compuesta.
     */
    @Cacheable(value = "productos-categoria", key = "#categoria + '-' + #pagina")
    public Page<ProductoResponse> buscarPorCategoria(String categoria, int pagina) {
        log.info("Consultando BD para categoría {} página {}", categoria, pagina);
        Pageable pageable = PageRequest.of(pagina, 20);
        return productoRepository.findByCategoria(categoria, pageable)
                .map(ProductoResponse::from);
    }

    /**
     * Caché condicional — solo cachear si el resultado tiene datos.
     */
    @Cacheable(
            value = "productos-busqueda",
            key = "#query",
            condition = "#query.length() > 2",      // No cachear queries muy cortas
            unless = "#result.isEmpty()"             // No cachear resultados vacíos
    )
    public List<ProductoResponse> buscar(String query) {
        return productoRepository.buscar(query).stream()
                .map(ProductoResponse::from)
                .toList();
    }

    /**
     * Caché con SpEL avanzado.
     */
    @Cacheable(
            value = "producto-detalle",
            key = "#root.method.name + '-' + #id",
            sync = true // Evita cache stampede — solo un hilo refresca
    )
    public DetalleProducto obtenerDetalle(Long id) {
        return productoRepository.findDetalleCompleto(id);
    }
}
```

### Diagrama de flujo del caché

```mermaid
graph TD
    A["Llamada a buscarPorId(42)"] --> B{"¿Está en caché?"}
    B -->|"Sí (HIT)"| C["Devolver valor cacheado<br/>(NO ejecuta el método)"]
    B -->|"No (MISS)"| D["Ejecutar método"]
    D --> E["Guardar resultado en caché"]
    E --> F["Devolver resultado"]

    style C fill:#4CAF50,color:#fff
    style D fill:#FF9800,color:#fff
```

---

## 8. @CacheEvict y @CachePut

### @CacheEvict — Invalidar caché

```java
@Service
public class ProductoService {

    /**
     * Invalida la entrada específica del caché cuando se actualiza un producto.
     */
    @CacheEvict(value = "productos", key = "#id")
    @Transactional
    public ProductoResponse actualizar(Long id, ProductoRequest request) {
        Producto producto = productoRepository.findById(id)
                .orElseThrow(() -> new ProductoNoEncontradoException(id));

        producto.setNombre(request.nombre());
        producto.setPrecio(request.precio());
        producto.setCategoria(request.categoria());

        return ProductoResponse.from(productoRepository.save(producto));
    }

    /**
     * Invalida TODAS las entradas del caché de productos.
     */
    @CacheEvict(value = "productos", allEntries = true)
    @Transactional
    public void importarCatalogo(List<ProductoRequest> productos) {
        // Importación masiva — invalidar todo el caché
        productos.forEach(p -> productoRepository.save(Producto.from(p)));
        log.info("Catálogo importado: {} productos. Caché invalidado.", productos.size());
    }

    /**
     * Invalida al salir del método (beforeInvocation = false, default).
     * Si el método falla, NO se invalida.
     */
    @CacheEvict(value = "productos", key = "#id", beforeInvocation = false)
    @Transactional
    public void eliminar(Long id) {
        productoRepository.deleteById(id);
    }

    /**
     * Invalida ANTES de ejecutar — aunque falle, se limpia el caché.
     */
    @CacheEvict(value = {"productos", "productos-categoria"}, allEntries = true, beforeInvocation = true)
    @Transactional
    public void reconstruirIndice() {
        // Operación pesada que puede fallar
    }
}
```

### @CachePut — Actualizar caché sin saltarlo

```java
@Service
public class ProductoService {

    /**
     * @CachePut SIEMPRE ejecuta el método y actualiza el caché.
     * A diferencia de @Cacheable, nunca devuelve el valor cacheado directamente.
     */
    @CachePut(value = "productos", key = "#result.id()")
    @Transactional
    public ProductoResponse crear(ProductoRequest request) {
        Producto producto = Producto.builder()
                .nombre(request.nombre())
                .precio(request.precio())
                .categoria(request.categoria())
                .build();

        Producto guardado = productoRepository.save(producto);
        return ProductoResponse.from(guardado); // Se guarda en caché
    }
}
```

### @Caching — Múltiples operaciones de caché

```java
@Caching(
        cacheable = @Cacheable(value = "productos", key = "#id"),
        evict = {
                @CacheEvict(value = "productos-categoria", allEntries = true),
                @CacheEvict(value = "productos-busqueda", allEntries = true)
        }
)
public ProductoResponse buscarYActualizarEstadisticas(Long id) {
    // Cachear el resultado y limpiar cachés relacionados
    return productoRepository.findById(id)
            .map(ProductoResponse::from)
            .orElseThrow();
}
```

### Comparativa

| Anotación | ¿Ejecuta el método? | ¿Lee del caché? | ¿Escribe en caché? |
|-----------|---------------------|-----------------|---------------------|
| `@Cacheable` | Solo en MISS | Sí | Sí (en MISS) |
| `@CachePut` | Siempre | No | Siempre |
| `@CacheEvict` | Siempre | No | No (elimina) |

---

## 9. Configuración de Proveedores de Caché

### ConcurrentMapCacheManager (desarrollo)

```java
@Configuration
@EnableCaching
@Profile("dev")
public class DevCacheConfig {

    @Bean
    public CacheManager cacheManager() {
        return new ConcurrentMapCacheManager("productos", "productos-categoria", "productos-busqueda");
    }
}
```

### Caffeine (producción — en memoria)

```xml
<dependency>
    <groupId>com.github.ben-manes.caffeine</groupId>
    <artifactId>caffeine</artifactId>
</dependency>
```

```java
@Configuration
@EnableCaching
@Profile("prod")
public class ProdCacheConfig {

    @Bean
    public CacheManager cacheManager() {
        CaffeineCacheManager manager = new CaffeineCacheManager();
        manager.setCaffeine(Caffeine.newBuilder()
                .maximumSize(10_000)          // Máximo 10,000 entradas
                .expireAfterWrite(Duration.ofMinutes(30))  // TTL 30 min
                .recordStats()                // Métricas habilitadas
        );
        return manager;
    }

    // Cachés con configuración individual
    @Bean
    public CacheManager cacheManagerCustom() {
        SimpleCacheManager manager = new SimpleCacheManager();
        manager.setCaches(List.of(
                buildCache("productos", 5000, Duration.ofHours(1)),
                buildCache("productos-categoria", 500, Duration.ofMinutes(15)),
                buildCache("productos-busqueda", 1000, Duration.ofMinutes(5))
        ));
        return manager;
    }

    private CaffeineCache buildCache(String nombre, int maxSize, Duration ttl) {
        return new CaffeineCache(nombre, Caffeine.newBuilder()
                .maximumSize(maxSize)
                .expireAfterWrite(ttl)
                .recordStats()
                .build());
    }
}
```

### Redis (producción — distribuido)

```java
@Configuration
@EnableCaching
@Profile("prod")
public class RedisCacheConfig {

    @Bean
    public CacheManager cacheManager(RedisConnectionFactory connectionFactory) {
        RedisCacheConfiguration defaultConfig = RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(30))
                .serializeValuesWith(
                        RedisSerializationContext.SerializationPair
                                .fromSerializer(new GenericJackson2JsonRedisSerializer()))
                .disableCachingNullValues();

        return RedisCacheManager.builder(connectionFactory)
                .cacheDefaults(defaultConfig)
                .withCacheConfiguration("productos",
                        defaultConfig.entryTtl(Duration.ofHours(1)))
                .withCacheConfiguration("productos-busqueda",
                        defaultConfig.entryTtl(Duration.ofMinutes(5)))
                .build();
    }
}
```

---

## 10. Errores Comunes en Entrevistas

| Error | Realidad |
|-------|---------|
| "@Scheduled ejecuta en hilos paralelos por defecto" | No — por defecto usa **un solo hilo**. Hay que configurar un pool |
| "@Async funciona con llamadas internas (this.método())" | No — tiene la misma limitación de **self-invocation** que AOP |
| "@Cacheable cachea null" | Por defecto sí. Usa `unless = "#result == null"` para evitarlo |
| "fixedRate y fixedDelay son iguales" | fixedRate mide desde el **inicio**; fixedDelay desde el **fin** de la ejecución anterior |
| "@CachePut y @Cacheable son iguales" | @CachePut **siempre** ejecuta el método; @Cacheable solo en cache miss |
| "@Async hace que el método retorne inmediatamente" | Solo si retorna `void` o `CompletableFuture`. Si retorna otro tipo, no tiene sentido |

---

## 11. Ejercicios

### Ejercicio 1: Sistema de Tareas

Crear un sistema con:
- Tarea `@Scheduled` que limpie sesiones expiradas cada 5 minutos
- Tarea con cron que genere un reporte cada lunes a las 8:00 AM
- Configurar un pool de 3 hilos para scheduling

### Ejercicio 2: Procesamiento Asíncrono

Crear un `ImportacionService` que:
- Reciba una lista de 1000 productos
- Los procese en lotes de 100 usando `@Async`
- Espere a que todos terminen con `CompletableFuture.allOf()`
- Retorne un resumen con éxitos y errores

### Ejercicio 3: Caché Multi-nivel

Implementar:
- `@Cacheable` para `buscarPorId()`, `buscarPorCategoria()` y `buscar()`
- `@CacheEvict` en `actualizar()` y `eliminar()`
- `@CachePut` en `crear()`
- Configurar Caffeine con TTL diferente por caché

---

## 12. FAQ

**P: ¿@Scheduled y @Async pueden combinarse?**
R: No directamente en el mismo método. Pero un método `@Scheduled` puede llamar a un método `@Async` de otro bean.

**P: ¿Qué pasa si una tarea @Scheduled lanza una excepción?**
R: La tarea se vuelve a programar normalmente. La excepción se loguea pero no detiene el scheduler.

**P: ¿@Cacheable funciona con métodos que no tienen parámetros?**
R: Sí. Se usa una clave especial `SimpleKey.EMPTY`.

**P: ¿Cómo invalidar todo el caché al reiniciar?**
R: Con `ConcurrentMapCacheManager` se limpia automáticamente. Con Redis, el caché persiste entre reinicios (se puede configurar TTL).

---

## Checklist de Aprendizaje

- [ ] Configurar `@EnableScheduling` y usar `@Scheduled`
- [ ] Escribir expresiones cron para Spring
- [ ] Diferenciar `fixedRate` de `fixedDelay`
- [ ] Configurar pool de hilos para scheduling
- [ ] Usar `@Async` con `void` y `CompletableFuture`
- [ ] Configurar `ThreadPoolTaskExecutor` para async
- [ ] Manejar errores en métodos async
- [ ] Usar `@Cacheable`, `@CacheEvict`, `@CachePut`
- [ ] Configurar Caffeine y Redis como proveedores de caché
- [ ] Entender la limitación de self-invocation en @Async y @Cacheable

---

> **Anterior:** [06 - AOP](./06-aop.md) · **Siguiente:** [08 - Validación](./08-validation.md)
