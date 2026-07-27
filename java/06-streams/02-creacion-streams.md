# 02 - Creación de Streams en Java

## Formas de Crear Streams

Java ofrece múltiples formas de crear Streams según la fuente de datos. A continuación se cubren todas las formas principales con sus casos de uso.

### Tabla resumen de creación

| Método | Tipo | Fuente | Ejemplo |
|--------|------|--------|---------|
| `Collection.stream()` | `Stream<T>` | Colecciones | `lista.stream()` |
| `Collection.parallelStream()` | `Stream<T>` | Colecciones (paralelo) | `lista.parallelStream()` |
| `Stream.of()` | `Stream<T>` | Valores explícitos | `Stream.of("a", "b")` |
| `Stream.empty()` | `Stream<T>` | Ninguna (vacío) | `Stream.empty()` |
| `Arrays.stream()` | `Stream<T>` | Arrays | `Arrays.stream(arr)` |
| `Stream.generate()` | `Stream<T>` | Supplier infinito | `Stream.generate(Math::random)` |
| `Stream.iterate()` | `Stream<T>` | Semilla + función | `Stream.iterate(0, n -> n + 1)` |
| `Stream.builder()` | `Stream<T>` | Construcción manual | `Stream.builder().add("a")` |
| `Stream.concat()` | `Stream<T>` | Dos streams | `Stream.concat(s1, s2)` |
| `IntStream.range()` | `IntStream` | Rango de enteros | `IntStream.range(0, 10)` |
| `Files.lines()` | `Stream<String>` | Archivo de texto | `Files.lines(path)` |
| `Pattern.splitAsStream()` | `Stream<String>` | Regex sobre String | `pattern.splitAsStream(text)` |
| `BufferedReader.lines()` | `Stream<String>` | Reader | `reader.lines()` |

## 1. Collection.stream()

La forma más común de crear un Stream es a partir de una colección:

```java
// Desde List
List<String> nombres = List.of("Ana", "Carlos", "Elena", "Roberto");
Stream<String> streamNombres = nombres.stream();

// Desde Set
Set<Integer> numeros = Set.of(1, 2, 3, 4, 5);
Stream<Integer> streamNumeros = numeros.stream();

// Desde Map (keys, values, entries)
Map<String, Integer> edades = Map.of("Ana", 25, "Carlos", 30);
Stream<String> streamKeys = edades.keySet().stream();
Stream<Integer> streamValues = edades.values().stream();
Stream<Map.Entry<String, Integer>> streamEntries = edades.entrySet().stream();

// Ejemplo empresarial: procesar pedidos desde una colección
List<Pedido> pedidos = repositorio.obtenerTodos();
BigDecimal totalVentas = pedidos.stream()
    .filter(p -> p.estado() == EstadoPedido.COMPLETADO)
    .map(Pedido::total)
    .reduce(BigDecimal.ZERO, BigDecimal::add);
```

## 2. Stream.of()

Crea un Stream a partir de valores explícitos:

```java
// Valores individuales
Stream<String> stream1 = Stream.of("uno", "dos", "tres");

// Un solo elemento
Stream<String> stream2 = Stream.of("único");

// Array como fuente
String[] array = {"a", "b", "c"};
Stream<String> stream3 = Stream.of(array);

// Stream vacío
Stream<String> vacio = Stream.of();
// Equivalente a:
Stream<String> vacio2 = Stream.empty();

// Ejemplo empresarial: crear stream de configuraciones por defecto
Stream<Configuracion> defaults = Stream.of(
    new Configuracion("timeout", "30"),
    new Configuracion("retries", "3"),
    new Configuracion("cache.enabled", "true")
);
```

### Stream.ofNullable() (Java 9+)

Crea un Stream de 0 o 1 elemento dependiendo de si el valor es null:

```java
// Si el valor es null, retorna Stream vacío
// Si no es null, retorna Stream con un elemento
String valor = obtenerValorQuePuedeSerNull();

Stream<String> stream = Stream.ofNullable(valor);
// Equivalente a:
// valor == null ? Stream.empty() : Stream.of(valor)

// Ejemplo empresarial: buscar usuario y procesar si existe
Stream.ofNullable(repositorio.buscarPorEmail("ana@mail.com"))
    .map(Usuario::nombre)
    .forEach(System.out::println);
```

## 3. Arrays.stream()

Crea un Stream a partir de un array, con soporte para rangos:

```java
// Array completo
String[] frutas = {"manzana", "banana", "cereza", "durazno"};
Stream<String> streamFrutas = Arrays.stream(frutas);

// Subarray (desde índice 1 inclusive hasta 3 exclusive)
Stream<String> subStream = Arrays.stream(frutas, 1, 3); // "banana", "cereza"

// Arrays primitivos -> Streams especializados
int[] numeros = {1, 2, 3, 4, 5};
IntStream intStream = Arrays.stream(numeros);

double[] decimales = {1.1, 2.2, 3.3};
DoubleStream doubleStream = Arrays.stream(decimales);

long[] largos = {100L, 200L, 300L};
LongStream longStream = Arrays.stream(largos);

// Ejemplo empresarial: procesar lotes de IDs
long[] idsProductos = {1001L, 1002L, 1003L, 1004L, 1005L};
List<Producto> productos = Arrays.stream(idsProductos)
    .mapToObj(id -> repositorio.buscarPorId(id))
    .filter(Optional::isPresent)
    .map(Optional::get)
    .toList();
```

## 4. Streams Primitivos: IntStream, LongStream, DoubleStream

Los streams primitivos evitan el **boxing/unboxing** y ofrecen métodos especializados como `sum()`, `average()`, `range()`.

```java
// IntStream.range() - exclusivo en el final
IntStream rango = IntStream.range(0, 5);      // 0, 1, 2, 3, 4

// IntStream.rangeClosed() - inclusivo en el final
IntStream rangoCerrado = IntStream.rangeClosed(1, 5); // 1, 2, 3, 4, 5

// Operaciones especializadas (sin boxing)
int suma = IntStream.rangeClosed(1, 100).sum();           // 5050
OptionalDouble promedio = IntStream.of(10, 20, 30).average(); // 20.0
int max = IntStream.of(5, 3, 8, 1).max().orElse(0);      // 8
IntSummaryStatistics stats = IntStream.of(5, 3, 8, 1).summaryStatistics();
// stats.getMin()=1, stats.getMax()=8, stats.getAverage()=4.25, stats.getSum()=17

// LongStream
LongStream largos = LongStream.rangeClosed(1, 1_000_000);
long sumaGrande = largos.sum();

// DoubleStream
DoubleStream decimales = DoubleStream.of(1.5, 2.5, 3.5);
double total = decimales.sum(); // 7.5
```

### Conversiones entre Stream y primitivos

```mermaid
graph TD
    A["Stream&lt;Integer&gt;"] -->|"mapToInt(Integer::intValue)"| B["IntStream"]
    B -->|"boxed()"| A
    B -->|"mapToObj(i -> String.valueOf(i))"| C["Stream&lt;String&gt;"]
    B -->|"mapToLong(i -> (long) i)"| D["LongStream"]
    B -->|"mapToDouble(i -> (double) i)"| E["DoubleStream"]
    B -->|"asLongStream()"| D
    B -->|"asDoubleStream()"| E
```

```java
// Stream<Integer> a IntStream (evitar boxing)
List<Integer> numeros = List.of(1, 2, 3, 4, 5);
int suma = numeros.stream()
    .mapToInt(Integer::intValue)   // Stream<Integer> -> IntStream
    .sum();

// IntStream a Stream<Integer> (boxing)
List<Integer> lista = IntStream.rangeClosed(1, 10)
    .boxed()                       // IntStream -> Stream<Integer>
    .toList();

// IntStream a Stream<String>
List<String> textos = IntStream.rangeClosed(1, 5)
    .mapToObj(i -> "Item #" + i)   // IntStream -> Stream<String>
    .toList();
```

