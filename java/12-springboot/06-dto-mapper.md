# 06 — DTO Pattern y Mappers

> **Spring Boot 3.x · Java 21**
> DTO pattern, Records como DTOs, MapStruct y mapper manual.

---

## Tabla de Contenidos

1. [¿Qué es un DTO y por qué usarlo?](#1-qué-es-un-dto-y-por-qué-usarlo)
2. [Records como DTOs (Java 21)](#2-records-como-dtos-java-21)
3. [DTOs de entrada vs salida](#3-dtos-de-entrada-vs-salida)
4. [Mapper manual](#4-mapper-manual)
5. [MapStruct — Generación automática](#5-mapstruct--generación-automática)
6. [Mapeo de colecciones y anidados](#6-mapeo-de-colecciones-y-anidados)
7. [Ejemplo completo: módulo Empleado](#7-ejemplo-completo-módulo-empleado)
8. [Buenas prácticas](#8-buenas-prácticas)
9. [Errores comunes en entrevistas](#9-errores-comunes-en-entrevistas)
10. [Ejercicios](#10-ejercicios)
11. [FAQ](#11-faq)

---

## 1. ¿Qué es un DTO y por qué Usarlo?

Un **DTO (Data Transfer Object)** es un objeto que transporta datos entre capas de la aplicación, especialmente entre el controller y el mundo exterior.

```mermaid
graph LR
    CLIENT["Cliente<br/>(Frontend/Postman)"]
    CLIENT -->|"JSON Request"| REQ["Request DTO<br/>(ProductoRequest)"]
    REQ --> CTRL["Controller"]
    CTRL --> SVC["Service"]
    SVC --> ENT["Entidad JPA<br/>(Producto)"]
    ENT --> DB["Base de Datos"]

    DB --> ENT2["Entidad JPA"]
    ENT2 --> SVC2["Service"]
    SVC2 --> RESP["Response DTO<br/>(ProductoResponse)"]
    RESP --> CTRL2["Controller"]
    CTRL2 -->|"JSON Response"| CLIENT2["Cliente"]

    style REQ fill:#2196F3,color:#fff
    style ENT fill:#FF9800,color:#fff
    style RESP fill:#4CAF50,color:#fff
```

### ¿Por qué NO exponer la entidad JPA directamente?

| Problema | Consecuencia |
|----------|-------------|
| **Seguridad** | Se exponen campos sensibles (password, tokens) |
| **Acoplamiento** | Cambiar la entidad rompe el API público |
| **Lazy loading** | `LazyInitializationException` al serializar |
| **Recursión infinita** | Relaciones bidirectionales causan stack overflow |
| **Sobreexposición** | Se envían campos que el cliente no necesita |
| **Subexposición** | Faltan datos calculados que el cliente sí necesita |

```java
// MAL — exponer la entidad directamente
@GetMapping("/{id}")
public Empleado buscar(@PathVariable Long id) {
    return empleadoRepository.findById(id).orElseThrow();
    // Problemas: expone password_hash, relaciones lazy, campos internos
}

// BIEN — usar un DTO
@GetMapping("/{id}")
public EmpleadoResponse buscar(@PathVariable Long id) {
    return empleadoService.buscarPorId(id);
    // Solo los campos que el cliente necesita, formateados apropiadamente
}
```

---

## 2. Records como DTOs (Java 21)

Los **records** de Java son ideales para DTOs: inmutables, concisos, con `equals()`, `hashCode()` y `toString()` generados.

### Request DTO (entrada)

```java
/**
 * DTO de entrada para crear un empleado.
 * Record = inmutable, sin boilerplate.
 * Las validaciones se aplican con @Valid en el controller.
 */
public record EmpleadoRequest(

        @NotBlank(message = "El nombre es obligatorio")
        @Size(min = 2, max = 100, message = "El nombre debe tener entre {min} y {max} caracteres")
        String nombre,

        @NotBlank(message = "El apellido es obligatorio")
        @Size(min = 2, max = 100)
        String apellido,

        @NotBlank(message = "El email es obligatorio")
        @Email(message = "El email no tiene un formato válido")
        String email,

        @NotNull(message = "El salario es obligatorio")
        @Positive(message = "El salario debe ser positivo")
        @Digits(integer = 8, fraction = 2)
        BigDecimal salarioBruto,

        @NotNull(message = "El departamento es obligatorio")
        @Positive
        Long departamentoId,

        @Past(message = "La fecha de nacimiento debe ser en el pasado")
        LocalDate fechaNacimiento,

        @Size(max = 500)
        String notas
) {}
```

### Response DTO (salida)

```java
/**
 * DTO de salida para devolver datos de un empleado.
 * Solo incluye los campos que el cliente necesita.
 * Incluye datos calculados (nombreCompleto, antiguedad).
 */
public record EmpleadoResponse(
        Long id,
        String nombre,
        String apellido,
        String nombreCompleto,       // Campo calculado
        String email,
        BigDecimal salarioBruto,
        String departamento,         // Solo el nombre, no toda la entidad
        LocalDate fechaIngreso,
        long antiguedadDias,         // Campo calculado
        String estado
) {
    /**
     * Factory method para construir el Response desde la entidad.
     * Centraliza la lógica de transformación.
     */
    public static EmpleadoResponse from(Empleado empleado) {
        return new EmpleadoResponse(
                empleado.getId(),
                empleado.getNombre(),
                empleado.getApellido(),
                empleado.getNombre() + " " + empleado.getApellido(),
                empleado.getEmail(),
                empleado.getSalarioBruto(),
                empleado.getDepartamento().getNombre(),
                empleado.getFechaIngreso(),
                ChronoUnit.DAYS.between(empleado.getFechaIngreso(), LocalDate.now()),
                empleado.getEstado().name()
        );
    }
}
```

### Response DTO resumido (para listas)

```java
/**
 * DTO simplificado para listados — menos datos que el detalle completo.
 */
public record EmpleadoResumen(
        Long id,
        String nombreCompleto,
        String email,
        String departamento
) {
    public static EmpleadoResumen from(Empleado empleado) {
        return new EmpleadoResumen(
                empleado.getId(),
                empleado.getNombre() + " " + empleado.getApellido(),
                empleado.getEmail(),
                empleado.getDepartamento().getNombre()
        );
    }
}
```

---

## 3. DTOs de Entrada vs Salida

### ¿Separar o combinar?

| Enfoque | Cuándo usar |
|---------|-------------|
| **DTOs separados** (Request/Response) | APIs públicas, campos diferentes, validaciones solo en entrada |
| **DTO único** | Operaciones CRUD simples con pocos campos |

```java
// Request: lo que el cliente ENVÍA (con validaciones)
public record ProductoRequest(
        @NotBlank String nombre,
        @Positive BigDecimal precio,
        @NotBlank String categoria
) {}

// Response: lo que el cliente RECIBE (con datos calculados)
public record ProductoResponse(
        Long id,
        String nombre,
        BigDecimal precio,
        String categoria,
        BigDecimal precioConIva,     // Calculado
        LocalDateTime creadoEn,
        LocalDateTime actualizadoEn
) {}

// Update Request: puede ser diferente al Create
public record ProductoUpdateRequest(
        @Size(min = 2, max = 200) String nombre,  // Opcional en update
        @Positive BigDecimal precio,                // Opcional en update
        String categoria
) {}
```

---

## 4. Mapper Manual

Para proyectos pequeños o cuando la transformación tiene lógica de negocio.

```java
/**
 * Mapper manual — control total sobre la transformación.
 * Buena opción para proyectos pequeños o transformaciones complejas.
 */
@Component
public class EmpleadoMapper {

    /**
     * Request DTO → Entidad JPA (para crear).
     */
    public Empleado toEntity(EmpleadoRequest request, Departamento departamento) {
        Empleado empleado = new Empleado();
        empleado.setNombre(request.nombre().trim());
        empleado.setApellido(request.apellido().trim());
        empleado.setEmail(request.email().toLowerCase().trim());
        empleado.setSalarioBruto(request.salarioBruto());
        empleado.setDepartamento(departamento);
        empleado.setFechaNacimiento(request.fechaNacimiento());
        empleado.setNotas(request.notas());
        empleado.setFechaIngreso(LocalDate.now());
        empleado.setEstado(EstadoEmpleado.ACTIVO);
        return empleado;
    }

    /**
     * Actualiza una entidad existente con datos del request.
     * No modifica el ID, fecha de ingreso ni departamento.
     */
    public void updateEntity(Empleado empleado, EmpleadoUpdateRequest request) {
        if (request.nombre() != null) {
            empleado.setNombre(request.nombre().trim());
        }
        if (request.apellido() != null) {
            empleado.setApellido(request.apellido().trim());
        }
        if (request.email() != null) {
            empleado.setEmail(request.email().toLowerCase().trim());
        }
        if (request.salarioBruto() != null) {
            empleado.setSalarioBruto(request.salarioBruto());
        }
        empleado.setActualizadoEn(LocalDateTime.now());
    }

    /**
     * Entidad JPA → Response DTO.
     */
    public EmpleadoResponse toResponse(Empleado empleado) {
        return new EmpleadoResponse(
                empleado.getId(),
                empleado.getNombre(),
                empleado.getApellido(),
                empleado.getNombre() + " " + empleado.getApellido(),
                empleado.getEmail(),
                empleado.getSalarioBruto(),
                empleado.getDepartamento().getNombre(),
                empleado.getFechaIngreso(),
                ChronoUnit.DAYS.between(empleado.getFechaIngreso(), LocalDate.now()),
                empleado.getEstado().name()
        );
    }

    /**
     * Entidad → Resumen (para listas).
     */
    public EmpleadoResumen toResumen(Empleado empleado) {
        return new EmpleadoResumen(
                empleado.getId(),
                empleado.getNombre() + " " + empleado.getApellido(),
                empleado.getEmail(),
                empleado.getDepartamento().getNombre()
        );
    }

    /**
     * Lista de entidades → Lista de respuestas.
     */
    public List<EmpleadoResponse> toResponseList(List<Empleado> empleados) {
        return empleados.stream()
                .map(this::toResponse)
                .toList();
    }

    /**
     * Page de entidades → Page de respuestas.
     */
    public Page<EmpleadoResumen> toResumenPage(Page<Empleado> page) {
        return page.map(this::toResumen);
    }
}
```

---

## 5. MapStruct — Generación Automática

**MapStruct** genera código de mapeo en tiempo de compilación. Sin reflexión, máximo rendimiento.

### Dependencia Maven

```xml
<properties>
    <mapstruct.version>1.5.5.Final</mapstruct.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.mapstruct</groupId>
        <artifactId>mapstruct</artifactId>
        <version>${mapstruct.version}</version>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <configuration>
                <annotationProcessorPaths>
                    <path>
                        <groupId>org.mapstruct</groupId>
                        <artifactId>mapstruct-processor</artifactId>
                        <version>${mapstruct.version}</version>
                    </path>
                </annotationProcessorPaths>
                <compilerArgs>
                    <arg>-Amapstruct.defaultComponentModel=spring</arg>
                </compilerArgs>
            </configuration>
        </plugin>
    </plugins>
</build>
```

### Mapper con MapStruct

```java
/**
 * MapStruct genera la implementación automáticamente en tiempo de compilación.
 * componentModel = "spring" → se registra como bean de Spring.
 */
@Mapper(componentModel = "spring")
public interface ProductoMapper {

    /**
     * Mapeo directo — campos con el mismo nombre se mapean automáticamente.
     */
    ProductoResponse toResponse(Producto producto);

    /**
     * Mapeo con campos diferentes.
     */
    @Mapping(target = "id", ignore = true)           // No mapear el ID
    @Mapping(target = "creadoEn", ignore = true)     // No mapear fechas
    @Mapping(target = "actualizadoEn", ignore = true)
    @Mapping(target = "estado", constant = "ACTIVO") // Valor constante
    Producto toEntity(ProductoRequest request);

    /**
     * Mapeo con expresión Java.
     */
    @Mapping(target = "precioConIva",
             expression = "java(producto.getPrecio().multiply(new java.math.BigDecimal(\"1.16\")))")
    @Mapping(target = "nombreCategoria", source = "categoria.nombre")
    ProductoDetalleResponse toDetalleResponse(Producto producto);

    /**
     * Actualizar entidad existente (no crea una nueva).
     */
    @Mapping(target = "id", ignore = true)
    @Mapping(target = "creadoEn", ignore = true)
    @BeanMapping(nullValuePropertyMappingStrategy = NullValuePropertyMappingStrategy.IGNORE)
    void updateEntity(ProductoUpdateRequest request, @MappingTarget Producto producto);

    /**
     * Lista automática — MapStruct genera el loop.
     */
    List<ProductoResponse> toResponseList(List<Producto> productos);
}
```

### MapStruct con relaciones y tipos personalizados

```java
@Mapper(componentModel = "spring", uses = {DepartamentoMapper.class})
public interface EmpleadoMapper {

    @Mapping(target = "departamentoNombre", source = "departamento.nombre")
    @Mapping(target = "nombreCompleto",
             expression = "java(empleado.getNombre() + \" \" + empleado.getApellido())")
    @Mapping(target = "antiguedadDias",
             expression = "java(java.time.temporal.ChronoUnit.DAYS.between(empleado.getFechaIngreso(), java.time.LocalDate.now()))")
    @Mapping(target = "estado", source = "estado", qualifiedByName = "estadoToString")
    EmpleadoResponse toResponse(Empleado empleado);

    @Named("estadoToString")
    default String estadoToString(EstadoEmpleado estado) {
        return switch (estado) {
            case ACTIVO -> "Activo";
            case INACTIVO -> "Inactivo";
            case VACACIONES -> "En Vacaciones";
            case BAJA -> "Dado de Baja";
        };
    }
}
```

### Comparativa: Mapper Manual vs MapStruct

| Aspecto | Mapper Manual | MapStruct |
|---------|--------------|-----------|
| **Boilerplate** | Alto | Bajo (generado) |
| **Rendimiento** | Igual | Igual (sin reflexión) |
| **Control** | Total | Alto (con expresiones) |
| **Lógica compleja** | Natural | Posible pero verboso |
| **Errores** | En runtime | En compilación |
| **Curva de aprendizaje** | Ninguna | Baja-media |
| **Testing** | Fácil | Fácil (código generado simple) |
| **Dependencias** | Ninguna | MapStruct processor |

---

## 6. Mapeo de Colecciones y Anidados

```java
// Entidad con relaciones
@Entity
public class Pedido {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    private Cliente cliente;

    @OneToMany(mappedBy = "pedido", cascade = CascadeType.ALL)
    private List<ItemPedido> items;

    private BigDecimal total;
    private EstadoPedido estado;
    private LocalDateTime creadoEn;
}

// DTO Response con datos anidados
public record PedidoResponse(
        Long id,
        ClienteResumen cliente,        // DTO anidado — no la entidad completa
        List<ItemResponse> items,      // Lista de DTOs anidados
        BigDecimal total,
        String estado,
        LocalDateTime creadoEn,
        int totalItems                 // Campo calculado
) {
    public record ClienteResumen(Long id, String nombre, String email) {}
    public record ItemResponse(Long productoId, String productoNombre, int cantidad, BigDecimal subtotal) {}

    public static PedidoResponse from(Pedido pedido) {
        return new PedidoResponse(
                pedido.getId(),
                new ClienteResumen(
                        pedido.getCliente().getId(),
                        pedido.getCliente().getNombre(),
                        pedido.getCliente().getEmail()
                ),
                pedido.getItems().stream()
                        .map(item -> new ItemResponse(
                                item.getProducto().getId(),
                                item.getProducto().getNombre(),
                                item.getCantidad(),
                                item.getSubtotal()
                        ))
                        .toList(),
                pedido.getTotal(),
                pedido.getEstado().name(),
                pedido.getCreadoEn(),
                pedido.getItems().size()
        );
    }
}
```

---

## 7. Ejemplo Completo: Módulo Empleado

```java
// --- ENTIDAD ---
@Entity
@Table(name = "empleados")
public class Empleado {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String nombre;

    @Column(nullable = false)
    private String apellido;

    @Column(nullable = false, unique = true)
    private String email;

    @Column(precision = 10, scale = 2)
    private BigDecimal salarioBruto;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "departamento_id")
    private Departamento departamento;

    private LocalDate fechaIngreso;

    @Enumerated(EnumType.STRING)
    private EstadoEmpleado estado;

    // Getters, setters, constructors...
}

// --- CONTROLLER ---
@RestController
@RequestMapping("/api/v1/empleados")
@Validated
public class EmpleadoController {

    private final EmpleadoService empleadoService;

    public EmpleadoController(EmpleadoService empleadoService) {
        this.empleadoService = empleadoService;
    }

    @GetMapping
    public Page<EmpleadoResumen> listar(Pageable pageable) {
        return empleadoService.listar(pageable);
    }

    @GetMapping("/{id}")
    public EmpleadoResponse buscar(@PathVariable @Positive Long id) {
        return empleadoService.buscarPorId(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public EmpleadoResponse crear(@Valid @RequestBody EmpleadoRequest request) {
        return empleadoService.crear(request);
    }

    @PutMapping("/{id}")
    public EmpleadoResponse actualizar(
            @PathVariable @Positive Long id,
            @Valid @RequestBody EmpleadoUpdateRequest request) {
        return empleadoService.actualizar(id, request);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void eliminar(@PathVariable @Positive Long id) {
        empleadoService.eliminar(id);
    }
}

// --- SERVICE ---
@Service
@Transactional(readOnly = true)
public class EmpleadoService {

    private final EmpleadoRepository empleadoRepository;
    private final DepartamentoRepository departamentoRepository;
    private final EmpleadoMapper mapper;

    public EmpleadoService(
            EmpleadoRepository empleadoRepository,
            DepartamentoRepository departamentoRepository,
            EmpleadoMapper mapper) {
        this.empleadoRepository = empleadoRepository;
        this.departamentoRepository = departamentoRepository;
        this.mapper = mapper;
    }

    public Page<EmpleadoResumen> listar(Pageable pageable) {
        return empleadoRepository.findAll(pageable)
                .map(mapper::toResumen);
    }

    public EmpleadoResponse buscarPorId(Long id) {
        Empleado empleado = empleadoRepository.findById(id)
                .orElseThrow(() -> new RecursoNoEncontradoException("Empleado", id));
        return mapper.toResponse(empleado);
    }

    @Transactional
    public EmpleadoResponse crear(EmpleadoRequest request) {
        if (empleadoRepository.existsByEmail(request.email())) {
            throw new RecursoDuplicadoException("Empleado", "email", request.email());
        }

        Departamento depto = departamentoRepository.findById(request.departamentoId())
                .orElseThrow(() -> new RecursoNoEncontradoException("Departamento", request.departamentoId()));

        Empleado empleado = mapper.toEntity(request, depto);
        return mapper.toResponse(empleadoRepository.save(empleado));
    }

    @Transactional
    public EmpleadoResponse actualizar(Long id, EmpleadoUpdateRequest request) {
        Empleado empleado = empleadoRepository.findById(id)
                .orElseThrow(() -> new RecursoNoEncontradoException("Empleado", id));

        mapper.updateEntity(empleado, request);
        return mapper.toResponse(empleadoRepository.save(empleado));
    }

    @Transactional
    public void eliminar(Long id) {
        if (!empleadoRepository.existsById(id)) {
            throw new RecursoNoEncontradoException("Empleado", id);
        }
        empleadoRepository.deleteById(id);
    }
}
```

---

## 8. Buenas Prácticas

| Práctica | Descripción |
|----------|-------------|
| **NUNCA exponer entidades JPA** | Siempre usar DTOs en la capa de controller |
| **Separar Request y Response** | Diferentes necesidades (validación vs presentación) |
| **Usar Records para DTOs** | Inmutables, concisos, sin boilerplate |
| **Factory method `from()`** | Centralizar la transformación Entity → DTO |
| **DTOs resumidos para listas** | Menos datos en listados, detalle completo en GET /{id} |
| **Mapper como @Component** | Inyectable y testeable |
| **Campos calculados en el DTO** | `nombreCompleto`, `antiguedadDias`, `precioConIva` |
| **No incluir campos sensibles** | Nunca password, tokens o datos internos |

---

## 9. Errores Comunes en Entrevistas

| Error | Realidad |
|-------|---------|
| "Los DTOs son opcionales" | En APIs REST son **esenciales** para seguridad y desacoplamiento |
| "Records no sirven como DTOs porque son inmutables" | La inmutabilidad es una **ventaja** para DTOs |
| "MapStruct usa reflexión" | No — genera código fuente en **tiempo de compilación** |
| "Un solo DTO sirve para crear, actualizar y listar" | Genera acoplamiento y problemas de validación |
| "El mapper debe ir en el controller" | Debe ir en el **service** o como componente separado |
| "ModelMapper/Dozer son mejores que MapStruct" | MapStruct es más rápido (sin reflexión) y detecta errores en compilación |

---

## 10. Ejercicios

### Ejercicio 1: DTOs con Records

Crear para un módulo de "Productos":
- `ProductoRequest` con validaciones
- `ProductoResponse` con campo calculado `precioConIva`
- `ProductoResumen` para listados (solo id, nombre, precio)
- Factory methods `from()` en cada Response

### Ejercicio 2: Mapper Manual

Crear un `ProductoMapper` como `@Component` con:
- `toEntity(request)` → Producto
- `toResponse(producto)` → ProductoResponse
- `updateEntity(request, producto)` — actualización parcial
- `toResponseList(list)` → List<ProductoResponse>

### Ejercicio 3: MapStruct

Rehacer el ejercicio 2 usando MapStruct:
- Configurar MapStruct en pom.xml
- Crear `ProductoMapper` como interfaz `@Mapper`
- Usar `@Mapping` para campos calculados
- Usar `@BeanMapping(nullValuePropertyMappingStrategy = IGNORE)` para updates parciales

---

## 11. FAQ

**P: ¿Records soportan Jackson deserialización?**
R: Sí. Jackson 2.12+ soporta records nativamente. Spring Boot 3.x incluye esta versión.

**P: ¿Puedo usar Lombok `@Data` en lugar de records?**
R: Sí, pero los records son preferibles: son estándar de Java, inmutables y más concisos.

**P: ¿Los DTOs deben validarse también en el servicio?**
R: La validación con `@Valid` se hace en el controller. En el servicio puedes agregar validaciones de **negocio** adicionales.

**P: ¿Cuántos DTOs debería tener por entidad?**
R: Mínimo 2 (Request y Response). Opcionalmente un Resumen para listas y un UpdateRequest si difiere del crear.

---

## Checklist de Aprendizaje

- [ ] Entender por qué NO exponer entidades JPA
- [ ] Crear DTOs con records de Java 21
- [ ] Separar Request y Response DTOs
- [ ] Implementar factory methods `from()`
- [ ] Crear mapper manual como `@Component`
- [ ] Configurar y usar MapStruct
- [ ] Mapear colecciones, Page y objetos anidados
- [ ] Aplicar buenas prácticas de DTOs

---

> **Anterior:** [05 - Manejo de Errores](./05-manejo-errores.md) · **Siguiente:** [07 - Actuator](./07-actuator.md)
