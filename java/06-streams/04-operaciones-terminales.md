# 04 - Operaciones Terminales de Streams

## ¿Qué son las Operaciones Terminales?

Las operaciones terminales son las que **disparan la ejecución** del pipeline de Stream y producen un **resultado final** (un valor, una colección o un efecto secundario). Después de una operación terminal, el Stream se cierra y no puede reutilizarse.

### Tabla resumen de operaciones terminales

| Operación | Retorno | Descripción | Short-circuiting |
|-----------|---------|-------------|-----------------|
| `forEach` | `void` | Ejecuta acción por cada elemento | No |
| `forEachOrdered` | `void` | forEach respetando orden en parallel | No |
| `reduce` | `Optional<T>` o `T` | Reduce a un solo valor | No |
| `collect` | `R` | Recolecta en contenedor mutable | No |
| `toList` | `List<T>` | Recolecta en lista inmutable (Java 16+) | No |
| `toArray` | `Object[]` o `T[]` | Convierte a array | No |
| `min` | `Optional<T>` | Mínimo según Comparator | No |
| `max` | `Optional<T>` | Máximo según Comparator | No |
| `count` | `long` | Cuenta elementos | No |
| `anyMatch` | `boolean` | Alguno cumple predicado | Sí |
| `allMatch` | `boolean` | Todos cumplen predicado | Sí |
| `noneMatch` | `boolean` | Ninguno cumple predicado | Sí |
| `findFirst` | `Optional<T>` | Primer elemento | Sí |
| `findAny` | `Optional<T>` | Cualquier elemento | Sí |

### Diagrama de categorías

```mermaid
graph TD
    A[Operaciones Terminales] --> B[Producen valor]
    A --> C[Producen colección]
    A --> D[Producen efecto secundario]
    A --> E[Producen boolean]

    B --> B1[reduce]
    B --> B2[min / max]
    B --> B3[count]
    B --> B4[findFirst / findAny]

    C --> C1[collect]
    C --> C2[toList]
    C --> C3[toArray]

    D --> D1[forEach]
    D --> D2[forEachOrdered]

    E --> E1[anyMatch]
    E --> E2[allMatch]
    E --> E3[noneMatch]
```

## forEach()

Ejecuta una acción (`Consumer<T>`) por cada elemento del Stream. Es una operación de **efecto secundario**.

```java
// Imprimir cada elemento
List.of("Hola", "Mundo", "Java").stream()
    .forEach(System.out::println);

// Ejemplo empresarial: enviar notificaciones
pedidos.stream()
    .filter(p -> p.estado() == EstadoPedido.ENVIADO)
    .forEach(p -> notificacionService.enviar(
        p.cliente().email(),
        "Tu pedido #" + p.id() + " ha sido enviado"
    ));

// forEachOrdered: garantiza orden en streams paralelos
datos.parallelStream()
    .map(String::toUpperCase)
    .forEachOrdered(System.out::println); // Mantiene el orden original
```

### Diferencia entre forEach y forEachOrdered

| Aspecto | `forEach` | `forEachOrdered` |
|---------|-----------|-----------------|
| Stream secuencial | Orden garantizado | Orden garantizado |
| Stream paralelo | Orden NO garantizado | Orden SÍ garantizado |
| Rendimiento paralelo | Más rápido | Más lento (sincronización) |

## reduce()

La operación `reduce()` combina todos los elementos del Stream en **un solo valor** aplicando repetidamente una función binaria.

### Tres formas de reduce

```java
// 1. reduce(BinaryOperator) -> Optional<T>
// Sin valor inicial, retorna Optional porque el stream podría estar vacío
Optional<Integer> suma = List.of(1, 2, 3, 4, 5).stream()
    .reduce(Integer::sum);
// Optional[15]

// 2. reduce(identity, BinaryOperator) -> T
// Con valor inicial (identity), siempre retorna un valor
int suma = List.of(1, 2, 3, 4, 5).stream()
    .reduce(0, Integer::sum);
// 15

// 3. reduce(identity, BiFunction, BinaryOperator) -> U
// Para cambiar de tipo (útil en parallel streams)
int longitudTotal = List.of("hola", "mundo").stream()
    .reduce(
        0,                                        // identity
        (total, str) -> total + str.length(),     // accumulator
        Integer::sum                               // combiner (para parallel)
    );
// 9
```

