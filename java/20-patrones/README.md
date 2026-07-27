# 20 - Patrones de Diseno en Java

## Contenido del Modulo

Los patrones de diseno son soluciones probadas a problemas recurrentes en el diseno de software. Fueron popularizados por el libro "Design Patterns: Elements of Reusable Object-Oriented Software" (Gang of Four, 1994).

| # | Tema | Patrones |
|---|------|----------|
| 01 | [Creacionales](./01-creacionales.md) | Factory Method, Abstract Factory, Builder, Singleton, Prototype |
| 02 | [Estructurales](./02-estructurales.md) | Adapter, Decorator, Facade, Proxy, Composite, Bridge |
| 03 | [Comportamiento](./03-comportamiento.md) | Strategy, Observer, Template Method, Command, Chain of Responsibility, State |
| 04 | [Patrones Enterprise](./04-patrones-enterprise.md) | Repository, DTO, Saga, CQRS, Unit of Work |
| 05 | [Patrones en Spring](./05-patrones-spring.md) | Patrones usados internamente en Spring Framework |

## Clasificacion de los 23 Patrones GoF

```mermaid
graph TD
    GOF[Patrones GoF] --> C[Creacionales]
    GOF --> E[Estructurales]
    GOF --> B[Comportamiento]

    C --> C1[Factory Method]
    C --> C2[Abstract Factory]
    C --> C3[Builder]
    C --> C4[Singleton]
    C --> C5[Prototype]

    E --> E1[Adapter]
    E --> E2[Bridge]
    E --> E3[Composite]
    E --> E4[Decorator]
    E --> E5[Facade]
    E --> E6[Flyweight]
    E --> E7[Proxy]

    B --> B1[Chain of Responsibility]
    B --> B2[Command]
    B --> B3[Iterator]
    B --> B4[Mediator]
    B --> B5[Memento]
    B --> B6[Observer]
    B --> B7[State]
    B --> B8[Strategy]
    B --> B9[Template Method]
    B --> B10[Visitor]
    B --> B11[Interpreter]

    style C fill:#4CAF50,color:white
    style E fill:#2196F3,color:white
    style B fill:#FF9800,color:white
```

## Tabla Resumen

| Patron | Categoria | Proposito | Uso Comun en Java |
|--------|-----------|-----------|-------------------|
| **Factory Method** | Creacional | Crear objetos sin especificar la clase concreta | `Calendar.getInstance()` |
| **Abstract Factory** | Creacional | Familia de objetos relacionados | Drivers JDBC |
| **Builder** | Creacional | Construir objetos complejos paso a paso | `StringBuilder`, Lombok `@Builder` |
| **Singleton** | Creacional | Una sola instancia global | Spring Beans (scope singleton) |
| **Prototype** | Creacional | Clonar objetos existentes | `Object.clone()` |
| **Adapter** | Estructural | Compatibilizar interfaces incompatibles | `Arrays.asList()` |
| **Decorator** | Estructural | Agregar responsabilidades dinamicamente | `BufferedReader(FileReader)` |
| **Facade** | Estructural | Interfaz simplificada para un subsistema | Spring `JdbcTemplate` |
| **Proxy** | Estructural | Intermediario para controlar acceso | Spring AOP, `@Transactional` |
| **Strategy** | Comportamiento | Algoritmos intercambiables | `Comparator`, `Sort` |
| **Observer** | Comportamiento | Notificar cambios a multiples objetos | `ApplicationEventPublisher` |
| **Template Method** | Comportamiento | Esqueleto de algoritmo con pasos personalizables | `JdbcTemplate`, `HttpServlet` |
| **Command** | Comportamiento | Encapsular acciones como objetos | `Runnable`, undo/redo |
| **Chain of Responsibility** | Comportamiento | Cadena de procesadores | Filtros de Servlet, Security |
| **State** | Comportamiento | Comportamiento segun estado interno | Maquinas de estado |

## Cuando Usar Cada Patron

| Situacion | Patron Recomendado |
|-----------|-------------------|
| Necesito crear objetos sin acoplarme a clases concretas | Factory Method / Abstract Factory |
| Tengo un objeto con muchos parametros opcionales | Builder |
| Necesito una sola instancia compartida | Singleton |
| Debo hacer compatible una clase con otra interfaz | Adapter |
| Quiero agregar funcionalidad sin modificar la clase original | Decorator |
| Necesito simplificar un sistema complejo | Facade |
| Quiero algoritmos intercambiables en runtime | Strategy |
| Necesito notificar a multiples objetos de un cambio | Observer |
| Tengo un algoritmo con pasos fijos y pasos variables | Template Method |
| Quiero desacoplar quien envia una peticion de quien la procesa | Chain of Responsibility |
| El comportamiento depende del estado del objeto | State |
| Necesito deshacer operaciones | Command |

## Prerequisitos

- Java 21 (sealed classes, records, pattern matching)
- Principios SOLID (ver modulo 22)
- Programacion orientada a objetos

## Recursos

- [Refactoring Guru - Patrones de Diseno](https://refactoring.guru/es/design-patterns)
- [Head First Design Patterns](https://www.oreilly.com/library/view/head-first-design/9781492077992/)
- [Design Patterns: Elements of Reusable OO Software (GoF)](https://en.wikipedia.org/wiki/Design_Patterns)
