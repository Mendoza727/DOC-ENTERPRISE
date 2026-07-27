# 03 - Códigos de Estado HTTP

## Introducción

Los **códigos de estado HTTP** son números de tres dígitos que el servidor devuelve para indicar el resultado de la petición. Son fundamentales para que el cliente (frontend, otro servicio, aplicación móvil) interprete correctamente la respuesta.

---

## Clasificación por Rangos

```mermaid
graph LR
    A[Códigos HTTP] --> B["1xx - Informacional"]
    A --> C["2xx - Éxito"]
    A --> D["3xx - Redirección"]
    A --> E["4xx - Error del Cliente"]
    A --> F["5xx - Error del Servidor"]

    style C fill:#4CAF50,color:#fff
    style E fill:#FF9800,color:#fff
    style F fill:#f44336,color:#fff
```

| Rango | Categoría | Descripción |
|-------|----------|-------------|
| **1xx** | Informacional | La solicitud fue recibida, continúa procesando |
| **2xx** | Éxito | La solicitud fue procesada correctamente |
| **3xx** | Redirección | Se necesita una acción adicional para completar la solicitud |
| **4xx** | Error del cliente | La solicitud contiene errores (datos inválidos, no autorizado, etc.) |
| **5xx** | Error del servidor | El servidor falló al procesar una solicitud válida |

---

## Códigos 2xx - Éxito

### Tabla Completa

| Código | Nombre | Cuándo Usar | Verbo Típico |
|--------|--------|------------|-------------|
| **200** | OK | Respuesta exitosa con body | GET, PUT, PATCH |
| **201** | Created | Recurso creado exitosamente | POST |
| **202** | Accepted | Solicitud aceptada para procesamiento asíncrono | POST |
| **204** | No Content | Operación exitosa sin body | DELETE |
| **206** | Partial Content | Respuesta parcial (rangos) | GET |

### Implementación en Spring Boot

```java
@RestController
@RequestMapping("/api/v1/productos")
public class ProductoController {

    private final ProductoService productoService;

    public ProductoController(ProductoService productoService) {
        this.productoService = productoService;
    }

    // 200 OK - Respuesta estándar exitosa
    // Usar para: GET exitoso, PUT exitoso, PATCH exitoso
    @GetMapping("/{id}")
    public ResponseEntity<ProductoDTO> obtener(@PathVariable Long id) {
        ProductoDTO producto = productoService.buscarPorId(id);
        return ResponseEntity.ok(producto); // 200
    }

    // 201 Created - Recurso creado exitosamente
    // SIEMPRE incluir header Location con la URI del nuevo recurso
    @PostMapping
    public ResponseEntity<ProductoDTO> crear(
            @Valid @RequestBody ProductoRequestDTO request) {
        ProductoDTO creado = productoService.crear(request);
        URI location = ServletUriComponentsBuilder
            .fromCurrentRequest()
            .path("/{id}")
            .buildAndExpand(creado.id())
            .toUri();
        return ResponseEntity.created(location).body(creado); // 201
    }

    // 202 Accepted - Procesamiento asíncrono
    // El servidor acepta la solicitud pero no la ha completado aún
    @PostMapping("/importar")
    public ResponseEntity<ImportJobDTO> importarMasivo(
            @RequestBody List<ProductoRequestDTO> productos) {
        // Lanza el procesamiento en background
        ImportJobDTO job = productoService.iniciarImportacion(productos);
        URI statusUri = URI.create("/api/v1/jobs/" + job.jobId());
        return ResponseEntity
            .accepted()  // 202
            .header("Location", statusUri.toString())
            .body(job);
    }

    // 204 No Content - Operación exitosa sin body de respuesta
    // Típico para DELETE
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> eliminar(@PathVariable Long id) {
        productoService.eliminar(id);
        return ResponseEntity.noContent().build(); // 204
    }
}
```

---

## Códigos 4xx - Error del Cliente

### Tabla Completa

