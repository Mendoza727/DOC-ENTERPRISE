# 06 - Interfaces en Java

## Tabla de contenidos

- [Introduccion](#introduccion)
- [Que es una interfaz](#que-es-una-interfaz)
- [Declaracion e implementacion](#declaracion-e-implementacion)
- [Default Methods (Java 8+)](#default-methods-java-8)
- [Static Methods (Java 8+)](#static-methods-java-8)
- [Private Methods (Java 9+)](#private-methods-java-9)
- [Functional Interfaces](#functional-interfaces)
- [Herencia de interfaces](#herencia-de-interfaces)
- [El problema del diamante](#el-problema-del-diamante)
- [Interfaces del JDK mas importantes](#interfaces-del-jdk-mas-importantes)
- [Ejemplos empresariales con Spring Boot](#ejemplos-empresariales-con-spring-boot)
- [Comparaciones y tablas](#comparaciones-y-tablas)
- [Errores comunes](#errores-comunes)
- [Buenas practicas](#buenas-practicas)
- [Preguntas frecuentes en entrevistas](#preguntas-frecuentes-en-entrevistas)
- [Ejercicios propuestos](#ejercicios-propuestos)
- [Checklist final](#checklist-final)
- [Enlaces oficiales](#enlaces-oficiales)

---

## Introduccion

Una interfaz en Java es un contrato que define **que** debe hacer una clase sin especificar **como** lo hace. Es el mecanismo principal para lograr abstraccion total, polimorfismo y bajo acoplamiento. Desde Java 8, las interfaces evolucionaron significativamente con `default methods`, `static methods` y `private methods`, acercandose a las clases abstractas pero manteniendo su naturaleza contractual.

---

## Que es una interfaz

Una interfaz define un conjunto de metodos que una clase debe implementar. Es un contrato entre la clase y el mundo exterior.

### Caracteristicas

1. Se declara con la palabra clave `interface`.
2. Todos los metodos son implicitamente `public abstract` (excepto `default`, `static` y `private`).
3. Todos los campos son implicitamente `public static final` (constantes).
4. No tiene constructores.
5. No puede ser instanciada.
6. Una clase puede implementar **multiples** interfaces.
7. Una interfaz puede extender **multiples** interfaces.

```mermaid
classDiagram
    class Pagable {
        <<interface>>
        +pagar(BigDecimal monto) void
        +getSaldo() BigDecimal
        +getMetodoPago() String
    }
    class Auditable {
        <<interface>>
        +getCreatedAt() LocalDateTime
        +getUpdatedAt() LocalDateTime
        +getCreatedBy() String
    }
    class CuentaBancaria {
        -String numero
        -BigDecimal saldo
        +pagar(BigDecimal) void
        +getSaldo() BigDecimal
        +getMetodoPago() String
        +getCreatedAt() LocalDateTime
        +getUpdatedAt() LocalDateTime
        +getCreatedBy() String
    }

    Pagable <|.. CuentaBancaria : implements
    Auditable <|.. CuentaBancaria : implements
```

---

## Declaracion e implementacion

### Declarar una interfaz

```java
public interface Almacenable {
    // Constante (implicitamente public static final)
    int MAX_TAMANO_MB = 100;

    // Metodo abstracto (implicitamente public abstract)
    void guardar(String ruta);

    // Metodo abstracto
    byte[] cargar(String ruta);

    // Metodo abstracto
    boolean existe(String ruta);

    // Metodo abstracto
    void eliminar(String ruta);
}
```

### Implementar una interfaz

```java
public class AlmacenamientoLocal implements Almacenable {

    @Override
    public void guardar(String ruta) {
        System.out.println("Guardando en disco local: " + ruta);
        // Logica de escritura en disco
    }

    @Override
    public byte[] cargar(String ruta) {
        System.out.println("Cargando desde disco local: " + ruta);
        return new byte[0]; // Simplificado
    }

    @Override
    public boolean existe(String ruta) {
        return new File(ruta).exists();
    }

    @Override
    public void eliminar(String ruta) {
        new File(ruta).delete();
    }
}

public class AlmacenamientoS3 implements Almacenable {

    private final String bucket;

    public AlmacenamientoS3(String bucket) {
        this.bucket = bucket;
    }

    @Override
    public void guardar(String ruta) {
        System.out.println("Subiendo a S3 bucket " + bucket + ": " + ruta);
        // Logica de subida a AWS S3
    }

    @Override
    public byte[] cargar(String ruta) {
        System.out.println("Descargando de S3: " + ruta);
        return new byte[0];
    }

    @Override
    public boolean existe(String ruta) {
        // Verificar existencia en S3
        return false;
    }

    @Override
    public void eliminar(String ruta) {
        System.out.println("Eliminando de S3: " + ruta);
    }
}
```

### Implementar multiples interfaces

```java
public interface Serializable {
    byte[] serializar();
}

public interface Validable {
    boolean esValido();
    List<String> obtenerErrores();
}

public interface Imprimible {
    void imprimir();
}

// Una clase puede implementar multiples interfaces
public class Factura implements Serializable, Validable, Imprimible {
    private String numero;
    private BigDecimal total;
    private LocalDate fecha;

    @Override
    public byte[] serializar() {
        return ("%s|%s|%s".formatted(numero, total, fecha)).getBytes();
    }

    @Override
    public boolean esValido() {
        return obtenerErrores().isEmpty();
    }

    @Override
    public List<String> obtenerErrores() {
        List<String> errores = new ArrayList<>();
        if (numero == null || numero.isBlank()) errores.add("Numero requerido");
        if (total == null || total.compareTo(BigDecimal.ZERO) <= 0) errores.add("Total invalido");
        if (fecha == null) errores.add("Fecha requerida");
        return errores;
    }

    @Override
    public void imprimir() {
        System.out.println("Factura #%s - $%s - %s".formatted(numero, total, fecha));
    }
}
```

### Uso polimorfico

```java
public class DocumentService {
    // Programar contra la interfaz, no contra la implementacion
    public void guardarDocumento(Almacenable almacenamiento, String ruta, byte[] datos) {
        if (almacenamiento.existe(ruta)) {
            throw new IllegalStateException("El archivo ya existe: " + ruta);
        }
        almacenamiento.guardar(ruta);
    }
}

// El servicio funciona con CUALQUIER implementacion
DocumentService service = new DocumentService();
service.guardarDocumento(new AlmacenamientoLocal(), "/tmp/doc.pdf", datos);
service.guardarDocumento(new AlmacenamientoS3("mi-bucket"), "docs/doc.pdf", datos);
```

---

## Default Methods (Java 8+)

Los default methods permiten agregar metodos con implementacion a una interfaz sin romper las clases que ya la implementan. Fueron introducidos en Java 8 principalmente para evolucionar la API de Collections.

```java
public interface Ordenable<T> {
    int comparar(T otro);

    // Default method: tiene implementacion
    default boolean esMayorQue(T otro) {
        return comparar(otro) > 0;
    }

    default boolean esMenorQue(T otro) {
        return comparar(otro) < 0;
    }

    default boolean esIgualA(T otro) {
        return comparar(otro) == 0;
    }
}

public class Precio implements Ordenable<Precio> {
    private final BigDecimal valor;

    public Precio(BigDecimal valor) {
        this.valor = valor;
    }

    @Override
    public int comparar(Precio otro) {
        return this.valor.compareTo(otro.valor);
    }

    // esMayorQue(), esMenorQue() y esIgualA() ya estan disponibles
    // Se pueden sobreescribir si se necesita comportamiento diferente
}
```

### Cuando usar default methods

- **Evolucion de API**: agregar nuevos metodos a interfaces existentes sin romper implementaciones.
- **Metodos de conveniencia**: metodos que se pueden implementar en terminos de otros metodos de la interfaz.
- **Mixin de comportamiento**: agregar funcionalidad comun a clases sin relacion de herencia.

```java
public interface Logeable {
    // Default method como mixin: cualquier clase que implemente esta interfaz
    // obtiene capacidad de logging sin herencia
    default void logInfo(String mensaje) {
        System.out.println("[INFO] [%s] %s".formatted(
            this.getClass().getSimpleName(), mensaje));
    }

    default void logError(String mensaje, Exception e) {
        System.err.println("[ERROR] [%s] %s: %s".formatted(
            this.getClass().getSimpleName(), mensaje, e.getMessage()));
    }
}

public class PedidoService implements Logeable {
    public void procesarPedido(String pedidoId) {
        logInfo("Procesando pedido: " + pedidoId);
        // logica...
        logInfo("Pedido procesado exitosamente");
    }
}
```

---

## Static Methods (Java 8+)

Los metodos estaticos en interfaces son metodos de utilidad que pertenecen a la interfaz, no a las instancias.

```java
public interface Validador<T> {
    boolean esValido(T objeto);
    String getMensajeError();

    // Static factory methods
    static <T> Validador<T> noNulo() {
        return new Validador<>() {
            @Override
            public boolean esValido(T objeto) { return objeto != null; }

            @Override
            public String getMensajeError() { return "El valor no puede ser nulo"; }
        };
    }

    static Validador<String> noVacio() {
        return new Validador<>() {
            @Override
            public boolean esValido(String texto) {
                return texto != null && !texto.isBlank();
            }

            @Override
            public String getMensajeError() { return "El texto no puede estar vacio"; }
        };
    }

    static Validador<String> longitudMinima(int min) {
        return new Validador<>() {
            @Override
            public boolean esValido(String texto) {
                return texto != null && texto.length() >= min;
            }

            @Override
            public String getMensajeError() {
                return "La longitud minima es " + min;
            }
        };
    }

    // Composicion de validadores
    default Validador<T> y(Validador<T> otro) {
        Validador<T> actual = this;
        return new Validador<>() {
            @Override
            public boolean esValido(T objeto) {
                return actual.esValido(objeto) && otro.esValido(objeto);
            }

            @Override
            public String getMensajeError() {
                if (!actual.esValido(null)) return actual.getMensajeError();
                return otro.getMensajeError();
            }
        };
    }
}

// Uso
Validador<String> validadorNombre = Validador.<String>noNulo()
    .y(Validador.noVacio())
    .y(Validador.longitudMinima(3));

validadorNombre.esValido("Ana");    // true
validadorNombre.esValido("");       // false
validadorNombre.esValido(null);     // false
```

### Diferencias con default methods

| Aspecto | Default Method | Static Method |
|---------|:--------------:|:-------------:|
| Se hereda | SI | NO |
| Se sobreescribe | SI | NO |
| Acceso | Mediante instancia | Mediante interfaz: `Interfaz.metodo()` |
| Puede acceder a `this` | SI | NO |
| Uso tipico | Comportamiento comun | Fabricas, utilidades |

---

## Private Methods (Java 9+)

Los metodos privados en interfaces permiten extraer logica comun entre default methods sin exponerla.

```java
public interface DataProcessor {

    void process(String data);

    default void processWithLogging(String data) {
        logStart(data);
        process(data);
        logEnd(data);
    }

    default void processBatch(List<String> dataList) {
        for (String data : dataList) {
            logStart(data);
            process(data);
            logEnd(data);
        }
    }

    // Metodo privado: extrae logica comun de los default methods
    private void logStart(String data) {
        System.out.println("[START] Procesando: " + data);
    }

    private void logEnd(String data) {
        System.out.println("[END] Procesado: " + data);
    }

    // Metodo privado estatico: para logica comun en metodos estaticos
    private static String sanitize(String input) {
        return input.trim().toLowerCase();
    }
}
```

---

## Functional Interfaces

Una **interfaz funcional** es una interfaz que tiene exactamente **un metodo abstracto**. Son la base de las expresiones lambda y los method references en Java.

### Declaracion

```java
@FunctionalInterface // Anotacion opcional pero recomendada
public interface Transformador<T, R> {
    R transformar(T input);

    // Los default y static methods NO cuentan como metodos abstractos
    default <V> Transformador<T, V> yLuego(Transformador<R, V> despues) {
        return input -> despues.transformar(this.transformar(input));
    }
}
```

### Uso con lambdas

```java
// Sin lambda (clase anonima)
Transformador<String, Integer> longitud = new Transformador<>() {
    @Override
    public Integer transformar(String input) {
        return input.length();
    }
};

// Con lambda (mucho mas conciso)
Transformador<String, Integer> longitud = input -> input.length();

// Con method reference
Transformador<String, Integer> longitud = String::length;

// Composicion
Transformador<String, String> mayusculas = String::toUpperCase;
Transformador<String, Integer> longitudMayusculas = mayusculas.yLuego(String::length);
```

### Interfaces funcionales del JDK (java.util.function)

| Interfaz | Metodo abstracto | Descripcion | Ejemplo |
|----------|-----------------|-------------|---------|
| `Predicate<T>` | `boolean test(T t)` | Evalua una condicion | `s -> s.isEmpty()` |
| `Function<T,R>` | `R apply(T t)` | Transforma T en R | `s -> s.length()` |
| `Consumer<T>` | `void accept(T t)` | Consume un valor | `s -> System.out.println(s)` |
| `Supplier<T>` | `T get()` | Produce un valor | `() -> new ArrayList<>()` |
| `UnaryOperator<T>` | `T apply(T t)` | Transforma T en T | `s -> s.toUpperCase()` |
| `BinaryOperator<T>` | `T apply(T a, T b)` | Combina dos T | `(a, b) -> a + b` |
| `BiFunction<T,U,R>` | `R apply(T t, U u)` | Transforma T,U en R | `(s, i) -> s.repeat(i)` |
| `BiPredicate<T,U>` | `boolean test(T t, U u)` | Evalua dos valores | `(s, i) -> s.length() > i` |

```java
// Ejemplos practicos con las interfaces funcionales del JDK
List<String> nombres = List.of("Ana", "Pedro", "Maria", "Juan", "Lucia");

// Predicate: filtrar
Predicate<String> nombreCorto = nombre -> nombre.length() <= 4;
List<String> cortos = nombres.stream().filter(nombreCorto).toList();
// [Ana, Juan]

// Function: transformar
Function<String, String> saludar = nombre -> "Hola, " + nombre;
List<String> saludos = nombres.stream().map(saludar).toList();
// [Hola, Ana, Hola, Pedro, ...]

// Consumer: ejecutar accion
Consumer<String> imprimir = nombre -> System.out.println("-> " + nombre);
nombres.forEach(imprimir);

// Supplier: producir valores
Supplier<List<String>> listaVacia = ArrayList::new;
List<String> nueva = listaVacia.get();

// Composicion de funciones
Function<String, String> upper = String::toUpperCase;
Function<String, String> exclamar = s -> s + "!";
Function<String, String> upperYExclamar = upper.andThen(exclamar);
System.out.println(upperYExclamar.apply("hola")); // HOLA!
```

---

## Herencia de interfaces

Las interfaces pueden extender otras interfaces usando `extends`. A diferencia de las clases, una interfaz puede extender **multiples** interfaces.

```java
public interface Leible {
    String leer();
}

public interface Escribible {
    void escribir(String contenido);
}

// Interfaz que extiende multiples interfaces
public interface LectoEscritura extends Leible, Escribible {
    void cerrar();
}

// La clase debe implementar todos los metodos de todas las interfaces
public class Archivo implements LectoEscritura {
    private StringBuilder contenido = new StringBuilder();

    @Override
    public String leer() {
        return contenido.toString();
    }

    @Override
    public void escribir(String contenido) {
        this.contenido.append(contenido);
    }

    @Override
    public void cerrar() {
        System.out.println("Archivo cerrado");
    }
}
```

---

## El problema del diamante

Cuando una clase implementa dos interfaces que tienen un default method con la misma firma, se produce un conflicto.

```mermaid
flowchart TD
    A[InterfazA<br/>default void saludar]
    B[InterfazB<br/>default void saludar]
    C[MiClase implements A, B<br/>Conflicto: cual saludar usar?]

    A --> C
    B --> C
```

### Resolucion

```java
public interface InterfazA {
    default void saludar() {
        System.out.println("Hola desde A");
    }
}

public interface InterfazB {
    default void saludar() {
        System.out.println("Hola desde B");
    }
}

// ERROR si no resuelves el conflicto
public class MiClase implements InterfazA, InterfazB {

    // OBLIGATORIO: sobreescribir el metodo para resolver la ambiguedad
    @Override
    public void saludar() {
        // Opcion 1: implementacion propia
        System.out.println("Hola desde MiClase");

        // Opcion 2: elegir una de las interfaces
        InterfazA.super.saludar(); // Llama al default de InterfazA

        // Opcion 3: llamar a ambas
        InterfazA.super.saludar();
        InterfazB.super.saludar();
    }
}
```

### Reglas de resolucion

1. **Clase siempre gana**: si la clase concreta o la superclase tiene el metodo, gana sobre el default de la interfaz.
2. **Interfaz mas especifica gana**: si `InterfazB extends InterfazA` y ambas tienen el default, gana `InterfazB`.
3. **Conflicto**: si no aplica ninguna de las reglas anteriores, la clase **debe** resolver explicitamente.

---

## Interfaces del JDK mas importantes

| Interfaz | Paquete | Proposito | Metodo clave |
|----------|---------|-----------|--------------|
| `Comparable<T>` | `java.lang` | Orden natural | `compareTo(T)` |
| `Iterable<T>` | `java.lang` | Permitir for-each | `iterator()` |
| `Runnable` | `java.lang` | Tarea sin retorno | `run()` |
| `Callable<V>` | `java.util.concurrent` | Tarea con retorno | `call()` |
| `Serializable` | `java.io` | Marcador de serializacion | (ninguno) |
| `AutoCloseable` | `java.lang` | Cierre automatico (try) | `close()` |
| `Cloneable` | `java.lang` | Marcador de clonacion | (ninguno) |
| `List<E>` | `java.util` | Lista ordenada | Multiples |
| `Map<K,V>` | `java.util` | Clave-valor | Multiples |
| `Stream<T>` | `java.util.stream` | Procesamiento funcional | Multiples |
| `Comparator<T>` | `java.util` | Orden personalizado | `compare(T,T)` |

### Ejemplo: Comparable vs Comparator

```java
// Comparable: la clase define su propio orden natural
public class Empleado implements Comparable<Empleado> {
    private String nombre;
    private double salario;

    @Override
    public int compareTo(Empleado otro) {
        return Double.compare(this.salario, otro.salario); // Orden por salario
    }
}

// Comparator: orden externo, flexible, multiples criterios
Comparator<Empleado> porNombre = Comparator.comparing(Empleado::getNombre);
Comparator<Empleado> porSalarioDesc = Comparator.comparing(Empleado::getSalario).reversed();
Comparator<Empleado> porNombreYSalario = porNombre.thenComparing(porSalarioDesc);

List<Empleado> empleados = new ArrayList<>(/* ... */);
empleados.sort(porNombreYSalario);
```

---

## Ejemplos empresariales con Spring Boot

### Servicio con interfaz (DI por contrato)

```java
// Interfaz del contrato
public interface ProductoService {
    ProductoDTO crear(CrearProductoDTO dto);
    ProductoDTO buscarPorId(Long id);
    List<ProductoDTO> listarTodos();
    ProductoDTO actualizar(Long id, ActualizarProductoDTO dto);
    void eliminar(Long id);
}

// Implementacion concreta
@Service
public class ProductoServiceImpl implements ProductoService {

    private final ProductoRepository repository;
    private final ProductoMapper mapper;

    public ProductoServiceImpl(ProductoRepository repository, ProductoMapper mapper) {
        this.repository = repository;
        this.mapper = mapper;
    }

    @Override
    @Transactional
    public ProductoDTO crear(CrearProductoDTO dto) {
        Producto producto = mapper.toEntity(dto);
        Producto guardado = repository.save(producto);
        return mapper.toDto(guardado);
    }

    @Override
    @Transactional(readOnly = true)
    public ProductoDTO buscarPorId(Long id) {
        Producto producto = repository.findById(id)
            .orElseThrow(() -> new RecursoNoEncontradoException("Producto", id));
        return mapper.toDto(producto);
    }

    @Override
    @Transactional(readOnly = true)
    public List<ProductoDTO> listarTodos() {
        return repository.findAll().stream()
            .map(mapper::toDto)
            .toList();
    }

    @Override
    @Transactional
    public ProductoDTO actualizar(Long id, ActualizarProductoDTO dto) {
        Producto producto = repository.findById(id)
            .orElseThrow(() -> new RecursoNoEncontradoException("Producto", id));
        mapper.actualizarEntidad(dto, producto);
        return mapper.toDto(repository.save(producto));
    }

    @Override
    @Transactional
    public void eliminar(Long id) {
        if (!repository.existsById(id)) {
            throw new RecursoNoEncontradoException("Producto", id);
        }
        repository.deleteById(id);
    }
}
```

### Strategy Pattern con inyeccion

```java
// Interfaz de estrategia de descuento
public interface EstrategiaDescuento {
    BigDecimal aplicar(BigDecimal precioOriginal, int cantidad);
    String getNombre();
    boolean aplica(Pedido pedido);
}

@Component
public class DescuentoVIP implements EstrategiaDescuento {
    @Override
    public BigDecimal aplicar(BigDecimal precio, int cantidad) {
        return precio.multiply(new BigDecimal("0.85")); // 15% descuento
    }

    @Override
    public String getNombre() { return "VIP"; }

    @Override
    public boolean aplica(Pedido pedido) {
        return pedido.getCliente().esVIP();
    }
}

@Component
public class DescuentoVolumen implements EstrategiaDescuento {
    @Override
    public BigDecimal aplicar(BigDecimal precio, int cantidad) {
        if (cantidad >= 100) return precio.multiply(new BigDecimal("0.80"));
        if (cantidad >= 50) return precio.multiply(new BigDecimal("0.90"));
        return precio;
    }

    @Override
    public String getNombre() { return "Volumen"; }

    @Override
    public boolean aplica(Pedido pedido) {
        return pedido.getCantidadTotal() >= 50;
    }
}

// Servicio que usa las estrategias polimorficamente
@Service
public class PrecioService {

    private final List<EstrategiaDescuento> estrategias;

    public PrecioService(List<EstrategiaDescuento> estrategias) {
        this.estrategias = estrategias; // Spring inyecta TODAS las implementaciones
    }

    public BigDecimal calcularPrecioFinal(Pedido pedido) {
        BigDecimal precio = pedido.getPrecioBase();

        // Aplica la primera estrategia que corresponda
        for (EstrategiaDescuento estrategia : estrategias) {
            if (estrategia.aplica(pedido)) {
                precio = estrategia.aplicar(precio, pedido.getCantidadTotal());
                break;
            }
        }

        return precio;
    }
}
```

### Interfaz funcional como callback

```java
@FunctionalInterface
public interface ResultadoCallback<T> {
    void onCompleto(T resultado);

    default ResultadoCallback<T> yTambien(ResultadoCallback<T> otro) {
        return resultado -> {
            this.onCompleto(resultado);
            otro.onCompleto(resultado);
        };
    }
}

@Service
public class ProcesamientoService {

    public void procesarAsync(String datos, ResultadoCallback<String> callback) {
        CompletableFuture.supplyAsync(() -> {
            // Procesamiento largo...
            return "Resultado de: " + datos;
        }).thenAccept(callback::onCompleto);
    }
}

// Uso con lambda
procesamientoService.procesarAsync("datos",
    resultado -> System.out.println("Completado: " + resultado));

// Composicion de callbacks
ResultadoCallback<String> logear = r -> log.info("Resultado: {}", r);
ResultadoCallback<String> notificar = r -> emailService.enviar("admin@app.com", r);
ResultadoCallback<String> completo = logear.yTambien(notificar);
```

---

## Comparaciones y tablas

### Interfaz vs Clase Abstracta (resumen definitivo)

| Aspecto | Interfaz | Clase Abstracta |
|---------|----------|----------------|
| Palabra clave | `interface` | `abstract class` |
| Herencia multiple | SI (multiples interfaces) | NO (una sola clase) |
| Campos de instancia | NO (solo constantes) | SI |
| Constructores | NO | SI |
| Metodos abstractos | SI | SI |
| Metodos concretos | SI (`default`) | SI |
| Metodos `private` | SI (Java 9+) | SI |
| Metodos `static` | SI (Java 8+) | SI |
| Estado mutable | NO | SI |
| Uso principal | Contrato, capacidad | Base comun, plantilla |
| Relacion semantica | "puede hacer" | "es un" |

### Evolucion de interfaces en Java

| Version | Caracteristica agregada |
|---------|------------------------|
| Java 1.0 | Interfaces basicas (metodos abstractos, constantes) |
| Java 8 | `default methods`, `static methods`, `@FunctionalInterface` |
| Java 9 | `private methods`, `private static methods` |
| Java 14 | Records pueden implementar interfaces |
| Java 17 | Sealed interfaces |

---

## Errores comunes

### 1. Campos no son de instancia

```java
public interface MiInterfaz {
    int contador = 0; // Es public static final, NO un campo de instancia

    // MAL: intentar modificar
    default void incrementar() {
        // contador++; // ERROR: contador es final
    }
}
```

### 2. No resolver conflicto de default methods

```java
public interface A {
    default void metodo() { System.out.println("A"); }
}

public interface B {
    default void metodo() { System.out.println("B"); }
}

// ERROR de compilacion si no sobreescribes metodo()
public class C implements A, B {
    // OBLIGATORIO resolver el conflicto
    @Override
    public void metodo() {
        A.super.metodo(); // o B.super.metodo()
    }
}
```

### 3. Interfaces demasiado grandes (fat interface)

```java
// MAL: interfaz con demasiados metodos (viola ISP - Interface Segregation Principle)
public interface SuperServicio {
    void crear();
    void leer();
    void actualizar();
    void eliminar();
    void exportarPDF();
    void exportarCSV();
    void enviarEmail();
    void generarReporte();
    void auditar();
}

// BIEN: segregar en interfaces especificas
public interface CrudOperaciones<T> {
    T crear(T entidad);
    T leer(Long id);
    T actualizar(T entidad);
    void eliminar(Long id);
}

public interface Exportable {
    byte[] exportarPDF();
    byte[] exportarCSV();
}

public interface Notificable {
    void enviarEmail(String destinatario, String mensaje);
}
```

### 4. Usar interfaz cuando se necesita clase abstracta

```java
// MAL: forzar estado compartido a traves de interfaz
public interface ConTimestamp {
    // No puedes tener campos de instancia
    // Cada implementacion debe repetir el codigo
    LocalDateTime getCreatedAt();
    LocalDateTime getUpdatedAt();
}

// BIEN: usar clase abstracta para estado compartido
public abstract class EntidadAuditable {
    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;

    // Logica comun con estado
}
```

### 5. No usar @FunctionalInterface

```java
// Sin la anotacion, alguien podria agregar otro metodo abstracto
public interface Procesador<T> {
    T procesar(T input);
    // void otro(T x); // Sin @FunctionalInterface, esto compila y rompe las lambdas
}

// CON la anotacion, el compilador previene el error
@FunctionalInterface
public interface Procesador<T> {
    T procesar(T input);
    // void otro(T x); // ERROR de compilacion: no es funcional
}
```

---

## Buenas practicas

1. **Programar contra interfaces, no implementaciones**: `List<String>` en vez de `ArrayList<String>`.
2. **Principio de Segregacion de Interfaces (ISP)**: muchas interfaces pequenas son mejor que una grande.
3. **Usar `@FunctionalInterface`** cuando la interfaz es funcional.
4. **Default methods para evolucion, no para herencia multiple**: no abuses de los default methods para simular herencia multiple.
5. **Nombrar interfaces descriptivamente**: usar adjetivos o capacidades (`Serializable`, `Comparable`, `Iterable`) o sustantivos de servicio (`UserRepository`, `PaymentGateway`).
6. **No usar prefijo "I"**: en Java la convencion NO es `IUserService`. Es `UserService` (interfaz) y `UserServiceImpl` (implementacion).
7. **Preferir interfaces funcionales del JDK** (`Predicate`, `Function`, etc.) antes de crear las tuyas.
8. **Documentar el contrato**: usar Javadoc para explicar pre-condiciones, post-condiciones y excepciones.
9. **Considerar sealed interfaces** (Java 17+) cuando el conjunto de implementaciones es finito y conocido.
10. **Las interfaces marker (sin metodos)** son un anti-patron; usa anotaciones en su lugar.

---

## Preguntas frecuentes en entrevistas

### 1. "Puede una interfaz tener un constructor?"

No. Las interfaces no pueden tener constructores. No tienen estado de instancia que inicializar.

### 2. "Que es una marker interface?"

Es una interfaz sin metodos que "marca" una clase con una capacidad. Ejemplo: `Serializable`, `Cloneable`. En la practica moderna, se prefiere usar anotaciones para este proposito.

### 3. "Cual es la diferencia entre Comparable y Comparator?"

| Aspecto | `Comparable<T>` | `Comparator<T>` |
|---------|:---------------:|:----------------:|
| Metodo | `compareTo(T)` | `compare(T, T)` |
| Donde se implementa | En la clase del objeto | En una clase separada |
| Cuantos ordenes | 1 (orden natural) | Multiples (ordenes personalizados) |
| Uso | `Collections.sort(lista)` | `lista.sort(comparator)` |

### 4. "Pueden las interfaces tener metodos `static`?"

Si, desde Java 8. Se invocan como `MiInterfaz.miMetodoEstatico()`. No se heredan a las clases implementadoras.

### 5. "Por que Java no permite herencia multiple de clases pero si de interfaces?"

El problema de la herencia multiple de clases es la **ambiguedad de estado**: si dos superclases tienen el mismo campo, cual se hereda? Las interfaces no tienen estado de instancia, asi que el problema no existe. El unico conflicto posible (default methods) se resuelve obligando a la clase a resolverlo explicitamente.

### 6. "Que cambio en las interfaces desde Java 8?"

Java 8 agrego `default methods` y `static methods`. Java 9 agrego `private methods`. Esto transformo las interfaces de simples contratos a mecanismos que pueden proporcionar implementaciones parciales, acercandose a las clases abstractas pero sin estado.

---

## Ejercicios propuestos

### Nivel basico

1. **Interfaz Figurable**: Crea una interfaz con `calcularArea()` y `calcularPerimetro()`. Agrega un default method `describir()` que use los otros metodos. Implementa con `Circulo`, `Cuadrado`.

2. **Interfaz funcional**: Crea una interfaz funcional `Transformador<T,R>` y usala con lambdas para transformar una lista de strings: a mayusculas, a longitud, a primera letra.

### Nivel intermedio

3. **Sistema de plugins**: Crea una interfaz `Plugin` con metodos `inicializar()`, `ejecutar()` y `detener()`, mas un default method `getVersion()`. Implementa `PluginLog`, `PluginCache`, `PluginMetricas`. Crea un `PluginManager` que los gestione.

4. **Composicion de Predicates**: Crea un filtro de productos usando `Predicate<Producto>` compuestos. Combina con `.and()`, `.or()`, `.negate()` para filtrar por precio, categoria y stock.

### Nivel avanzado

5. **Mini ORM con interfaces funcionales**: Crea una interfaz `RowMapper<T>` (funcional) que convierta un `ResultSet` a un objeto. Usa lambdas para mapear diferentes entidades. Crea un `QueryExecutor` que acepte `RowMapper`.

6. **Event bus con interfaces**: Implementa un sistema de eventos donde `EventListener<T>` es una interfaz funcional. Crea un `EventBus` que registre listeners y despache eventos polimorficamente.

---

## Checklist final

- [ ] Se declarar e implementar interfaces
- [ ] Entiendo que los campos de interfaces son implicitamente `public static final`
- [ ] Se usar `default methods` y entiendo cuando son apropiados
- [ ] Conozco los `static methods` en interfaces
- [ ] Entiendo los `private methods` (Java 9+)
- [ ] Se que es una interfaz funcional y como usarla con lambdas
- [ ] Conozco las interfaces funcionales del JDK (`Predicate`, `Function`, `Consumer`, `Supplier`)
- [ ] Se resolver conflictos de default methods (problema del diamante)
- [ ] Aplico el principio de segregacion de interfaces (ISP)
- [ ] Programo contra interfaces, no contra implementaciones

---

## Enlaces oficiales

- [Interfaces - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/java/IandI/createinterface.html)
- [Default Methods - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/java/IandI/defaultmethods.html)
- [Functional Interfaces - java.util.function](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/function/package-summary.html)
- [Java Language Specification - Interfaces](https://docs.oracle.com/javase/specs/jls/se21/html/jls-9.html)
- [Effective Java, Item 20: Prefer interfaces to abstract classes](https://www.oreilly.com/library/view/effective-java/9780134686097/)
- [Effective Java, Item 21: Design interfaces for posterity](https://www.oreilly.com/library/view/effective-java/9780134686097/)
