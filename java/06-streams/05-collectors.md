# 05 - Collectors en Java

## ¿Qué es un Collector?

Un `Collector` es una receta que define cómo **acumular** los elementos de un Stream en un resultado final. La clase `Collectors` proporciona un conjunto de Collectors predefinidos que cubren la mayoría de los casos de uso.

### Diagrama general

```mermaid
graph TD
    A[Collectors] --> B[A Colecciones]
    A --> C[A String]
    A --> D[Agrupamiento]
    A --> E[Partición]
    A --> F[Estadísticas]
    A --> G[Reducción]

    B --> B1[toList]
    B --> B2[toSet]
    B --> B3[toMap]
    B --> B4[toUnmodifiableList]
    B --> B5[toCollection]

    C --> C1[joining]

    D --> D1[groupingBy]
    D --> D2[groupingByConcurrent]

    E --> E1[partitioningBy]

    F --> F1[counting]
    F --> F2[summingInt/Double/Long]
    F --> F3[averagingInt/Double/Long]
    F --> F4[summarizingInt/Double/Long]
    F --> F5[minBy / maxBy]

    G --> G1[reducing]
    G --> G2[collectingAndThen]
    G --> G3[mapping]
    G --> G4[flatMapping]
    G --> G5[filtering]
    G --> G6[teeing]
```

## toList(), toSet(), toCollection()

```java
// toList() - retorna ArrayList mutable
List<String> lista = nombres.stream()
    .filter(n -> n.length() > 3)
    .collect(Collectors.toList());

// toUnmodifiableList() - retorna lista inmutable (Java 10+)
List<String> inmutable = nombres.stream()
    .collect(Collectors.toUnmodifiableList());

// Stream.toList() - retorna lista inmutable (Java 16+, preferido)
List<String> inmutable2 = nombres.stream()
    .filter(n -> n.length() > 3)
    .toList();

// toSet() - retorna HashSet
Set<String> set = nombres.stream()
    .map(String::toLowerCase)
    .collect(Collectors.toSet());

// toCollection() - especificar la colección exacta
TreeSet<String> treeSet = nombres.stream()
    .collect(Collectors.toCollection(TreeSet::new));

LinkedList<String> linkedList = nombres.stream()
    .collect(Collectors.toCollection(LinkedList::new));
```

### Tabla comparativa de collectors a colecciones

| Collector | Tipo retornado | Mutable | Null values | Duplicados |
|-----------|---------------|---------|-------------|------------|
| `toList()` | `ArrayList` | Sí | Sí | Sí |
| `toUnmodifiableList()` | Inmutable | No | No | Sí |
| `Stream.toList()` | Inmutable | No | Sí | Sí |
| `toSet()` | `HashSet` | Sí | Sí | No |
| `toUnmodifiableSet()` | Inmutable | No | No | No |
| `toCollection(TreeSet::new)` | `TreeSet` | Sí | Depende | No |

## toMap()

Crea un `Map` a partir de los elementos del Stream.

```java
// Forma básica: clave y valor
Map<Long, String> idANombre = empleados.stream()
    .collect(Collectors.toMap(
        Empleado::id,        // función para la clave
        Empleado::nombre     // función para el valor
    ));

// Con manejo de claves duplicadas (merge function)
Map<String, Empleado> porNombre = empleados.stream()
    .collect(Collectors.toMap(
        Empleado::nombre,
        Function.identity(),
        (existente, nuevo) -> nuevo  // Si hay clave duplicada, quédate con el nuevo
    ));

// Con tipo de Map específico
Map<String, BigDecimal> preciosPorSku = productos.stream()
    .collect(Collectors.toMap(
        Producto::sku,
        Producto::precio,
        (a, b) -> a,               // En caso de duplicado, mantener el primero
        TreeMap::new                 // Usar TreeMap (ordenado por clave)
    ));

// Ejemplo empresarial: mapa de configuración
Map<String, String> config = propiedades.stream()
    .collect(Collectors.toMap(
        Propiedad::clave,
        Propiedad::valor,
        (old, newVal) -> newVal     // Última configuración gana
    ));
```

