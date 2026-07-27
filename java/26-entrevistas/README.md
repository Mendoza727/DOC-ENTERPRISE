# 26 - Preguntas de Entrevista Java

## Descripcion General

Coleccion completa de preguntas de entrevista para diferentes niveles de seniority en
el ecosistema Java. Cada pregunta incluye respuesta detallada, codigo de ejemplo cuando
aplica, y errores comunes que se cometen al responder.

## Contenido del Modulo

| # | Archivo | Nivel | Preguntas |
|---|---------|-------|-----------|
| 01 | [01-preguntas-junior.md](01-preguntas-junior.md) | Junior (0-2 anios) | 50+ |
| 02 | [02-preguntas-semi-senior.md](02-preguntas-semi-senior.md) | Semi-Senior (2-4 anios) | 50+ |
| 03 | [03-preguntas-senior.md](03-preguntas-senior.md) | Senior (4-7 anios) | 50+ |
| 04 | [04-preguntas-staff.md](04-preguntas-staff.md) | Staff/Principal (7+ anios) | 30+ |
| 05 | [05-preguntas-spring.md](05-preguntas-spring.md) | Spring Boot 3.x | 40+ |
| 06 | [06-preguntas-sql.md](06-preguntas-sql.md) | SQL y Bases de Datos | 30+ |

## Distribucion por Nivel

```mermaid
graph TD
    subgraph "Junior"
        J1[Java Core]
        J2[OOP]
        J3[Colecciones]
        J4[Strings]
    end

    subgraph "Semi-Senior"
        S1[Streams/Lambdas]
        S2[Concurrencia basica]
        S3[Patrones de diseno]
        S4[Testing]
    end

    subgraph "Senior"
        SR1[JVM/GC]
        SR2[Arquitectura]
        SR3[Performance]
        SR4[System Design]
    end

    subgraph "Staff"
        ST1[Liderazgo tecnico]
        ST2[Trade-offs]
        ST3[Escalabilidad]
        ST4[Estrategia]
    end

    J1 --> S1
    J2 --> S2
    S1 --> SR1
    S2 --> SR2
    SR1 --> ST1
    SR2 --> ST2

    style J1 fill:#4CAF50,color:#fff
    style S1 fill:#FF9800,color:#fff
    style SR1 fill:#f44336,color:#fff
    style ST1 fill:#9C27B0,color:#fff
```

## Consejos Generales para Entrevistas

### Antes de la Entrevista

- [ ] Revisar los fundamentos de Java (OOP, colecciones, excepciones)
- [ ] Practicar coding en pizarra/editor sin autocompletado
- [ ] Preparar ejemplos de proyectos reales que hayas hecho
- [ ] Investigar la empresa y su stack tecnologico
- [ ] Preparar preguntas para hacer al entrevistador

### Durante la Entrevista

- [ ] Pensar en voz alta - El proceso es tan importante como la respuesta
- [ ] Si no sabes algo, decirlo honestamente
- [ ] Dar ejemplos concretos de tu experiencia
- [ ] Preguntar clarificaciones cuando sea necesario
- [ ] Mencionar trade-offs, no solo la "respuesta correcta"

### Errores Comunes en Entrevistas

| Error | Solucion |
|-------|---------|
| Responder sin pensar | Tomarse 10 segundos para organizar ideas |
| Dar respuestas de libro | Dar ejemplos practicos reales |
| No admitir desconocimiento | Decir "no estoy seguro pero creo que..." |
| No hacer preguntas | Siempre preguntar al final |
| No mencionar trade-offs | "Depende del contexto, porque..." |
| Codigo sin compilar mentalmente | Repasar el codigo antes de presentarlo |

## Temas por Frecuencia en Entrevistas

| Frecuencia | Tema | Nivel |
|:---:|------|-------|
| Muy alta | Collections (HashMap, ArrayList) | Junior+ |
| Muy alta | Streams y Lambdas | Semi-Senior+ |
| Muy alta | Spring Boot basics | Junior+ |
| Alta | Concurrencia y threads | Semi-Senior+ |
| Alta | JPA/Hibernate (N+1, lazy loading) | Semi-Senior+ |
| Alta | SOLID y patrones | Semi-Senior+ |
| Media | JVM y Garbage Collection | Senior+ |
| Media | System Design | Senior+ |
| Media | Microservicios | Senior+ |
| Baja | Event Sourcing, CQRS | Staff+ |

## Links

- [Java Interview Questions - Baeldung](https://www.baeldung.com/java-interview-questions)
- [Spring Interview Questions](https://www.baeldung.com/spring-interview-questions)
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
- [LeetCode - Java](https://leetcode.com/problemset/all/?topicSlugs=java)
