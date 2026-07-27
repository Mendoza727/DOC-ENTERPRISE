# 02 - Controllers REST en Spring Boot

## Introducción

Los **controllers** son el punto de entrada de las peticiones HTTP en una aplicación Spring Boot. Reciben las solicitudes, delegan la lógica al servicio correspondiente y devuelven las respuestas al cliente.

---

## @RestController vs @Controller

```mermaid
graph TD
    A["@Controller"] -->|Retorna vistas HTML| B[ViewResolver]
    C["@RestController"] -->|Retorna datos JSON/XML| D[HttpMessageConverter]
    C -.->|Equivalente a| E["@Controller + @ResponseBody"]
```

| Anotación | Retorna | Uso típico |
|-----------|---------|-----------|
| `@Controller` | Nombre de vista (HTML con Thymeleaf, etc.) | Aplicaciones MVC tradicionales |
| `@RestController` | Objeto serializado (JSON/XML) | APIs REST |

```java
// @RestController combina @Controller + @ResponseBody
// Cada método retorna directamente el objeto serializado como JSON
@RestController
@RequestMapping("/api/v1/productos") // Prefijo común para todas las rutas
public class ProductoController {

    private final ProductoService productoService;

    // Inyección por constructor (preferida sobre @Autowired en campo)
    public ProductoController(ProductoService productoService) {
        this.productoService = productoService;
    }
}
```

---

## Anotaciones de Mapeo HTTP

### @RequestMapping

Es la anotación base. Las demás son atajos (shortcuts) especializados.

```java
@RestController
@RequestMapping(
    value = "/api/v1/productos",  // URI base
    produces = MediaType.APPLICATION_JSON_VALUE  // Tipo de respuesta
)
public class ProductoController {

    // @RequestMapping genérico - se puede usar para cualquier verbo
    @RequestMapping(value = "/{id}", method = RequestMethod.GET)
    public ResponseEntity<ProductoDTO> obtener(@PathVariable Long id) {
        return ResponseEntity.ok(productoService.buscarPorId(id));
    }
}
```

### @GetMapping

```java
// Obtener todos los productos
@GetMapping
public ResponseEntity<List<ProductoDTO>> listarTodos() {
    List<ProductoDTO> productos = productoService.listarTodos();
    return ResponseEntity.ok(productos);
}

// Obtener un producto por ID
@GetMapping("/{id}")
public ResponseEntity<ProductoDTO> obtenerPorId(@PathVariable Long id) {
    ProductoDTO producto = productoService.buscarPorId(id);
    return ResponseEntity.ok(producto);
}

// Múltiples path variables
@GetMapping("/{categoriaId}/productos/{productoId}")
public ResponseEntity<ProductoDTO> obtenerDeCategoria(
        @PathVariable Long categoriaId,
        @PathVariable Long productoId) {
    return ResponseEntity.ok(
        productoService.buscarPorCategoriaYId(categoriaId, productoId)
    );
}
```

### @PostMapping

```java
// Crear un nuevo producto
@PostMapping
public ResponseEntity<ProductoDTO> crear(
        @Valid @RequestBody ProductoRequestDTO request) {
    ProductoDTO creado = productoService.crear(request);

    // Construir la URI del recurso creado para el header Location
    URI location = ServletUriComponentsBuilder
        .fromCurrentRequest()
        .path("/{id}")
        .buildAndExpand(creado.id())
        .toUri();

    // 201 Created con header Location y body
    return ResponseEntity.created(location).body(creado);
}
```

### @PutMapping

```java
// Actualizar un producto completamente (reemplazar)
@PutMapping("/{id}")
public ResponseEntity<ProductoDTO> actualizar(
        @PathVariable Long id,
        @Valid @RequestBody ProductoRequestDTO request) {
    ProductoDTO actualizado = productoService.actualizar(id, request);
    return ResponseEntity.ok(actualizado);
}
```

### @PatchMapping

```java
// Actualizar parcialmente un producto
@PatchMapping("/{id}")
public ResponseEntity<ProductoDTO> actualizarParcial(
        @PathVariable Long id,
        @RequestBody Map<String, Object> campos) {
    ProductoDTO actualizado = productoService.actualizarParcial(id, campos);
    return ResponseEntity.ok(actualizado);
}

// Alternativa con DTO parcial usando records
@PatchMapping("/{id}/precio")
public ResponseEntity<ProductoDTO> actualizarPrecio(
        @PathVariable Long id,
        @Valid @RequestBody PrecioUpdateDTO precioDTO) {
    ProductoDTO actualizado = productoService.actualizarPrecio(id, precioDTO);
    return ResponseEntity.ok(actualizado);
}
```