### Errores comunes con toMap

```java
// ERROR: IllegalStateException si hay claves duplicadas sin merge function
// empleados.stream().collect(Collectors.toMap(Empleado::departamento, Function.identity()));
// Si dos empleados tienen el mismo departamento -> EXCEPCIÓN

// ERROR: NullPointerException si algún valor es null
// Collectors.toMap no acepta valores null en la función de valor
// Solución: usar un HashMap manual
Map<Long, String> mapa = empleados.stream()
    .collect(
        HashMap::new,
        (map, e) -> map.put(e.id(), e.telefono()), // telefono puede ser null
        HashMap::putAll
    );
```

## groupingBy()

Agrupa elementos según una función clasificadora. Es el equivalente a `GROUP BY` de SQL.

```java
// Agrupar empleados por departamento
Map<String, List<Empleado>> porDepto = empleados.stream()
    .collect(Collectors.groupingBy(Empleado::departamento));
// {"Ventas": [emp1, emp2], "IT": [emp3, emp4], ...}

// groupingBy con downstream collector: contar por grupo
Map<String, Long> cantidadPorDepto = empleados.stream()
    .collect(Collectors.groupingBy(
        Empleado::departamento,
        Collectors.counting()
    ));
// {"Ventas": 5, "IT": 12, "RRHH": 3}

// groupingBy con downstream: suma de salarios por departamento
Map<String, Double> salarioPorDepto = empleados.stream()
    .collect(Collectors.groupingBy(
        Empleado::departamento,
        Collectors.summingDouble(Empleado::salario)
    ));

// groupingBy con downstream: promedio de salarios
Map<String, Double> promedioPorDepto = empleados.stream()
    .collect(Collectors.groupingBy(
        Empleado::departamento,
        Collectors.averagingDouble(Empleado::salario)
    ));

// groupingBy con tipo de Map ordenado
Map<String, List<Empleado>> porDeptoOrdenado = empleados.stream()
    .collect(Collectors.groupingBy(
        Empleado::departamento,
        TreeMap::new,                    // Mapa ordenado
        Collectors.toList()
    ));

// groupingBy anidado: por departamento y luego por rol
Map<String, Map<String, List<Empleado>>> porDeptoYRol = empleados.stream()
    .collect(Collectors.groupingBy(
        Empleado::departamento,
        Collectors.groupingBy(Empleado::rol)
    ));
```

### Ejemplo empresarial: informe de ventas agrupado

```java
/**
 * Genera un informe completo de ventas usando groupingBy con diferentes
 * downstream collectors.
 */
public class InformeVentasService {

    record Venta(String producto, String region, String vendedor,
                 BigDecimal monto, LocalDate fecha) {}

    public void generarInforme(List<Venta> ventas) {
        // 1. Ventas por región
        Map<String, List<Venta>> porRegion = ventas.stream()
            .collect(Collectors.groupingBy(Venta::region));

        // 2. Total de ventas por región
        Map<String, BigDecimal> totalPorRegion = ventas.stream()
            .collect(Collectors.groupingBy(
                Venta::region,
                Collectors.reducing(BigDecimal.ZERO, Venta::monto, BigDecimal::add)
            ));

        // 3. Mejor vendedor por región
        Map<String, Optional<Venta>> mejorVendedorPorRegion = ventas.stream()
            .collect(Collectors.groupingBy(
                Venta::region,
                Collectors.maxBy(Comparator.comparing(Venta::monto))
            ));

        // 4. Productos vendidos por región (nombres únicos)
        Map<String, Set<String>> productosPorRegion = ventas.stream()
            .collect(Collectors.groupingBy(
                Venta::region,
                Collectors.mapping(Venta::producto, Collectors.toSet())
            ));

        // 5. Estadísticas completas por región
        Map<String, DoubleSummaryStatistics> statsPorRegion = ventas.stream()
            .collect(Collectors.groupingBy(
                Venta::region,
                Collectors.summarizingDouble(v -> v.monto().doubleValue())
            ));

        statsPorRegion.forEach((region, stats) -> {
            System.out.printf("Región: %s%n", region);
            System.out.printf("  Ventas: %d%n", stats.getCount());
            System.out.printf("  Total: $%.2f%n", stats.getSum());
            System.out.printf("  Promedio: $%.2f%n", stats.getAverage());
            System.out.printf("  Máximo: $%.2f%n", stats.getMax());
            System.out.printf("  Mínimo: $%.2f%n%n", stats.getMin());
        });
    }
}
```

