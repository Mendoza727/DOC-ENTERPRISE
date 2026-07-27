# 03 - Operaciones Intermedias de Streams

## ¿Qué son las Operaciones Intermedias?

Las operaciones intermedias son transformaciones que se aplican a un Stream y **retornan un nuevo Stream**, permitiendo encadenar múltiples operaciones. Son **lazy**: no se ejecutan hasta que se invoca una operación terminal.

### Tabla resumen de operaciones intermedias

| Operación | Firma | Descripción | Stateful/Stateless |
|-----------|-------|-------------|-------------------|
| `filter` | `Stream<T> filter(Predicate<T>)` | Filtra elementos | Stateless |
| `map` | `Stream<R> map(Function<T, R>)` | Transforma cada elemento | Stateless |
| `flatMap` | `Stream<R> flatMap(Function<T, Stream<R>>)` | Aplana streams anidados | Stateless |
| `distinct` | `Stream<T> distinct()` | Elimina duplicados | Stateful |
| `sorted` | `Stream<T> sorted()` | Ordena elementos | Stateful |
| `peek` | `Stream<T> peek(Consumer<T>)` | Observa sin modificar | Stateless |
| `limit` | `Stream<T> limit(long)` | Toma los primeros N | Short-circuiting |
| `skip` | `Stream<T> skip(long)` | Salta los primeros N | Stateful |
| `takeWhile` | `Stream<T> takeWhile(Predicate<T>)` | Toma mientras se cumpla | Short-circuiting |
| `dropWhile` | `Stream<T> dropWhile(Predicate<T>)` | Descarta mientras se cumpla | Stateful |
| `mapToInt` | `IntStream mapToInt(ToIntFunction<T>)` | Transforma a IntStream | Stateless |
| `mapToDouble` | `DoubleStream mapToDouble(ToDoubleFunction<T>)` | Transforma a DoubleStream | Stateless |
| `mapToLong` | `LongStream mapToLong(ToLongFunction<T>)` | Transforma a LongStream | Stateless |

### Diagrama Stateful vs Stateless

```mermaid
graph TD
    A[Operaciones Intermedias] --> B[Stateless]
    A --> C[Stateful]

    B --> B1["filter - no guarda estado"]
    B --> B2["map - no guarda estado"]
    B --> B3["flatMap - no guarda estado"]
    B --> B4["peek - no guarda estado"]

    C --> C1["distinct - necesita recordar elementos vistos"]
    C --> C2["sorted - necesita ver TODOS los elementos"]
    C --> C3["skip - necesita contar elementos"]
    C --> C4["limit - necesita contar elementos"]
```

## filter()

Filtra elementos según un `Predicate<T>`. Solo pasan los elementos para los que el predicado retorna `true`.

```java
// Filtrar números pares
List<Integer> pares = IntStream.rangeClosed(1, 20)
    .filter(n -> n % 2 == 0)
    .boxed()
    .toList(); // [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]

// Filtrar strings no vacíos
List<String> noVacios = Stream.of("hola", "", "mundo", null, "java")
    .filter(Objects::nonNull)
    .filter(s -> !s.isBlank())
    .toList(); // ["hola", "mundo", "java"]

// Ejemplo empresarial: filtrar pedidos activos con monto alto
List<Pedido> pedidosGrandes = pedidos.stream()
    .filter(p -> p.estado() != EstadoPedido.CANCELADO)
    .filter(p -> p.total().compareTo(new BigDecimal("1000")) > 0)
    .filter(p -> p.fecha().isAfter(LocalDateTime.now().minusDays(30)))
    .toList();
```

### Encadenar múltiples filtros vs predicado compuesto

