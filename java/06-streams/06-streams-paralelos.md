# 06 - Streams Paralelos en Java

## ¿Qué son los Streams Paralelos?

Los streams paralelos permiten procesar datos aprovechando **múltiples núcleos del procesador** sin escribir código de concurrencia manual. Internamente, Java divide el trabajo en subtareas que se ejecutan en el **ForkJoinPool** común.

```java
// Stream secuencial
long count = datos.stream()
    .filter(d -> d.isValido())
    .count();

// Stream paralelo - misma lógica, múltiples threads
long count = datos.parallelStream()
    .filter(d -> d.isValido())
    .count();

// O convertir un stream existente a paralelo
long count = datos.stream()
    .parallel()
    .filter(d -> d.isValido())
    .count();
```

### Diagrama de ejecución paralela

```mermaid
flowchart TD
    A["Stream paralelo<br/>[1, 2, 3, 4, 5, 6, 7, 8]"] --> B[ForkJoinPool divide]

    B --> C1["Thread 1<br/>[1, 2]"]
    B --> C2["Thread 2<br/>[3, 4]"]
    B --> C3["Thread 3<br/>[5, 6]"]
    B --> C4["Thread 4<br/>[7, 8]"]

    C1 --> D1["Procesa: filter, map"]
    C2 --> D2["Procesa: filter, map"]
    C3 --> D3["Procesa: filter, map"]
    C4 --> D4["Procesa: filter, map"]

    D1 --> E[Combina resultados]
    D2 --> E
    D3 --> E
    D4 --> E

    E --> F["Resultado final"]
```

## ForkJoinPool

El `ForkJoinPool.commonPool()` es el pool de threads compartido que usan los streams paralelos por defecto.

```java
// Ver cuántos threads usa el common pool
int parallelism = ForkJoinPool.commonPool().getParallelism();
System.out.println("Threads disponibles: " + parallelism);
// Típicamente: número de CPUs - 1

// Cambiar el paralelismo del common pool (al inicio de la aplicación)
// System property:
// -Djava.util.concurrent.ForkJoinPool.common.parallelism=8
```

### Usar un ForkJoinPool personalizado

```java
// Cuando quieres aislar el paralelismo de un stream específico
// (para no afectar al common pool)
ForkJoinPool poolPersonalizado = new ForkJoinPool(4); // 4 threads

try {
    List<String> resultado = poolPersonalizado.submit(() ->
        datos.parallelStream()
            .filter(d -> d.isValido())
            .map(d -> d.procesar())
            .toList()
    ).get();
} catch (InterruptedException | ExecutionException e) {
    Thread.currentThread().interrupt();
    throw new RuntimeException(e);
} finally {
    poolPersonalizado.shutdown();
}
```

### Diagrama del ForkJoinPool

```mermaid
flowchart TD
    A[parallelStream] --> B[ForkJoinPool.commonPool]
    B --> C{Fork: dividir trabajo}

    C --> D1["Subtarea 1"]
    C --> D2["Subtarea 2"]

    D1 --> E1{¿Suficientemente pequeño?}
    D2 --> E2{¿Suficientemente pequeño?}

    E1 -->|Sí| F1[Procesar directamente]
    E1 -->|No| G1[Fork de nuevo]
    E2 -->|Sí| F2[Procesar directamente]
    E2 -->|No| G2[Fork de nuevo]

    F1 --> H[Join: combinar resultados]
    F2 --> H
    G1 --> H
    G2 --> H

    H --> I[Resultado final]
```

## Cuándo Usar Streams Paralelos

### Factores para decidir

| Factor | Favorece paralelo | Favorece secuencial |
|--------|-------------------|---------------------|
| **Volumen de datos** | Miles/millones de elementos | Decenas/cientos |
| **Costo por elemento** | Operación costosa (CPU-bound) | Operación trivial |
| **Fuente de datos** | ArrayList, arrays (buena splittability) | LinkedList, I/O streams |
| **Operaciones** | Stateless (filter, map) | Stateful (sorted, distinct) |
| **Hardware** | Múltiples CPUs disponibles | Single CPU o pool ocupado |
| **Compartir estado** | Sin estado compartido | Estado mutable compartido |
| **Orden** | No importa | Orden es crítico |

### Regla práctica: NQ Model

**N** (número de elementos) x **Q** (costo por elemento) debe ser **alto** para justificar paralelismo.