### Ejemplo empresarial: estadísticas de ventas

```java
/**
 * Análisis estadístico de ventas usando streams primitivos
 * para evitar boxing y ganar rendimiento.
 */
public class AnalisisVentas {

    record Venta(String producto, double monto, LocalDate fecha) {}

    public void analizar(List<Venta> ventas) {
        // Estadísticas completas sin boxing
        DoubleSummaryStatistics stats = ventas.stream()
            .mapToDouble(Venta::monto)     // Stream<Venta> -> DoubleStream
            .summaryStatistics();

        System.out.println("Total de ventas: " + ventas.size());
        System.out.println("Monto total: $" + stats.getSum());
        System.out.println("Monto promedio: $" + stats.getAverage());
        System.out.println("Venta más alta: $" + stats.getMax());
        System.out.println("Venta más baja: $" + stats.getMin());

        // Percentiles (con ordenamiento)
        double[] montosOrdenados = ventas.stream()
            .mapToDouble(Venta::monto)
            .sorted()
            .toArray();

        int n = montosOrdenados.length;
        System.out.println("Mediana: $" + montosOrdenados[n / 2]);
        System.out.println("P90: $" + montosOrdenados[(int)(n * 0.9)]);
    }
}
```

## 5. Stream.generate()

Crea un Stream **infinito** usando un `Supplier<T>`:

```java
// Stream infinito de valores aleatorios
Stream<Double> aleatorios = Stream.generate(Math::random);
// CUIDADO: sin limit() nunca termina

// Con limit() para hacerlo finito
List<Double> cincoAleatorios = Stream.generate(Math::random)
    .limit(5)
    .toList();

// Stream infinito de UUIDs
Stream<String> uuids = Stream.generate(() -> UUID.randomUUID().toString());

// Stream infinito de un valor constante
Stream<String> ceros = Stream.generate(() -> "0");

// Ejemplo empresarial: generar datos de prueba
record EmpleadoPrueba(String id, String nombre, int edad) {}

List<EmpleadoPrueba> datosPrueba = Stream.generate(() -> {
        var faker = new Random();
        return new EmpleadoPrueba(
            UUID.randomUUID().toString(),
            "Empleado_" + faker.nextInt(1000),
            faker.nextInt(18, 65)
        );
    })
    .limit(100)
    .toList();
```

## 6. Stream.iterate()

Crea un Stream **infinito** (o finito con predicado) a partir de una semilla y una función de siguiente valor.

### iterate() infinito (Java 8)

```java
// Secuencia infinita: 0, 1, 2, 3, 4, ...
Stream<Integer> naturales = Stream.iterate(0, n -> n + 1);

// Con limit
List<Integer> primeros10 = Stream.iterate(0, n -> n + 1)
    .limit(10)
    .toList(); // [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

// Potencias de 2
List<Long> potencias = Stream.iterate(1L, n -> n * 2)
    .limit(10)
    .toList(); // [1, 2, 4, 8, 16, 32, 64, 128, 256, 512]

// Fibonacci
List<long[]> fibonacci = Stream.iterate(
        new long[]{0, 1},
        f -> new long[]{f[1], f[0] + f[1]}
    )
    .limit(10)
    .toList();
// Extraer solo el primer número de cada par
List<Long> fib = fibonacci.stream().map(f -> f[0]).toList();
// [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

### iterate() con predicado (Java 9+)

```java
// Similar a un for loop: iterate(inicio, condicion, incremento)
// for (int i = 0; i < 10; i += 2) -> Stream.iterate(0, i -> i < 10, i -> i + 2)

List<Integer> pares = Stream.iterate(0, i -> i < 10, i -> i + 2)
    .toList(); // [0, 2, 4, 6, 8]

