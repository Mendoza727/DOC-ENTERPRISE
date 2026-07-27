# 21 - Arquitecturas de Software en Java

## Descripcion General

Este modulo cubre los patrones arquitectonicos mas importantes en el ecosistema Java,
desde los clasicos como MVC y arquitectura en capas hasta los modernos como hexagonal,
Clean Architecture, DDD, CQRS y microservicios.

## Contenido del Modulo

| # | Archivo | Tema | Nivel |
|---|---------|------|-------|
| 01 | [01-mvc.md](01-mvc.md) | Patron MVC | Basico |
| 02 | [02-arquitectura-capas.md](02-arquitectura-capas.md) | Arquitectura en Capas | Basico |
| 03 | [03-hexagonal.md](03-hexagonal.md) | Arquitectura Hexagonal (Ports & Adapters) | Intermedio |
| 04 | [04-clean-architecture.md](04-clean-architecture.md) | Clean Architecture | Intermedio |
| 05 | [05-ddd.md](05-ddd.md) | Domain-Driven Design | Avanzado |
| 06 | [06-cqrs-event-driven.md](06-cqrs-event-driven.md) | CQRS y Event-Driven Architecture | Avanzado |
| 07 | [07-microservicios.md](07-microservicios.md) | Microservicios con Spring Boot 3.x | Avanzado |
| 08 | [08-comparativa.md](08-comparativa.md) | Comparativa de Arquitecturas | Todos |

## Mapa de Aprendizaje

```mermaid
graph TD
    A[MVC] --> B[Capas]
    B --> C[Hexagonal]
    C --> D[Clean Architecture]
    D --> E[DDD]
    E --> F[CQRS / Event-Driven]
    F --> G[Microservicios]
    G --> H[Comparativa Final]

    style A fill:#4CAF50,color:#fff
    style B fill:#4CAF50,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#f44336,color:#fff
    style F fill:#f44336,color:#fff
    style G fill:#f44336,color:#fff
    style H fill:#2196F3,color:#fff
```

## Prerequisitos

- Java 21 (LTS)
- Spring Boot 3.x
- Conocimientos basicos de POO y patrones de diseno
- Maven o Gradle

## Tecnologias Utilizadas

| Tecnologia | Version | Uso |
|------------|---------|-----|
| Java | 21 LTS | Lenguaje base |
| Spring Boot | 3.2+ | Framework principal |
| Spring Data JPA | 3.x | Persistencia |
| Spring Web | 3.x | API REST |
| Maven / Gradle | 3.9+ / 8+ | Build tools |
| Docker | 24+ | Contenedores |

## Checklist de Progreso

- [ ] Comprender MVC y su implementacion en Spring
- [ ] Dominar la arquitectura en capas
- [ ] Implementar una aplicacion con arquitectura hexagonal
- [ ] Aplicar Clean Architecture en un proyecto real
- [ ] Modelar un dominio con DDD
- [ ] Implementar CQRS con eventos
- [ ] Descomponer un monolito en microservicios
- [ ] Comparar y elegir la arquitectura adecuada para cada caso

## Links de Referencia

- [Spring Boot Reference](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [Martin Fowler - Architecture](https://martinfowler.com/architecture/)
- [Clean Architecture - Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [DDD Reference - Eric Evans](https://www.domainlanguage.com/ddd/reference/)

## FAQ

**P: Cual arquitectura debo usar para un proyecto nuevo?**
R: Depende del tamano y complejidad. Para proyectos pequenos, MVC/Capas. Para medianos, Hexagonal/Clean. Para grandes y distribuidos, DDD + Microservicios.

**P: Puedo mezclar arquitecturas?**
R: Si, es comun usar DDD dentro de cada microservicio con arquitectura hexagonal interna.

**P: Necesito aplicar todo desde el inicio?**
R: No. Empieza simple y evoluciona. Over-engineering es tan danino como under-engineering.

---

> **Nota**: Todos los ejemplos estan actualizados a Java 21 y Spring Boot 3.x con Jakarta EE.