```java
// Opción 1: múltiples filter (más legible)
pedidos.stream()
    .filter(p -> p.estado() == EstadoPedido.ACTIVO)
    .filter(p -> p.total().compareTo(BigDecimal.valueOf(500)) > 0)
    .filter(p -> p.cliente().esPremium())
    .toList();

// Opción 2: predicado compuesto (un solo filter)
Predicate<Pedido> esActivo = p -> p.estado() == EstadoPedido.ACTIVO;
Predicate<Pedido> esGrande = p -> p.total().compareTo(BigDecimal.valueOf(500)) > 0;
Predicate<Pedido> esPremium = p -> p.cliente().esPremium();

pedidos.stream()
    .filter(esActivo.and(esGrande).and(esPremium))
    .toList();

// Ambos producen el mismo resultado. Múltiples filter es ligeramente más legible.
// El compilador los optimiza de forma similar.
```

## map()

Transforma cada elemento del Stream aplicando una `Function<T, R>`. El tipo de entrada puede ser diferente al de salida.

```java
// Transformar strings a sus longitudes
List<Integer> longitudes = List.of("hola", "mundo", "java")
    .stream()
    .map(String::length)
    .toList(); // [4, 5, 4]

// Transformar objetos a DTOs
List<PedidoDTO> dtos = pedidos.stream()
    .map(p -> new PedidoDTO(
        p.id(),
        p.cliente().nombre(),
        p.total(),
        p.estado().name()
    ))
    .toList();

// Ejemplo empresarial: extraer emails de usuarios activos
List<String> emails = usuarios.stream()
    .filter(Usuario::isActivo)
    .map(Usuario::email)
    .map(String::toLowerCase)
    .toList();
```

### map vs mapToInt/mapToDouble/mapToLong

```java
// MAL: boxing innecesario
double promedio = empleados.stream()
    .map(Empleado::salario)          // Stream<Double> - boxing
    .reduce(0.0, Double::sum) / empleados.size();

// BIEN: sin boxing
double promedio = empleados.stream()
    .mapToDouble(Empleado::salario)  // DoubleStream - sin boxing
    .average()
    .orElse(0.0);
```

## flatMap()

**Aplana** estructuras anidadas. Cada elemento se transforma en un Stream, y todos los Streams resultantes se concatenan en uno solo.

```java
// Problema: lista de listas
List<List<String>> listaDeListas = List.of(
    List.of("a", "b"),
    List.of("c", "d"),
    List.of("e")
);

// map produce Stream<List<String>> - NO es lo que queremos
// flatMap produce Stream<String> - esto SÍ
List<String> aplanado = listaDeListas.stream()
    .flatMap(Collection::stream)  // Cada List<String> se convierte en Stream<String>
    .toList(); // [a, b, c, d, e]
```

### Diagrama de map vs flatMap

```mermaid
flowchart TD
    subgraph map ["map(lista -> lista)"]
        M1["[[a,b], [c,d], [e]]"] --> M2["Stream&lt;List&lt;String&gt;&gt;<br/>[a,b] | [c,d] | [e]"]
    end

    subgraph flatMap ["flatMap(lista -> lista.stream())"]
        F1["[[a,b], [c,d], [e]]"] --> F2["Stream&lt;String&gt;<br/>a | b | c | d | e"]
    end
```

```java
// Ejemplo empresarial: obtener todos los items de todos los pedidos
List<ItemPedido> todosLosItems = pedidos.stream()
    .flatMap(p -> p.items().stream())  // Cada pedido tiene List<ItemPedido>
    .toList();

// Obtener todos los productos únicos vendidos
Set<String> productosVendidos = pedidos.stream()
    .flatMap(p -> p.items().stream())
    .map(item -> item.producto().nombre())
    .collect(Collectors.toSet());

// flatMap con Optional (aplanar Optional<Optional<T>> a Optional<T>)
Optional<String> email = buscarUsuario(id)      // Optional<Usuario>
    .flatMap(Usuario::getEmailVerificado);       // Optional<String>

// flatMap para generar combinaciones
List<String> combinaciones = List.of("A", "B").stream()
    .flatMap(letra -> List.of("1", "2", "3").stream()
        .map(num -> letra + num))
    .toList(); // [A1, A2, A3, B1, B2, B3]
```

## distinct()

Elimina elementos duplicados basándose en `equals()`. Es una operación **stateful** porque necesita recordar los elementos ya vistos.

