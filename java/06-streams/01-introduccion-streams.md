# 01 - Introducción a Streams en Java

## ¿Qué es un Stream?

Un **Stream** en Java es una secuencia de elementos que soporta **operaciones de procesamiento** declarativas y funcionales. Introducido en Java 8, el Stream API permite expresar transformaciones complejas de datos de forma concisa, legible y potencialmente paralela.

Un Stream **no es una estructura de datos**. No almacena elementos. Es una **vista** sobre una fuente de datos (colección, array, generador) que define una cadena de operaciones a aplicar.

### Analogía

Piensa en un Stream como una **línea de ensamblaje** en una fábrica:
- La **fuente** es el almacén de materias primas
- Las **operaciones intermedias** son las estaciones de trabajo (filtrar, transformar, ordenar)
- La **operación terminal** es el empaquetado final que produce el resultado

```java
// Estilo imperativo (pre-Streams): CÓMO hacerlo
List<String> nombresLargos = new ArrayList<>();
for (String nombre : nombres) {
    if (nombre.length() > 5) {
        nombresLargos.add(nombre.toUpperCase());
    }
}
Collections.sort(nombresLargos);

// Estilo declarativo (Streams): QUÉ hacer
List<String> nombresLargos = nombres.stream()
    .filter(n -> n.length() > 5)
    .map(String::toUpperCase)
    .sorted()
    .toList();
```

## Stream Pipeline (Tubería)

Un pipeline de Stream consta de tres partes:

```mermaid
flowchart LR
    A["FUENTE<br/>Collection, Array,<br/>Generador, I/O"] --> B["OPERACIONES INTERMEDIAS<br/>filter, map, flatMap,<br/>sorted, distinct..."]
    B --> C["OPERACIÓN TERMINAL<br/>collect, forEach, reduce,<br/>count, findFirst..."]

    style A fill:#e3f2fd
    style B fill:#fff3e0
    style C fill:#e8f5e9
```

```java
// Pipeline completo
List<String> resultado = empleados.stream()        // 1. FUENTE: stream desde lista
    .filter(e -> e.salario() > 50000)              // 2. INTERMEDIA: filtrar
    .map(Empleado::nombre)                          // 2. INTERMEDIA: transformar
    .sorted()                                       // 2. INTERMEDIA: ordenar
    .toList();                                      // 3. TERMINAL: recolectar
```

### Características clave del pipeline

| Característica | Descripción |
|---------------|-------------|
| **Declarativo** | Describes QUÉ quieres, no CÓMO obtenerlo |
| **Encadenable** | Las operaciones intermedias retornan un nuevo Stream |
| **Lazy** | Las operaciones intermedias no se ejecutan hasta la terminal |
| **Un solo uso** | Un Stream no se puede reutilizar después de la operación terminal |
| **No modifica la fuente** | El Stream original no se altera |

## Lazy Evaluation (Evaluación Perezosa)

La evaluación lazy es uno de los conceptos más importantes de los Streams. Las operaciones intermedias **no se ejecutan inmediatamente**; se acumulan como una "receta" que solo se ejecuta cuando se invoca la operación terminal.

### Demostración de lazy evaluation

```java
/**
 * Este ejemplo demuestra que las operaciones intermedias NO se ejecutan
 * hasta que se invoca una operación terminal.
 */
public class LazyEvaluationDemo {
    public static void main(String[] args) {
        List<String> nombres = List.of("Ana", "Roberto", "María", "Carlos", "Elena");

        // Esto NO ejecuta nada todavía - solo define el pipeline
        Stream<String> streamPendiente = nombres.stream()
            .filter(n -> {
                System.out.println("Filtrando: " + n);
                return n.length() > 4;
            })
            .map(n -> {
                System.out.println("Mapeando: " + n);
                return n.toUpperCase();
            });

        System.out.println("--- Aún no se ha ejecutado nada ---");

        // AHORA se ejecuta todo, cuando se invoca la terminal
        List<String> resultado = streamPendiente.toList();

        System.out.println("Resultado: " + resultado);
    }
}
// Output:
// --- Aún no se ha ejecutado nada ---
// Filtrando: Ana
// Filtrando: Roberto
// Mapeando: Roberto        <-- Se procesa elemento por elemento
// Filtrando: María
// Mapeando: María
// Filtrando: Carlos
// Mapeando: Carlos
// Filtrando: Elena
// Mapeando: Elena
// Resultado: [ROBERTO, MARÍA, CARLOS, ELENA]
```

