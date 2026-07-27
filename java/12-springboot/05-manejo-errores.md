# 05 — Manejo de Errores en Spring Boot

> **Spring Boot 3.x · Java 21**
> `@ControllerAdvice`, `@ExceptionHandler`, ProblemDetail (RFC 7807) y GlobalExceptionHandler.

---

## Tabla de Contenidos

1. [Manejo por defecto de Spring Boot](#1-manejo-por-defecto-de-spring-boot)
2. [Excepciones personalizadas](#2-excepciones-personalizadas)
3. [@ControllerAdvice y @ExceptionHandler](#3-controlleradvice-y-exceptionhandler)
4. [ProblemDetail — RFC 7807](#4-problemdetail--rfc-7807)
5. [GlobalExceptionHandler completo](#5-globalexceptionhandler-completo)
6. [Errores de validación](#6-errores-de-validación)
7. [Errores de seguridad](#7-errores-de-seguridad)
8. [Logging de errores](#8-logging-de-errores)
9. [Errores comunes en entrevistas](#9-errores-comunes-en-entrevistas)
10. [Ejercicios](#10-ejercicios)
11. [FAQ](#11-faq)

---

## 1. Manejo por Defecto de Spring Boot

Sin configuración personalizada, Spring Boot devuelve una respuesta genérica:

```json
// Respuesta por defecto — poco informativa
{
    "timestamp": "2024-11-15T10:30:00.000+00:00",
    "status": 404,
    "error": "Not Found",
    "path": "/api/v1/productos/999"
}
```

### Configuración del manejo por defecto

```yaml
server:
  error:
    include-message: always           # Incluir mensaje de la excepción
    include-binding-errors: always    # Incluir errores de validación
    include-stacktrace: never         # NUNCA en producción
    include-exception: false          # No exponer nombre de la clase
```

> **Problema:** La respuesta por defecto no es consistente ni informativa. Necesitamos un **manejo global personalizado**.

---

## 2. Excepciones Personalizadas

```java
/**
 * Excepción base de la aplicación.
 * Todas las excepciones de negocio extienden esta clase.
 */
public abstract class ApplicationException extends RuntimeException {

    private final HttpStatus httpStatus;
    private final String codigo;

    protected ApplicationException(String message, HttpStatus httpStatus, String codigo) {
        super(message);
        this.httpStatus = httpStatus;
        this.codigo = codigo;
    }

    protected ApplicationException(String message, HttpStatus httpStatus, String codigo, Throwable cause) {
        super(message, cause);
        this.httpStatus = httpStatus;
        this.codigo = codigo;
    }

    public HttpStatus getHttpStatus() { return httpStatus; }
    public String getCodigo() { return codigo; }
}

/**
 * Recurso no encontrado — 404
 */
public class RecursoNoEncontradoException extends ApplicationException {

    public RecursoNoEncontradoException(String recurso, Long id) {
        super(
                "%s con ID %d no fue encontrado".formatted(recurso, id),
                HttpStatus.NOT_FOUND,
                "RECURSO_NO_ENCONTRADO"
        );
    }

    public RecursoNoEncontradoException(String recurso, String campo, String valor) {
        super(
                "%s con %s '%s' no fue encontrado".formatted(recurso, campo, valor),
                HttpStatus.NOT_FOUND,
                "RECURSO_NO_ENCONTRADO"
        );
    }
}

/**
 * Conflicto de negocio — 409
 */
public class ConflictoException extends ApplicationException {

    public ConflictoException(String mensaje) {
        super(mensaje, HttpStatus.CONFLICT, "CONFLICTO");
    }
}

/**
 * Recurso duplicado — 409
 */
public class RecursoDuplicadoException extends ApplicationException {

    public RecursoDuplicadoException(String recurso, String campo, String valor) {
        super(
                "Ya existe un %s con %s '%s'".formatted(recurso, campo, valor),
                HttpStatus.CONFLICT,
                "RECURSO_DUPLICADO"
        );
    }
}

/**
 * Regla de negocio violada — 422
 */
public class ReglaNegocioException extends ApplicationException {

    public ReglaNegocioException(String mensaje) {
        super(mensaje, HttpStatus.UNPROCESSABLE_ENTITY, "REGLA_NEGOCIO_VIOLADA");
    }
}

/**
 * No autorizado — 403
 */
public class AccesoDenegadoException extends ApplicationException {

    public AccesoDenegadoException(String recurso) {
        super(
                "No tienes permiso para acceder a %s".formatted(recurso),
                HttpStatus.FORBIDDEN,
                "ACCESO_DENEGADO"
        );
    }
}
```

### Uso en servicios

```java
@Service
public class ProductoService {

    private final ProductoRepository productoRepository;

    public ProductoService(ProductoRepository productoRepository) {
        this.productoRepository = productoRepository;
    }

    public ProductoResponse buscarPorId(Long id) {
        return productoRepository.findById(id)
                .map(ProductoResponse::from)
                .orElseThrow(() -> new RecursoNoEncontradoException("Producto", id));
    }

    @Transactional
    public ProductoResponse crear(ProductoRequest request) {
        // Verificar duplicado
        if (productoRepository.existsByNombre(request.nombre())) {
            throw new RecursoDuplicadoException("Producto", "nombre", request.nombre());
        }

        // Regla de negocio
        if (request.precio().compareTo(BigDecimal.ZERO) <= 0) {
            throw new ReglaNegocioException("El precio del producto debe ser positivo");
        }

        Producto producto = Producto.from(request);
        return ProductoResponse.from(productoRepository.save(producto));
    }
}
```

---

## 3. @ControllerAdvice y @ExceptionHandler

`@ControllerAdvice` (o `@RestControllerAdvice`) centraliza el manejo de excepciones en un solo lugar.

```mermaid
graph LR
    REQ["Request HTTP"] --> CTRL["Controller"]
    CTRL --> SVC["Service"]
    SVC -->|"lanza excepción"| EX["RecursoNoEncontradoException"]
    EX -->|"interceptada por"| ADV["@RestControllerAdvice<br/>(GlobalExceptionHandler)"]
    ADV --> RESP["Response HTTP<br/>(ProblemDetail JSON)"]

    style ADV fill:#FF9800,color:#fff
    style RESP fill:#4CAF50,color:#fff
```

```java
/**
 * @RestControllerAdvice = @ControllerAdvice + @ResponseBody
 * Intercepta excepciones de TODOS los controladores y las convierte
 * en respuestas HTTP consistentes.
 */
@RestControllerAdvice
public class GlobalExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    /**
     * Maneja todas las excepciones de la aplicación.
     */
    @ExceptionHandler(ApplicationException.class)
    public ResponseEntity<ProblemDetail> handleApplicationException(ApplicationException ex) {
        log.warn("Excepción de aplicación: [{}] {}", ex.getCodigo(), ex.getMessage());

        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
                ex.getHttpStatus(), ex.getMessage());
        problem.setTitle(ex.getCodigo());
        problem.setProperty("codigo", ex.getCodigo());
        problem.setProperty("timestamp", Instant.now());

        return ResponseEntity.status(ex.getHttpStatus()).body(problem);
    }

    /**
     * Maneja excepciones no previstas (500).
     */
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ProblemDetail> handleGenericException(Exception ex) {
        log.error("Error interno no previsto", ex);

        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
                HttpStatus.INTERNAL_SERVER_ERROR,
                "Ha ocurrido un error interno. Contacte a soporte.");
        problem.setTitle("ERROR_INTERNO");
        problem.setProperty("codigo", "ERROR_INTERNO");
        problem.setProperty("timestamp", Instant.now());

        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(problem);
    }
}
```

---

## 4. ProblemDetail — RFC 7807

**ProblemDetail** (RFC 7807) es un estándar para representar errores en APIs HTTP. Spring Boot 3.x lo soporta nativamente.

### Habilitar ProblemDetail globalmente

```yaml
# application.yml
spring:
  mvc:
    problemdetails:
      enabled: true  # Habilita ProblemDetail para excepciones estándar de Spring
```

### Estructura de ProblemDetail

```json
{
    "type": "https://api.empresa.com/errors/recurso-no-encontrado",
    "title": "RECURSO_NO_ENCONTRADO",
    "status": 404,
    "detail": "Producto con ID 999 no fue encontrado",
    "instance": "/api/v1/productos/999",
    "codigo": "RECURSO_NO_ENCONTRADO",
    "timestamp": "2024-11-15T10:30:00Z"
}
```

| Campo | Descripción | Obligatorio |
|-------|-------------|-------------|
| `type` | URI que identifica el tipo de error | Sí (default: `about:blank`) |
| `title` | Título legible del error | Sí |
| `status` | Código HTTP | Sí |
| `detail` | Descripción específica de esta ocurrencia | No |
| `instance` | URI de la instancia del error | No |
| `*` | Campos extendidos personalizados | No |

### Crear ProblemDetail manualmente

```java
@ExceptionHandler(RecursoNoEncontradoException.class)
public ProblemDetail handleNotFound(RecursoNoEncontradoException ex, HttpServletRequest request) {
    ProblemDetail problem = ProblemDetail.forStatusAndDetail(
            HttpStatus.NOT_FOUND, ex.getMessage());

    problem.setType(URI.create("https://api.empresa.com/errors/recurso-no-encontrado"));
    problem.setTitle("Recurso No Encontrado");
    problem.setInstance(URI.create(request.getRequestURI()));
    problem.setProperty("codigo", ex.getCodigo());
    problem.setProperty("timestamp", Instant.now());
    problem.setProperty("sugerencia", "Verifique que el ID sea correcto");

    return problem;
}
```

---

## 5. GlobalExceptionHandler Completo

```java
/**
 * Manejador global de excepciones para toda la aplicación.
 * Convierte todas las excepciones en respuestas ProblemDetail (RFC 7807).
 */
@RestControllerAdvice
@Order(Ordered.HIGHEST_PRECEDENCE)
public class GlobalExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    // ==================== EXCEPCIONES DE APLICACIÓN ====================

    /**
     * Excepciones de negocio (ApplicationException y subclases).
     */
    @ExceptionHandler(ApplicationException.class)
    public ResponseEntity<ProblemDetail> handleApplicationException(
            ApplicationException ex, HttpServletRequest request) {

        log.warn("[{}] {} — URI: {}", ex.getCodigo(), ex.getMessage(), request.getRequestURI());

        ProblemDetail problem = ProblemDetail.forStatusAndDetail(ex.getHttpStatus(), ex.getMessage());
        problem.setTitle(ex.getCodigo());
        problem.setInstance(URI.create(request.getRequestURI()));
        problem.setProperty("codigo", ex.getCodigo());
        problem.setProperty("timestamp", Instant.now());

        return ResponseEntity.status(ex.getHttpStatus()).body(problem);
    }

    // ==================== ERRORES DE VALIDACIÓN ====================

    /**
     * Errores de validación en @RequestBody (@Valid).
     */
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ProblemDetail> handleValidation(
            MethodArgumentNotValidException ex, HttpServletRequest request) {

        Map<String, String> errores = new LinkedHashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(error ->
                errores.put(error.getField(), error.getDefaultMessage()));
        ex.getBindingResult().getGlobalErrors().forEach(error ->
                errores.put(error.getObjectName(), error.getDefaultMessage()));

        log.warn("Error de validación en {}: {}", request.getRequestURI(), errores);

        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
                HttpStatus.BAD_REQUEST, "Uno o más campos no son válidos");
        problem.setTitle("ERROR_VALIDACION");
        problem.setInstance(URI.create(request.getRequestURI()));
        problem.setProperty("codigo", "ERROR_VALIDACION");
        problem.setProperty("errores", errores);
        problem.setProperty("timestamp", Instant.now());

        return ResponseEntity.badRequest().body(problem);
    }

    /**
     * Errores de validación en @PathVariable y @RequestParam.
     */
    @ExceptionHandler(ConstraintViolationException.class)
    public ResponseEntity<ProblemDetail> handleConstraintViolation(
            ConstraintViolationException ex, HttpServletRequest request) {

        Map<String, String> errores = new LinkedHashMap<>();
        ex.getConstraintViolations().forEach(violation -> {
            String campo = violation.getPropertyPath().toString();
            campo = campo.substring(campo.lastIndexOf('.') + 1);
            errores.put(campo, violation.getMessage());
        });

        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
                HttpStatus.BAD_REQUEST, "Parámetros inválidos");
        problem.setTitle("PARAMETRO_INVALIDO");
        problem.setProperty("codigo", "PARAMETRO_INVALIDO");
        problem.setProperty("errores", errores);
        problem.setProperty("timestamp", Instant.now());

        return ResponseEntity.badRequest().body(problem);
    }

    // ==================== ERRORES HTTP ====================

    /**
     * Método HTTP no soportado (405).
     */
    @ExceptionHandler(HttpRequestMethodNotSupportedException.class)
    public ResponseEntity<ProblemDetail> handleMethodNotSupported(
            HttpRequestMethodNotSupportedException ex) {

        String detail = "El método %s no está soportado. Métodos permitidos: %s".formatted(
                ex.getMethod(), Arrays.toString(ex.getSupportedMethods()));

        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
                HttpStatus.METHOD_NOT_ALLOWED, detail);
        problem.setTitle("METODO_NO_SOPORTADO");
        problem.setProperty("codigo", "METODO_NO_SOPORTADO");
        problem.setProperty("timestamp", Instant.now());

        return ResponseEntity.status(HttpStatus.METHOD_NOT_ALLOWED).body(problem);
    }

    /**
     * Content-Type no soportado (415).
     */
    @ExceptionHandler(HttpMediaTypeNotSupportedException.class)
    public ResponseEntity<ProblemDetail> handleMediaTypeNotSupported(
            HttpMediaTypeNotSupportedException ex) {

        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
                HttpStatus.UNSUPPORTED_MEDIA_TYPE,
                "Content-Type '%s' no soportado. Use 'application/json'".formatted(ex.getContentType()));
        problem.setTitle("MEDIA_TYPE_NO_SOPORTADO");
        problem.setProperty("timestamp", Instant.now());

        return ResponseEntity.status(HttpStatus.UNSUPPORTED_MEDIA_TYPE).body(problem);
    }

    /**
     * JSON malformado o cuerpo faltante (400).
     */
    @ExceptionHandler(HttpMessageNotReadableException.class)
    public ResponseEntity<ProblemDetail> handleMessageNotReadable(
            HttpMessageNotReadableException ex) {

        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
                HttpStatus.BAD_REQUEST,
                "El cuerpo de la petición es inválido o está vacío. Verifique el formato JSON.");
        problem.setTitle("BODY_INVALIDO");
        problem.setProperty("codigo", "BODY_INVALIDO");
        problem.setProperty("timestamp", Instant.now());

        return ResponseEntity.badRequest().body(problem);
    }

    /**
     * Parámetro requerido faltante (400).
     */
    @ExceptionHandler(MissingServletRequestParameterException.class)
    public ResponseEntity<ProblemDetail> handleMissingParam(
            MissingServletRequestParameterException ex) {

        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
                HttpStatus.BAD_REQUEST,
                "El parámetro '%s' de tipo '%s' es obligatorio".formatted(
                        ex.getParameterName(), ex.getParameterType()));
        problem.setTitle("PARAMETRO_FALTANTE");
        problem.setProperty("timestamp", Instant.now());

        return ResponseEntity.badRequest().body(problem);
    }

    // ==================== ERRORES DE BASE DE DATOS ====================

    /**
     * Violación de constraint único (409).
     */
    @ExceptionHandler(DataIntegrityViolationException.class)
    public ResponseEntity<ProblemDetail> handleDataIntegrity(
            DataIntegrityViolationException ex) {

        log.warn("Violación de integridad de datos: {}", ex.getMostSpecificCause().getMessage());

        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
                HttpStatus.CONFLICT,
                "La operación viola una restricción de integridad de datos. " +
                "Posible duplicado o referencia inválida.");
        problem.setTitle("CONFLICTO_DATOS");
        problem.setProperty("codigo", "CONFLICTO_DATOS");
        problem.setProperty("timestamp", Instant.now());

        return ResponseEntity.status(HttpStatus.CONFLICT).body(problem);
    }

    // ==================== ERROR GENÉRICO ====================

    /**
     * Cualquier excepción no prevista (500).
     * SIEMPRE debe ser el último handler.
     */
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ProblemDetail> handleGenericException(
            Exception ex, HttpServletRequest request) {

        // Log completo con stack trace para diagnóstico
        log.error("Error interno no previsto en {}: {}",
                request.getRequestURI(), ex.getMessage(), ex);

        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
                HttpStatus.INTERNAL_SERVER_ERROR,
                "Ha ocurrido un error interno. Por favor, contacte a soporte " +
                "proporcionando el timestamp de este error.");
        problem.setTitle("ERROR_INTERNO");
        problem.setProperty("codigo", "ERROR_INTERNO");
        problem.setProperty("timestamp", Instant.now());
        // NUNCA exponer detalles internos al cliente en producción

        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(problem);
    }
}
```

---

## 6. Errores de Validación

### Ejemplo de respuesta de error de validación

```json
// POST /api/v1/empleados con body inválido
{
    "type": "about:blank",
    "title": "ERROR_VALIDACION",
    "status": 400,
    "detail": "Uno o más campos no son válidos",
    "instance": "/api/v1/empleados",
    "codigo": "ERROR_VALIDACION",
    "errores": {
        "nombre": "El nombre es obligatorio",
        "email": "El email no tiene un formato válido",
        "salarioBruto": "El salario debe ser positivo",
        "departamentoId": "El departamento es obligatorio"
    },
    "timestamp": "2024-11-15T10:30:00Z"
}
```

---

## 7. Errores de Seguridad

```java
/**
 * Manejo de errores de Spring Security.
 * Los errores de seguridad NO son capturados por @ControllerAdvice
 * porque ocurren ANTES del controller.
 */
@Component
public class SecurityExceptionHandler {

    /**
     * Para 401 — no autenticado.
     */
    @Bean
    public AuthenticationEntryPoint authenticationEntryPoint() {
        return (request, response, authException) -> {
            ProblemDetail problem = ProblemDetail.forStatusAndDetail(
                    HttpStatus.UNAUTHORIZED,
                    "Autenticación requerida. Proporcione un token JWT válido.");
            problem.setTitle("NO_AUTENTICADO");
            problem.setProperty("codigo", "NO_AUTENTICADO");
            problem.setProperty("timestamp", Instant.now());

            response.setStatus(HttpStatus.UNAUTHORIZED.value());
            response.setContentType("application/problem+json");
            response.getWriter().write(
                    new ObjectMapper().registerModule(new JavaTimeModule())
                            .writeValueAsString(problem));
        };
    }

    /**
     * Para 403 — sin permisos.
     */
    @Bean
    public AccessDeniedHandler accessDeniedHandler() {
        return (request, response, accessDeniedException) -> {
            ProblemDetail problem = ProblemDetail.forStatusAndDetail(
                    HttpStatus.FORBIDDEN,
                    "No tienes permisos para acceder a este recurso.");
            problem.setTitle("ACCESO_DENEGADO");
            problem.setProperty("codigo", "ACCESO_DENEGADO");
            problem.setProperty("timestamp", Instant.now());

            response.setStatus(HttpStatus.FORBIDDEN.value());
            response.setContentType("application/problem+json");
            response.getWriter().write(
                    new ObjectMapper().registerModule(new JavaTimeModule())
                            .writeValueAsString(problem));
        };
    }
}
```

---

## 8. Logging de Errores

```java
// Regla de oro: qué nivel de log para cada tipo de error

// WARN — errores esperados del usuario (4xx)
// El sistema funciona correctamente, el usuario envió datos incorrectos
log.warn("Producto no encontrado: id={}", id);
log.warn("Validación falló: {}", errores);

// ERROR — errores inesperados del sistema (5xx)
// Algo salió mal que no debería pasar
log.error("Error conectando con servicio de pagos: {}", ex.getMessage(), ex);
log.error("Error interno procesando pedido #{}", pedidoId, ex);

// NUNCA usar ERROR para 404 o validaciones — saturan las alertas
```

---

## 9. Errores Comunes en Entrevistas

| Error | Realidad |
|-------|---------|
| "Cada controller debe manejar sus propias excepciones" | `@ControllerAdvice` centraliza el manejo en un solo lugar |
| "@ExceptionHandler solo funciona dentro de controllers" | Con `@ControllerAdvice` funciona para TODOS los controllers |
| "ProblemDetail es exclusivo de Spring" | Es un estándar RFC 7807 implementado por múltiples frameworks |
| "Los errores de seguridad se manejan con @ControllerAdvice" | Los errores de autenticación/autorización ocurren ANTES del controller |
| "Exponer stack traces no es problema" | NUNCA exponer stack traces en producción — revelan internals de la app |
| "ResponseStatusException es obsoleta con ProblemDetail" | `ResponseStatusException` se convierte automáticamente a ProblemDetail si está habilitado |

---

## 10. Ejercicios

### Ejercicio 1: Excepciones de Dominio

Crear para un módulo de "Pedidos":
- `PedidoNoEncontradoException` (404)
- `StockInsuficienteException` (422)
- `PedidoYaPagadoException` (409)
- Extender todas de `ApplicationException`

### Ejercicio 2: GlobalExceptionHandler con ProblemDetail

Implementar un `GlobalExceptionHandler` que maneje:
- Todas las `ApplicationException` (genérico)
- `MethodArgumentNotValidException` (validación)
- `DataIntegrityViolationException` (duplicados BD)
- `Exception` genérica (500)
- Todas las respuestas en formato ProblemDetail

### Ejercicio 3: Test de Manejo de Errores

Escribir tests con MockMvc que verifiquen:
- Que un 404 devuelve ProblemDetail con status 404
- Que un body inválido devuelve los errores de validación
- Que un error interno devuelve 500 sin exponer detalles

---

## 11. FAQ

**P: ¿@ControllerAdvice o @RestControllerAdvice?**
R: `@RestControllerAdvice` = `@ControllerAdvice` + `@ResponseBody`. Usa `@RestControllerAdvice` para APIs REST.

**P: ¿Puedo tener múltiples @ControllerAdvice?**
R: Sí. Usa `@Order` para controlar la prioridad. El de mayor prioridad se evalúa primero.

**P: ¿Cómo devuelvo Content-Type "application/problem+json"?**
R: Spring Boot lo hace automáticamente cuando usas `ProblemDetail` como tipo de retorno.

**P: ¿Los errores del 400 deberían loguearse como ERROR?**
R: No. Los 4xx son errores del **cliente** y deberían loguearse como WARN. Solo los 5xx son ERROR.

---

## Checklist de Aprendizaje

- [ ] Crear excepciones de dominio con jerarquía clara
- [ ] Implementar `@RestControllerAdvice` con `GlobalExceptionHandler`
- [ ] Usar `ProblemDetail` (RFC 7807) para todas las respuestas de error
- [ ] Manejar errores de validación con campos detallados
- [ ] Manejar errores de seguridad (401, 403) fuera del ControllerAdvice
- [ ] Nunca exponer stack traces o detalles internos en producción
- [ ] Loguear 4xx como WARN y 5xx como ERROR
- [ ] Probar el manejo de errores con MockMvc

---

> **Anterior:** [04 - Logging](./04-logging.md) · **Siguiente:** [06 - DTO y Mapper](./06-dto-mapper.md)
