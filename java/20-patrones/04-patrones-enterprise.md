# Patrones Enterprise

## Tabla de Contenidos

- [Repository](#repository)
- [DTO (Data Transfer Object)](#dto-data-transfer-object)
- [Saga](#saga)
- [CQRS](#cqrs)
- [Unit of Work](#unit-of-work)
- [Specification](#specification)
- [Ejercicios](#ejercicios)

---

## Repository

### Proposito

Media entre el dominio y las capas de acceso a datos usando una interfaz similar a una coleccion para acceder a los objetos del dominio. Encapsula la logica de persistencia.

### Implementacion con Spring Data JPA

```java
// Entidad de dominio
@Entity
@Table(name = "productos")
public class Producto {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 200)
    private String nombre;

    @Column(nullable = false, precision = 10, scale = 2)
    private BigDecimal precio;

    @Column(nullable = false)
    private int stock;

    @Enumerated(EnumType.STRING)
    private Categoria categoria;

    @Column(nullable = false)
    private boolean activo = true;

    @Column(name = "fecha_creacion", updatable = false)
    private LocalDateTime fechaCreacion;

    // Constructor, getters, setters...
}

// Repository basico con Spring Data JPA
public interface ProductoRepository extends JpaRepository<Producto, Long> {

    // Derived queries: Spring genera la query automaticamente
    List<Producto> findByCategoria(Categoria categoria);
    List<Producto> findByActivoTrue();
    List<Producto> findByPrecioBetween(BigDecimal min, BigDecimal max);
    Optional<Producto> findByNombreIgnoreCase(String nombre);
    List<Producto> findByNombreContainingIgnoreCaseAndActivoTrue(String nombre);
    boolean existsByNombreIgnoreCase(String nombre);
    long countByCategoria(Categoria categoria);

    // Queries personalizadas con JPQL
    @Query("SELECT p FROM Producto p WHERE p.stock < :minStock AND p.activo = true")
    List<Producto> findProductosConBajoStock(@Param("minStock") int minStock);

    @Query("SELECT p FROM Producto p WHERE p.categoria = :cat ORDER BY p.precio DESC")
    Page<Producto> findByCategoriaOrdenados(@Param("cat") Categoria cat, Pageable pageable);

    // Query nativa
    @Query(value = "SELECT * FROM productos WHERE EXTRACT(MONTH FROM fecha_creacion) = :mes",
           nativeQuery = true)
    List<Producto> findByMesCreacion(@Param("mes") int mes);

    // Modificacion con @Modifying
    @Modifying
    @Query("UPDATE Producto p SET p.activo = false WHERE p.stock = 0")
    int desactivarSinStock();

    // Proyecciones
    @Query("SELECT p.categoria as categoria, COUNT(p) as total, AVG(p.precio) as precioPromedio " +
           "FROM Producto p GROUP BY p.categoria")
    List<EstadisticaCategoria> obtenerEstadisticas();
}

// Proyeccion como interfaz
public interface EstadisticaCategoria {
    Categoria getCategoria();
    Long getTotal();
    Double getPrecioPromedio();
}
```

### Repository Personalizado

```java
// Interfaz personalizada para queries complejas
public interface ProductoRepositoryCustom {
    Page<Producto> buscarConFiltros(ProductoFiltro filtro, Pageable pageable);
}

// Record de filtros
public record ProductoFiltro(
    String nombre,
    Categoria categoria,
    BigDecimal precioMin,
    BigDecimal precioMax,
    Boolean activo
) {}

// Implementacion con Criteria API
public class ProductoRepositoryCustomImpl implements ProductoRepositoryCustom {

    @PersistenceContext
    private EntityManager em;

    @Override
    public Page<Producto> buscarConFiltros(ProductoFiltro filtro, Pageable pageable) {
        CriteriaBuilder cb = em.getCriteriaBuilder();
        CriteriaQuery<Producto> query = cb.createQuery(Producto.class);
        Root<Producto> root = query.from(Producto.class);

        List<Predicate> predicates = new ArrayList<>();

        if (filtro.nombre() != null && !filtro.nombre().isBlank()) {
            predicates.add(cb.like(cb.lower(root.get("nombre")),
                "%" + filtro.nombre().toLowerCase() + "%"));
        }
        if (filtro.categoria() != null) {
            predicates.add(cb.equal(root.get("categoria"), filtro.categoria()));
        }
        if (filtro.precioMin() != null) {
            predicates.add(cb.greaterThanOrEqualTo(root.get("precio"), filtro.precioMin()));
        }
        if (filtro.precioMax() != null) {
            predicates.add(cb.lessThanOrEqualTo(root.get("precio"), filtro.precioMax()));
        }
        if (filtro.activo() != null) {
            predicates.add(cb.equal(root.get("activo"), filtro.activo()));
        }

        query.where(predicates.toArray(new Predicate[0]));

        // Ordenamiento
        if (pageable.getSort().isSorted()) {
            List<Order> orders = pageable.getSort().stream()
                .map(order -> order.isAscending()
                    ? cb.asc(root.get(order.getProperty()))
                    : cb.desc(root.get(order.getProperty())))
                .toList();
            query.orderBy(orders);
        }

        // Ejecucion con paginacion
        TypedQuery<Producto> typedQuery = em.createQuery(query);
        typedQuery.setFirstResult((int) pageable.getOffset());
        typedQuery.setMaxResults(pageable.getPageSize());

        List<Producto> resultados = typedQuery.getResultList();

        // Count query para el total
        CriteriaQuery<Long> countQuery = cb.createQuery(Long.class);
        Root<Producto> countRoot = countQuery.from(Producto.class);
        countQuery.select(cb.count(countRoot));
        countQuery.where(predicates.toArray(new Predicate[0]));
        Long total = em.createQuery(countQuery).getSingleResult();

        return new PageImpl<>(resultados, pageable, total);
    }
}

// El repository principal extiende ambas interfaces
public interface ProductoRepository extends
    JpaRepository<Producto, Long>,
    ProductoRepositoryCustom {
    // Metodos de Spring Data + metodos personalizados
}
```

---

## DTO (Data Transfer Object)

### Proposito

Objeto que transporta datos entre procesos o capas. Reduce el numero de llamadas remotas agrupando datos. Desacopla la representacion interna de la API externa.

### Implementacion con Records

```java
// === DTOs de Request (entrada) ===
public record CrearProductoRequest(
    @NotBlank(message = "El nombre es obligatorio")
    @Size(max = 200, message = "El nombre no puede tener mas de 200 caracteres")
    String nombre,

    @NotNull(message = "El precio es obligatorio")
    @DecimalMin(value = "0.01", message = "El precio debe ser mayor a 0")
    BigDecimal precio,

    @Min(value = 0, message = "El stock no puede ser negativo")
    int stock,

    @NotNull(message = "La categoria es obligatoria")
    Categoria categoria
) {}

public record ActualizarProductoRequest(
    @Size(max = 200)
    String nombre,

    @DecimalMin(value = "0.01")
    BigDecimal precio,

    @Min(0)
    Integer stock,

    Categoria categoria
) {}

// === DTOs de Response (salida) ===
public record ProductoResponse(
    Long id,
    String nombre,
    BigDecimal precio,
    int stock,
    String categoria,
    boolean disponible,
    String fechaCreacion
) {
    // Factory method desde entidad
    public static ProductoResponse fromEntity(Producto producto) {
        return new ProductoResponse(
            producto.getId(),
            producto.getNombre(),
            producto.getPrecio(),
            producto.getStock(),
            producto.getCategoria().name(),
            producto.getStock() > 0 && producto.isActivo(),
            producto.getFechaCreacion().format(DateTimeFormatter.ISO_LOCAL_DATE_TIME)
        );
    }
}

public record ProductoResumenResponse(
    Long id,
    String nombre,
    BigDecimal precio,
    boolean disponible
) {
    public static ProductoResumenResponse fromEntity(Producto producto) {
        return new ProductoResumenResponse(
            producto.getId(),
            producto.getNombre(),
            producto.getPrecio(),
            producto.getStock() > 0
        );
    }
}

// DTO paginado
public record PageResponse<T>(
    List<T> contenido,
    int pagina,
    int tamanoPagina,
    long totalElementos,
    int totalPaginas,
    boolean primera,
    boolean ultima
) {
    public static <T> PageResponse<T> from(Page<T> page) {
        return new PageResponse<>(
            page.getContent(),
            page.getNumber(),
            page.getSize(),
            page.getTotalElements(),
            page.getTotalPages(),
            page.isFirst(),
            page.isLast()
        );
    }
}
```

### Mapper con MapStruct

```java
// MapStruct genera la implementacion automaticamente en tiempo de compilacion
@Mapper(componentModel = "spring")
public interface ProductoMapper {

    ProductoResponse toResponse(Producto producto);
    List<ProductoResponse> toResponseList(List<Producto> productos);

    @Mapping(target = "id", ignore = true)
    @Mapping(target = "fechaCreacion", expression = "java(java.time.LocalDateTime.now())")
    @Mapping(target = "activo", constant = "true")
    Producto toEntity(CrearProductoRequest request);

    @BeanMapping(nullValuePropertyMappingStrategy = NullValuePropertyMappingStrategy.IGNORE)
    void updateEntity(ActualizarProductoRequest request, @MappingTarget Producto producto);
}
```

### Uso en el Controlador

```java
@RestController
@RequestMapping("/api/productos")
public class ProductoController {

    private final ProductoService service;

    @PostMapping
    public ResponseEntity<ProductoResponse> crear(@Valid @RequestBody CrearProductoRequest request) {
        ProductoResponse response = service.crear(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(response);
    }

    @GetMapping
    public ResponseEntity<PageResponse<ProductoResumenResponse>> listar(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size) {
        Page<ProductoResumenResponse> pagina = service.listar(PageRequest.of(page, size));
        return ResponseEntity.ok(PageResponse.from(pagina));
    }
}
```

---

## Saga

### Proposito

Gestiona transacciones distribuidas entre multiples servicios sin locks distribuidos. Cada servicio ejecuta su transaccion local y publica un evento. Si un paso falla, se ejecutan compensaciones.

### Saga Coreografiada

```mermaid
sequenceDiagram
    participant P as Pedidos
    participant I as Inventario
    participant Pa as Pagos
    participant N as Notificaciones

    P->>P: Crear pedido (PENDIENTE)
    P->>I: Evento: PedidoCreado
    I->>I: Reservar stock
    I->>Pa: Evento: StockReservado
    Pa->>Pa: Procesar pago
    Pa->>P: Evento: PagoCompletado
    P->>P: Confirmar pedido
    P->>N: Evento: PedidoConfirmado
    N->>N: Enviar notificacion

    Note over Pa,I: Si el pago falla:
    Pa->>I: Evento: PagoFallido
    I->>I: Liberar stock (compensacion)
    I->>P: Evento: StockLiberado
    P->>P: Cancelar pedido (compensacion)
```

```java
// Servicio de Pedidos: inicio de la Saga
@Service
@Slf4j
public class PedidoSagaService {

    private final PedidoRepository pedidoRepository;
    private final KafkaTemplate<String, Object> kafka;

    @Transactional
    public Pedido iniciarSaga(CrearPedidoRequest request) {
        // Paso 1: crear pedido en estado PENDIENTE
        Pedido pedido = Pedido.builder()
            .clienteId(request.clienteId())
            .productoId(request.productoId())
            .cantidad(request.cantidad())
            .total(request.total())
            .estado(EstadoPedido.PENDIENTE)
            .build();
        pedido = pedidoRepository.save(pedido);

        // Publicar evento para el siguiente paso
        kafka.send("saga.pedido-creado", String.valueOf(pedido.getId()),
            new PedidoCreadoEvent(pedido.getId(), pedido.getProductoId(),
                pedido.getCantidad(), pedido.getTotal(), pedido.getClienteId()));

        log.info("Saga iniciada: pedido={}", pedido.getId());
        return pedido;
    }

    // Listener: Pago completado -> Confirmar pedido
    @KafkaListener(topics = "saga.pago-completado", groupId = "servicio-pedidos")
    @Transactional
    public void onPagoCompletado(PagoCompletadoEvent event, Acknowledgment ack) {
        log.info("Pago completado para pedido {}", event.pedidoId());
        pedidoRepository.findById(event.pedidoId()).ifPresent(pedido -> {
            pedido.setEstado(EstadoPedido.CONFIRMADO);
            pedido.setPagoId(event.pagoId());
            pedidoRepository.save(pedido);

            kafka.send("saga.pedido-confirmado", String.valueOf(pedido.getId()),
                new PedidoConfirmadoEvent(pedido.getId(), pedido.getClienteId()));
        });
        ack.acknowledge();
    }

    // Listener: Pago fallido -> Compensar pedido
    @KafkaListener(topics = "saga.pago-fallido", groupId = "servicio-pedidos")
    @Transactional
    public void onPagoFallido(PagoFallidoEvent event, Acknowledgment ack) {
        log.warn("Compensando pedido {} por pago fallido", event.pedidoId());
        pedidoRepository.findById(event.pedidoId()).ifPresent(pedido -> {
            pedido.setEstado(EstadoPedido.CANCELADO);
            pedido.setMotivoCancelacion("Pago rechazado: " + event.motivo());
            pedidoRepository.save(pedido);
        });
        ack.acknowledge();
    }

    // Listener: Stock insuficiente -> Compensar pedido
    @KafkaListener(topics = "saga.stock-insuficiente", groupId = "servicio-pedidos")
    @Transactional
    public void onStockInsuficiente(StockInsuficienteEvent event, Acknowledgment ack) {
        log.warn("Compensando pedido {} por stock insuficiente", event.pedidoId());
        pedidoRepository.findById(event.pedidoId()).ifPresent(pedido -> {
            pedido.setEstado(EstadoPedido.CANCELADO);
            pedido.setMotivoCancelacion("Stock insuficiente");
            pedidoRepository.save(pedido);
        });
        ack.acknowledge();
    }
}

// Servicio de Inventario: paso 2 de la Saga
@Service
@Slf4j
public class InventarioSagaService {

    private final InventarioRepository inventarioRepository;
    private final KafkaTemplate<String, Object> kafka;

    @KafkaListener(topics = "saga.pedido-creado", groupId = "servicio-inventario")
    @Transactional
    public void onPedidoCreado(PedidoCreadoEvent event, Acknowledgment ack) {
        log.info("Reservando stock para pedido {}", event.pedidoId());

        var inventario = inventarioRepository.findByProductoId(event.productoId());

        if (inventario.isPresent() && inventario.get().getStock() >= event.cantidad()) {
            // Reservar stock
            Inventario inv = inventario.get();
            inv.setStock(inv.getStock() - event.cantidad());
            inv.setReservado(inv.getReservado() + event.cantidad());
            inventarioRepository.save(inv);

            kafka.send("saga.stock-reservado", String.valueOf(event.pedidoId()),
                new StockReservadoEvent(event.pedidoId(), event.productoId(),
                    event.cantidad(), event.total(), event.clienteId()));
            log.info("Stock reservado para pedido {}", event.pedidoId());
        } else {
            // Compensar: notificar stock insuficiente
            kafka.send("saga.stock-insuficiente", String.valueOf(event.pedidoId()),
                new StockInsuficienteEvent(event.pedidoId(), event.productoId()));
            log.warn("Stock insuficiente para pedido {}", event.pedidoId());
        }
        ack.acknowledge();
    }

    // Compensacion: liberar stock si el pago falla
    @KafkaListener(topics = "saga.pago-fallido", groupId = "servicio-inventario")
    @Transactional
    public void onPagoFallido(PagoFallidoEvent event, Acknowledgment ack) {
        log.info("Liberando stock reservado para pedido {}", event.pedidoId());
        // Logica de compensacion: devolver stock
        ack.acknowledge();
    }
}
```

### Saga Orquestada

```java
// Orquestador central que controla los pasos de la saga
@Service
@Slf4j
public class PedidoSagaOrchestrator {

    private final PedidoRepository pedidoRepository;
    private final InventarioClient inventarioClient;
    private final PagoClient pagoClient;
    private final NotificacionClient notificacionClient;

    public Pedido ejecutarSaga(CrearPedidoRequest request) {
        Pedido pedido = null;
        String reservaId = null;
        String pagoId = null;

        try {
            // Paso 1: Crear pedido
            pedido = crearPedido(request);
            log.info("Paso 1 completado: Pedido creado {}", pedido.getId());

            // Paso 2: Reservar stock
            reservaId = inventarioClient.reservarStock(pedido.getProductoId(), pedido.getCantidad());
            log.info("Paso 2 completado: Stock reservado {}", reservaId);

            // Paso 3: Procesar pago
            pagoId = pagoClient.procesarPago(pedido.getClienteId(), pedido.getTotal());
            log.info("Paso 3 completado: Pago procesado {}", pagoId);

            // Paso 4: Confirmar pedido
            pedido.setEstado(EstadoPedido.CONFIRMADO);
            pedido.setPagoId(pagoId);
            pedidoRepository.save(pedido);

            // Paso 5: Notificar
            notificacionClient.enviarConfirmacion(pedido.getClienteId(), pedido.getId());

            return pedido;

        } catch (Exception e) {
            log.error("Saga fallida, ejecutando compensaciones: {}", e.getMessage());
            compensar(pedido, reservaId, pagoId);
            throw new SagaException("Error en la saga de creacion de pedido", e);
        }
    }

    private void compensar(Pedido pedido, String reservaId, String pagoId) {
        // Compensar en orden inverso
        if (pagoId != null) {
            try {
                pagoClient.reembolsar(pagoId);
                log.info("Compensacion: Pago reembolsado {}", pagoId);
            } catch (Exception e) {
                log.error("Error en compensacion de pago: {}", e.getMessage());
            }
        }

        if (reservaId != null) {
            try {
                inventarioClient.liberarReserva(reservaId);
                log.info("Compensacion: Stock liberado {}", reservaId);
            } catch (Exception e) {
                log.error("Error en compensacion de inventario: {}", e.getMessage());
            }
        }

        if (pedido != null) {
            pedido.setEstado(EstadoPedido.CANCELADO);
            pedido.setMotivoCancelacion("Saga fallida");
            pedidoRepository.save(pedido);
            log.info("Compensacion: Pedido cancelado {}", pedido.getId());
        }
    }
}
```

---

## CQRS

### Proposito

Command Query Responsibility Segregation: separar las operaciones de lectura (queries) de las operaciones de escritura (commands) en modelos diferentes.

### Diagrama

```mermaid
graph TD
    CLIENT[Cliente] --> CMD[Command API]
    CLIENT --> QRY[Query API]

    CMD --> CS[Command Service]
    CS --> WDB[(Write DB - PostgreSQL)]
    CS --> |Eventos| EVT[Event Bus]

    EVT --> PROJ[Projector]
    PROJ --> RDB[(Read DB - Elasticsearch)]

    QRY --> QS[Query Service]
    QS --> RDB

    style CMD fill:#FF5722,color:white
    style QRY fill:#4CAF50,color:white
    style WDB fill:#336791,color:white
    style RDB fill:#F4BD19,color:black
```

### Implementacion

```java
// === COMMANDS (Escritura) ===

// Comando: accion que modifica estado
public sealed interface PedidoCommand {
    record Crear(Long clienteId, Long productoId, int cantidad, BigDecimal precio)
        implements PedidoCommand {}
    record Cancelar(Long pedidoId, String motivo) implements PedidoCommand {}
    record CambiarEstado(Long pedidoId, EstadoPedido nuevoEstado) implements PedidoCommand {}
}

// Command Handler
@Service
@Transactional
public class PedidoCommandHandler {

    private final PedidoRepository pedidoRepository;
    private final ApplicationEventPublisher eventPublisher;

    public PedidoCommandHandler(PedidoRepository pedidoRepository,
                                 ApplicationEventPublisher eventPublisher) {
        this.pedidoRepository = pedidoRepository;
        this.eventPublisher = eventPublisher;
    }

    public Long handle(PedidoCommand.Crear cmd) {
        Pedido pedido = Pedido.builder()
            .clienteId(cmd.clienteId())
            .productoId(cmd.productoId())
            .cantidad(cmd.cantidad())
            .total(cmd.precio().multiply(BigDecimal.valueOf(cmd.cantidad())))
            .estado(EstadoPedido.CREADO)
            .fechaCreacion(LocalDateTime.now())
            .build();

        pedido = pedidoRepository.save(pedido);

        // Publicar evento para actualizar el modelo de lectura
        eventPublisher.publishEvent(new PedidoCreadoEvent(
            pedido.getId(), pedido.getClienteId(), pedido.getTotal()));

        return pedido.getId();
    }

    public void handle(PedidoCommand.Cancelar cmd) {
        Pedido pedido = pedidoRepository.findById(cmd.pedidoId())
            .orElseThrow(() -> new ResourceNotFoundException("Pedido no encontrado"));

        pedido.setEstado(EstadoPedido.CANCELADO);
        pedido.setMotivoCancelacion(cmd.motivo());
        pedidoRepository.save(pedido);

        eventPublisher.publishEvent(new PedidoCanceladoEvent(cmd.pedidoId(), cmd.motivo()));
    }
}

// === QUERIES (Lectura) ===

// Modelo de lectura: optimizado para consultas
@Document(indexName = "pedidos_view")  // Elasticsearch
public class PedidoView {
    @Id
    private String id;
    private Long pedidoId;
    private Long clienteId;
    private String clienteNombre;
    private BigDecimal total;
    private String estado;
    private LocalDateTime fechaCreacion;
    private List<String> productos;

    // Getters y setters...
}

// Query Service: solo lectura
@Service
@Transactional(readOnly = true)
public class PedidoQueryService {

    private final PedidoViewRepository pedidoViewRepository;

    public PedidoQueryService(PedidoViewRepository pedidoViewRepository) {
        this.pedidoViewRepository = pedidoViewRepository;
    }

    public PedidoView buscarPorId(Long pedidoId) {
        return pedidoViewRepository.findByPedidoId(pedidoId)
            .orElseThrow(() -> new ResourceNotFoundException("Pedido no encontrado"));
    }

    public Page<PedidoView> buscarPorCliente(Long clienteId, Pageable pageable) {
        return pedidoViewRepository.findByClienteId(clienteId, pageable);
    }

    public List<PedidoView> buscarPorEstado(String estado) {
        return pedidoViewRepository.findByEstado(estado);
    }

    // Busqueda full-text (aprovecha Elasticsearch)
    public List<PedidoView> buscar(String query) {
        return pedidoViewRepository.findByClienteNombreContainingOrProductosContaining(query, query);
    }
}

// Projector: escucha eventos y actualiza el modelo de lectura
@Component
@Slf4j
public class PedidoProjector {

    private final PedidoViewRepository pedidoViewRepository;
    private final ClienteRepository clienteRepository;

    @EventListener
    public void on(PedidoCreadoEvent event) {
        log.info("Proyectando PedidoCreado: {}", event.pedidoId());

        String clienteNombre = clienteRepository.findById(event.clienteId())
            .map(Cliente::getNombre)
            .orElse("Desconocido");

        PedidoView view = new PedidoView();
        view.setPedidoId(event.pedidoId());
        view.setClienteId(event.clienteId());
        view.setClienteNombre(clienteNombre);
        view.setTotal(event.total());
        view.setEstado("CREADO");
        view.setFechaCreacion(LocalDateTime.now());

        pedidoViewRepository.save(view);
    }

    @EventListener
    public void on(PedidoCanceladoEvent event) {
        log.info("Proyectando PedidoCancelado: {}", event.pedidoId());
        pedidoViewRepository.findByPedidoId(event.pedidoId()).ifPresent(view -> {
            view.setEstado("CANCELADO");
            pedidoViewRepository.save(view);
        });
    }
}

// === Controladores separados ===

@RestController
@RequestMapping("/api/pedidos")
public class PedidoCommandController {

    private final PedidoCommandHandler commandHandler;

    @PostMapping
    public ResponseEntity<Map<String, Long>> crear(@RequestBody PedidoCommand.Crear cmd) {
        Long id = commandHandler.handle(cmd);
        return ResponseEntity.status(HttpStatus.CREATED).body(Map.of("id", id));
    }

    @PostMapping("/{id}/cancelar")
    public ResponseEntity<Void> cancelar(@PathVariable Long id, @RequestBody CancelarRequest req) {
        commandHandler.handle(new PedidoCommand.Cancelar(id, req.motivo()));
        return ResponseEntity.ok().build();
    }
}

@RestController
@RequestMapping("/api/pedidos")
public class PedidoQueryController {

    private final PedidoQueryService queryService;

    @GetMapping("/{id}")
    public ResponseEntity<PedidoView> obtener(@PathVariable Long id) {
        return ResponseEntity.ok(queryService.buscarPorId(id));
    }

    @GetMapping("/cliente/{clienteId}")
    public ResponseEntity<Page<PedidoView>> porCliente(
            @PathVariable Long clienteId,
            @PageableDefault(size = 20) Pageable pageable) {
        return ResponseEntity.ok(queryService.buscarPorCliente(clienteId, pageable));
    }

    @GetMapping("/buscar")
    public ResponseEntity<List<PedidoView>> buscar(@RequestParam String q) {
        return ResponseEntity.ok(queryService.buscar(q));
    }
}
```

---

## Unit of Work

### Proposito

Mantiene una lista de objetos afectados por una transaccion de negocio y coordina la escritura de cambios y la resolucion de problemas de concurrencia.

En Spring, `@Transactional` implementa Unit of Work automaticamente a traves de JPA/Hibernate.

```java
// JPA EntityManager actua como Unit of Work
// Rastrea todos los cambios y los persiste en un solo flush

@Service
@Transactional  // Unit of Work: Spring abre transaccion al inicio y commit al final
public class TransferenciaService {

    private final CuentaRepository cuentaRepository;

    public void transferir(Long cuentaOrigenId, Long cuentaDestinoId, BigDecimal monto) {
        // JPA rastrea cambios a ambas entidades
        Cuenta origen = cuentaRepository.findById(cuentaOrigenId)
            .orElseThrow(() -> new ResourceNotFoundException("Cuenta origen no encontrada"));

        Cuenta destino = cuentaRepository.findById(cuentaDestinoId)
            .orElseThrow(() -> new ResourceNotFoundException("Cuenta destino no encontrada"));

        if (origen.getSaldo().compareTo(monto) < 0) {
            throw new SaldoInsuficienteException("Saldo insuficiente");
        }

        // Modificar ambas cuentas (dirty checking de JPA)
        origen.debitar(monto);
        destino.acreditar(monto);

        // NO necesitas llamar a save() explicitamente
        // JPA detecta los cambios (dirty checking) y hace flush al final de la transaccion
        // Si hay excepcion, se hace rollback automaticamente (ambas cuentas quedan sin cambios)
    }
}
```

---

## Specification

### Proposito

Encapsula reglas de negocio reutilizables que se pueden combinar con operadores logicos (AND, OR, NOT).

```java
// Spring Data JPA Specifications
public class ProductoSpecifications {

    public static Specification<Producto> conNombre(String nombre) {
        return (root, query, cb) -> {
            if (nombre == null || nombre.isBlank()) return null;
            return cb.like(cb.lower(root.get("nombre")), "%" + nombre.toLowerCase() + "%");
        };
    }

    public static Specification<Producto> conCategoria(Categoria categoria) {
        return (root, query, cb) -> {
            if (categoria == null) return null;
            return cb.equal(root.get("categoria"), categoria);
        };
    }

    public static Specification<Producto> conPrecioEntre(BigDecimal min, BigDecimal max) {
        return (root, query, cb) -> {
            if (min == null && max == null) return null;
            if (min != null && max != null) {
                return cb.between(root.get("precio"), min, max);
            }
            if (min != null) {
                return cb.greaterThanOrEqualTo(root.get("precio"), min);
            }
            return cb.lessThanOrEqualTo(root.get("precio"), max);
        };
    }

    public static Specification<Producto> activos() {
        return (root, query, cb) -> cb.isTrue(root.get("activo"));
    }

    public static Specification<Producto> conStock() {
        return (root, query, cb) -> cb.greaterThan(root.get("stock"), 0);
    }
}

// Repository que soporta Specifications
public interface ProductoRepository extends
    JpaRepository<Producto, Long>,
    JpaSpecificationExecutor<Producto> {  // Habilita Specifications
}

// Uso: combinar specifications
@Service
public class ProductoService {

    private final ProductoRepository repository;

    public Page<Producto> buscar(ProductoFiltro filtro, Pageable pageable) {
        Specification<Producto> spec = Specification.where(ProductoSpecifications.activos())
            .and(ProductoSpecifications.conNombre(filtro.nombre()))
            .and(ProductoSpecifications.conCategoria(filtro.categoria()))
            .and(ProductoSpecifications.conPrecioEntre(filtro.precioMin(), filtro.precioMax()))
            .and(ProductoSpecifications.conStock());

        return repository.findAll(spec, pageable);
    }
}
```

---

## Ejercicios

### Ejercicio 1: CQRS para Catalogo de Productos
1. Crear un modelo de escritura con JPA/PostgreSQL.
2. Crear un modelo de lectura optimizado (puede ser otra tabla o Elasticsearch).
3. Implementar un Projector que sincronice los modelos.
4. Crear controladores separados para commands y queries.

### Ejercicio 2: Saga para E-commerce
1. Implementar una saga coreografiada con 4 servicios: Pedidos, Inventario, Pagos, Envios.
2. Cada servicio publica eventos y escucha los de otros.
3. Implementar compensaciones para cada paso.
4. Usar Kafka como broker de eventos.

### Ejercicio 3: Specification Avanzado
1. Crear Specifications para una entidad `Empleado` (nombre, departamento, salario, fechaContratacion).
2. Combinar specifications con AND, OR y NOT.
3. Exponer un endpoint con filtros dinamicos desde query params.
4. Agregar ordenamiento y paginacion.
