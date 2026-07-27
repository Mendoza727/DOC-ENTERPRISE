# Patrones Estructurales

## Tabla de Contenidos

- [Adapter](#adapter)
- [Decorator](#decorator)
- [Facade](#facade)
- [Proxy](#proxy)
- [Composite](#composite)
- [Bridge](#bridge)
- [Ejercicios](#ejercicios)

---

## Adapter

### Proposito

Convierte la interfaz de una clase en otra interfaz que el cliente espera. Permite que clases con interfaces incompatibles trabajen juntas.

### Diagrama

```mermaid
classDiagram
    class ProcesadorPago {
        <<interface>>
        +procesar(Pago pago) ResultadoPago
    }
    class StripeAdapter {
        -stripeClient: StripeClient
        +procesar(Pago pago) ResultadoPago
    }
    class PayPalAdapter {
        -payPalApi: PayPalApi
        +procesar(Pago pago) ResultadoPago
    }
    class StripeClient {
        +createCharge(amount, currency, token) StripeCharge
    }
    class PayPalApi {
        +executePayment(payerId, total) PayPalResult
    }

    ProcesadorPago <|.. StripeAdapter
    ProcesadorPago <|.. PayPalAdapter
    StripeAdapter --> StripeClient : adapta
    PayPalAdapter --> PayPalApi : adapta
```

### Implementacion

```java
// === Nuestro modelo de dominio ===
public record Pago(
    String id,
    BigDecimal monto,
    String moneda,
    String token,
    String descripcion
) {}

public record ResultadoPago(
    String transaccionId,
    boolean exitoso,
    String mensaje
) {}

// Interfaz que nuestro sistema espera
public interface ProcesadorPago {
    ResultadoPago procesar(Pago pago);
    boolean soportaMoneda(String moneda);
}

// === Libreria externa de Stripe (no podemos modificar) ===
public class StripeClient {
    public StripeCharge createCharge(long amountInCents, String currency, String token) {
        // API de Stripe: usa centavos, no decimales
        System.out.println("Stripe: Cobrando " + amountInCents + " " + currency);
        return new StripeCharge("ch_" + UUID.randomUUID(), "succeeded");
    }
}

public record StripeCharge(String id, String status) {}

// === Libreria externa de PayPal (interfaz diferente) ===
public class PayPalApi {
    public PayPalResult executePayment(String payerId, double total, String currencyCode) {
        System.out.println("PayPal: Cobrando " + total + " " + currencyCode);
        return new PayPalResult("PAY-" + UUID.randomUUID(), true);
    }
}

public record PayPalResult(String paymentId, boolean approved) {}

// === ADAPTERS: conectan las librerias externas con nuestra interfaz ===

@Service
public class StripeAdapter implements ProcesadorPago {

    private final StripeClient stripeClient;

    public StripeAdapter() {
        this.stripeClient = new StripeClient();
    }

    @Override
    public ResultadoPago procesar(Pago pago) {
        // Adaptar: BigDecimal a centavos (Stripe usa long en centavos)
        long centavos = pago.monto().multiply(BigDecimal.valueOf(100)).longValue();

        // Llamar a la API de Stripe con su formato
        StripeCharge charge = stripeClient.createCharge(
            centavos,
            pago.moneda().toUpperCase(),
            pago.token()
        );

        // Adaptar la respuesta de Stripe a nuestro formato
        boolean exitoso = "succeeded".equals(charge.status());
        return new ResultadoPago(
            charge.id(),
            exitoso,
            exitoso ? "Pago procesado con Stripe" : "Pago rechazado por Stripe"
        );
    }

    @Override
    public boolean soportaMoneda(String moneda) {
        return List.of("USD", "EUR", "GBP").contains(moneda.toUpperCase());
    }
}

@Service
public class PayPalAdapter implements ProcesadorPago {

    private final PayPalApi payPalApi;

    public PayPalAdapter() {
        this.payPalApi = new PayPalApi();
    }

    @Override
    public ResultadoPago procesar(Pago pago) {
        // Adaptar: BigDecimal a double (PayPal usa double)
        double total = pago.monto().doubleValue();

        // Llamar a PayPal con su formato
        PayPalResult result = payPalApi.executePayment(
            pago.token(),  // PayPal llama "payerId" a lo que nosotros llamamos "token"
            total,
            pago.moneda()
        );

        // Adaptar respuesta
        return new ResultadoPago(
            result.paymentId(),
            result.approved(),
            result.approved() ? "Pago procesado con PayPal" : "Pago rechazado por PayPal"
        );
    }

    @Override
    public boolean soportaMoneda(String moneda) {
        return true;  // PayPal soporta muchas monedas
    }
}

// === Uso en el servicio ===
@Service
public class PagoService {

    private final Map<String, ProcesadorPago> procesadores;

    // Spring inyecta todos los ProcesadorPago
    public PagoService(List<ProcesadorPago> procesadoresList) {
        this.procesadores = procesadoresList.stream()
            .collect(Collectors.toMap(
                p -> p.getClass().getSimpleName().replace("Adapter", "").toLowerCase(),
                Function.identity()
            ));
    }

    public ResultadoPago procesarPago(String proveedor, Pago pago) {
        ProcesadorPago procesador = procesadores.get(proveedor.toLowerCase());
        if (procesador == null) {
            throw new IllegalArgumentException("Proveedor no soportado: " + proveedor);
        }
        return procesador.procesar(pago);
    }
}
```

### Adapter en la JDK

```java
// Arrays.asList() adapta un array a la interfaz List
String[] array = {"a", "b", "c"};
List<String> lista = Arrays.asList(array);  // Adapter

// InputStreamReader adapta InputStream (bytes) a Reader (chars)
Reader reader = new InputStreamReader(System.in, StandardCharsets.UTF_8);

// Collections.enumeration() adapta Collection a Enumeration
Enumeration<String> e = Collections.enumeration(lista);
```

---

## Decorator

### Proposito

Agrega responsabilidades adicionales a un objeto de forma dinamica. Alternativa flexible a la herencia para extender funcionalidad.

### Diagrama

```mermaid
classDiagram
    class Notificador {
        <<interface>>
        +enviar(String mensaje)
    }
    class NotificadorBasico {
        +enviar(String mensaje)
    }
    class NotificadorDecorador {
        <<abstract>>
        #wrapped: Notificador
        +enviar(String mensaje)
    }
    class LoggingDecorator {
        +enviar(String mensaje)
    }
    class EncriptacionDecorator {
        +enviar(String mensaje)
    }
    class RateLimitDecorator {
        +enviar(String mensaje)
    }

    Notificador <|.. NotificadorBasico
    Notificador <|.. NotificadorDecorador
    NotificadorDecorador <|-- LoggingDecorator
    NotificadorDecorador <|-- EncriptacionDecorator
    NotificadorDecorador <|-- RateLimitDecorator
    NotificadorDecorador o-- Notificador : wraps
```

### Implementacion

```java
// Interfaz base
public interface Notificador {
    void enviar(String destinatario, String mensaje);
}

// Implementacion base
public class NotificadorEmail implements Notificador {
    @Override
    public void enviar(String destinatario, String mensaje) {
        System.out.printf("[EMAIL] Para: %s -> %s%n", destinatario, mensaje);
    }
}

// Clase base para decoradores
public abstract class NotificadorDecorator implements Notificador {
    protected final Notificador wrapped;

    protected NotificadorDecorator(Notificador wrapped) {
        this.wrapped = Objects.requireNonNull(wrapped);
    }
}

// Decorador: Logging
public class LoggingDecorator extends NotificadorDecorator {
    private static final Logger log = LoggerFactory.getLogger(LoggingDecorator.class);

    public LoggingDecorator(Notificador wrapped) {
        super(wrapped);
    }

    @Override
    public void enviar(String destinatario, String mensaje) {
        log.info("Enviando notificacion a {} ({} chars)", destinatario, mensaje.length());
        long inicio = System.currentTimeMillis();

        wrapped.enviar(destinatario, mensaje);

        long duracion = System.currentTimeMillis() - inicio;
        log.info("Notificacion enviada en {} ms", duracion);
    }
}

// Decorador: Encriptacion
public class EncriptacionDecorator extends NotificadorDecorator {

    public EncriptacionDecorator(Notificador wrapped) {
        super(wrapped);
    }

    @Override
    public void enviar(String destinatario, String mensaje) {
        String mensajeEncriptado = encriptar(mensaje);
        wrapped.enviar(destinatario, mensajeEncriptado);
    }

    private String encriptar(String texto) {
        // Encriptacion simplificada (en produccion usar AES/RSA)
        return Base64.getEncoder().encodeToString(texto.getBytes());
    }
}

// Decorador: Rate Limiting
public class RateLimitDecorator extends NotificadorDecorator {
    private final Semaphore semaphore;

    public RateLimitDecorator(Notificador wrapped, int maxConcurrentes) {
        super(wrapped);
        this.semaphore = new Semaphore(maxConcurrentes);
    }

    @Override
    public void enviar(String destinatario, String mensaje) {
        try {
            if (!semaphore.tryAcquire(5, TimeUnit.SECONDS)) {
                throw new RuntimeException("Rate limit excedido");
            }
            wrapped.enviar(destinatario, mensaje);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new RuntimeException("Interrumpido", e);
        } finally {
            semaphore.release();
        }
    }
}

// Decorador: Retry
public class RetryDecorator extends NotificadorDecorator {
    private final int maxIntentos;

    public RetryDecorator(Notificador wrapped, int maxIntentos) {
        super(wrapped);
        this.maxIntentos = maxIntentos;
    }

    @Override
    public void enviar(String destinatario, String mensaje) {
        int intento = 0;
        while (true) {
            try {
                intento++;
                wrapped.enviar(destinatario, mensaje);
                return;  // Exito, salir
            } catch (Exception e) {
                if (intento >= maxIntentos) {
                    throw new RuntimeException("Fallo despues de " + maxIntentos + " intentos", e);
                }
                System.out.printf("Intento %d/%d fallido. Reintentando...%n", intento, maxIntentos);
            }
        }
    }
}

// === USO: Composicion de decoradores ===
public class Main {
    public static void main(String[] args) {
        // Crear notificador con multiples capas de funcionalidad
        Notificador notificador = new RetryDecorator(
            new LoggingDecorator(
                new EncriptacionDecorator(
                    new RateLimitDecorator(
                        new NotificadorEmail(),  // Base
                        10                       // Max 10 concurrentes
                    )
                )
            ),
            3  // Max 3 reintentos
        );

        notificador.enviar("usuario@example.com", "Hola Mundo");
        // Flujo: Retry -> Logging -> Encriptacion -> RateLimit -> Email
    }
}
```

### Decorator en la JDK

```java
// InputStream decorators (el ejemplo clasico)
InputStream is = new BufferedInputStream(          // Decorator: buffering
    new GZIPInputStream(                           // Decorator: descompresion
        new FileInputStream("archivo.gz")          // Base
    )
);

// Reader decorators
Reader reader = new BufferedReader(                // Decorator: buffering
    new InputStreamReader(                         // Adapter + Decorator
        new FileInputStream("archivo.txt"),
        StandardCharsets.UTF_8
    )
);

// Collections decorators
List<String> lista = new ArrayList<>();
List<String> sincronizada = Collections.synchronizedList(lista);    // Decorator
List<String> noModificable = Collections.unmodifiableList(lista);   // Decorator
```

---

## Facade

### Proposito

Proporciona una interfaz simplificada a un conjunto de interfaces en un subsistema. Define un punto de entrada de alto nivel que facilita el uso del subsistema.

### Implementacion

```java
// Subsistema complejo de procesamiento de pedidos
// Cada clase tiene su propia logica e interfaz

public class InventarioService {
    public boolean verificarDisponibilidad(String productoId, int cantidad) {
        System.out.println("Verificando stock de " + productoId);
        return true;
    }

    public void reservar(String productoId, int cantidad) {
        System.out.println("Reservando " + cantidad + " unidades de " + productoId);
    }

    public void liberarReserva(String productoId, int cantidad) {
        System.out.println("Liberando reserva de " + productoId);
    }
}

public class PagoService {
    public String procesarPago(String clienteId, BigDecimal monto) {
        System.out.println("Procesando pago de " + monto + " para cliente " + clienteId);
        return "PAY-" + UUID.randomUUID().toString().substring(0, 8);
    }

    public void reembolsar(String pagoId) {
        System.out.println("Reembolsando pago " + pagoId);
    }
}

public class EnvioService {
    public String crearEnvio(String direccion, double peso) {
        System.out.println("Creando envio a " + direccion + " (" + peso + " kg)");
        return "SHIP-" + UUID.randomUUID().toString().substring(0, 8);
    }

    public String obtenerEstado(String envioId) {
        return "EN_TRANSITO";
    }
}

public class NotificacionService {
    public void enviarConfirmacion(String email, String pedidoId) {
        System.out.println("Enviando confirmacion de " + pedidoId + " a " + email);
    }

    public void enviarTracking(String email, String trackingId) {
        System.out.println("Enviando tracking " + trackingId + " a " + email);
    }
}

public class FacturacionService {
    public String generarFactura(String pedidoId, BigDecimal monto) {
        System.out.println("Generando factura para pedido " + pedidoId);
        return "FAC-" + UUID.randomUUID().toString().substring(0, 8);
    }
}

// === FACADE: Simplifica la interaccion con todo el subsistema ===
@Service
public class PedidoFacade {

    private final InventarioService inventario;
    private final PagoService pagos;
    private final EnvioService envios;
    private final NotificacionService notificaciones;
    private final FacturacionService facturacion;

    public PedidoFacade(InventarioService inventario,
                        PagoService pagos,
                        EnvioService envios,
                        NotificacionService notificaciones,
                        FacturacionService facturacion) {
        this.inventario = inventario;
        this.pagos = pagos;
        this.envios = envios;
        this.notificaciones = notificaciones;
        this.facturacion = facturacion;
    }

    // Una sola llamada reemplaza la orquestacion compleja
    public ResultadoPedido crearPedido(SolicitudPedido solicitud) {
        // 1. Verificar inventario
        if (!inventario.verificarDisponibilidad(solicitud.productoId(), solicitud.cantidad())) {
            return ResultadoPedido.error("Producto sin stock");
        }

        // 2. Reservar stock
        inventario.reservar(solicitud.productoId(), solicitud.cantidad());

        try {
            // 3. Procesar pago
            String pagoId = pagos.procesarPago(solicitud.clienteId(), solicitud.monto());

            // 4. Crear envio
            String envioId = envios.crearEnvio(solicitud.direccion(), solicitud.peso());

            // 5. Generar factura
            String facturaId = facturacion.generarFactura(solicitud.pedidoId(), solicitud.monto());

            // 6. Notificar al cliente
            notificaciones.enviarConfirmacion(solicitud.email(), solicitud.pedidoId());
            notificaciones.enviarTracking(solicitud.email(), envioId);

            return ResultadoPedido.exitoso(solicitud.pedidoId(), pagoId, envioId, facturaId);

        } catch (Exception e) {
            // Compensar: liberar reserva si algo falla
            inventario.liberarReserva(solicitud.productoId(), solicitud.cantidad());
            return ResultadoPedido.error("Error procesando pedido: " + e.getMessage());
        }
    }
}

// El controlador solo interactua con la Facade
@RestController
@RequestMapping("/pedidos")
public class PedidoController {

    private final PedidoFacade pedidoFacade;  // Una sola dependencia

    @PostMapping
    public ResponseEntity<ResultadoPedido> crearPedido(@RequestBody SolicitudPedido solicitud) {
        ResultadoPedido resultado = pedidoFacade.crearPedido(solicitud);
        if (resultado.exitoso()) {
            return ResponseEntity.ok(resultado);
        }
        return ResponseEntity.badRequest().body(resultado);
    }
}
```

### Facade en Java/Spring

```java
// Spring JdbcTemplate es una Facade sobre JDBC
// Sin Facade (JDBC puro):
Connection conn = DriverManager.getConnection(url);
PreparedStatement stmt = conn.prepareStatement("SELECT * FROM users WHERE id = ?");
stmt.setLong(1, userId);
ResultSet rs = stmt.executeQuery();
if (rs.next()) { /* mapear */ }
rs.close();
stmt.close();
conn.close();

// Con Facade (JdbcTemplate):
User user = jdbcTemplate.queryForObject(
    "SELECT * FROM users WHERE id = ?",
    (rs, rowNum) -> new User(rs.getLong("id"), rs.getString("name")),
    userId
);
```

---

## Proxy

### Proposito

Proporciona un sustituto o intermediario de otro objeto para controlar el acceso a el. El proxy tiene la misma interfaz que el objeto real.

### Tipos de Proxy

| Tipo | Proposito | Ejemplo |
|------|-----------|---------|
| **Virtual Proxy** | Lazy loading, carga diferida | Cargar imagen solo cuando se necesita |
| **Protection Proxy** | Control de acceso | Verificar permisos antes de ejecutar |
| **Logging Proxy** | Registrar operaciones | Log de todas las llamadas a metodos |
| **Caching Proxy** | Cache de resultados | Guardar resultados para evitar recalcular |
| **Remote Proxy** | Acceso a objeto remoto | RMI, Feign Clients |

### Implementacion

```java
// Interfaz comun
public interface ServicioClima {
    DatosClima obtenerClima(String ciudad);
}

// Servicio real (costoso: llama a API externa)
public class ServicioClimaReal implements ServicioClima {
    @Override
    public DatosClima obtenerClima(String ciudad) {
        System.out.println("Llamando a API externa del clima para: " + ciudad);
        // Simular llamada costosa
        try { Thread.sleep(2000); } catch (InterruptedException e) { }
        return new DatosClima(ciudad, 22.5, "Soleado", LocalDateTime.now());
    }
}

public record DatosClima(String ciudad, double temperatura, String condicion, LocalDateTime timestamp) {}

// === Caching Proxy ===
public class ServicioClimaCacheProxy implements ServicioClima {
    private final ServicioClima servicio;
    private final Map<String, DatosClima> cache = new ConcurrentHashMap<>();
    private final Duration ttl;

    public ServicioClimaCacheProxy(ServicioClima servicio, Duration ttl) {
        this.servicio = servicio;
        this.ttl = ttl;
    }

    @Override
    public DatosClima obtenerClima(String ciudad) {
        DatosClima cached = cache.get(ciudad.toLowerCase());

        // Verificar si hay cache valido
        if (cached != null && cached.timestamp().plus(ttl).isAfter(LocalDateTime.now())) {
            System.out.println("Cache HIT para: " + ciudad);
            return cached;
        }

        // Cache miss: obtener del servicio real
        System.out.println("Cache MISS para: " + ciudad);
        DatosClima datos = servicio.obtenerClima(ciudad);
        cache.put(ciudad.toLowerCase(), datos);
        return datos;
    }
}

// === Logging Proxy ===
public class ServicioClimaLoggingProxy implements ServicioClima {
    private static final Logger log = LoggerFactory.getLogger(ServicioClimaLoggingProxy.class);
    private final ServicioClima servicio;

    public ServicioClimaLoggingProxy(ServicioClima servicio) {
        this.servicio = servicio;
    }

    @Override
    public DatosClima obtenerClima(String ciudad) {
        log.info("obtenerClima() llamado con ciudad={}", ciudad);
        long inicio = System.currentTimeMillis();

        DatosClima resultado = servicio.obtenerClima(ciudad);

        long duracion = System.currentTimeMillis() - inicio;
        log.info("obtenerClima() retorno en {} ms: {} grados", duracion, resultado.temperatura());

        return resultado;
    }
}

// === Protection Proxy ===
public class ServicioClimaProtectionProxy implements ServicioClima {
    private final ServicioClima servicio;
    private final Set<String> ciudadesPermitidas;

    public ServicioClimaProtectionProxy(ServicioClima servicio, Set<String> ciudadesPermitidas) {
        this.servicio = servicio;
        this.ciudadesPermitidas = ciudadesPermitidas;
    }

    @Override
    public DatosClima obtenerClima(String ciudad) {
        if (!ciudadesPermitidas.contains(ciudad.toLowerCase())) {
            throw new SecurityException("Acceso denegado para la ciudad: " + ciudad);
        }
        return servicio.obtenerClima(ciudad);
    }
}

// === Composicion de Proxies ===
ServicioClima servicio = new ServicioClimaLoggingProxy(
    new ServicioClimaCacheProxy(
        new ServicioClimaReal(),
        Duration.ofMinutes(30)
    )
);
// Flujo: Logging -> Cache -> Real (si hay cache miss)
```

### Proxy Dinamico con Java Reflection

```java
// Proxy dinamico: funciona con cualquier interfaz sin crear clases manualmente
public class LoggingProxyFactory {

    @SuppressWarnings("unchecked")
    public static <T> T crear(T target, Class<T> interfaz) {
        return (T) Proxy.newProxyInstance(
            interfaz.getClassLoader(),
            new Class<?>[]{interfaz},
            (proxy, method, args) -> {
                System.out.printf("[PROXY] Llamando %s(%s)%n",
                    method.getName(),
                    args != null ? Arrays.toString(args) : "");

                long inicio = System.nanoTime();
                Object resultado = method.invoke(target, args);
                long duracion = (System.nanoTime() - inicio) / 1_000_000;

                System.out.printf("[PROXY] %s retorno en %d ms: %s%n",
                    method.getName(), duracion, resultado);

                return resultado;
            }
        );
    }
}

// Uso
ServicioClima servicio = LoggingProxyFactory.crear(new ServicioClimaReal(), ServicioClima.class);
servicio.obtenerClima("Madrid");
```

### Proxy en Spring (AOP)

```java
// Spring usa proxies dinamicos (JDK o CGLIB) para:
// - @Transactional
// - @Cacheable
// - @Async
// - @Secured
// - Cualquier aspecto AOP

@Service
public class ProductoService {

    // Spring crea un proxy que abre/cierra la transaccion automaticamente
    @Transactional
    public Producto crear(Producto producto) {
        return productoRepository.save(producto);
    }

    // Spring crea un proxy que cachea el resultado
    @Cacheable(value = "productos", key = "#id")
    public Producto buscarPorId(Long id) {
        return productoRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Producto no encontrado"));
    }

    // Spring crea un proxy que ejecuta en otro hilo
    @Async
    public CompletableFuture<List<Producto>> buscarAsync(String filtro) {
        return CompletableFuture.completedFuture(productoRepository.findByNombre(filtro));
    }
}
```

---

## Composite

### Proposito

Compone objetos en estructuras de arbol para representar jerarquias parte-todo. Permite tratar objetos individuales y composiciones de forma uniforme.

### Implementacion

```java
// Componente base: puede ser un archivo o una carpeta
public sealed interface SistemaArchivos permits Archivo, Carpeta {
    String nombre();
    long tamano();
    void mostrar(String indentacion);
}

// Hoja: un archivo individual
public record Archivo(String nombre, long tamano) implements SistemaArchivos {
    @Override
    public void mostrar(String indentacion) {
        System.out.printf("%s- %s (%d bytes)%n", indentacion, nombre, tamano);
    }
}

// Composite: una carpeta que contiene archivos y/o subcarpetas
public class Carpeta implements SistemaArchivos {
    private final String nombre;
    private final List<SistemaArchivos> hijos = new ArrayList<>();

    public Carpeta(String nombre) {
        this.nombre = nombre;
    }

    public void agregar(SistemaArchivos componente) {
        hijos.add(componente);
    }

    public void eliminar(SistemaArchivos componente) {
        hijos.remove(componente);
    }

    @Override
    public String nombre() { return nombre; }

    @Override
    public long tamano() {
        // El tamano de una carpeta es la suma de todos sus hijos
        return hijos.stream().mapToLong(SistemaArchivos::tamano).sum();
    }

    @Override
    public void mostrar(String indentacion) {
        System.out.printf("%s+ %s/ (%d bytes total)%n", indentacion, nombre, tamano());
        for (SistemaArchivos hijo : hijos) {
            hijo.mostrar(indentacion + "  ");
        }
    }
}

// Uso
Carpeta raiz = new Carpeta("proyecto");

Carpeta src = new Carpeta("src");
src.agregar(new Archivo("Main.java", 1500));
src.agregar(new Archivo("App.java", 800));

Carpeta test = new Carpeta("test");
test.agregar(new Archivo("MainTest.java", 2000));

raiz.agregar(src);
raiz.agregar(test);
raiz.agregar(new Archivo("pom.xml", 3000));

raiz.mostrar("");
// + proyecto/ (7300 bytes total)
//   + src/ (2300 bytes total)
//     - Main.java (1500 bytes)
//     - App.java (800 bytes)
//   + test/ (2000 bytes total)
//     - MainTest.java (2000 bytes)
//   - pom.xml (3000 bytes)
```

### Ejemplo: Menu de Navegacion

```java
// Componente de menu (puede tener submenus)
public class MenuItem {
    private final String titulo;
    private final String url;
    private final List<MenuItem> subItems = new ArrayList<>();
    private final String icono;

    public MenuItem(String titulo, String url, String icono) {
        this.titulo = titulo;
        this.url = url;
        this.icono = icono;
    }

    public MenuItem agregar(MenuItem item) {
        subItems.add(item);
        return this;  // Fluent
    }

    public boolean tieneSubItems() {
        return !subItems.isEmpty();
    }

    // Generar HTML recursivamente
    public String renderHtml() {
        if (!tieneSubItems()) {
            return "<li><a href='%s'><i class='%s'></i> %s</a></li>".formatted(url, icono, titulo);
        }

        StringBuilder html = new StringBuilder();
        html.append("<li class='dropdown'>");
        html.append("<a href='%s'><i class='%s'></i> %s</a>".formatted(url, icono, titulo));
        html.append("<ul class='submenu'>");
        for (MenuItem sub : subItems) {
            html.append(sub.renderHtml());
        }
        html.append("</ul></li>");
        return html.toString();
    }
}
```

---

## Bridge

### Proposito

Desacopla una abstraccion de su implementacion, permitiendo que ambas varien independientemente.

### Implementacion

```java
// Implementacion: diferentes formas de enviar notificaciones
public interface CanalNotificacion {
    void enviar(String destinatario, String titulo, String contenido);
}

public class CanalEmail implements CanalNotificacion {
    @Override
    public void enviar(String destinatario, String titulo, String contenido) {
        System.out.printf("[EMAIL] Para: %s | Asunto: %s | Cuerpo: %s%n",
            destinatario, titulo, contenido);
    }
}

public class CanalSms implements CanalNotificacion {
    @Override
    public void enviar(String destinatario, String titulo, String contenido) {
        // SMS no tiene titulo, se concatena
        System.out.printf("[SMS] Para: %s | Mensaje: %s - %s%n",
            destinatario, titulo, contenido);
    }
}

public class CanalSlack implements CanalNotificacion {
    @Override
    public void enviar(String destinatario, String titulo, String contenido) {
        System.out.printf("[SLACK] Canal: %s | *%s*: %s%n",
            destinatario, titulo, contenido);
    }
}

// Abstraccion: diferentes tipos de notificaciones
public abstract class Notificacion {
    protected final CanalNotificacion canal;  // Bridge: referencia a la implementacion

    protected Notificacion(CanalNotificacion canal) {
        this.canal = canal;
    }

    public abstract void notificar(String destinatario);
}

// Abstracciones refinadas
public class NotificacionUrgente extends Notificacion {
    private final String mensaje;

    public NotificacionUrgente(CanalNotificacion canal, String mensaje) {
        super(canal);
        this.mensaje = mensaje;
    }

    @Override
    public void notificar(String destinatario) {
        canal.enviar(destinatario, "URGENTE", mensaje);
    }
}

public class NotificacionPromocion extends Notificacion {
    private final String producto;
    private final int descuento;

    public NotificacionPromocion(CanalNotificacion canal, String producto, int descuento) {
        super(canal);
        this.producto = producto;
        this.descuento = descuento;
    }

    @Override
    public void notificar(String destinatario) {
        String contenido = "%d%% de descuento en %s. Oferta por tiempo limitado.".formatted(descuento, producto);
        canal.enviar(destinatario, "Promocion Especial", contenido);
    }
}

// Uso: cualquier tipo de notificacion con cualquier canal
Notificacion urgentePorEmail = new NotificacionUrgente(new CanalEmail(), "Servidor caido");
urgentePorEmail.notificar("admin@company.com");

Notificacion promoPorSms = new NotificacionPromocion(new CanalSms(), "iPhone 15", 20);
promoPorSms.notificar("+34612345678");

Notificacion urgentePorSlack = new NotificacionUrgente(new CanalSlack(), "Deploy fallido");
urgentePorSlack.notificar("#incidentes");
```

---

## Ejercicios

### Ejercicio 1: Adapter para APIs de Mapas
1. Crear una interfaz `ServicioGeocodificacion` con metodo `buscarCoordenadas(String direccion)`.
2. Implementar adapters para Google Maps API y OpenStreetMap API (simulados).
3. Ambos retornan un `record Coordenadas(double latitud, double longitud)`.

### Ejercicio 2: Decorator para HTTP Requests
1. Crear una interfaz `HttpClient` con metodo `ejecutar(HttpRequest request)`.
2. Implementar decorators: `LoggingHttpClient`, `RetryHttpClient`, `AuthHttpClient`.
3. Combinar los decorators y verificar que se ejecutan en orden.

### Ejercicio 3: Composite para Permisos
1. Crear una estructura de permisos jerarquica: `Permiso` (simple) y `GrupoPermisos` (compuesto).
2. Un `GrupoPermisos` puede contener permisos simples y otros grupos.
3. Implementar `tienePermiso(String accion)` que busque recursivamente en la jerarquia.