### @DeleteMapping

```java
// Eliminar un producto
@DeleteMapping("/{id}")
public ResponseEntity<Void> eliminar(@PathVariable Long id) {
    productoService.eliminar(id);
    return ResponseEntity.noContent().build(); // 204 No Content
}

// Eliminación lógica (soft delete)
@DeleteMapping("/{id}/soft")
public ResponseEntity<Void> eliminarLogico(@PathVariable Long id) {
    productoService.desactivar(id);
    return ResponseEntity.noContent().build();
}
```

---

## @PathVariable

Extrae valores de segmentos de la URI.

```java
// Básico: el nombre del parámetro coincide con el placeholder
@GetMapping("/{id}")
public ResponseEntity<ProductoDTO> obtener(@PathVariable Long id) {
    return ResponseEntity.ok(productoService.buscarPorId(id));
}

// Nombre explícito cuando no coinciden
@GetMapping("/{productoId}")
public ResponseEntity<ProductoDTO> obtener(
        @PathVariable("productoId") Long id) {
    return ResponseEntity.ok(productoService.buscarPorId(id));
}

// Múltiples path variables
@GetMapping("/{categoriaId}/productos/{productoId}")
public ResponseEntity<ProductoDTO> obtener(
        @PathVariable Long categoriaId,
        @PathVariable Long productoId) {
    return ResponseEntity.ok(
        productoService.buscarEnCategoria(categoriaId, productoId)
    );
}

// Opcional con required = false (rara vez necesario)
@GetMapping({"/", "/{formato}"})
public ResponseEntity<?> listar(
        @PathVariable(required = false) String formato) {
    // formato puede ser null
    return ResponseEntity.ok(productoService.listarTodos());
}
```

---

## @RequestParam

Extrae parámetros de la query string (`?clave=valor`).

```java
// GET /api/v1/productos?categoria=electronica
@GetMapping
public ResponseEntity<List<ProductoDTO>> buscar(
        @RequestParam String categoria) {
    return ResponseEntity.ok(productoService.buscarPorCategoria(categoria));
}

// Con valor por defecto
// GET /api/v1/productos?page=0&size=20
@GetMapping
public ResponseEntity<List<ProductoDTO>> listar(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "20") int size) {
    return ResponseEntity.ok(productoService.listarPaginado(page, size));
}

// Parámetro opcional
// GET /api/v1/productos?nombre=laptop&precioMin=500
@GetMapping("/buscar")
public ResponseEntity<List<ProductoDTO>> buscarFiltrado(
        @RequestParam(required = false) String nombre,
        @RequestParam(required = false) BigDecimal precioMin,
        @RequestParam(required = false) BigDecimal precioMax) {
    return ResponseEntity.ok(
        productoService.buscarFiltrado(nombre, precioMin, precioMax)
    );
}

// Lista de valores
// GET /api/v1/productos?ids=1,2,3,4,5
@GetMapping("/lote")
public ResponseEntity<List<ProductoDTO>> buscarPorIds(
        @RequestParam List<Long> ids) {
    return ResponseEntity.ok(productoService.buscarPorIds(ids));
}

// Map de todos los parámetros
@GetMapping("/buscar-avanzado")
public ResponseEntity<List<ProductoDTO>> buscarAvanzado(
        @RequestParam Map<String, String> filtros) {
    // filtros contiene todos los query params como clave-valor
    return ResponseEntity.ok(productoService.buscarAvanzado(filtros));
}
```

---

## @RequestBody

Deserializa el body de la petición HTTP a un objeto Java.

