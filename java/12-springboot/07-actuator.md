# 07 — Spring Boot Actuator

> **Spring Boot 3.x · Java 21**
> Actuator, endpoints de monitoreo, métricas, health indicators personalizados.

---

## Tabla de Contenidos

1. [¿Qué es Actuator?](#1-qué-es-actuator)
2. [Configuración básica](#2-configuración-básica)
3. [Endpoint /health](#3-endpoint-health)
4. [Health Indicators personalizados](#4-health-indicators-personalizados)
5. [Endpoint /info](#5-endpoint-info)
6. [Endpoint /metrics](#6-endpoint-metrics)
7. [Otros endpoints útiles](#7-otros-endpoints-útiles)
8. [Seguridad de Actuator](#8-seguridad-de-actuator)
9. [Integración con Prometheus y Grafana](#9-integración-con-prometheus-y-grafana)
10. [Errores comunes en entrevistas](#10-errores-comunes-en-entrevistas)
11. [Ejercicios](#11-ejercicios)
12. [FAQ](#12-faq)

---

## 1. ¿Qué es Actuator?

**Spring Boot Actuator** proporciona endpoints HTTP (y JMX) para monitorear y gestionar la aplicación en producción.

```mermaid
graph TB
    subgraph "Spring Boot Actuator"
        HEALTH["/actuator/health<br/>Estado de salud"]
        INFO["/actuator/info<br/>Info de la app"]
        METRICS["/actuator/metrics<br/>Métricas"]
        ENV["/actuator/env<br/>Variables de entorno"]
        LOGGERS["/actuator/loggers<br/>Niveles de log"]
        BEANS["/actuator/beans<br/>Beans registrados"]
        CONDITIONS["/actuator/conditions<br/>Auto-configuración"]
        MAPPINGS["/actuator/mappings<br/>Endpoints REST"]
        THREADDUMP["/actuator/threaddump<br/>Hilos"]
        HEAPDUMP["/actuator/heapdump<br/>Heap dump"]
        SHUTDOWN["/actuator/shutdown<br/>Apagar la app"]
        PROMETHEUS["/actuator/prometheus<br/>Métricas Prometheus"]
    end

    subgraph "Herramientas externas"
        K8S["Kubernetes<br/>(liveness/readiness)"]
        PROM["Prometheus"]
        GRAF["Grafana"]
        DD["Datadog"]
    end

    HEALTH --> K8S
    PROMETHEUS --> PROM
    PROM --> GRAF
    METRICS --> DD
```

### Dependencia

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

---

## 2. Configuración Básica

```yaml
# application.yml
management:
  # Base path de actuator (default: /actuator)
  endpoints:
    web:
      base-path: /actuator
      exposure:
        # Endpoints expuestos vía HTTP
        include: health,info,metrics,loggers,prometheus
        # Para desarrollo, exponer todos:
        # include: "*"
        # Endpoints excluidos (nunca exponer shutdown en prod sin protección)
        exclude: shutdown

  # Configuración del endpoint /health
  endpoint:
    health:
      show-details: when-authorized    # always, when-authorized, never
      show-components: when-authorized
      probes:
        enabled: true                  # Habilitar probes de Kubernetes
    info:
      enabled: true
    loggers:
      enabled: true

  # Puerto separado para actuator (recomendado en producción)
  server:
    port: 9090                         # Actuator en puerto diferente al de la app
```

### Endpoints disponibles

| Endpoint | Descripción | Sensible |
|----------|-------------|----------|
| `/actuator/health` | Estado de salud | No |
| `/actuator/info` | Información de la aplicación | No |
| `/actuator/metrics` | Métricas de la aplicación | Sí |
| `/actuator/metrics/{name}` | Métrica específica | Sí |
| `/actuator/env` | Variables de entorno | Sí |
| `/actuator/loggers` | Niveles de log (lectura y escritura) | Sí |
| `/actuator/beans` | Todos los beans del contexto | Sí |
| `/actuator/conditions` | Informe de auto-configuración | Sí |
| `/actuator/mappings` | Mapa de endpoints HTTP | Sí |
| `/actuator/threaddump` | Thread dump | Sí |
| `/actuator/heapdump` | Heap dump (archivo binario) | Sí |
| `/actuator/prometheus` | Métricas en formato Prometheus | Sí |
| `/actuator/shutdown` | Apagar la aplicación (POST) | Muy sensible |

---

## 3. Endpoint /health

El endpoint más importante para orquestadores (Kubernetes, Docker, load balancers).

### Respuesta básica

```bash
curl http://localhost:8080/actuator/health
```

```json
{
    "status": "UP"
}
```

### Respuesta detallada (con `show-details: always`)

```json
{
    "status": "UP",
    "components": {
        "db": {
            "status": "UP",
            "details": {
                "database": "PostgreSQL",
                "validationQuery": "isValid()"
            }
        },
        "diskSpace": {
            "status": "UP",
            "details": {
                "total": 499963174912,
                "free": 350000000000,
                "threshold": 10485760,
                "path": "/app/.",
                "exists": true
            }
        },
        "ping": {
            "status": "UP"
        },
        "redis": {
            "status": "UP",
            "details": {
                "version": "7.2.4"
            }
        }
    }
}
```

### Estados de salud

| Estado | Código HTTP | Significado |
|--------|------------|-------------|
| `UP` | 200 | Todo funciona correctamente |
| `DOWN` | 503 | Componente crítico no funciona |
| `OUT_OF_SERVICE` | 503 | Componente fuera de servicio intencionalmente |
| `UNKNOWN` | 200 | Estado desconocido |

### Health groups (Kubernetes probes)

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true
      group:
        # Liveness probe — ¿la app está viva?
        liveness:
          include: livenessState
          show-details: always
        # Readiness probe — ¿la app puede recibir tráfico?
        readiness:
          include: readinessState,db,redis
          show-details: always
```

```bash
# Kubernetes probes
curl http://localhost:8080/actuator/health/liveness    # → 200 si la app está viva
curl http://localhost:8080/actuator/health/readiness    # → 200 si puede recibir tráfico
```

```yaml
# deployment.yaml (Kubernetes)
spec:
  containers:
    - name: sistema-gestion
      livenessProbe:
        httpGet:
          path: /actuator/health/liveness
          port: 9090
        initialDelaySeconds: 30
        periodSeconds: 10
      readinessProbe:
        httpGet:
          path: /actuator/health/readiness
          port: 9090
        initialDelaySeconds: 20
        periodSeconds: 5
```

---

## 4. Health Indicators Personalizados

```java
/**
 * Health indicator personalizado que verifica la conexión con un servicio externo.
 * Spring lo registra automáticamente y lo incluye en /actuator/health.
 */
@Component
public class PasarelaPagoHealthIndicator implements HealthIndicator {

    private static final Logger log = LoggerFactory.getLogger(PasarelaPagoHealthIndicator.class);

    private final RestClient restClient;
    private final PagoProperties pagoProperties;

    public PasarelaPagoHealthIndicator(RestClient.Builder builder, PagoProperties pagoProperties) {
        this.restClient = builder.baseUrl(pagoProperties.url()).build();
        this.pagoProperties = pagoProperties;
    }

    @Override
    public Health health() {
        try {
            long inicio = System.currentTimeMillis();

            // Llamar al endpoint de health del servicio externo
            ResponseEntity<String> response = restClient.get()
                    .uri("/health")
                    .retrieve()
                    .toEntity(String.class);

            long duracion = System.currentTimeMillis() - inicio;

            if (response.getStatusCode().is2xxSuccessful()) {
                return Health.up()
                        .withDetail("servicio", "Pasarela de Pagos")
                        .withDetail("url", pagoProperties.url())
                        .withDetail("tiempoRespuesta", duracion + " ms")
                        .withDetail("status", response.getStatusCode().value())
                        .build();
            } else {
                return Health.down()
                        .withDetail("servicio", "Pasarela de Pagos")
                        .withDetail("status", response.getStatusCode().value())
                        .withDetail("mensaje", "Respuesta no exitosa")
                        .build();
            }

        } catch (Exception e) {
            log.warn("Pasarela de pagos no disponible: {}", e.getMessage());
            return Health.down()
                    .withDetail("servicio", "Pasarela de Pagos")
                    .withDetail("error", e.getMessage())
                    .withException(e)
                    .build();
        }
    }
}

/**
 * Health indicator que verifica el espacio en disco para uploads.
 */
@Component
public class AlmacenamientoHealthIndicator implements HealthIndicator {

    private final Path directorioUploads;
    private final long umbralMinimoBytes;

    public AlmacenamientoHealthIndicator(
            @Value("${app.uploads.path:/tmp/uploads}") String path,
            @Value("${app.uploads.min-space-mb:500}") long minSpaceMb) {
        this.directorioUploads = Path.of(path);
        this.umbralMinimoBytes = minSpaceMb * 1024 * 1024;
    }

    @Override
    public Health health() {
        try {
            FileStore store = Files.getFileStore(directorioUploads);
            long espacioLibre = store.getUsableSpace();
            long espacioTotal = store.getTotalSpace();
            double porcentajeLibre = (double) espacioLibre / espacioTotal * 100;

            Health.Builder builder = espacioLibre > umbralMinimoBytes
                    ? Health.up()
                    : Health.down();

            return builder
                    .withDetail("directorio", directorioUploads.toString())
                    .withDetail("espacioLibre", formatBytes(espacioLibre))
                    .withDetail("espacioTotal", formatBytes(espacioTotal))
                    .withDetail("porcentajeLibre", "%.1f%%".formatted(porcentajeLibre))
                    .withDetail("umbralMinimo", formatBytes(umbralMinimoBytes))
                    .build();

        } catch (IOException e) {
            return Health.down()
                    .withDetail("error", "No se puede acceder al directorio: " + e.getMessage())
                    .build();
        }
    }

    private String formatBytes(long bytes) {
        if (bytes >= 1_073_741_824) return "%.1f GB".formatted(bytes / 1_073_741_824.0);
        if (bytes >= 1_048_576) return "%.1f MB".formatted(bytes / 1_048_576.0);
        return "%d KB".formatted(bytes / 1024);
    }
}
```

### Respuesta con health indicators personalizados

```json
{
    "status": "UP",
    "components": {
        "db": { "status": "UP" },
        "diskSpace": { "status": "UP" },
        "pasarelaPago": {
            "status": "UP",
            "details": {
                "servicio": "Pasarela de Pagos",
                "url": "https://api.stripe.com",
                "tiempoRespuesta": "145 ms"
            }
        },
        "almacenamiento": {
            "status": "UP",
            "details": {
                "directorio": "/var/uploads",
                "espacioLibre": "150.3 GB",
                "porcentajeLibre": "62.4%"
            }
        }
    }
}
```

---

## 5. Endpoint /info

Muestra información sobre la aplicación.

### Configuración en application.yml

```yaml
management:
  info:
    env:
      enabled: true         # Incluir propiedades info.*
    build:
      enabled: true         # Incluir info del build (META-INF/build-info.properties)
    git:
      enabled: true         # Incluir info de Git (git.properties)
      mode: full             # simple o full
    java:
      enabled: true         # Info de Java
    os:
      enabled: true         # Info del SO

info:
  app:
    nombre: "Sistema de Gestión Empresarial"
    version: "@project.version@"      # Se resuelve en build time (Maven)
    descripcion: "API REST para gestión de empleados y productos"
    contacto: "devops@empresa.com"
  api:
    version: "v1"
    documentacion: "https://api.empresa.com/docs"
```

### Plugin Maven para build-info y git-info

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
            <executions>
                <execution>
                    <goals>
                        <goal>build-info</goal>  <!-- Genera build-info.properties -->
                    </goals>
                </execution>
            </executions>
        </plugin>
        <plugin>
            <groupId>io.github.git-commit-id</groupId>
            <artifactId>git-commit-id-maven-plugin</artifactId>
            <!-- Genera git.properties -->
        </plugin>
    </plugins>
</build>
```

### Respuesta de /info

```json
{
    "app": {
        "nombre": "Sistema de Gestión Empresarial",
        "version": "3.2.1",
        "descripcion": "API REST para gestión de empleados y productos",
        "contacto": "devops@empresa.com"
    },
    "build": {
        "artifact": "sistema-gestion",
        "name": "sistema-gestion",
        "version": "3.2.1",
        "time": "2024-11-15T10:30:00Z",
        "group": "com.empresa"
    },
    "git": {
        "branch": "main",
        "commit": {
            "id": "a1b2c3d",
            "time": "2024-11-14T18:00:00Z"
        }
    },
    "java": {
        "version": "21.0.3",
        "vendor": { "name": "Eclipse Adoptium" }
    }
}
```

---

## 6. Endpoint /metrics

Proporciona métricas detalladas de la aplicación.

```bash
# Listar todas las métricas disponibles
curl http://localhost:8080/actuator/metrics
```

```json
{
    "names": [
        "application.ready.time",
        "application.started.time",
        "disk.free",
        "disk.total",
        "hikaricp.connections.active",
        "hikaricp.connections.idle",
        "http.server.requests",
        "jvm.memory.used",
        "jvm.memory.max",
        "jvm.threads.live",
        "jvm.gc.pause",
        "process.cpu.usage",
        "system.cpu.usage",
        "tomcat.sessions.active.current"
    ]
}
```

### Consultar una métrica específica

```bash
curl http://localhost:8080/actuator/metrics/http.server.requests
```

```json
{
    "name": "http.server.requests",
    "description": "Duration of HTTP server request handling",
    "baseUnit": "seconds",
    "measurements": [
        { "statistic": "COUNT", "value": 1523 },
        { "statistic": "TOTAL_TIME", "value": 45.234 },
        { "statistic": "MAX", "value": 2.145 }
    ],
    "availableTags": [
        { "tag": "method", "values": ["GET", "POST", "PUT", "DELETE"] },
        { "tag": "status", "values": ["200", "201", "400", "404", "500"] },
        { "tag": "uri", "values": ["/api/v1/empleados", "/api/v1/productos"] }
    ]
}
```

### Filtrar por tags

```bash
# Requests GET al endpoint de empleados con status 200
curl "http://localhost:8080/actuator/metrics/http.server.requests?tag=method:GET&tag=uri:/api/v1/empleados&tag=status:200"
```

### Métricas personalizadas

```java
@Service
public class PedidoService {

    private final MeterRegistry meterRegistry;
    private final Counter pedidosCreados;
    private final Counter pedidosFallidos;
    private final Timer tiempoProcesamiento;

    public PedidoService(MeterRegistry meterRegistry, PedidoRepository repo) {
        this.meterRegistry = meterRegistry;

        // Counter — cuenta eventos
        this.pedidosCreados = Counter.builder("pedidos.creados")
                .description("Número total de pedidos creados")
                .tag("modulo", "pedidos")
                .register(meterRegistry);

        this.pedidosFallidos = Counter.builder("pedidos.fallidos")
                .description("Número de pedidos que fallaron")
                .tag("modulo", "pedidos")
                .register(meterRegistry);

        // Timer — mide duración
        this.tiempoProcesamiento = Timer.builder("pedidos.procesamiento")
                .description("Tiempo de procesamiento de pedidos")
                .tag("modulo", "pedidos")
                .register(meterRegistry);

        // Gauge — valor actual (se actualiza automáticamente)
        Gauge.builder("pedidos.pendientes", repo, r -> r.countByEstado(EstadoPedido.PENDIENTE))
                .description("Número actual de pedidos pendientes")
                .register(meterRegistry);
    }

    @Transactional
    public PedidoResponse crearPedido(PedidoRequest request) {
        return tiempoProcesamiento.record(() -> {
            try {
                PedidoResponse response = procesarPedido(request);
                pedidosCreados.increment();

                // Métricas con tags dinámicos
                meterRegistry.counter("pedidos.por_region",
                        "region", request.region(),
                        "metodo_pago", request.metodoPago()
                ).increment();

                return response;
            } catch (Exception e) {
                pedidosFallidos.increment();
                throw e;
            }
        });
    }
}
```

---

## 7. Otros Endpoints Útiles

### /loggers — Cambiar niveles de log en runtime

```bash
# Ver nivel actual de un logger
curl http://localhost:8080/actuator/loggers/com.empresa

# Cambiar nivel de log SIN reiniciar
curl -X POST http://localhost:8080/actuator/loggers/com.empresa \
  -H "Content-Type: application/json" \
  -d '{"configuredLevel": "DEBUG"}'

# Resetear al nivel por defecto
curl -X POST http://localhost:8080/actuator/loggers/com.empresa \
  -H "Content-Type: application/json" \
  -d '{"configuredLevel": null}'
```

### /env — Variables de entorno

```bash
curl http://localhost:8080/actuator/env/spring.datasource.url
```

### /mappings — Endpoints REST registrados

```bash
curl http://localhost:8080/actuator/mappings | jq '.contexts.application.mappings.dispatcherServlets'
```

---

## 8. Seguridad de Actuator

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
                .authorizeHttpRequests(auth -> auth
                        // Health sin autenticación (para load balancers/K8s)
                        .requestMatchers("/actuator/health/**").permitAll()
                        .requestMatchers("/actuator/info").permitAll()
                        .requestMatchers("/actuator/prometheus").permitAll()

                        // Otros endpoints solo para ADMIN
                        .requestMatchers("/actuator/**").hasRole("ADMIN")

                        // Endpoints de la aplicación
                        .requestMatchers("/api/public/**").permitAll()
                        .anyRequest().authenticated()
                )
                .build();
    }
}
```

### Puerto separado (recomendado en producción)

```yaml
# La app escucha en 8080, actuator en 9090
server:
  port: 8080

management:
  server:
    port: 9090          # Puerto separado para actuator
    address: 127.0.0.1  # Solo accesible desde localhost
```

---

## 9. Integración con Prometheus y Grafana

### Dependencia

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

### Configuración

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus,metrics
  prometheus:
    metrics:
      export:
        enabled: true
```

### Endpoint Prometheus

```bash
curl http://localhost:8080/actuator/prometheus
```

```
# HELP http_server_requests_seconds Duration of HTTP server request handling
# TYPE http_server_requests_seconds summary
http_server_requests_seconds_count{method="GET",status="200",uri="/api/v1/empleados"} 1523
http_server_requests_seconds_sum{method="GET",status="200",uri="/api/v1/empleados"} 45.234

# HELP jvm_memory_used_bytes The amount of used memory
# TYPE jvm_memory_used_bytes gauge
jvm_memory_used_bytes{area="heap",id="G1 Eden Space"} 52428800

# HELP pedidos_creados_total Número total de pedidos creados
# TYPE pedidos_creados_total counter
pedidos_creados_total{modulo="pedidos"} 847
```

### Prometheus config (prometheus.yml)

```yaml
scrape_configs:
  - job_name: 'sistema-gestion'
    metrics_path: '/actuator/prometheus'
    scrape_interval: 15s
    static_configs:
      - targets: ['app:8080']
```

---

## 10. Errores Comunes en Entrevistas

| Error | Realidad |
|-------|---------|
| "Actuator expone todo por defecto" | Solo `/health` está expuesto por defecto. Los demás requieren configuración |
| "/health siempre devuelve detalles" | Los detalles solo se muestran con `show-details: always` o `when-authorized` |
| "Los Health Indicators se ejecutan en cada request" | Spring los cachea. Se puede configurar el intervalo con `management.endpoint.health.cache.time-to-live` |
| "Actuator no se puede proteger" | Se puede proteger con Spring Security, puerto separado o ambos |
| "Las métricas personalizadas requieren librerías externas" | `MeterRegistry` está incluido en `starter-actuator`. Prometheus es opcional |
| "El endpoint /shutdown está habilitado por defecto" | No — está deshabilitado por defecto por seguridad |

---

## 11. Ejercicios

### Ejercicio 1: Configurar Actuator

1. Agregar `starter-actuator`
2. Exponer `/health`, `/info`, `/metrics` y `/loggers`
3. Configurar `/health` con `show-details: always`
4. Configurar `/info` con nombre de la app y versión

### Ejercicio 2: Health Indicator Personalizado

Crear un `HealthIndicator` que:
- Verifique la conectividad con una API externa (simulada)
- Incluya detalles: URL, tiempo de respuesta, código HTTP
- Devuelva `DOWN` si el tiempo de respuesta excede 5 segundos

### Ejercicio 3: Métricas de Negocio

Crear métricas personalizadas para un `PedidoService`:
- `Counter` de pedidos creados
- `Counter` de pedidos fallidos
- `Timer` de tiempo de procesamiento
- `Gauge` de pedidos pendientes
- Consultar las métricas vía `/actuator/metrics`

---

## 12. FAQ

**P: ¿Actuator afecta el rendimiento de la aplicación?**
R: Mínimamente. Los endpoints solo ejecutan lógica cuando se consultan. Las métricas de Micrometer son extremadamente eficientes.

**P: ¿Puedo usar Actuator sin Spring Security?**
R: Sí, pero es muy recomendable proteger los endpoints sensibles, especialmente en producción.

**P: ¿Cómo cacheo las respuestas de /health?**
R: Con `management.endpoint.health.cache.time-to-live=10s`. Útil si los health checks llaman a servicios externos.

**P: ¿Puedo crear endpoints de Actuator personalizados?**
R: Sí, con `@Endpoint(id = "miEndpoint")` y `@ReadOperation`, `@WriteOperation`.

---

## Checklist de Aprendizaje

- [ ] Agregar y configurar `starter-actuator`
- [ ] Exponer endpoints selectivamente
- [ ] Configurar `/health` con detalles y health groups
- [ ] Crear Health Indicators personalizados
- [ ] Configurar `/info` con datos del build y Git
- [ ] Consultar métricas con `/metrics`
- [ ] Crear métricas personalizadas con `MeterRegistry`
- [ ] Proteger endpoints de Actuator con Spring Security
- [ ] Integrar con Prometheus y Grafana
- [ ] Cambiar niveles de log en runtime con `/loggers`

---

> **Anterior:** [06 - DTO y Mapper](./06-dto-mapper.md) · **Siguiente:** [08 - DevTools y Tips](./08-devtools-tips.md)