```java
// Eliminar duplicados
List<Integer> sinDuplicados = Stream.of(1, 2, 2, 3, 3, 3, 4)
    .distinct()
    .toList(); // [1, 2, 3, 4]

// Ejemplo empresarial: categorías únicas de productos
List<String> categorias = productos.stream()
    .map(Producto::categoria)
    .distinct()
    .sorted()
    .toList();

// CUIDADO: para objetos custom, distinct usa equals()/hashCode()
// Asegúrate de implementarlos correctamente (records lo hacen automáticamente)
```

## sorted()

Ordena los elementos del Stream. Es **stateful** porque necesita ver todos los elementos antes de producir output.

```java
// Orden natural (Comparable)
List<String> ordenados = Stream.of("banana", "cereza", "avena")
    .sorted()
    .toList(); // [avena, banana, cereza]

// Orden con Comparator
List<String> porLongitud = Stream.of("banana", "cereza", "kiwi")
    .sorted(Comparator.comparingInt(String::length))
    .toList(); // [kiwi, banana, cereza]

// Orden descendente
List<Integer> descendente = Stream.of(3, 1, 4, 1, 5)
    .sorted(Comparator.reverseOrder())
    .toList(); // [5, 4, 3, 1, 1]

// Orden múltiple (por departamento, luego por salario desc)
List<Empleado> empleadosOrdenados = empleados.stream()
    .sorted(Comparator
        .comparing(Empleado::departamento)
        .thenComparing(Empleado::salario, Comparator.reverseOrder()))
    .toList();

// Ejemplo empresarial: productos ordenados por precio ascendente,
// con desempate por nombre alfabético
List<Producto> catalogo = productos.stream()
    .sorted(Comparator
        .comparing(Producto::precio)
        .thenComparing(Producto::nombre))
    .toList();
```

## peek()

Permite **observar** cada elemento sin modificar el Stream. Diseñado principalmente para **debugging**.

```java
// Debugging: ver qué elementos pasan por cada etapa
List<String> resultado = nombres.stream()
    .peek(n -> System.out.println("Original: " + n))
    .filter(n -> n.length() > 3)
    .peek(n -> System.out.println("Después de filter: " + n))
    .map(String::toUpperCase)
    .peek(n -> System.out.println("Después de map: " + n))
    .toList();
```

### Advertencia sobre peek()

```java
// MAL: usar peek para efectos secundarios en producción
nombres.stream()
    .peek(n -> enviarNotificacion(n))  // Anti-patrón: efecto secundario
    .toList();

// BIEN: usar forEach para efectos secundarios
nombres.forEach(n -> enviarNotificacion(n));

// peek es SOLO para debugging/logging temporal
// La especificación dice que peek puede NO ejecutarse en ciertas optimizaciones
```

## limit() y skip()

`limit(n)` toma los primeros N elementos. `skip(n)` descarta los primeros N elementos.

```java
// Primeros 5 elementos
List<Integer> primeros5 = IntStream.rangeClosed(1, 100)
    .boxed()
    .limit(5)
    .toList(); // [1, 2, 3, 4, 5]

// Saltar los primeros 5
List<Integer> sinPrimeros5 = IntStream.rangeClosed(1, 10)
    .boxed()
    .skip(5)
    .toList(); // [6, 7, 8, 9, 10]

// Paginación: página 3, tamaño 10
int pagina = 3;
int tamanio = 10;
List<Producto> paginaActual = productos.stream()
    .skip((long) (pagina - 1) * tamanio)  // Saltar las páginas anteriores
    .limit(tamanio)                        // Tomar solo los de esta página
    .toList();

// Ejemplo empresarial: obtener los 10 productos más caros
List<Producto> top10 = productos.stream()
    .sorted(Comparator.comparing(Producto::precio).reversed())
    .limit(10)
    .toList();
```

## takeWhile() y dropWhile() (Java 9+)

`takeWhile(predicate)` toma elementos **mientras** el predicado sea true. Se detiene al primer false.
`dropWhile(predicate)` descarta elementos **mientras** el predicado sea true. Empieza a emitir desde el primer false.

