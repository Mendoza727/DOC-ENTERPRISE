# 04 - Validaciones en APIs REST

## Introducción

La validación de datos de entrada es **crítica** en cualquier API REST. Spring Boot integra **Jakarta Bean Validation** (antes javax.validation) para validar objetos de forma declarativa con anotaciones.

---

## Dependencia

```xml
<!-- Incluye Hibernate Validator como implementación de Bean Validation -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

---

## Flujo de Validación

```mermaid
sequenceDiagram
    participant C as Cliente
    participant F as Filter
    participant Ct as Controller
    participant V as Validator
    participant S as Service

    C->>F: POST /api/v1/productos (JSON)
    F->>Ct: @RequestBody + @Valid
    Ct->>V: Validar DTO
    alt Validación exitosa
        V-->>Ct: OK
        Ct->>S: Procesar
        S-->>C: 201 Created
    else Validación fallida
        V-->>Ct: MethodArgumentNotValidException
        Ct-->>C: 400 Bad Request + errores
    end
```

---

## Anotaciones de Validación Principales

### Tabla de Anotaciones

| Anotación | Descripción | Aplica a |
|-----------|-------------|---------|
| `@NotNull` | No puede ser null | Cualquier tipo |
| `@NotEmpty` | No null ni vacío | String, Collection, Map, Array |
| `@NotBlank` | No null, no vacío, no solo espacios | String |
| `@Size(min, max)` | Longitud entre min y max | String, Collection, Map, Array |
| `@Min(value)` | Valor mínimo numérico | Números |
| `@Max(value)` | Valor máximo numérico | Números |
| `@Positive` | Debe ser positivo (> 0) | Números |
| `@PositiveOrZero` | Debe ser >= 0 | Números |
| `@Negative` | Debe ser negativo (< 0) | Números |
| `@Email` | Formato de email válido | String |
| `@Pattern(regexp)` | Debe coincidir con expresión regular | String |
| `@Past` | Fecha en el pasado | Date, LocalDate, etc. |
| `@Future` | Fecha en el futuro | Date, LocalDate, etc. |
| `@PastOrPresent` | Fecha pasada o presente | Date, LocalDate, etc. |
| `@FutureOrPresent` | Fecha futura o presente | Date, LocalDate, etc. |
| `@Digits(integer, fraction)` | Número de dígitos permitidos | Números |
| `@DecimalMin` | Valor decimal mínimo | BigDecimal |
| `@DecimalMax` | Valor decimal máximo | BigDecimal |
| `@AssertTrue` | Debe ser true | boolean |
| `@AssertFalse` | Debe ser false | boolean |

---

## Validación en DTOs con Records

```java
/**
 * DTO de entrada para crear o actualizar un producto.
 * Usa records de Java 21 para inmutabilidad y concisión.
 * Las anotaciones de validación se colocan directamente en los componentes del record.
 */
public record ProductoRequestDTO(

    @NotBlank(message = "El nombre del producto es obligatorio")
    @Size(min = 2, max = 100, message = "El nombre debe tener entre 2 y 100 caracteres")
    String nombre,

    @NotNull(message = "El precio es obligatorio")
    @Positive(message = "El precio debe ser mayor a 0")
    @Digits(integer = 8, fraction = 2, message = "El precio debe tener máximo 8 dígitos enteros y 2 decimales")
    BigDecimal precio,

    @Size(max = 500, message = "La descripción no puede exceder 500 caracteres")
    String descripcion,

    @NotNull(message = "La categoría es obligatoria")
    @Positive(message = "El ID de categoría debe ser positivo")
    Long categoriaId,

    @NotBlank(message = "El SKU es obligatorio")
    @Pattern(regexp = "^[A-Z]{2,5}-\\d{3,6}$",
             message = "El SKU debe seguir el formato: XX-000 (ej: ELEC-001)")
    String sku,

    @PositiveOrZero(message = "El stock no puede ser negativo")
    Integer stock,

    @Email(message = "El email del proveedor no es válido")
    String emailProveedor

) {}
```

---

## Activar la Validación en el Controller

```java
@RestController
@RequestMapping("/api/v1/productos")
public class ProductoController {