```java
// DTO de entrada usando record de Java 21 (inmutable)
public record ProductoRequestDTO(
    @NotBlank(message = "El nombre es obligatorio")
    String nombre,

    @NotNull(message = "El precio es obligatorio")
    @Positive(message = "El precio debe ser positivo")
    BigDecimal precio,

    @Size(max = 500, message = "La descripción no puede exceder 500 caracteres")
    String descripcion,

    @NotNull(message = "La categoría es obligatoria")
    Long categoriaId
) {}

// DTO de respuesta usando record
public record ProductoResponseDTO(
    Long id,
    String nombre,
    BigDecimal precio,
    String descripcion,
    String categoriaNombre,
    LocalDateTime creadoEn
) {}

// Uso con @Valid para activar la validación
@PostMapping
public ResponseEntity<ProductoResponseDTO> crear(
        @Valid @RequestBody ProductoRequestDTO request) {
    // Jackson deserializa automáticamente el JSON al record
    ProductoResponseDTO creado = productoService.crear(request);
    return ResponseEntity.status(HttpStatus.CREATED).body(creado);
}
```

---

## ResponseEntity

`ResponseEntity<T>` representa toda la respuesta HTTP: status, headers y body.

```java
@RestController
@RequestMapping("/api/v1/productos")
public class ProductoController {

    private final ProductoService productoService;

    public ProductoController(ProductoService productoService) {
        this.productoService = productoService;
    }

    // 200 OK con body
    @GetMapping("/{id}")
    public ResponseEntity<ProductoDTO> obtener(@PathVariable Long id) {
        ProductoDTO producto = productoService.buscarPorId(id);
        return ResponseEntity.ok(producto);
    }

    // 201 Created con header Location
    @PostMapping
    public ResponseEntity<ProductoDTO> crear(
            @Valid @RequestBody ProductoRequestDTO request) {
        ProductoDTO creado = productoService.crear(request);
        URI location = ServletUriComponentsBuilder
            .fromCurrentRequest()
            .path("/{id}")
            .buildAndExpand(creado.id())
            .toUri();
        return ResponseEntity.created(location).body(creado);
    }

    // 204 No Content (sin body)
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> eliminar(@PathVariable Long id) {
        productoService.eliminar(id);
        return ResponseEntity.noContent().build();
    }

    // 404 Not Found condicional
    @GetMapping("/{id}")
    public ResponseEntity<ProductoDTO> buscar(@PathVariable Long id) {
        return productoService.buscarOpcional(id)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }

    // Headers personalizados
    @GetMapping("/exportar")
    public ResponseEntity<byte[]> exportar() {
        byte[] archivo = productoService.exportarCSV();
        return ResponseEntity.ok()
            .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=productos.csv")
            .contentType(MediaType.APPLICATION_OCTET_STREAM)
            .contentLength(archivo.length)
            .body(archivo);
    }

    // Respuesta con caché
    @GetMapping("/catalogo")
    public ResponseEntity<List<ProductoDTO>> catalogo() {
        List<ProductoDTO> productos = productoService.listarActivos();
        return ResponseEntity.ok()
            .cacheControl(CacheControl.maxAge(Duration.ofHours(1)))
            .body(productos);
    }

    // Builder completo
    @PostMapping("/importar")
    public ResponseEntity<ImportResultDTO> importar(
            @RequestBody List<ProductoRequestDTO> productos) {
        ImportResultDTO resultado = productoService.importar(productos);
        return ResponseEntity
            .status(HttpStatus.MULTI_STATUS)  // 207
            .header("X-Total-Importados", String.valueOf(resultado.exitosos()))
            .header("X-Total-Fallidos", String.valueOf(resultado.fallidos()))
            .body(resultado);
    }
}
```

---

## @RequestHeader y @CookieValue

```java
// Leer headers de la petición
@GetMapping("/info")
public ResponseEntity<Map<String, String>> info(
        @RequestHeader("User-Agent") String userAgent,
        @RequestHeader(value = "X-Request-Id", required = false) String requestId,
        @RequestHeader HttpHeaders todosLosHeaders) {

    Map<String, String> info = Map.of(
        "userAgent", userAgent,
        "requestId", requestId != null ? requestId : "N/A"
    );
    return ResponseEntity.ok(info);
}

// Leer cookies
@GetMapping("/preferencias")
public ResponseEntity<PreferenciasDTO> preferencias(
        @CookieValue(value = "idioma", defaultValue = "es") String idioma,
        @CookieValue(value = "tema", defaultValue = "claro") String tema) {

    return ResponseEntity.ok(new PreferenciasDTO(idioma, tema));
}
```

---

## Controller Completo de Ejemplo

