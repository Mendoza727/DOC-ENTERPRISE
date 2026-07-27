# Java 21 Cheatsheet

## Tipos de Datos Primitivos

| Tipo | Tamano | Rango | Default | Wrapper |
|------|--------|-------|---------|---------|
| `byte` | 8 bits | -128 a 127 | 0 | Byte |
| `short` | 16 bits | -32,768 a 32,767 | 0 | Short |
| `int` | 32 bits | -2^31 a 2^31-1 | 0 | Integer |
| `long` | 64 bits | -2^63 a 2^63-1 | 0L | Long |
| `float` | 32 bits | IEEE 754 | 0.0f | Float |
| `double` | 64 bits | IEEE 754 | 0.0d | Double |
| `char` | 16 bits | Unicode 0-65535 | '\u0000' | Character |
| `boolean` | 1 bit | true/false | false | Boolean |

## Variables y Constantes

```java
// Variables locales con tipo explicito
String nombre = "Java";
int version = 21;

// Variables locales con var (Java 10+)
var lista = new ArrayList<String>();  // Tipo inferido: ArrayList<String>
var mapa = Map.of("key", "value");    // Tipo inferido: Map<String, String>

// Constantes
final int MAX_INTENTOS = 3;
static final String APP_NAME = "MiApp";

// Variables sin asignar
int x;       // Compila, pero no se puede usar antes de asignar
// var y;    // ERROR: var necesita inicializacion
```

## Records (Java 16+)

```java
// Record = clase inmutable con constructor, getters, equals, hashCode, toString
public record Punto(double x, double y) {}

// Record con validacion
public record Email(String valor) {
    public Email {  // Constructor compacto
        if (!valor.contains("@")) throw new IllegalArgumentException("Email invalido");
        valor = valor.toLowerCase();
    }

    // Metodos adicionales
    public String dominio() { return valor.substring(valor.indexOf('@') + 1); }
}

// Uso
var email = new Email("User@Gmail.com");
email.valor();    // "user@gmail.com" (normalizado)
email.dominio();  // "gmail.com"
```

## Sealed Classes (Java 17+)

```java
// Sealed: restringe que clases pueden extender/implementar
public sealed interface Forma permits Circulo, Rectangulo, Triangulo {}

public record Circulo(double radio) implements Forma {}
public record Rectangulo(double ancho, double alto) implements Forma {}
public record Triangulo(double base, double altura) implements Forma {}

// Uso con pattern matching
double area = switch (forma) {
    case Circulo c -> Math.PI * c.radio() * c.radio();
    case Rectangulo r -> r.ancho() * r.alto();
    case Triangulo t -> t.base() * t.altura() / 2;
};
```

## Pattern Matching (Java 21)

```java
// instanceof con pattern matching
if (obj instanceof String s && s.length() > 5) {
    System.out.println(s.toUpperCase());
}

// Switch con pattern matching
String describir(Object obj) {
    return switch (obj) {
        case Integer i when i > 0 -> "Positivo: " + i;
        case Integer i            -> "Negativo o cero: " + i;
        case String s             -> "Texto: " + s;
        case null                 -> "Nulo";
        default                   -> "Tipo: " + obj.getClass().getSimpleName();
    };
}

// Switch con record patterns
record Punto(int x, int y) {}
String ubicacion(Object obj) {
    return switch (obj) {
        case Punto(var x, var y) when x == 0 && y == 0 -> "Origen";
        case Punto(var x, var y) when x == 0 -> "Eje Y";
        case Punto(var x, var y) when y == 0 -> "Eje X";
        case Punto(var x, var y) -> "(%d, %d)".formatted(x, y);
        default -> "No es un punto";
    };
}
```

## Text Blocks (Java 15+)

```java
// Multilinea con indentacion automatica
String json = """
    {
        "nombre": "Java",
        "version": 21,
        "features": ["records", "sealed", "virtual-threads"]
    }
    """;

// Con interpolacion usando formatted
String html = """
    <html>
        <body>
            <h1>Hola, %s</h1>
            <p>Version: %d</p>
        </body>
    </html>
    """.formatted(nombre, version);
```