```java
// N grande, Q bajo -> puede beneficiarse
IntStream.range(0, 10_000_000)
    .parallel()
    .filter(n -> n % 2 == 0)
    .sum();

// N pequeño, Q alto -> puede beneficiarse
List.of(url1, url2, url3, url4).parallelStream()
    .map(url -> httpClient.get(url)) // Operación costosa (I/O)
    .toList();

// N pequeño, Q bajo -> NO usar paralelo (overhead > beneficio)
List.of("a", "b", "c").parallelStream()
    .map(String::toUpperCase)        // Operación trivial
    .toList();
```

## Ejemplo: Benchmark Secuencial vs Paralelo

```java
/**
 * Demostración de cuándo el paralelismo ayuda y cuándo no.
 */
public class BenchmarkStreams {

    // Operación costosa: calcular si un número es primo
    private static boolean esPrimo(long n) {
        if (n < 2) return false;
        for (long i = 2; i <= Math.sqrt(n); i++) {
            if (n % i == 0) return false;
        }
        return true;
    }

    public static void main(String[] args) {
        List<Long> numeros = LongStream.rangeClosed(1, 1_000_000)
            .boxed()
            .toList();

        // Secuencial: N grande, Q alto
        long inicio1 = System.nanoTime();
        long primos1 = numeros.stream()
            .filter(BenchmarkStreams::esPrimo)
            .count();
        long duracion1 = System.nanoTime() - inicio1;

        // Paralelo: N grande, Q alto -> debería ser más rápido
        long inicio2 = System.nanoTime();
        long primos2 = numeros.parallelStream()
            .filter(BenchmarkStreams::esPrimo)
            .count();
        long duracion2 = System.nanoTime() - inicio2;

        System.out.printf("Secuencial: %d primos en %d ms%n",
            primos1, duracion1 / 1_000_000);
        System.out.printf("Paralelo:   %d primos en %d ms%n",
            primos2, duracion2 / 1_000_000);
        System.out.printf("Speedup: %.2fx%n",
            (double) duracion1 / duracion2);
    }
}
```

## Problemas Comunes con Streams Paralelos

### 1. Estado mutable compartido (Race Condition)

```java
// MAL: race condition - resultado incorrecto
List<String> resultados = new ArrayList<>(); // NO es thread-safe
datos.parallelStream()
    .filter(d -> d.isValido())
    .forEach(d -> resultados.add(d.toString())); // Múltiples threads escriben

// BIEN: usar collect (thread-safe por diseño)
List<String> resultados = datos.parallelStream()
    .filter(d -> d.isValido())
    .map(Object::toString)
    .toList();

// BIEN alternativo: usar colección concurrent
List<String> resultados = Collections.synchronizedList(new ArrayList<>());
datos.parallelStream()
    .filter(d -> d.isValido())
    .forEach(d -> resultados.add(d.toString())); // Seguro pero más lento
```

### 2. Operaciones con orden dependiente

```java
// El orden puede variar con parallelStream
List<String> nombres = List.of("Ana", "Bruno", "Carlos", "Diana");

// Secuencial: siempre [Ana, Bruno, Carlos, Diana]
nombres.stream().forEach(System.out::print);

// Paralelo: puede ser [Carlos, Ana, Diana, Bruno] u otro orden
nombres.parallelStream().forEach(System.out::print);

// Si necesitas orden en paralelo, usa forEachOrdered (más lento)
nombres.parallelStream().forEachOrdered(System.out::print);
```

### 3. Operaciones stateful costosas

```java
// sorted() en paralelo es MÁS LENTO que en secuencial
// porque requiere sincronización entre threads
List<Integer> ordenados = numeros.parallelStream()
    .sorted()  // Requiere merge sort paralelo - overhead significativo
    .toList();

// distinct() también tiene overhead en paralelo
List<Integer> unicos = numeros.parallelStream()
    .distinct() // Necesita ConcurrentHashSet internamente
    .toList();
```

### 4. Fuentes de datos con mala splittability

```java
// ArrayList: BUENA splittability (acceso por índice, O(1))
// Se divide eficientemente en mitades
List<Integer> arrayList = new ArrayList<>(datos);
arrayList.parallelStream()...  // Eficiente

// LinkedList: MALA splittability (acceso secuencial, O(n))
// No puede dividirse eficientemente
List<Integer> linkedList = new LinkedList<>(datos);
linkedList.parallelStream()...  // Ineficiente - peor que secuencial

// HashSet: MODERADA splittability
// TreeMap: MALA splittability
// IntStream.range(): EXCELENTE splittability
```

### Tabla de splittability por fuente