// Fechas desde hoy hasta fin de mes
List<LocalDate> diasRestantes = Stream.iterate(
        LocalDate.now(),                          // semilla
        fecha -> !fecha.isAfter(LocalDate.now().withDayOfMonth(
            LocalDate.now().lengthOfMonth())),     // condición
        fecha -> fecha.plusDays(1)                  // siguiente
    )
    .toList();

// Ejemplo empresarial: reintentos con backoff exponencial
Stream.iterate(
        Duration.ofSeconds(1),                    // delay inicial
        d -> d.compareTo(Duration.ofMinutes(5)) < 0, // máximo 5 min
        d -> d.multipliedBy(2)                    // duplicar delay
    )
    .forEach(delay -> {
        System.out.println("Reintentando en: " + delay);
        // Thread.sleep(delay.toMillis());
    });
// Reintentando en: PT1S, PT2S, PT4S, PT8S, PT16S, PT32S, PT1M4S, PT2M8S, PT4M16S
```

## 7. Stream.builder()

Permite construir un Stream manualmente elemento por elemento:

```java
Stream<String> stream = Stream.<String>builder()
    .add("primero")
    .add("segundo")
    .add("tercero")
    .build();

// Ejemplo: construcción condicional de un stream
Stream.Builder<String> builder = Stream.builder();
builder.add("siempre");

if (condicion) {
    builder.add("condicional");
}

if (otraCondicion) {
    builder.add("otra");
}

Stream<String> resultado = builder.build();
// Una vez llamado build(), no se pueden agregar más elementos
```

## 8. Stream.concat()

Concatena dos Streams en uno solo:

```java
Stream<String> primero = Stream.of("a", "b", "c");
Stream<String> segundo = Stream.of("d", "e", "f");
Stream<String> combinado = Stream.concat(primero, segundo);
// [a, b, c, d, e, f]

// Concatenar múltiples streams
Stream<String> multi = Stream.of(
    Stream.of("1", "2"),
    Stream.of("3", "4"),
    Stream.of("5", "6")
).flatMap(Function.identity());
// [1, 2, 3, 4, 5, 6]

// Ejemplo empresarial: combinar resultados de múltiples fuentes
Stream<Producto> deDB = repositorioDB.buscarTodos().stream();
Stream<Producto> deCache = cache.obtenerTodos().stream();
Stream<Producto> deAPI = clienteExterno.obtenerProductos().stream();

List<Producto> todos = Stream.of(deDB, deCache, deAPI)
    .flatMap(Function.identity())
    .distinct()
    .toList();
```

## 9. Streams desde I/O

```java
// Desde un archivo de texto (cada línea es un elemento)
try (Stream<String> lineas = Files.lines(Path.of("/datos/ventas.csv"))) {
    List<String[]> registros = lineas
        .skip(1)                              // Saltar encabezado
        .map(linea -> linea.split(","))       // Parsear CSV
        .filter(campos -> campos.length >= 3) // Validar
        .toList();
}
// IMPORTANTE: Files.lines() abre un recurso - usar try-with-resources

// Desde un directorio (lista de archivos)
try (Stream<Path> archivos = Files.list(Path.of("/datos/"))) {
    List<Path> csvs = archivos
        .filter(p -> p.toString().endsWith(".csv"))
        .toList();
}

// Recorrido recursivo de directorios
try (Stream<Path> arbol = Files.walk(Path.of("/proyecto/"), 3)) {
    List<Path> javas = arbol
        .filter(p -> p.toString().endsWith(".java"))
        .toList();
}

// Desde Pattern (regex)
Pattern patron = Pattern.compile("\\s+");
Stream<String> palabras = patron.splitAsStream("Hola mundo cruel");
// ["Hola", "mundo", "cruel"]

