# Spring Framework — Guía Completa

> **Spring Framework 6.x · Java 21 · Documentación profesional en español**

---

## Índice de Contenidos

| # | Archivo | Tema Principal | Conceptos Clave |
|---|---------|---------------|-----------------|
| 01 | [IoC y Dependency Injection](./01-ioc-di.md) | Inversión de Control y DI | Constructor, Setter, Field injection, `@Autowired`, `@Qualifier`, `@Primary` |
| 02 | [Beans y Componentes](./02-beans-componentes.md) | Estereotipos y configuración | `@Bean`, `@Component`, `@Service`, `@Repository`, `@Controller`, `@RestController`, `@Configuration` |
| 03 | [Ciclo de Vida del Bean](./03-bean-lifecycle.md) | Lifecycle y Scopes | `@PostConstruct`, `@PreDestroy`, singleton, prototype, request, session, `@Lazy` |
| 04 | [ApplicationContext](./04-application-context.md) | Contenedor y configuración | `ApplicationContext`, `BeanFactory`, `@Value`, `@ConfigurationProperties` |
| 05 | [Profiles y Eventos](./05-profiles-eventos.md) | Ambientes y eventos | `@Profile`, `ApplicationEvent`, `@EventListener`, eventos async |
| 06 | [AOP](./06-aop.md) | Programación Orientada a Aspectos | `@Aspect`, `@Before`, `@After`, `@Around`, pointcuts, proxies |
| 07 | [Scheduling, Async y Caching](./07-scheduling-async-caching.md) | Tareas programadas y caché | `@Scheduled`, `@Async`, `@Cacheable`, `@CacheEvict`, cron |
| 08 | [Validación](./08-validation.md) | Bean Validation | `@Valid`, `@NotNull`, `@NotBlank`, custom validators, grupos |

---

## Mapa de Aprendizaje

```mermaid
graph LR
    A[01 - IoC y DI] --> B[02 - Beans y Componentes]
    B --> C[03 - Bean Lifecycle]
    C --> D[04 - ApplicationContext]
    D --> E[05 - Profiles y Eventos]
    E --> F[06 - AOP]
    F --> G[07 - Scheduling, Async, Caching]
    G --> H[08 - Validación]

    style A fill:#4CAF50,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#9C27B0,color:#fff
    style E fill:#F44336,color:#fff
    style F fill:#00BCD4,color:#fff
    style G fill:#795548,color:#fff
    style H fill:#607D8B,color:#fff
```

---

## Arquitectura de Spring Framework

```mermaid
graph TB
    subgraph "Spring Framework 6.x"
        subgraph "Core Container"
            IoC["IoC Container"]
            Beans["Beans"]
            Context["Context"]
            SpEL["SpEL"]
        end

        subgraph "Data Access"
            JDBC["JDBC"]
            ORM["ORM"]
            TX["Transactions"]
            JPA["JPA"]
        end

        subgraph "Web"
            MVC["Spring MVC"]
            WebFlux["WebFlux"]
            REST["REST"]
            WebSocket["WebSocket"]
        end

        subgraph "Cross-Cutting"
            AOP["AOP"]
            Security["Security"]
            Validation["Validation"]
            Caching["Caching"]
        end
    end

    IoC --> Beans
    Beans --> Context
    Context --> AOP
    Context --> MVC
    Context --> JDBC
```

---

## Requisitos Previos

- [x] Java 21 instalado y configurado
- [x] Maven o Gradle configurado
- [x] IDE con soporte Spring (IntelliJ IDEA recomendado)
- [x] Conocimientos sólidos de Java SE (módulos 01-10)
- [x] Familiaridad con interfaces y patrones de diseño

---

## Dependencia Maven Base

```xml
<!-- pom.xml para Spring Framework 6.x -->
<properties>
    <java.version>21</java.version>
    <spring.version>6.1.12</spring.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
        <version>${spring.version}</version>
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-webmvc</artifactId>
        <version>${spring.version}</version>
    </dependency>
</dependencies>
```

---

## Convenciones de Esta Guía

| Símbolo | Significado |
|---------|------------|
| **Nota** | Información complementaria importante |
| **Advertencia** | Error común o trampa frecuente |
| **Buena práctica** | Recomendación profesional |
| **Entrevista** | Pregunta frecuente en entrevistas técnicas |
| **Ejercicio** | Práctica para consolidar conocimientos |

---

## Recursos Externos

- [Documentación oficial de Spring Framework](https://docs.spring.io/spring-framework/reference/)
- [Spring Framework GitHub](https://github.com/spring-projects/spring-framework)
- [Baeldung - Spring Tutorials](https://www.baeldung.com/spring-tutorial)
- [Spring Guides](https://spring.io/guides)

---

> **Siguiente:** [01 - IoC y Dependency Injection](./01-ioc-di.md)