| Código | Nombre | Cuándo Usar | Causa Típica |
|--------|--------|------------|-------------|
| **400** | Bad Request | Datos de entrada inválidos | Validación fallida, JSON malformado |
| **401** | Unauthorized | No autenticado | Token faltante o expirado |
| **403** | Forbidden | No autorizado | Sin permisos para el recurso |
| **404** | Not Found | Recurso no existe | ID inválido, ruta incorrecta |
| **405** | Method Not Allowed | Verbo HTTP no soportado | POST en endpoint solo GET |
| **409** | Conflict | Conflicto con estado actual | Duplicado, violación de unicidad |
| **415** | Unsupported Media Type | Content-Type no soportado | Enviar XML cuando solo acepta JSON |
| **422** | Unprocessable Entity | Entidad no procesable | Datos válidos pero lógicamente incorrectos |
| **429** | Too Many Requests | Rate limit excedido | Demasiadas peticiones en poco tiempo |

### Implementación en Spring Boot

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    // 400 Bad Request - Validación de @Valid fallida
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiError> handleValidation(
            MethodArgumentNotValidException ex,
            HttpServletRequest request) {

        List<FieldError> fieldErrors = ex.getBindingResult()
            .getFieldErrors()
            .stream()
            .map(e -> new FieldError(e.getField(), e.getDefaultMessage()))
            .toList();

        ApiError error = new ApiError(
            HttpStatus.BAD_REQUEST.value(),
            "Errores de validación",
            request.getRequestURI(),
            fieldErrors
        );
        return ResponseEntity.badRequest().body(error); // 400
    }

    // 400 Bad Request - JSON malformado
    @ExceptionHandler(HttpMessageNotReadableException.class)
    public ResponseEntity<ApiError> handleMalformedJson(
            HttpMessageNotReadableException ex,
            HttpServletRequest request) {
        ApiError error = new ApiError(
            400,
            "El cuerpo de la petición es inválido o está malformado",
            request.getRequestURI(),
            List.of()
        );
        return ResponseEntity.badRequest().body(error);
    }

    // 401 Unauthorized - No autenticado
    @ExceptionHandler(AuthenticationException.class)
    public ResponseEntity<ApiError> handleUnauthorized(
            AuthenticationException ex,
            HttpServletRequest request) {
        ApiError error = new ApiError(
            401,
            "Autenticación requerida. Proporcione un token válido.",
            request.getRequestURI(),
            List.of()
        );
        return ResponseEntity.status(HttpStatus.UNAUTHORIZED).body(error); // 401
    }

    // 403 Forbidden - Sin permisos
    @ExceptionHandler(AccessDeniedException.class)
    public ResponseEntity<ApiError> handleForbidden(
            AccessDeniedException ex,
            HttpServletRequest request) {
        ApiError error = new ApiError(
            403,
            "No tiene permisos para acceder a este recurso",
            request.getRequestURI(),
            List.of()
        );
        return ResponseEntity.status(HttpStatus.FORBIDDEN).body(error); // 403
    }

    // 404 Not Found - Recurso no encontrado
    @ExceptionHandler(RecursoNoEncontradoException.class)
    public ResponseEntity<ApiError> handleNotFound(
            RecursoNoEncontradoException ex,
            HttpServletRequest request) {
        ApiError error = new ApiError(
            404,
            ex.getMessage(),
            request.getRequestURI(),
            List.of()
        );
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(error); // 404
    }

    // 409 Conflict - Recurso duplicado o conflicto de estado
    @ExceptionHandler(RecursoDuplicadoException.class)
    public ResponseEntity<ApiError> handleConflict(
            RecursoDuplicadoException ex,
            HttpServletRequest request) {
        ApiError error = new ApiError(
            409,
            ex.getMessage(),
            request.getRequestURI(),
            List.of()
        );
        return ResponseEntity.status(HttpStatus.CONFLICT).body(error); // 409
    }

    // 422 Unprocessable Entity - Lógica de negocio inválida
    @ExceptionHandler(ReglaNegocioException.class)
    public ResponseEntity<ApiError> handleBusinessRule(
            ReglaNegocioException ex,
            HttpServletRequest request) {
        ApiError error = new ApiError(
            422,
            ex.getMessage(),
            request.getRequestURI(),
            List.of()
        );
        return ResponseEntity
            .status(HttpStatus.UNPROCESSABLE_ENTITY)
            .body(error); // 422
    }
}
```

---

## Códigos 5xx - Error del Servidor

| Código | Nombre | Cuándo Ocurre |
|--------|--------|--------------|
| **500** | Internal Server Error | Error no controlado en el servidor |
| **502** | Bad Gateway | Error del servicio upstream |
| **503** | Service Unavailable | Servidor temporalmente no disponible |
| **504** | Gateway Timeout | Timeout del servicio upstream |

```java
// 500 - Manejo genérico de errores del servidor
// NUNCA exponer detalles internos al cliente
@ExceptionHandler(Exception.class)
public ResponseEntity<ApiError> handleInternalError(
        Exception ex,
        HttpServletRequest request) {
    // Registrar el error completo en logs internos
    log.error("Error interno no controlado: {}", ex.getMessage(), ex);

    ApiError error = new ApiError(
        500,
        "Ha ocurrido un error interno en el servidor",  // Mensaje genérico
        request.getRequestURI(),
        List.of()
    );
    return ResponseEntity
        .status(HttpStatus.INTERNAL_SERVER_ERROR)
        .body(error); // 500
}