```java
/**
 * Controller REST para la gestión de productos.
 * Implementa operaciones CRUD completas con validación,
 * paginación y manejo adecuado de respuestas HTTP.
 */
@RestController
@RequestMapping("/api/v1/productos")
@Slf4j // Lombok para logging
public class ProductoController {

    private final ProductoService productoService;

    public ProductoController(ProductoService productoService) {
        this.productoService = productoService;
    }

    /**
     * Lista todos los productos con paginación.
     * GET /api/v1/productos?page=0&size=20&sort=nombre,asc
     */
    @GetMapping
    public ResponseEntity<Page<ProductoResponseDTO>> listar(
            @PageableDefault(size = 20, sort = "nombre") Pageable pageable) {
        log.info("Listando productos - página: {}, tamaño: {}",
            pageable.getPageNumber(), pageable.getPageSize());
        Page<ProductoResponseDTO> page = productoService.listarPaginado(pageable);
        return ResponseEntity.ok(page);
    }

    /**
     * Obtiene un producto por su ID.
     * GET /api/v1/productos/{id}
     */
    @GetMapping("/{id}")
    public ResponseEntity<ProductoResponseDTO> obtenerPorId(
            @PathVariable Long id) {
        log.info("Buscando producto con ID: {}", id);
        ProductoResponseDTO producto = productoService.buscarPorId(id);
        return ResponseEntity.ok(producto);
    }

    /**
     * Busca productos por criterios.
     * GET /api/v1/productos/buscar?nombre=laptop&precioMin=100&precioMax=2000
     */
    @GetMapping("/buscar")
    public ResponseEntity<List<ProductoResponseDTO>> buscar(
            @RequestParam(required = false) String nombre,
            @RequestParam(required = false) BigDecimal precioMin,
            @RequestParam(required = false) BigDecimal precioMax,
            @RequestParam(required = false) Long categoriaId) {
        log.info("Búsqueda con filtros - nombre: {}, precioMin: {}, precioMax: {}",
            nombre, precioMin, precioMax);
        var filtro = new ProductoFiltroDTO(nombre, precioMin, precioMax, categoriaId);
        List<ProductoResponseDTO> resultados = productoService.buscar(filtro);
        return ResponseEntity.ok(resultados);
    }

    /**
     * Crea un nuevo producto.
     * POST /api/v1/productos
     */
    @PostMapping
    public ResponseEntity<ProductoResponseDTO> crear(
            @Valid @RequestBody ProductoRequestDTO request) {
        log.info("Creando producto: {}", request.nombre());
        ProductoResponseDTO creado = productoService.crear(request);

        URI location = ServletUriComponentsBuilder
            .fromCurrentRequest()
            .path("/{id}")
            .buildAndExpand(creado.id())
            .toUri();

        return ResponseEntity.created(location).body(creado);
    }

    /**
     * Actualiza un producto completamente.
     * PUT /api/v1/productos/{id}
     */
    @PutMapping("/{id}")
    public ResponseEntity<ProductoResponseDTO> actualizar(
            @PathVariable Long id,
            @Valid @RequestBody ProductoRequestDTO request) {
        log.info("Actualizando producto ID: {}", id);
        ProductoResponseDTO actualizado = productoService.actualizar(id, request);
        return ResponseEntity.ok(actualizado);
    }

    /**
     * Actualiza parcialmente un producto.
     * PATCH /api/v1/productos/{id}
     */
    @PatchMapping("/{id}")
    public ResponseEntity<ProductoResponseDTO> actualizarParcial(
            @PathVariable Long id,
            @RequestBody Map<String, Object> campos) {
        log.info("Actualización parcial producto ID: {} - campos: {}", id, campos.keySet());
        ProductoResponseDTO actualizado = productoService.actualizarParcial(id, campos);
        return ResponseEntity.ok(actualizado);
    }

    /**
     * Elimina un producto.
     * DELETE /api/v1/productos/{id}
     */
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> eliminar(@PathVariable Long id) {
        log.info("Eliminando producto ID: {}", id);
        productoService.eliminar(id);
        return ResponseEntity.noContent().build();
    }
}
```

---

## Manejo de Excepciones con @ControllerAdvice