## partitioningBy()

Divide los elementos en **exactamente dos grupos** según un predicado booleano. Siempre retorna un `Map<Boolean, List<T>>` con dos entradas (true y false).

```java
// Particionar números en pares e impares
Map<Boolean, List<Integer>> paridad = IntStream.rangeClosed(1, 10)
    .boxed()
    .collect(Collectors.partitioningBy(n -> n % 2 == 0));
// {true: [2, 4, 6, 8, 10], false: [1, 3, 5, 7, 9]}

// Particionar empleados: salario alto vs bajo
Map<Boolean, List<Empleado>> porSalario = empleados.stream()
    .collect(Collectors.partitioningBy(e -> e.salario() > 50000));
List<Empleado> salarioAlto = porSalario.get(true);
List<Empleado> salarioBajo = porSalario.get(false);

// partitioningBy con downstream collector
Map<Boolean, Long> conteoAprobados = estudiantes.stream()
    .collect(Collectors.partitioningBy(
        e -> e.nota() >= 6.0,
        Collectors.counting()
    ));
// {true: 25, false: 5} -> 25 aprobados, 5 reprobados

// Ejemplo empresarial: pedidos válidos vs inválidos
Map<Boolean, List<Pedido>> validacion = pedidos.stream()
    .collect(Collectors.partitioningBy(this::esValido));

List<Pedido> validos = validacion.get(true);     // Procesar
List<Pedido> invalidos = validacion.get(false);  // Reportar errores
```

### Diferencia entre groupingBy y partitioningBy

| Aspecto | `groupingBy` | `partitioningBy` |
|---------|-------------|-----------------|
| Clasificador | `Function<T, K>` (cualquier tipo) | `Predicate<T>` (solo boolean) |
| Número de grupos | Variable (tantos como valores distintos) | Exactamente 2 (true/false) |
| Grupos vacíos | No aparecen en el mapa | Siempre presentes (pueden estar vacíos) |
| Uso típico | Categorización múltiple | Separar en dos grupos |

## joining()

Concatena elementos `String` con un separador opcional, prefijo y sufijo.

```java
// Solo concatenar
String concatenado = Stream.of("A", "B", "C")
    .collect(Collectors.joining());
// "ABC"

// Con separador
String csv = Stream.of("Ana", "Bruno", "Carlos")
    .collect(Collectors.joining(", "));
// "Ana, Bruno, Carlos"

// Con separador, prefijo y sufijo
String json = Stream.of("\"nombre\"", "\"edad\"", "\"email\"")
    .collect(Collectors.joining(", ", "[", "]"));
// "[\"nombre\", \"edad\", \"email\"]"

// Ejemplo empresarial: generar SQL IN clause
String inClause = ids.stream()
    .map(String::valueOf)
    .collect(Collectors.joining(", ", "WHERE id IN (", ")"));
// "WHERE id IN (1, 2, 3, 4, 5)"

// Generar reporte de texto
String reporte = empleados.stream()
    .map(e -> String.format("%-20s %-15s $%,.2f", e.nombre(), e.departamento(), e.salario()))
    .collect(Collectors.joining("\n",
        "=== REPORTE DE EMPLEADOS ===\n",
        "\n=== FIN DEL REPORTE ==="));
```

