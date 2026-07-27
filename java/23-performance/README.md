# 23 - Performance y Optimizacion en Java

## Contenido del Modulo

| # | Tema | Descripcion |
|---|------|-------------|
| 01 | [JVM y Memoria](./01-jvm-memoria.md) | Modelo de memoria, Garbage Collectors, tuning de JVM |
| 02 | [Profiling](./02-profiling.md) | Herramientas de diagnostico, JFR, async-profiler |
| 03 | [Optimizacion](./03-optimizacion.md) | Tecnicas de optimizacion, estructuras de datos, caching |

## Mapa Conceptual

```mermaid
graph TD
    PERF[Performance Java] --> JVM[JVM y Memoria]
    PERF --> PROF[Profiling]
    PERF --> OPT[Optimizacion]

    JVM --> HEAP[Heap: Young + Old Gen]
    JVM --> GC[Garbage Collectors]
    JVM --> JIT[JIT Compiler]

    PROF --> JFR[Java Flight Recorder]
    PROF --> TOOLS[VisualVM / async-profiler]
    PROF --> METRICS[Micrometer + Prometheus]

    OPT --> DS[Estructuras de Datos]
    OPT --> CACHE[Caching]
    OPT --> SQL[Optimizacion SQL/JPA]
    OPT --> ASYNC[Concurrencia y Virtual Threads]
```

## Regla de Oro

> "Premature optimization is the root of all evil" - Donald Knuth

1. **Primero** hacer que funcione correctamente
2. **Segundo** medir y encontrar los cuellos de botella reales
3. **Tercero** optimizar solo lo que el profiler indica

## Prerequisitos

- Java 21 y Spring Boot 3.x
- Conceptos basicos de sistemas operativos (memoria, CPU, I/O)
- Docker (para pruebas de carga)
