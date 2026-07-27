# Patrones de Comportamiento

## Tabla de Contenidos

- [Strategy](#strategy)
- [Observer](#observer)
- [Template Method](#template-method)
- [Command](#command)
- [Chain of Responsibility](#chain-of-responsibility)
- [State](#state)
- [Ejercicios](#ejercicios)

---

## Strategy

### Proposito

Define una familia de algoritmos, encapsula cada uno y los hace intercambiables. Permite cambiar el algoritmo independientemente del cliente que lo usa.

### Diagrama

```mermaid
classDiagram
    class EstrategiaDescuento {
        <<interface>>
        +calcular(BigDecimal monto) BigDecimal
    }
    class DescuentoPorcentaje {
        -porcentaje: double
        +calcular(BigDecimal monto) BigDecimal
    }
    class DescuentoFijo {
        -montoDescuento: BigDecimal
        +calcular(BigDecimal monto) BigDecimal
    }
    class DescuentoProgresivo {
        +calcular(BigDecimal monto) BigDecimal
    }
    class CarritoCompras {
        -estrategia: EstrategiaDescuento
        +calcularTotal() BigDecimal
    }

    EstrategiaDescuento <|.. DescuentoPorcentaje
    EstrategiaDescuento <|.. DescuentoFijo
    EstrategiaDescuento <|.. DescuentoProgresivo
    CarritoCompras --> EstrategiaDescuento : usa
```

### Implementacion

```java
// Interfaz funcional: cada estrategia es un algoritmo de descuento
@FunctionalInterface
public interface EstrategiaDescuento {
    BigDecimal calcular(BigDecimal monto);

    // Metodo por defecto para combinar estrategias
    default EstrategiaDescuento yCombinar(EstrategiaDescuento otra) {
        return monto -> otra.calcular(this.calcular(monto));
    }
}

// Estrategias concretas
public class DescuentoPorcentaje implements EstrategiaDescuento {
    private final double porcentaje;

    public DescuentoPorcentaje(double porcentaje) {
        if (porcentaje < 0 || porcentaje > 100) {
            throw new IllegalArgumentException("Porcentaje debe estar entre 0 y 100");
        }
        this.porcentaje = porcentaje;
    }

    @Override
    public BigDecimal calcular(BigDecimal monto) {
        BigDecimal factor = BigDecimal.ONE.subtract(
            BigDecimal.valueOf(porcentaje / 100)
        );
        return monto.multiply(factor).setScale(2, RoundingMode.HALF_UP);
    }
}

public class DescuentoFijo implements EstrategiaDescuento {
    private final BigDecimal montoDescuento;

    public DescuentoFijo(BigDecimal montoDescuento) {
        this.montoDescuento = montoDescuento;
    }

    @Override
    public BigDecimal calcular(BigDecimal monto) {
        BigDecimal resultado = monto.subtract(montoDescuento);
        return resultado.compareTo(BigDecimal.ZERO) > 0 ? resultado : BigDecimal.ZERO;
    }
}

public class DescuentoProgresivo implements EstrategiaDescuento {
    @Override
    public BigDecimal calcular(BigDecimal monto) {
        // Descuento progresivo basado en monto
        double porcentaje;
        if (monto.compareTo(new BigDecimal("1000")) >= 0) {
            porcentaje = 15;
        } else if (monto.compareTo(new BigDecimal("500")) >= 0) {
            porcentaje = 10;
        } else if (monto.compareTo(new BigDecimal("100")) >= 0) {
            porcentaje = 5;
        } else {
            porcentaje = 0;
        }
        return monto.multiply(BigDecimal.ONE.subtract(BigDecimal.valueOf(porcentaje / 100)))
            .setScale(2, RoundingMode.HALF_UP);
    }
}

// Sin descuento (Null Object Pattern)
public class SinDescuento implements EstrategiaDescuento {
    @Override
    public BigDecimal calcular(BigDecimal monto) {
        return monto;
    }
}

// Contexto que usa la estrategia
public class CarritoCompras {
    private final List<ItemCarrito> items = new ArrayList<>();
    private EstrategiaDescuento estrategia;

    public CarritoCompras() {
        this.estrategia = new SinDescuento();  // Por defecto sin descuento
    }

    public void setEstrategiaDescuento(EstrategiaDescuento estrategia) {
        this.estrategia = Objects.requireNonNull(estrategia);
    }

    public void agregarItem(String nombre, BigDecimal precio, int cantidad) {
        items.add(new ItemCarrito(nombre, precio, cantidad));
    }

    public BigDecimal calcularSubtotal() {
        return items.stream()
            .map(item -> item.precio().multiply(BigDecimal.valueOf(item.cantidad())))
            .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    public BigDecimal calcularTotal() {
        BigDecimal subtotal = calcularSubtotal();
        return estrategia.calcular(subtotal);  // Delega al algoritmo seleccionado
    }

    public record ItemCarrito(String nombre, BigDecimal precio, int cantidad) {}
}

// Uso
CarritoCompras carrito = new CarritoCompras();
carrito.agregarItem("Laptop", new BigDecimal("999.99"), 1);
carrito.agregarItem("Mouse", new BigDecimal("29.99"), 2);

System.out.println("Subtotal: " + carrito.calcularSubtotal());  // 1059.97

// Cambiar estrategia en runtime
carrito.setEstrategiaDescuento(new DescuentoPorcentaje(10));
System.out.println("Con 10%: " + carrito.calcularTotal());      // 953.97

carrito.setEstrategiaDescuento(new DescuentoFijo(new BigDecimal("50")));
System.out.println("Con $50: " + carrito.calcularTotal());       // 1009.97

// Combinar estrategias
EstrategiaDescuento combinada = new DescuentoPorcentaje(10)
    .yCombinar(new DescuentoFijo(new BigDecimal("20")));
carrito.setEstrategiaDescuento(combinada);
System.out.println("10% + $20: " + carrito.calcularTotal());     // 933.97
```

### Strategy con Lambdas (Java Moderno)

```java
// Como EstrategiaDescuento es @FunctionalInterface, se pueden usar lambdas
carrito.setEstrategiaDescuento(monto -> monto.multiply(new BigDecimal("0.85")));  // 15%

// O method references
carrito.setEstrategiaDescuento(BigDecimal::abs);  // Ejemplo simplificado
```

### Strategy con Spring

```java
// Registrar multiples estrategias como beans
@Configuration
public class DescuentoConfig {

    @Bean("descuento-vip")
    public EstrategiaDescuento descuentoVip() {
        return new DescuentoPorcentaje(20);
    }

    @Bean("descuento-empleado")
    public EstrategiaDescuento descuentoEmpleado() {
        return new DescuentoPorcentaje(30);
    }

    @Bean("descuento-mayorista")
    public EstrategiaDescuento descuentoMayorista() {
        return new DescuentoProgresivo();
    }
}

// Servicio que selecciona la estrategia
@Service
public class DescuentoService {

    private final Map<String, EstrategiaDescuento> estrategias;

    // Spring inyecta todas las estrategias por nombre
    public DescuentoService(Map<String, EstrategiaDescuento> estrategias) {
        this.estrategias = estrategias;
    }

    public BigDecimal aplicarDescuento(String tipoCliente, BigDecimal monto) {
        String key = "descuento-" + tipoCliente.toLowerCase();
        EstrategiaDescuento estrategia = estrategias.getOrDefault(key, new SinDescuento());
        return estrategia.calcular(monto);
    }
}
```

### Strategy en la JDK

```java
// Comparator es el ejemplo clasico de Strategy
List<String> nombres = List.of("Carlos", "Ana", "Bruno", "Diana");

// Diferentes estrategias de ordenacion
nombres.stream().sorted(Comparator.naturalOrder());               // Alfabetico
nombres.stream().sorted(Comparator.reverseOrder());               // Reverso
nombres.stream().sorted(Comparator.comparingInt(String::length)); // Por longitud

// Predicate como Strategy para filtrado
List<Integer> numeros = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
Predicate<Integer> esPar = n -> n % 2 == 0;
Predicate<Integer> mayorQue5 = n -> n > 5;

numeros.stream().filter(esPar);               // Strategy 1
numeros.stream().filter(mayorQue5);            // Strategy 2
numeros.stream().filter(esPar.and(mayorQue5)); // Strategy combinada
```

---

## Observer

### Proposito

Define una relacion uno-a-muchos entre objetos, de modo que cuando un objeto cambia de estado, todos sus dependientes son notificados y actualizados automaticamente.

### Diagrama

```mermaid
classDiagram
    class EventPublisher {
        -listeners: Map~String, List~EventListener~~
        +subscribe(eventType, listener)
        +unsubscribe(eventType, listener)
        +publish(eventType, data)
    }
    class EventListener {
        <<interface>>
        +onEvent(String eventType, Object data)
    }
    class EmailListener {
        +onEvent(String eventType, Object data)
    }
    class LogListener {
        +onEvent(String eventType, Object data)
    }
    class MetricsListener {
        +onEvent(String eventType, Object data)
    }

    EventPublisher --> EventListener : notifica
    EventListener <|.. EmailListener
    EventListener <|.. LogListener
    EventListener <|.. MetricsListener
```

### Implementacion Manual

```java
// Sistema de eventos generico
public class EventPublisher {
    private final Map<String, List<EventListener>> listeners = new ConcurrentHashMap<>();

    public void subscribe(String eventType, EventListener listener) {
        listeners.computeIfAbsent(eventType, k -> new CopyOnWriteArrayList<>())
            .add(listener);
    }

    public void unsubscribe(String eventType, EventListener listener) {
        List<EventListener> eventListeners = listeners.get(eventType);
        if (eventListeners != null) {
            eventListeners.remove(listener);
        }
    }

    public void publish(String eventType, Object data) {
        List<EventListener> eventListeners = listeners.getOrDefault(eventType, List.of());
        for (EventListener listener : eventListeners) {
            try {
                listener.onEvent(eventType, data);
            } catch (Exception e) {
                System.err.println("Error en listener: " + e.getMessage());
                // No propagar para que otros listeners sigan recibiendo
            }
        }
    }
}

@FunctionalInterface
public interface EventListener {
    void onEvent(String eventType, Object data);
}

// Listeners concretos
public class EmailListener implements EventListener {
    @Override
    public void onEvent(String eventType, Object data) {
        if (data instanceof Usuario usuario) {
            System.out.printf("[EMAIL] Enviando email por evento '%s' al usuario %s%n",
                eventType, usuario.getEmail());
        }
    }
}

public class LogListener implements EventListener {
    @Override
    public void onEvent(String eventType, Object data) {
        System.out.printf("[LOG] Evento: %s | Datos: %s | Timestamp: %s%n",
            eventType, data, LocalDateTime.now());
    }
}

public class MetricsListener implements EventListener {
    private final Map<String, AtomicInteger> contadores = new ConcurrentHashMap<>();

    @Override
    public void onEvent(String eventType, Object data) {
        contadores.computeIfAbsent(eventType, k -> new AtomicInteger(0))
            .incrementAndGet();
        System.out.printf("[METRICS] %s: %d eventos totales%n",
            eventType, contadores.get(eventType).get());
    }
}

// Uso del subject (publicador)
public class UsuarioService {
    private final EventPublisher publisher;

    public UsuarioService(EventPublisher publisher) {
        this.publisher = publisher;
    }

    public Usuario registrar(String nombre, String email) {
        Usuario usuario = new Usuario(nombre, email);
        // Guardar en BD...
        publisher.publish("usuario.registrado", usuario);
        return usuario;
    }

    public void eliminar(Long id) {
        // Eliminar de BD...
        publisher.publish("usuario.eliminado", id);
    }
}

// Configuracion
EventPublisher publisher = new EventPublisher();
publisher.subscribe("usuario.registrado", new EmailListener());
publisher.subscribe("usuario.registrado", new LogListener());
publisher.subscribe("usuario.registrado", new MetricsListener());
publisher.subscribe("usuario.eliminado", new LogListener());

UsuarioService service = new UsuarioService(publisher);
service.registrar("Juan", "juan@example.com");
// Notifica a los 3 listeners de "usuario.registrado"
```

### Observer con Spring Events (Recomendado)

```java
// Evento tipado
public record UsuarioRegistradoEvent(
    Long usuarioId,
    String nombre,
    String email,
    LocalDateTime timestamp
) {
    public UsuarioRegistradoEvent(Long id, String nombre, String email) {
        this(id, nombre, email, LocalDateTime.now());
    }
}

public record PedidoCreadoEvent(
    Long pedidoId,
    Long clienteId,
    BigDecimal total,
    LocalDateTime timestamp
) {}

// Publicador: usa ApplicationEventPublisher de Spring
@Service
public class UsuarioService {

    private final UsuarioRepository repository;
    private final ApplicationEventPublisher eventPublisher;

    public UsuarioService(UsuarioRepository repository,
                          ApplicationEventPublisher eventPublisher) {
        this.repository = repository;
        this.eventPublisher = eventPublisher;
    }

    @Transactional
    public Usuario registrar(RegistroRequest request) {
        Usuario usuario = new Usuario(request.nombre(), request.email());
        usuario = repository.save(usuario);

        // Publicar evento (los listeners se ejecutan sincronamente por defecto)
        eventPublisher.publishEvent(new UsuarioRegistradoEvent(
            usuario.getId(), usuario.getNombre(), usuario.getEmail()
        ));

        return usuario;
    }
}

// Listeners: se ejecutan automaticamente cuando se publica el evento
@Component
@Slf4j
public class EnviarEmailBienvenida {

    private final EmailService emailService;

    public EnviarEmailBienvenida(EmailService emailService) {
        this.emailService = emailService;
    }

    @EventListener
    public void handle(UsuarioRegistradoEvent event) {
        log.info("Enviando email de bienvenida a {}", event.email());
        emailService.enviarBienvenida(event.email(), event.nombre());
    }
}

@Component
@Slf4j
public class AuditarRegistro {

    @EventListener
    public void handle(UsuarioRegistradoEvent event) {
        log.info("Auditando registro de usuario: id={}", event.usuarioId());
        // Guardar en tabla de auditoria
    }
}

@Component
@Slf4j
public class ActualizarMetricas {

    private final MeterRegistry meterRegistry;

    public ActualizarMetricas(MeterRegistry meterRegistry) {
        this.meterRegistry = meterRegistry;
    }

    @EventListener
    public void handle(UsuarioRegistradoEvent event) {
        meterRegistry.counter("usuarios.registrados").increment();
    }
}

// Listener asincrono: no bloquea al publicador
@Component
@Slf4j
public class SincronizarCRM {

    @Async  // Se ejecuta en otro hilo
    @EventListener
    public void handle(UsuarioRegistradoEvent event) {
        log.info("Sincronizando usuario {} con CRM...", event.email());
        // Llamada a API externa del CRM (puede ser lenta)
    }
}

// Listener condicional
@Component
public class NotificarAdmin {

    @EventListener(condition = "#event.nombre().startsWith('Admin')")
    public void handle(UsuarioRegistradoEvent event) {
        System.out.println("ALERTA: Se registro un usuario con nombre Admin: " + event.nombre());
    }
}

// Listener transaccional (se ejecuta despues del commit)
@Component
public class EnviarNotificacionPush {

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void handle(UsuarioRegistradoEvent event) {
        // Solo se ejecuta si la transaccion fue exitosa
        System.out.println("Enviando push notification a " + event.nombre());
    }
}
```

---

## Template Method

### Proposito

Define el esqueleto de un algoritmo en una operacion, delegando algunos pasos a las subclases. Permite redefinir ciertos pasos sin cambiar la estructura del algoritmo.

### Implementacion

```java
// Template: define la estructura del proceso de generacion de reportes
public abstract class GeneradorReporte {

    // Template method: define los pasos del algoritmo (final = no se puede override)
    public final String generar(List<Map<String, Object>> datos) {
        validarDatos(datos);              // Paso 1: comun
        String encabezado = crearEncabezado();   // Paso 2: variable
        String cuerpo = crearCuerpo(datos);      // Paso 3: variable
        String pie = crearPie(datos);            // Paso 4: variable
        String reporte = ensamblar(encabezado, cuerpo, pie);  // Paso 5: comun

        // Hook: paso opcional que las subclases pueden sobreescribir
        postProcesar(reporte);

        return reporte;
    }

    // Pasos comunes (concretos)
    private void validarDatos(List<Map<String, Object>> datos) {
        if (datos == null || datos.isEmpty()) {
            throw new IllegalArgumentException("Los datos no pueden estar vacios");
        }
    }

    private String ensamblar(String encabezado, String cuerpo, String pie) {
        return encabezado + "\n" + cuerpo + "\n" + pie;
    }

    // Pasos abstractos: las subclases DEBEN implementar
    protected abstract String crearEncabezado();
    protected abstract String crearCuerpo(List<Map<String, Object>> datos);
    protected abstract String crearPie(List<Map<String, Object>> datos);

    // Hook: las subclases PUEDEN sobreescribir (implementacion por defecto vacia)
    protected void postProcesar(String reporte) {
        // No hacer nada por defecto
    }
}

// Implementacion CSV
public class ReporteCSV extends GeneradorReporte {

    @Override
    protected String crearEncabezado() {
        return "id,nombre,email,activo";
    }

    @Override
    protected String crearCuerpo(List<Map<String, Object>> datos) {
        return datos.stream()
            .map(row -> "%s,%s,%s,%s".formatted(
                row.get("id"), row.get("nombre"), row.get("email"), row.get("activo")))
            .collect(Collectors.joining("\n"));
    }

    @Override
    protected String crearPie(List<Map<String, Object>> datos) {
        return "# Total registros: " + datos.size();
    }
}

// Implementacion HTML
public class ReporteHTML extends GeneradorReporte {

    @Override
    protected String crearEncabezado() {
        return """
            <html><head><title>Reporte</title></head><body>
            <h1>Reporte de Usuarios</h1>
            <table border='1'>
            <tr><th>ID</th><th>Nombre</th><th>Email</th><th>Activo</th></tr>
            """;
    }

    @Override
    protected String crearCuerpo(List<Map<String, Object>> datos) {
        return datos.stream()
            .map(row -> "<tr><td>%s</td><td>%s</td><td>%s</td><td>%s</td></tr>".formatted(
                row.get("id"), row.get("nombre"), row.get("email"), row.get("activo")))
            .collect(Collectors.joining("\n"));
    }

    @Override
    protected String crearPie(List<Map<String, Object>> datos) {
        return """
            </table>
            <p>Total: %d registros</p>
            </body></html>
            """.formatted(datos.size());
    }

    @Override
    protected void postProcesar(String reporte) {
        // Hook: validar HTML
        System.out.println("Validando HTML generado...");
    }
}

// Implementacion JSON
public class ReporteJSON extends GeneradorReporte {

    @Override
    protected String crearEncabezado() {
        return "{ \"reporte\": { \"tipo\": \"usuarios\", \"datos\": [";
    }

    @Override
    protected String crearCuerpo(List<Map<String, Object>> datos) {
        return datos.stream()
            .map(row -> """
                {"id": %s, "nombre": "%s", "email": "%s", "activo": %s}""".formatted(
                row.get("id"), row.get("nombre"), row.get("email"), row.get("activo")))
            .collect(Collectors.joining(",\n"));
    }

    @Override
    protected String crearPie(List<Map<String, Object>> datos) {
        return "], \"total\": %d } }".formatted(datos.size());
    }
}

// Uso
List<Map<String, Object>> datos = List.of(
    Map.of("id", 1, "nombre", "Juan", "email", "juan@mail.com", "activo", true),
    Map.of("id", 2, "nombre", "Ana", "email", "ana@mail.com", "activo", false)
);

GeneradorReporte reporteCSV = new ReporteCSV();
System.out.println(reporteCSV.generar(datos));

GeneradorReporte reporteHTML = new ReporteHTML();
System.out.println(reporteHTML.generar(datos));
```

---

## Command

### Proposito

Encapsula una solicitud como un objeto, permitiendo parametrizar clientes con diferentes solicitudes, encolar o registrar solicitudes, y soportar operaciones que se pueden deshacer.

### Implementacion

```java
// Interfaz Command
public interface Command {
    void execute();
    void undo();
    String getDescription();
}

// Receptor: Editor de texto
public class TextEditor {
    private StringBuilder content = new StringBuilder();
    private int cursorPosition = 0;

    public void insert(int position, String text) {
        content.insert(position, text);
        cursorPosition = position + text.length();
    }

    public void delete(int position, int length) {
        content.delete(position, position + length);
        cursorPosition = position;
    }

    public String getContent() {
        return content.toString();
    }

    public int getCursorPosition() {
        return cursorPosition;
    }

    public void setCursorPosition(int position) {
        this.cursorPosition = position;
    }
}

// Comandos concretos
public class InsertCommand implements Command {
    private final TextEditor editor;
    private final int position;
    private final String text;

    public InsertCommand(TextEditor editor, int position, String text) {
        this.editor = editor;
        this.position = position;
        this.text = text;
    }

    @Override
    public void execute() {
        editor.insert(position, text);
    }

    @Override
    public void undo() {
        editor.delete(position, text.length());
    }

    @Override
    public String getDescription() {
        return "Insertar '%s' en posicion %d".formatted(text, position);
    }
}

public class DeleteCommand implements Command {
    private final TextEditor editor;
    private final int position;
    private final int length;
    private String deletedText;  // Para poder hacer undo

    public DeleteCommand(TextEditor editor, int position, int length) {
        this.editor = editor;
        this.position = position;
        this.length = length;
    }

    @Override
    public void execute() {
        // Guardar el texto que se va a borrar (para undo)
        deletedText = editor.getContent().substring(position, position + length);
        editor.delete(position, length);
    }

    @Override
    public void undo() {
        editor.insert(position, deletedText);
    }

    @Override
    public String getDescription() {
        return "Eliminar %d caracteres en posicion %d".formatted(length, position);
    }
}

// Invoker: Historial de comandos con undo/redo
public class CommandHistory {
    private final Deque<Command> undoStack = new ArrayDeque<>();
    private final Deque<Command> redoStack = new ArrayDeque<>();

    public void execute(Command command) {
        command.execute();
        undoStack.push(command);
        redoStack.clear();  // Al ejecutar nuevo comando, limpiar redo
    }

    public void undo() {
        if (undoStack.isEmpty()) {
            System.out.println("Nada que deshacer");
            return;
        }
        Command command = undoStack.pop();
        command.undo();
        redoStack.push(command);
        System.out.println("Deshacer: " + command.getDescription());
    }

    public void redo() {
        if (redoStack.isEmpty()) {
            System.out.println("Nada que rehacer");
            return;
        }
        Command command = redoStack.pop();
        command.execute();
        undoStack.push(command);
        System.out.println("Rehacer: " + command.getDescription());
    }

    public List<String> getHistory() {
        return undoStack.stream()
            .map(Command::getDescription)
            .toList();
    }
}

// Uso
TextEditor editor = new TextEditor();
CommandHistory history = new CommandHistory();

history.execute(new InsertCommand(editor, 0, "Hola "));
history.execute(new InsertCommand(editor, 5, "Mundo"));
System.out.println(editor.getContent());  // "Hola Mundo"

history.undo();
System.out.println(editor.getContent());  // "Hola "

history.undo();
System.out.println(editor.getContent());  // ""

history.redo();
System.out.println(editor.getContent());  // "Hola "
```

### Command en la JDK y Spring

```java
// Runnable es un Command simple (sin undo)
Runnable command = () -> System.out.println("Ejecutando tarea");
ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
executor.submit(command);

// Callable es un Command con resultado
Callable<String> query = () -> "Resultado de la consulta";
Future<String> future = executor.submit(query);
```

---

## Chain of Responsibility

### Proposito

Evita acoplar al emisor de una solicitud con su receptor, dando a mas de un objeto la oportunidad de manejar la solicitud. Encadena los receptores y pasa la solicitud a lo largo de la cadena hasta que uno la procese.

### Implementacion

```java
// Handler base
public abstract class ValidationHandler {
    private ValidationHandler next;

    public ValidationHandler setNext(ValidationHandler next) {
        this.next = next;
        return next;  // Para encadenar: h1.setNext(h2).setNext(h3)
    }

    public final ValidationResult handle(RegistroRequest request) {
        ValidationResult result = validate(request);
        if (!result.isValid()) {
            return result;  // Detener la cadena si hay error
        }
        if (next != null) {
            return next.handle(request);  // Pasar al siguiente
        }
        return ValidationResult.ok();  // Todo valido
    }

    protected abstract ValidationResult validate(RegistroRequest request);
}

public record ValidationResult(boolean isValid, String errorMessage) {
    public static ValidationResult ok() {
        return new ValidationResult(true, null);
    }

    public static ValidationResult error(String message) {
        return new ValidationResult(false, message);
    }
}

public record RegistroRequest(
    String nombre,
    String email,
    String password,
    int edad
) {}

// Handlers concretos
public class NombreValidator extends ValidationHandler {
    @Override
    protected ValidationResult validate(RegistroRequest request) {
        if (request.nombre() == null || request.nombre().isBlank()) {
            return ValidationResult.error("El nombre es obligatorio");
        }
        if (request.nombre().length() < 2 || request.nombre().length() > 100) {
            return ValidationResult.error("El nombre debe tener entre 2 y 100 caracteres");
        }
        return ValidationResult.ok();
    }
}

public class EmailValidator extends ValidationHandler {
    private static final Pattern EMAIL_PATTERN =
        Pattern.compile("^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}$");

    @Override
    protected ValidationResult validate(RegistroRequest request) {
        if (request.email() == null || !EMAIL_PATTERN.matcher(request.email()).matches()) {
            return ValidationResult.error("Email invalido");
        }
        return ValidationResult.ok();
    }
}

public class PasswordValidator extends ValidationHandler {
    @Override
    protected ValidationResult validate(RegistroRequest request) {
        String password = request.password();
        if (password == null || password.length() < 8) {
            return ValidationResult.error("La contrasena debe tener al menos 8 caracteres");
        }
        if (!password.matches(".*[A-Z].*")) {
            return ValidationResult.error("La contrasena debe tener al menos una mayuscula");
        }
        if (!password.matches(".*[0-9].*")) {
            return ValidationResult.error("La contrasena debe tener al menos un numero");
        }
        if (!password.matches(".*[!@#$%^&*].*")) {
            return ValidationResult.error("La contrasena debe tener al menos un caracter especial");
        }
        return ValidationResult.ok();
    }
}

public class EdadValidator extends ValidationHandler {
    @Override
    protected ValidationResult validate(RegistroRequest request) {
        if (request.edad() < 18) {
            return ValidationResult.error("Debe ser mayor de 18 anos");
        }
        if (request.edad() > 120) {
            return ValidationResult.error("Edad no valida");
        }
        return ValidationResult.ok();
    }
}

// Construir y usar la cadena
public class RegistroService {

    private final ValidationHandler validationChain;

    public RegistroService() {
        // Construir la cadena
        NombreValidator nombre = new NombreValidator();
        EmailValidator email = new EmailValidator();
        PasswordValidator password = new PasswordValidator();
        EdadValidator edad = new EdadValidator();

        // Encadenar: nombre -> email -> password -> edad
        nombre.setNext(email).setNext(password).setNext(edad);

        this.validationChain = nombre;
    }

    public String registrar(RegistroRequest request) {
        ValidationResult result = validationChain.handle(request);

        if (!result.isValid()) {
            throw new ValidationException(result.errorMessage());
        }

        // Registro exitoso
        return "Usuario registrado: " + request.email();
    }
}
```

### Chain of Responsibility en Spring (Filtros)

```java
// Los filtros de Spring Security son una cadena de responsabilidad
// Cada filtro decide si procesa la request o la pasa al siguiente

// Filtro personalizado en la cadena de seguridad
@Component
public class ApiKeyFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                     HttpServletResponse response,
                                     FilterChain filterChain) throws ServletException, IOException {
        String apiKey = request.getHeader("X-API-Key");

        if (apiKey != null && apiKey.equals("mi-api-key-secreta")) {
            // Autenticado: pasar al siguiente filtro de la cadena
            filterChain.doFilter(request, response);
        } else {
            // No autenticado: detener la cadena
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            response.getWriter().write("API Key invalida");
        }
    }
}
```

---

## State

### Proposito

Permite que un objeto altere su comportamiento cuando cambia su estado interno. El objeto parecera cambiar de clase.

### Implementacion

```java
// Estados de un pedido
public sealed interface EstadoPedido permits
    Borrador, Pendiente, Confirmado, EnPreparacion, Enviado, Entregado, Cancelado {

    String nombre();

    // Cada estado define que transiciones son validas
    EstadoPedido confirmar(Pedido pedido);
    EstadoPedido preparar(Pedido pedido);
    EstadoPedido enviar(Pedido pedido);
    EstadoPedido entregar(Pedido pedido);
    EstadoPedido cancelar(Pedido pedido);

    // Metodo por defecto: la mayoria de transiciones no son validas
    default EstadoPedido transicionInvalida(String accion) {
        throw new IllegalStateException(
            "No se puede '%s' un pedido en estado '%s'".formatted(accion, nombre()));
    }
}

public record Borrador() implements EstadoPedido {
    @Override public String nombre() { return "BORRADOR"; }

    @Override
    public EstadoPedido confirmar(Pedido pedido) {
        pedido.setFechaConfirmacion(LocalDateTime.now());
        System.out.println("Pedido confirmado");
        return new Pendiente();
    }

    @Override public EstadoPedido preparar(Pedido p) { return transicionInvalida("preparar"); }
    @Override public EstadoPedido enviar(Pedido p) { return transicionInvalida("enviar"); }
    @Override public EstadoPedido entregar(Pedido p) { return transicionInvalida("entregar"); }

    @Override
    public EstadoPedido cancelar(Pedido pedido) {
        System.out.println("Borrador descartado");
        return new Cancelado();
    }
}

public record Pendiente() implements EstadoPedido {
    @Override public String nombre() { return "PENDIENTE"; }
    @Override public EstadoPedido confirmar(Pedido p) { return transicionInvalida("confirmar"); }

    @Override
    public EstadoPedido preparar(Pedido pedido) {
        System.out.println("Pedido en preparacion");
        return new EnPreparacion();
    }

    @Override public EstadoPedido enviar(Pedido p) { return transicionInvalida("enviar"); }
    @Override public EstadoPedido entregar(Pedido p) { return transicionInvalida("entregar"); }

    @Override
    public EstadoPedido cancelar(Pedido pedido) {
        pedido.setMotivoCancelacion("Cancelado por el cliente");
        System.out.println("Pedido cancelado. Reembolso iniciado.");
        return new Cancelado();
    }
}

public record Confirmado() implements EstadoPedido {
    @Override public String nombre() { return "CONFIRMADO"; }
    @Override public EstadoPedido confirmar(Pedido p) { return transicionInvalida("confirmar"); }
    @Override
    public EstadoPedido preparar(Pedido p) { return new EnPreparacion(); }
    @Override public EstadoPedido enviar(Pedido p) { return transicionInvalida("enviar"); }
    @Override public EstadoPedido entregar(Pedido p) { return transicionInvalida("entregar"); }
    @Override public EstadoPedido cancelar(Pedido p) { return new Cancelado(); }
}

public record EnPreparacion() implements EstadoPedido {
    @Override public String nombre() { return "EN_PREPARACION"; }
    @Override public EstadoPedido confirmar(Pedido p) { return transicionInvalida("confirmar"); }
    @Override public EstadoPedido preparar(Pedido p) { return transicionInvalida("preparar"); }

    @Override
    public EstadoPedido enviar(Pedido pedido) {
        pedido.setFechaEnvio(LocalDateTime.now());
        System.out.println("Pedido enviado con tracking: " + pedido.getTracking());
        return new Enviado();
    }

    @Override public EstadoPedido entregar(Pedido p) { return transicionInvalida("entregar"); }
    @Override public EstadoPedido cancelar(Pedido p) { return transicionInvalida("cancelar"); }
}

public record Enviado() implements EstadoPedido {
    @Override public String nombre() { return "ENVIADO"; }
    @Override public EstadoPedido confirmar(Pedido p) { return transicionInvalida("confirmar"); }
    @Override public EstadoPedido preparar(Pedido p) { return transicionInvalida("preparar"); }
    @Override public EstadoPedido enviar(Pedido p) { return transicionInvalida("enviar"); }

    @Override
    public EstadoPedido entregar(Pedido pedido) {
        pedido.setFechaEntrega(LocalDateTime.now());
        System.out.println("Pedido entregado");
        return new Entregado();
    }

    @Override public EstadoPedido cancelar(Pedido p) { return transicionInvalida("cancelar"); }
}

public record Entregado() implements EstadoPedido {
    @Override public String nombre() { return "ENTREGADO"; }
    @Override public EstadoPedido confirmar(Pedido p) { return transicionInvalida("confirmar"); }
    @Override public EstadoPedido preparar(Pedido p) { return transicionInvalida("preparar"); }
    @Override public EstadoPedido enviar(Pedido p) { return transicionInvalida("enviar"); }
    @Override public EstadoPedido entregar(Pedido p) { return transicionInvalida("entregar"); }
    @Override public EstadoPedido cancelar(Pedido p) { return transicionInvalida("cancelar"); }
}

public record Cancelado() implements EstadoPedido {
    @Override public String nombre() { return "CANCELADO"; }
    @Override public EstadoPedido confirmar(Pedido p) { return transicionInvalida("confirmar"); }
    @Override public EstadoPedido preparar(Pedido p) { return transicionInvalida("preparar"); }
    @Override public EstadoPedido enviar(Pedido p) { return transicionInvalida("enviar"); }
    @Override public EstadoPedido entregar(Pedido p) { return transicionInvalida("entregar"); }
    @Override public EstadoPedido cancelar(Pedido p) { return transicionInvalida("cancelar"); }
}

// Contexto: Pedido que delega comportamiento al estado actual
public class Pedido {
    private EstadoPedido estado;
    private LocalDateTime fechaConfirmacion;
    private LocalDateTime fechaEnvio;
    private LocalDateTime fechaEntrega;
    private String tracking;
    private String motivoCancelacion;

    public Pedido() {
        this.estado = new Borrador();
    }

    // Delegar acciones al estado actual
    public void confirmar() { this.estado = estado.confirmar(this); }
    public void preparar() { this.estado = estado.preparar(this); }
    public void enviar() { this.estado = estado.enviar(this); }
    public void entregar() { this.estado = estado.entregar(this); }
    public void cancelar() { this.estado = estado.cancelar(this); }

    public String getEstadoActual() { return estado.nombre(); }

    // Getters y setters...
    public void setFechaConfirmacion(LocalDateTime f) { this.fechaConfirmacion = f; }
    public void setFechaEnvio(LocalDateTime f) { this.fechaEnvio = f; }
    public void setFechaEntrega(LocalDateTime f) { this.fechaEntrega = f; }
    public void setMotivoCancelacion(String m) { this.motivoCancelacion = m; }
    public String getTracking() { return tracking; }
}

// Uso
Pedido pedido = new Pedido();
System.out.println(pedido.getEstadoActual());  // BORRADOR

pedido.confirmar();    // PENDIENTE
pedido.preparar();     // EN_PREPARACION
pedido.enviar();       // ENVIADO
pedido.entregar();     // ENTREGADO

// pedido.cancelar();  // Lanza IllegalStateException: No se puede cancelar un ENTREGADO
```

### Diagrama de Transiciones

```mermaid
stateDiagram-v2
    [*] --> BORRADOR
    BORRADOR --> PENDIENTE: confirmar()
    BORRADOR --> CANCELADO: cancelar()
    PENDIENTE --> EN_PREPARACION: preparar()
    PENDIENTE --> CANCELADO: cancelar()
    CONFIRMADO --> EN_PREPARACION: preparar()
    CONFIRMADO --> CANCELADO: cancelar()
    EN_PREPARACION --> ENVIADO: enviar()
    ENVIADO --> ENTREGADO: entregar()
    ENTREGADO --> [*]
    CANCELADO --> [*]
```

---

## Ejercicios

### Ejercicio 1: Strategy para Calculo de Impuestos
1. Crear una interfaz `EstrategiaImpuesto` con metodo `calcular(BigDecimal base)`.
2. Implementar estrategias: `IVA21`, `IVA10`, `IVA4`, `Exento`, `IRPF`.
3. Crear un `CalculadoraImpuestos` que permita combinar multiples estrategias.
4. Registrar las estrategias como beans de Spring y seleccionar por nombre.

### Ejercicio 2: Observer para Sistema de Alertas
1. Crear eventos: `TemperaturaAltaEvent`, `DiscoLlenoEvent`, `ErrorCriticoEvent`.
2. Crear listeners: `EnviarSms`, `EnviarEmail`, `EscribirLog`, `EjecutarScript`.
3. Usar `ApplicationEventPublisher` de Spring.
4. Hacer que `EnviarSms` sea asincrono con `@Async`.

### Ejercicio 3: State para Maquina Expendedora
1. Modelar los estados: `SinMoneda`, `ConMoneda`, `Vendiendo`, `SinStock`.
2. Implementar las acciones: `insertarMoneda()`, `seleccionarProducto()`, `dispensar()`, `devolverMoneda()`.
3. Cada estado define que acciones son validas.
4. Escribir tests para todas las transiciones validas e invalidas.