## Colecciones

```java
// Colecciones inmutables (Java 9+)
List<String> lista = List.of("a", "b", "c");
Set<Integer> set = Set.of(1, 2, 3);
Map<String, Integer> mapa = Map.of("uno", 1, "dos", 2);

// Map con mas de 10 entradas
Map<String, Integer> mapaGrande = Map.ofEntries(
    Map.entry("uno", 1),
    Map.entry("dos", 2)
);

// Colecciones mutables
var listaMutable = new ArrayList<>(List.of("a", "b"));
var setMutable = new HashSet<>(Set.of(1, 2));
var mapaMutable = new HashMap<>(Map.of("k", "v"));

// Copias inmutables
List<String> copia = List.copyOf(listaMutable);
```

## Streams

```java
// Crear streams
Stream<String> s1 = Stream.of("a", "b", "c");
Stream<Integer> s2 = Stream.iterate(0, n -> n + 2).limit(10); // 0,2,4,...18
IntStream rango = IntStream.range(1, 11);  // 1 a 10

// Operaciones intermedias (lazy)
lista.stream()
    .filter(s -> s.length() > 3)        // Filtrar
    .map(String::toUpperCase)           // Transformar
    .distinct()                          // Eliminar duplicados
    .sorted()                            // Ordenar
    .peek(System.out::println)          // Debug (no para produccion)
    .limit(5)                            // Limitar resultados
    .skip(2);                            // Saltar primeros N

// Operaciones terminales
long count = stream.count();
Optional<String> first = stream.findFirst();
boolean any = stream.anyMatch(s -> s.startsWith("A"));
String joined = stream.collect(Collectors.joining(", "));
List<String> list = stream.toList();  // Java 16+
Map<String, List<T>> grouped = stream.collect(Collectors.groupingBy(T::getCategoria));

// Collectors utiles
Collectors.toList()                              // Lista
Collectors.toSet()                               // Set
Collectors.toMap(T::getKey, T::getValue)        // Mapa
Collectors.joining(", ")                         // String
Collectors.groupingBy(T::getGrupo)              // Agrupar
Collectors.partitioningBy(T::isActivo)          // Particionar (true/false)
Collectors.counting()                            // Contar
Collectors.summarizingInt(T::getEdad)           // Estadisticas
Collectors.toUnmodifiableList()                 // Lista inmutable
```

## Optional

```java
// Crear
Optional<String> opt1 = Optional.of("valor");        // Nunca null
Optional<String> opt2 = Optional.ofNullable(valor);   // Puede ser null
Optional<String> opt3 = Optional.empty();              // Vacio

// Consumir
opt.ifPresent(v -> System.out.println(v));
opt.ifPresentOrElse(v -> usar(v), () -> sinValor());

// Obtener valor
String val = opt.orElse("default");
String val = opt.orElseGet(() -> calcularDefault());
String val = opt.orElseThrow(() -> new NotFoundException("No encontrado"));

// Transformar
Optional<Integer> longitud = opt.map(String::length);
Optional<String> upper = opt.filter(s -> s.length() > 3).map(String::toUpperCase);

// Encadenar
Optional<String> result = opt
    .filter(s -> !s.isBlank())
    .map(String::trim)
    .or(() -> Optional.of("fallback"));  // Java 9+
```

## Virtual Threads (Java 21)

```java
// Crear virtual thread
Thread.startVirtualThread(() -> {
    System.out.println("Hola desde virtual thread");
});

// Con executor
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -> tarea1());
    executor.submit(() -> tarea2());
}

// Thread.Builder
Thread vt = Thread.ofVirtual()
    .name("mi-virtual-thread")
    .start(() -> hacerAlgo());

// Structured Concurrency (Preview en Java 21)
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    var tarea1 = scope.fork(() -> obtenerDatos());
    var tarea2 = scope.fork(() -> obtenerOtrosDatos());
    scope.join();
    scope.throwIfFailed();
    return combinar(tarea1.get(), tarea2.get());
}
```

## Excepciones