## counting(), summingInt/Double/Long(), averagingInt/Double/Long()

Collectors para estadísticas numéricas, típicamente usados como **downstream collectors** de `groupingBy`.

```java
// counting: contar elementos
Long total = empleados.stream()
    .collect(Collectors.counting());

// summingDouble: sumar valores
Double totalSalarios = empleados.stream()
    .collect(Collectors.summingDouble(Empleado::salario));

// averagingDouble: calcular promedio
Double promedioSalario = empleados.stream()
    .collect(Collectors.averagingDouble(Empleado::salario));

// summarizingDouble: estadísticas completas
DoubleSummaryStatistics stats = empleados.stream()
    .collect(Collectors.summarizingDouble(Empleado::salario));
System.out.println("Count: " + stats.getCount());
System.out.println("Sum: " + stats.getSum());
System.out.println("Average: " + stats.getAverage());
System.out.println("Min: " + stats.getMin());
System.out.println("Max: " + stats.getMax());

// Como downstream de groupingBy
Map<String, Double> promedioPorDepto = empleados.stream()
    .collect(Collectors.groupingBy(
        Empleado::departamento,
        Collectors.averagingDouble(Empleado::salario)
    ));
```

## Collectors Avanzados

### collectingAndThen()

Aplica una transformación final al resultado del collector:

```java
// Recolectar en lista inmutable
List<String> inmutable = nombres.stream()
    .collect(Collectors.collectingAndThen(
        Collectors.toList(),
        Collections::unmodifiableList
    ));

// Obtener el máximo y extraer del Optional
String maximo = nombres.stream()
    .collect(Collectors.collectingAndThen(
        Collectors.maxBy(Comparator.naturalOrder()),
        opt -> opt.orElse("N/A")
    ));

// Contar y convertir a int
int cantidad = empleados.stream()
    .collect(Collectors.collectingAndThen(
        Collectors.counting(),
        Long::intValue
    ));
```

### mapping() y flatMapping()

Aplica una transformación antes de pasar al downstream collector:

```java
// mapping: como downstream de groupingBy
// Obtener nombres de empleados por departamento (en vez de objetos Empleado)
Map<String, List<String>> nombresPorDepto = empleados.stream()
    .collect(Collectors.groupingBy(
        Empleado::departamento,
        Collectors.mapping(Empleado::nombre, Collectors.toList())
    ));

// flatMapping (Java 9+): aplana antes de recolectar
// Obtener todos los tags únicos por categoría de producto
Map<String, Set<String>> tagsPorCategoria = productos.stream()
    .collect(Collectors.groupingBy(
        Producto::categoria,
        Collectors.flatMapping(
            p -> p.tags().stream(),   // List<String> -> Stream<String>
            Collectors.toSet()
        )
    ));
```

### filtering() (Java 9+)

Aplica un filtro como downstream collector:

```java
// Filtrar dentro de cada grupo
// Empleados con salario > 50000, agrupados por departamento
Map<String, List<Empleado>> bienPagadosPorDepto = empleados.stream()
    .collect(Collectors.groupingBy(
        Empleado::departamento,
        Collectors.filtering(
            e -> e.salario() > 50000,
            Collectors.toList()
        )
    ));
// Diferencia con filter antes del groupingBy: aquí los departamentos
// sin empleados bien pagados aparecen con lista vacía
```

### teeing() (Java 12+)

Combina **dos collectors** en uno solo, fusionando sus resultados:

```java
// Calcular promedio y conteo en una sola pasada
record PromedioYConteo(double promedio, long conteo) {}

PromedioYConteo resultado = empleados.stream()
    .collect(Collectors.teeing(
        Collectors.averagingDouble(Empleado::salario),  // Collector 1
        Collectors.counting(),                            // Collector 2
        PromedioYConteo::new                              // Función merger
    ));

// Min y Max en una sola pasada
record Rango(Optional<Empleado> min, Optional<Empleado> max) {}

Rango rangoSalarios = empleados.stream()
    .collect(Collectors.teeing(
        Collectors.minBy(Comparator.comparing(Empleado::salario)),
        Collectors.maxBy(Comparator.comparing(Empleado::salario)),
        Rango::new
    ));

// Ejemplo empresarial: resumen de pedidos
record ResumenPedidos(long cantidad, BigDecimal total) {}

ResumenPedidos resumen = pedidos.stream()
    .collect(Collectors.teeing(
        Collectors.counting(),
        Collectors.reducing(BigDecimal.ZERO, Pedido::total, BigDecimal::add),
        ResumenPedidos::new
    ));
```

## Ejemplo Empresarial Completo: ETL con Collectors

```java
/**
 * Pipeline ETL completo usando Collectors para generar múltiples reportes
 * a partir de una lista de transacciones.
 */
public class ReporteTransacciones {

    record Transaccion(String cuenta, String tipo, String categoria,
                       BigDecimal monto, LocalDate fecha, boolean esCredito) {}

    record ReporteCompleto(
        Map<String, BigDecimal> totalPorCategoria,
        Map<Boolean, List<Transaccion>> creditosYDebitos,
        Map<String, DoubleSummaryStatistics> statsPorCuenta,
        String resumenTexto,
        long totalTransacciones,
        BigDecimal montoTotal
    ) {}

    public ReporteCompleto generarReporte(List<Transaccion> transacciones) {
        // 1. Total por categoría
        Map<String, BigDecimal> totalPorCategoria = transacciones.stream()
            .collect(Collectors.groupingBy(
                Transaccion::categoria,
                Collectors.reducing(BigDecimal.ZERO, Transaccion::monto, BigDecimal::add)
            ));

        // 2. Separar créditos y débitos
        Map<Boolean, List<Transaccion>> creditosYDebitos = transacciones.stream()
            .collect(Collectors.partitioningBy(Transaccion::esCredito));

        // 3. Estadísticas por cuenta
        Map<String, DoubleSummaryStatistics> statsPorCuenta = transacciones.stream()
            .collect(Collectors.groupingBy(
                Transaccion::cuenta,
                Collectors.summarizingDouble(t -> t.monto().doubleValue())
            ));

        // 4. Resumen en texto
        String resumenTexto = transacciones.stream()
            .map(t -> String.format("%s | %s | $%s", t.cuenta(), t.categoria(), t.monto()))
            .collect(Collectors.joining("\n", "--- TRANSACCIONES ---\n", "\n--- FIN ---"));

        // 5. Conteo y total usando teeing
        record ConteoYTotal(long conteo, BigDecimal total) {}
        ConteoYTotal ct = transacciones.stream()
            .collect(Collectors.teeing(
                Collectors.counting(),
                Collectors.reducing(BigDecimal.ZERO, Transaccion::monto, BigDecimal::add),
                ConteoYTotal::new
            ));

        return new ReporteCompleto(
            totalPorCategoria, creditosYDebitos, statsPorCuenta,
            resumenTexto, ct.conteo(), ct.total()
        );
    }
}
```

## Errores Comunes

### 1. toMap sin merge function cuando hay duplicados
```java
// MAL: IllegalStateException con claves duplicadas
Map<String, Empleado> mapa = empleados.stream()
    .collect(Collectors.toMap(Empleado::departamento, Function.identity()));

// BIEN: especificar merge function
Map<String, Empleado> mapa = empleados.stream()
    .collect(Collectors.toMap(
        Empleado::departamento,
        Function.identity(),
        (e1, e2) -> e1  // Mantener el primero
    ));
```