// 503 - Servicio no disponible (ej: dependencia caída)
@ExceptionHandler(ServiceUnavailableException.class)
public ResponseEntity<ApiError> handleServiceUnavailable(
        ServiceUnavailableException ex,
        HttpServletRequest request) {
    ApiError error = new ApiError(
        503,
        "El servicio no está disponible temporalmente. Intente más tarde.",
        request.getRequestURI(),
        List.of()
    );
    return ResponseEntity
        .status(HttpStatus.SERVICE_UNAVAILABLE)
        .header("Retry-After", "60") // Sugerencia de reintento en 60 segundos
        .body(error);
}
```

---

## Estructura de Respuesta de Error Estándar

```java
/**
 * Estructura estandarizada para todas las respuestas de error de la API.
 * Basada en RFC 7807 (Problem Details for HTTP APIs).
 */
public record ApiError(
    int status,           // Código HTTP numérico
    String mensaje,       // Descripción legible del error
    String path,          // URI de la petición que causó el error
    List<FieldError> errores, // Lista de errores de campo (validación)
    LocalDateTime timestamp   // Momento del error
) {
    // Constructor sin errores de campo
    public ApiError(int status, String mensaje, String path, List<FieldError> errores) {
        this(status, mensaje, path, errores, LocalDateTime.now());
    }
}

// Detalle de error por campo
public record FieldError(
    String campo,     // Nombre del campo con error
    String mensaje    // Descripción del error
) {}
```

### Ejemplo de Respuestas JSON

```json
// 400 Bad Request - Validación fallida
{
    "status": 400,
    "mensaje": "Errores de validación",
    "path": "/api/v1/productos",
    "errores": [
        { "campo": "nombre", "mensaje": "El nombre es obligatorio" },
        { "campo": "precio", "mensaje": "El precio debe ser positivo" }
    ],
    "timestamp": "2026-07-25T10:30:00"
}

// 404 Not Found
{
    "status": 404,
    "mensaje": "Producto con ID 999 no encontrado",
    "path": "/api/v1/productos/999",
    "errores": [],
    "timestamp": "2026-07-25T10:31:00"
}

// 409 Conflict
{
    "status": 409,
    "mensaje": "Ya existe un producto con el SKU 'LAPTOP-001'",
    "path": "/api/v1/productos",
    "errores": [],
    "timestamp": "2026-07-25T10:32:00"
}
```

---

## Diagrama de Decisión: ¿Qué Código Usar?

```mermaid
graph TD
    A{¿La petición fue exitosa?}
    A -->|Sí| B{¿Qué operación?}
    A -->|No| C{¿Quién tiene la culpa?}

    B -->|GET/PUT/PATCH| D["200 OK"]
    B -->|POST creación| E["201 Created"]
    B -->|DELETE| F["204 No Content"]
    B -->|Async| G["202 Accepted"]

    C -->|Cliente| H{¿Qué tipo de error?}
    C -->|Servidor| I["500 Internal Server Error"]

    H -->|Datos inválidos| J["400 Bad Request"]
    H -->|No autenticado| K["401 Unauthorized"]
    H -->|Sin permisos| L["403 Forbidden"]
    H -->|No existe| M["404 Not Found"]
    H -->|Duplicado| N["409 Conflict"]
    H -->|Lógica inválida| O["422 Unprocessable Entity"]
    H -->|Rate limit| P["429 Too Many Requests"]
