# Spring Boot — Guía Completa

> **Spring Boot 3.x · Java 21 · Documentación profesional en español**

---

## Índice de Contenidos

| # | Archivo | Tema Principal | Conceptos Clave |
|---|---------|---------------|-----------------|
| 01 | [¿Qué es Spring Boot?](./01-que-es-springboot.md) | Spring Boot vs Spring | Auto-configuración, starters, Spring Initializr |
| 02 | [Configuración](./02-configuracion.md) | Properties y YAML | `application.properties` vs `yml`, perfiles, variables de entorno, `@ConfigurationProperties` |
| 03 | [Starters y Auto-configuración](./03-starters-autoconfiguration.md) | Starters y @Conditional | Starters comunes, auto-configuración personalizada |
| 04 | [Logging](./04-logging.md) | Registro de eventos | SLF4J, Logback, niveles, MDC, logging estructurado |
| 05 | [Manejo de Errores](./05-manejo-errores.md) | Gestión de excepciones | `@ControllerAdvice`, `@ExceptionHandler`, ProblemDetail (RFC 7807) |
| 06 | [DTO y Mapper](./06-dto-mapper.md) | Transferencia de datos | DTO pattern, Record como DTO, MapStruct, mapper manual |
| 07 | [Actuator](./07-actuator.md) | Monitoreo y salud | `/health`, `/info`, `/metrics`, custom health indicators |
| 08 | [DevTools y Tips](./08-devtools-tips.md) | Productividad | DevTools, hot reload, tips de desarrollo |

---

## Mapa de Aprendizaje

```mermaid
graph LR
    A[01 - Qué es Spring Boot] --> B[02 - Configuración]
    B --> C[03 - Starters y Auto-config]
    C --> D[04 - Logging]
    D --> E[05 - Manejo de Errores]
    E --> F[06 - DTO y Mapper]
    F --> G[07 - Actuator]
    G --> H[08 - DevTools y Tips]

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

## Arquitectura de Spring Boot

```mermaid
graph TB
    subgraph "Tu Aplicación"
        CODE["Código de Negocio"]
        CTRL["Controllers"]
        SVC["Services"]
        REPO["Repositories"]
    end

    subgraph "Spring Boot"
        AUTO["Auto-configuración"]
        START["Starters"]
        ACT["Actuator"]
        DEV["DevTools"]
        EMB["Servidor Embebido<br/>(Tomcat/Jetty/Undertow)"]
    end

    subgraph "Spring Framework"
        IOC["IoC Container"]
        MVC["Spring MVC"]
        DATA["Spring Data"]
        SEC["Spring Security"]
        AOP["AOP"]
    end

    CODE --> AUTO
    AUTO --> IOC
    START --> AUTO
    ACT --> IOC
    EMB --> MVC
```

---

## Requisitos Previos

- [x] Java 21 instalado (LTS)
- [x] Maven 3.9+ o Gradle 8+
- [x] IDE recomendado: IntelliJ IDEA o VS Code con Extension Pack for Java
- [x] Conocimientos sólidos de Spring Framework (módulo 11)
- [x] Familiaridad con REST APIs y HTTP

---

## Versiones Utilizadas

| Tecnología | Versión |
|-----------|---------|
| Java | 21 LTS |
| Spring Boot | 3.3.x |
| Spring Framework | 6.1.x |
| Maven | 3.9+ |
| Gradle | 8.x |

---

## Dependencia Base (pom.xml)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.3.4</version>
    </parent>

    <groupId>com.empresa</groupId>
    <artifactId>sistema-gestion</artifactId>
    <version>1.0.0</version>

    <properties>
        <java.version>21</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## Estructura Típica de un Proyecto

```
mi-proyecto/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/empresa/miapp/
│   │   │       ├── MiAppApplication.java       ← Clase principal
│   │   │       ├── config/
│   │   │       ├── common/exception/
│   │   │       ├── empleado/                    ← Módulo por dominio
│   │   │       │   ├── EmpleadoController.java
│   │   │       │   ├── EmpleadoService.java
│   │   │       │   ├── EmpleadoRepository.java
│   │   │       │   ├── Empleado.java
│   │   │       │   └── dto/
│   │   │       └── producto/
│   │   └── resources/
│   │       ├── application.yml
│   │       ├── application-dev.yml
│   │       ├── application-prod.yml
│   │       ├── static/
│   │       └── templates/
│   └── test/
│       └── java/
├── pom.xml
└── README.md
```

---

## Cómo Usar Este Módulo

1. Lee los archivos en orden numérico
2. Ejecuta los ejemplos de código en tu IDE
3. Completa los ejercicios propuestos al final de cada archivo
4. Revisa las FAQ y errores comunes antes de una entrevista

---

## Checklist de Progreso

- [ ] Entiendo la diferencia entre Spring y Spring Boot
- [ ] Sé configurar propiedades y perfiles
- [ ] Comprendo los starters y la auto-configuración
- [ ] Manejo logging con SLF4J y Logback
- [ ] Implemento manejo global de errores con ProblemDetail
- [ ] Uso DTOs con Records y MapStruct
- [ ] Configuro Actuator para monitoreo
- [ ] Conozco DevTools y trucos de productividad

---

## Recursos Externos

- [Documentación oficial de Spring Boot](https://docs.spring.io/spring-boot/reference/)
- [Spring Initializr](https://start.spring.io/)
- [Spring Boot GitHub](https://github.com/spring-projects/spring-boot)
- [Baeldung - Spring Boot](https://www.baeldung.com/spring-boot)
- [Migración de Spring Boot 2.x a 3.x](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide)

---

> **Módulo anterior:** [11 - Spring Framework](../11-spring/README.md)
> **Siguiente:** [01 - ¿Qué es Spring Boot?](./01-que-es-springboot.md)

> **Nota:** Todo el contenido está orientado a Spring Boot 3.x con Java 21. Las APIs legacy de Spring Boot 2.x se mencionan solo para contexto histórico.
