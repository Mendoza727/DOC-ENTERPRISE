# 08 - Concurrencia en Java

## Índice de contenidos

| # | Documento | Temas principales |
|---|-----------|-------------------|
| 01 | [Threads](./01-threads.md) | Thread, Runnable, start vs run, estados, daemon, sleep, join, interrupt |
| 02 | [Sincronización](./02-sincronizacion.md) | synchronized, volatile, race conditions, deadlock, wait/notify |
| 03 | [ExecutorService](./03-executor-service.md) | Executor, ExecutorService, Executors factories, Future, Callable |
| 04 | [CompletableFuture](./04-completable-future.md) | CompletableFuture, supplyAsync, thenApply, thenCompose, allOf, exceptionally |
| 05 | [Virtual Threads](./05-virtual-threads.md) | Virtual Threads Java 21, Thread.ofVirtual(), structured concurrency |
| 06 | [Colecciones concurrentes](./06-concurrent-collections.md) | ConcurrentHashMap, CopyOnWriteArrayList, BlockingQueue, AtomicInteger, locks |
| 07 | [Java Memory Model](./07-memory-model.md) | JMM, happens-before, visibilidad |

---

## Mapa de aprendizaje

```mermaid
graph LR
    A[01 Threads] --> B[02 Sincronización]
    B --> C[03 ExecutorService]
    C --> D[04 CompletableFuture]
    D --> E[05 Virtual Threads]
    B --> F[06 Colecciones concurrentes]
    B --> G[07 Memory Model]
    F --> E
    G --> B
```

## Prerrequisitos

- Java 21 instalado
- Conocimiento de POO y lambdas
- IDE con soporte para preview features (IntelliJ IDEA recomendado)

## ¿Por qué concurrencia?

La concurrencia es uno de los pilares fundamentales de cualquier aplicación empresarial moderna. Desde servidores web que atienden miles de peticiones simultáneas hasta pipelines de procesamiento de datos, entender cómo Java maneja la ejecución paralela es imprescindible para:

1. **Rendimiento**: Aprovechar CPUs multi-core
2. **Responsividad**: No bloquear la UI ni los hilos principales
3. **Escalabilidad**: Atender más usuarios con los mismos recursos
4. **Entrevistas**: Tema recurrente en entrevistas técnicas senior

## Versiones relevantes

| Versión Java | Aporte a concurrencia |
|-------------|----------------------|
| Java 1.0 | `Thread`, `Runnable`, `synchronized` |
| Java 1.2 | `ThreadGroup` mejorado |
| Java 5 | `java.util.concurrent` (Executor, Future, locks, colecciones) |
| Java 7 | Fork/Join Framework |
| Java 8 | `CompletableFuture`, streams paralelos |
| Java 9 | `Flow` (Reactive Streams) |
| Java 19 | Virtual Threads (preview) |
| Java 21 | Virtual Threads (GA), Structured Concurrency (preview) |

---

> **Siguiente**: [01 - Threads](./01-threads.md)
