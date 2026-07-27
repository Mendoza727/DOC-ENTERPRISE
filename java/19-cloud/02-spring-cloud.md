# Spring Cloud: Ecosistema de Microservicios

## Tabla de Contenidos

- [Introduccion a Spring Cloud](#introduccion-a-spring-cloud)
- [Spring Cloud Config](#spring-cloud-config)
- [Spring Cloud Gateway](#spring-cloud-gateway)
- [Service Discovery con Eureka](#service-discovery-con-eureka)
- [Resilience4j: Tolerancia a Fallos](#resilience4j-tolerancia-a-fallos)
- [OpenFeign: Clientes HTTP Declarativos](#openfeign-clientes-http-declarativos)
- [Trazabilidad Distribuida](#trazabilidad-distribuida)
- [Arquitectura Completa](#arquitectura-completa)
- [Ejercicios](#ejercicios)
- [FAQ](#faq)

---

## Introduccion a Spring Cloud

Spring Cloud proporciona herramientas para construir sistemas distribuidos sobre Spring Boot. Implementa patrones comunes como configuracion centralizada, service discovery, circuit breaker y API gateway.

### Componentes Principales

```mermaid
graph TD
    CLIENT[Cliente] --> GW[Spring Cloud Gateway]
    GW --> |Service Discovery| EUR[Eureka Server]
    GW --> SVC1[Servicio Pedidos]
    GW --> SVC2[Servicio Productos]
    GW --> SVC3[Servicio Usuarios]

    SVC1 --> EUR
    SVC2 --> EUR
    SVC3 --> EUR

    SVC1 --> |Feign Client| SVC2
    SVC1 --> |Feign Client| SVC3

    CFG[Config Server] --> |Configuracion| SVC1
    CFG --> |Configuracion| SVC2
    CFG --> |Configuracion| SVC3
    CFG --> |Configuracion| GW

    SVC1 --> |Resilience4j| CB[Circuit Breaker]

    style GW fill:#FF9800,color:white
    style EUR fill:#4CAF50,color:white
    style CFG fill:#2196F3,color:white
```

### Tabla de Versiones

| Spring Cloud | Spring Boot | Java Minimo |
|-------------|-------------|-------------|
| 2023.0.x (Leyton) | 3.2.x | 17 |
| 2024.0.x | 3.3.x - 3.4.x | 17 |

### BOM (Bill of Materials)

```xml
<!-- pom.xml del proyecto padre -->
<properties>
    <java.version>21</java.version>
    <spring-cloud.version>2024.0.0</spring-cloud.version>
</properties>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>${spring-cloud.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

---

## Spring Cloud Config

Servidor de configuracion centralizada que permite gestionar la configuracion de todos los microservicios desde un repositorio Git.

### Config Server

```xml
<!-- pom.xml del Config Server -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-config-server</artifactId>
</dependency>
```

```java
// Clase principal del Config Server
@SpringBootApplication
@EnableConfigServer  // Habilita el servidor de configuracion
public class ConfigServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(ConfigServerApplication.class, args);
    }
}
```

```yaml
# application.yml del Config Server
server:
  port: 8888

spring:
  cloud:
    config:
      server:
        git:
          uri: https://github.com/mi-org/config-repo
          default-label: main
          search-paths: '{application}'  # Busca en carpeta con nombre del servicio
          clone-on-start: true
        # Alternativa: configuracion desde el filesystem
        # native:
        #   search-locations: classpath:/config
  # profiles:
  #   active: native  # Para usar filesystem en vez de Git
```

### Estructura del Repositorio de Configuracion

```
config-repo/
├── application.yml          # Configuracion compartida por todos
├── servicio-pedidos/
│   ├── application.yml      # Configuracion base del servicio
│   ├── application-dev.yml  # Override para desarrollo
│   └── application-prod.yml # Override para produccion
├── servicio-productos/
│   ├── application.yml
│   └── application-prod.yml
└── servicio-usuarios/
    └── application.yml
```

```yaml
# config-repo/application.yml (compartida)
management:
  endpoints:
    web:
      exposure:
        include: health,info,refresh

logging:
  level:
    root: INFO

# config-repo/servicio-pedidos/application.yml
spring:
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:5432/pedidos
    username: ${DB_USER:admin}
    password: ${DB_PASS:secret}

app:
  pedidos:
    max-items: 100
    timeout-ms: 5000
```

### Config Client

```xml
<!-- pom.xml del microservicio -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-config</artifactId>
</dependency>
```

```yaml
# application.yml del microservicio
spring:
  application:
    name: servicio-pedidos  # Nombre que usara para buscar config
  config:
    import: optional:configserver:http://localhost:8888
  cloud:
    config:
      fail-fast: true  # Falla si no puede conectar al config server
      retry:
        max-attempts: 5
        initial-interval: 1000
```

### Refresh de Configuracion en Caliente

```java
// Los beans anotados con @RefreshScope se recargan al llamar /actuator/refresh
@RestController
@RefreshScope
public class PedidoController {

    @Value("${app.pedidos.max-items}")
    private int maxItems;  // Se actualiza sin reiniciar

    @GetMapping("/config")
    public Map<String, Object> verConfig() {
        return Map.of("maxItems", maxItems);
    }
}
```

```bash
# Forzar recarga de configuracion
curl -X POST http://localhost:8080/actuator/refresh
# Respuesta: ["app.pedidos.max-items"]  (propiedades que cambiaron)
```

### Cifrado de Valores Sensibles

```yaml
# En el config server, habilitar cifrado simetrico
encrypt:
  key: ${ENCRYPT_KEY:mi-clave-secreta-muy-larga}
```

```bash
# Cifrar un valor
curl -X POST http://localhost:8888/encrypt -d "mi-password-secreto"
# Resultado: AQA...cifrado...

# Usar en configuracion:
# spring.datasource.password: '{cipher}AQA...cifrado...'
```

---

## Spring Cloud Gateway

API Gateway reactivo que proporciona enrutamiento, filtrado, rate limiting y load balancing.

### Dependencias

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-gateway</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

### Configuracion de Rutas

```yaml
# application.yml del Gateway
server:
  port: 8080

spring:
  application:
    name: api-gateway
  cloud:
    gateway:
      # Descubrimiento automatico de servicios via Eureka
      discovery:
        locator:
          enabled: true
          lower-case-service-id: true

      # Rutas explicitas (mas control)
      routes:
        # Servicio de Pedidos
        - id: servicio-pedidos
          uri: lb://servicio-pedidos  # lb:// = load balanced via Eureka
          predicates:
            - Path=/api/pedidos/**
          filters:
            - StripPrefix=1  # Quita /api del path
            - name: CircuitBreaker
              args:
                name: pedidosCB
                fallbackUri: forward:/fallback/pedidos
            - name: RequestRateLimiter
              args:
                redis-rate-limiter:
                  replenishRate: 10    # 10 requests por segundo
                  burstCapacity: 20    # Pico maximo de 20
                  requestedTokens: 1

        # Servicio de Productos
        - id: servicio-productos
          uri: lb://servicio-productos
          predicates:
            - Path=/api/productos/**
          filters:
            - StripPrefix=1
            - AddResponseHeader=X-Response-Source, gateway

        # Servicio de Usuarios
        - id: servicio-usuarios
          uri: lb://servicio-usuarios
          predicates:
            - Path=/api/usuarios/**
            - Method=GET,POST,PUT,DELETE
          filters:
            - StripPrefix=1

      # Configuracion global
      default-filters:
        - name: Retry
          args:
            retries: 3
            statuses: BAD_GATEWAY,SERVICE_UNAVAILABLE
            methods: GET
            backoff:
              firstBackoff: 100ms
              maxBackoff: 500ms
              factor: 2
```

### Filtros Personalizados

```java
// Filtro global de autenticacion JWT
@Component
public class JwtAuthenticationFilter implements GlobalFilter, Ordered {

    private final JwtUtil jwtUtil;

    // Rutas publicas que no requieren autenticacion
    private static final List<String> PUBLIC_PATHS = List.of(
        "/api/usuarios/login",
        "/api/usuarios/registro",
        "/actuator/health"
    );

    public JwtAuthenticationFilter(JwtUtil jwtUtil) {
        this.jwtUtil = jwtUtil;
    }

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String path = exchange.getRequest().getURI().getPath();

        // Permitir rutas publicas
        if (PUBLIC_PATHS.stream().anyMatch(path::startsWith)) {
            return chain.filter(exchange);
        }

        // Extraer token del header Authorization
        String authHeader = exchange.getRequest().getHeaders().getFirst("Authorization");

        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
            return exchange.getResponse().setComplete();
        }

        String token = authHeader.substring(7);

        try {
            // Validar token y extraer claims
            Claims claims = jwtUtil.validateToken(token);

            // Propagar informacion del usuario a los microservicios
            ServerHttpRequest request = exchange.getRequest().mutate()
                .header("X-User-Id", claims.getSubject())
                .header("X-User-Roles", claims.get("roles", String.class))
                .build();

            return chain.filter(exchange.mutate().request(request).build());

        } catch (JwtException e) {
            exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
            return exchange.getResponse().setComplete();
        }
    }

    @Override
    public int getOrder() {
        return -1;  // Se ejecuta antes que otros filtros
    }
}
```

```java
// Filtro de logging personalizado
@Component
public class LoggingFilter implements GlobalFilter, Ordered {

    private static final Logger log = LoggerFactory.getLogger(LoggingFilter.class);

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String requestId = UUID.randomUUID().toString().substring(0, 8);
        long startTime = System.currentTimeMillis();

        // Agregar request ID al header
        ServerHttpRequest request = exchange.getRequest().mutate()
            .header("X-Request-Id", requestId)
            .build();

        log.info("[{}] {} {} desde {}",
            requestId,
            request.getMethod(),
            request.getURI().getPath(),
            request.getRemoteAddress()
        );

        return chain.filter(exchange.mutate().request(request).build())
            .then(Mono.fromRunnable(() -> {
                long duration = System.currentTimeMillis() - startTime;
                log.info("[{}] Respuesta {} en {} ms",
                    requestId,
                    exchange.getResponse().getStatusCode(),
                    duration
                );
            }));
    }

    @Override
    public int getOrder() {
        return -2;  // Antes del filtro de autenticacion
    }
}
```

### Fallback Controller

```java
// Controlador de fallback cuando un servicio no responde
@RestController
@RequestMapping("/fallback")
public class FallbackController {

    @GetMapping("/pedidos")
    public ResponseEntity<Map<String, String>> pedidosFallback() {
        return ResponseEntity.status(HttpStatus.SERVICE_UNAVAILABLE)
            .body(Map.of(
                "error", "Servicio de pedidos temporalmente no disponible",
                "mensaje", "Por favor intente nuevamente en unos minutos"
            ));
    }

    @GetMapping("/productos")
    public ResponseEntity<Map<String, String>> productosFallback() {
        return ResponseEntity.status(HttpStatus.SERVICE_UNAVAILABLE)
            .body(Map.of(
                "error", "Servicio de productos temporalmente no disponible"
            ));
    }
}
```

---

## Service Discovery con Eureka

Eureka permite que los microservicios se registren y descubran entre si sin configurar direcciones IP/puertos manualmente.

### Eureka Server

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```

```java
@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(EurekaServerApplication.class, args);
    }
}
```

```yaml
# application.yml del Eureka Server
server:
  port: 8761

eureka:
  instance:
    hostname: localhost
  client:
    register-with-eureka: false  # No se registra consigo mismo
    fetch-registry: false        # No necesita descubrir otros
    service-url:
      defaultZone: http://${eureka.instance.hostname}:${server.port}/eureka/
  server:
    enable-self-preservation: false  # Desactivar en desarrollo
    eviction-interval-timer-in-ms: 5000
```

### Eureka Server en Alta Disponibilidad

```yaml
# eureka-server-1 (application-peer1.yml)
server:
  port: 8761
eureka:
  instance:
    hostname: eureka-1
  client:
    service-url:
      defaultZone: http://eureka-2:8762/eureka/

# eureka-server-2 (application-peer2.yml)
server:
  port: 8762
eureka:
  instance:
    hostname: eureka-2
  client:
    service-url:
      defaultZone: http://eureka-1:8761/eureka/
```

### Eureka Client (Microservicio)

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

```yaml
# application.yml del microservicio
spring:
  application:
    name: servicio-pedidos  # Nombre con el que se registra en Eureka

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
    registry-fetch-interval-seconds: 5
  instance:
    prefer-ip-address: true
    lease-renewal-interval-in-seconds: 10
    lease-expiration-duration-in-seconds: 30
    # Metadata personalizada
    metadata-map:
      version: "1.0.0"
      environment: "dev"
```

### Alternativa: Spring Cloud Kubernetes

En entornos Kubernetes, no necesitas Eureka. Kubernetes tiene su propio service discovery.

```xml
<!-- Reemplaza Eureka por Kubernetes Service Discovery -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-kubernetes-client-all</artifactId>
</dependency>
```

```yaml
# application.yml con Kubernetes service discovery
spring:
  cloud:
    kubernetes:
      discovery:
        enabled: true
        all-namespaces: false
      config:
        enabled: true
        sources:
          - name: servicio-pedidos  # Lee ConfigMaps de K8s
```

---

## Resilience4j: Tolerancia a Fallos

Resilience4j es la libreria recomendada para implementar patrones de resiliencia en Spring Cloud (reemplaza a Hystrix que esta deprecated).

### Dependencias

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-circuitbreaker-resilience4j</artifactId>
</dependency>
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot3</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

### Circuit Breaker

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN: Tasa de fallos > umbral
    OPEN --> HALF_OPEN: Despues de wait duration
    HALF_OPEN --> CLOSED: Pruebas exitosas
    HALF_OPEN --> OPEN: Pruebas fallidas

    note right of CLOSED
        Todas las peticiones pasan.
        Se monitorea la tasa de fallos.
    end note

    note right of OPEN
        Todas las peticiones se rechazan.
        Se ejecuta el fallback.
    end note

    note right of HALF_OPEN
        Se permite un numero limitado
        de peticiones de prueba.
    end note
```

```yaml
# application.yml
resilience4j:
  circuitbreaker:
    configs:
      default:
        sliding-window-type: COUNT_BASED
        sliding-window-size: 10           # Ultimas 10 llamadas
        minimum-number-of-calls: 5        # Minimo 5 llamadas para evaluar
        failure-rate-threshold: 50        # 50% de fallos = abre el circuito
        wait-duration-in-open-state: 10s  # Tiempo en estado OPEN
        permitted-number-of-calls-in-half-open-state: 3  # Pruebas en HALF_OPEN
        record-exceptions:
          - java.io.IOException
          - java.net.ConnectException
          - java.util.concurrent.TimeoutException
        ignore-exceptions:
          - com.miapp.exception.BusinessException
    instances:
      servicio-productos:
        base-config: default
      servicio-usuarios:
        base-config: default
        failure-rate-threshold: 30  # Mas estricto para este servicio
```

```java
// Uso del Circuit Breaker con anotaciones
@Service
@Slf4j
public class PedidoService {

    private final ProductoClient productoClient;
    private final PedidoRepository pedidoRepository;

    public PedidoService(ProductoClient productoClient, PedidoRepository pedidoRepository) {
        this.productoClient = productoClient;
        this.pedidoRepository = pedidoRepository;
    }

    // Circuit Breaker: si el servicio de productos falla, usa el fallback
    @CircuitBreaker(name = "servicio-productos", fallbackMethod = "crearPedidoFallback")
    public Pedido crearPedido(CrearPedidoRequest request) {
        // Llamada al servicio de productos (puede fallar)
        ProductoDTO producto = productoClient.obtenerProducto(request.productoId());

        if (producto.stock() < request.cantidad()) {
            throw new BusinessException("Stock insuficiente");
        }

        Pedido pedido = Pedido.builder()
            .productoId(request.productoId())
            .productoNombre(producto.nombre())
            .cantidad(request.cantidad())
            .precioUnitario(producto.precio())
            .total(producto.precio().multiply(BigDecimal.valueOf(request.cantidad())))
            .estado(EstadoPedido.CREADO)
            .build();

        return pedidoRepository.save(pedido);
    }

    // Metodo fallback: se ejecuta cuando el circuito esta abierto
    private Pedido crearPedidoFallback(CrearPedidoRequest request, Throwable t) {
        log.warn("Fallback activado para crearPedido. Causa: {}", t.getMessage());

        // Crear pedido pendiente de validacion (se procesara cuando el servicio vuelva)
        Pedido pedido = Pedido.builder()
            .productoId(request.productoId())
            .cantidad(request.cantidad())
            .estado(EstadoPedido.PENDIENTE_VALIDACION)
            .observaciones("Creado en modo fallback - pendiente de verificar stock")
            .build();

        return pedidoRepository.save(pedido);
    }
}
```

### Retry (Reintentos)

```yaml
resilience4j:
  retry:
    configs:
      default:
        max-attempts: 3
        wait-duration: 1s
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2  # 1s, 2s, 4s
        retry-exceptions:
          - java.io.IOException
          - java.net.ConnectException
        ignore-exceptions:
          - com.miapp.exception.BusinessException
    instances:
      servicio-productos:
        base-config: default
```

```java
@Retry(name = "servicio-productos", fallbackMethod = "obtenerProductoFallback")
@CircuitBreaker(name = "servicio-productos", fallbackMethod = "obtenerProductoFallback")
public ProductoDTO obtenerProducto(Long productoId) {
    return productoClient.obtenerProducto(productoId);
}
```

### Rate Limiter (Limitador de Tasa)

```yaml
resilience4j:
  ratelimiter:
    configs:
      default:
        limit-for-period: 100        # 100 peticiones
        limit-refresh-period: 1s     # por segundo
        timeout-duration: 500ms      # Tiempo de espera si se excede el limite
    instances:
      api-publica:
        base-config: default
        limit-for-period: 50  # Mas restrictivo para API publica
```

```java
@RateLimiter(name = "api-publica", fallbackMethod = "rateLimitFallback")
@GetMapping("/api/publica/productos")
public List<ProductoDTO> listarProductos() {
    return productoService.listarTodos();
}

private List<ProductoDTO> rateLimitFallback(Throwable t) {
    throw new ResponseStatusException(HttpStatus.TOO_MANY_REQUESTS,
        "Demasiadas peticiones. Intente mas tarde.");
}
```

### Bulkhead (Mamparo)

```yaml
resilience4j:
  bulkhead:
    configs:
      default:
        max-concurrent-calls: 25      # Maximo 25 llamadas concurrentes
        max-wait-duration: 500ms
    instances:
      servicio-productos:
        base-config: default
        max-concurrent-calls: 10  # Limitar concurrencia a este servicio

  thread-pool-bulkhead:
    configs:
      default:
        max-thread-pool-size: 10
        core-thread-pool-size: 5
        queue-capacity: 50
```

```java
// Combinar multiples patrones de resiliencia
// Orden de ejecucion: Retry -> CircuitBreaker -> RateLimiter -> Bulkhead
@Bulkhead(name = "servicio-productos")
@RateLimiter(name = "servicio-productos")
@CircuitBreaker(name = "servicio-productos", fallbackMethod = "fallback")
@Retry(name = "servicio-productos")
public ProductoDTO obtenerProducto(Long id) {
    return productoClient.obtenerProducto(id);
}
```

### Monitoreo del Circuit Breaker

```yaml
# Exponer metricas de Resilience4j
management:
  endpoints:
    web:
      exposure:
        include: health,circuitbreakers,circuitbreakerevents,ratelimiters,retries
  health:
    circuitbreakers:
      enabled: true
```

```java
// Listener de eventos del circuit breaker
@Component
@Slf4j
public class CircuitBreakerEventListener {

    @Autowired
    private CircuitBreakerRegistry circuitBreakerRegistry;

    @PostConstruct
    public void init() {
        circuitBreakerRegistry.getAllCircuitBreakers().forEach(cb -> {
            cb.getEventPublisher()
                .onStateTransition(event ->
                    log.warn("Circuit Breaker '{}' cambio de {} a {}",
                        event.getCircuitBreakerName(),
                        event.getStateTransition().getFromState(),
                        event.getStateTransition().getToState()
                    )
                )
                .onFailureRateExceeded(event ->
                    log.error("Circuit Breaker '{}' tasa de fallos: {}%",
                        event.getCircuitBreakerName(),
                        event.getEventType()
                    )
                );
        });
    }
}
```

---

## OpenFeign: Clientes HTTP Declarativos

OpenFeign permite definir clientes HTTP de forma declarativa, como interfaces Java.

### Configuracion

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
```

```java
@SpringBootApplication
@EnableFeignClients  // Habilitar Feign Clients
public class PedidosApplication {
    public static void main(String[] args) {
        SpringApplication.run(PedidosApplication.class, args);
    }
}
```

### Definicion de Clientes

```java
// Cliente declarativo para el servicio de productos
@FeignClient(
    name = "servicio-productos",   // Nombre del servicio en Eureka
    path = "/productos",           // Path base
    configuration = FeignConfig.class
)
public interface ProductoClient {

    @GetMapping("/{id}")
    ProductoDTO obtenerProducto(@PathVariable Long id);

    @GetMapping
    List<ProductoDTO> listarProductos();

    @GetMapping("/buscar")
    Page<ProductoDTO> buscarProductos(
        @RequestParam String nombre,
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "10") int size
    );

    @PostMapping
    ProductoDTO crearProducto(@RequestBody CrearProductoRequest request);

    @PutMapping("/{id}/stock")
    void actualizarStock(@PathVariable Long id,
                         @RequestBody ActualizarStockRequest request);
}

// DTO compartido
public record ProductoDTO(
    Long id,
    String nombre,
    BigDecimal precio,
    int stock,
    String categoria
) {}
```

### Configuracion Personalizada de Feign

```java
// Configuracion personalizada (no usar @Configuration para evitar que sea global)
public class FeignConfig {

    // Interceptor para propagar headers de autenticacion
    @Bean
    public RequestInterceptor authInterceptor() {
        return requestTemplate -> {
            // Obtener el token del contexto de seguridad
            ServletRequestAttributes attrs =
                (ServletRequestAttributes) RequestContextHolder.getRequestAttributes();

            if (attrs != null) {
                String authHeader = attrs.getRequest().getHeader("Authorization");
                if (authHeader != null) {
                    requestTemplate.header("Authorization", authHeader);
                }
                // Propagar el request ID para trazabilidad
                String requestId = attrs.getRequest().getHeader("X-Request-Id");
                if (requestId != null) {
                    requestTemplate.header("X-Request-Id", requestId);
                }
            }
        };
    }

    // Decoder de errores personalizado
    @Bean
    public ErrorDecoder errorDecoder() {
        return (methodKey, response) -> {
            return switch (response.status()) {
                case 404 -> new ResourceNotFoundException("Recurso no encontrado");
                case 400 -> new BadRequestException("Peticion invalida");
                case 503 -> new ServiceUnavailableException("Servicio no disponible");
                default -> new FeignException.FeignServerException(
                    response.status(),
                    "Error en servicio externo",
                    response.request(),
                    null, null
                );
            };
        };
    }

    // Nivel de log para debugging
    @Bean
    public Logger.Level feignLoggerLevel() {
        return Logger.Level.FULL;  // NONE, BASIC, HEADERS, FULL
    }
}
```

```yaml
# application.yml: configuracion de Feign
spring:
  cloud:
    openfeign:
      client:
        config:
          default:
            connect-timeout: 5000
            read-timeout: 10000
            logger-level: BASIC
          servicio-productos:
            connect-timeout: 3000
            read-timeout: 5000
            logger-level: FULL
      circuitbreaker:
        enabled: true  # Integrar Feign con Resilience4j

logging:
  level:
    com.miapp.client: DEBUG  # Necesario para ver logs de Feign
```

---

## Trazabilidad Distribuida

Spring Cloud integra con Micrometer Tracing (antes Spring Cloud Sleuth) para propagar trace IDs entre microservicios.

### Dependencias

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-exporter-otlp</artifactId>
</dependency>
```

```yaml
# application.yml
management:
  tracing:
    sampling:
      probability: 1.0  # 100% de muestreo (reducir en produccion)
  otlp:
    tracing:
      endpoint: http://otel-collector:4318/v1/traces

logging:
  pattern:
    # Incluir trace ID y span ID en cada linea de log
    console: "%d{HH:mm:ss.SSS} [%thread] [%X{traceId}-%X{spanId}] %-5level %logger{36} - %msg%n"
```

```java
// Los trace IDs se propagan automaticamente entre servicios
// via Feign, RestClient, WebClient, Kafka, RabbitMQ, etc.

@Service
@Slf4j
public class PedidoService {

    private final Tracer tracer;  // Inyectado por Micrometer

    // Crear spans personalizados para operaciones importantes
    public Pedido procesarPedido(Long pedidoId) {
        Span span = tracer.nextSpan().name("procesar-pedido").start();

        try (Tracer.SpanInScope ws = tracer.withSpan(span)) {
            span.tag("pedido.id", pedidoId.toString());

            log.info("Procesando pedido {}", pedidoId);  // Incluye traceId automaticamente
            Pedido pedido = pedidoRepository.findById(pedidoId)
                .orElseThrow(() -> new ResourceNotFoundException("Pedido no encontrado"));

            // Cada llamada a otro servicio crea un child span automaticamente
            validarStock(pedido);
            procesarPago(pedido);
            enviarNotificacion(pedido);

            span.tag("pedido.estado", pedido.getEstado().name());
            return pedido;
        } catch (Exception e) {
            span.error(e);
            throw e;
        } finally {
            span.end();
        }
    }
}
```

---

## Arquitectura Completa

### Docker Compose para el Ecosistema Completo

```yaml
# docker-compose.yml
services:
  # --- Infraestructura ---
  eureka:
    build: ./eureka-server
    ports:
      - "8761:8761"
    healthcheck:
      test: curl -f http://localhost:8761/actuator/health || exit 1
      interval: 10s
      timeout: 5s
      retries: 5

  config-server:
    build: ./config-server
    ports:
      - "8888:8888"
    environment:
      EUREKA_CLIENT_SERVICE_URL_DEFAULTZONE: http://eureka:8761/eureka/
    depends_on:
      eureka:
        condition: service_healthy

  gateway:
    build: ./api-gateway
    ports:
      - "8080:8080"
    environment:
      EUREKA_CLIENT_SERVICE_URL_DEFAULTZONE: http://eureka:8761/eureka/
      SPRING_CONFIG_IMPORT: optional:configserver:http://config-server:8888
    depends_on:
      - eureka
      - config-server

  # --- Microservicios ---
  servicio-productos:
    build: ./servicio-productos
    environment:
      EUREKA_CLIENT_SERVICE_URL_DEFAULTZONE: http://eureka:8761/eureka/
      SPRING_CONFIG_IMPORT: optional:configserver:http://config-server:8888
      DATABASE_URL: jdbc:postgresql://postgres:5432/productos
    depends_on:
      - eureka
      - config-server
      - postgres
    deploy:
      replicas: 2  # Dos instancias para load balancing

  servicio-pedidos:
    build: ./servicio-pedidos
    environment:
      EUREKA_CLIENT_SERVICE_URL_DEFAULTZONE: http://eureka:8761/eureka/
      SPRING_CONFIG_IMPORT: optional:configserver:http://config-server:8888
      DATABASE_URL: jdbc:postgresql://postgres:5432/pedidos
    depends_on:
      - eureka
      - config-server
      - postgres

  servicio-usuarios:
    build: ./servicio-usuarios
    environment:
      EUREKA_CLIENT_SERVICE_URL_DEFAULTZONE: http://eureka:8761/eureka/
      SPRING_CONFIG_IMPORT: optional:configserver:http://config-server:8888
      DATABASE_URL: jdbc:postgresql://postgres:5432/usuarios
    depends_on:
      - eureka
      - config-server
      - postgres

  # --- Base de Datos ---
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./init-db.sql:/docker-entrypoint-initdb.d/init.sql
    ports:
      - "5432:5432"

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  pgdata:
```

---

## Ejercicios

### Ejercicio 1: Configuracion Centralizada
1. Crear un Config Server que lea de un repositorio Git.
2. Crear dos microservicios que consuman configuracion del Config Server.
3. Cambiar un valor en el repositorio y hacer refresh sin reiniciar.

### Ejercicio 2: Service Discovery y Gateway
1. Levantar un Eureka Server.
2. Registrar dos microservicios en Eureka.
3. Configurar un API Gateway que enrute al servicio correcto.
4. Agregar un filtro de autenticacion en el Gateway.

### Ejercicio 3: Resiliencia
1. Implementar Circuit Breaker entre dos servicios con Resilience4j.
2. Simular fallos en un servicio y verificar que el circuito se abre.
3. Agregar Retry y Rate Limiter.
4. Monitorear el estado del Circuit Breaker via Actuator.

---

## FAQ

### Eureka o Consul o Kubernetes Service Discovery?
- **Eureka**: Para ecosistema Spring Cloud puro sin Kubernetes. Facil de configurar.
- **Consul**: Si necesitas service discovery + key-value store + health checking avanzado.
- **Kubernetes**: Si ya usas K8s, no necesitas Eureka. K8s tiene su propio DNS y service discovery.

### Spring Cloud Gateway o Nginx?
- **Spring Cloud Gateway**: Si necesitas logica de negocio en el gateway (autenticacion, transformacion). Integrado con el ecosistema Spring.
- **Nginx/Envoy**: Para alto rendimiento en produccion. Se puede usar ambos: Nginx como load balancer externo y Spring Cloud Gateway para logica de negocio.

### Como migrar de Hystrix a Resilience4j?
1. Reemplazar `spring-cloud-starter-netflix-hystrix` por `spring-cloud-starter-circuitbreaker-resilience4j`.
2. Cambiar `@HystrixCommand` por `@CircuitBreaker`.
3. Migrar la configuracion de `hystrix.command.*` a `resilience4j.circuitbreaker.*`.
4. Los metodos fallback funcionan igual.