// Desde BufferedReader
try (BufferedReader reader = new BufferedReader(new FileReader("datos.txt"))) {
    List<String> lineas = reader.lines()
        .filter(l -> !l.isBlank())
        .toList();
}
```

## 10. Streams desde otras fuentes

```java
// Desde String (caracteres)
IntStream chars = "Hola Mundo".chars(); // IntStream de code points
"Hola Mundo".chars()
    .mapToObj(c -> (char) c)
    .forEach(System.out::print); // H o l a   M u n d o

// Desde Random
Random random = new Random();
IntStream aleatorios = random.ints(10, 1, 100); // 10 enteros entre 1 y 99
DoubleStream decimales = random.doubles(5);     // 5 doubles entre 0.0 y 1.0

// Desde BitSet
BitSet bits = BitSet.valueOf(new long[]{0b1010_1010});
IntStream indices = bits.stream(); // Índices de los bits activos

// Desde String con split
Stream<String> tokens = Pattern.compile(",").splitAsStream("a,b,c,d");

// Desde un Optional (Java 9+)
Optional<String> opt = Optional.of("hola");
Stream<String> fromOpt = opt.stream(); // Stream con 1 elemento
```

## Ejemplo Empresarial Completo: ETL Pipeline

```java
/**
 * Pipeline ETL (Extract-Transform-Load) usando diferentes formas de crear Streams.
 */
public class EtlPipeline {

    record RegistroVenta(String fecha, String producto, int cantidad, double precio) {}

    /**
     * Procesa un archivo CSV de ventas y genera un reporte.
     */
    public Map<String, DoubleSummaryStatistics> procesarVentas(Path archivoCSV)
            throws IOException {

        // EXTRACT: Stream desde archivo (Files.lines)
        try (Stream<String> lineas = Files.lines(archivoCSV, StandardCharsets.UTF_8)) {

            return lineas
                .skip(1) // Saltar encabezado

                // TRANSFORM: parsear cada línea
                .map(linea -> linea.split(","))
                .filter(campos -> campos.length == 4) // Validar formato
                .map(campos -> new RegistroVenta(
                    campos[0].trim(),
                    campos[1].trim(),
                    Integer.parseInt(campos[2].trim()),
                    Double.parseDouble(campos[3].trim())
                ))

                // TRANSFORM: calcular subtotal
                // LOAD: agrupar por producto con estadísticas
                .collect(Collectors.groupingBy(
                    RegistroVenta::producto,
                    Collectors.summarizingDouble(r -> r.cantidad() * r.precio())
                ));
        }
    }

    /**
     * Genera IDs secuenciales para nuevos registros.
     */
    public List<String> generarIds(int cantidad, String prefijo) {
        // Stream.iterate con predicado (Java 9+)
        return Stream.iterate(1, i -> i <= cantidad, i -> i + 1)
            .map(i -> String.format("%s-%06d", prefijo, i))
            .toList();
        // ["VTA-000001", "VTA-000002", ..., "VTA-000100"]
    }

    /**
     * Combina datos de múltiples fuentes.
     */
    public List<RegistroVenta> combinarFuentes(
            List<RegistroVenta> baseDatos,
            List<RegistroVenta> archivoPlano,
            List<RegistroVenta> apiExterna) {

        return Stream.of(
                baseDatos.stream(),
                archivoPlano.stream(),
                apiExterna.stream()
            )
            .flatMap(Function.identity())
            .distinct()
            .sorted(Comparator.comparing(RegistroVenta::fecha))
            .toList();
    }
}
```

## Errores Comunes

### 1. Olvidar cerrar Streams de I/O
```java
// MAL: resource leak
Stream<String> lineas = Files.lines(path);
lineas.forEach(System.out::println);
// El archivo puede quedar abierto

// BIEN: try-with-resources
try (Stream<String> lineas = Files.lines(path)) {
    lineas.forEach(System.out::println);
}
```

### 2. Usar generate() o iterate() sin limit()
```java
// MAL: stream infinito sin límite -> programa colgado
Stream.generate(Math::random).forEach(System.out::println); // Nunca termina