### Cómo funciona reduce paso a paso

```mermaid
flowchart LR
    A["reduce(0, Integer::sum)"] --> B["0 + 1 = 1"]
    B --> C["1 + 2 = 3"]
    C --> D["3 + 3 = 6"]
    D --> E["6 + 4 = 10"]
    E --> F["10 + 5 = 15"]
    F --> G["Resultado: 15"]
```

```java
// Ejemplo empresarial: total de ventas
BigDecimal totalVentas = pedidos.stream()
    .map(Pedido::total)
    .reduce(BigDecimal.ZERO, BigDecimal::add);

// Concatenar nombres con separador
String nombres = empleados.stream()
    .map(Empleado::nombre)
    .reduce((a, b) -> a + ", " + b)
    .orElse("Sin empleados");

// Encontrar el pedido con mayor total (sin usar max())
Optional<Pedido> pedidoMayor = pedidos.stream()
    .reduce((a, b) -> a.total().compareTo(b.total()) >= 0 ? a : b);

// Ejemplo: construir un resumen agregado
record Resumen(int cantidad, BigDecimal total, BigDecimal promedio) {}

Resumen resumen = pedidos.stream()
    .reduce(
        new Resumen(0, BigDecimal.ZERO, BigDecimal.ZERO),
        (r, p) -> {
            int nuevaCantidad = r.cantidad() + 1;
            BigDecimal nuevoTotal = r.total().add(p.total());
            BigDecimal nuevoProm = nuevoTotal.divide(
                BigDecimal.valueOf(nuevaCantidad), 2, RoundingMode.HALF_UP);
            return new Resumen(nuevaCantidad, nuevoTotal, nuevoProm);
        },
        (r1, r2) -> {
            int cantidad = r1.cantidad() + r2.cantidad();
            BigDecimal total = r1.total().add(r2.total());
            BigDecimal prom = total.divide(
                BigDecimal.valueOf(cantidad), 2, RoundingMode.HALF_UP);
            return new Resumen(cantidad, total, prom);
        }
    );
```

## collect()

La operación `collect()` es la forma más versátil de acumular elementos. Acepta un `Collector` que define cómo recolectar los elementos.

```java
// Recolectar en una lista mutable
List<String> lista = nombres.stream()
    .filter(n -> n.length() > 3)
    .collect(Collectors.toList()); // Lista mutable

// toList() - Java 16+ (lista inmutable, más conciso)
List<String> listaInmutable = nombres.stream()
    .filter(n -> n.length() > 3)
    .toList(); // Lista inmutable

// Recolectar en un Set
Set<String> set = nombres.stream()
    .map(String::toLowerCase)
    .collect(Collectors.toSet());

// Recolectar en un Map
Map<Long, Pedido> mapaPedidos = pedidos.stream()
    .collect(Collectors.toMap(
        Pedido::id,       // función para la clave
        p -> p            // función para el valor (o Function.identity())
    ));

// Con manejo de duplicados
Map<String, Pedido> ultimoPorCliente = pedidos.stream()
    .collect(Collectors.toMap(
        Pedido::cliente,
        Function.identity(),
        (existente, nuevo) -> nuevo  // en caso de clave duplicada, quédate con el nuevo
    ));
```

### collect() con supplier, accumulator, combiner

```java
// Forma explícita (sin Collector predefinido)
List<String> resultado = stream.collect(
    ArrayList::new,           // supplier: crea el contenedor
    ArrayList::add,           // accumulator: agrega elementos
    ArrayList::addAll          // combiner: combina contenedores (parallel)
);

// Ejemplo: recolectar en StringBuilder
String concatenado = nombres.stream()
    .collect(
        StringBuilder::new,
        StringBuilder::append,
        StringBuilder::append
    )
    .toString();
```

## min() y max()

Encuentran el mínimo y máximo según un `Comparator`. Retornan `Optional<T>` porque el Stream podría estar vacío.