### Short-circuiting: lazy evaluation optimizada

Algunas operaciones permiten **cortar temprano** el procesamiento:

```java
// findFirst() detiene el procesamiento al encontrar el primer match
Optional<String> primero = nombres.stream()
    .filter(n -> {
        System.out.println("Evaluando: " + n);
        return n.startsWith("M");
    })
    .findFirst();

// Solo evalúa: Ana, Roberto, María (se detiene al encontrar María)
// NO evalúa Carlos ni Elena
```

```java
// limit() también es short-circuiting
List<String> dosPrimeros = nombres.stream()
    .filter(n -> n.length() > 3)
    .peek(n -> System.out.println("Procesando: " + n))
    .limit(2)
    .toList();
// Solo procesa hasta obtener 2 elementos que pasen el filtro
```

### Diagrama de ejecución lazy vs eager

```mermaid
flowchart TD
    subgraph Eager ["Evaluación Eager (sin streams)"]
        E1["Paso 1: Filtrar TODOS<br/>[A,B,C,D,E] → [B,D,E]"]
        E2["Paso 2: Mapear TODOS<br/>[B,D,E] → [b,d,e]"]
        E3["Paso 3: Tomar primero<br/>[b,d,e] → b"]
        E1 --> E2 --> E3
    end

    subgraph Lazy ["Evaluación Lazy (streams)"]
        L1["Elemento A: filtrar → NO pasa"]
        L2["Elemento B: filtrar → pasa → mapear → RESULTADO"]
        L3["Elementos C,D,E: NUNCA se procesan"]
        L1 --> L2
        L2 -.->|"short-circuit"| L3
    end

    style Eager fill:#ffebee
    style Lazy fill:#e8f5e9
```

## Streams vs Colecciones

| Aspecto | Colección | Stream |
|---------|-----------|--------|
| **Propósito** | Almacenar datos | Procesar datos |
| **Almacenamiento** | Sí, en memoria | No almacena |
| **Iteración** | Externa (for, iterator) | Interna (el stream itera) |
| **Reutilizable** | Sí, múltiples veces | No, un solo uso |
| **Evaluación** | Eager (inmediata) | Lazy (diferida) |
| **Modifica fuente** | Sí (add, remove) | No (inmutable) |
| **Tamaño** | Finito | Puede ser infinito |
| **Paralelismo** | Manual (threads) | `.parallelStream()` |

## Un Solo Uso

Un Stream solo puede consumirse una vez. Intentar reutilizarlo lanza `IllegalStateException`:

```java
Stream<String> stream = List.of("a", "b", "c").stream();

// Primera operación terminal: OK
long count = stream.count();

// Segunda operación terminal: ERROR
// stream.forEach(System.out::println); // IllegalStateException: stream has already been operated upon
```

```java
// Si necesitas ejecutar múltiples operaciones, crea un nuevo stream cada vez
List<String> datos = List.of("a", "b", "c");

long count = datos.stream().count();                    // Stream nuevo
String primero = datos.stream().findFirst().orElse("");  // Stream nuevo
List<String> upper = datos.stream().map(String::toUpperCase).toList(); // Stream nuevo
```

## Ejemplo Empresarial: Sistema de Pedidos

