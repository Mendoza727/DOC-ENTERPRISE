# 03 - Monitoring y Observabilidad

## Los Tres Pilares de la Observabilidad

```mermaid
graph TD
    subgraph "Observabilidad"
        M[Metricas]
        L[Logs]
        T[Traces]
    end

    M --> D1[Prometheus + Grafana]
    L --> D2[ELK / Loki]
    T --> D3[Zipkin / Jaeger]

    style M fill:#f44336,color:#fff
    style L fill:#4CAF50,color:#fff
    style T fill:#2196F3,color:#fff
```

| Pilar | Que Responde | Herramientas | Formato |
|-------|-------------|-------------|---------|
| **Metricas** | Cuanto? Cuantas veces? Que tan rapido? | Prometheus, Datadog | Numeros agregados |
| **Logs** | Que paso? Cuando? Por que fallo? | ELK, Loki, CloudWatch | Texto estructurado |
| **Traces** | Como fluyo la request entre servicios? | Zipkin, Jaeger, Tempo | Span tree |

## Spring Boot Actuator

```yaml
# application.yml - Configuracion de Actuator
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus,loggers,env,beans
      base-path: /actuator
  endpoint:
    health:
      show-details: when-authorized  # Detalles solo autenticado
      show-components: always
      probes:
        enabled: true                # Habilitar liveness/readiness
    metrics:
      enabled: true
  health:
    diskspace:
      enabled: true
    db:
      enabled: true
    redis:
      enabled: true
  info:
    env:
      enabled: true
    git:
      enabled: true
      mode: full

# Informacion de la app
info:
  app:
    name: Pedidos Service
    version: '@project.version@'
    description: Servicio de gestion de pedidos
    java:
      version: '@java.version@'
    spring-boot:
      version: '@project.parent.version@'
```

### Endpoints de Actuator

| Endpoint | Descripcion | Uso |
|----------|-------------|-----|
| `/actuator/health` | Estado de salud | Kubernetes probes |
| `/actuator/health/liveness` | Liveness probe | K8s: app esta viva? |
| `/actuator/health/readiness` | Readiness probe | K8s: app lista para trafico? |
| `/actuator/metrics` | Lista de metricas | Indice de metricas |
| `/actuator/prometheus` | Metricas en formato Prometheus | Scraping |
| `/actuator/loggers` | Niveles de log | Cambiar nivel en runtime |
| `/actuator/info` | Info de la app | Version, Git info |

### Health Checks Personalizados

```java
// Health check custom para verificar dependencias externas
import org.springframework.boot.actuate.health.Health;
import org.springframework.boot.actuate.health.HealthIndicator;
import org.springframework.stereotype.Component;

@Component
public class ExternalApiHealthIndicator implements HealthIndicator {

    private final WebClient webClient;

    public ExternalApiHealthIndicator(WebClient.Builder builder) {
        this.webClient = builder.baseUrl("https://api.externa.com").build();
    }

    @Override
    public Health health() {
        try {
            // Verificar que la API externa responde
            var response = webClient.get()
                .uri("/health")
                .retrieve()
                .toBodilessEntity()
                .block(Duration.ofSeconds(3));

            if (response != null && response.getStatusCode().is2xxSuccessful()) {
                return Health.up()
                    .withDetail("api", "api.externa.com")
                    .withDetail("status", "Disponible")
                    .build();
            }

            return Health.down()
                .withDetail("api", "api.externa.com")
                .withDetail("status", "No responde correctamente")
                .build();

        } catch (Exception e) {
            return Health.down()
                .withDetail("api", "api.externa.com")
                .withDetail("error", e.getMessage())
                .build();
        }
    }
}
```

## Metricas con Prometheus + Grafana

### Configuracion de Micrometer

