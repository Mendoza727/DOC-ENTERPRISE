# 09 - Buenas Prácticas para APIs REST

## Introducción

Este documento recopila las mejores prácticas para diseñar, implementar y mantener APIs REST profesionales con Spring Boot 3.x. Cubre convenciones de naming, respuestas estándar, CORS, rate limiting y más.

---

## 1. Convenciones de Naming

### URIs

| Regla | Correcto | Incorrecto |
|-------|----------|------------|
| Sustantivos en plural | `/api/v1/productos` | `/api/v1/producto` |
| Minúsculas | `/api/v1/productos` | `/api/v1/Productos` |
| Guiones (kebab-case) | `/api/v1/lineas-pedido` | `/api/v1/lineasPedido` |
| Sin verbos | `GET /productos` | `GET /obtenerProductos` |
| Sin extensiones | `/productos/42` | `/productos/42.json` |
| Jerarquía clara | `/clientes/5/pedidos` | `/pedidos-cliente-5` |
| Prefijo versionado | `/api/v1/productos` | `/productos` |
| Sin trailing slash | `/productos` | `/productos/` |

### Campos JSON

```java
// CORRECTO: camelCase para campos JSON (convención de Jackson por defecto)
public record ProductoDTO(
    Long id,
    String nombreProducto,       // camelCase
    BigDecimal precioUnitario,   // camelCase
    String categoriaNombre,      // camelCase
    LocalDateTime creadoEn       // camelCase
) {}

// Si necesitas snake_case (ej: compatibilidad con Python):
// application.yml
// spring.jackson.property-naming-strategy: SNAKE_CASE
```

---

## 2. Estructura de Respuesta Estándar

### Respuesta de Éxito

```java
/**
 * Wrapper genérico para respuestas exitosas de la API.
 * Proporciona una estructura consistente en todas las respuestas.
 */
public record ApiResponse<T>(
    boolean exito,
    String mensaje,
    T datos,
    LocalDateTime timestamp
) {
    // Factory para respuestas exitosas
    public static <T> ApiResponse<T> ok(T datos) {
        return new ApiResponse<>(true, "Operación exitosa", datos, LocalDateTime.now());
    }

    public static <T> ApiResponse<T> ok(String mensaje, T datos) {
        return new ApiResponse<>(true, mensaje, datos, LocalDateTime.now());
    }

    // Factory para creación
    public static <T> ApiResponse<T> created(T datos) {
        return new ApiResponse<>(true, "Recurso creado exitosamente", datos, LocalDateTime.now());
    }
}

// Uso en controller
@GetMapping("/{id}")
public ResponseEntity<ApiResponse<ProductoDTO>> obtener(@PathVariable Long id) {
    ProductoDTO producto = productoService.buscarPorId(id);
    return ResponseEntity.ok(ApiResponse.ok(producto));
}

@PostMapping
public ResponseEntity<ApiResponse<ProductoDTO>> crear(
        @Valid @RequestBody ProductoRequestDTO request) {
    ProductoDTO creado = productoService.crear(request);
    return ResponseEntity.status(HttpStatus.CREATED)
        .body(ApiResponse.created(creado));
}
```

### Respuesta de Error

```java
public record ApiErrorResponse(
    boolean exito,
    int status,
    String error,
    String mensaje,
    String path,
    List<FieldError> errores,
    LocalDateTime timestamp
) {
    public record FieldError(String campo, String mensaje) {}

    public static ApiErrorResponse of(int status, String error,
                                       String mensaje, String path) {
        return new ApiErrorResponse(
            false, status, error, mensaje, path, List.of(), LocalDateTime.now());
    }
}
```

### JSON de Respuesta Consistente

```json
// Éxito
{
    "exito": true,
    "mensaje": "Operación exitosa",
    "datos": {
        "id": 42,
        "nombre": "Laptop Gaming",
        "precio": 1299.99
    },
    "timestamp": "2026-07-25T14:30:00"
}

// Error
{
    "exito": false,
    "status": 404,
    "error": "Not Found",
    "mensaje": "Producto con ID 999 no encontrado",
    "path": "/api/v1/productos/999",
    "errores": [],
    "timestamp": "2026-07-25T14:31:00"
}
```

---

## 3. Configuración CORS

### ¿Qué es CORS?

```mermaid
sequenceDiagram
    participant B as Navegador (localhost:3000)
    participant A as API (localhost:8080)

    Note over B,A: Sin CORS - Bloqueado por el navegador
    B->>A: GET /api/productos (Origin: localhost:3000)
    A-->>B: ❌ Bloqueado - no hay header CORS

    Note over B,A: Con CORS configurado
    B->>A: OPTIONS /api/productos (Preflight)
    A-->>B: Access-Control-Allow-Origin: localhost:3000
    B->>A: GET /api/productos
    A-->>B: ✅ Datos + headers CORS
```

