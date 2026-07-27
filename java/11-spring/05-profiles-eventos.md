# 05 — Profiles y Eventos en Spring

> **Spring Framework 6.x · Java 21**
> Gestión de ambientes con `@Profile` y sistema de eventos con `ApplicationEvent`.

---

## Tabla de Contenidos

1. [¿Qué son los Profiles?](#1-qué-son-los-profiles)
2. [@Profile en beans](#2-profile-en-beans)
3. [Activar profiles](#3-activar-profiles)
4. [Profiles en propiedades](#4-profiles-en-propiedades)
5. [Sistema de eventos en Spring](#5-sistema-de-eventos-en-spring)
6. [Eventos personalizados](#6-eventos-personalizados)
7. [@EventListener](#7-eventlistener)
8. [Eventos asíncronos](#8-eventos-asíncronos)
9. [Eventos del ciclo de vida](#9-eventos-del-ciclo-de-vida)
10. [Errores comunes en entrevistas](#10-errores-comunes-en-entrevistas)
11. [Ejercicios](#11-ejercicios)
12. [FAQ](#12-faq)

---

## 1. ¿Qué son los Profiles?

Los **profiles** permiten registrar beans y configuraciones condicionalmente según el **ambiente de ejecución** (desarrollo, testing, producción, etc.).

```mermaid
graph LR
    subgraph "Profiles"
        DEV["dev<br/>H2 en memoria<br/>logs DEBUG<br/>mock services"]
        TEST["test<br/>Testcontainers<br/>datos de prueba"]
        STAGING["staging<br/>BD staging<br/>servicios reales<br/>logs INFO"]
        PROD["prod<br/>BD producción<br/>monitoreo<br/>logs WARN"]
    end

    APP["Aplicación Spring"] -->|"spring.profiles.active=dev"| DEV
    APP -->|"spring.profiles.active=test"| TEST
    APP -->|"spring.profiles.active=staging"| STAGING
    APP -->|"spring.profiles.active=prod"| PROD
```

---

## 2. @Profile en Beans

`@Profile` condiciona la creación de un bean al perfil activo.

```java
// INTERFAZ común
public interface AlmacenamientoService {
    String guardar(byte[] datos, String nombre);
    byte[] recuperar(String clave);
    void eliminar(String clave);
}

// Implementación para DESARROLLO — sistema de archivos local
@Service
@Profile("dev")
public class LocalAlmacenamientoService implements AlmacenamientoService {

    private final Path directorio;

    public LocalAlmacenamientoService(@Value("${storage.local.path:/tmp/dev-storage}") String path) {
        this.directorio = Path.of(path);
    }

    @PostConstruct
    public void inicializar() throws IOException {
        Files.createDirectories(directorio);
        log.info("[DEV] Almacenamiento local configurado en: {}", directorio);
    }

    @Override
    public String guardar(byte[] datos, String nombre) {
        try {
            Path archivo = directorio.resolve(nombre);
            Files.write(archivo, datos);
            log.debug("[DEV] Archivo guardado: {}", archivo);
            return archivo.toString();
        } catch (IOException e) {
            throw new AlmacenamientoException("Error guardando archivo", e);
        }
    }

    @Override
    public byte[] recuperar(String clave) {
        try {
            return Files.readAllBytes(Path.of(clave));
        } catch (IOException e) {
            throw new AlmacenamientoException("Archivo no encontrado: " + clave, e);
        }
    }

    @Override
    public void eliminar(String clave) {
        try {
            Files.deleteIfExists(Path.of(clave));
        } catch (IOException e) {
            throw new AlmacenamientoException("Error eliminando archivo", e);
        }
    }
}

// Implementación para PRODUCCIÓN — Amazon S3
@Service
@Profile("prod")
public class S3AlmacenamientoService implements AlmacenamientoService {

    private final S3Client s3Client;
    private final String bucketName;

    public S3AlmacenamientoService(
            S3Client s3Client,
            @Value("${storage.s3.bucket}") String bucketName) {
        this.s3Client = s3Client;
        this.bucketName = bucketName;
    }

    @PostConstruct
    public void verificar() {
        // Verificar que el bucket existe
        s3Client.headBucket(HeadBucketRequest.builder().bucket(bucketName).build());
        log.info("[PROD] Almacenamiento S3 configurado: bucket={}", bucketName);
    }

    @Override
    public String guardar(byte[] datos, String nombre) {
        s3Client.putObject(
                PutObjectRequest.builder()
                        .bucket(bucketName)
                        .key(nombre)
                        .build(),
                RequestBody.fromBytes(datos)
        );
        return "s3://%s/%s".formatted(bucketName, nombre);
    }

    @Override
    public byte[] recuperar(String clave) {
        ResponseInputStream<GetObjectResponse> response = s3Client.getObject(
                GetObjectRequest.builder()
                        .bucket(bucketName)
                        .key(clave)
                        .build()
        );
        try {
            return response.readAllBytes();
        } catch (IOException e) {
            throw new AlmacenamientoException("Error leyendo de S3: " + clave, e);
        }
    }

    @Override
    public void eliminar(String clave) {
        s3Client.deleteObject(
                DeleteObjectRequest.builder()
                        .bucket(bucketName)
                        .key(clave)
                        .build()
        );
    }
}
```

### @Profile en @Configuration

```java
@Configuration
@Profile("dev")
public class DevConfig {

    @Bean
    public DataSource dataSource() {
        // H2 en memoria para desarrollo
        return new EmbeddedDatabaseBuilder()
                .setType(EmbeddedDatabaseType.H2)
                .addScript("schema.sql")
                .addScript("datos-prueba.sql")
                .build();
    }

    @Bean
    public JavaMailSender mailSender() {
        // Mock de mail para desarrollo — escribe en consola
        return new MockJavaMailSender();
    }
}

@Configuration
@Profile("prod")
public class ProdConfig {

    @Bean
    public DataSource dataSource(
            @Value("${db.url}") String url,
            @Value("${db.username}") String username,
            @Value("${db.password}") String password) {

        HikariConfig config = new HikariConfig();
        config.setJdbcUrl(url);
        config.setUsername(username);
        config.setPassword(password);
        config.setMaximumPoolSize(30);
        config.setMinimumIdle(10);
        return new HikariDataSource(config);
    }
}
```

### Expresiones de profile

```java
// Negación — todos los perfiles EXCEPTO producción
@Profile("!prod")
public class MockEmailService implements EmailService { }

// OR — desarrollo O testing
@Profile({"dev", "test"})
public class DatosInicializador { }

// AND — staging Y con feature flag activado
@Profile("staging & feature-nuevo-motor")
public class NuevoMotorBusqueda { }

// Combinación compleja
@Profile("(dev | test) & !legacy")
public class ModernoService { }
```

---

## 3. Activar Profiles

### Métodos para activar profiles

| Método | Ejemplo | Prioridad |
|--------|---------|-----------|
| **Variable de entorno** | `SPRING_PROFILES_ACTIVE=prod` | Alta |
| **Argumento JVM** | `-Dspring.profiles.active=prod` | Alta |
| **Argumento de línea de comandos** | `--spring.profiles.active=prod` | Más alta |
| **application.properties** | `spring.profiles.active=dev` | Media |
| **Programáticamente** | `SpringApplication.setAdditionalProfiles()` | Media |

```java
// Activación programática
@SpringBootApplication
public class Aplicacion {
    public static void main(String[] args) {
        SpringApplication app = new SpringApplication(Aplicacion.class);

        // Activar profiles basado en lógica
        if (System.getenv("KUBERNETES_SERVICE_HOST") != null) {
            app.setAdditionalProfiles("prod", "kubernetes");
        } else {
            app.setAdditionalProfiles("dev");
        }

        app.run(args);
    }
}
```

### Profile por defecto

```java
// Se activa solo si NINGÚN otro profile está activo
@Profile("default")
@Service
public class DefaultNotificacionService implements NotificacionService {
    @Override
    public void enviar(String destinatario, String mensaje) {
        log.info("[DEFAULT] Notificación para {}: {}", destinatario, mensaje);
    }
}
```

---

## 4. Profiles en Propiedades

```yaml
# application.yml — propiedades comunes a todos los perfiles
spring:
  application:
    name: sistema-empresarial

logging:
  level:
    root: INFO

---
# application-dev.yml
spring:
  config:
    activate:
      on-profile: dev

  datasource:
    url: jdbc:h2:mem:devdb
    driver-class-name: org.h2.Driver
  h2:
    console:
      enabled: true

logging:
  level:
    com.empresa: DEBUG
    org.springframework: DEBUG

---
# application-prod.yml
spring:
  config:
    activate:
      on-profile: prod

  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:5432/produccion
    username: ${DB_USER}
    password: ${DB_PASSWORD}
    hikari:
      maximum-pool-size: 30

logging:
  level:
    com.empresa: WARN
    org.springframework: WARN

server:
  port: 8443
  ssl:
    enabled: true
```

---

## 5. Sistema de Eventos en Spring

Spring tiene un sistema de **publicación/suscripción** de eventos basado en el patrón Observer.

```mermaid
graph LR
    P["Publisher<br/>(publica evento)"] --> EB["ApplicationEventMulticaster<br/>(bus de eventos)"]
    EB --> L1["Listener 1<br/>@EventListener"]
    EB --> L2["Listener 2<br/>@EventListener"]
    EB --> L3["Listener 3<br/>@EventListener"]

    style EB fill:#FF9800,color:#fff
```

### Beneficios

| Beneficio | Descripción |
|-----------|-------------|
| **Desacoplamiento** | El publicador no conoce a los suscriptores |
| **Extensibilidad** | Agregar listeners sin modificar código existente |
| **Separación de concerns** | Cada listener maneja una responsabilidad |
| **Transaccionalidad** | Se puede vincular a fases de transacción |

---

## 6. Eventos Personalizados

### Definir un evento

```java
/**
 * Evento de dominio: se publica cuando se crea un nuevo pedido.
 * Usa record para inmutabilidad (Java 21).
 */
public record PedidoCreado(
        Long pedidoId,
        Long clienteId,
        BigDecimal total,
        List<Long> productosIds,
        Instant timestamp
) {
    // Constructor compacto con validación
    public PedidoCreado {
        Objects.requireNonNull(pedidoId, "pedidoId no puede ser null");
        Objects.requireNonNull(clienteId, "clienteId no puede ser null");
        if (total.compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("El total debe ser positivo");
        }
        if (timestamp == null) {
            timestamp = Instant.now();
        }
    }
}

/**
 * Evento: el pago de un pedido fue procesado.
 */
public record PagoProcesado(
        Long pedidoId,
        String transaccionId,
        BigDecimal monto,
        String metodoPago,
        EstadoPago estado,
        Instant timestamp
) {
    public PagoProcesado {
        if (timestamp == null) timestamp = Instant.now();
    }
}

/**
 * Evento: un usuario se registró en el sistema.
 */
public record UsuarioRegistrado(
        Long usuarioId,
        String email,
        String nombre,
        String plan,
        Instant timestamp
) {}
```

### Publicar eventos

```java
@Service
public class PedidoService {

    private final PedidoRepository pedidoRepository;
    private final ApplicationEventPublisher eventPublisher;

    public PedidoService(
            PedidoRepository pedidoRepository,
            ApplicationEventPublisher eventPublisher) {
        this.pedidoRepository = pedidoRepository;
        this.eventPublisher = eventPublisher;
    }

    @Transactional
    public PedidoResponse crearPedido(PedidoRequest request) {
        // 1. Crear y guardar el pedido
        Pedido pedido = Pedido.builder()
                .clienteId(request.clienteId())
                .items(request.items().stream()
                        .map(this::crearItem)
                        .toList())
                .total(calcularTotal(request.items()))
                .estado(EstadoPedido.CREADO)
                .fechaCreacion(LocalDateTime.now())
                .build();

        Pedido guardado = pedidoRepository.save(pedido);

        // 2. Publicar evento — los listeners reaccionan de forma desacoplada
        eventPublisher.publishEvent(new PedidoCreado(
                guardado.getId(),
                guardado.getClienteId(),
                guardado.getTotal(),
                guardado.getItems().stream().map(Item::getProductoId).toList(),
                Instant.now()
        ));

        log.info("Pedido {} creado y evento publicado", guardado.getId());

        return PedidoResponse.from(guardado);
    }
}
```

---

## 7. @EventListener

`@EventListener` marca un método como suscriptor de eventos.

```java
/**
 * Listener: envía email de confirmación cuando se crea un pedido.
 */
@Component
public class EmailPedidoListener {

    private final EmailService emailService;
    private final ClienteRepository clienteRepository;

    public EmailPedidoListener(EmailService emailService, ClienteRepository clienteRepository) {
        this.emailService = emailService;
        this.clienteRepository = clienteRepository;
    }

    @EventListener
    public void alCrearPedido(PedidoCreado evento) {
        Cliente cliente = clienteRepository.findById(evento.clienteId())
                .orElseThrow();

        emailService.enviar(
                cliente.getEmail(),
                "Confirmación de pedido #%d".formatted(evento.pedidoId()),
                "Gracias por tu compra. Total: $%s".formatted(evento.total())
        );

        log.info("Email de confirmación enviado para pedido {}", evento.pedidoId());
    }
}

/**
 * Listener: actualiza el inventario cuando se crea un pedido.
 */
@Component
public class InventarioPedidoListener {

    private final InventarioService inventarioService;

    public InventarioPedidoListener(InventarioService inventarioService) {
        this.inventarioService = inventarioService;
    }

    @EventListener
    public void alCrearPedido(PedidoCreado evento) {
        evento.productosIds().forEach(productoId ->
                inventarioService.reducirStock(productoId, 1)
        );

        log.info("Inventario actualizado para pedido {} ({} productos)",
                evento.pedidoId(), evento.productosIds().size());
    }
}

/**
 * Listener: registra auditoría para todo evento de pedido.
 */
@Component
public class AuditoriaPedidoListener {

    private final AuditoriaRepository auditoriaRepository;

    public AuditoriaPedidoListener(AuditoriaRepository auditoriaRepository) {
        this.auditoriaRepository = auditoriaRepository;
    }

    @EventListener
    public void alCrearPedido(PedidoCreado evento) {
        auditoriaRepository.save(new RegistroAuditoria(
                "PEDIDO_CREADO",
                "Pedido #%d creado por cliente %d. Total: %s".formatted(
                        evento.pedidoId(), evento.clienteId(), evento.total()),
                evento.timestamp()
        ));
    }

    @EventListener
    public void alProcesarPago(PagoProcesado evento) {
        auditoriaRepository.save(new RegistroAuditoria(
                "PAGO_PROCESADO",
                "Pago %s para pedido #%d. Estado: %s".formatted(
                        evento.transaccionId(), evento.pedidoId(), evento.estado()),
                evento.timestamp()
        ));
    }
}
```

### @EventListener con condiciones

```java
@Component
public class AlertaPedidoListener {

    private final NotificacionService notificacionService;

    public AlertaPedidoListener(NotificacionService notificacionService) {
        this.notificacionService = notificacionService;
    }

    // Solo se ejecuta si el total es mayor a 5000
    @EventListener(condition = "#evento.total().compareTo(T(java.math.BigDecimal).valueOf(5000)) > 0")
    public void alCrearPedidoGrande(PedidoCreado evento) {
        notificacionService.enviarAlerta(
                "PEDIDO_GRANDE",
                "Pedido #%d con total de $%s requiere aprobación".formatted(
                        evento.pedidoId(), evento.total())
        );
    }
}
```

### Encadenar eventos (retorno)

```java
@Component
public class ProcesoPedidoListener {

    // El valor de retorno se publica como NUEVO evento
    @EventListener
    public PagoProcesado alCrearPedido(PedidoCreado evento) {
        // Procesar el pago automáticamente
        ResultadoPago resultado = procesarPago(evento);

        // Este objeto se publica automáticamente como evento
        return new PagoProcesado(
                evento.pedidoId(),
                resultado.transaccionId(),
                evento.total(),
                "TARJETA",
                resultado.estado(),
                Instant.now()
        );
    }
}
```

---

## 8. Eventos Asíncronos

Por defecto, los eventos son **síncronos** (bloquean al publicador). Para procesamiento asíncrono:

### Habilitar async

```java
@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean("eventExecutor")
    public Executor eventExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(4);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(50);
        executor.setThreadNamePrefix("event-");
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        executor.initialize();
        return executor;
    }
}
```

### Listener asíncrono

```java
@Component
public class ReportePedidoListener {

    private final ReporteService reporteService;

    public ReportePedidoListener(ReporteService reporteService) {
        this.reporteService = reporteService;
    }

    /**
     * Se ejecuta en un hilo separado — no bloquea al publicador.
     * Ideal para operaciones lentas como generar reportes o enviar emails.
     */
    @Async("eventExecutor")
    @EventListener
    public void alCrearPedido(PedidoCreado evento) {
        log.info("[{}] Generando reporte para pedido {}",
                Thread.currentThread().getName(), evento.pedidoId());

        // Operación costosa — no bloquea el flujo principal
        reporteService.generarReportePedido(evento.pedidoId());

        log.info("[{}] Reporte generado para pedido {}",
                Thread.currentThread().getName(), evento.pedidoId());
    }
}
```

### Comparativa: síncrono vs asíncrono

```mermaid
graph TB
    subgraph "Síncrono (default)"
        S1["crearPedido()"] --> S2["Listener 1: email"]
        S2 --> S3["Listener 2: inventario"]
        S3 --> S4["Listener 3: auditoría"]
        S4 --> S5["Respuesta al cliente"]
    end

    subgraph "Asíncrono (@Async)"
        A1["crearPedido()"] --> A2["Respuesta al cliente"]
        A1 -.-> A3["Hilo 1: email"]
        A1 -.-> A4["Hilo 2: inventario"]
        A1 -.-> A5["Hilo 3: auditoría"]
    end
```

| Aspecto | Síncrono | Asíncrono |
|---------|---------|-----------|
| **Bloquea al publicador** | Sí | No |
| **Orden de ejecución** | Secuencial | No garantizado |
| **Transacción** | Misma transacción | Transacción separada |
| **Manejo de errores** | Propaga al publicador | Necesita handler separado |
| **Uso** | Operaciones críticas | Operaciones no críticas / lentas |

---

## 9. Eventos del Ciclo de Vida

Spring publica eventos del ciclo de vida de la aplicación.

```java
@Component
public class AppLifecycleListener {

    /**
     * Se ejecuta cuando el contexto está completamente inicializado
     * pero ANTES de procesar requests HTTP.
     */
    @EventListener
    public void onContextRefreshed(ContextRefreshedEvent event) {
        log.info("Contexto inicializado con {} beans",
                event.getApplicationContext().getBeanDefinitionCount());
    }

    /**
     * Se ejecuta cuando la aplicación está LISTA para recibir requests.
     * Ideal para verificaciones finales.
     */
    @EventListener
    public void onApplicationReady(ApplicationReadyEvent event) {
        log.info("Aplicación lista en el puerto {}",
                event.getApplicationContext()
                        .getEnvironment()
                        .getProperty("server.port", "8080"));
    }

    /**
     * Se ejecuta cuando la aplicación arrancó exitosamente.
     */
    @EventListener
    public void onApplicationStarted(ApplicationStartedEvent event) {
        Duration duracion = event.getTimeTaken();
        log.info("Aplicación arrancada en {} ms", duracion.toMillis());
    }

    /**
     * Se ejecuta si la aplicación falla al arrancar.
     */
    @EventListener
    public void onApplicationFailed(ApplicationFailedEvent event) {
        log.error("La aplicación falló al arrancar", event.getException());
    }

    /**
     * Se ejecuta cuando el contexto se está cerrando (shutdown).
     */
    @EventListener
    public void onContextClosed(ContextClosedEvent event) {
        log.info("Aplicación cerrándose — liberando recursos...");
    }
}
```

### Eventos transaccionales

```java
@Component
public class TransaccionalListener {

    /**
     * Se ejecuta DESPUÉS de que la transacción se confirme (commit).
     * Garantiza que el pedido ya está en la base de datos.
     */
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void despuesDelCommit(PedidoCreado evento) {
        // Seguro enviar notificaciones — el pedido ya existe en BD
        log.info("Pedido {} confirmado en BD — enviando notificación", evento.pedidoId());
    }

    /**
     * Se ejecuta si la transacción hace rollback.
     * Útil para compensaciones o alertas.
     */
    @TransactionalEventListener(phase = TransactionPhase.AFTER_ROLLBACK)
    public void despuesDelRollback(PedidoCreado evento) {
        log.warn("Pedido {} falló — transacción revertida", evento.pedidoId());
    }

    /**
     * Se ejecuta antes del commit — aún puede fallar la transacción.
     */
    @TransactionalEventListener(phase = TransactionPhase.BEFORE_COMMIT)
    public void antesDelCommit(PedidoCreado evento) {
        // Validaciones finales antes de confirmar
    }
}
```

---

## 10. Errores Comunes en Entrevistas

| Error | Realidad |
|-------|---------|
| "Los profiles solo sirven para dev/prod" | Se pueden crear profiles para cualquier propósito: features, regiones, clientes |
| "@Profile impide usar el bean manualmente" | @Profile solo afecta al **registro automático** en el contenedor |
| "Los eventos de Spring son asíncronos por defecto" | Son **síncronos** por defecto — necesitas `@Async` explícitamente |
| "@TransactionalEventListener siempre ejecuta" | Por defecto solo se ejecuta si hay una transacción activa |
| "Los eventos de Spring reemplazan a los message brokers" | Los eventos son **intra-proceso**; para comunicación entre servicios se necesitan brokers (Kafka, RabbitMQ) |
| "Los perfiles se excluyen mutuamente" | Se pueden activar **múltiples perfiles** simultáneamente |

---

## 11. Ejercicios

### Ejercicio 1: Profiles para Ambientes

Crear:
- Una interfaz `CacheService` con métodos `get()`, `put()`, `evict()`
- Implementación `@Profile("dev")` con `ConcurrentHashMap`
- Implementación `@Profile("prod")` con Redis (simulado)
- Un `@RestController` que use la interfaz

### Ejercicio 2: Sistema de Eventos de Dominio

Implementar un flujo completo:
1. `UsuarioRegistrado` (evento)
2. Listener que envíe email de bienvenida
3. Listener que cree un perfil por defecto
4. Listener asíncrono que notifique al equipo de marketing

### Ejercicio 3: Eventos Transaccionales

Crear un servicio de transferencia bancaria que:
1. Publique `TransferenciaRealizada` dentro de `@Transactional`
2. Un `@TransactionalEventListener(AFTER_COMMIT)` que envíe notificación
3. Un `@TransactionalEventListener(AFTER_ROLLBACK)` que registre el fallo

---

## 12. FAQ

**P: ¿Puedo activar un profile condicionalmente en runtime?**
R: Sí, con `ConfigurableEnvironment.addActiveProfile()` antes de que el contexto se refresque, o programáticamente en `main()`.

**P: ¿Los listeners de eventos tienen orden?**
R: Sí, usa `@Order(n)` para controlar el orden de ejecución de listeners síncronos.

**P: ¿Qué pasa si un listener async lanza una excepción?**
R: No afecta al publicador. Configura un `AsyncUncaughtExceptionHandler` para manejar errores.

**P: ¿Se puede usar @TransactionalEventListener sin @Transactional?**
R: Por defecto no se ejecuta. Usa `fallbackExecution = true` para ejecutar aunque no haya transacción.

---

## Checklist de Aprendizaje

- [ ] Usar `@Profile` para condicionar beans por ambiente
- [ ] Activar profiles por variable de entorno, JVM arg o properties
- [ ] Usar expresiones de profile (`!`, `&`, `|`)
- [ ] Crear eventos de dominio personalizados
- [ ] Publicar eventos con `ApplicationEventPublisher`
- [ ] Escuchar eventos con `@EventListener`
- [ ] Configurar eventos asíncronos con `@Async`
- [ ] Usar `@TransactionalEventListener` para vincular a transacciones
- [ ] Conocer los eventos del ciclo de vida de la aplicación

---

> **Anterior:** [04 - ApplicationContext](./04-application-context.md) · **Siguiente:** [06 - AOP](./06-aop.md)