// BIEN: siempre limitar streams infinitos
Stream.generate(Math::random).limit(10).forEach(System.out::println);
```

### 3. Boxing innecesario
```java
// MAL: boxing de int a Integer
int suma = List.of(1, 2, 3, 4, 5).stream()
    .reduce(0, Integer::sum); // Opera con Integer (boxing)

// BIEN: usar IntStream
int suma = List.of(1, 2, 3, 4, 5).stream()
    .mapToInt(Integer::intValue)
    .sum();
// O directamente:
int suma = IntStream.of(1, 2, 3, 4, 5).sum();
```

## Buenas Prácticas

- Usa **streams primitivos** (`IntStream`, `DoubleStream`, `LongStream`) para evitar boxing
- **Cierra** streams de I/O con try-with-resources
- **Siempre** limita streams infinitos con `limit()` o usa `iterate()` con predicado
- Usa **`Stream.ofNullable()`** en vez de verificaciones manuales de null
- Prefiere **`Collection.stream()`** sobre `Stream.of(collection.toArray())`
- Usa **`Stream.concat()`** solo para 2 streams; para más, usa `flatMap()`

## Checklist

- [ ] Sé crear Streams desde colecciones, arrays y valores explícitos
- [ ] Conozco los streams primitivos y cuándo usarlos
- [ ] Puedo crear streams infinitos con generate() e iterate()
- [ ] Sé crear streams desde archivos y cerrarlos correctamente
- [ ] Entiendo las conversiones entre Stream<T> y streams primitivos
- [ ] Puedo concatenar múltiples streams

## FAQ

**P: ¿Cuál es la diferencia entre `Stream.of(array)` y `Arrays.stream(array)` para un `int[]`?**
R: `Stream.of(int[])` crea un `Stream<int[]>` con un solo elemento (el array). `Arrays.stream(int[])` crea un `IntStream` con cada int como elemento. Para primitivos, usa `Arrays.stream()`.

**P: ¿`Stream.iterate()` con predicado (Java 9) es equivalente a un for loop?**
R: Sí conceptualmente: `Stream.iterate(0, i -> i < 10, i -> i + 1)` equivale a `for(int i = 0; i < 10; i++)`.

**P: ¿Puedo crear un Stream desde un `Iterator`?**
R: No directamente, pero puedes convertirlo: `StreamSupport.stream(Spliterators.spliteratorUnknownSize(iterator, 0), false)`.

## Errores en Entrevistas

1. **"`Stream.of(intArray)` crea un IntStream"** - Falso. Crea `Stream<int[]>`. Usa `Arrays.stream(intArray)`.
2. **"Los streams de I/O se cierran automáticamente"** - Falso. Necesitan try-with-resources.
3. **"Stream.generate() crea un stream finito"** - Falso. Es infinito, necesita `limit()`.

## Links Oficiales

- [Creating a Stream - Oracle](https://docs.oracle.com/javase/tutorial/collections/streams/)
- [IntStream Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/IntStream.html)
- [Files.lines() Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/Files.html#lines(java.nio.file.Path))

## Ejercicios

1. **Básico**: Crea un IntStream con los números del 1 al 100, filtra los múltiplos de 7, y calcula su suma.
2. **Intermedio**: Usa `Stream.iterate()` para generar la secuencia de Fibonacci hasta el primer número mayor que 1000. Imprime todos los números de la secuencia.
3. **Avanzado**: Lee un archivo CSV con `Files.lines()`, parsea los registros, agrupa por una columna y calcula estadísticas (min, max, promedio) de otra columna numérica. Asegúrate de cerrar los recursos correctamente.

---

> **Anterior**: [01 - Introducción a Streams](./01-introduccion-streams.md) | **Siguiente**: [03 - Operaciones Intermedias](./03-operaciones-intermedias.md)
