# Patrones Creacionales

## Tabla de Contenidos

- [Factory Method](#factory-method)
- [Abstract Factory](#abstract-factory)
- [Builder](#builder)
- [Singleton](#singleton)
- [Prototype](#prototype)
- [Comparativa](#comparativa)
- [Ejercicios](#ejercicios)

---

## Factory Method

### Proposito

Define una interfaz para crear objetos, pero permite que las subclases decidan que clase concreta instanciar. El Factory Method delega la creacion a las subclases.

### Diagrama

```mermaid
classDiagram
    class Notificacion {
        <<interface>>
        +enviar(String destinatario, String mensaje)
    }
    class EmailNotificacion {
        +enviar(String destinatario, String mensaje)
    }
    class SmsNotificacion {
        +enviar(String destinatario, String mensaje)
    }
    class PushNotificacion {
        +enviar(String destinatario, String mensaje)
    }
    class NotificacionFactory {
        +crear(TipoNotificacion tipo) Notificacion
    }

    Notificacion <|.. EmailNotificacion
    Notificacion <|.. SmsNotificacion
    Notificacion <|.. PushNotificacion
    NotificacionFactory ..> Notificacion : crea
```

### Implementacion Clasica

```java
// Interfaz del producto
public interface Notificacion {
    void enviar(String destinatario, String mensaje);
}

// Productos concretos
public class EmailNotificacion implements Notificacion {
    @Override
    public void enviar(String destinatario, String mensaje) {
        System.out.printf("Enviando EMAIL a %s: %s%n", destinatario, mensaje);
        // Logica real de envio de email
    }
}

public class SmsNotificacion implements Notificacion {
    @Override
    public void enviar(String destinatario, String mensaje) {
        System.out.printf("Enviando SMS a %s: %s%n", destinatario, mensaje);
    }
}

public class PushNotificacion implements Notificacion {
    @Override
    public void enviar(String destinatario, String mensaje) {
        System.out.printf("Enviando PUSH a %s: %s%n", destinatario, mensaje);
    }
}

// Enum de tipos
public enum TipoNotificacion {
    EMAIL, SMS, PUSH
}

// Factory
public class NotificacionFactory {

    // Metodo factory simple
    public static Notificacion crear(TipoNotificacion tipo) {
        return switch (tipo) {
            case EMAIL -> new EmailNotificacion();
            case SMS   -> new SmsNotificacion();
            case PUSH  -> new PushNotificacion();
        };
    }
}

// Uso
public class Main {
    public static void main(String[] args) {
        Notificacion notif = NotificacionFactory.crear(TipoNotificacion.EMAIL);
        notif.enviar("usuario@example.com", "Bienvenido!");
    }
}
```

### Implementacion Moderna con Java 21

```java
// Usando sealed interfaces y pattern matching
public sealed interface Notificacion permits EmailNotificacion, SmsNotificacion, PushNotificacion {
    void enviar(String destinatario, String mensaje);

    // Factory method estatico en la propia interfaz
    static Notificacion crear(TipoNotificacion tipo) {
        return switch (tipo) {
            case EMAIL -> new EmailNotificacion();
            case SMS   -> new SmsNotificacion();
            case PUSH  -> new PushNotificacion();
        };
    }
}

public record EmailNotificacion() implements Notificacion {
    @Override
    public void enviar(String destinatario, String mensaje) {
        System.out.printf("EMAIL -> %s: %s%n", destinatario, mensaje);
    }
}

public record SmsNotificacion() implements Notificacion {
    @Override
    public void enviar(String destinatario, String mensaje) {
        System.out.printf("SMS -> %s: %s%n", destinatario, mensaje);
    }
}

public record PushNotificacion() implements Notificacion {
    @Override
    public void enviar(String destinatario, String mensaje) {
        System.out.printf("PUSH -> %s: %s%n", destinatario, mensaje);
    }
}
```

### Factory Method con Spring

```java
// En Spring, el contenedor IoC actua como factory
// Pero podemos crear factories explicitas

@Component
public class NotificacionFactory {

    private final Map<TipoNotificacion, Notificacion> notificaciones;

    // Spring inyecta todas las implementaciones de Notificacion
    public NotificacionFactory(List<Notificacion> notificacionesList) {
        this.notificaciones = notificacionesList.stream()
            .collect(Collectors.toMap(
                Notificacion::getTipo,  // Cada implementacion expone su tipo
                Function.identity()
            ));
    }

    public Notificacion obtener(TipoNotificacion tipo) {
        Notificacion notif = notificaciones.get(tipo);
        if (notif == null) {
            throw new IllegalArgumentException("Tipo de notificacion no soportado: " + tipo);
        }
        return notif;
    }
}

// Cada implementacion se registra como bean
@Service
public class EmailNotificacion implements Notificacion {
    @Override
    public TipoNotificacion getTipo() { return TipoNotificacion.EMAIL; }

    @Override
    public void enviar(String destinatario, String mensaje) {
        // Envio real con JavaMail
    }
}
```

### Ejemplos en la JDK

```java
// Factory Methods en la JDK
Calendar cal = Calendar.getInstance();                // Factory method
NumberFormat nf = NumberFormat.getCurrencyInstance();   // Factory method
List<String> lista = List.of("a", "b", "c");          // Factory method
Map<String, Integer> mapa = Map.of("uno", 1);         // Factory method
Optional<String> opt = Optional.of("valor");           // Factory method
```

---

## Abstract Factory

### Proposito

Proporciona una interfaz para crear familias de objetos relacionados sin especificar sus clases concretas.

### Diagrama

```mermaid
classDiagram
    class UIFactory {
        <<interface>>
        +crearBoton() Boton
        +crearInput() Input
        +crearModal() Modal
    }
    class MaterialUIFactory {
        +crearBoton() Boton
        +crearInput() Input
        +crearModal() Modal
    }
    class BootstrapUIFactory {
        +crearBoton() Boton
        +crearInput() Input
        +crearModal() Modal
    }

    class Boton {
        <<interface>>
    }
    class MaterialBoton
    class BootstrapBoton

    UIFactory <|.. MaterialUIFactory
    UIFactory <|.. BootstrapUIFactory
    Boton <|.. MaterialBoton
    Boton <|.. BootstrapBoton
    MaterialUIFactory ..> MaterialBoton
    BootstrapUIFactory ..> BootstrapBoton
```

### Implementacion

```java
// Productos abstractos
public interface Boton {
    String render();
}

public interface Input {
    String render();
}

public interface Modal {
    String render();
}

// Familia Material UI
public class MaterialBoton implements Boton {
    @Override
    public String render() {
        return "<button class='mdc-button'>Material Button</button>";
    }
}

public class MaterialInput implements Input {
    @Override
    public String render() {
        return "<input class='mdc-text-field' />";
    }
}

public class MaterialModal implements Modal {
    @Override
    public String render() {
        return "<div class='mdc-dialog'>Material Modal</div>";
    }
}

// Familia Bootstrap
public class BootstrapBoton implements Boton {
    @Override
    public String render() {
        return "<button class='btn btn-primary'>Bootstrap Button</button>";
    }
}

public class BootstrapInput implements Input {
    @Override
    public String render() {
        return "<input class='form-control' />";
    }
}

public class BootstrapModal implements Modal {
    @Override
    public String render() {
        return "<div class='modal'>Bootstrap Modal</div>";
    }
}

// Abstract Factory
public interface UIFactory {
    Boton crearBoton();
    Input crearInput();
    Modal crearModal();

    // Factory method para obtener la factory correcta
    static UIFactory crear(String tema) {
        return switch (tema.toLowerCase()) {
            case "material" -> new MaterialUIFactory();
            case "bootstrap" -> new BootstrapUIFactory();
            default -> throw new IllegalArgumentException("Tema no soportado: " + tema);
        };
    }
}

// Factories concretas
public class MaterialUIFactory implements UIFactory {
    @Override
    public Boton crearBoton() { return new MaterialBoton(); }
    @Override
    public Input crearInput() { return new MaterialInput(); }
    @Override
    public Modal crearModal() { return new MaterialModal(); }
}

public class BootstrapUIFactory implements UIFactory {
    @Override
    public Boton crearBoton() { return new BootstrapBoton(); }
    @Override
    public Input crearInput() { return new BootstrapInput(); }
    @Override
    public Modal crearModal() { return new BootstrapModal(); }
}

// Uso: el cliente trabaja con la factory abstracta
public class FormularioRegistro {
    private final UIFactory uiFactory;

    public FormularioRegistro(UIFactory uiFactory) {
        this.uiFactory = uiFactory;
    }

    public String renderizar() {
        // No sabe que familia de componentes usa
        Boton boton = uiFactory.crearBoton();
        Input input = uiFactory.crearInput();

        return """
            <form>
                %s
                %s
            </form>
            """.formatted(input.render(), boton.render());
    }
}
```

### Ejemplo Practico: Conexiones a Base de Datos

```java
// Abstract Factory para diferentes bases de datos
public interface DatabaseFactory {
    Connection crearConexion();
    QueryBuilder crearQueryBuilder();
    MigrationTool crearMigrationTool();
}

public class PostgresFactory implements DatabaseFactory {
    private final String url;

    public PostgresFactory(String url) {
        this.url = url;
    }

    @Override
    public Connection crearConexion() {
        return DriverManager.getConnection(url);
    }

    @Override
    public QueryBuilder crearQueryBuilder() {
        return new PostgresQueryBuilder(); // Soporta JSONB, arrays, etc.
    }

    @Override
    public MigrationTool crearMigrationTool() {
        return new FlywayMigrationTool();
    }
}

public class MongoFactory implements DatabaseFactory {
    @Override
    public Connection crearConexion() {
        return new MongoConnection(); // Wrapper de MongoClient
    }

    @Override
    public QueryBuilder crearQueryBuilder() {
        return new MongoQueryBuilder(); // Genera queries BSON
    }

    @Override
    public MigrationTool crearMigrationTool() {
        return new MongockMigrationTool();
    }
}
```

---

## Builder

### Proposito

Separa la construccion de un objeto complejo de su representacion, permitiendo crear diferentes representaciones con el mismo proceso de construccion.

### Problema que Resuelve

```java
// MAL: Constructor telescopico (anti-patron)
public class Usuario {
    public Usuario(String nombre) { ... }
    public Usuario(String nombre, String email) { ... }
    public Usuario(String nombre, String email, String telefono) { ... }
    public Usuario(String nombre, String email, String telefono, String direccion) { ... }
    public Usuario(String nombre, String email, String telefono, String direccion,
                   LocalDate fechaNacimiento, String avatar, boolean activo) { ... }
    // Imposible recordar el orden de los parametros
}

// MAL: Muchos setters (rompe inmutabilidad)
Usuario u = new Usuario();
u.setNombre("Juan");
u.setEmail("juan@mail.com");
// El objeto esta en estado invalido entre setters
```

### Implementacion Manual

```java
public class Usuario {
    // Campos inmutables (final)
    private final String nombre;
    private final String email;
    private final String telefono;
    private final String direccion;
    private final LocalDate fechaNacimiento;
    private final String avatar;
    private final boolean activo;
    private final List<String> roles;

    // Constructor privado: solo accesible desde el Builder
    private Usuario(Builder builder) {
        this.nombre = builder.nombre;
        this.email = builder.email;
        this.telefono = builder.telefono;
        this.direccion = builder.direccion;
        this.fechaNacimiento = builder.fechaNacimiento;
        this.avatar = builder.avatar;
        this.activo = builder.activo;
        this.roles = List.copyOf(builder.roles);  // Copia defensiva
    }

    // Getters (sin setters para mantener inmutabilidad)
    public String getNombre() { return nombre; }
    public String getEmail() { return email; }
    public String getTelefono() { return telefono; }
    public String getDireccion() { return direccion; }
    public LocalDate getFechaNacimiento() { return fechaNacimiento; }
    public String getAvatar() { return avatar; }
    public boolean isActivo() { return activo; }
    public List<String> getRoles() { return roles; }

    // Metodo estatico para iniciar el builder
    public static Builder builder() {
        return new Builder();
    }

    // Builder como clase interna estatica
    public static class Builder {
        // Campos requeridos
        private String nombre;
        private String email;

        // Campos opcionales con valores por defecto
        private String telefono = "";
        private String direccion = "";
        private LocalDate fechaNacimiento;
        private String avatar = "default.png";
        private boolean activo = true;
        private List<String> roles = new ArrayList<>();

        // Metodos fluidos (retornan this)
        public Builder nombre(String nombre) {
            this.nombre = Objects.requireNonNull(nombre, "El nombre es obligatorio");
            return this;
        }

        public Builder email(String email) {
            this.email = Objects.requireNonNull(email, "El email es obligatorio");
            return this;
        }

        public Builder telefono(String telefono) {
            this.telefono = telefono;
            return this;
        }

        public Builder direccion(String direccion) {
            this.direccion = direccion;
            return this;
        }

        public Builder fechaNacimiento(LocalDate fecha) {
            this.fechaNacimiento = fecha;
            return this;
        }

        public Builder avatar(String avatar) {
            this.avatar = avatar;
            return this;
        }

        public Builder activo(boolean activo) {
            this.activo = activo;
            return this;
        }

        public Builder rol(String rol) {
            this.roles.add(rol);
            return this;
        }

        public Builder roles(List<String> roles) {
            this.roles = new ArrayList<>(roles);
            return this;
        }

        // Metodo build con validaciones
        public Usuario build() {
            // Validaciones
            if (nombre == null || nombre.isBlank()) {
                throw new IllegalStateException("El nombre es obligatorio");
            }
            if (email == null || !email.contains("@")) {
                throw new IllegalStateException("Email invalido");
            }
            if (fechaNacimiento != null && fechaNacimiento.isAfter(LocalDate.now())) {
                throw new IllegalStateException("La fecha de nacimiento no puede ser futura");
            }
            return new Usuario(this);
        }
    }

    @Override
    public String toString() {
        return "Usuario{nombre='%s', email='%s', activo=%s, roles=%s}"
            .formatted(nombre, email, activo, roles);
    }
}

// Uso
Usuario usuario = Usuario.builder()
    .nombre("Juan Garcia")
    .email("juan@example.com")
    .telefono("+34 612345678")
    .fechaNacimiento(LocalDate.of(1990, 5, 15))
    .rol("USER")
    .rol("ADMIN")
    .activo(true)
    .build();
```

### Builder con Lombok

```java
// Lombok genera todo el codigo del Builder automaticamente
@Builder
@Getter
@ToString
public class Producto {
    private final String nombre;
    private final String descripcion;

    @Builder.Default  // Valor por defecto
    private final BigDecimal precio = BigDecimal.ZERO;

    @Builder.Default
    private final int stock = 0;

    @Builder.Default
    private final boolean activo = true;

    @Singular  // Permite agregar elementos uno a uno a la coleccion
    private final List<String> categorias;

    @Singular
    private final Map<String, String> atributos;
}

// Uso
Producto producto = Producto.builder()
    .nombre("Laptop HP")
    .descripcion("Laptop 15 pulgadas")
    .precio(new BigDecimal("999.99"))
    .stock(50)
    .categoria("Electronica")      // Singular: agrega uno
    .categoria("Computadoras")     // Singular: agrega otro
    .atributo("color", "negro")    // Singular para Map
    .atributo("peso", "1.8kg")
    .build();
```

### Builder para Queries (Ejemplo Real)

```java
// Builder para construir queries SQL de forma segura
public class QueryBuilder {
    private String table;
    private final List<String> columns = new ArrayList<>();
    private final List<String> conditions = new ArrayList<>();
    private final List<Object> parameters = new ArrayList<>();
    private String orderBy;
    private Integer limit;
    private Integer offset;

    public static QueryBuilder select() {
        return new QueryBuilder();
    }

    public QueryBuilder from(String table) {
        this.table = table;
        return this;
    }

    public QueryBuilder columns(String... cols) {
        columns.addAll(Arrays.asList(cols));
        return this;
    }

    public QueryBuilder where(String condition, Object... params) {
        conditions.add(condition);
        parameters.addAll(Arrays.asList(params));
        return this;
    }

    public QueryBuilder orderBy(String column) {
        this.orderBy = column;
        return this;
    }

    public QueryBuilder limit(int limit) {
        this.limit = limit;
        return this;
    }

    public QueryBuilder offset(int offset) {
        this.offset = offset;
        return this;
    }

    public String build() {
        StringBuilder sql = new StringBuilder("SELECT ");
        sql.append(columns.isEmpty() ? "*" : String.join(", ", columns));
        sql.append(" FROM ").append(table);

        if (!conditions.isEmpty()) {
            sql.append(" WHERE ").append(String.join(" AND ", conditions));
        }
        if (orderBy != null) {
            sql.append(" ORDER BY ").append(orderBy);
        }
        if (limit != null) {
            sql.append(" LIMIT ").append(limit);
        }
        if (offset != null) {
            sql.append(" OFFSET ").append(offset);
        }

        return sql.toString();
    }

    public List<Object> getParameters() {
        return Collections.unmodifiableList(parameters);
    }
}

// Uso
String sql = QueryBuilder.select()
    .columns("id", "nombre", "email")
    .from("usuarios")
    .where("activo = ?", true)
    .where("edad > ?", 18)
    .orderBy("nombre ASC")
    .limit(20)
    .offset(0)
    .build();
// SELECT id, nombre, email FROM usuarios WHERE activo = ? AND edad > ? ORDER BY nombre ASC LIMIT 20 OFFSET 0
```

---

## Singleton

### Proposito

Garantiza que una clase tenga una unica instancia y proporciona un punto de acceso global a ella.

### Advertencia

> En aplicaciones Spring, **rara vez necesitas implementar Singleton manualmente**. Spring gestiona beans como singletons por defecto (`@Scope("singleton")`). Implementar Singleton manualmente es util para librerias o codigo fuera del contenedor de Spring.

### Implementaciones

```java
// === 1. Enum Singleton (Recomendado por Joshua Bloch) ===
// Thread-safe, lazy, resistente a serialization y reflection
public enum AppConfig {
    INSTANCE;

    private final Map<String, String> propiedades = new ConcurrentHashMap<>();

    public void set(String key, String value) {
        propiedades.put(key, value);
    }

    public String get(String key) {
        return propiedades.get(key);
    }

    public String get(String key, String defaultValue) {
        return propiedades.getOrDefault(key, defaultValue);
    }
}

// Uso
AppConfig.INSTANCE.set("db.url", "jdbc:postgresql://localhost:5432/mydb");
String url = AppConfig.INSTANCE.get("db.url");
```

```java
// === 2. Holder Pattern (Bill Pugh) ===
// Lazy initialization, thread-safe sin synchronized
public class DatabaseConnectionPool {

    // Constructor privado
    private DatabaseConnectionPool() {
        // Inicializar pool de conexiones
        System.out.println("Inicializando pool de conexiones...");
    }

    // La clase interna solo se carga cuando se accede por primera vez
    private static class Holder {
        private static final DatabaseConnectionPool INSTANCE = new DatabaseConnectionPool();
    }

    public static DatabaseConnectionPool getInstance() {
        return Holder.INSTANCE;
    }

    public Connection getConnection() {
        // Retornar conexion del pool
        return null;
    }

    // Prevenir clonacion
    @Override
    protected Object clone() throws CloneNotSupportedException {
        throw new CloneNotSupportedException("Singleton no puede ser clonado");
    }
}
```

```java
// === 3. Double-Check Locking ===
// Util cuando necesitas pasar parametros al constructor
public class CacheManager {

    // volatile asegura visibilidad entre hilos
    private static volatile CacheManager instance;

    private final Map<String, Object> cache;
    private final int maxSize;

    private CacheManager(int maxSize) {
        this.maxSize = maxSize;
        this.cache = new ConcurrentHashMap<>(maxSize);
    }

    public static CacheManager getInstance(int maxSize) {
        if (instance == null) {                    // Primera verificacion (sin lock)
            synchronized (CacheManager.class) {
                if (instance == null) {             // Segunda verificacion (con lock)
                    instance = new CacheManager(maxSize);
                }
            }
        }
        return instance;
    }

    public void put(String key, Object value) {
        if (cache.size() >= maxSize) {
            // Eviccion simple: eliminar la primera entrada
            String firstKey = cache.keySet().iterator().next();
            cache.remove(firstKey);
        }
        cache.put(key, value);
    }

    @SuppressWarnings("unchecked")
    public <T> Optional<T> get(String key, Class<T> type) {
        Object value = cache.get(key);
        if (value != null && type.isInstance(value)) {
            return Optional.of((T) value);
        }
        return Optional.empty();
    }
}
```

### Singleton en Spring

```java
// Spring beans son singleton por defecto
@Service  // Singleton automaticamente
public class ProductoService {
    // Spring garantiza una sola instancia en el contenedor
}

// Equivalente explicito
@Service
@Scope("singleton")  // Redundante pero explicito
public class ProductoService { }

// Otros scopes disponibles
@Scope("prototype")    // Nueva instancia cada vez que se inyecta
@Scope("request")      // Una instancia por peticion HTTP
@Scope("session")      // Una instancia por sesion HTTP
```

---

## Prototype

### Proposito

Crear nuevos objetos copiando (clonando) un prototipo existente, evitando el costo de crear desde cero.

### Implementacion

```java
// Interfaz de clonacion (Java ya tiene Cloneable, pero es problematica)
public interface Prototipo<T> {
    T clonar();
}

// Documento con estructura compleja
public class Documento implements Prototipo<Documento> {
    private String titulo;
    private String contenido;
    private List<String> secciones;
    private Map<String, String> metadata;
    private LocalDateTime fechaCreacion;

    public Documento(String titulo, String contenido) {
        this.titulo = titulo;
        this.contenido = contenido;
        this.secciones = new ArrayList<>();
        this.metadata = new HashMap<>();
        this.fechaCreacion = LocalDateTime.now();
    }

    // Constructor de copia (deep copy)
    private Documento(Documento original) {
        this.titulo = original.titulo + " (copia)";
        this.contenido = original.contenido;
        this.secciones = new ArrayList<>(original.secciones);       // Copia
        this.metadata = new HashMap<>(original.metadata);           // Copia
        this.fechaCreacion = LocalDateTime.now();                   // Nuevo timestamp
    }

    @Override
    public Documento clonar() {
        return new Documento(this);
    }

    // Getters y setters...
    public void agregarSeccion(String seccion) { secciones.add(seccion); }
    public void agregarMetadata(String key, String value) { metadata.put(key, value); }
    public String getTitulo() { return titulo; }
    public void setTitulo(String titulo) { this.titulo = titulo; }
}

// Registro de prototipos (cache de templates)
public class RegistroPrototipos {
    private final Map<String, Documento> prototipos = new HashMap<>();

    public void registrar(String nombre, Documento prototipo) {
        prototipos.put(nombre, prototipo);
    }

    public Documento crear(String nombre) {
        Documento prototipo = prototipos.get(nombre);
        if (prototipo == null) {
            throw new IllegalArgumentException("Prototipo no encontrado: " + nombre);
        }
        return prototipo.clonar();
    }
}

// Uso
RegistroPrototipos registro = new RegistroPrototipos();

// Crear un template de contrato
Documento templateContrato = new Documento("Contrato de Servicio", "Contenido base...");
templateContrato.agregarSeccion("Clausulas Generales");
templateContrato.agregarSeccion("Obligaciones");
templateContrato.agregarSeccion("Firmas");
templateContrato.agregarMetadata("tipo", "contrato");
templateContrato.agregarMetadata("version", "2.0");

registro.registrar("contrato", templateContrato);

// Crear documentos a partir del template (sin reconstruir la estructura)
Documento contrato1 = registro.crear("contrato");
contrato1.setTitulo("Contrato - Cliente ABC");

Documento contrato2 = registro.crear("contrato");
contrato2.setTitulo("Contrato - Cliente XYZ");
```

### Prototype en Spring

```java
// Spring Prototype scope: crea una nueva instancia cada vez que se solicita
@Component
@Scope("prototype")
public class ReporteGenerador {
    private final List<String> datos = new ArrayList<>();
    private String titulo;

    public void setTitulo(String titulo) { this.titulo = titulo; }
    public void agregarDato(String dato) { datos.add(dato); }
    public String generar() {
        return titulo + ": " + String.join(", ", datos);
    }
}

// Inyectar un prototype en un singleton requiere cuidado
@Service
public class ReporteService {

    // MAL: siempre inyecta la misma instancia
    // @Autowired ReporteGenerador generador;

    // BIEN: ObjectProvider crea una nueva instancia cada vez
    private final ObjectProvider<ReporteGenerador> generadorProvider;

    public ReporteService(ObjectProvider<ReporteGenerador> generadorProvider) {
        this.generadorProvider = generadorProvider;
    }

    public String crearReporte(String titulo, List<String> datos) {
        ReporteGenerador generador = generadorProvider.getObject();  // Nueva instancia
        generador.setTitulo(titulo);
        datos.forEach(generador::agregarDato);
        return generador.generar();
    }
}
```

---

## Comparativa

| Patron | Cuando Usar | Cuando NO Usar |
|--------|-------------|----------------|
| **Factory Method** | Crear objetos sin acoplar al tipo concreto | Si solo hay una implementacion posible |
| **Abstract Factory** | Familias de objetos relacionados que deben ser consistentes | Si las familias no comparten interfaz |
| **Builder** | Objetos con muchos parametros, especialmente opcionales | Objetos simples con 2-3 campos |
| **Singleton** | Recursos costosos compartidos (pool, cache, config) | Casi siempre: usar DI en su lugar |
| **Prototype** | Crear objetos es costoso y se puede clonar uno existente | Si crear desde cero es igual de rapido |

---

## Ejercicios

### Ejercicio 1: Factory de Procesadores de Pago
1. Crear una interfaz `ProcesadorPago` con metodo `procesar(BigDecimal monto)`.
2. Implementar: `TarjetaProcesador`, `PayPalProcesador`, `TransferenciaProcesador`.
3. Crear un `ProcesadorPagoFactory` que seleccione la implementacion segun un enum `MetodoPago`.
4. Integrar con Spring usando inyeccion de todas las implementaciones.

### Ejercicio 2: Builder de Consultas HTTP
1. Crear un `HttpRequestBuilder` con metodos fluidos para: URL, metodo HTTP, headers, query params, body.
2. Agregar validaciones (URL obligatoria, body solo para POST/PUT).
3. El metodo `build()` debe retornar un `HttpRequest` inmutable.

### Ejercicio 3: Sistema de Templates con Prototype
1. Crear una clase `PlantillaEmail` con campos: asunto, cuerpo, adjuntos, destinatarios.
2. Registrar prototipos: "bienvenida", "recuperacion-password", "factura".
3. Clonar los prototipos y personalizar los datos del destinatario.
4. Verificar que modificar una copia no afecta al prototipo original.
