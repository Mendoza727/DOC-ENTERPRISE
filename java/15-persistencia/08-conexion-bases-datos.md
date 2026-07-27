# 08 - Conexión a Bases de Datos

## HikariCP - Connection Pool

**HikariCP** es el pool de conexiones por defecto en Spring Boot. Es el más rápido y ligero
disponible para JVM. Gestiona un conjunto de conexiones reutilizables a la base de datos.

---

## ¿Por Qué un Connection Pool?

```mermaid
graph LR
    subgraph "Sin Pool"
        A1[Petición 1] -->|Crear conexión| B1[(BD)]
        A2[Petición 2] -->|Crear conexión| B1
        A3[Petición 3] -->|Crear conexión| B1
    end

    subgraph "Con HikariCP"
        C1[Petición 1] --> D[Pool de Conexiones]
        C2[Petición 2] --> D
        C3[Petición 3] --> D
        D -->|Reutilizar| E[(BD)]
    end

    style D fill:#e8f5e9
```

| Aspecto               | Sin Pool             | Con HikariCP          |
|-----------------------|----------------------|-----------------------|
| Crear conexión        | Cada petición (~50ms) | Una vez al inicio     |
| Conexiones abiertas   | Ilimitadas           | Controladas (máximo)  |
| Rendimiento           | Lento                | Rápido                |
| Recursos del servidor | Alto consumo         | Optimizado            |

---

## Configuración de PostgreSQL

### Dependencia

```xml
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

### application.yml

```yaml
spring:
  datasource:
    # URL de conexión JDBC a PostgreSQL
    url: jdbc:postgresql://localhost:5432/mi_aplicacion
    username: ${DB_USERNAME:postgres}         # Variable de entorno con fallback
    password: ${DB_PASSWORD:postgres}
    driver-class-name: org.postgresql.Driver

    # Configuración de HikariCP
    hikari:
      pool-name: MiApp-Pool                  # Nombre del pool (para logs)
      maximum-pool-size: 20                   # Máximo de conexiones simultáneas
      minimum-idle: 5                         # Mínimo de conexiones inactivas
      idle-timeout: 300000                    # 5 min: cerrar conexiones inactivas
      max-lifetime: 1200000                   # 20 min: vida máxima de una conexión
      connection-timeout: 20000               # 20 seg: tiempo máximo para obtener conexión
      leak-detection-threshold: 60000         # 1 min: detectar conexiones no devueltas
      auto-commit: false                      # Spring gestiona los commits

  jpa:
    hibernate:
      ddl-auto: validate                      # Solo validar esquema en producción
    show-sql: false
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect
        format_sql: true
        jdbc:
          batch_size: 50                      # Batch inserts/updates
          order_inserts: true
          order_updates: true
        default_batch_fetch_size: 16          # Evitar N+1
```

---

## Configuración de MySQL

### Dependencia

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
</dependency>
```

### application.yml

```yaml
spring:
  datasource:
    # URL de conexión JDBC a MySQL 8.x
    url: jdbc:mysql://localhost:3306/mi_aplicacion?useSSL=true&serverTimezone=UTC&characterEncoding=UTF-8
    username: ${DB_USERNAME:root}
    password: ${DB_PASSWORD:root}
    driver-class-name: com.mysql.cj.jdbc.Driver

    hikari:
      pool-name: MiApp-MySQL-Pool
      maximum-pool-size: 20
      minimum-idle: 5
      idle-timeout: 300000
      max-lifetime: 1200000
      connection-timeout: 20000

  jpa:
    hibernate:
      ddl-auto: validate
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQLDialect
```

---

## Parámetros de HikariCP

| Parámetro                    | Descripción                                           | Valor Recomendado     |
|------------------------------|-------------------------------------------------------|-----------------------|
| `maximum-pool-size`          | Máximo de conexiones en el pool                       | CPU cores * 2 + discos |
| `minimum-idle`               | Mínimo de conexiones inactivas mantenidas             | 5-10                  |
| `idle-timeout`               | Tiempo antes de cerrar una conexión inactiva          | 300000 (5 min)        |
| `max-lifetime`               | Vida máxima de una conexión (renovar periódicamente)  | 1200000 (20 min)      |
| `connection-timeout`         | Tiempo máximo para obtener una conexión del pool      | 20000 (20 seg)        |
| `leak-detection-threshold`   | Tiempo para detectar conexiones no devueltas (leaks)  | 60000 (1 min)         |
| `auto-commit`                | Auto-commit de conexiones                             | false (Spring lo gestiona) |

### Calcular maximum-pool-size

```
# Fórmula recomendada por HikariCP:
pool_size = (core_count * 2) + disk_spindles

# Ejemplo: servidor con 4 CPUs y 1 SSD
pool_size = (4 * 2) + 1 = 9 conexiones

# Para la mayoría de aplicaciones: 10-20 es suficiente
# MÁS conexiones NO siempre es mejor (sobrecarga en la BD)
```

---

## Configuración por Perfiles

