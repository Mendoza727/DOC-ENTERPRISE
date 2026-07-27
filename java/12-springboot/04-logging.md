# 04 — Logging en Spring Boot

> **Spring Boot 3.x · Java 21**
> SLF4J, Logback, niveles de log, MDC y logging estructurado.

---

## Tabla de Contenidos

1. [Arquitectura de logging](#1-arquitectura-de-logging)
2. [SLF4J — la fachada](#2-slf4j--la-fachada)
3. [Niveles de log](#3-niveles-de-log)
4. [Configuración en application.yml](#4-configuración-en-applicationyml)
5. [Configuración avanzada con logback-spring.xml](#5-configuración-avanzada-con-logback-springxml)
6. [MDC — Mapped Diagnostic Context](#6-mdc--mapped-diagnostic-context)
7. [Logging estructurado (JSON)](#7-logging-estructurado-json)
8. [Buenas prácticas empresariales](#8-buenas-prácticas-empresariales)
9. [Errores comunes en entrevistas](#9-errores-comunes-en-entrevistas)
10. [Ejercicios](#10-ejercicios)
11. [FAQ](#11-faq)

---

## 1. Arquitectura de Logging

```mermaid
graph LR
    subgraph "Tu código"
        APP["Logger (SLF4J)"]
    end

    subgraph "Fachada"
        SLF4J["SLF4J API"]
    end

    subgraph "Implementación"
        LB["Logback<br/>(default en Spring Boot)"]
    end

    subgraph "Destinos (Appenders)"
        CON["Consola"]
        FILE["Archivo"]
        JSON["JSON (ELK)"]
        SYSLOG["Syslog"]
    end

    APP --> SLF4J
    SLF4J --> LB
    LB --> CON
    LB --> FILE
    LB --> JSON
    LB --> SYSLOG
```

### ¿Por qué SLF4J + Logback?

| Componente | Rol | Alternativas |
|-----------|-----|-------------|
| **SLF4J** | Fachada (API abstracta) | JCL (Jakarta Commons Logging) |
| **Logback** | Implementación concreta | Log4j2, java.util.logging |

Spring Boot usa **SLF4J como fachada** y **Logback como implementación** por defecto. Esto permite cambiar la implementación sin modificar tu código.

---

## 2. SLF4J — La Fachada

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

@Service
public class PedidoService {

    // Crear el logger — UNA instancia por clase
    private static final Logger log = LoggerFactory.getLogger(PedidoService.class);

    private final PedidoRepository pedidoRepository;
    private final PagoService pagoService;

    public PedidoService(PedidoRepository pedidoRepository, PagoService pagoService) {
        this.pedidoRepository = pedidoRepository;
        this.pagoService = pagoService;
    }

    public PedidoResponse crearPedido(PedidoRequest request) {
        // TRACE — detalles internos muy finos (raramente habilitado)
        log.trace("Entrando a crearPedido con request: {}", request);

        // DEBUG — información útil para desarrollo
        log.debug("Creando pedido para cliente: {}, items: {}",
                request.clienteId(), request.items().size());

        // INFO — eventos importantes del flujo normal
        log.info("Pedido creado exitosamente: id={}, total={}",
                pedido.getId(), pedido.getTotal());

        // WARN — situación anormal pero no crítica
        if (pedido.getTotal().compareTo(new BigDecimal("10000")) > 0) {
            log.warn("Pedido #{} con monto alto: {} — requiere aprobación manual",
                    pedido.getId(), pedido.getTotal());
        }

        // ERROR — error que requiere atención
        try {
            pagoService.procesar(pedido);
        } catch (PagoException e) {
            log.error("Error procesando pago para pedido #{}: {}",
                    pedido.getId(), e.getMessage(), e);  // 'e' imprime stack trace
            throw new PedidoException("Error en el pago", e);
        }

        return PedidoResponse.from(pedido);
    }
}
```

### Placeholders `{}` — SIEMPRE usar en lugar de concatenación

```java
// CORRECTO — los placeholders {} evitan concatenación innecesaria
log.debug("Producto {} con precio {}", producto.getNombre(), producto.getPrecio());

// INCORRECTO — concatena SIEMPRE, incluso si el nivel DEBUG está desactivado
log.debug("Producto " + producto.getNombre() + " con precio " + producto.getPrecio());

// El beneficio: si el nivel DEBUG está desactivado,
// con {} la concatenación NO se ejecuta (ahorra CPU y memoria)
```

### Logger con Lombok (opcional)

```java
// Con Lombok — evita el boilerplate del LoggerFactory
@Slf4j  // Genera: private static final Logger log = LoggerFactory.getLogger(PedidoService.class);
@Service
public class PedidoService {

    public void procesar() {
        log.info("Procesando pedido...");
    }
}
```

---

## 3. Niveles de Log

```mermaid
graph TB
    TRACE["TRACE<br/>(más detallado)"] --> DEBUG
    DEBUG["DEBUG"] --> INFO
    INFO["INFO"] --> WARN
    WARN["WARN"] --> ERROR
    ERROR["ERROR<br/>(más severo)"]

    style TRACE fill:#9E9E9E,color:#fff
    style DEBUG fill:#2196F3,color:#fff
    style INFO fill:#4CAF50,color:#fff
    style WARN fill:#FF9800,color:#fff
    style ERROR fill:#F44336,color:#fff
```

| Nivel | Cuándo usar | Ejemplo |
|-------|-------------|---------|
| **TRACE** | Detalles internos muy finos | Valores de variables, flujo paso a paso |
| **DEBUG** | Información útil para depuración | Parámetros de entrada, resultados intermedios |
| **INFO** | Eventos importantes del flujo normal | Inicio/fin de operación, métricas de negocio |
| **WARN** | Situación anómala pero recuperable | Timeout en reintento, recurso cercano al límite |
| **ERROR** | Error que requiere atención | Excepción inesperada, servicio externo caído |

### Configuración por ambiente

| Ambiente | Nivel root | Nivel app | Nivel Spring |
|----------|-----------|-----------|-------------|
| **Desarrollo** | DEBUG | DEBUG | DEBUG |
| **Testing** | INFO | DEBUG | WARN |
| **Staging** | INFO | INFO | WARN |
| **Producción** | WARN | INFO | WARN |

---

## 4. Configuración en application.yml

```yaml
# --- Desarrollo ---
logging:
  level:
    root: INFO                                    # Nivel base
    com.empresa: DEBUG                            # Tu código en DEBUG
    com.empresa.repository: TRACE                 # Queries SQL detalladas
    org.springframework.web: DEBUG                # Requests HTTP
    org.springframework.security: DEBUG           # Seguridad
    org.hibernate.SQL: DEBUG                      # Queries SQL
    org.hibernate.type.descriptor.sql.BasicBinder: TRACE  # Valores de params

  # Patrón de log en consola
  pattern:
    console: "%d{HH:mm:ss.SSS} %highlight(%-5level) [%thread] %cyan(%logger{36}) — %msg%n"
    file: "%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level [%thread] %logger{36} — %msg%n"

  # Archivo de log
  file:
    name: logs/aplicacion.log                     # Ruta del archivo
    path: logs/                                   # Directorio (si no defines name)

  # Rotación de archivos
  logback:
    rollingpolicy:
      max-file-size: 50MB                         # Máximo por archivo
      max-history: 30                             # Días de retención
      total-size-cap: 2GB                         # Máximo total
      clean-history-on-start: false               # Limpiar al arrancar
```

```yaml
# --- Producción ---
logging:
  level:
    root: WARN
    com.empresa: INFO
    org.springframework: WARN
    org.hibernate: WARN

  file:
    name: /var/log/app/sistema-gestion.log

  logback:
    rollingpolicy:
      max-file-size: 100MB
      max-history: 90
      total-size-cap: 10GB
```

---

## 5. Configuración Avanzada con logback-spring.xml

Para configuraciones que van más allá de `application.yml`, usa `logback-spring.xml`.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- logback-spring.xml — en src/main/resources/ -->
<!-- Usar "logback-spring.xml" (no "logback.xml") para soporte de profiles Spring -->
<configuration scan="true" scanPeriod="30 seconds">

    <!-- Incluir defaults de Spring Boot -->
    <include resource="org/springframework/boot/logging/logback/defaults.xml"/>

    <!-- Variables desde application.yml -->
    <springProperty scope="context" name="APP_NAME"
                    source="spring.application.name" defaultValue="app"/>

    <!-- ========== CONSOLA ========== -->
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} %highlight(%-5level) [%15.15thread] %cyan(%-40.40logger{39}) — %msg%n</pattern>
        </encoder>
    </appender>

    <!-- ========== ARCHIVO CON ROTACIÓN ========== -->
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/${APP_NAME}.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <fileNamePattern>logs/${APP_NAME}-%d{yyyy-MM-dd}.%i.log.gz</fileNamePattern>
            <maxFileSize>100MB</maxFileSize>
            <maxHistory>90</maxHistory>
            <totalSizeCap>10GB</totalSizeCap>
        </rollingPolicy>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level [%thread] [%X{requestId}] %logger{36} — %msg%n</pattern>
        </encoder>
    </appender>

    <!-- ========== ARCHIVO JSON (para ELK/Datadog) ========== -->
    <appender name="JSON_FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/${APP_NAME}-json.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <fileNamePattern>logs/${APP_NAME}-json-%d{yyyy-MM-dd}.%i.log.gz</fileNamePattern>
            <maxFileSize>100MB</maxFileSize>
            <maxHistory>30</maxHistory>
        </rollingPolicy>
        <encoder class="net.logstash.logback.encoder.LogstashEncoder">
            <customFields>{"app":"${APP_NAME}","env":"${SPRING_PROFILES_ACTIVE:-unknown}"}</customFields>
        </encoder>
    </appender>

    <!-- ========== PERFILES ========== -->

    <!-- Desarrollo: consola con colores -->
    <springProfile name="dev">
        <root level="INFO">
            <appender-ref ref="CONSOLE"/>
        </root>
        <logger name="com.empresa" level="DEBUG"/>
        <logger name="org.springframework.web" level="DEBUG"/>
        <logger name="org.hibernate.SQL" level="DEBUG"/>
    </springProfile>

    <!-- Producción: archivo + JSON, sin consola detallada -->
    <springProfile name="prod">
        <root level="WARN">
            <appender-ref ref="FILE"/>
            <appender-ref ref="JSON_FILE"/>
        </root>
        <logger name="com.empresa" level="INFO"/>
    </springProfile>

    <!-- Default: si no hay perfil activo -->
    <springProfile name="default">
        <root level="INFO">
            <appender-ref ref="CONSOLE"/>
            <appender-ref ref="FILE"/>
        </root>
    </springProfile>

</configuration>
```

---

## 6. MDC — Mapped Diagnostic Context

**MDC** permite agregar contexto a TODOS los logs dentro de un request, sin pasarlo explícitamente.

```mermaid
graph LR
    REQ["Request HTTP"] --> FILTER["MDC Filter<br/>(agrega requestId, userId)"]
    FILTER --> CTRL["Controller<br/>log con MDC"]
    CTRL --> SVC["Service<br/>log con MDC"]
    SVC --> REPO["Repository<br/>log con MDC"]

    style FILTER fill:#FF9800,color:#fff
```

### Filtro MDC

```java
/**
 * Filtro que agrega contexto a todos los logs del request.
 * Cada línea de log incluirá automáticamente requestId, userId, etc.
 */
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class MdcFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain) throws ServletException, IOException {

        try {
            // Agregar contexto al MDC
            String requestId = Optional.ofNullable(request.getHeader("X-Request-Id"))
                    .orElse(UUID.randomUUID().toString().substring(0, 8));

            MDC.put("requestId", requestId);
            MDC.put("method", request.getMethod());
            MDC.put("path", request.getRequestURI());
            MDC.put("ip", request.getRemoteAddr());

            // Usuario autenticado (si existe)
            Authentication auth = SecurityContextHolder.getContext().getAuthentication();
            if (auth != null && auth.isAuthenticated()) {
                MDC.put("userId", auth.getName());
            }

            // Agregar requestId al response header para trazabilidad
            response.addHeader("X-Request-Id", requestId);

            filterChain.doFilter(request, response);

        } finally {
            // SIEMPRE limpiar el MDC para evitar memory leaks
            MDC.clear();
        }
    }
}
```

### Patrón de log con MDC

```xml
<!-- En logback-spring.xml -->
<pattern>%d{HH:mm:ss.SSS} %-5level [%thread] [reqId=%X{requestId}] [user=%X{userId}] %logger{36} — %msg%n</pattern>
```

### Resultado en logs

```
14:32:15.123 INFO  [http-nio-1] [reqId=a1b2c3d4] [user=juan@empresa.com] PedidoService — Creando pedido para cliente 42
14:32:15.234 DEBUG [http-nio-1] [reqId=a1b2c3d4] [user=juan@empresa.com] InventarioService — Verificando stock para 3 productos
14:32:15.345 INFO  [http-nio-1] [reqId=a1b2c3d4] [user=juan@empresa.com] PedidoService — Pedido #1001 creado. Total: $2,500.00
```

> **Clave:** Todos los logs del mismo request comparten el `requestId` — facilita buscar en herramientas como ELK/Grafana.

---

## 7. Logging Estructurado (JSON)

En producción, los logs en texto plano son difíciles de analizar. El **logging estructurado** genera JSON que las herramientas (ELK, Datadog, Splunk) pueden indexar.

### Dependencia

```xml
<dependency>
    <groupId>net.logstash.logback</groupId>
    <artifactId>logstash-logback-encoder</artifactId>
    <version>7.4</version>
</dependency>
```

### Configuración

```xml
<!-- En logback-spring.xml -->
<springProfile name="prod">
    <appender name="JSON" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="net.logstash.logback.encoder.LogstashEncoder">
            <customFields>
                {"app":"sistema-gestion","version":"3.2.1"}
            </customFields>
            <includeMdcKeyName>requestId</includeMdcKeyName>
            <includeMdcKeyName>userId</includeMdcKeyName>
        </encoder>
    </appender>

    <root level="INFO">
        <appender-ref ref="JSON"/>
    </root>
</springProfile>
```

### Resultado

```json
{
    "@timestamp": "2024-11-15T14:32:15.123Z",
    "@version": "1",
    "level": "INFO",
    "logger_name": "com.empresa.pedido.PedidoService",
    "thread_name": "http-nio-1",
    "message": "Pedido #1001 creado. Total: $2,500.00",
    "app": "sistema-gestion",
    "version": "3.2.1",
    "requestId": "a1b2c3d4",
    "userId": "juan@empresa.com",
    "stack_trace": null
}
```

### Spring Boot 3.4+ — Logging estructurado nativo

```yaml
# Spring Boot 3.4+ incluye soporte nativo sin dependencias extra
logging:
  structured:
    format:
      console: ecs    # Elastic Common Schema
      file: logstash  # Logstash JSON
```

---

## 8. Buenas Prácticas Empresariales

### Qué loguear y qué NO

| Loguear | NO Loguear |
|---------|-----------|
| Inicio y fin de operaciones importantes | Contraseñas o tokens |
| Errores con contexto suficiente | Datos personales (GDPR) |
| Métricas de negocio (pedidos, pagos) | Números de tarjeta de crédito |
| IDs de entidades para trazabilidad | Datos médicos o financieros |
| Tiempo de ejecución de operaciones lentas | Contenido de archivos grandes |

### Ejemplo de logging efectivo

```java
@Service
public class TransferenciaService {

    private static final Logger log = LoggerFactory.getLogger(TransferenciaService.class);

    @Transactional
    public TransferenciaResponse transferir(TransferenciaRequest request) {
        // INFO: evento de negocio importante
        log.info("Iniciando transferencia: origen={}, destino={}, monto={}",
                request.cuentaOrigen(), request.cuentaDestino(), request.monto());

        Cuenta origen = cuentaRepository.findById(request.cuentaOrigen())
                .orElseThrow(() -> {
                    // WARN: dato no encontrado (puede ser error del usuario)
                    log.warn("Cuenta origen no encontrada: {}", request.cuentaOrigen());
                    return new CuentaNoEncontradaException(request.cuentaOrigen());
                });

        if (origen.getSaldo().compareTo(request.monto()) < 0) {
            // WARN: regla de negocio violada
            log.warn("Saldo insuficiente en cuenta {}: saldo={}, solicitado={}",
                    origen.getId(), origen.getSaldo(), request.monto());
            throw new SaldoInsuficienteException(origen.getId());
        }

        try {
            ejecutarTransferencia(origen, request);

            // INFO: operación completada exitosamente
            log.info("Transferencia completada: origen={}, destino={}, monto={}, nuevoSaldo={}",
                    request.cuentaOrigen(), request.cuentaDestino(),
                    request.monto(), origen.getSaldo());

        } catch (Exception e) {
            // ERROR: fallo inesperado — incluir stack trace
            log.error("Error en transferencia origen={} destino={}: {}",
                    request.cuentaOrigen(), request.cuentaDestino(),
                    e.getMessage(), e);
            throw e;
        }

        return TransferenciaResponse.exitosa(request);
    }
}
```

---

## 9. Errores Comunes en Entrevistas

| Error | Realidad |
|-------|---------|
| "System.out.println es suficiente para logs" | No — no tiene niveles, no se puede filtrar, no tiene timestamp, no rota |
| "Log4j y SLF4J son lo mismo" | SLF4J es una **fachada** (API); Log4j es una **implementación** |
| "Poner todo en DEBUG es buena idea" | En producción genera gigabytes de logs, afecta rendimiento y dificulta encontrar errores |
| "Los logs no afectan el rendimiento" | Loguear en exceso (especialmente con concatenación `+`) consume CPU y I/O |
| "MDC se limpia solo" | NO — debes llamar `MDC.clear()` en un `finally` para evitar memory leaks |
| "El nivel ERROR detiene la aplicación" | No — solo indica severidad. La aplicación continúa ejecutándose |

---

## 10. Ejercicios

### Ejercicio 1: Configuración por Perfil

Configurar en `application.yml`:
- Perfil `dev`: logs en consola, nivel DEBUG para tu paquete
- Perfil `prod`: logs en archivo con rotación, nivel INFO, sin SQL

### Ejercicio 2: MDC con Filtro

Crear un `MdcFilter` que:
- Genere un `requestId` único para cada request
- Incluya método HTTP, path y IP del cliente
- Limpie el MDC en el `finally`
- Configurar el patrón de log para mostrar el `requestId`

### Ejercicio 3: Logging Estructurado

Configurar `logback-spring.xml` para:
- En perfil `dev`: consola con colores
- En perfil `prod`: JSON con `LogstashEncoder`
- Incluir campos personalizados: app, versión, ambiente

---

## 11. FAQ

**P: ¿`@Slf4j` de Lombok o `LoggerFactory` manual?**
R: Ambos son válidos. `@Slf4j` reduce boilerplate. Sin Lombok, usa `LoggerFactory.getLogger(MiClase.class)`.

**P: ¿Cómo cambiar el nivel de log en runtime?**
R: Con Actuator: `POST /actuator/loggers/com.empresa` con body `{"configuredLevel": "DEBUG"}`.

**P: ¿Log4j2 o Logback?**
R: Logback es el default de Spring Boot y cubre el 95% de los casos. Log4j2 es ligeramente más rápido con async loggers.

**P: ¿Los logs deben ir a stdout o a archivos en Docker?**
R: En Docker, los logs deben ir a **stdout/stderr**. El orquestador (Docker, Kubernetes) los captura automáticamente.

---

## Checklist de Aprendizaje

- [ ] Usar SLF4J con placeholders `{}` (nunca concatenación)
- [ ] Conocer los niveles de log y cuándo usar cada uno
- [ ] Configurar niveles por paquete en application.yml
- [ ] Crear `logback-spring.xml` con appenders de consola y archivo
- [ ] Usar `<springProfile>` para configuración por perfil
- [ ] Implementar MDC con filtro para trazabilidad de requests
- [ ] Configurar logging estructurado (JSON) para producción
- [ ] Aplicar buenas prácticas: qué loguear y qué no

---

> **Anterior:** [03 - Starters y Auto-configuración](./03-starters-autoconfiguration.md) · **Siguiente:** [05 - Manejo de Errores](./05-manejo-errores.md)