```java
// takeWhile: tomar mientras sea menor que 5
List<Integer> resultado = Stream.of(1, 2, 3, 4, 5, 6, 7, 1, 2)
    .takeWhile(n -> n < 5)
    .toList(); // [1, 2, 3, 4]
    // Se detiene en 5, NO incluye el 1 y 2 del final

// dropWhile: descartar mientras sea menor que 5
List<Integer> resultado2 = Stream.of(1, 2, 3, 4, 5, 6, 7, 1, 2)
    .dropWhile(n -> n < 5)
    .toList(); // [5, 6, 7, 1, 2]
    // SÍ incluye el 1 y 2 del final (ya no evalúa el predicado)
```

### Diferencia entre filter y takeWhile/dropWhile

```mermaid
flowchart TD
    subgraph filter ["filter(n -> n < 5)"]
        F["[1, 2, 3, 4, 5, 6, 7, 1, 2]"] --> FR["[1, 2, 3, 4, 1, 2]<br/>Evalúa TODOS los elementos"]
    end

    subgraph takeWhile ["takeWhile(n -> n < 5)"]
        T["[1, 2, 3, 4, 5, 6, 7, 1, 2]"] --> TR["[1, 2, 3, 4]<br/>Se DETIENE al primer false"]
    end

    subgraph dropWhile ["dropWhile(n -> n < 5)"]
        D["[1, 2, 3, 4, 5, 6, 7, 1, 2]"] --> DR["[5, 6, 7, 1, 2]<br/>DESCARTA hasta el primer false"]
    end
```

```java
// Ejemplo empresarial: procesar logs hasta encontrar un error
List<LogEntry> logsAntesDelError = logs.stream()
    .sorted(Comparator.comparing(LogEntry::timestamp))
    .takeWhile(log -> log.nivel() != Level.ERROR)
    .toList();

// Ejemplo: descartar encabezados de un archivo
List<String> datos = lineas.stream()
    .dropWhile(linea -> linea.startsWith("#")) // Saltar comentarios iniciales
    .toList();
```

## Ejemplo Empresarial Completo: Pipeline de Procesamiento

```java
/**
 * Pipeline completo que combina múltiples operaciones intermedias
 * para generar un informe de ventas.
 */
public class InformeVentasService {

    record Empleado(String nombre, String departamento, double salario) {}
    record InformeLinea(String departamento, String nombre, double salario, String categoria) {}

    public List<InformeLinea> generarInforme(List<Empleado> empleados) {
        return empleados.stream()
            // 1. Filtrar: solo empleados con salario > 0
            .filter(e -> e.salario() > 0)

            // 2. Filtrar: solo departamentos activos
            .filter(e -> !e.departamento().equalsIgnoreCase("INACTIVO"))

            // 3. Eliminar duplicados por nombre
            .distinct()

            // 4. Ordenar por departamento y luego por salario descendente
            .sorted(Comparator
                .comparing(Empleado::departamento)
                .thenComparing(Empleado::salario, Comparator.reverseOrder()))

            // 5. Transformar a línea de informe
            .map(e -> new InformeLinea(
                e.departamento(),
                e.nombre(),
                e.salario(),
                categorizarSalario(e.salario())
            ))

            // 6. Limitar a los primeros 100
            .limit(100)

            .toList();
    }

    private String categorizarSalario(double salario) {
        if (salario > 100_000) return "ALTO";
        if (salario > 50_000) return "MEDIO";
        return "BAJO";
    }
}
```

## Errores Comunes

### 1. Modificar estado externo en map/filter
```java
// MAL: modificar lista externa dentro de map
List<String> resultados = new ArrayList<>();
stream.map(x -> {
    resultados.add(x.toString()); // Efecto secundario - peligroso con parallel
    return x;
}).toList();

// BIEN: usar collect para acumular resultados
List<String> resultados = stream
    .map(Object::toString)
    .toList();
```

