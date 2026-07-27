# 02 - Arquitectura en Capas (Layered Architecture)

## Que es la Arquitectura en Capas?

La arquitectura en capas organiza el codigo en niveles horizontales, donde cada capa tiene una
responsabilidad especifica y solo puede comunicarse con la capa inmediatamente inferior.
Es el patron mas comun en aplicaciones empresariales Java.

## Diagrama de Capas

```mermaid
graph TD
    subgraph "Capa de Presentacion"
        A[Controllers / REST API]
    end

    subgraph "Capa de Negocio"
        B[Services]
        C[Validadores]
    end

    subgraph "Capa de Persistencia"
        D[Repositories]
        E[DAOs]
    end

    subgraph "Capa de Base de Datos"
        F[(Database)]
    end

    A --> B
    B --> C
    B --> D
    D --> E
    E --> F

    style A fill:#2196F3,color:#fff
    style B fill:#4CAF50,color:#fff
    style C fill:#4CAF50,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#FF9800,color:#fff
    style F fill:#9C27B0,color:#fff
```

## Estructura del Proyecto

```
src/main/java/com/example/app/
├── presentation/           # Capa de Presentacion
│   ├── controller/
│   │   ├── PedidoController.java
│   │   └── ClienteController.java
│   ├── dto/
│   │   ├── PedidoRequest.java
│   │   ├── PedidoResponse.java
│   │   └── ClienteDTO.java
│   └── mapper/
│       └── PedidoMapper.java
├── business/               # Capa de Negocio
│   ├── service/
│   │   ├── PedidoService.java
│   │   └── ClienteService.java
│   ├── validator/
│   │   └── PedidoValidator.java
│   └── exception/
│       ├── BusinessException.java
│       └── ResourceNotFoundException.java
├── persistence/            # Capa de Persistencia
│   ├── repository/
│   │   ├── PedidoRepository.java
│   │   └── ClienteRepository.java
│   └── entity/
│       ├── PedidoEntity.java
│       └── ClienteEntity.java
└── config/                 # Configuracion transversal
    ├── SecurityConfig.java
    └── AppConfig.java
```

## Implementacion Completa

### Capa de Persistencia - Entidad

```java
// Entidad JPA - Pertenece a la capa de persistencia
import jakarta.persistence.*;
import java.time.LocalDateTime;
import java.math.BigDecimal;
import java.util.List;

@Entity
@Table(name = "pedidos")
public class PedidoEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "numero_pedido", unique = true, nullable = false)
    private String numeroPedido;

    @ManyToOne(fetch = FetchType.LAZY) // Carga perezosa para rendimiento
    @JoinColumn(name = "cliente_id", nullable = false)
    private ClienteEntity cliente;

    @OneToMany(mappedBy = "pedido", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<LineaPedidoEntity> lineas;

    @Column(nullable = false)
    private BigDecimal total;

    @Enumerated(EnumType.STRING)
    private EstadoPedido estado;

    @Column(name = "fecha_creacion")
    private LocalDateTime fechaCreacion;

    @PrePersist // Callback de JPA antes de persistir
    protected void onCreate() {
        this.fechaCreacion = LocalDateTime.now();
        this.estado = EstadoPedido.PENDIENTE;
    }

    // Getters y setters omitidos por brevedad
}
```

### Capa de Persistencia - Repositorio

```java
// Repositorio - Unica capa que accede a la base de datos
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.stereotype.Repository;
import java.util.List;
import java.util.Optional;

@Repository
public interface PedidoRepository extends JpaRepository<PedidoEntity, Long> {

    Optional<PedidoEntity> findByNumeroPedido(String numeroPedido);

    List<PedidoEntity> findByClienteIdAndEstado(Long clienteId, EstadoPedido estado);

    // Query nativo para reportes complejos
    @Query(value = """
        SELECT p.estado, COUNT(*), SUM(p.total)
        FROM pedidos p
        WHERE p.fecha_creacion >= :desde
        GROUP BY p.estado
        """, nativeQuery = true)
    List<Object[]> obtenerResumenPorEstado(LocalDateTime desde);
}
```

### Capa de Negocio - Servicio

```java
// Servicio - Contiene TODA la logica de negocio
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.util.List;
import java.util.UUID;

@Service
public class PedidoService {

    private final PedidoRepository pedidoRepository;
    private final ClienteRepository clienteRepository;
    private final PedidoValidator validator;

    // Inyeccion por constructor - Principio de Inversion de Dependencias
    public PedidoService(PedidoRepository pedidoRepository,
                         ClienteRepository clienteRepository,
                         PedidoValidator validator) {
        this.pedidoRepository = pedidoRepository;
        this.clienteRepository = clienteRepository;
        this.validator = validator;
    }

    @Transactional
    public PedidoEntity crearPedido(Long clienteId, List<LineaPedidoDTO> lineas) {
        // Validaciones de negocio
        validator.validarLineas(lineas);

        // Buscar cliente o lanzar excepcion
        ClienteEntity cliente = clienteRepository.findById(clienteId)
            .orElseThrow(() -> new ResourceNotFoundException("Cliente", clienteId));

        // Crear pedido con numero unico
        PedidoEntity pedido = new PedidoEntity();
        pedido.setNumeroPedido("PED-" + UUID.randomUUID().toString().substring(0, 8));
        pedido.setCliente(cliente);

        // Calcular total - logica de negocio pura
        BigDecimal total = lineas.stream()
            .map(l -> l.precioUnitario().multiply(BigDecimal.valueOf(l.cantidad())))
            .reduce(BigDecimal.ZERO, BigDecimal::add);

        pedido.setTotal(total);
        return pedidoRepository.save(pedido);
    }

    @Transactional
    public PedidoEntity cambiarEstado(Long pedidoId, EstadoPedido nuevoEstado) {
        PedidoEntity pedido = pedidoRepository.findById(pedidoId)
            .orElseThrow(() -> new ResourceNotFoundException("Pedido", pedidoId));

        // Regla de negocio: validar transicion de estados
        validator.validarTransicionEstado(pedido.getEstado(), nuevoEstado);

        pedido.setEstado(nuevoEstado);
        return pedidoRepository.save(pedido);
    }

    @Transactional(readOnly = true) // Optimizacion para lecturas
    public List<PedidoEntity> listarPorCliente(Long clienteId) {
        return pedidoRepository.findByClienteIdAndEstado(clienteId, null);
    }
}
```