```

---

## Diferencia entre 401 y 403

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Servidor

    Note over C,S: 401 Unauthorized (No autenticado)
    C->>S: GET /api/admin/usuarios (sin token)
    S-->>C: 401 - "¿Quién eres? Identifícate"

    Note over C,S: 403 Forbidden (No autorizado)
    C->>S: GET /api/admin/usuarios (token de usuario normal)
    S-->>C: 403 - "Sé quién eres, pero no tienes permiso"
```

| Aspecto | 401 Unauthorized | 403 Forbidden |
|---------|-----------------|---------------|
| Significado | No autenticado | No autorizado |
| Token | Faltante o inválido | Válido pero sin permisos |
| Acción del cliente | Iniciar sesión / obtener nuevo token | Solicitar permisos al administrador |
| Header respuesta | `WWW-Authenticate` | - |

---

## Diferencia entre 400, 422 y 409

| Código | Escenario | Ejemplo |
|--------|----------|---------|
| **400** | Sintaxis inválida, datos mal formados | JSON roto, campo obligatorio faltante, tipo incorrecto |
| **422** | Datos bien formados pero lógicamente inválidos | Fecha de fin anterior a fecha de inicio |
| **409** | Conflicto con el estado actual del recurso | Email ya registrado, SKU duplicado |

```java
// 400 - El JSON ni siquiera puede parsearse o falta un campo obligatorio
// POST /api/v1/productos
// Body: { "nombre": null, "precio": "no-es-numero" }

// 422 - Los datos son válidos individualmente pero la lógica falla
// POST /api/v1/reservas
// Body: { "fechaInicio": "2026-08-01", "fechaFin": "2026-07-15" }
// La fecha de fin es anterior a la de inicio

// 409 - El recurso entra en conflicto con uno existente
// POST /api/v1/usuarios
// Body: { "email": "juan@mail.com" }
// Ya existe un usuario con ese email
```

---

## Tabla de Referencia Rápida para APIs REST

| Operación | Éxito | Error Común |
|-----------|-------|-------------|
| `GET /recursos` | 200 OK | 401, 403 |
| `GET /recursos/{id}` | 200 OK | 401, 403, 404 |
| `POST /recursos` | 201 Created | 400, 401, 403, 409, 422 |
| `PUT /recursos/{id}` | 200 OK | 400, 401, 403, 404, 409, 422 |
| `PATCH /recursos/{id}` | 200 OK | 400, 401, 403, 404, 422 |
| `DELETE /recursos/{id}` | 204 No Content | 401, 403, 404, 409 |

---

## Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Usar siempre 200 para todo | Cada operación tiene su código apropiado |
| Confundir 401 con 403 | 401 = no autenticado, 403 = no autorizado |
| Retornar 200 con error en el body | El status code debe reflejar el resultado |
| No incluir Location en 201 | 201 Created debe incluir la URI del nuevo recurso |
| Exponer stack traces en 500 | Nunca mostrar detalles internos al cliente |
| Usar 404 para errores de validación | 404 solo para recurso no encontrado |

---

## Ejercicios Prácticos

### Ejercicio 1
Implementa un `@RestControllerAdvice` que maneje los siguientes escenarios y devuelva el código correcto:
- Validación fallida de @Valid
- Recurso no encontrado
- Duplicado (email, SKU, etc.)
- Error de lógica de negocio
- Error genérico del servidor

### Ejercicio 2
Crea una prueba con MockMvc que verifique que cada endpoint devuelve el código de estado correcto en escenarios de éxito y error.

### Ejercicio 3
Analiza los siguientes escenarios y decide qué código devolver:
1. Usuario intenta crear un pedido pero no tiene saldo
2. Se solicita un recurso que existió pero fue eliminado
3. El JSON enviado tiene un campo con formato de fecha incorrecto
4. Un servicio externo no responde a tiempo

---

## Enlaces y Referencias

- [RFC 9110 - HTTP Status Codes](https://www.rfc-editor.org/rfc/rfc9110#section-15)
- [RFC 7807 - Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc7807)
- [MDN - HTTP Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
- [Spring HttpStatus Enum](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/HttpStatus.html)