```java
// Mínimo y máximo de números
Optional<Integer> minimo = Stream.of(5, 3, 8, 1, 9).min(Comparator.naturalOrder());
Optional<Integer> maximo = Stream.of(5, 3, 8, 1, 9).max(Comparator.naturalOrder());
// minimo = Optional[1], maximo = Optional[9]

// Con IntStream (sin boxing)
OptionalInt min = IntStream.of(5, 3, 8, 1, 9).min();
OptionalInt max = IntStream.of(5, 3, 8, 1, 9).max();

// Ejemplo empresarial: empleado con mayor y menor salario
Optional<Empleado> mejorPagado = empleados.stream()
    .max(Comparator.comparing(Empleado::salario));

Optional<Empleado> menorPagado = empleados.stream()
    .min(Comparator.comparing(Empleado::salario));

// Producto más barato de una categoría
Optional<Producto> masBarato = productos.stream()
    .filter(p -> p.categoria().equals("ELECTRONICA"))
    .min(Comparator.comparing(Producto::precio));

masBarato.ifPresent(p ->
    System.out.println("Más barato: " + p.nombre() + " - $" + p.precio())
);
```

## count()

Cuenta el número de elementos en el Stream. Retorna `long`.

```java
// Contar elementos
long total = List.of("a", "b", "c").stream().count(); // 3

// Contar con filtro
long activos = empleados.stream()
    .filter(Empleado::isActivo)
    .count();

// Ejemplo empresarial: pedidos por estado
long pendientes = pedidos.stream()
    .filter(p -> p.estado() == EstadoPedido.PENDIENTE)
    .count();
```

## anyMatch(), allMatch(), noneMatch()

Operaciones **short-circuiting** que evalúan predicados sobre los elementos:

```java
List<Integer> numeros = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

// anyMatch: ¿al menos uno cumple?
boolean hayPares = numeros.stream().anyMatch(n -> n % 2 == 0);         // true

// allMatch: ¿todos cumplen?
boolean todosPositivos = numeros.stream().allMatch(n -> n > 0);        // true
boolean todosMayoresA5 = numeros.stream().allMatch(n -> n > 5);        // false

// noneMatch: ¿ninguno cumple?
boolean sinNegativos = numeros.stream().noneMatch(n -> n < 0);         // true

// Ejemplo empresarial: validaciones de negocio
boolean todosConEmail = clientes.stream()
    .allMatch(c -> c.email() != null && !c.email().isBlank());

boolean hayMorosos = clientes.stream()
    .anyMatch(c -> c.saldoPendiente().compareTo(BigDecimal.ZERO) > 0);

boolean sinProductosAgotados = productos.stream()
    .noneMatch(p -> p.stock() <= 0);
```

### Tabla de comportamiento con streams vacíos

| Operación | Stream vacío | Razón |
|-----------|-------------|-------|
| `anyMatch(pred)` | `false` | Ningún elemento cumple |
| `allMatch(pred)` | `true` | Vacuamente verdadero (no hay contraejemplo) |
| `noneMatch(pred)` | `true` | Ningún elemento incumple |

## findFirst() y findAny()

Encuentran un elemento del Stream. Retornan `Optional<T>`.

```java
// findFirst: primer elemento (respeta orden)
Optional<String> primero = List.of("Ana", "Bruno", "Carlos").stream()
    .filter(n -> n.length() > 4)
    .findFirst(); // Optional["Bruno"]

// findAny: cualquier elemento (óptimo para parallel)
Optional<String> cualquiera = List.of("Ana", "Bruno", "Carlos").parallelStream()
    .filter(n -> n.length() > 4)
    .findAny(); // Puede ser "Bruno" o "Carlos" en parallel

// Ejemplo empresarial: buscar primer producto disponible
Optional<Producto> disponible = productos.stream()
    .filter(p -> p.stock() > 0)
    .filter(p -> p.precio().compareTo(presupuesto) <= 0)
    .findFirst();

disponible.ifPresentOrElse(
    p -> System.out.println("Encontrado: " + p.nombre()),
    () -> System.out.println("No hay productos disponibles en tu presupuesto")
);
```

### Diferencia entre findFirst y findAny

