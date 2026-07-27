# 03 - Clean Code en Java

## Que es Clean Code?

Clean Code es codigo que es facil de leer, entender y modificar. Segun Robert C. Martin,
el codigo limpio parece escrito por alguien a quien le importa. En Java 21, tenemos
herramientas modernas que facilitan escribir codigo mas limpio y expresivo.

## Reglas Fundamentales

```mermaid
graph TD
    A[Nombres Significativos] --> B[Funciones Pequenas]
    B --> C[Comentarios Utiles]
    C --> D[Formateo Consistente]
    D --> E[Manejo de Errores]
    E --> F[Tests Limpios]

    style A fill:#f44336,color:#fff
    style B fill:#FF9800,color:#fff
    style C fill:#4CAF50,color:#fff
    style D fill:#2196F3,color:#fff
    style E fill:#9C27B0,color:#fff
    style F fill:#795548,color:#fff
```

---

## 1. Nombres Significativos

### Reglas para Nombres

| Regla | Malo | Bueno |
|-------|------|-------|
| Revelar intencion | `int d;` | `int diasDesdeCreacion;` |
| Evitar desinformacion | `List cuentasList;` | `List<Cuenta> cuentas;` |
| Nombres pronunciables | `genYMDHMS()` | `generarTimestamp()` |
| Nombres buscables | `e` | `evento` |
| Evitar prefijos | `m_nombre`, `str_email` | `nombre`, `email` |
| Clases = sustantivos | `ManejarPedido` | `Pedido`, `GestorPedidos` |
| Metodos = verbos | `pedido()` | `crearPedido()` |

### Ejemplos en Java 21

```java
// MALO: Nombres crípticos e ilegibles
public class Mgr {
    private List<int[]> tlst;

    public List<int[]> gt() {
        List<int[]> l1 = new ArrayList<>();
        for (int[] x : tlst) {
            if (x[0] == 4) l1.add(x);
        }
        return l1;
    }
}

// BIEN: Nombres que cuentan una historia
public class TableroJuego {
    private List<Celda> celdas;

    public List<Celda> obtenerCeldasMarcadas() {
        return celdas.stream()
            .filter(Celda::estaMarcada)
            .toList();
    }
}

// Record con nombres descriptivos
public record Celda(int fila, int columna, EstadoCelda estado) {
    public boolean estaMarcada() {
        return estado == EstadoCelda.MARCADA;
    }
}
```

---

## 2. Funciones Pequenas

### Reglas para Funciones

- **Deben ser pequenas** - Maximo 20 lineas, idealmente menos de 10
- **Hacer UNA sola cosa** - Si puedes extraer otra funcion con nombre significativo, hazlo
- **Un nivel de abstraccion** - No mezclar niveles alto y bajo
- **Pocos parametros** - Idealmente 0-2, maximo 3

### Ejemplo Incorrecto

```java
// MALO: Funcion de 50+ lineas que hace de todo
public ResponseEntity<?> procesarPedido(PedidoRequest request) {
    // Validar cliente
    if (request.getClienteId() == null) {
        return ResponseEntity.badRequest().body("Cliente requerido");
    }
    Cliente cliente = clienteRepo.findById(request.getClienteId()).orElse(null);
    if (cliente == null) {
        return ResponseEntity.notFound().build();
    }
    if (!cliente.isActivo()) {
        return ResponseEntity.badRequest().body("Cliente inactivo");
    }

    // Validar productos
    List<LineaPedido> lineas = new ArrayList<>();
    for (ProductoRequest pr : request.getProductos()) {
        Producto producto = productoRepo.findById(pr.getId()).orElse(null);
        if (producto == null) {
            return ResponseEntity.badRequest().body("Producto no encontrado: " + pr.getId());
        }
        if (producto.getStock() < pr.getCantidad()) {
            return ResponseEntity.badRequest().body("Stock insuficiente para: " + producto.getNombre());
        }
        lineas.add(new LineaPedido(producto, pr.getCantidad()));
    }

    // Calcular total
    BigDecimal total = BigDecimal.ZERO;
    for (LineaPedido linea : lineas) {
        total = total.add(linea.getProducto().getPrecio()
            .multiply(BigDecimal.valueOf(linea.getCantidad())));
    }

    // Aplicar descuento
    if (cliente.getNivel() == NivelCliente.VIP) {
        total = total.multiply(new BigDecimal("0.90"));
    }

    // Guardar pedido
    Pedido pedido = new Pedido();
    pedido.setCliente(cliente);
    pedido.setLineas(lineas);
    pedido.setTotal(total);
    pedido.setEstado(EstadoPedido.CREADO);
    pedido.setFecha(LocalDateTime.now());
    pedidoRepo.save(pedido);

    // Actualizar stock
    for (LineaPedido linea : lineas) {
        Producto p = linea.getProducto();
        p.setStock(p.getStock() - linea.getCantidad());
        productoRepo.save(p);
    }

    // Enviar notificacion
    String mensaje = "Pedido " + pedido.getId() + " creado por $" + total;
    emailService.enviar(cliente.getEmail(), "Pedido creado", mensaje);

    return ResponseEntity.ok(pedido);
}
```