    private final ProductoService productoService;

    public ProductoController(ProductoService productoService) {
        this.productoService = productoService;
    }

    // @Valid activa la validación del DTO
    // Sin @Valid, las anotaciones de validación son IGNORADAS
    @PostMapping
    public ResponseEntity<ProductoResponseDTO> crear(
            @Valid @RequestBody ProductoRequestDTO request) {
        ProductoResponseDTO creado = productoService.crear(request);
        URI location = ServletUriComponentsBuilder
            .fromCurrentRequest()
            .path("/{id}")
            .buildAndExpand(creado.id())
            .toUri();
        return ResponseEntity.created(location).body(creado);
    }

    // @Valid también funciona con PUT y PATCH
    @PutMapping("/{id}")
    public ResponseEntity<ProductoResponseDTO> actualizar(
            @PathVariable Long id,
            @Valid @RequestBody ProductoRequestDTO request) {
        ProductoResponseDTO actualizado = productoService.actualizar(id, request);
        return ResponseEntity.ok(actualizado);
    }
}
```

---

## Manejo de Errores de Validación

```java
@RestControllerAdvice
public class ValidationExceptionHandler {

    /**
     * Maneja errores de @Valid en @RequestBody.
     * Se lanza MethodArgumentNotValidException cuando falla la validación.
     */
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ValidationErrorResponse> handleValidation(
            MethodArgumentNotValidException ex,
            HttpServletRequest request) {

        // Extraer errores de campo
        List<FieldValidationError> errores = ex.getBindingResult()
            .getFieldErrors()
            .stream()
            .map(error -> new FieldValidationError(
                error.getField(),
                error.getDefaultMessage(),
                error.getRejectedValue()
            ))
            .toList();

        ValidationErrorResponse response = new ValidationErrorResponse(
            HttpStatus.BAD_REQUEST.value(),
            "Error de validación: se encontraron " + errores.size() + " error(es)",
            request.getRequestURI(),
            errores,
            LocalDateTime.now()
        );

        return ResponseEntity.badRequest().body(response);
    }

    /**
     * Maneja errores de @Valid en @RequestParam y @PathVariable.
     * Se lanza ConstraintViolationException.
     */
    @ExceptionHandler(ConstraintViolationException.class)
    public ResponseEntity<ValidationErrorResponse> handleConstraint(
            ConstraintViolationException ex,
            HttpServletRequest request) {

        List<FieldValidationError> errores = ex.getConstraintViolations()
            .stream()
            .map(v -> new FieldValidationError(
                v.getPropertyPath().toString(),
                v.getMessage(),
                v.getInvalidValue()
            ))
            .toList();

        ValidationErrorResponse response = new ValidationErrorResponse(
            HttpStatus.BAD_REQUEST.value(),
            "Error de validación de parámetros",
            request.getRequestURI(),
            errores,
            LocalDateTime.now()
        );

        return ResponseEntity.badRequest().body(response);
    }

    // Records para la estructura de respuesta
    public record ValidationErrorResponse(
        int status,
        String mensaje,
        String path,
        List<FieldValidationError> errores,
        LocalDateTime timestamp
    ) {}

    public record FieldValidationError(
        String campo,
        String mensaje,
        Object valorRechazado
    ) {}
}
```

### Ejemplo de Respuesta JSON

```json
{
    "status": 400,
    "mensaje": "Error de validación: se encontraron 3 error(es)",
    "path": "/api/v1/productos",
    "errores": [
        {
            "campo": "nombre",
            "mensaje": "El nombre del producto es obligatorio",
            "valorRechazado": null
        },
        {
            "campo": "precio",
            "mensaje": "El precio debe ser mayor a 0",
            "valorRechazado": -10.00
        },
        {
            "campo": "sku",
            "mensaje": "El SKU debe seguir el formato: XX-000 (ej: ELEC-001)",
            "valorRechazado": "abc"
        }
    ],
    "timestamp": "2026-07-25T14:30:00"
}
```

---

## Validación en @PathVariable y @RequestParam

```java
// Para validar parámetros individuales, se necesita @Validated en la clase
@RestController
@RequestMapping("/api/v1/productos")
@Validated // Habilita la validación de parámetros individuales
public class ProductoController {