```java
// Metricas custom con Micrometer
@Configuration
public class MetricsConfig {

    @Bean
    public MeterRegistryCustomizer<MeterRegistry> commonTags() {
        return registry -> registry.config()
            .commonTags(
                "application", "pedidos-service",
                "environment", System.getenv().getOrDefault("ENV", "dev"),
                "region", System.getenv().getOrDefault("REGION", "us-east-1")
            );
    }
}

@Service
public class PedidoService {

    private final Counter pedidosCreados;
    private final Counter pedidosFallidos;
    private final Timer tiempoCreacion;
    private final AtomicInteger pedidosPendientes;

    public PedidoService(MeterRegistry registry) {
        // Contador con tags
        this.pedidosCreados = Counter.builder("pedidos.creados")
            .description("Total de pedidos creados exitosamente")
            .register(registry);

        this.pedidosFallidos = Counter.builder("pedidos.fallidos")
            .description("Total de pedidos que fallaron")
            .register(registry);

        // Timer para medir duracion
        this.tiempoCreacion = Timer.builder("pedidos.creacion.duracion")
            .description("Tiempo de creacion de pedidos")
            .publishPercentiles(0.5, 0.95, 0.99)
            .publishPercentileHistogram()
            .register(registry);

        // Gauge para valor actual
        this.pedidosPendientes = registry.gauge(
            "pedidos.pendientes",
            new AtomicInteger(0)
        );
    }

    public Pedido crearPedido(CrearPedidoRequest request) {
        return tiempoCreacion.record(() -> {
            try {
                Pedido pedido = procesarPedido(request);
                pedidosCreados.increment();
                pedidosPendientes.incrementAndGet();
                return pedido;
            } catch (Exception e) {
                pedidosFallidos.increment();
                throw e;
            }
        });
    }
}
```

### Prometheus (docker-compose.yml)

```yaml
# Stack de monitoring
version: '3.8'

services:
  # Aplicacion Spring Boot
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - MANAGEMENT_ENDPOINTS_WEB_EXPOSURE_INCLUDE=health,metrics,prometheus

  # Prometheus - Recoleccion de metricas
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    depends_on:
      - app

  # Grafana - Visualizacion
  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana-data:/var/lib/grafana
    depends_on:
      - prometheus

  # Alertmanager - Alertas
  alertmanager:
    image: prom/alertmanager:latest
    ports:
      - "9093:9093"
    volumes:
      - ./alertmanager.yml:/etc/alertmanager/alertmanager.yml

volumes:
  grafana-data:
```

### prometheus.yml

```yaml
# Configuracion de Prometheus
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "alerts.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets: ['alertmanager:9093']

scrape_configs:
  - job_name: 'spring-boot-app'
    metrics_path: '/actuator/prometheus'
    scrape_interval: 5s
    static_configs:
      - targets: ['app:8080']
        labels:
          application: 'pedidos-service'
```

### Reglas de Alertas

```yaml
# alerts.yml
groups:
  - name: spring-boot-alerts
    rules:
      # Alerta: App caida
      - alert: AppDown
        expr: up{job="spring-boot-app"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Aplicacion caida"
          description: "La aplicacion no responde hace mas de 1 minuto"

      # Alerta: Uso de memoria alto
      - alert: HighMemoryUsage
        expr: jvm_memory_used_bytes{area="heap"} / jvm_memory_max_bytes{area="heap"} > 0.85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Uso de memoria heap > 85%"

      # Alerta: Latencia alta
      - alert: HighLatency
        expr: http_server_requests_seconds{quantile="0.95"} > 2
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Latencia P95 > 2 segundos"

      # Alerta: Tasa de errores alta
      - alert: HighErrorRate
        expr: rate(http_server_requests_seconds_count{status=~"5.."}[5m]) / rate(http_server_requests_seconds_count[5m]) > 0.05
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Tasa de errores > 5%"
```

## Logging Estructurado

```java
// Logging estructurado con SLF4J + Logback
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.slf4j.MDC;

@Service
public class PedidoService {

    // Logger por clase (convencion estandar)
    private static final Logger log = LoggerFactory.getLogger(PedidoService.class);

    public Pedido crearPedido(CrearPedidoRequest request) {
        // MDC: Mapped Diagnostic Context para contexto en logs
        MDC.put("clienteId", request.clienteId().toString());
        MDC.put("operacion", "crearPedido");

        try {
            log.info("Iniciando creacion de pedido para cliente {}",
                request.clienteId());

            Pedido pedido = procesarPedido(request);

            // Logging estructurado con datos relevantes
            log.info("Pedido creado exitosamente. pedidoId={}, total={}, items={}",
                pedido.getId(), pedido.getTotal(), pedido.getLineas().size());

            return pedido;

        } catch (BusinessException e) {
            log.warn("Error de negocio al crear pedido: {}", e.getMessage());
            throw e;

        } catch (Exception e) {
            log.error("Error inesperado al crear pedido para cliente {}",
                request.clienteId(), e); // El stack trace se loggea automaticamente
            throw e;

        } finally {
            MDC.clear(); // SIEMPRE limpiar MDC
        }
    }
}
```

### Configuracion de Logback (JSON)

