# 06 - Streams en Java

## Índice del Módulo

| # | Archivo | Temas principales |
|---|---------|-------------------|
| 1 | [Introducción a Streams](./01-introduccion-streams.md) | Streams, lazy evaluation, pipeline |
| 2 | [Creación de Streams](./02-creacion-streams.md) | Stream.of(), Collection.stream(), IntStream, generate(), iterate() |
| 3 | [Operaciones Intermedias](./03-operaciones-intermedias.md) | filter, map, flatMap, distinct, sorted, peek, limit, skip, takeWhile, dropWhile |
| 4 | [Operaciones Terminales](./04-operaciones-terminales.md) | forEach, reduce, collect, min, max, count, anyMatch, findFirst |
| 5 | [Collectors](./05-collectors.md) | toList, toMap, groupingBy, partitioningBy, joining, counting |
| 6 | [Streams Paralelos](./06-streams-paralelos.md) | parallelStream, ForkJoinPool, cuándo usar, problemas comunes |
| 7 | [Optional](./07-optional.md) | Optional.of(), ofNullable(), map(), flatMap(), orElse(), orElseThrow() |

## Objetivo del Módulo

Dominar la API de Streams de Java para procesar colecciones de datos de forma declarativa, funcional y eficiente, comprendiendo el modelo de evaluación lazy, las operaciones disponibles y cuándo usar streams paralelos.

## Prerrequisitos

- Expresiones lambda y referencias a métodos
- Interfaces funcionales (Predicate, Function, Consumer)
- Colecciones de Java (List, Set, Map)
- Java 21 instalado

## Ruta de Aprendizaje

```mermaid
graph LR
    A[01 - Introducción] --> B[02 - Creación]
    B --> C[03 - Op. Intermedias]
    C --> D[04 - Op. Terminales]
    D --> E[05 - Collectors]
    E --> F[06 - Paralelos]
    F --> G[07 - Optional]
```

## Links de Referencia

- [Stream API - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/collections/streams/)
- [java.util.stream - Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/package-summary.html)
- [Optional - Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Optional.html)