### Ejemplo Correcto

```java
// BIEN: Funciones pequenas, cada una hace UNA cosa

@RestController
@RequestMapping("/api/v1/pedidos")
public class PedidoController {

    private final PedidoService pedidoService;

    @PostMapping
    public ResponseEntity<PedidoResponse> crear(@Valid @RequestBody CrearPedidoRequest request) {
        // El controller solo delega
        PedidoResponse response = pedidoService.crearPedido(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(response);
    }
}

@Service
public class PedidoService {

    private final ClienteService clienteService;
    private final ProductoService productoService;
    private final PedidoRepository pedidoRepository;
    private final NotificacionService notificacionService;

    // Funcion principal: orquesta el flujo a ALTO NIVEL
    @Transactional
    public PedidoResponse crearPedido(CrearPedidoRequest request) {
        Cliente cliente = clienteService.obtenerClienteActivo(request.clienteId());
        List<LineaPedido> lineas = productoService.prepararLineas(request.productos());
        BigDecimal total = calcularTotalConDescuento(lineas, cliente);

        Pedido pedido = guardarPedido(cliente, lineas, total);
        productoService.actualizarStock(lineas);
        notificacionService.notificarPedidoCreado(pedido);

        return PedidoMapper.toResponse(pedido);
    }

    // Funciones de apoyo: cada una hace UNA cosa
    private BigDecimal calcularTotalConDescuento(List<LineaPedido> lineas, Cliente cliente) {
        BigDecimal subtotal = calcularSubtotal(lineas);
        BigDecimal descuento = calcularDescuento(subtotal, cliente.getNivel());
        return subtotal.subtract(descuento);
    }

    private BigDecimal calcularSubtotal(List<LineaPedido> lineas) {
        return lineas.stream()
            .map(LineaPedido::subtotal)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    private BigDecimal calcularDescuento(BigDecimal subtotal, NivelCliente nivel) {
        BigDecimal porcentaje = nivel.getPorcentajeDescuento();
        return subtotal.multiply(porcentaje);
    }

    private Pedido guardarPedido(Cliente cliente, List<LineaPedido> lineas, BigDecimal total) {
        Pedido pedido = Pedido.crear(cliente, lineas, total);
        return pedidoRepository.save(pedido);
    }
}
```

---

## 3. Comentarios

### Comentarios Buenos vs Malos

```java
// ==========================================
// COMENTARIOS MALOS (eliminar)
// ==========================================

// Obtiene el nombre     <-- Obvio, redundante
public String getNombre() { return nombre; }

// Incrementa i en 1    <-- Dice lo que el codigo ya dice
i++;

// Creado por Juan, 15/03/2024    <-- Usar Git para esto
// Modificado por Maria, 20/03/2024

// TODO: arreglar esto    <-- Sin contexto, inutil
// FIXME: no funciona bien  <-- Que no funciona?

/*
 * Este metodo fue creado porque el anterior no funcionaba
 * bien con los casos especiales del cliente Acme Corp
 * que tiene un contrato especial desde 2019...
 * (historia de vida del metodo)
 */

// ==========================================
// COMENTARIOS BUENOS (mantener)
// ==========================================

// Regex para RFC mexicano (13 caracteres alfanumericos con formato especifico)
private static final Pattern RFC_PATTERN =
    Pattern.compile("^[A-Z&]{3,4}\\d{6}[A-Z0-9]{3}$");

// Workaround para bug en Hibernate 6.x con @Formula y subqueries
// Ver: https://hibernate.atlassian.net/browse/HHH-12345
@Column(name = "total_calculado")
private BigDecimal totalCalculado;

/**
 * Calcula el interes compuesto usando la formula A = P(1 + r/n)^(nt)
 *
 * @param principal    Capital inicial
 * @param tasaAnual    Tasa de interes anual (ej: 0.05 para 5%)
 * @param periodos     Numero de veces que se capitaliza por ano
 * @param anios        Numero de anios
 * @return Monto final con interes compuesto
 */
public BigDecimal calcularInteresCompuesto(
        BigDecimal principal, BigDecimal tasaAnual, int periodos, int anios) {
    // A = P * (1 + r/n)^(n*t)
    BigDecimal base = BigDecimal.ONE.add(tasaAnual.divide(BigDecimal.valueOf(periodos), 10, RoundingMode.HALF_UP));
    return principal.multiply(base.pow(periodos * anios));
}
```