```xml
<!-- logback-spring.xml -->
<configuration>
    <!-- Formato JSON para produccion (parseable por ELK/Loki) -->
    <springProfile name="prod">
        <appender name="JSON" class="ch.qos.logback.core.ConsoleAppender">
            <encoder class="net.logstash.logback.encoder.LogstashEncoder">
                <includeMdcKeyName>clienteId</includeMdcKeyName>
                <includeMdcKeyName>traceId</includeMdcKeyName>
                <includeMdcKeyName>spanId</includeMdcKeyName>
            </encoder>
        </appender>

        <root level="INFO">
            <appender-ref ref="JSON"/>
        </root>
    </springProfile>

    <!-- Formato legible para desarrollo -->
    <springProfile name="dev">
        <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
            <encoder>
                <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
            </encoder>
        </appender>

        <root level="DEBUG">
            <appender-ref ref="CONSOLE"/>
        </root>
    </springProfile>
</configuration>
```

## Distributed Tracing (Spring Boot 3.x)

```yaml
# application.yml - Configuracion de tracing con Micrometer
management:
  tracing:
    sampling:
      probability: 1.0    # 100% en dev, 0.1 (10%) en prod
  zipkin:
    tracing:
      endpoint: http://zipkin:9411/api/v2/spans

# Dependencias necesarias:
# io.micrometer:micrometer-tracing-bridge-brave
# io.zipkin.reporter2:zipkin-reporter-brave
```

```java
// El tracing es automatico con Spring Boot 3.x + Micrometer
// TraceId y SpanId se agregan a los logs automaticamente
// Se propagan en llamadas HTTP entre servicios

// Para spans personalizados:
import io.micrometer.observation.annotation.Observed;

@Service
public class PedidoService {

    @Observed(name = "pedido.creacion",
              contextualName = "crear-pedido",
              lowCardinalityKeyValues = {"tipo", "online"})
    public Pedido crearPedido(CrearPedidoRequest request) {
        // Este metodo tendra su propio span en el trace
        return procesarPedido(request);
    }
}
```

## Dashboard de Grafana - Queries Utiles

```promql
# Requests por segundo
rate(http_server_requests_seconds_count[5m])

# Latencia P95
histogram_quantile(0.95, rate(http_server_requests_seconds_bucket[5m]))

# Tasa de errores (%)
rate(http_server_requests_seconds_count{status=~"5.."}[5m])
/ rate(http_server_requests_seconds_count[5m]) * 100

# Uso de heap (%)
jvm_memory_used_bytes{area="heap"} / jvm_memory_max_bytes{area="heap"} * 100

# GC pauses (ms)
rate(jvm_gc_pause_seconds_sum[5m]) / rate(jvm_gc_pause_seconds_count[5m]) * 1000

# Conexiones activas de DB
hikaricp_connections_active

# Threads activos
jvm_threads_live_threads
```

## Kubernetes Probes

```yaml
# deployment.yml - Health checks para Kubernetes
apiVersion: apps/v1
kind: Deployment
spec:
  template:
    spec:
      containers:
        - name: app
          image: mi-app:latest
          ports:
            - containerPort: 8080

          # Liveness: esta viva la app?
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 10
            failureThreshold: 3

          # Readiness: esta lista para recibir trafico?
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 5
            failureThreshold: 3

          # Startup: aun esta arrancando?
          startupProbe:
            httpGet:
              path: /actuator/health
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 5
            failureThreshold: 30  # 30 * 5s = 150s para arrancar
```

## Checklist de Monitoring

- [ ] Actuator habilitado con endpoints necesarios
- [ ] Health checks para todas las dependencias
- [ ] Metricas exportadas a Prometheus
- [ ] Dashboard de Grafana con metricas clave
- [ ] Alertas configuradas para incidentes criticos
- [ ] Logs en formato JSON estructurado
- [ ] Tracing distribuido entre servicios
- [ ] Kubernetes probes configurados

## Errores Comunes

1. **Exponer actuator sin seguridad** - Proteger con Spring Security
2. **No monitorear GC** - Las pausas de GC afectan la latencia
3. **Logs sin contexto** - Usar MDC para traceId, userId, etc.
4. **Solo mirar promedios** - Los percentiles P95/P99 son mas importantes
5. **No tener alertas** - Monitoring sin alertas es inutil

## Ejercicios

1. Configurar Actuator con health checks custom
2. Levantar stack Prometheus + Grafana con Docker Compose
3. Crear un dashboard de Grafana con las metricas de una app Spring Boot
4. Configurar alertas para latencia alta y tasa de errores

## Links

- [Spring Boot Actuator](https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html)
- [Micrometer](https://micrometer.io/)
- [Prometheus](https://prometheus.io/docs/)
- [Grafana](https://grafana.com/docs/)