| Aspecto | `findFirst` | `findAny` |
|---------|------------|-----------|
| Stream secuencial | Primer elemento | Primer elemento (en la práctica) |
| Stream paralelo | Primer elemento (más lento) | Cualquiera (más rápido) |
| Determinista | Sí | No en parallel |
| Cuándo usar | Necesitas el primero exacto | Solo necesitas uno cualquiera |

## toArray()

Convierte el Stream a un array.

```java
// A Object[]
Object[] objArray = Stream.of("a", "b", "c").toArray();

// A String[] (con generator)
String[] strArray = Stream.of("a", "b", "c").toArray(String[]::new);

// Con IntStream
int[] numArray = IntStream.rangeClosed(1, 10).toArray();
```

## Ejemplo Empresarial Completo: Dashboard de Métricas

```java
/**
 * Servicio que genera métricas para un dashboard ejecutivo
 * combinando múltiples operaciones terminales.
 */
public class DashboardService {

    record Metrica(String nombre, Object valor) {}

    public List<Metrica> generarMetricas(List<Pedido> pedidos) {
        List<Metrica> metricas = new ArrayList<>();

        // Métrica 1: Total de pedidos
        metricas.add(new Metrica("total_pedidos", pedidos.stream().count()));

        // Métrica 2: Ingresos totales
        BigDecimal ingresos = pedidos.stream()
            .filter(p -> p.estado() != EstadoPedido.CANCELADO)
            .map(Pedido::total)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
        metricas.add(new Metrica("ingresos_totales", ingresos));

        // Métrica 3: Ticket promedio
        double ticketPromedio = pedidos.stream()
            .filter(p -> p.estado() != EstadoPedido.CANCELADO)
            .mapToDouble(p -> p.total().doubleValue())
            .average()
            .orElse(0.0);
        metricas.add(new Metrica("ticket_promedio", ticketPromedio));

        // Métrica 4: Pedido de mayor valor
        pedidos.stream()
            .max(Comparator.comparing(Pedido::total))
            .ifPresent(p -> metricas.add(
                new Metrica("pedido_mayor", p.id() + " ($" + p.total() + ")")
            ));

        // Métrica 5: Tasa de cancelación
        long cancelados = pedidos.stream()
            .filter(p -> p.estado() == EstadoPedido.CANCELADO)
            .count();
        double tasaCancelacion = pedidos.isEmpty() ? 0 :
            (double) cancelados / pedidos.size() * 100;
        metricas.add(new Metrica("tasa_cancelacion", tasaCancelacion + "%"));

        // Métrica 6: ¿Hay pedidos pendientes?
        boolean hayPendientes = pedidos.stream()
            .anyMatch(p -> p.estado() == EstadoPedido.PENDIENTE);
        metricas.add(new Metrica("hay_pendientes", hayPendientes));

        // Métrica 7: ¿Todos los pedidos tienen items?
        boolean todosConItems = pedidos.stream()
            .allMatch(p -> p.items() != null && !p.items().isEmpty());
        metricas.add(new Metrica("todos_con_items", todosConItems));

        // Métrica 8: Primer pedido del día
        pedidos.stream()
            .filter(p -> p.fecha().toLocalDate().equals(LocalDate.now()))
            .min(Comparator.comparing(Pedido::fecha))
            .ifPresent(p -> metricas.add(
                new Metrica("primer_pedido_hoy", p.id())
            ));

        return metricas;
    }
}
```

## Cuándo Usar Cada Operación Terminal

| Necesidad | Operación | Ejemplo |
|-----------|-----------|---------|
| Ejecutar acción por elemento | `forEach` | Enviar emails |
| Acumular en un solo valor | `reduce` | Sumar totales |
| Recolectar en colección | `collect` / `toList` | Lista de resultados |
| Encontrar extremos | `min` / `max` | Producto más caro |
| Contar | `count` | Pedidos pendientes |
| Verificar condición | `anyMatch` / `allMatch` | ¿Hay errores? |
| Buscar un elemento | `findFirst` / `findAny` | Primer disponible |
| Convertir a array | `toArray` | Para APIs legacy |

## Errores Comunes

