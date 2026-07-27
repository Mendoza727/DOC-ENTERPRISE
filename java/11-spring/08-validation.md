# 08 — Bean Validation en Spring

> **Spring Framework 6.x · Java 21 · Jakarta Validation 3.0**
> Validación declarativa, custom validators, grupos y mensajes.

---

## Tabla de Contenidos

1. [¿Qué es Bean Validation?](#1-qué-es-bean-validation)
2. [Anotaciones de validación estándar](#2-anotaciones-de-validación-estándar)
3. [@Valid en controladores](#3-valid-en-controladores)
4. [Mensajes personalizados](#4-mensajes-personalizados)
5. [Validadores personalizados](#5-validadores-personalizados)
6. [Grupos de validación](#6-grupos-de-validación)
7. [Validación en servicios](#7-validación-en-servicios)
8. [Validación de colecciones y anidados](#8-validación-de-colecciones-y-anidados)
9. [Integración con manejo de errores](#9-integración-con-manejo-de-errores)
10. [Errores comunes en entrevistas](#10-errores-comunes-en-entrevistas)
11. [Ejercicios](#11-ejercicios)
12. [FAQ](#12-faq)

---

## 1. ¿Qué es Bean Validation?

**Bean Validation** (Jakarta Validation, antes JSR 380) es un estándar Java para validar objetos de forma declarativa usando anotaciones.

### Dependencia

```xml
<!-- Spring Boot incluye esto automáticamente con spring-boot-starter-validation -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

```mermaid
graph LR
    subgraph "Flujo de Validación"
        REQ["Request HTTP<br/>(JSON)"] --> DES["Deserialización<br/>(Jackson)"]
        DES --> DTO["DTO/Record<br/>(con anotaciones)"]
        DTO --> VAL["Validación<br/>(@Valid)"]
        VAL -->|"Válido"| CTRL["Controller"]
        VAL -->|"Inválido"| ERR["MethodArgumentNotValidException<br/>→ 400 Bad Request"]
    end

    style VAL fill:#FF9800,color:#fff
    style ERR fill:#F44336,color:#fff
```

---

## 2. Anotaciones de Validación Estándar

### Tabla completa de anotaciones

| Anotación | Aplica a | Descripción |
|-----------|----------|-------------|
| `@NotNull` | Cualquier tipo | No puede ser null |
| `@NotBlank` | String | No null, no vacío, no solo espacios |
| `@NotEmpty` | String, Collection, Map, Array | No null y no vacío |
| `@Size(min, max)` | String, Collection, Map, Array | Tamaño entre min y max |
| `@Min(value)` | Numérico | Valor mínimo |
| `@Max(value)` | Numérico | Valor máximo |
| `@Positive` | Numérico | Mayor que 0 |
| `@PositiveOrZero` | Numérico | Mayor o igual a 0 |
| `@Negative` | Numérico | Menor que 0 |
| `@NegativeOrZero` | Numérico | Menor o igual a 0 |
| `@DecimalMin` | Numérico/String | Valor decimal mínimo |
| `@DecimalMax` | Numérico/String | Valor decimal máximo |
| `@Digits(integer, fraction)` | Numérico | Número de dígitos |
| `@Email` | String | Formato de email válido |
| `@Pattern(regexp)` | String | Coincide con expresión regular |
| `@Past` | Fecha/Hora | Debe ser en el pasado |
| `@PastOrPresent` | Fecha/Hora | Pasado o presente |
| `@Future` | Fecha/Hora | Debe ser en el futuro |
| `@FutureOrPresent` | Fecha/Hora | Futuro o presente |
| `@AssertTrue` | boolean | Debe ser true |
| `@AssertFalse` | boolean | Debe ser false |

### Ejemplo con Record (DTO)

```java
/**
 * DTO de creación de empleado con validaciones completas.
 * Usa record de Java 21 para inmutabilidad.
 */
public record EmpleadoRequest(

        @NotBlank(message = "El nombre es obligatorio")
        @Size(min = 2, max = 100, message = "El nombre debe tener entre {min} y {max} caracteres")
        String nombre,

        @NotBlank(message = "El apellido es obligatorio")
        @Size(min = 2, max = 100, message = "El apellido debe tener entre {min} y {max} caracteres")
        String apellido,

        @NotBlank(message = "El email es obligatorio")
        @Email(message = "El email no tiene un formato válido")
        String email,

        @NotBlank(message = "El RFC es obligatorio")
        @Pattern(
                regexp = "^[A-ZÑ&]{3,4}\\d{6}[A-Z0-9]{3}$",
                message = "El RFC no tiene un formato válido (ej: XAXX010101000)"
        )
        String rfc,

        @NotNull(message = "La fecha de nacimiento es obligatoria")
        @Past(message = "La fecha de nacimiento debe ser en el pasado")
        LocalDate fechaNacimiento,

        @NotNull(message = "El salario es obligatorio")
        @Positive(message = "El salario debe ser positivo")
        @Digits(integer = 8, fraction = 2, message = "El salario debe tener máximo {integer} enteros y {fraction} decimales")
        BigDecimal salarioBruto,

        @NotNull(message = "El departamento es obligatorio")
        @Positive(message = "El ID de departamento debe ser positivo")
        Long departamentoId,

        @Size(max = 500, message = "Las notas no pueden exceder {max} caracteres")
        String notas
) {}
```

---

## 3. @Valid en Controladores

```java
@RestController
@RequestMapping("/api/v1/empleados")
public class EmpleadoController {

    private final EmpleadoService empleadoService;

    public EmpleadoController(EmpleadoService empleadoService) {
        this.empleadoService = empleadoService;
    }

    /**
     * @Valid activa la validación automática del body.
     * Si falla, Spring lanza MethodArgumentNotValidException → 400 Bad Request.
     */
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public EmpleadoResponse crear(@Valid @RequestBody EmpleadoRequest request) {
        return empleadoService.registrar(request);
    }

    @PutMapping("/{id}")
    public EmpleadoResponse actualizar(
            @PathVariable @Positive(message = "El ID debe ser positivo") Long id,
            @Valid @RequestBody EmpleadoRequest request) {
        return empleadoService.actualizar(id, request);
    }

    /**
     * Validación de parámetros de query.
     * Requiere @Validated en la clase del controlador.
     */
    @GetMapping("/buscar")
    public Page<EmpleadoResponse> buscar(
            @RequestParam @NotBlank(message = "El término de búsqueda es obligatorio") String query,
            @RequestParam(defaultValue = "0") @Min(0) int pagina,
            @RequestParam(defaultValue = "20") @Min(1) @Max(100) int tamano) {

        return empleadoService.buscar(query, PageRequest.of(pagina, tamano));
    }
}
```

### @Validated en la clase (para validar @PathVariable y @RequestParam)

```java
@RestController
@RequestMapping("/api/v1/empleados")
@Validated // Necesario para validar parámetros individuales (@PathVariable, @RequestParam)
public class EmpleadoController {

    @GetMapping("/{id}")
    public EmpleadoResponse buscarPorId(
            @PathVariable @Min(value = 1, message = "El ID debe ser al menos 1") Long id) {
        return empleadoService.buscarPorId(id);
    }
}
```

---

## 4. Mensajes Personalizados

### Archivo de mensajes: `ValidationMessages.properties`

```properties
# src/main/resources/ValidationMessages.properties

# Mensajes genéricos
javax.validation.constraints.NotBlank.message=Este campo es obligatorio
javax.validation.constraints.NotNull.message=Este campo no puede ser null
javax.validation.constraints.Size.message=Debe tener entre {min} y {max} caracteres
javax.validation.constraints.Email.message=Formato de email inválido

# Mensajes específicos para entidades
empleado.nombre.notblank=El nombre del empleado es obligatorio
empleado.nombre.size=El nombre debe tener entre {min} y {max} caracteres
empleado.email.email=El email del empleado no es válido: ${validatedValue}
empleado.salario.positive=El salario debe ser un valor positivo, pero se recibió: ${validatedValue}
empleado.rfc.pattern=El RFC '{validatedValue}' no tiene un formato válido
```

### Uso en el record

```java
public record EmpleadoRequest(

        @NotBlank(message = "{empleado.nombre.notblank}")
        @Size(min = 2, max = 100, message = "{empleado.nombre.size}")
        String nombre,

        @Email(message = "{empleado.email.email}")
        String email,

        @Positive(message = "{empleado.salario.positive}")
        BigDecimal salarioBruto
) {}
```

---

## 5. Validadores Personalizados

### Anotación personalizada

```java
/**
 * Valida que un RFC mexicano sea válido.
 * Incluye validación de formato y dígito verificador.
 */
@Target({ElementType.FIELD, ElementType.PARAMETER, ElementType.RECORD_COMPONENT})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = RfcValidator.class)
@Documented
public @interface RfcValido {

    String message() default "El RFC no es válido";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};

    boolean permitirGenerico() default false; // Permitir RFC genérico (XAXX010101000)
}
```

### Implementación del validador

```java
/**
 * Validador personalizado para RFC mexicano.
 * Implementa ConstraintValidator con la lógica de negocio.
 */
public class RfcValidator implements ConstraintValidator<RfcValido, String> {

    private static final Pattern RFC_PATTERN = Pattern.compile(
            "^[A-ZÑ&]{3,4}\\d{6}[A-Z0-9]{3}$"
    );

    private static final String RFC_GENERICO = "XAXX010101000";
    private boolean permitirGenerico;

    @Override
    public void initialize(RfcValido annotation) {
        this.permitirGenerico = annotation.permitirGenerico();
    }

    @Override
    public boolean isValid(String rfc, ConstraintValidatorContext context) {
        // Null es válido — usar @NotNull adicionalmente si se requiere
        if (rfc == null || rfc.isBlank()) {
            return true;
        }

        String rfcUpper = rfc.toUpperCase().trim();

        // Verificar RFC genérico
        if (!permitirGenerico && rfcUpper.equals(RFC_GENERICO)) {
            context.disableDefaultConstraintViolation();
            context.buildConstraintViolationWithTemplate("No se permite RFC genérico")
                    .addConstraintViolation();
            return false;
        }

        // Verificar formato
        if (!RFC_PATTERN.matcher(rfcUpper).matches()) {
            return false;
        }

        // Verificar longitud según persona física (13) o moral (12)
        return rfcUpper.length() == 12 || rfcUpper.length() == 13;
    }
}
```

### Validador con inyección de dependencias

```java
/**
 * Valida que un email no esté ya registrado en el sistema.
 * Este validador puede acceder a beans de Spring (Repository, Service).
 */
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = EmailUnicoValidator.class)
public @interface EmailUnico {
    String message() default "Este email ya está registrado";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

/**
 * El validador es un bean de Spring — puede inyectar dependencias.
 */
@Component
public class EmailUnicoValidator implements ConstraintValidator<EmailUnico, String> {

    private final UsuarioRepository usuarioRepository;

    // Inyección por constructor — funciona porque es un @Component
    public EmailUnicoValidator(UsuarioRepository usuarioRepository) {
        this.usuarioRepository = usuarioRepository;
    }

    @Override
    public boolean isValid(String email, ConstraintValidatorContext context) {
        if (email == null || email.isBlank()) {
            return true; // @NotBlank se encarga de esto
        }
        return !usuarioRepository.existsByEmail(email.toLowerCase());
    }
}
```

### Validación de clase (cross-field)

```java
/**
 * Validación que involucra múltiples campos del mismo objeto.
 * Ejemplo: validar que fechaFin sea posterior a fechaInicio.
 */
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = RangoFechasValidator.class)
public @interface RangoFechasValido {
    String message() default "La fecha de fin debe ser posterior a la fecha de inicio";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
    String campoInicio();
    String campoFin();
}

public class RangoFechasValidator implements ConstraintValidator<RangoFechasValido, Object> {

    private String campoInicio;
    private String campoFin;

    @Override
    public void initialize(RangoFechasValido annotation) {
        this.campoInicio = annotation.campoInicio();
        this.campoFin = annotation.campoFin();
    }

    @Override
    public boolean isValid(Object obj, ConstraintValidatorContext context) {
        try {
            BeanWrapper wrapper = new BeanWrapperImpl(obj);
            LocalDate inicio = (LocalDate) wrapper.getPropertyValue(campoInicio);
            LocalDate fin = (LocalDate) wrapper.getPropertyValue(campoFin);

            if (inicio == null || fin == null) return true;

            boolean valido = fin.isAfter(inicio);
            if (!valido) {
                context.disableDefaultConstraintViolation();
                context.buildConstraintViolationWithTemplate(context.getDefaultConstraintMessageTemplate())
                        .addPropertyNode(campoFin)
                        .addConstraintViolation();
            }
            return valido;
        } catch (Exception e) {
            return false;
        }
    }
}

// Uso en el DTO
@RangoFechasValido(campoInicio = "fechaInicio", campoFin = "fechaFin")
public record ReporteRequest(
        @NotNull LocalDate fechaInicio,
        @NotNull LocalDate fechaFin,
        @NotBlank String tipo
) {}
```

---

## 6. Grupos de Validación

Los **grupos** permiten validar diferentes campos según la operación (crear, actualizar, etc.).

### Definir interfaces de grupo

```java
// Interfaces vacías que actúan como marcadores
public interface OnCreate {}
public interface OnUpdate {}
public interface OnDelete {}
```

### Usar grupos en el DTO

```java
public record CuentaRequest(

        @Null(groups = OnCreate.class, message = "El ID no debe enviarse al crear")
        @NotNull(groups = OnUpdate.class, message = "El ID es obligatorio para actualizar")
        Long id,

        @NotBlank(groups = {OnCreate.class, OnUpdate.class},
                message = "El nombre es obligatorio")
        String nombre,

        @NotBlank(groups = OnCreate.class, message = "El email es obligatorio al crear")
        @Email(groups = {OnCreate.class, OnUpdate.class})
        String email,

        @NotBlank(groups = OnCreate.class, message = "La contraseña es obligatoria al crear")
        @Size(min = 8, groups = OnCreate.class, message = "La contraseña debe tener al menos 8 caracteres")
        String password,

        @NotNull(groups = OnDelete.class, message = "El motivo de eliminación es obligatorio")
        String motivoEliminacion
) {}
```

### Usar grupos en el controlador

```java
@RestController
@RequestMapping("/api/v1/cuentas")
public class CuentaController {

    /**
     * @Validated con grupo — solo valida las anotaciones del grupo OnCreate.
     * No valida campos con grupo OnUpdate o OnDelete.
     */
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public CuentaResponse crear(
            @Validated(OnCreate.class) @RequestBody CuentaRequest request) {
        return cuentaService.crear(request);
    }

    @PutMapping("/{id}")
    public CuentaResponse actualizar(
            @PathVariable Long id,
            @Validated(OnUpdate.class) @RequestBody CuentaRequest request) {
        return cuentaService.actualizar(id, request);
    }

    @DeleteMapping("/{id}")
    public void eliminar(
            @PathVariable Long id,
            @Validated(OnDelete.class) @RequestBody CuentaRequest request) {
        cuentaService.eliminar(id, request);
    }
}
```

### Secuencia de grupos con @GroupSequence

```java
/**
 * Define el orden de validación.
 * Si el primer grupo falla, no se evalúan los siguientes.
 */
@GroupSequence({Formato.class, Logica.class, Persistencia.class})
public interface ValidacionCompleta {}

public interface Formato {} // Validaciones de formato (regex, size, etc.)
public interface Logica {}  // Validaciones de lógica de negocio
public interface Persistencia {} // Validaciones contra BD (unicidad, etc.)

public record RegistroRequest(
        @NotBlank(groups = Formato.class)
        @Pattern(regexp = "^[a-zA-Z ]+$", groups = Formato.class)
        String nombre,

        @NotBlank(groups = Formato.class)
        @Email(groups = Formato.class)
        @EmailUnico(groups = Persistencia.class) // Solo se valida si Formato pasa
        String email,

        @NotBlank(groups = Formato.class)
        @Size(min = 8, groups = Formato.class)
        @PasswordSeguro(groups = Logica.class)  // Solo se valida si Formato pasa
        String password
) {}
```

---

## 7. Validación en Servicios

```java
/**
 * Validación programática en la capa de servicio.
 * Usa @Validated en la clase para habilitar validación de métodos.
 */
@Service
@Validated
public class TransferenciaService {

    private final Validator validator;

    public TransferenciaService(Validator validator) {
        this.validator = validator;
    }

    /**
     * Validación declarativa en parámetros de método.
     */
    public void transferir(
            @NotNull @Positive Long cuentaOrigen,
            @NotNull @Positive Long cuentaDestino,
            @NotNull @Positive BigDecimal monto) {

        if (cuentaOrigen.equals(cuentaDestino)) {
            throw new IllegalArgumentException("No se puede transferir a la misma cuenta");
        }

        // Lógica de transferencia
    }

    /**
     * Validación programática — útil cuando las reglas son dinámicas.
     */
    public void procesarLote(List<TransferenciaRequest> transferencias) {
        for (int i = 0; i < transferencias.size(); i++) {
            Set<ConstraintViolation<TransferenciaRequest>> violaciones =
                    validator.validate(transferencias.get(i));

            if (!violaciones.isEmpty()) {
                String errores = violaciones.stream()
                        .map(v -> v.getPropertyPath() + ": " + v.getMessage())
                        .collect(Collectors.joining(", "));

                throw new ValidacionException(
                        "Error en transferencia #%d: %s".formatted(i + 1, errores));
            }
        }

        // Procesar todas las transferencias válidas
        transferencias.forEach(this::ejecutarTransferencia);
    }
}
```

---

## 8. Validación de Colecciones y Anidados

```java
public record PedidoRequest(

        @NotNull(message = "El cliente es obligatorio")
        @Positive
        Long clienteId,

        // @Valid propaga la validación a los elementos de la lista
        @Valid
        @NotEmpty(message = "El pedido debe tener al menos un item")
        @Size(max = 50, message = "Un pedido no puede tener más de 50 items")
        List<ItemPedidoRequest> items,

        // Objeto anidado — @Valid propaga la validación
        @Valid
        @NotNull(message = "La dirección de envío es obligatoria")
        DireccionRequest direccionEnvio,

        @Size(max = 500)
        String notasEntrega
) {}

public record ItemPedidoRequest(

        @NotNull(message = "El ID del producto es obligatorio")
        @Positive
        Long productoId,

        @NotNull(message = "La cantidad es obligatoria")
        @Min(value = 1, message = "La cantidad mínima es 1")
        @Max(value = 999, message = "La cantidad máxima es 999")
        Integer cantidad,

        @PositiveOrZero(message = "El descuento no puede ser negativo")
        BigDecimal descuento
) {}

public record DireccionRequest(

        @NotBlank(message = "La calle es obligatoria")
        @Size(max = 200)
        String calle,

        @NotBlank(message = "La ciudad es obligatoria")
        String ciudad,

        @NotBlank(message = "El código postal es obligatorio")
        @Pattern(regexp = "^\\d{5}$", message = "El código postal debe tener 5 dígitos")
        String codigoPostal,

        @NotBlank(message = "El país es obligatorio")
        @Size(min = 2, max = 2, message = "Usa código ISO de 2 letras (ej: MX, ES)")
        String pais
) {}
```

---

## 9. Integración con Manejo de Errores

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    /**
     * Maneja errores de validación en @RequestBody.
     */
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ProblemDetail> handleValidacion(MethodArgumentNotValidException ex) {
        ProblemDetail problem = ProblemDetail.forStatus(HttpStatus.BAD_REQUEST);
        problem.setTitle("Error de validación");
        problem.setDetail("Uno o más campos no son válidos");

        Map<String, String> errores = new LinkedHashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(error ->
                errores.put(error.getField(), error.getDefaultMessage())
        );

        // Errores a nivel de clase (cross-field)
        ex.getBindingResult().getGlobalErrors().forEach(error ->
                errores.put(error.getObjectName(), error.getDefaultMessage())
        );

        problem.setProperty("errores", errores);

        return ResponseEntity.badRequest().body(problem);
    }

    /**
     * Maneja errores de validación en @PathVariable y @RequestParam.
     */
    @ExceptionHandler(ConstraintViolationException.class)
    public ResponseEntity<ProblemDetail> handleConstraint(ConstraintViolationException ex) {
        ProblemDetail problem = ProblemDetail.forStatus(HttpStatus.BAD_REQUEST);
        problem.setTitle("Parámetro inválido");

        Map<String, String> errores = new LinkedHashMap<>();
        ex.getConstraintViolations().forEach(violation -> {
            String campo = violation.getPropertyPath().toString();
            campo = campo.substring(campo.lastIndexOf('.') + 1); // Solo el nombre del campo
            errores.put(campo, violation.getMessage());
        });

        problem.setProperty("errores", errores);

        return ResponseEntity.badRequest().body(problem);
    }
}
```

### Ejemplo de respuesta de error

```json
{
    "type": "about:blank",
    "title": "Error de validación",
    "status": 400,
    "detail": "Uno o más campos no son válidos",
    "errores": {
        "nombre": "El nombre es obligatorio",
        "email": "El email no tiene un formato válido",
        "salarioBruto": "El salario debe ser positivo",
        "rfc": "El RFC no tiene un formato válido (ej: XAXX010101000)"
    }
}
```

---

## 10. Errores Comunes en Entrevistas

| Error | Realidad |
|-------|---------|
| "@Valid y @Validated son iguales" | `@Valid` es de Jakarta; `@Validated` es de Spring y soporta **grupos** |
| "@NotNull valida strings vacíos" | No — `""` pasa `@NotNull`. Usar `@NotBlank` para strings |
| "Los validadores personalizados no pueden inyectar beans" | Sí pueden — Spring los registra como beans si implementan `ConstraintValidator` |
| "La validación solo funciona en controllers" | Funciona en cualquier bean de Spring con `@Validated` en la clase |
| "@Valid propaga automáticamente a objetos anidados" | Solo si el campo anidado tiene `@Valid` explícitamente |
| "Los grupos se validan todos simultáneamente" | Con `@GroupSequence` se puede definir un orden secuencial |

---

## 11. Ejercicios

### Ejercicio 1: DTO con Validaciones Completas

Crear un `FacturaRequest` con:
- RFC del cliente (validador personalizado `@RfcValido`)
- Lista de conceptos con `@Valid` (producto, cantidad, precio unitario)
- Fecha de emisión (`@PastOrPresent`)
- Moneda (`@Pattern` para ISO 4217: MXN, USD, EUR)

### Ejercicio 2: Validador Cross-field

Crear un `@PasswordsCoinciden` que valide que los campos `password` y `confirmPassword` sean iguales en un `RegistroRequest`.

### Ejercicio 3: Grupos de Validación

Crear un CRUD de `Producto` donde:
- Al crear: validar nombre, precio y categoría
- Al actualizar: validar id (obligatorio) + nombre y precio
- Al eliminar: validar id y motivo de eliminación
- Usar `OnCreate`, `OnUpdate` y `OnDelete` como grupos

---

## 12. FAQ

**P: ¿`@NotBlank` valida null?**
R: Sí — `@NotBlank` rechaza null, cadena vacía y cadena con solo espacios. Es más estricto que `@NotNull`.

**P: ¿Cómo valido un enum que viene como String?**
R: Crea un `@ValidEnum` personalizado que verifique si el string es un valor válido del enum.

**P: ¿La validación se ejecuta antes o después de la deserialización?**
R: Después. Primero Jackson deserializa el JSON al DTO, luego Spring valida el objeto resultante.

**P: ¿Puedo tener múltiples validaciones en el mismo campo?**
R: Sí. Se evalúan todas y se retornan todos los errores (no se detiene en el primero).

**P: ¿Cómo internacionalizo los mensajes de validación?**
R: Usa `ValidationMessages_es.properties`, `ValidationMessages_en.properties`, etc.

---

## Checklist de Aprendizaje

- [ ] Conocer las anotaciones estándar de Bean Validation
- [ ] Usar `@Valid` en controladores para validar `@RequestBody`
- [ ] Usar `@Validated` en la clase para validar `@PathVariable` y `@RequestParam`
- [ ] Crear validadores personalizados con `@Constraint` y `ConstraintValidator`
- [ ] Implementar validación cross-field a nivel de clase
- [ ] Usar grupos de validación (`OnCreate`, `OnUpdate`)
- [ ] Propagar validación a objetos anidados con `@Valid`
- [ ] Integrar con `@ControllerAdvice` para respuestas de error consistentes
- [ ] Personalizar mensajes con `ValidationMessages.properties`

---

> **Anterior:** [07 - Scheduling, Async y Caching](./07-scheduling-async-caching.md) · **Siguiente:** [Spring Boot (módulo 12)](../12-springboot/README.md)