```java
/**
 * Modelo de datos para un sistema de e-commerce.
 */
public record Producto(String sku, String nombre, String categoria, BigDecimal precio) {}

public record ItemPedido(Producto producto, int cantidad) {
    public BigDecimal subtotal() {
        return producto.precio().multiply(BigDecimal.valueOf(cantidad));
    }
}

public record Pedido(
    Long id,
    String cliente,
    LocalDateTime fecha,
    List<ItemPedido> items,
    EstadoPedido estado
) {
    public BigDecimal total() {
        return items.stream()
            .map(ItemPedido::subtotal)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
    }
}

public enum EstadoPedido { PENDIENTE, PROCESANDO, ENVIADO, ENTREGADO, CANCELADO }

/**
 * Servicio que demuestra el poder de Streams en un contexto empresarial.
 */
public class PedidoService {
    private final List<Pedido> pedidos;

    public PedidoService(List<Pedido> pedidos) {
        this.pedidos = pedidos;
    }

    // Total de ventas del mes actual
    public BigDecimal ventasDelMes() {
        LocalDateTime inicioMes = LocalDate.now().withDayOfMonth(1).atStartOfDay();
        return pedidos.stream()
            .filter(p -> p.fecha().isAfter(inicioMes))
            .filter(p -> p.estado() != EstadoPedido.CANCELADO)
            .map(Pedido::total)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    // Top 5 productos más vendidos
    public List<String> top5Productos() {
        return pedidos.stream()
            .filter(p -> p.estado() != EstadoPedido.CANCELADO)
            .flatMap(p -> p.items().stream())
            .collect(Collectors.groupingBy(
                item -> item.producto().nombre(),
                Collectors.summingInt(ItemPedido::cantidad)
            ))
            .entrySet().stream()
            .sorted(Map.Entry.<String, Integer>comparingByValue().reversed())
            .limit(5)
            .map(Map.Entry::getKey)
            .toList();
    }

    // Clientes con pedidos pendientes
    public Set<String> clientesConPendientes() {
        return pedidos.stream()
            .filter(p -> p.estado() == EstadoPedido.PENDIENTE)
            .map(Pedido::cliente)
            .collect(Collectors.toSet());
    }

    // Resumen por estado
    public Map<EstadoPedido, Long> resumenPorEstado() {
        return pedidos.stream()
            .collect(Collectors.groupingBy(
                Pedido::estado,
                Collectors.counting()
            ));
    }
}
```

## Ventajas de los Streams

1. **Código declarativo**: expresas la intención, no el mecanismo
2. **Composición**: encadenas operaciones como bloques de construcción
3. **Lazy evaluation**: solo se procesa lo necesario
4. **Paralelismo fácil**: `.parallelStream()` sin gestionar threads
5. **Inmutabilidad**: no modifica la fuente de datos
6. **Integración con Optional**: manejo seguro de valores nulos

## Desventajas y Limitaciones

1. **Debugging más difícil**: los stack traces con lambdas son menos claros
2. **Rendimiento**: para colecciones pequeñas, un for puede ser más rápido
3. **Un solo uso**: no puedes reutilizar un Stream
4. **Curva de aprendizaje**: la API es amplia y los errores de compilación pueden ser crípticos
5. **No siempre más legible**: pipelines muy largos pueden ser difíciles de leer

## Cuándo Usar Streams

### Usar cuando:
- Necesitas **filtrar, transformar, agrupar** datos de una colección
- Las operaciones son **cadenas de transformaciones** limpias
- Quieres **paralelismo** con poco esfuerzo
- El código imperativo equivalente sería **verboso y difícil de leer**

### No usar cuando:
- Necesitas **modificar** los elementos durante la iteración
- El loop es **simple** (un for-each directo)
- Necesitas **controlar índices** o el flujo de iteración
- El rendimiento es **crítico** y la colección es muy pequeña

## Errores Comunes