### 2. Confundir filter().collect(groupingBy()) con groupingBy(filtering())
```java
// filter ANTES de groupingBy: departamentos sin match NO aparecen
Map<String, List<Empleado>> a = empleados.stream()
    .filter(e -> e.salario() > 50000)
    .collect(Collectors.groupingBy(Empleado::departamento));
// Si "RRHH" no tiene nadie con salario > 50000, "RRHH" no aparece

// filtering DENTRO de groupingBy: departamentos sin match SÍ aparecen (lista vacía)
Map<String, List<Empleado>> b = empleados.stream()
    .collect(Collectors.groupingBy(
        Empleado::departamento,
        Collectors.filtering(e -> e.salario() > 50000, Collectors.toList())
    ));
// "RRHH" aparece con lista vacía: []
```

### 3. Ignorar el tipo de colección retornada
```java
// Collectors.toList() retorna ArrayList MUTABLE
// Collectors.toUnmodifiableList() y Stream.toList() retornan INMUTABLE
List<String> mutable = stream.collect(Collectors.toList());
mutable.add("nuevo"); // OK

List<String> inmutable = stream.toList();
inmutable.add("nuevo"); // UnsupportedOperationException
```

## Buenas Prácticas

- Usa **`Stream.toList()`** (Java 16+) en vez de `Collectors.toList()` cuando quieras inmutabilidad
- Siempre proporciona **merge function** en `toMap()` a menos que estés seguro de claves únicas
- Usa **`teeing()`** (Java 12+) para combinar dos cálculos en una sola pasada
- Prefiere **downstream collectors** sobre múltiples pasadas por los datos
- Usa **`collectingAndThen`** para transformar el resultado final
- Para **SQL-like queries**, piensa en groupingBy como GROUP BY y los downstream como funciones de agregación

## Checklist

- [ ] Domino toList, toSet, toMap y toCollection
- [ ] Sé usar groupingBy con downstream collectors
- [ ] Entiendo la diferencia entre partitioningBy y groupingBy
- [ ] Conozco joining con separador, prefijo y sufijo
- [ ] Sé usar collectors avanzados: teeing, collectingAndThen, mapping, filtering
- [ ] Conozco las diferencias entre listas mutables e inmutables

## FAQ

**P: ¿Puedo crear mi propio Collector?**
R: Sí, implementando `Collector<T, A, R>` o usando `Collector.of(supplier, accumulator, combiner, finisher)`.

**P: ¿groupingBy mantiene el orden de inserción?**
R: Con HashMap (default), no. Usa `LinkedHashMap::new` como segundo argumento para mantener orden.

**P: ¿Cuándo usar reducing() vs reduce()?**
R: `reduce()` es operación terminal del stream. `Collectors.reducing()` es un downstream collector para usar dentro de `groupingBy`.

**P: ¿teeing() es eficiente?**
R: Sí, procesa los datos en una sola pasada aplicando ambos collectors simultáneamente.

## Errores en Entrevistas

1. **"toList() siempre retorna una lista inmutable"** - Depende. `Collectors.toList()` retorna mutable; `Stream.toList()` retorna inmutable.
2. **"groupingBy requiere Comparable en la clave"** - Falso. Solo necesita `equals()`/`hashCode()`. Comparable solo si usas TreeMap.
3. **"partitioningBy puede tener más de dos grupos"** - Falso. Siempre exactamente dos: true y false.

## Links Oficiales

- [Collectors Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Collectors.html)
- [Reduction Operations - Oracle](https://docs.oracle.com/javase/tutorial/collections/streams/reduction.html)

## Ejercicios

1. **Básico**: Usa `groupingBy` y `counting` para contar cuántas veces aparece cada palabra en una lista de strings.
2. **Intermedio**: Dado un stream de empleados, genera un `Map<String, String>` donde la clave es el departamento y el valor es un string con los nombres separados por coma, usando `groupingBy` + `mapping` + `joining`.
3. **Avanzado**: Implementa un Collector personalizado que calcule la mediana de un stream de doubles.

---

> **Anterior**: [04 - Operaciones Terminales](./04-operaciones-terminales.md) | **Siguiente**: [06 - Streams Paralelos](./06-streams-paralelos.md)
