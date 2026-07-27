# 07 - Expresiones Lambda y Programación Funcional en Java

## Índice del Módulo

| # | Archivo | Temas principales |
|---|---------|-------------------|
| 1 | [Expresiones Lambda](./01-expresiones-lambda.md) | Sintaxis, variables capturadas, effectively final, lambdas vs anonymous classes |
| 2 | [Interfaces Funcionales](./02-interfaces-funcionales.md) | @FunctionalInterface, Predicate, Function, Consumer, Supplier, UnaryOperator, BinaryOperator |
| 3 | [Method References](./03-method-references.md) | Referencia a método estático, instancia, tipo, constructor (::new) |
| 4 | [Composición Funcional](./04-composicion-funcional.md) | andThen, compose, and, or, negate, chaining |

## Objetivo del Módulo

Dominar las expresiones lambda y la programación funcional en Java, comprendiendo cómo las interfaces funcionales, las referencias a métodos y la composición funcional permiten escribir código más conciso, expresivo y mantenible.

## Prerrequisitos

- Conocimiento sólido de POO (interfaces, clases anónimas)
- Familiaridad con genéricos en Java
- Java 21 instalado

## Ruta de Aprendizaje

```mermaid
graph LR
    A[01 - Lambdas] --> B[02 - Interfaces Funcionales]
    B --> C[03 - Method References]
    C --> D[04 - Composición Funcional]
```

## Relación con Otros Módulos

Las lambdas son el fundamento de:
- **Streams API** (módulo 06): filter, map, reduce usan lambdas
- **Optional**: map, flatMap, orElseGet reciben lambdas
- **CompletableFuture**: programación asíncrona con lambdas
- **Patrones de diseño modernos**: Strategy, Observer, Command simplificados con lambdas

## Links de Referencia

- [Lambda Expressions - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)
- [java.util.function - Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/function/package-summary.html)
- [Method References - Oracle](https://docs.oracle.com/javase/tutorial/java/javaOO/methodreferences.html)