### 1. Reutilizar un stream
```java
Stream<String> s = lista.stream();
s.count();
s.forEach(System.out::println); // IllegalStateException
```

### 2. Modificar la fuente durante el stream
```java
// MAL: ConcurrentModificationException
lista.stream().forEach(item -> lista.remove(item));

// BIEN: recolectar a nueva lista
List<String> filtrados = lista.stream()
    .filter(item -> !item.isEmpty())
    .toList();
```

### 3. Usar streams para efectos secundarios
```java
// MAL: usar map para efectos secundarios
lista.stream()
    .map(item -> { guardarEnDB(item); return item; }) // Anti-patrón
    .toList();

// BIEN: usar forEach para efectos secundarios
lista.stream().forEach(item -> guardarEnDB(item));
```

### 4. Ignorar el resultado de operaciones terminales
```java
// MAL: el stream no hace nada sin terminal
lista.stream()
    .filter(x -> x > 0)
    .map(x -> x * 2); // NO HAY OPERACIÓN TERMINAL - no se ejecuta nada
```

## Buenas Prácticas

- Mantén los **pipelines cortos** y legibles (máximo 5-7 operaciones)
- Usa **method references** cuando mejoren la legibilidad: `.map(String::toUpperCase)`
- **No mutes estado** dentro de lambdas de streams
- Prefiere **`.toList()`** (Java 16+) sobre `.collect(Collectors.toList())`
- **Extrae lambdas complejas** a métodos con nombre descriptivo
- Usa **`peek()`** solo para debugging, no para efectos secundarios en producción

## Checklist

- [ ] Entiendo qué es un Stream y en qué se diferencia de una colección
- [ ] Conozco las tres partes del pipeline: fuente, intermedias, terminal
- [ ] Comprendo la evaluación lazy y el short-circuiting
- [ ] Sé que un Stream es de un solo uso
- [ ] Puedo reescribir loops imperativos como pipelines de Stream
- [ ] Conozco cuándo es apropiado usar Streams y cuándo no

## FAQ

**P: ¿Los Streams son más rápidos que los loops?**
R: No necesariamente. Para colecciones pequeñas, los loops pueden ser más rápidos debido al overhead de crear el pipeline. Los Streams brillan en legibilidad y en paralelismo con grandes volúmenes de datos.

**P: ¿Puedo usar Streams con arrays?**
R: Sí, con `Arrays.stream(array)` o `Stream.of(elem1, elem2, ...)`.

**P: ¿Los Streams modifican la colección original?**
R: No. Los Streams producen resultados nuevos sin alterar la fuente.

**P: ¿Qué pasa si el Stream es infinito y no uso limit()?**
R: Si la operación terminal no es short-circuiting (como `count()`), el programa se ejecutará indefinidamente.

## Errores en Entrevistas

1. **"Los Streams almacenan datos"** - Falso. Son vistas de procesamiento, no almacenan.
2. **"Las operaciones intermedias se ejecutan inmediatamente"** - Falso. Son lazy.
3. **"Los Streams siempre son más rápidos que loops"** - Falso. Depende del contexto.
4. **"Se puede usar un Stream varias veces"** - Falso. Un solo uso.

## Links Oficiales

- [Stream API - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/collections/streams/)
- [Stream - Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html)
- [Package java.util.stream](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/package-summary.html)

## Ejercicios

1. **Básico**: Dada una lista de enteros, usa Streams para obtener la suma de los números pares mayores que 10.
2. **Intermedio**: Dada una lista de `Empleado(nombre, departamento, salario)`, obtén el nombre del empleado con mayor salario por cada departamento.
3. **Avanzado**: Implementa un "pipeline de procesamiento de texto" con Streams que lea líneas de un archivo, elimine vacías, convierta a minúsculas, cuente la frecuencia de cada palabra y muestre las 10 más frecuentes.

---

> **Siguiente**: [02 - Creación de Streams](./02-creacion-streams.md)