| Fuente | Splittability | Comentario |
|--------|--------------|------------|
| `ArrayList` | Excelente | Acceso O(1) por índice |
| `int[]`, `long[]` | Excelente | División por mitad trivial |
| `IntStream.range()` | Excelente | Conoce inicio y fin |
| `HashSet` | Buena | Divide por buckets |
| `TreeSet` / `TreeMap` | Moderada | Estructura balanceada |
| `LinkedList` | Mala | Recorrido secuencial |
| `Stream.iterate()` | Mala | Cada elemento depende del anterior |
| `BufferedReader.lines()` | Mala | I/O secuencial |

### 5. Efectos secundarios no deterministas

```java
// MAL: el orden de los efectos secundarios no está garantizado
AtomicInteger contador = new AtomicInteger(0);
datos.parallelStream()
    .peek(d -> {
        int num = contador.incrementAndGet();
        System.out.println("Procesando #" + num + ": " + d);
        // El orden de los mensajes será aleatorio
    })
    .toList();
```

## Ejemplo Empresarial: Procesamiento Masivo de Datos

```java
/**
 * Sistema de análisis de riesgo que procesa miles de transacciones.
 * Caso legítimo de uso de streams paralelos: alto volumen + operación costosa.
 */
public class AnalisisRiesgoService {

    record Transaccion(Long id, BigDecimal monto, String pais,
                       LocalDateTime fecha, String tipoTarjeta) {}

    record ResultadoRiesgo(Long transaccionId, double score, String nivel) {}

    /**
     * Calcula el score de riesgo - operación costosa (CPU-bound).
     * Justifica el uso de parallelStream.
     */
    private ResultadoRiesgo calcularRiesgo(Transaccion t) {
        // Simulación de cálculo complejo de ML
        double score = 0.0;

        // Factor: monto (operación costosa de cálculo)
        score += t.monto().doubleValue() > 10000 ? 0.3 : 0.0;

        // Factor: país de alto riesgo (lookup en base de datos/modelo)
        score += Set.of("XX", "YY", "ZZ").contains(t.pais()) ? 0.4 : 0.0;

        // Factor: horario inusual
        int hora = t.fecha().getHour();
        score += (hora < 6 || hora > 23) ? 0.2 : 0.0;

        // Simulación de cálculo pesado
        for (int i = 0; i < 1000; i++) {
            score = Math.sin(score) + Math.cos(score * 0.5);
        }
        score = Math.abs(score % 1.0); // Normalizar entre 0 y 1

        String nivel = score > 0.7 ? "ALTO" : score > 0.4 ? "MEDIO" : "BAJO";
        return new ResultadoRiesgo(t.id(), score, nivel);
    }

    /**
     * Analiza un lote de transacciones en paralelo.
     */
    public Map<String, List<ResultadoRiesgo>> analizarLote(List<Transaccion> transacciones) {
        // parallelStream justificado: N grande (miles) + Q alto (cálculo ML)
        return transacciones.parallelStream()
            .map(this::calcularRiesgo)
            .collect(Collectors.groupingBy(ResultadoRiesgo::nivel));
    }

    /**
     * Cuenta alertas de alto riesgo en paralelo.
     */
    public long contarAlertasAltas(List<Transaccion> transacciones) {
        return transacciones.parallelStream()
            .map(this::calcularRiesgo)
            .filter(r -> r.nivel().equals("ALTO"))
            .count();
    }
}
```

## Cuándo NO Usar Streams Paralelos

### 1. Colecciones pequeñas
```java
// NO: el overhead de paralelización > beneficio
List.of("a", "b", "c").parallelStream().map(String::toUpperCase).toList();
```

### 2. I/O bound operations
```java
// NO: los threads se bloquean esperando I/O, saturan el common pool
urls.parallelStream()
    .map(url -> httpClient.get(url))  // Bloquea threads del common pool
    .toList();

// MEJOR: usar CompletableFuture con un pool de I/O dedicado
ExecutorService ioPool = Executors.newFixedThreadPool(10);
List<CompletableFuture<Response>> futures = urls.stream()
    .map(url -> CompletableFuture.supplyAsync(() -> httpClient.get(url), ioPool))
    .toList();
```

### 3. Operaciones con efectos secundarios
```java
// NO: efectos secundarios no deterministas
parallelStream.forEach(item -> {
    log.info("Procesando: " + item);  // Orden impredecible
    baseDatos.guardar(item);           // Potenciales conflictos
});
```