---

## 4. Formateo y Estructura

```java
// BIEN: Codigo bien formateado y organizado

public class PedidoService {

    // 1. Constantes
    private static final int MAX_LINEAS_POR_PEDIDO = 50;
    private static final BigDecimal MONTO_MINIMO = new BigDecimal("1000");

    // 2. Dependencias (final, inyectadas por constructor)
    private final PedidoRepository pedidoRepository;
    private final ClienteService clienteService;
    private final EventPublisher eventPublisher;

    // 3. Constructor
    public PedidoService(PedidoRepository pedidoRepository,
                          ClienteService clienteService,
                          EventPublisher eventPublisher) {
        this.pedidoRepository = pedidoRepository;
        this.clienteService = clienteService;
        this.eventPublisher = eventPublisher;
    }

    // 4. Metodos publicos (API de la clase)
    public Pedido crear(CrearPedidoCommand command) {
        validarCommand(command);
        Pedido pedido = construirPedido(command);
        Pedido guardado = pedidoRepository.save(pedido);
        eventPublisher.publish(new PedidoCreadoEvent(guardado));
        return guardado;
    }

    public Pedido actualizar(Long id, ActualizarPedidoCommand command) {
        Pedido existente = buscarOFallar(id);
        existente.actualizar(command);
        return pedidoRepository.save(existente);
    }

    // 5. Metodos privados (detalles de implementacion)
    private void validarCommand(CrearPedidoCommand command) {
        if (command.lineas().size() > MAX_LINEAS_POR_PEDIDO) {
            throw new LimiteExcedidoException("Maximo " + MAX_LINEAS_POR_PEDIDO + " lineas");
        }
    }

    private Pedido buscarOFallar(Long id) {
        return pedidoRepository.findById(id)
            .orElseThrow(() -> new PedidoNoEncontradoException(id));
    }

    private Pedido construirPedido(CrearPedidoCommand command) {
        Cliente cliente = clienteService.obtenerActivo(command.clienteId());
        return Pedido.crear(cliente, command.lineas());
    }
}
```

---

## 5. Manejo de Errores

```java
// BIEN: Manejo de errores limpio con excepciones de dominio

// Jerarquia de excepciones del dominio
public sealed class DomainException extends RuntimeException permits
        ResourceNotFoundException, BusinessRuleException, ValidationException {

    private final String codigo;

    public DomainException(String codigo, String mensaje) {
        super(mensaje);
        this.codigo = codigo;
    }

    public String getCodigo() { return codigo; }
}

public final class ResourceNotFoundException extends DomainException {
    public ResourceNotFoundException(String recurso, Object id) {
        super("NOT_FOUND", recurso + " no encontrado con id: " + id);
    }
}

public final class BusinessRuleException extends DomainException {
    public BusinessRuleException(String mensaje) {
        super("BUSINESS_RULE", mensaje);
    }
}

// Manejo global con @ControllerAdvice
@RestControllerAdvice
public class GlobalExceptionHandler {

    // Estructura consistente para todas las respuestas de error
    record ErrorResponse(
        String codigo,
        String mensaje,
        LocalDateTime timestamp,
        String path
    ) {}

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(
            ResourceNotFoundException ex, HttpServletRequest request) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(new ErrorResponse(
                ex.getCodigo(),
                ex.getMessage(),
                LocalDateTime.now(),
                request.getRequestURI()
            ));
    }

    @ExceptionHandler(BusinessRuleException.class)
    public ResponseEntity<ErrorResponse> handleBusinessRule(
            BusinessRuleException ex, HttpServletRequest request) {
        return ResponseEntity.status(HttpStatus.UNPROCESSABLE_ENTITY)
            .body(new ErrorResponse(
                ex.getCodigo(),
                ex.getMessage(),
                LocalDateTime.now(),
                request.getRequestURI()
            ));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(
            MethodArgumentNotValidException ex, HttpServletRequest request) {
        String mensaje = ex.getBindingResult().getFieldErrors().stream()
            .map(e -> e.getField() + ": " + e.getDefaultMessage())
            .collect(Collectors.joining(", "));

        return ResponseEntity.badRequest()
            .body(new ErrorResponse("VALIDATION", mensaje, LocalDateTime.now(),
                                     request.getRequestURI()));
    }
}
```