```yaml
# application.yml (común)
spring:
  jpa:
    open-in-view: false  # Deshabilitar OSIV (buena práctica para API REST)

---
# application-dev.yml
spring:
  config:
    activate:
      on-profile: dev
  datasource:
    url: jdbc:postgresql://localhost:5432/mi_app_dev
    username: postgres
    password: postgres
    hikari:
      maximum-pool-size: 5
  jpa:
    hibernate:
      ddl-auto: update        # Crear/actualizar tablas automáticamente
    show-sql: true
    properties:
      hibernate:
        format_sql: true

---
# application-prod.yml
spring:
  config:
    activate:
      on-profile: prod
  datasource:
    url: jdbc:postgresql://${DB_HOST}:${DB_PORT}/${DB_NAME}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
    hikari:
      maximum-pool-size: 20
      minimum-idle: 10
      max-lifetime: 900000     # 15 min (menor que el timeout de la BD)
  jpa:
    hibernate:
      ddl-auto: validate       # Solo validar, no modificar esquema
    show-sql: false

---
# application-test.yml
spring:
  config:
    activate:
      on-profile: test
  datasource:
    url: jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1
    username: sa
    password:
    driver-class-name: org.h2.Driver
  jpa:
    hibernate:
      ddl-auto: create-drop   # Crear al inicio, eliminar al cerrar
```

---

## Múltiples DataSources

```java
// Configuración para conectar a dos bases de datos diferentes

@Configuration
public class MultiDataSourceConfig {

    // DataSource principal (PostgreSQL)
    @Bean
    @Primary
    @ConfigurationProperties(prefix = "spring.datasource.principal")
    public DataSource principalDataSource() {
        return DataSourceBuilder.create().build();
    }

    // DataSource secundario (MySQL para reportes)
    @Bean
    @ConfigurationProperties(prefix = "spring.datasource.reportes")
    public DataSource reportesDataSource() {
        return DataSourceBuilder.create().build();
    }

    // EntityManagerFactory para el DataSource principal
    @Bean
    @Primary
    public LocalContainerEntityManagerFactoryBean principalEntityManager(
            @Qualifier("principalDataSource") DataSource dataSource,
            EntityManagerFactoryBuilder builder) {
        return builder
                .dataSource(dataSource)
                .packages("com.miapp.modelo.principal")  // Paquete de entidades
                .persistenceUnit("principal")
                .build();
    }

    // TransactionManager para el DataSource principal
    @Bean
    @Primary
    public PlatformTransactionManager principalTransactionManager(
            @Qualifier("principalEntityManager")
            LocalContainerEntityManagerFactoryBean entityManagerFactory) {
        return new JpaTransactionManager(entityManagerFactory.getObject());
    }
}
```

```yaml
# application.yml para múltiples DataSources
spring:
  datasource:
    principal:
      url: jdbc:postgresql://localhost:5432/app_principal
      username: ${DB_PRINCIPAL_USER}
      password: ${DB_PRINCIPAL_PASS}
    reportes:
      url: jdbc:mysql://localhost:3306/app_reportes
      username: ${DB_REPORTES_USER}
      password: ${DB_REPORTES_PASS}
```

---

## Monitoreo del Pool de Conexiones

```java
// Exponer métricas de HikariCP con Actuator
// Dependencia: spring-boot-starter-actuator

// Las métricas están disponibles automáticamente en:
// GET /actuator/metrics/hikaricp.connections.active
// GET /actuator/metrics/hikaricp.connections.idle
// GET /actuator/metrics/hikaricp.connections.pending
// GET /actuator/metrics/hikaricp.connections.max
```

```yaml
# Habilitar métricas de HikariCP
management:
  endpoints:
    web:
      exposure:
        include: health, info, metrics
  metrics:
    export:
      prometheus:
        enabled: true   # Exportar a Prometheus (opcional)
```

```java
// Monitoreo programático del pool
@Component
@Slf4j
@RequiredArgsConstructor
public class PoolMonitor {

    private final DataSource dataSource;

    // Ejecutar cada 5 minutos
    @Scheduled(fixedRate = 300000)
    public void logPoolStats() {
        if (dataSource instanceof HikariDataSource hikariDS) {
            HikariPoolMXBean pool = hikariDS.getHikariPoolMXBean();
            log.info("Pool Stats - Activas: {}, Inactivas: {}, En espera: {}, Total: {}",
                    pool.getActiveConnections(),
                    pool.getIdleConnections(),
                    pool.getThreadsAwaitingConnection(),
                    pool.getTotalConnections());
        }
    }
}
```

---

## Diagnóstico de Problemas

| Síntoma                              | Causa Probable                  | Solución                            |
|--------------------------------------|----------------------------------|-------------------------------------|
| `Connection is not available`        | Pool agotado                     | Aumentar pool size o revisar leaks  |
| `Connection leak detected`           | Conexión no devuelta al pool     | Revisar @Transactional              |
| `Connection closed unexpectedly`     | max-lifetime mayor que BD timeout | Reducir max-lifetime               |
| Rendimiento lento en producción      | Pool muy grande o muy pequeño    | Ajustar con la fórmula de HikariCP |
| `Too many connections`               | Múltiples instancias sin ajustar | pool_size / num_instancias          |

---

## Resumen

```mermaid
graph TD
    A[Spring Boot App] --> B[HikariCP Pool]
    B --> C{Base de Datos}
    C -->|PostgreSQL| D["jdbc:postgresql://"]
    C -->|MySQL| E["jdbc:mysql://"]
    C -->|H2 Test| F["jdbc:h2:mem:"]

    B --> G["maximum-pool-size: 10-20"]
    B --> H["minimum-idle: 5"]
    B --> I["max-lifetime: 15-20 min"]

    style B fill:#e8f5e9
    style A fill:#e1f5fe
```

---

> **Siguiente:** [09 - Flyway y Liquibase](./09-flyway-liquibase.md)