### 4. Cuando el common pool está compartido
```java
// En servidores web, el common pool es compartido por toda la JVM
// Un parallelStream lento puede bloquear otros parallelStreams
// Solución: pool personalizado o no usar parallelStream en servidores
```

## Errores Comunes

### 1. Asumir que paralelo siempre es más rápido
```java
// Medir SIEMPRE antes de decidir
// parallelStream tiene overhead de:
// - Dividir los datos (splitting)
// - Gestionar threads (context switching)
// - Combinar resultados (merging)
```

### 2. Usar reduce con operación no asociativa
```java
// MAL: la resta NO es asociativa
// (1-2)-3 != 1-(2-3)
int resultado = List.of(1, 2, 3).parallelStream()
    .reduce(0, (a, b) -> a - b); // Resultado impredecible en paralelo!

// BIEN: solo operaciones asociativas (suma, multiplicación, max, min, concatenación)
int resultado = List.of(1, 2, 3).parallelStream()
    .reduce(0, Integer::sum); // Siempre correcto
```

### 3. Identity incorrecto en reduce paralelo
```java
// MAL: 10 no es identity para suma
int resultado = numeros.parallelStream()
    .reduce(10, Integer::sum);
// Cada thread comienza con 10, resultado inflado!

// BIEN: identity correcto
int resultado = numeros.parallelStream()
    .reduce(0, Integer::sum); // 0 es identity para suma
```

## Buenas Prácticas

- **Mide** antes de paralelizar: no asumas que será más rápido
- Usa paralelo solo para **N grande + Q alto** (NQ model)
- Asegura que las operaciones sean **stateless y sin efectos secundarios**
- Usa operaciones **asociativas** en `reduce`
- Prefiere **ArrayList** y arrays como fuente (buena splittability)
- **No uses** parallelStream en **servidores web** salvo con pool personalizado
- Usa **`toList()`** o **`collect()`** para resultados, nunca acumuladores mutables externos
- Para I/O bound, usa **`CompletableFuture`** en vez de parallelStream

## Checklist

- [ ] Entiendo cuándo el paralelismo beneficia y cuándo perjudica
- [ ] Conozco el NQ model para decidir si paralelizar
- [ ] Sé qué es el ForkJoinPool y cómo configurarlo
- [ ] Entiendo las race conditions y cómo evitarlas
- [ ] Conozco la splittability de diferentes fuentes de datos
- [ ] Sé usar forEachOrdered para mantener orden en paralelo
- [ ] Puedo crear un ForkJoinPool personalizado para aislar el trabajo

## FAQ

**P: ¿Puedo mezclar parallel() y sequential() en un pipeline?**
R: Sí, pero el último llamado gana. `stream.parallel().filter().sequential().map()` ejecuta todo secuencialmente.

**P: ¿parallelStream afecta a otros parallelStreams en la misma JVM?**
R: Sí, comparten el ForkJoinPool común. Un stream paralelo lento puede afectar a otros.

**P: ¿Los collectors son thread-safe con parallelStream?**
R: Los Collectors del JDK sí. El combiner se usa para fusionar resultados parciales de forma segura.

**P: ¿Cuántos threads usa parallelStream por defecto?**
R: `Runtime.getRuntime().availableProcessors() - 1` threads worker, más el thread que llama.

## Errores en Entrevistas

1. **"parallelStream siempre es más rápido"** - Falso. Tiene overhead y puede ser más lento para datos pequeños.
2. **"parallelStream crea un thread por elemento"** - Falso. Usa ForkJoinPool con un número fijo de threads.
3. **"forEach mantiene el orden en parallelStream"** - Falso. Solo forEachOrdered lo garantiza.
4. **"LinkedList es buena fuente para parallelStream"** - Falso. Tiene mala splittability.

## Links Oficiales

- [Parallelism - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/collections/streams/parallelism.html)
- [ForkJoinPool - Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ForkJoinPool.html)

## Ejercicios

1. **Básico**: Compara el rendimiento de stream() vs parallelStream() para calcular la suma de cuadrados de 10 millones de números. Mide los tiempos.
2. **Intermedio**: Implementa un procesador de imágenes que aplique un filtro a cada pixel en paralelo. Usa un ForkJoinPool personalizado con 8 threads.
3. **Avanzado**: Crea un benchmark que mida el impacto de diferentes fuentes (ArrayList vs LinkedList vs array) en streams paralelos. Genera una tabla con los tiempos y el speedup relativo.

---

> **Anterior**: [05 - Collectors](./05-collectors.md) | **Siguiente**: [07 - Optional](./07-optional.md)