```java
/**
 * Manejador global de excepciones para la API REST.
 * Centraliza la transformación de excepciones en respuestas HTTP apropiadas.
 */
@RestControllerAdvice
public class GlobalExceptionHandler {

    // Record para respuesta de error estándar
    public record ErrorResponse(
        int status,
        String error,
        String mensaje,
        String path,
        LocalDateTime timestamp
    ) {}

    // 404 - Recurso no encontrado
    @ExceptionHandler(RecursoNoEncontradoException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(
            RecursoNoEncontradoException ex,
            HttpServletRequest request) {
        ErrorResponse error = new ErrorResponse(
            HttpStatus.NOT_FOUND.value(),
            "Not Found",
            ex.getMessage(),
            request.getRequestURI(),
            LocalDateTime.now()
        );
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(error);
    }

    // 400 - Validación fallida
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, Object>> handleValidation(
            MethodArgumentNotValidException ex,
            HttpServletRequest request) {
        Map<String, String> errores = new LinkedHashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(e ->
            errores.put(e.getField(), e.getDefaultMessage())
        );
        Map<String, Object> response = Map.of(
            "status", 400,
            "error", "Bad Request",
            "errores", errores,
            "path", request.getRequestURI(),
            "timestamp", LocalDateTime.now()
        );
        return ResponseEntity.badRequest().body(response);
    }

    // 409 - Conflicto (ej: recurso duplicado)
    @ExceptionHandler(RecursoDuplicadoException.class)
    public ResponseEntity<ErrorResponse> handleConflict(
            RecursoDuplicadoException ex,
            HttpServletRequest request) {
        ErrorResponse error = new ErrorResponse(
            HttpStatus.CONFLICT.value(),
            "Conflict",
            ex.getMessage(),
            request.getRequestURI(),
            LocalDateTime.now()
        );
        return ResponseEntity.status(HttpStatus.CONFLICT).body(error);
    }

    // 500 - Error interno genérico
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGeneric(
            Exception ex,
            HttpServletRequest request) {
        ErrorResponse error = new ErrorResponse(
            HttpStatus.INTERNAL_SERVER_ERROR.value(),
            "Internal Server Error",
            "Ha ocurrido un error interno",
            request.getRequestURI(),
            LocalDateTime.now()
        );
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(error);
    }
}
```

---

## FAQ - Preguntas Frecuentes

**¿Debo usar `@RestController` o `@Controller` + `@ResponseBody`?**
Usa `@RestController` para APIs REST. Es más conciso y expresa mejor la intención. `@Controller` es para aplicaciones MVC que renderizan vistas.

**¿Cuándo usar `ResponseEntity` vs retornar directamente el objeto?**
Siempre usa `ResponseEntity` en APIs profesionales. Te da control total sobre el status code, headers y body. Retornar el objeto directamente solo devuelve 200 OK.

**¿`@PathVariable` o `@RequestParam` para filtros?**
`@PathVariable` para identificadores de recursos (`/productos/42`). `@RequestParam` para filtros, ordenamiento y paginación (`/productos?categoria=tech&sort=nombre`).

---

## Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| No usar `@Valid` con `@RequestBody` | Sin `@Valid`, las anotaciones de Bean Validation no se ejecutan |
| Retornar `200 OK` al crear un recurso | Debe ser `201 Created` con header `Location` |
| Poner lógica de negocio en el controller | Los controllers solo deben delegar al servicio |
| No usar DTOs (exponer entidades JPA) | Siempre separar entidades de la representación API |
| No manejar excepciones globalmente | Usar `@RestControllerAdvice` para respuestas consistentes |

---

## Ejercicios Prácticos

### Ejercicio 1: CRUD Completo
Implementa un controller REST completo para la entidad `Cliente` con todas las operaciones CRUD, validaciones y respuestas HTTP correctas.

### Ejercicio 2: Sub-recursos
Implementa endpoints para gestionar los pedidos de un cliente: `GET /api/v1/clientes/{id}/pedidos`, `POST /api/v1/clientes/{id}/pedidos`.

### Ejercicio 3: Manejo de Errores
Crea un `@RestControllerAdvice` que maneje al menos 5 tipos de excepciones diferentes con respuestas estandarizadas.

---

## Enlaces y Referencias

- [Spring Web MVC - Controller](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller.html)
- [Spring Boot - Web Applications](https://docs.spring.io/spring-boot/reference/web/servlet.html)
- [Baeldung - Spring Controllers](https://www.baeldung.com/spring-controllers)