---

## 6. Uso de Features Modernos de Java 21

```java
// Usar Records en lugar de clases con getters/setters/equals/hashCode
// ANTES (Java 8)
public class ProductoDTO {
    private final Long id;
    private final String nombre;
    private final BigDecimal precio;

    public ProductoDTO(Long id, String nombre, BigDecimal precio) { /* ... */ }
    public Long getId() { return id; }
    public String getNombre() { return nombre; }
    public BigDecimal getPrecio() { return precio; }
    @Override public boolean equals(Object o) { /* 15 lineas */ }
    @Override public int hashCode() { /* ... */ }
    @Override public String toString() { /* ... */ }
}

// AHORA (Java 21) - Una linea
public record ProductoDTO(Long id, String nombre, BigDecimal precio) {}

// Pattern matching con switch (Java 21)
public String describir(Object obj) {
    return switch (obj) {
        case Integer i when i > 0 -> "Numero positivo: " + i;
        case Integer i -> "Numero: " + i;
        case String s when s.isBlank() -> "Texto vacio";
        case String s -> "Texto: " + s;
        case List<?> l when l.isEmpty() -> "Lista vacia";
        case List<?> l -> "Lista con " + l.size() + " elementos";
        case null -> "Nulo";
        default -> "Tipo desconocido: " + obj.getClass().getSimpleName();
    };
}

// Text blocks para SQL, JSON, HTML
String query = """
    SELECT p.nombre, p.precio, c.nombre AS categoria
    FROM productos p
    JOIN categorias c ON p.categoria_id = c.id
    WHERE p.precio BETWEEN :min AND :max
    ORDER BY p.precio DESC
    """;

// Sealed classes para jerarquias cerradas
public sealed interface Resultado<T> permits Exito, Error {
    record Exito<T>(T valor) implements Resultado<T> {}
    record Error<T>(String mensaje, String codigo) implements Resultado<T> {}
}
```

## Checklist de Codigo Limpio

- [ ] Los nombres revelan la intencion
- [ ] Las funciones hacen UNA sola cosa
- [ ] Las funciones tienen maximo 3 parametros
- [ ] No hay comentarios redundantes
- [ ] El manejo de errores es consistente
- [ ] No hay codigo muerto ni comentado
- [ ] Se usan features modernos de Java
- [ ] El formateo es consistente
- [ ] No hay numeros magicos (usar constantes)
- [ ] Los tests son legibles y descriptivos

## Errores Comunes

1. **Nombres de un solo caracter** excepto en lambdas triviales o loops
2. **Funciones de mas de 30 lineas** - siempre se pueden dividir
3. **Codigo comentado** - eliminarlo, Git lo guarda
4. **Atrapar Exception generica** - ser especifico
5. **Retornar null** - usar Optional

## Ejercicios

1. Refactorizar un metodo de 50+ lineas en funciones pequenas
2. Renombrar variables y metodos en un proyecto para mejorar legibilidad
3. Reemplazar comentarios por codigo auto-documentado
4. Migrar una clase antigua a Records y Pattern Matching de Java 21

## Links

- [Clean Code - Robert C. Martin](https://www.oreilly.com/library/view/clean-code-a/9780136083238/)
- [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)
- [Java 21 Features](https://openjdk.org/projects/jdk/21/)