### Capa de Presentacion - DTO con Records

```java
// DTO usando Records de Java 21 - inmutable por diseno
import jakarta.validation.constraints.*;
import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.List;

// Request DTO - lo que recibe el API
public record CrearPedidoRequest(
    @NotNull(message = "El ID del cliente es obligatorio")
    Long clienteId,

    @NotEmpty(message = "Debe incluir al menos una linea")
    List<LineaPedidoDTO> lineas
) {}

// DTO para cada linea del pedido
public record LineaPedidoDTO(
    @NotNull Long productoId,
    @Min(1) int cantidad,
    @DecimalMin("0.01") BigDecimal precioUnitario
) {}

// Response DTO - lo que devuelve el API
public record PedidoResponse(
    Long id,
    String numeroPedido,
    String nombreCliente,
    BigDecimal total,
    String estado,
    LocalDateTime fechaCreacion,
    List<LineaPedidoDTO> lineas
) {}
```

### Capa de Presentacion - Controller

```java
// Controller - Solo orquesta, NO contiene logica de negocio
import org.springframework.http.*;
import org.springframework.web.bind.annotation.*;
import jakarta.validation.Valid;
import java.util.List;

@RestController
@RequestMapping("/api/v1/pedidos")
public class PedidoController {

    private final PedidoService service;
    private final PedidoMapper mapper;

    public PedidoController(PedidoService service, PedidoMapper mapper) {
        this.service = service;
        this.mapper = mapper;
    }

    @PostMapping
    public ResponseEntity<PedidoResponse> crear(@Valid @RequestBody CrearPedidoRequest request) {
        // El controller solo: recibe, delega y responde
        PedidoEntity pedido = service.crearPedido(request.clienteId(), request.lineas());
        PedidoResponse response = mapper.toResponse(pedido);
        return ResponseEntity.status(HttpStatus.CREATED).body(response);
    }

    @PatchMapping("/{id}/estado")
    public ResponseEntity<PedidoResponse> cambiarEstado(
            @PathVariable Long id,
            @RequestParam EstadoPedido estado) {
        PedidoEntity pedido = service.cambiarEstado(id, estado);
        return ResponseEntity.ok(mapper.toResponse(pedido));
    }

    @GetMapping("/cliente/{clienteId}")
    public ResponseEntity<List<PedidoResponse>> listarPorCliente(@PathVariable Long clienteId) {
        List<PedidoResponse> pedidos = service.listarPorCliente(clienteId)
            .stream()
            .map(mapper::toResponse)
            .toList(); // Metodo de Java 16+
        return ResponseEntity.ok(pedidos);
    }
}
```

## Reglas de la Arquitectura en Capas

| Regla | Descripcion |
|-------|-------------|
| Dependencia unidireccional | Cada capa solo depende de la inmediatamente inferior |
| Sin saltos de capa | Presentacion NO accede directamente a Persistencia |
| DTOs en los bordes | Usar DTOs entre Presentacion y Negocio |
| Transacciones en Negocio | `@Transactional` solo en la capa de servicio |
| Sin logica en Controllers | Los controllers son delegadores puros |

## Ventajas y Desventajas

| Ventajas | Desventajas |
|----------|-------------|
| Facil de entender | Rigidez en proyectos grandes |
| Separacion clara | Tiende a generar modelos anemicos |
| Testing por capas | Cambios atraviesan todas las capas |
| Equipos pueden trabajar en paralelo | Acoplamiento vertical |

## Anti-patrones a Evitar

1. **Modelo Anemico**: Entidades sin logica, toda la logica en servicios
2. **Servicio Dios**: Un servicio con cientos de metodos
3. **Saltar capas**: Inyectar repositorios directamente en controllers
4. **DTOs que son copias exactas de entidades**: Cada DTO debe tener un proposito

## Ejercicios

1. Crear una aplicacion de gestion de biblioteca con 3 capas
2. Implementar validaciones de negocio en la capa de servicio
3. Agregar paginacion usando `Pageable` de Spring Data
4. Implementar un mapper usando MapStruct

## Links

- [Spring Boot Layered Architecture](https://www.baeldung.com/spring-boot-architecture)
- [Package by Layer vs Package by Feature](https://phauer.com/2020/package-by-feature/)