### Configuración Global

```java
@Configuration
public class CorsConfig implements WebMvcConfigurer {

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
            // Orígenes permitidos (en producción, ser específico)
            .allowedOrigins(
                "http://localhost:3000",     // React dev
                "http://localhost:5173",     // Vite dev
                "https://mitienda.com"       // Producción
            )
            // Métodos HTTP permitidos
            .allowedMethods("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS")
            // Headers que el cliente puede enviar
            .allowedHeaders(
                "Authorization",
                "Content-Type",
                "Accept",
                "X-Requested-With",
                "X-API-Version"
            )
            // Headers que el cliente puede leer de la respuesta
            .exposedHeaders(
                "Authorization",
                "X-Total-Count",
                "X-Rate-Limit-Remaining"
            )
            // Permitir cookies/credenciales
            .allowCredentials(true)
            // Tiempo de caché del preflight (en segundos)
            .maxAge(3600);
    }
}
```

### CORS con Spring Security

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            // Habilitar CORS con la configuración definida
            .cors(cors -> cors.configurationSource(corsConfigurationSource()))
            .csrf(csrf -> csrf.disable()) // Deshabilitar CSRF para APIs stateless
            .authorizeHttpRequests(auth -> auth
                .requestMatchers(HttpMethod.OPTIONS, "/**").permitAll() // Preflight
                .requestMatchers("/api/v1/auth/**").permitAll()
                .anyRequest().authenticated()
            );
        return http.build();
    }

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of(
            "http://localhost:3000",
            "https://mitienda.com"
        ));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE"));
        config.setAllowedHeaders(List.of("*"));
        config.setExposedHeaders(List.of("Authorization"));
        config.setAllowCredentials(true);
        config.setMaxAge(3600L);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/api/**", config);
        return source;
    }
}
```

### CORS por Controller (Específico)

```java
// CORS solo para este controller
@RestController
@RequestMapping("/api/v1/publico")
@CrossOrigin(
    origins = "*",              // Cualquier origen
    methods = {RequestMethod.GET},  // Solo GET
    maxAge = 3600
)
public class PublicoController {

    @GetMapping("/catalogo")
    public ResponseEntity<List<ProductoDTO>> catalogo() {
        return ResponseEntity.ok(productoService.listarPublicos());
    }
}
```

---

## 4. Rate Limiting

El rate limiting protege la API contra abuso y asegura disponibilidad para todos los clientes.

### Con Bucket4j

```xml
<dependency>
    <groupId>com.bucket4j</groupId>
    <artifactId>bucket4j-core</artifactId>
    <version>8.10.1</version>
</dependency>
```

```java
/**
 * Filtro de rate limiting basado en IP del cliente.
 * Permite N peticiones por intervalo de tiempo.
 */
@Component
@Order(1) // Ejecutar antes que otros filtros
public class RateLimitFilter extends OncePerRequestFilter {

    // Cache de buckets por IP (en producción usar Redis)
    private final Map<String, Bucket> bucketCache = new ConcurrentHashMap<>();

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                     HttpServletResponse response,
                                     FilterChain filterChain)
            throws ServletException, IOException {

        String clientIp = obtenerIpCliente(request);
        Bucket bucket = bucketCache.computeIfAbsent(clientIp, this::crearBucket);

        ConsumptionProbe probe = bucket.tryConsumeAndReturnRemaining(1);

        // Agregar headers de rate limit (estándar)
        response.setHeader("X-Rate-Limit-Limit", "100");
        response.setHeader("X-Rate-Limit-Remaining",
            String.valueOf(probe.getRemainingTokens()));

        if (probe.isConsumed()) {
            // Petición permitida
            filterChain.doFilter(request, response);
        } else {
            // Rate limit excedido
            long waitSeconds = probe.getNanosToWaitForRefill() / 1_000_000_000;
            response.setHeader("X-Rate-Limit-Retry-After",
                String.valueOf(waitSeconds));
            response.setStatus(HttpStatus.TOO_MANY_REQUESTS.value());
            response.setContentType(MediaType.APPLICATION_JSON_VALUE);
            response.getWriter().write("""
                {
                    "status": 429,
                    "error": "Too Many Requests",
                    "mensaje": "Has excedido el límite de peticiones. Intenta en %d segundos.",
                    "timestamp": "%s"
                }
                """.formatted(waitSeconds, LocalDateTime.now()));
        }
    }

    /**
     * Crea un bucket con los límites:
     * - 100 peticiones por minuto
     * - 10 peticiones por segundo (burst)
     */
    private Bucket crearBucket(String ip) {
        return Bucket.builder()
            .addLimit(Bandwidth.classic(100,
                Refill.intervally(100, Duration.ofMinutes(1))))
            .addLimit(Bandwidth.classic(10,
                Refill.intervally(10, Duration.ofSeconds(1))))
            .build();
    }

    private String obtenerIpCliente(HttpServletRequest request) {
        String xForwardedFor = request.getHeader("X-Forwarded-For");
        if (xForwardedFor != null && !xForwardedFor.isBlank()) {
            return xForwardedFor.split(",")[0].trim();
        }
        return request.getRemoteAddr();
    }
}
```

---

## 5. Compresión de Respuestas

```yaml
# application.yml - Habilitar compresión GZIP
server:
  compression:
    enabled: true
    mime-types: application/json,application/xml,text/html,text/plain
    min-response-size: 1024  # Solo comprimir respuestas > 1KB