```java
// Try-with-resources (auto-close)
try (var reader = new BufferedReader(new FileReader("file.txt"));
     var writer = new BufferedWriter(new FileWriter("out.txt"))) {
    String linea;
    while ((linea = reader.readLine()) != null) {
        writer.write(linea);
    }
} catch (IOException e) {
    logger.error("Error de IO", e);
}

// Multi-catch
try {
    // ...
} catch (IOException | SQLException e) {
    logger.error("Error", e);
}

// Excepciones custom
public class PedidoNoEncontradoException extends RuntimeException {
    public PedidoNoEncontradoException(Long id) {
        super("Pedido no encontrado: " + id);
    }
}
```

## Fechas y Horas (java.time)

```java
// Tipos principales
LocalDate fecha = LocalDate.now();                    // 2024-03-15
LocalTime hora = LocalTime.now();                     // 14:30:15.123
LocalDateTime fechaHora = LocalDateTime.now();        // 2024-03-15T14:30:15
ZonedDateTime conZona = ZonedDateTime.now(ZoneId.of("America/Bogota"));
Instant instante = Instant.now();                     // UTC timestamp

// Crear
LocalDate cumple = LocalDate.of(1990, Month.JANUARY, 15);

// Operaciones
LocalDate manana = fecha.plusDays(1);
LocalDate mesAnterior = fecha.minusMonths(1);
Period diferencia = Period.between(fecha1, fecha2);
Duration duracion = Duration.between(hora1, hora2);

// Formatear
DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm");
String texto = fechaHora.format(fmt);
LocalDateTime parsed = LocalDateTime.parse("15/03/2024 14:30", fmt);

// Comparar
boolean despues = fecha1.isAfter(fecha2);
boolean antes = fecha1.isBefore(fecha2);
```

## Interfaces Funcionales Comunes

| Interfaz | Metodo | Entrada | Salida | Uso |
|----------|--------|---------|--------|-----|
| `Predicate<T>` | `test(T)` | T | boolean | Filtrar |
| `Function<T,R>` | `apply(T)` | T | R | Transformar |
| `Consumer<T>` | `accept(T)` | T | void | Consumir |
| `Supplier<T>` | `get()` | - | T | Producir |
| `BiFunction<T,U,R>` | `apply(T,U)` | T, U | R | Transformar 2 args |
| `UnaryOperator<T>` | `apply(T)` | T | T | Transformar mismo tipo |
| `Comparator<T>` | `compare(T,T)` | T, T | int | Comparar |

## Utilidades

```java
// Objects
Objects.requireNonNull(obj, "No puede ser null");
Objects.equals(a, b);         // Null-safe equals
Objects.hash(a, b, c);       // Hash code de multiples objetos

// String
"  hello  ".strip();          // "hello" (Unicode-aware, Java 11+)
"hello".repeat(3);            // "hellohellohello"
"hello".isBlank();            // false
"a,b,c".split(",");          // ["a", "b", "c"]
String.join("-", list);       // "a-b-c"

// Arrays
int[] arr = {3, 1, 2};
Arrays.sort(arr);
Arrays.binarySearch(arr, 2);
int[] copia = Arrays.copyOf(arr, arr.length);

// Math
Math.max(a, b);
Math.min(a, b);
Math.abs(-5);                 // 5
Math.round(3.7);              // 4
Math.ceil(3.1);               // 4.0
Math.floor(3.9);              // 3.0
```

## Convenciones de Nombres

| Elemento | Convencion | Ejemplo |
|----------|-----------|---------|
| Clase | PascalCase | `PedidoService` |
| Interfaz | PascalCase | `Comparable` |
| Metodo | camelCase | `calcularTotal()` |
| Variable | camelCase | `totalPedido` |
| Constante | UPPER_SNAKE | `MAX_REINTENTOS` |
| Paquete | lowercase | `com.example.pedidos` |
| Enum | PascalCase, valores UPPER | `EstadoPedido.CONFIRMADO` |

---

> **Referencia**: [Java 21 API Docs](https://docs.oracle.com/en/java/javase/21/docs/api/)
