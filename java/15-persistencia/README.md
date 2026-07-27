# 15 - Persistencia de Datos con Spring Boot

## Descripcion del Modulo

Este modulo cubre todo lo necesario para trabajar con **bases de datos** desde Spring Boot 3.x
usando **JPA/Hibernate**, **Spring Data JPA**, y tecnologias NoSQL como **MongoDB** y **Redis**.
Desde las entidades basicas hasta consultas dinamicas, transacciones, migraciones y cache.

---

## Arquitectura de Persistencia

```mermaid
graph TD
    A[Controller] --> B[Service]
    B --> C[Repository]
    C --> D[Spring Data JPA]
    D --> E[Hibernate / JPA]
    E --> F[(Base de Datos)]

    B --> G[Cache - Redis]
    C --> H[Spring Data MongoDB]
    H --> I[(MongoDB)]

    subgraph "Migraciones"
        J[Flyway] --> F
        K[Liquibase] --> F
    end

    style D fill:#e8f5e9
    style E fill:#fff3e0
    style G fill:#fce4ec
```

---

## Contenido del Modulo

| # | Tema | Archivo | Descripcion |
|---|------|---------|-------------|
| 01 | JPA e Hibernate | [01-jpa-hibernate.md](./01-jpa-hibernate.md) | Entidades, @Entity, @Id, ciclo de vida, EntityManager |
| 02 | Relaciones | [02-relaciones.md](./02-relaciones.md) | @OneToMany, @ManyToOne, @ManyToMany, cascadas, fetch |
| 03 | Spring Data JPA | [03-spring-data-jpa.md](./03-spring-data-jpa.md) | JpaRepository, Query Methods, @Query, projections |
| 04 | Problema N+1 | [04-fetch-n1.md](./04-fetch-n1.md) | Deteccion, JOIN FETCH, @EntityGraph, @BatchSize |
| 05 | Transacciones | [05-transacciones.md](./05-transacciones.md) | @Transactional, ACID, propagacion, isolation |
| 06 | Specifications | [06-specifications-criteria.md](./06-specifications-criteria.md) | Consultas dinamicas, CriteriaBuilder, composicion |
| 07 | Paginacion | [07-paginacion-ordenamiento.md](./07-paginacion-ordenamiento.md) | Pageable, Page, Slice, Sort, @PageableDefault |
| 08 | Conexion a BD | [08-conexion-bases-datos.md](./08-conexion-bases-datos.md) | HikariCP, PostgreSQL, MySQL, perfiles, monitoreo |
| 09 | Migraciones | [09-flyway-liquibase.md](./09-flyway-liquibase.md) | Flyway, Liquibase, versionado de esquemas |
| 10 | MongoDB y Redis | [10-mongodb-redis.md](./10-mongodb-redis.md) | Spring Data MongoDB, Redis, @Cacheable |

---

## Dependencias Maven

```xml
<!-- pom.xml -->
<dependencies>
    <!-- Spring Data JPA + Hibernate -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <!-- PostgreSQL Driver -->
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <scope>runtime</scope>
    </dependency>

    <!-- Flyway (migraciones) -->
    <dependency>
        <groupId>org.flywaydb</groupId>
        <artifactId>flyway-core</artifactId>
    </dependency>
    <dependency>
        <groupId>org.flywaydb</groupId>
        <artifactId>flyway-database-postgresql</artifactId>
    </dependency>

    <!-- Spring Data MongoDB (opcional) -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-mongodb</artifactId>
    </dependency>

    <!-- Spring Data Redis + Cache (opcional) -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-redis</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-cache</artifactId>
    </dependency>

    <!-- H2 para testing -->
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <scope>test</scope>
    </dependency>

    <!-- Validation -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>

    <!-- Lombok -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
</dependencies>
```

---

## Configuracion Base

```yaml
# application.yml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/mi_aplicacion
    username: ${DB_USERNAME:postgres}
    password: ${DB_PASSWORD:postgres}
    hikari:
      maximum-pool-size: 10
      minimum-idle: 5

  jpa:
    hibernate:
      ddl-auto: validate          # En produccion siempre validate
    show-sql: false
    open-in-view: false           # Deshabilitar OSIV (buena practica)
    properties:
      hibernate:
        format_sql: true
        default_batch_fetch_size: 16
        jdbc:
          batch_size: 50

  flyway:
    enabled: true
    locations: classpath:db/migration
```

---

## Flujo Tipico de Persistencia

```mermaid
sequenceDiagram
    participant C as Controller
    participant S as Service
    participant R as Repository
    participant H as Hibernate
    participant DB as PostgreSQL

    C->>S: crearProducto(dto)
    S->>S: Validar reglas de negocio
    S->>R: save(entidad)
    R->>H: persist(entidad)
    H->>DB: INSERT INTO productos...
    DB-->>H: OK (id generado)
    H-->>R: Entidad con ID
    R-->>S: Entidad persistida
    S-->>C: DTO de respuesta
```

---

## Checklist de Configuracion

- [ ] Dependencia `spring-boot-starter-data-jpa` agregada
- [ ] Driver de base de datos configurado (PostgreSQL/MySQL)
- [ ] `application.yml` con URL, usuario y password
- [ ] `ddl-auto: validate` en produccion
- [ ] `open-in-view: false` configurado
- [ ] HikariCP ajustado segun carga esperada
- [ ] Flyway o Liquibase para migraciones
- [ ] Perfiles separados (dev, test, prod)
- [ ] Tests con H2 o Testcontainers

---

## Preguntas Frecuentes

**¿JPA o Hibernate?**
JPA es la especificacion (interfaz), Hibernate es la implementacion. Spring Boot usa Hibernate
por defecto como proveedor JPA.

**¿Debo usar `ddl-auto: update` en produccion?**
No. Siempre usa `validate` en produccion y gestiona los cambios de esquema con Flyway o Liquibase.

**¿Que es OSIV y por que deshabilitarlo?**
Open Session In View mantiene la sesion de Hibernate abierta durante toda la peticion HTTP.
Puede causar lazy loading inesperado en la capa de presentacion. Con `open-in-view: false`,
las consultas deben resolverse en la capa de servicio.

**¿Spring Data JPA reemplaza a Hibernate?**
No. Spring Data JPA es una capa de abstraccion sobre JPA/Hibernate que reduce el codigo
boilerplate con repositorios automaticos.

---

> **Comenzar:** [01 - JPA e Hibernate](./01-jpa-hibernate.md)