```

---

## 6. Logging de Peticiones

```java
/**
 * Filtro que registra información de cada petición HTTP.
 * Útil para debugging y auditoría.
 */
@Component
@Slf4j
public class RequestLoggingFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                     HttpServletResponse response,
                                     FilterChain filterChain)
            throws ServletException, IOException {

        long inicio = System.currentTimeMillis();
        String requestId = UUID.randomUUID().toString().substring(0, 8);

        // Agregar request ID al header de respuesta
        response.setHeader("X-Request-Id", requestId);

        // Agregar al MDC para que aparezca en todos los logs de esta petición
        MDC.put("requestId", requestId);

        try {
            log.info("[{}] {} {} - IP: {} - User-Agent: {}",
                requestId,
                request.getMethod(),
                request.getRequestURI(),
                request.getRemoteAddr(),
                request.getHeader("User-Agent"));

            filterChain.doFilter(request, response);

        } finally {
            long duracion = System.currentTimeMillis() - inicio;
            log.info("[{}] {} {} - Status: {} - Duración: {}ms",
                requestId,
                request.getMethod(),
                request.getRequestURI(),
                response.getStatus(),
                duracion);
            MDC.remove("requestId");
        }
    }
}
```

---

## 7. DTOs: Separar Entrada de Salida

```java
// DTO de ENTRADA - lo que el cliente envía
// Solo los campos que el cliente puede/debe proporcionar
public record ProductoRequestDTO(
    @NotBlank String nombre,
    @NotNull @Positive BigDecimal precio,
    String descripcion,
    @NotNull Long categoriaId
) {}

// DTO de SALIDA - lo que la API devuelve
// Incluye campos calculados, relaciones resueltas, etc.
public record ProductoResponseDTO(
    Long id,                      // Generado por la BD
    String nombre,
    BigDecimal precio,
    BigDecimal precioConImpuesto, // Calculado
    String descripcion,
    String categoriaNombre,       // Relación resuelta
    Integer stock,
    Boolean activo,
    LocalDateTime creadoEn,       // Generado automáticamente
    LocalDateTime actualizadoEn   // Generado automáticamente
) {}

// NUNCA exponer entidades JPA directamente
// INCORRECTO:
@GetMapping("/{id}")
public Producto obtener(@PathVariable Long id) {
    return productoRepository.findById(id).orElseThrow(); // ❌ Expone la entidad
}

// CORRECTO:
@GetMapping("/{id}")
public ResponseEntity<ProductoResponseDTO> obtener(@PathVariable Long id) {
    return ResponseEntity.ok(productoService.buscarPorId(id)); // ✅ Retorna DTO
}
```

---

## 8. Manejo Global de Excepciones

```java
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    // 400 - Validación
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiErrorResponse> handleValidation(
            MethodArgumentNotValidException ex, HttpServletRequest request) {
        var errores = ex.getFieldErrors().stream()
            .map(e -> new ApiErrorResponse.FieldError(e.getField(), e.getDefaultMessage()))
            .toList();
        return ResponseEntity.badRequest().body(ApiErrorResponse.validation(
            request.getRequestURI(), errores));
    }

    // 404 - No encontrado
    @ExceptionHandler(RecursoNoEncontradoException.class)
    public ResponseEntity<ApiErrorResponse> handleNotFound(
            RecursoNoEncontradoException ex, HttpServletRequest request) {
        return ResponseEntity.status(404)
            .body(ApiErrorResponse.of(404, "Not Found",
                ex.getMessage(), request.getRequestURI()));
    }

    // 409 - Conflicto
    @ExceptionHandler(RecursoDuplicadoException.class)
    public ResponseEntity<ApiErrorResponse> handleConflict(
            RecursoDuplicadoException ex, HttpServletRequest request) {
        return ResponseEntity.status(409)
            .body(ApiErrorResponse.of(409, "Conflict",
                ex.getMessage(), request.getRequestURI()));
    }

    // 500 - Error genérico (NUNCA exponer detalles internos)
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiErrorResponse> handleGeneric(
            Exception ex, HttpServletRequest request) {
        log.error("Error no controlado en {}: {}", request.getRequestURI(), ex.getMessage(), ex);
        return ResponseEntity.status(500)
            .body(ApiErrorResponse.of(500, "Internal Server Error",
                "Ha ocurrido un error interno", request.getRequestURI()));
    }
}
```

---

## 9. Configuración de Jackson

```java
@Configuration
public class JacksonConfig {