### 1. Usar forEach para acumular resultados
```java
// MAL: mutable, inseguro en parallel
List<String> resultado = new ArrayList<>();
stream.forEach(s -> resultado.add(s));

// BIEN: usar collect o toList
List<String> resultado = stream.toList();
```

### 2. No manejar el Optional de findFirst/min/max
```java
// MAL: puede lanzar NoSuchElementException
String primero = lista.stream().findFirst().get();

// BIEN: manejar el caso vacío
String primero = lista.stream()
    .findFirst()
    .orElse("valor por defecto");
```

### 3. Confundir reduce identity con valor por defecto
```java
// El identity debe ser el elemento neutro de la operación
// Para suma: 0, para multiplicación: 1, para concatenación: ""

// MAL: identity incorrecto
int producto = Stream.of(2, 3, 4).reduce(0, (a, b) -> a * b); // Siempre 0!

// BIEN
int producto = Stream.of(2, 3, 4).reduce(1, (a, b) -> a * b); // 24
```

### 4. Usar count() para verificar existencia
```java
// MAL: procesa TODO el stream
if (stream.count() > 0) { ... }

// BIEN: short-circuit
if (stream.findAny().isPresent()) { ... }
```

## Buenas Prácticas

- Prefiere **`toList()`** (Java 16+) sobre `collect(Collectors.toList())` para listas inmutables
- Usa **`findAny()`** en parallel streams cuando no importa cuál elemento obtener
- Siempre **maneja el Optional** retornado por findFirst, min, max
- Usa **`anyMatch`/`noneMatch`** en vez de `filter().count() > 0`
- No uses **`forEach`** para construir resultados; usa `collect` o `reduce`
- El **identity de reduce** debe ser el elemento neutro de la operación

## Checklist

- [ ] Conozco todas las operaciones terminales principales
- [ ] Entiendo las tres formas de reduce y cuándo usar cada una
- [ ] Sé la diferencia entre collect y toList
- [ ] Manejo correctamente Optional en findFirst/min/max
- [ ] Conozco las operaciones short-circuiting
- [ ] Sé cuándo usar findFirst vs findAny

## FAQ

**P: ¿`toList()` y `collect(Collectors.toList())` son equivalentes?**
R: No exactamente. `toList()` (Java 16+) retorna una lista **inmutable**. `Collectors.toList()` retorna una lista **mutable** (ArrayList).

**P: ¿Puedo usar forEach en un stream paralelo?**
R: Sí, pero el orden no está garantizado. Usa `forEachOrdered` si necesitas orden.

**P: ¿`reduce` funciona bien con streams paralelos?**
R: Sí, siempre que la operación sea **asociativa** y el identity sea correcto.

**P: ¿Qué pasa si llamo a una terminal en un stream ya consumido?**
R: Lanza `IllegalStateException: stream has already been operated upon or closed`.

## Errores en Entrevistas

1. **"forEach retorna una lista"** - Falso. forEach retorna void.
2. **"reduce siempre retorna Optional"** - Falso. La versión con identity retorna T directamente.
3. **"count() es O(1)"** - No necesariamente. Si hay operaciones intermedias, debe procesarlas.
4. **"findFirst y findAny son idénticos"** - Solo en streams secuenciales. En paralelos, findAny es no determinista.

## Links Oficiales

- [Reduction Operations - Oracle](https://docs.oracle.com/javase/tutorial/collections/streams/reduction.html)
- [Stream Terminal Operations - Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html)

## Ejercicios

1. **Básico**: Usa `reduce` para encontrar la cadena más larga de una lista de strings (sin usar max()).
2. **Intermedio**: Implementa un método que reciba una lista de transacciones y retorne un `Map<String, BigDecimal>` con el total por categoría usando `collect`.
3. **Avanzado**: Crea un "motor de reglas de negocio" donde cada regla es un `Predicate`. Usa `allMatch`, `anyMatch` y `noneMatch` para validar un objeto contra diferentes conjuntos de reglas y generar un informe de cumplimiento.

---

> **Anterior**: [03 - Operaciones Intermedias](./03-operaciones-intermedias.md) | **Siguiente**: [05 - Collectors](./05-collectors.md)
