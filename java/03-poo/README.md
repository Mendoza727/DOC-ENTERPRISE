# 03 - Programacion Orientada a Objetos (POO) en Java 21

## Indice de la seccion

Esta seccion cubre todos los conceptos fundamentales y avanzados de la Programacion Orientada a Objetos en Java 21, desde clases basicas hasta las caracteristicas mas modernas del lenguaje como sealed classes y records.

---

| # | Tema | Archivo | Descripcion |
|---|------|---------|-------------|
| 01 | [Clases y Objetos](./01-clases-objetos.md) | `01-clases-objetos.md` | Clases, objetos, constructores, `this`, `static`, bloques de inicializacion |
| 02 | [Encapsulamiento](./02-encapsulamiento.md) | `02-encapsulamiento.md` | Modificadores de acceso, getters/setters, principio de ocultacion |
| 03 | [Herencia](./03-herencia.md) | `03-herencia.md` | `extends`, `super`, jerarquia de clases, `Object`, `@Override` |
| 04 | [Polimorfismo](./04-polimorfismo.md) | `04-polimorfismo.md` | Sobrecarga, sobreescritura, binding, casting, `instanceof` |
| 05 | [Abstraccion](./05-abstraccion.md) | `05-abstraccion.md` | Clases abstractas, metodos abstractos, comparacion con interfaces |
| 06 | [Interfaces](./06-interfaces.md) | `06-interfaces.md` | Interfaces, default methods, static methods, functional interfaces |
| 07 | [Enums](./07-enums.md) | `07-enums.md` | Enums, metodos, constructores, `EnumSet`, `EnumMap` |
| 08 | [Records](./08-records.md) | `08-records.md` | Records (Java 16+), constructores compactos, cuando usar |
| 09 | [Sealed Classes](./09-sealed-classes.md) | `09-sealed-classes.md` | Sealed classes (Java 17+), `permits`, pattern matching |
| 10 | [Clases Internas](./10-clases-internas.md) | `10-clases-internas.md` | Inner classes, static nested, anonymous, local classes |

---

## Mapa conceptual de la seccion

```mermaid
mindmap
  root((POO en Java))
    Fundamentos
      Clases y Objetos
      Encapsulamiento
    Pilares
      Herencia
      Polimorfismo
      Abstraccion
    Contratos
      Interfaces
    Tipos especiales
      Enums
      Records
      Sealed Classes
      Clases Internas
```

## Prerequisitos

- Conocimientos basicos de sintaxis Java (seccion 01 y 02)
- JDK 21 instalado
- IDE configurado (IntelliJ IDEA, VS Code o Eclipse)

## Como estudiar esta seccion

1. **Sigue el orden numerico**: cada documento asume que comprendes los anteriores.
2. **Ejecuta los ejemplos**: no te limites a leer, escribe y ejecuta cada fragmento de codigo.
3. **Resuelve los ejercicios**: al final de cada documento hay ejercicios propuestos con diferentes niveles de dificultad.
4. **Revisa los errores comunes**: cada documento incluye una seccion de errores tipicos que aparecen en entrevistas tecnicas.

## Tecnologias cubiertas

- **Java 21** (LTS) como version base
- **Spring Boot 3.x** para ejemplos empresariales
- **JUnit 5** en ejemplos de testing donde aplique

## Enlaces utiles

- [Java 21 JDK Documentation](https://docs.oracle.com/en/java/javase/21/)
- [Java Language Specification](https://docs.oracle.com/javase/specs/jls/se21/html/index.html)
- [Spring Boot Reference](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [Effective Java - Joshua Bloch](https://www.oreilly.com/library/view/effective-java/9780134686097/)

---

> **Nota**: Todos los documentos estan escritos para Java 21 y siguen las convenciones y buenas practicas recomendadas por Oracle y la comunidad Java.