    // Validar @PathVariable
    @GetMapping("/{id}")
    public ResponseEntity<ProductoDTO> obtener(
            @PathVariable @Positive(message = "El ID debe ser positivo") Long id) {
        return ResponseEntity.ok(productoService.buscarPorId(id));
    }

    // Validar @RequestParam
    @GetMapping("/buscar")
    public ResponseEntity<List<ProductoDTO>> buscar(
            @RequestParam @NotBlank(message = "El término de búsqueda es obligatorio")
            String termino,
            @RequestParam(defaultValue = "0") @Min(0) int page,
            @RequestParam(defaultValue = "20") @Max(100) int size) {
        return ResponseEntity.ok(productoService.buscar(termino, page, size));
    }
}
```

---

## Validaciones Personalizadas

### Crear una Anotación de Validación Custom

```java
/**
 * Anotación personalizada para validar que un SKU sea único en la base de datos.
 */
@Documented
@Constraint(validatedBy = SkuUnicoValidator.class)
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
public @interface SkuUnico {
    String message() default "El SKU ya está registrado en el sistema";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

### Implementar el Validator

```java
/**
 * Validador que verifica si un SKU es único consultando la base de datos.
 */
@Component
public class SkuUnicoValidator implements ConstraintValidator<SkuUnico, String> {

    private final ProductoRepository productoRepository;

    public SkuUnicoValidator(ProductoRepository productoRepository) {
        this.productoRepository = productoRepository;
    }

    @Override
    public boolean isValid(String sku, ConstraintValidatorContext context) {
        if (sku == null || sku.isBlank()) {
            return true; // @NotBlank se encarga de este caso
        }
        return !productoRepository.existsBySku(sku);
    }
}
```

### Usar la Anotación Custom

```java
public record ProductoRequestDTO(
    @NotBlank String nombre,
    @NotNull @Positive BigDecimal precio,
    @NotBlank @SkuUnico String sku  // Validación personalizada
) {}
```

### Validación con Lógica Cruzada entre Campos

```java
/**
 * Validación a nivel de clase: verifica que la fecha de fin sea posterior
 * a la fecha de inicio.
 */
@Documented
@Constraint(validatedBy = FechasValidasValidator.class)
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
public @interface FechasValidas {
    String message() default "La fecha de fin debe ser posterior a la fecha de inicio";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

// Validator que accede a múltiples campos del objeto
public class FechasValidasValidator
        implements ConstraintValidator<FechasValidas, ReservaRequestDTO> {

    @Override
    public boolean isValid(ReservaRequestDTO dto, ConstraintValidatorContext context) {
        if (dto.fechaInicio() == null || dto.fechaFin() == null) {
            return true; // @NotNull se encarga
        }
        return dto.fechaFin().isAfter(dto.fechaInicio());
    }
}

// Uso a nivel de clase
@FechasValidas
public record ReservaRequestDTO(
    @NotNull @FutureOrPresent LocalDate fechaInicio,
    @NotNull @Future LocalDate fechaFin,
    @NotNull @Positive Long habitacionId
) {}
```

---

## Grupos de Validación

Los grupos permiten aplicar diferentes reglas de validación según el contexto (crear vs actualizar).

```java
// Definir interfaces de grupo
public interface OnCreate {}
public interface OnUpdate {}

// DTO con validaciones por grupo
public record UsuarioRequestDTO(

    // Solo obligatorio al crear (POST), no al actualizar (PUT)
    @NotBlank(groups = OnCreate.class, message = "El email es obligatorio")
    @Email(message = "El email no es válido")
    String email,

    // Obligatorio siempre
    @NotBlank(message = "El nombre es obligatorio")
    String nombre,

    // Solo obligatorio al crear
    @NotBlank(groups = OnCreate.class, message = "La contraseña es obligatoria")
    @Size(min = 8, message = "La contraseña debe tener al menos 8 caracteres")
    String password

) {}

// En el controller: usar @Validated(grupo) en lugar de @Valid
@RestController
@RequestMapping("/api/v1/usuarios")
public class UsuarioController {

    // POST: aplica validaciones del grupo OnCreate + Default
    @PostMapping
    public ResponseEntity<UsuarioDTO> crear(
            @Validated({Default.class, OnCreate.class})
            @RequestBody UsuarioRequestDTO request) {
        return ResponseEntity.status(HttpStatus.CREATED)
            .body(usuarioService.crear(request));
    }

    // PUT: aplica solo validaciones del grupo Default
    @PutMapping("/{id}")
    public ResponseEntity<UsuarioDTO> actualizar(
            @PathVariable Long id,
            @Validated(Default.class)
            @RequestBody UsuarioRequestDTO request) {
        return ResponseEntity.ok(usuarioService.actualizar(id, request));
    }
}
```

---

## Validación en la Capa de Servicio

```java
@Service
@Validated // Habilita la validación a nivel de servicio
public class PedidoService {

    private final PedidoRepository pedidoRepository;
    private final ProductoRepository productoRepository;

    public PedidoService(PedidoRepository pedidoRepository,
                         ProductoRepository productoRepository) {
        this.pedidoRepository = pedidoRepository;
        this.productoRepository = productoRepository;
    }

    /**
     * Validaciones de negocio que van más allá de Bean Validation.
     * Estas reglas requieren acceso a la base de datos o lógica compleja.
     */
    public PedidoDTO crearPedido(@Valid PedidoRequestDTO request) {
        // Validación de negocio: verificar stock
        for (LineaPedidoDTO linea : request.lineas()) {
            Producto producto = productoRepository.findById(linea.productoId())
                .orElseThrow(() -> new RecursoNoEncontradoException(
                    "Producto " + linea.productoId() + " no encontrado"));

            if (producto.getStock() < linea.cantidad()) {
                throw new ReglaNegocioException(
                    "Stock insuficiente para " + producto.getNombre() +
                    ". Disponible: " + producto.getStock() +
                    ", Solicitado: " + linea.cantidad());
            }
        }

        // Validación de negocio: monto mínimo de pedido
        BigDecimal total = calcularTotal(request.lineas());
        if (total.compareTo(new BigDecimal("10.00")) < 0) {
            throw new ReglaNegocioException(
                "El monto mínimo de pedido es $10.00. Total actual: $" + total);
        }

        // Continuar con la creación del pedido...
        return mapToDTO(pedidoRepository.save(mapToEntity(request)));
    }
}
```

---

## Patrón Completo: DTO + Validación + Controller + Handler

```java
// 1. DTO de entrada con todas las validaciones
public record ClienteRequestDTO(

    @NotBlank(message = "El nombre es obligatorio")
    @Size(min = 2, max = 50, message = "El nombre debe tener entre 2 y 50 caracteres")
    @Pattern(regexp = "^[a-zA-ZáéíóúÁÉÍÓÚñÑ\\s]+$",
             message = "El nombre solo puede contener letras y espacios")
    String nombre,

    @NotBlank(message = "El email es obligatorio")
    @Email(message = "El formato de email no es válido")
    String email,

    @NotBlank(message = "El teléfono es obligatorio")
    @Pattern(regexp = "^\\+?[1-9]\\d{7,14}$",
             message = "El teléfono debe tener formato internacional")
    String telefono,

    @NotNull(message = "La fecha de nacimiento es obligatoria")
    @Past(message = "La fecha de nacimiento debe estar en el pasado")
    LocalDate fechaNacimiento,

    @Valid // Validar objetos anidados
    @NotNull(message = "La dirección es obligatoria")
    DireccionDTO direccion

) {}

// 2. DTO anidado con validaciones
public record DireccionDTO(
    @NotBlank(message = "La calle es obligatoria") String calle,
    @NotBlank(message = "La ciudad es obligatoria") String ciudad,
    @NotBlank(message = "El código postal es obligatorio")
    @Pattern(regexp = "^\\d{5}$", message = "El código postal debe tener 5 dígitos")
    String codigoPostal,
    @NotBlank(message = "El país es obligatorio") String pais
) {}

// 3. Controller con validación activada
@RestController
@RequestMapping("/api/v1/clientes")
public class ClienteController {
    private final ClienteService clienteService;

    public ClienteController(ClienteService clienteService) {
        this.clienteService = clienteService;
    }

    @PostMapping
    public ResponseEntity<ClienteResponseDTO> crear(
            @Valid @RequestBody ClienteRequestDTO request) {
        ClienteResponseDTO creado = clienteService.crear(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(creado);
    }
}
```

---

## FAQ - Preguntas Frecuentes

**¿Cuál es la diferencia entre @Valid y @Validated?**
`@Valid` es de Jakarta Bean Validation y activa la validación del objeto completo. `@Validated` es de Spring y soporta grupos de validación. Para `@RequestBody`, ambas funcionan. Para `@PathVariable`/`@RequestParam`, se necesita `@Validated` a nivel de clase.

**¿@NotNull vs @NotEmpty vs @NotBlank?**
- `@NotNull`: no acepta `null`, pero acepta `""` (cadena vacía)
- `@NotEmpty`: no acepta `null` ni `""`, pero acepta `"   "` (solo espacios)
- `@NotBlank`: no acepta `null`, ni `""`, ni `"   "` (la más estricta para Strings)

**¿Dónde poner la validación: controller o servicio?**
Las validaciones de **formato** (Bean Validation) van en el controller/DTO. Las validaciones de **negocio** (stock disponible, duplicados, reglas complejas) van en el servicio.

---

## Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Olvidar `@Valid` en el controller | Sin `@Valid`, Bean Validation no se ejecuta |
| Usar `@NotNull` para Strings | Usar `@NotBlank` que también rechaza cadenas vacías |
| Validar todo en el controller | Las reglas de negocio complejas van en el servicio |
| No validar objetos anidados | Agregar `@Valid` al campo del objeto anidado |
| No personalizar mensajes de error | Siempre usar `message` con textos claros en español |
| No manejar `MethodArgumentNotValidException` | Crear un `@RestControllerAdvice` con respuestas claras |

---

## Ejercicios Prácticos

### Ejercicio 1: Validación Completa
Crea un DTO para registro de usuario con: nombre, email, password (min 8 chars, al menos 1 mayúscula, 1 número), fecha de nacimiento (mayor de 18 años), y dirección anidada. Implementa todas las validaciones.

### Ejercicio 2: Validación Custom
Crea una anotación `@PasswordSeguro` que valide complejidad de contraseña (mayúsculas, minúsculas, números, caracteres especiales).

### Ejercicio 3: Grupos
Implementa un DTO para Producto donde el SKU sea obligatorio solo al crear, y el precio tenga un mínimo diferente para crear ($1) vs actualizar ($0.01).

---

## Enlaces y Referencias

- [Jakarta Bean Validation Specification](https://jakarta.ee/specifications/bean-validation/)
- [Hibernate Validator Documentation](https://docs.jboss.org/hibernate/stable/validator/reference/en-US/html_single/)
- [Spring Validation Guide](https://docs.spring.io/spring-framework/reference/core/validation/beanvalidation.html)
- [Baeldung - Spring Validation](https://www.baeldung.com/spring-boot-bean-validation)
