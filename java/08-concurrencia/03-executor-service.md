# 03 - ExecutorService en Java

## Tabla de contenidos

- [¿Por qué Executors?](#por-qué-executors)
- [Arquitectura de Executor](#arquitectura-de-executor)
- [Tipos de ExecutorService](#tipos-de-executorservice)
- [Future y Callable](#future-y-callable)
- [Shutdown y lifecycle](#shutdown-y-lifecycle)
- [ScheduledExecutorService](#scheduledexecutorservice)
- [ForkJoinPool](#forkjoinpool)
- [Patrones prácticos](#patrones-prácticos)
- [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)
- [Ejercicios](#ejercicios)

---

## ¿Por qué Executors?

Crear `Thread` manualmente tiene varios problemas:

| Problema | Con Thread manual | Con ExecutorService |
|----------|------------------|---------------------|
| Coste de creación | Crear un Thread del SO es costoso (~1MB stack) | Reutiliza hilos (pool) |
| Control de recursos | Sin límite — puedes crear miles y colapsar | Pool de tamaño fijo o configurable |
| Obtener resultados | No hay forma directa de retornar valores | `Future<T>` y `Callable<T>` |
| Gestión del ciclo de vida | Manual (start, join, interrupt) | `shutdown()`, `shutdownNow()` |
| Scheduling | `Thread.sleep()` rudimentario | `ScheduledExecutorService` |
| Manejo de errores | Se pierden si no se capturan en `run()` | Se pueden obtener vía `Future.get()` |

---

## Arquitectura de Executor

```mermaid
classDiagram
    class Executor {
        <<interface>>
        +execute(Runnable)
    }

    class ExecutorService {
        <<interface>>
        +submit(Callable~T~) Future~T~
        +submit(Runnable) Future~?~
        +invokeAll(Collection) List~Future~
        +invokeAny(Collection) T
        +shutdown()
        +shutdownNow() List~Runnable~
        +isShutdown() boolean
        +isTerminated() boolean
        +awaitTermination(long, TimeUnit) boolean
    }

    class ScheduledExecutorService {
        <<interface>>
        +schedule(Callable, long, TimeUnit)
        +scheduleAtFixedRate(Runnable, long, long, TimeUnit)
        +scheduleWithFixedDelay(Runnable, long, long, TimeUnit)
    }

    class ThreadPoolExecutor {
        +corePoolSize
        +maximumPoolSize
        +keepAliveTime
        +workQueue
    }

    class ForkJoinPool {
        +commonPool()
        +invoke(ForkJoinTask)
    }

    Executor <|-- ExecutorService
    ExecutorService <|-- ScheduledExecutorService
    ExecutorService <|.. ThreadPoolExecutor
    ExecutorService <|.. ForkJoinPool
    ScheduledExecutorService <|.. ScheduledThreadPoolExecutor
```

---

## Tipos de ExecutorService

### Executors factory methods

```java
import java.util.concurrent.*;

public class ExecutorTypesDemo {

    public static void main(String[] args) throws Exception {

        // 1. Fixed Thread Pool: número fijo de hilos
        // Ideal para: cargas predecibles, servidores con recursos limitados
        ExecutorService fixedPool = Executors.newFixedThreadPool(4);
        // Internamente: new ThreadPoolExecutor(4, 4, 0L, MILLISECONDS, new LinkedBlockingQueue<>())
        // Cola ILIMITADA — cuidado con OutOfMemoryError si se acumulan tareas

        // 2. Cached Thread Pool: crea hilos según demanda, los reutiliza
        // Ideal para: muchas tareas cortas, I/O-bound
        ExecutorService cachedPool = Executors.newCachedThreadPool();
        // Internamente: new ThreadPoolExecutor(0, Integer.MAX_VALUE, 60s, new SynchronousQueue<>())
        // PELIGRO: puede crear hilos sin límite si las tareas son lentas

        // 3. Single Thread Executor: un solo hilo, cola FIFO
        // Ideal para: tareas que deben ejecutarse secuencialmente
        ExecutorService singleThread = Executors.newSingleThreadExecutor();
        // Garantiza orden de ejecución FIFO
        // Si el hilo muere, se crea uno nuevo automáticamente

        // 4. Virtual Thread Per Task Executor (Java 21)
        // Ideal para: I/O-bound, alta concurrencia
        ExecutorService virtualPool = Executors.newVirtualThreadPerTaskExecutor();
        // Crea un virtual thread por cada tarea submit
        // Sin límite de hilos (los virtual threads son muy baratos)

        // Ejemplo de uso básico
        fixedPool.execute(() -> {
            System.out.println("Tarea en: " + Thread.currentThread().getName());
        });

        // Siempre cerrar el pool
        fixedPool.shutdown();
        cachedPool.shutdown();
        singleThread.shutdown();
        virtualPool.shutdown();
    }
}
```

### ThreadPoolExecutor personalizado

```java
import java.util.concurrent.*;

public class CustomThreadPoolDemo {

    public static ExecutorService crearPoolPersonalizado() {
        return new ThreadPoolExecutor(
            2,                              // corePoolSize: mínimo de hilos
            8,                              // maximumPoolSize: máximo de hilos
            60L,                            // keepAliveTime: tiempo antes de destruir hilos extra
            TimeUnit.SECONDS,               // unidad del keepAliveTime
            new ArrayBlockingQueue<>(100),   // cola de tareas (LIMITADA = más seguro)
            new ThreadFactory() {            // fábrica de hilos personalizada
                private int count = 0;
                @Override
                public Thread newThread(Runnable r) {
                    Thread t = new Thread(r, "mi-pool-" + count++);
                    t.setDaemon(false);
                    return t;
                }
            },
            new ThreadPoolExecutor.CallerRunsPolicy() // política de rechazo
        );
    }

    // Con Java 21 Thread.Builder como factory
    public static ExecutorService crearPoolModerno() {
        ThreadFactory factory = Thread.ofPlatform()
            .name("worker-", 0)         // worker-0, worker-1, ...
            .daemon(false)
            .factory();                  // Retorna un ThreadFactory

        return new ThreadPoolExecutor(
            4, 16, 30, TimeUnit.SECONDS,
            new LinkedBlockingQueue<>(500),
            factory,
            new ThreadPoolExecutor.AbortPolicy()
        );
    }
}
```

### Políticas de rechazo

Cuando la cola está llena y todos los hilos están ocupados:

| Política | Comportamiento |
|----------|---------------|
| `AbortPolicy` (default) | Lanza `RejectedExecutionException` |
| `CallerRunsPolicy` | El hilo que submit ejecuta la tarea (backpressure) |
| `DiscardPolicy` | Descarta silenciosamente la tarea |
| `DiscardOldestPolicy` | Descarta la tarea más antigua de la cola |

```java
// CallerRunsPolicy: backpressure natural
// Si el pool está saturado, el hilo que hace submit ejecuta la tarea él mismo
// Esto ralentiza al productor automáticamente
ExecutorService pool = new ThreadPoolExecutor(
    4, 4, 0L, TimeUnit.MILLISECONDS,
    new ArrayBlockingQueue<>(10),
    new ThreadPoolExecutor.CallerRunsPolicy() // El llamador ejecuta si está lleno
);
```

### Comportamiento del ThreadPoolExecutor

```mermaid
flowchart TD
    A[Nueva tarea submit] --> B{¿Hilos activos < corePoolSize?}
    B -->|Sí| C[Crear nuevo hilo core]
    B -->|No| D{¿Cola tiene espacio?}
    D -->|Sí| E[Encolar tarea]
    D -->|No| F{¿Hilos activos < maxPoolSize?}
    F -->|Sí| G[Crear nuevo hilo extra]
    F -->|No| H[Aplicar RejectedExecutionHandler]

    C --> I[Ejecutar tarea]
    E --> J[Esperar hilo disponible]
    G --> I
    H --> K[AbortPolicy / CallerRuns / Discard]
```

---

## Future y Callable

### Callable: Runnable con retorno y excepciones

```java
import java.util.concurrent.*;

public class CallableDemo {

    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(3);

        // Callable<T>: como Runnable pero retorna un valor T
        // y puede lanzar excepciones checked
        Callable<Double> calculoPesado = () -> {
            System.out.println("Calculando en: " + Thread.currentThread().getName());
            Thread.sleep(2000); // Simular trabajo pesado
            return Math.PI * Math.random() * 1000;
        };

        // submit() retorna un Future<T>
        Future<Double> futuro = pool.submit(calculoPesado);

        System.out.println("Tarea enviada, haciendo otras cosas...");

        // Verificar sin bloquear
        System.out.println("¿Terminó? " + futuro.isDone()); // false (probablemente)

        // get() BLOQUEA hasta que el resultado esté disponible
        Double resultado = futuro.get(); // Bloquea aquí
        System.out.println("Resultado: " + resultado);

        // get() con timeout
        Future<Double> futuro2 = pool.submit(calculoPesado);
        try {
            Double resultado2 = futuro2.get(1, TimeUnit.SECONDS); // Máximo 1 segundo
        } catch (TimeoutException e) {
            System.out.println("Timeout - la tarea no terminó a tiempo");
            futuro2.cancel(true); // Intentar cancelar
        }

        pool.shutdown();
    }
}
```

### Métodos de Future

| Método | Descripción | Bloquea |
|--------|-------------|---------|
| `get()` | Obtener resultado (espera indefinidamente) | **Sí** |
| `get(timeout, unit)` | Obtener resultado con timeout | **Sí** (hasta timeout) |
| `isDone()` | ¿La tarea terminó? | No |
| `isCancelled()` | ¿La tarea fue cancelada? | No |
| `cancel(mayInterrupt)` | Cancelar la tarea | No |

### invokeAll e invokeAny

```java
import java.util.concurrent.*;
import java.util.List;

public class InvokeDemo {

    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(4);

        List<Callable<String>> tareas = List.of(
            () -> { Thread.sleep(3000); return "Resultado A (3s)"; },
            () -> { Thread.sleep(1000); return "Resultado B (1s)"; },
            () -> { Thread.sleep(2000); return "Resultado C (2s)"; }
        );

        // invokeAll: ejecuta TODAS y espera a que TODAS terminen
        // Retorna List<Future<T>> en el mismo orden que las tareas
        System.out.println("--- invokeAll ---");
        List<Future<String>> resultados = pool.invokeAll(tareas);
        // Bloquea hasta que las 3 terminen (~3 segundos)

        for (Future<String> f : resultados) {
            System.out.println(f.get()); // Nunca bloquea aquí (ya terminaron)
        }

        // invokeAny: ejecuta TODAS pero retorna solo la PRIMERA que termine
        // Cancela las demás automáticamente
        System.out.println("--- invokeAny ---");
        String primerResultado = pool.invokeAny(tareas);
        // Retorna "Resultado B (1s)" porque es la más rápida
        System.out.println("Primera en terminar: " + primerResultado);

        // invokeAll con timeout
        List<Future<String>> conTimeout = pool.invokeAll(tareas, 2, TimeUnit.SECONDS);
        for (Future<String> f : conTimeout) {
            if (f.isCancelled()) {
                System.out.println("Tarea cancelada por timeout");
            } else {
                System.out.println(f.get());
            }
        }

        pool.shutdown();
    }
}
```

---

## Shutdown y lifecycle

```java
import java.util.concurrent.*;
import java.util.List;

public class ShutdownDemo {

    public static void main(String[] args) {
        ExecutorService pool = Executors.newFixedThreadPool(3);

        // Enviar varias tareas
        for (int i = 0; i < 10; i++) {
            final int taskId = i;
            pool.submit(() -> {
                try {
                    Thread.sleep(1000);
                    System.out.println("Tarea " + taskId + " completada");
                } catch (InterruptedException e) {
                    System.out.println("Tarea " + taskId + " interrumpida");
                    Thread.currentThread().interrupt();
                }
            });
        }

        // SHUTDOWN ELEGANTE (recomendado)
        shutdownGracefully(pool);
    }

    /**
     * Patrón recomendado para shutdown (de la documentación oficial de Java)
     */
    public static void shutdownGracefully(ExecutorService pool) {
        pool.shutdown(); // No acepta nuevas tareas, pero completa las pendientes

        try {
            // Esperar a que terminen las tareas existentes
            if (!pool.awaitTermination(30, TimeUnit.SECONDS)) {
                // Si no terminaron en 30s, forzar
                List<Runnable> pendientes = pool.shutdownNow();
                System.out.println("Tareas no ejecutadas: " + pendientes.size());

                // Esperar un poco más
                if (!pool.awaitTermination(10, TimeUnit.SECONDS)) {
                    System.err.println("El pool no terminó correctamente");
                }
            }
        } catch (InterruptedException e) {
            // Si el hilo actual es interrumpido mientras espera
            pool.shutdownNow();
            Thread.currentThread().interrupt();
        }

        System.out.println("Pool terminado: " + pool.isTerminated());
    }
}
```

### Comparativa: shutdown vs shutdownNow

| Método | Nuevas tareas | Tareas en ejecución | Tareas en cola |
|--------|--------------|---------------------|----------------|
| `shutdown()` | Rechazadas | Continúan | Se ejecutan |
| `shutdownNow()` | Rechazadas | Se interrumpen | Se retornan como lista |

### try-with-resources (Java 21)

```java
// Java 21: ExecutorService implementa AutoCloseable
// close() llama a shutdown() y awaitTermination()
public class TryWithResourcesExecutor {

    public static void main(String[] args) {
        // Se cierra automáticamente al salir del bloque
        try (ExecutorService pool = Executors.newFixedThreadPool(4)) {

            Future<String> resultado = pool.submit(() -> {
                Thread.sleep(1000);
                return "Hecho";
            });

            System.out.println(resultado.get());

        } catch (Exception e) {
            e.printStackTrace();
        }
        // pool.close() se llama automáticamente
        // close() hace shutdown() + awaitTermination(1 day)
    }
}
```

---

## ScheduledExecutorService

Para ejecutar tareas programadas o periódicas.

```java
import java.util.concurrent.*;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

public class ScheduledExecutorDemo {

    private static final DateTimeFormatter FMT = DateTimeFormatter.ofPattern("HH:mm:ss.SSS");

    public static void main(String[] args) throws Exception {
        ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(2);

        // 1. schedule: ejecutar una vez después de un delay
        scheduler.schedule(() -> {
            System.out.println("[" + LocalDateTime.now().format(FMT) + "] Ejecutado después de 2 segundos");
        }, 2, TimeUnit.SECONDS);

        // 2. scheduleAtFixedRate: ejecutar periódicamente con intervalo fijo
        // Si la tarea tarda más que el período, la siguiente empieza inmediatamente
        ScheduledFuture<?> fixedRate = scheduler.scheduleAtFixedRate(() -> {
            System.out.println("[" + LocalDateTime.now().format(FMT) + "] Fixed rate (cada 1s)");
        }, 0, 1, TimeUnit.SECONDS);
        // initialDelay=0, period=1s

        // 3. scheduleWithFixedDelay: ejecutar con delay fijo ENTRE ejecuciones
        // Espera a que termine una ejecución antes de contar el delay
        ScheduledFuture<?> fixedDelay = scheduler.scheduleWithFixedDelay(() -> {
            System.out.println("[" + LocalDateTime.now().format(FMT) + "] Fixed delay (1s después de terminar)");
            try { Thread.sleep(500); } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, 0, 1, TimeUnit.SECONDS);
        // Intervalo real: 500ms (trabajo) + 1000ms (delay) = 1500ms entre inicios

        // Dejar correr 5 segundos y luego cancelar
        Thread.sleep(5000);
        fixedRate.cancel(false);
        fixedDelay.cancel(false);
        scheduler.shutdown();
    }
}
```

### scheduleAtFixedRate vs scheduleWithFixedDelay

```mermaid
gantt
    title scheduleAtFixedRate (period=1s, tarea=300ms)
    dateFormat X
    axisFormat %L

    section Ejecuciones
    Tarea 1 :0, 300
    Tarea 2 :1000, 1300
    Tarea 3 :2000, 2300
    Tarea 4 :3000, 3300
```

```mermaid
gantt
    title scheduleWithFixedDelay (delay=1s, tarea=300ms)
    dateFormat X
    axisFormat %L

    section Ejecuciones
    Tarea 1 :0, 300
    Delay :300, 1300
    Tarea 2 :1300, 1600
    Delay :1600, 2600
    Tarea 3 :2600, 2900
```

| Aspecto | `scheduleAtFixedRate` | `scheduleWithFixedDelay` |
|---------|----------------------|--------------------------|
| Intervalo se mide desde | **Inicio** de la ejecución anterior | **Fin** de la ejecución anterior |
| Si la tarea tarda más que el período | La siguiente empieza inmediatamente | Siempre espera el delay |
| Uso típico | Muestreo a intervalos fijos | Polling, health checks |
| Acumulación | Puede acumular tareas si son lentas | No acumula |

---

## ForkJoinPool

El `ForkJoinPool` implementa work-stealing y es ideal para tareas recursivas que se pueden dividir.

```java
import java.util.concurrent.*;

public class ForkJoinDemo {

    // RecursiveTask<T> para tareas que retornan un valor
    static class SumaRecursiva extends RecursiveTask<Long> {
        private static final int UMBRAL = 10_000;
        private final long[] array;
        private final int inicio;
        private final int fin;

        public SumaRecursiva(long[] array, int inicio, int fin) {
            this.array = array;
            this.inicio = inicio;
            this.fin = fin;
        }

        @Override
        protected Long compute() {
            int longitud = fin - inicio;

            // Caso base: tarea suficientemente pequeña
            if (longitud <= UMBRAL) {
                long suma = 0;
                for (int i = inicio; i < fin; i++) {
                    suma += array[i];
                }
                return suma;
            }

            // Dividir (Fork)
            int medio = inicio + longitud / 2;
            SumaRecursiva izquierda = new SumaRecursiva(array, inicio, medio);
            SumaRecursiva derecha = new SumaRecursiva(array, medio, fin);

            izquierda.fork(); // Enviar a otro hilo del pool
            Long resultadoDerecha = derecha.compute(); // Ejecutar en este hilo
            Long resultadoIzquierda = izquierda.join(); // Esperar resultado

            // Combinar (Join)
            return resultadoIzquierda + resultadoDerecha;
        }
    }

    // RecursiveAction para tareas sin retorno
    static class OrdenarRecursivo extends RecursiveAction {
        private final int[] array;
        private final int inicio;
        private final int fin;

        public OrdenarRecursivo(int[] array, int inicio, int fin) {
            this.array = array;
            this.inicio = inicio;
            this.fin = fin;
        }

        @Override
        protected void compute() {
            if (fin - inicio <= 1000) {
                java.util.Arrays.sort(array, inicio, fin);
                return;
            }

            int medio = (inicio + fin) / 2;
            invokeAll(
                new OrdenarRecursivo(array, inicio, medio),
                new OrdenarRecursivo(array, medio, fin)
            );
            // Merge omitido por brevedad
        }
    }

    public static void main(String[] args) {
        // Crear array grande
        long[] datos = new long[10_000_000];
        for (int i = 0; i < datos.length; i++) datos[i] = i + 1;

        // Usar el commonPool (compartido por toda la JVM)
        ForkJoinPool pool = ForkJoinPool.commonPool();
        System.out.println("Paralelismo: " + pool.getParallelism());

        long inicio = System.nanoTime();
        Long resultado = pool.invoke(new SumaRecursiva(datos, 0, datos.length));
        long duracion = System.nanoTime() - inicio;

        System.out.printf("Suma: %d (en %d ms)%n", resultado, duracion / 1_000_000);

        // También se puede usar con un pool personalizado
        ForkJoinPool poolCustom = new ForkJoinPool(8); // 8 hilos
        try {
            Long resultado2 = poolCustom.invoke(new SumaRecursiva(datos, 0, datos.length));
            System.out.println("Resultado: " + resultado2);
        } finally {
            poolCustom.shutdown();
        }
    }
}
```

```mermaid
graph TD
    A[Suma 0..1M] -->|fork| B[Suma 0..500K]
    A -->|fork| C[Suma 500K..1M]
    B -->|fork| D[Suma 0..250K]
    B -->|fork| E[Suma 250K..500K]
    C -->|fork| F[Suma 500K..750K]
    C -->|fork| G[Suma 750K..1M]
    D --> H[Resultado parcial]
    E --> I[Resultado parcial]
    F --> J[Resultado parcial]
    G --> K[Resultado parcial]
    H --> L[Join]
    I --> L
    J --> M[Join]
    K --> M
    L --> N[Join final]
    M --> N
    N --> O[Resultado total]
```

---

## Patrones prácticos

### Patrón: Ejecutar N tareas y esperar todas

```java
public class ParallelTasksPattern {

    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(4);

        List<String> urls = List.of(
            "https://api.example.com/users",
            "https://api.example.com/products",
            "https://api.example.com/orders"
        );

        // Convertir URLs en Callables
        List<Callable<String>> tareas = urls.stream()
            .map(url -> (Callable<String>) () -> fetchUrl(url))
            .toList();

        // Ejecutar todas en paralelo y esperar resultados
        List<Future<String>> futuros = pool.invokeAll(tareas, 10, TimeUnit.SECONDS);

        List<String> resultados = new java.util.ArrayList<>();
        for (Future<String> f : futuros) {
            if (!f.isCancelled()) {
                try {
                    resultados.add(f.get());
                } catch (ExecutionException e) {
                    System.err.println("Error en tarea: " + e.getCause().getMessage());
                }
            }
        }

        System.out.println("Resultados obtenidos: " + resultados.size());
        pool.shutdown();
    }

    private static String fetchUrl(String url) throws Exception {
        Thread.sleep(1000); // Simular HTTP call
        return "Respuesta de " + url;
    }
}
```

### Patrón: Pool como bean de Spring

```java
import org.springframework.context.annotation.*;
import java.util.concurrent.*;

@Configuration
public class ExecutorConfig {

    @Bean(destroyMethod = "shutdown")
    public ExecutorService taskExecutor() {
        return new ThreadPoolExecutor(
            4, 16, 60, TimeUnit.SECONDS,
            new LinkedBlockingQueue<>(100),
            Thread.ofPlatform().name("app-worker-", 0).factory(),
            new ThreadPoolExecutor.CallerRunsPolicy()
        );
    }

    @Bean(destroyMethod = "shutdown")
    public ScheduledExecutorService scheduledExecutor() {
        return Executors.newScheduledThreadPool(2);
    }
}
```

### Patrón: Timeout global para grupo de tareas

```java
public class TimeoutPattern {

    public static <T> List<T> ejecutarConTimeout(
            ExecutorService pool,
            List<Callable<T>> tareas,
            long timeout,
            TimeUnit unit) throws InterruptedException {

        List<Future<T>> futuros = pool.invokeAll(tareas, timeout, unit);
        List<T> resultados = new java.util.ArrayList<>();

        for (Future<T> f : futuros) {
            if (f.isCancelled()) {
                System.out.println("Tarea cancelada por timeout");
            } else {
                try {
                    resultados.add(f.get());
                } catch (ExecutionException e) {
                    System.err.println("Tarea falló: " + e.getCause());
                }
            }
        }

        return resultados;
    }
}
```

---

## Comparativa de pools

| Pool | Hilos core | Hilos max | Cola | Uso ideal |
|------|-----------|-----------|------|-----------|
| `newFixedThreadPool(n)` | n | n | Ilimitada | Carga predecible, CPU-bound |
| `newCachedThreadPool()` | 0 | MAX_INT | Synchronous | Muchas tareas cortas I/O |
| `newSingleThreadExecutor()` | 1 | 1 | Ilimitada | Ejecución secuencial |
| `newScheduledThreadPool(n)` | n | MAX_INT | DelayedWork | Tareas programadas |
| `newVirtualThreadPerTaskExecutor()` | - | - | - | I/O-bound masivo (Java 21) |
| `ForkJoinPool.commonPool()` | CPUs-1 | CPUs-1 | Work-stealing | CPU-bound recursivo |

---

## Errores comunes en entrevistas

### 1. No cerrar el ExecutorService

```java
// *** MAL: El programa nunca termina ***
ExecutorService pool = Executors.newFixedThreadPool(4);
pool.submit(() -> System.out.println("Hola"));
// Falta pool.shutdown() — los hilos del pool siguen vivos

// *** BIEN: Java 21 con try-with-resources ***
try (var pool2 = Executors.newFixedThreadPool(4)) {
    pool2.submit(() -> System.out.println("Hola"));
}
```

### 2. Usar newCachedThreadPool para tareas lentas

```java
// *** PELIGRO: puede crear miles de hilos ***
ExecutorService pool = Executors.newCachedThreadPool();
for (int i = 0; i < 100_000; i++) {
    pool.submit(() -> {
        Thread.sleep(10_000); // Tarea lenta de 10 segundos
        return null;
    });
}
// Resultado: OutOfMemoryError por crear 100,000 hilos
```

### 3. Ignorar excepciones de Future.get()

```java
Future<?> f = pool.submit(() -> {
    throw new RuntimeException("Error!");
});

// La excepción se "traga" si nunca llamas get()
// f.get(); // Lanza ExecutionException wrapping RuntimeException
```

### 4. Confundir execute() con submit()

```java
// execute(Runnable): no retorna nada, las excepciones se pierden
pool.execute(() -> { throw new RuntimeException("Lost!"); });

// submit(Runnable/Callable): retorna Future, excepciones capturables
Future<?> f = pool.submit(() -> { throw new RuntimeException("Caught!"); });
try {
    f.get();
} catch (ExecutionException e) {
    System.out.println("Capturada: " + e.getCause().getMessage());
}
```

### 5. ¿Cuántos hilos para mi pool?

```java
// CPU-bound: número de procesadores
int cpuBound = Runtime.getRuntime().availableProcessors();

// I/O-bound: más hilos (los hilos pasan tiempo esperando I/O)
// Fórmula de Brian Goetz: N_threads = N_cpu * U_cpu * (1 + W/C)
// W = tiempo de espera, C = tiempo de cómputo
// Si 50% del tiempo es espera: N_threads = N_cpu * 1 * (1 + 1) = 2 * N_cpu
int ioBound = cpuBound * 2; // Regla general para I/O-bound

// O simplemente usar Virtual Threads en Java 21 para I/O-bound
```

---

## Checklist

- [ ] Usar `ExecutorService` en vez de crear `Thread` manualmente
- [ ] Siempre llamar `shutdown()` (o usar try-with-resources en Java 21)
- [ ] Usar colas limitadas en `ThreadPoolExecutor` (evitar `OutOfMemoryError`)
- [ ] Establecer `RejectedExecutionHandler` apropiado
- [ ] Nombrar los hilos del pool con `ThreadFactory` personalizado
- [ ] Capturar excepciones de `Future.get()` — no ignorar resultados
- [ ] Dimensionar el pool según el tipo de trabajo (CPU-bound vs I/O-bound)
- [ ] Considerar `newVirtualThreadPerTaskExecutor()` para I/O-bound en Java 21
- [ ] No compartir un pool entre componentes que tienen requisitos diferentes

---

## Ejercicios

### Ejercicio 1: Web Scraper paralelo
Simula la descarga de 20 URLs usando un `FixedThreadPool` de 5 hilos. Mide el tiempo total. Luego compara con `VirtualThreadPerTaskExecutor`.

### Ejercicio 2: Procesamiento por lotes
Tienes una lista de 1000 elementos a procesar. Divide en lotes de 100, envía cada lote como una tarea a un pool, recopila los resultados con `invokeAll`.

### Ejercicio 3: Scheduler de tareas
Crea un `ScheduledExecutorService` que ejecute un health check cada 5 segundos y un reporte cada 30 segundos. Implementa shutdown graceful.

### Ejercicio 4: Pool adaptativo
Crea un `ThreadPoolExecutor` que empiece con 2 hilos, escale hasta 10, y los hilos extra se destruyan después de 30 segundos de inactividad. Usa cola limitada de 50 tareas con `CallerRunsPolicy`.

---

## Links útiles

- [Java ExecutorService Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html)
- [Baeldung - Thread Pool in Java](https://www.baeldung.com/thread-pool-java-and-guava)
- [Java Concurrency in Practice - Chapter 6](https://jcip.net/)

---

> **Siguiente**: [04 - CompletableFuture](./04-completable-future.md)