    @Bean
    public Jackson2ObjectMapperBuilderCustomizer jacksonCustomizer() {
        return builder -> builder
            // No fallar por campos desconocidos en el request
            .featuresToDisable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES)
            // No incluir campos null en la respuesta
            .serializationInclusion(JsonInclude.Include.NON_NULL)
            // Formato de fechas ISO-8601
            .serializers(new LocalDateTimeSerializer(
                DateTimeFormatter.ISO_LOCAL_DATE_TIME))
            // No serializar fechas como timestamps numéricos
            .featuresToDisable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
    }
}
```

---

## 10. Health Checks y Actuator

```yaml
# application.yml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
      base-path: /actuator
  endpoint:
    health:
      show-details: when-authorized  # Solo mostrar detalles a autenticados
  info:
    env:
      enabled: true

info:
  app:
    name: API Tienda Online
    version: 1.0.0
    description: API REST para gestión de tienda
```

---

## Checklist de Revisión para APIs REST

### Diseño
- [ ] URIs usan sustantivos en plural y minúsculas
- [ ] Versionado implementado desde el inicio (`/api/v1/`)
- [ ] Recursos anidados para relaciones (`/clientes/{id}/pedidos`)
- [ ] Sin verbos en las URIs

### Implementación
- [ ] DTOs separados para entrada y salida
- [ ] Validaciones con Bean Validation (`@Valid`)
- [ ] Paginación en todos los endpoints de listado
- [ ] Status codes correctos (201 para POST, 204 para DELETE)
- [ ] Header `Location` en respuestas 201
- [ ] Manejo global de excepciones (`@RestControllerAdvice`)

### Seguridad
- [ ] CORS configurado correctamente
- [ ] CSRF deshabilitado para APIs stateless
- [ ] Rate limiting implementado
- [ ] Autenticación con JWT o OAuth2
- [ ] No exponer stack traces en errores

### Calidad
- [ ] Documentación con OpenAPI/Swagger
- [ ] Logging estructurado de peticiones
- [ ] Compresión GZIP habilitada
- [ ] Tests de integración para cada endpoint
- [ ] Health checks configurados

---

## Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Usar verbos en las URIs | Los verbos HTTP expresan la acción |
| No versionar la API | Incluir `/v1/` desde el inicio |
| Retornar entidades JPA | Siempre usar DTOs |
| No manejar CORS | Configurar explícitamente los orígenes permitidos |
| Ignorar rate limiting | Proteger contra abuso con límites por IP/token |
| No comprimir respuestas | Habilitar GZIP para respuestas > 1KB |
| No paginar listados | Paginar siempre con tamaño máximo |
| Exponer info interna en errores 500 | Mensajes genéricos al cliente, detalles en logs |

---

## FAQ - Preguntas Frecuentes

**¿Debo usar DTOs para todo?**
Sí. Siempre separar las entidades JPA de los objetos de la API. Esto evita problemas de serialización circular, lazy loading, y te da control total sobre qué campos expones.

**¿CORS en frontend o backend?**
CORS se configura en el **backend**. El navegador envía la petición preflight (OPTIONS) y el servidor responde con los headers CORS. Sin configuración del backend, el navegador bloquea la petición.

**¿Cuántas peticiones por minuto es razonable?**
Depende del caso. Para APIs públicas, 60-100/min es común. Para APIs internas autenticadas, 500-1000/min. Para webhooks, 10-20/min.

---

## Ejercicios Prácticos

### Ejercicio 1
Implementa una API REST completa para un sistema de blog (posts, comentarios, usuarios) aplicando todas las buenas prácticas de este documento.

### Ejercicio 2
Configura CORS, rate limiting, logging de peticiones y compresión en un proyecto existente.

### Ejercicio 3
Crea un `@RestControllerAdvice` completo que maneje al menos 8 tipos de excepciones con respuestas estandarizadas.

---

## Enlaces y Referencias

- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines)
- [Google API Design Guide](https://cloud.google.com/apis/design)
- [Zalando RESTful API Guidelines](https://opensource.zalando.com/restful-api-guidelines/)
- [JSON:API Specification](https://jsonapi.org/)
- [Spring Boot Production-ready Features](https://docs.spring.io/spring-boot/reference/actuator/index.html)