### 2. Usar sorted() en streams infinitos
```java
// MAL: sorted necesita ver TODOS los elementos - stream infinito = cuelgue
Stream.generate(Math::random)
    .sorted()   // Nunca termina
    .limit(5)
    .toList();

// BIEN: limitar ANTES de ordenar
Stream.generate(Math::random)
    .limit(5)
    .sorted()
    .toList();
```

### 3. Confundir map con flatMap
```java
// Si map produce Stream<Stream<T>>, necesitas flatMap
// MAL
Stream<Stream<String>> anidado = pedidos.stream()
    .map(p -> p.items().stream().map(ItemPedido::nombre)); // Stream<Stream<String>>

// BIEN
Stream<String> plano = pedidos.stream()
    .flatMap(p -> p.items().stream().map(ItemPedido::nombre)); // Stream<String>
```

### 4. Usar takeWhile/dropWhile con streams desordenados
```java
// takeWhile/dropWhile asumen orden significativo
// Con streams desordenados, el resultado puede variar
Set<Integer> set = Set.of(1, 2, 3, 4, 5);
set.stream().takeWhile(n -> n < 4); // Resultado impredecible - Set no tiene orden garantizado
```

## Buenas Prácticas

- Pon **`filter()` lo antes posible** para reducir elementos a procesar
- Usa **`mapToInt/Double/Long`** para evitar boxing en operaciones numéricas
- **No uses `peek()`** para lógica de negocio; solo para debugging temporal
- Aplica **`limit()` antes de `sorted()`** en streams grandes para evitar ordenar todo
- **Extrae predicados y funciones** complejas a variables con nombres descriptivos
- Mantén cada **lambda en una sola línea** cuando sea posible

## Checklist

- [ ] Domino filter, map y flatMap
- [ ] Sé cuándo usar flatMap vs map
- [ ] Entiendo la diferencia entre stateless y stateful
- [ ] Conozco takeWhile y dropWhile (Java 9+)
- [ ] Sé combinar limit y skip para paginación
- [ ] Entiendo por qué peek es solo para debugging

## FAQ

**P: ¿El orden de filter y map importa?**
R: Funcionalmente el resultado puede ser el mismo, pero el rendimiento sí cambia. Filtrar primero reduce los elementos que map debe procesar.

**P: ¿flatMap puede retornar un stream vacío?**
R: Sí. Si una función en flatMap retorna `Stream.empty()`, simplemente no contribuye elementos.

**P: ¿distinct() mantiene el orden?**
R: En streams secuenciales ordenados, sí. En parallel streams, no está garantizado.

**P: ¿takeWhile y dropWhile son complementarios?**
R: Sí. `takeWhile(p)` + `dropWhile(p)` sobre el mismo stream ordenado producen todos los elementos originales.

## Errores en Entrevistas

1. **"filter modifica los elementos"** - Falso. Solo incluye/excluye.
2. **"flatMap es igual a map().flatten()"** - Parcialmente cierto conceptualmente, pero en Java no existe `.flatten()`.
3. **"sorted() es stateless"** - Falso. Es stateful porque necesita ver todos los elementos.
4. **"peek() siempre se ejecuta"** - Falso. La JVM puede optimizar y omitirlo.

## Links Oficiales

- [Stream Operations - Oracle](https://docs.oracle.com/javase/tutorial/collections/streams/index.html)
- [Stream Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html)

## Ejercicios

1. **Básico**: Dada una lista de frases, usa `flatMap` para obtener una lista de todas las palabras únicas en orden alfabético.
2. **Intermedio**: Implementa un sistema de paginación genérico usando `skip()` y `limit()`. El método debe recibir `List<T>`, número de página y tamaño de página, y retornar `List<T>`.
3. **Avanzado**: Dado un stream de transacciones bancarias ordenadas por fecha, usa `takeWhile` y `dropWhile` para obtener las transacciones de un rango de fechas específico. Compara con `filter` y analiza las diferencias de rendimiento.

---

> **Anterior**: [02 - Creación de Streams](./02-creacion-streams.md) | **Siguiente**: [04 - Operaciones Terminales](./04-operaciones-terminales.md)
