# 05 - Genéricos en Java

## Índice del Módulo

| # | Archivo | Temas principales |
|---|---------|-------------------|
| 1 | [Introducción a Genéricos](./01-introduccion-genericos.md) | Genéricos, type safety, type erasure, raw types |
| 2 | [Clases Genéricas](./02-clases-genericas.md) | Clases genéricas, convenciones T/E/K/V, múltiples parámetros |
| 3 | [Métodos Genéricos](./03-metodos-genericos.md) | Métodos genéricos, inferencia de tipos, bounded type parameters |
| 4 | [Wildcards](./04-wildcards.md) | Wildcards (?), upper/lower bounded, principio PECS |
| 5 | [Genéricos Avanzados](./05-genericos-avanzados.md) | Type erasure en detalle, bridge methods, restricciones, tipos intersección |

## Objetivo del Módulo

Dominar el sistema de genéricos de Java desde los fundamentos hasta los conceptos avanzados, comprendiendo cómo el compilador gestiona los tipos parametrizados y cómo escribir código genérico seguro, reutilizable y mantenible.

## Prerrequisitos

- Conocimiento sólido de POO en Java (herencia, interfaces, polimorfismo)
- Familiaridad con colecciones básicas (`List`, `Map`, `Set`)
- Java 21 instalado

## Ruta de Aprendizaje

```mermaid
graph LR
    A[01 - Introducción] --> B[02 - Clases Genéricas]
    B --> C[03 - Métodos Genéricos]
    C --> D[04 - Wildcards]
    D --> E[05 - Avanzados]
```

## Links de Referencia

- [Java Generics - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/java/generics/)
- [JLS - Chapter 4: Types, Values, and Variables](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html)
- [Effective Java 3rd Edition - Items 26-33](https://www.oreilly.com/library/view/effective-java/9780134686097/)
