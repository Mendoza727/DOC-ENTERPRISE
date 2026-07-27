# 25 - Cheatsheets de Java y Tecnologias Asociadas

## Descripcion General

Coleccion de hojas de referencia rapida para las tecnologias mas usadas en el desarrollo
Java moderno. Cada cheatsheet esta disenada para consulta rapida durante el desarrollo diario.

## Contenido del Modulo

| # | Archivo | Tema | Paginas |
|---|---------|------|---------|
| 01 | [01-java-cheatsheet.md](01-java-cheatsheet.md) | Java 21 Core | Sintaxis, Streams, Records, etc. |
| 02 | [02-spring-cheatsheet.md](02-spring-cheatsheet.md) | Spring Boot 3.x | Anotaciones, Config, Security |
| 03 | [03-maven-gradle-cheatsheet.md](03-maven-gradle-cheatsheet.md) | Maven y Gradle | Comandos, plugins, ciclo de vida |
| 04 | [04-docker-k8s-cheatsheet.md](04-docker-k8s-cheatsheet.md) | Docker y Kubernetes | Comandos, Dockerfile, K8s |
| 05 | [05-git-cheatsheet.md](05-git-cheatsheet.md) | Git | Comandos, flujos, tips |
| 06 | [06-sql-cheatsheet.md](06-sql-cheatsheet.md) | SQL y JPA | Queries, JPQL, indices |

## Como Usar

Estas cheatsheets son referencias rapidas. No reemplazan la documentacion oficial
pero son utiles para:

- Recordar sintaxis durante el desarrollo
- Preparacion rapida para entrevistas
- Onboarding de nuevos miembros del equipo
- Consulta rapida de comandos menos frecuentes

## Mapa Visual

```mermaid
graph TD
    A[Java Core] --> B[Spring Boot]
    B --> C[Maven/Gradle]
    C --> D[Docker/K8s]
    D --> E[Git]
    B --> F[SQL/JPA]

    style A fill:#f44336,color:#fff
    style B fill:#4CAF50,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#2196F3,color:#fff
    style E fill:#9C27B0,color:#fff
    style F fill:#795548,color:#fff
```

## Checklist

- [ ] Tener las cheatsheets accesibles durante el desarrollo
- [ ] Personalizar con comandos y patrones propios del equipo
- [ ] Actualizar cuando se adopten nuevas versiones

## Links

- [Java 21 API Docs](https://docs.oracle.com/en/java/javase/21/docs/api/)
- [Spring Boot Reference](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [Docker Reference](https://docs.docker.com/reference/)
- [Kubernetes Cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Git Reference](https://git-scm.com/docs)
