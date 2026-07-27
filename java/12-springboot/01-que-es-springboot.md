# 01 — ¿Qué es Spring Boot?

> **Spring Boot 3.x · Java 21**
> Spring Boot vs Spring Framework, auto-configuración, starters y Spring Initializr.

---

## Tabla de Contenidos

1. [Spring Framework vs Spring Boot](#1-spring-framework-vs-spring-boot)
2. [Filosofía de Spring Boot](#2-filosofía-de-spring-boot)
3. [Auto-configuración](#3-auto-configuración)
4. [Starters](#4-starters)
5. [Spring Initializr](#5-spring-initializr)
6. [Anatomía de una aplicación Spring Boot](#6-anatomía-de-una-aplicación-spring-boot)
7. [Servidor embebido](#7-servidor-embebido)
8. [Empaquetado y ejecución](#8-empaquetado-y-ejecución)
9. [Errores comunes en entrevistas](#9-errores-comunes-en-entrevistas)
10. [Ejercicios](#10-ejercicios)
11. [FAQ](#11-faq)

---

## 1. Spring Framework vs Spring Boot

### Spring Framework (sin Boot)

Para crear una aplicación web con Spring Framework puro, necesitas configurar manualmente cada componente:

```xml
<!-- pom.xml — SOLO Spring Framework (SIN Boot) -->
<dependencies>
    <!-- Cada dependencia con versión explícita y compatible entre sí -->
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-webmvc</artifactId>
        <version>6.1.12</version>
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
        <version>6.1.12</version>
    </dependency>
    <dependency>
        <groupId>com.fasterxml.jackson.core</groupId>
        <artifactId>jackson-databind</artifactId>
        <version>2.17.2</version>
    </dependency>
    <dependency>
        <groupId>jakarta.servlet</groupId>
        <artifactId>jakarta.servlet-api</artifactId>
        <version>6.0.0</version>
        <scope>provided</scope>
    </dependency>
    <!-- + muchas más dependencias con versiones compatibles... -->
</dependencies>
```

```java
// Configuración manual de DispatcherServlet — necesario sin Boot
public class WebAppInitializer extends AbstractAnnotationConfigDispatcherServletInitializer {

    @Override
    protected Class<?>[] getRootConfigClasses() {
        return new Class[]{AppConfig.class, SecurityConfig.class};
    }

    @Override
    protected Class<?>[] getServletConfigClasses() {
        return new Class[]{WebConfig.class};
    }

    @Override
    protected String[] getServletMappings() {
        return new String[]{"/"};
    }
}

// Configuración manual de MVC
@Configuration
@EnableWebMvc
@ComponentScan("com.empresa")
public class WebConfig implements WebMvcConfigurer {

    @Bean
    public ViewResolver viewResolver() {
        // Configuración manual del view resolver
        InternalResourceViewResolver resolver = new InternalResourceViewResolver();
        resolver.setPrefix("/WEB-INF/views/");
        resolver.setSuffix(".jsp");
        return resolver;
    }

    @Override
    public void configureMessageConverters(List<HttpMessageConverter<?>> converters) {
        // Configuración manual de Jackson para JSON
        converters.add(new MappingJackson2HttpMessageConverter());
    }
}

// Configuración manual del DataSource
@Configuration
public class DataSourceConfig {

    @Bean
    public DataSource dataSource() {
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl("jdbc:postgresql://localhost:5432/midb");
        ds.setUsername("usuario");
        ds.setPassword("clave");
        ds.setMaximumPoolSize(10);
        return ds;
    }

    @Bean
    public JdbcTemplate jdbcTemplate(DataSource dataSource) {
        return new JdbcTemplate(dataSource);
    }

    @Bean
    public PlatformTransactionManager transactionManager(DataSource dataSource) {
        return new DataSourceTransactionManager(dataSource);
    }
}
```

### La misma aplicación CON Spring Boot

```xml
<!-- pom.xml — Con Spring Boot -->
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.3.4</version>
</parent>

<dependencies>
    <!-- UN solo starter incluye todo lo necesario -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
        <!-- Sin versión — la hereda del parent -->
    </dependency>
</dependencies>
```

```java
// UNA sola clase — Spring Boot configura TODO automáticamente
@SpringBootApplication
public class Aplicacion {
    public static void main(String[] args) {
        SpringApplication.run(Aplicacion.class, args);
    }
}
```

```yaml
# application.yml — solo las propiedades que necesitas cambiar
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/midb
    username: usuario
    password: clave
# Spring Boot auto-configura: DataSource, JdbcTemplate,
# TransactionManager, HikariCP, Tomcat, Jackson... TODO automáticamente.
```

### Tabla comparativa

| Aspecto | Spring Framework | Spring Boot |
|---------|-----------------|-------------|
| **Configuración** | Manual y extensa (XML o Java Config) | Automática (convention over configuration) |
| **Dependencias** | Gestión manual de versiones | Starters con versiones curadas y compatibles |
| **Servidor web** | Externo (WAR en Tomcat) | Embebido (Tomcat, Jetty, Undertow) |
| **Empaquetado** | WAR | JAR ejecutable |
| **Arranque** | `web.xml` o `WebApplicationInitializer` | `main()` con `SpringApplication.run()` |
| **Properties** | Configuración manual de `PropertySource` | `application.properties/yml` automático |
| **Monitoreo** | Implementar manualmente | Actuator incluido |
| **Tiempo de setup** | Horas | Minutos |
| **Versión actual** | 6.1.x | 3.3.x |
| **Java mínimo (Boot 3.x)** | 17 | 17 (recomendado 21) |

---

## 2. Filosofía de Spring Boot

```mermaid
graph TB
    subgraph "Principios de Spring Boot"
        A["Convention over Configuration<br/>Configuración por convención"]
        B["Opiniones por defecto<br/>(que se pueden cambiar)"]
        C["Standalone Applications<br/>Aplicaciones autosuficientes"]
        D["Production-ready<br/>Listo para producción"]
    end

    A --> E["Funciona sin configuración explícita"]
    B --> F["Tomcat por defecto,<br/>pero puedes usar Jetty"]
    C --> G["JAR ejecutable con<br/>servidor embebido"]
    D --> H["Actuator, Health checks,<br/>Métricas, Logging"]
```

### Los 4 pilares

| Pilar | Descripción | Ejemplo concreto |
|-------|-------------|-----------------|
| **Auto-configuración** | Configura beans automáticamente basándose en el classpath | Si tienes `spring-boot-starter-web`, configura Tomcat, MVC y Jackson automáticamente |
| **Starters** | Dependencias curadas con versiones compatibles | `spring-boot-starter-data-jpa` incluye Hibernate, HikariCP, Spring Data JPA |
| **Actuator** | Endpoints de monitoreo y salud | `/actuator/health`, `/actuator/metrics`, `/actuator/info` |
| **DevTools y CLI** | Herramientas de productividad | Hot reload, restart automático, consola remota |

---

## 3. Auto-configuración

Spring Boot examina el **classpath** y las **propiedades** para configurar beans automáticamente.

```mermaid
sequenceDiagram
    participant App as Aplicación
    participant SB as SpringBoot
    participant AC as AutoConfiguration
    participant CP as Classpath

    App->>SB: @SpringBootApplication
    SB->>AC: Escanea META-INF/spring/<br/>AutoConfiguration.imports
    AC->>CP: Verifica clases en classpath
    CP-->>AC: DataSource.class encontrada
    AC->>AC: @ConditionalOnClass pasa
    AC->>AC: @ConditionalOnMissingBean verifica
    AC->>SB: Configura DataSourceAutoConfiguration
    SB-->>App: Beans listos para usar
```

### ¿Qué es @SpringBootApplication?

```java
// @SpringBootApplication es una meta-anotación que combina tres:
@SpringBootApplication
public class Aplicacion { }

// Es equivalente a:
@Configuration           // Esta clase es fuente de configuración de beans
@EnableAutoConfiguration // Activa la auto-configuración basada en classpath
@ComponentScan           // Escanea beans en este paquete y sub-paquetes
public class Aplicacion { }
```

### Ejemplo de auto-configuración interna

Esto es lo que Spring Boot hace **internamente** por ti (no necesitas escribirlo):

```java
// Clase interna de Spring Boot — solo para entender cómo funciona
@AutoConfiguration
@ConditionalOnClass(DataSource.class)                    // Solo si DataSource está en el classpath
@ConditionalOnProperty(name = "spring.datasource.url")   // Solo si la URL está configurada
@EnableConfigurationProperties(DataSourceProperties.class)
public class DataSourceAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean(DataSource.class)  // Solo si TÚ no definiste tu propio DataSource
    public DataSource dataSource(DataSourceProperties properties) {
        return DataSourceBuilder.create()
                .url(properties.getUrl())
                .username(properties.getUsername())
                .password(properties.getPassword())
                .build();
    }
}
```

### Ver qué se auto-configuró

```properties
# application.properties — mostrar informe de auto-configuración
debug=true
# o en línea de comandos: java -jar app.jar --debug
```

Esto genera un informe detallado al arrancar:

```
============================
CONDITIONS EVALUATION REPORT
============================

Positive matches:
-----------------
   DataSourceAutoConfiguration matched:
      - @ConditionalOnClass found required class 'javax.sql.DataSource'
      - @ConditionalOnProperty (spring.datasource.url) matched

Negative matches:
-----------------
   RabbitAutoConfiguration:
      - @ConditionalOnClass did not find required class 'com.rabbitmq.client.Channel'
```

### Desactivar auto-configuración

```java
// Excluir auto-configuración específica
@SpringBootApplication(exclude = {
    DataSourceAutoConfiguration.class,       // No configurar BD automáticamente
    SecurityAutoConfiguration.class          // No configurar seguridad automáticamente
})
public class Aplicacion { }

// O en properties
// spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration
```

---

## 4. Starters

Los **starters** son dependencias curadas que incluyen todo lo necesario para una funcionalidad específica.

### Starters principales

| Starter | Incluye | Uso |
|---------|---------|-----|
| `spring-boot-starter-web` | Tomcat, Spring MVC, Jackson | APIs REST y aplicaciones web |
| `spring-boot-starter-data-jpa` | Hibernate, HikariCP, Spring Data JPA | Acceso a bases de datos |
| `spring-boot-starter-security` | Spring Security, filtros | Autenticación y autorización |
| `spring-boot-starter-validation` | Hibernate Validator, Jakarta Validation | Validación de beans |
| `spring-boot-starter-actuator` | Endpoints de monitoreo | Health, metrics, info |
| `spring-boot-starter-test` | JUnit 5, Mockito, AssertJ, MockMvc | Testing |
| `spring-boot-starter-cache` | Abstracción de caché | Caffeine, Redis, etc. |
| `spring-boot-starter-mail` | Jakarta Mail | Envío de emails |
| `spring-boot-starter-aop` | Spring AOP, AspectJ | Programación orientada a aspectos |
| `spring-boot-starter-webflux` | Reactor, Netty | Programación reactiva |
| `spring-boot-starter-data-redis` | Lettuce, Spring Data Redis | Redis |
| `spring-boot-starter-oauth2-resource-server` | Spring Security OAuth2 | JWT y OAuth2 |

### ¿Qué incluye un starter?

```mermaid
graph TB
    subgraph "spring-boot-starter-web"
        WEB["spring-boot-starter-web"]
        WEB --> TOM["Tomcat (embebido)"]
        WEB --> MVC["Spring MVC"]
        WEB --> JAK["Jackson (JSON)"]
        WEB --> CORE["spring-boot-starter<br/>(logging, yaml, core)"]
    end

    subgraph "spring-boot-starter-data-jpa"
        JPA["spring-boot-starter-data-jpa"]
        JPA --> HIB["Hibernate ORM 6.x"]
        JPA --> HIK["HikariCP (pool)"]
        JPA --> SDJ["Spring Data JPA"]
        JPA --> TX["Spring TX"]
    end
```

### Ejemplo: dependencias para una app empresarial

```xml
<dependencies>
    <!-- API REST con servidor embebido -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- Base de datos con JPA/Hibernate -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <!-- Validación de beans -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>

    <!-- Seguridad -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>

    <!-- Monitoreo -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>

    <!-- Driver PostgreSQL (runtime) -->
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <scope>runtime</scope>
    </dependency>

    <!-- H2 para desarrollo (runtime) -->
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <scope>runtime</scope>
    </dependency>

    <!-- Testing -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

---

## 5. Spring Initializr

[Spring Initializr](https://start.spring.io/) es la herramienta oficial para generar proyectos Spring Boot.

### Opciones de configuración

| Campo | Recomendación |
|-------|---------------|
| **Project** | Maven (más común) o Gradle (Kotlin DSL) |
| **Language** | Java |
| **Spring Boot** | Última versión estable (3.3.x) |
| **Group** | `com.empresa` (dominio invertido) |
| **Artifact** | Nombre del proyecto en kebab-case |
| **Packaging** | Jar (con servidor embebido) |
| **Java** | 21 |

### Alternativa por línea de comandos

```bash
# Usando curl contra start.spring.io
curl https://start.spring.io/starter.zip \
  -d dependencies=web,data-jpa,validation,actuator \
  -d javaVersion=21 \
  -d bootVersion=3.3.4 \
  -d type=maven-project \
  -d groupId=com.empresa \
  -d artifactId=mi-proyecto \
  -o mi-proyecto.zip

# Descomprimir
unzip mi-proyecto.zip -d mi-proyecto
```

### Estructura generada

```
mi-proyecto/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/empresa/miproyecto/
│   │   │       └── MiProyectoApplication.java     ← Clase principal
│   │   └── resources/
│   │       ├── application.properties              ← Configuración
│   │       ├── static/                             ← Archivos estáticos
│   │       └── templates/                          ← Plantillas (Thymeleaf)
│   └── test/
│       └── java/
│           └── com/empresa/miproyecto/
│               └── MiProyectoApplicationTests.java ← Test de arranque
├── pom.xml                                          ← Dependencias
├── mvnw                                             ← Maven Wrapper (Linux/Mac)
├── mvnw.cmd                                         ← Maven Wrapper (Windows)
└── .gitignore
```

---

## 6. Anatomía de una Aplicación Spring Boot

### Clase principal

```java
package com.empresa.gestion;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

/**
 * Punto de entrada de la aplicación.
 * @SpringBootApplication combina:
 * - @Configuration: esta clase es fuente de configuración
 * - @EnableAutoConfiguration: activa la auto-configuración
 * - @ComponentScan: escanea beans en este paquete y sub-paquetes
 *
 * IMPORTANTE: colocar esta clase en el paquete RAÍZ del proyecto
 * para que @ComponentScan encuentre todos los beans.
 */
@SpringBootApplication
public class GestionApplication {

    public static void main(String[] args) {
        // Crea el ApplicationContext, escanea beans, auto-configura,
        // arranca el servidor embebido (Tomcat por defecto)
        SpringApplication.run(GestionApplication.class, args);
    }
}
```

### Personalización del arranque

```java
@SpringBootApplication
public class GestionApplication {

    public static void main(String[] args) {
        SpringApplication app = new SpringApplication(GestionApplication.class);

        // Personalizar el arranque
        app.setBannerMode(Banner.Mode.OFF);            // Desactivar banner ASCII
        app.setAdditionalProfiles("dev");               // Perfil por defecto
        app.setLazyInitialization(true);                 // Lazy initialization global

        // Listener para cuando la app esté lista
        app.addListeners(event -> {
            if (event instanceof ApplicationReadyEvent ready) {
                String port = ready.getApplicationContext()
                        .getEnvironment().getProperty("server.port", "8080");
                System.out.println("Aplicación lista en http://localhost:" + port);
            }
        });

        app.run(args);
    }
}
```

### Primer controlador REST

```java
package com.empresa.gestion.saludo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.time.LocalDateTime;
import java.util.Map;

/**
 * @RestController = @Controller + @ResponseBody
 * Todos los métodos devuelven JSON por defecto (gracias a Jackson).
 */
@RestController
@RequestMapping("/api/v1")
public class SaludoController {

    // GET http://localhost:8080/api/v1/saludo?nombre=Juan
    @GetMapping("/saludo")
    public Map<String, Object> saludar(
            @RequestParam(defaultValue = "Mundo") String nombre) {
        return Map.of(
                "mensaje", "Hola, %s!".formatted(nombre),
                "java", System.getProperty("java.version"),
                "springBoot", "3.3.x",
                "timestamp", LocalDateTime.now()
        );
    }
}
```

### Estructura de paquetes recomendada (por dominio)

```
com.empresa.gestion/
├── GestionApplication.java              ← @SpringBootApplication (RAÍZ)
├── config/
│   ├── SecurityConfig.java
│   ├── CacheConfig.java
│   └── OpenApiConfig.java
├── common/
│   ├── exception/
│   │   ├── GlobalExceptionHandler.java
│   │   ├── RecursoNoEncontradoException.java
│   │   └── ErrorResponse.java
│   └── util/
│       └── DateUtils.java
├── empleado/                            ← Módulo por dominio
│   ├── EmpleadoController.java
│   ├── EmpleadoService.java
│   ├── EmpleadoRepository.java
│   ├── Empleado.java                    ← Entidad JPA
│   └── dto/
│       ├── EmpleadoRequest.java         ← Record DTO
│       └── EmpleadoResponse.java        ← Record DTO
├── departamento/                        ← Otro módulo
│   ├── DepartamentoController.java
│   └── ...
└── producto/
    └── ...
```

---

## 7. Servidor Embebido

Spring Boot incluye un servidor web embebido que se ejecuta dentro del JAR.

| Servidor | Starter | Características |
|----------|---------|-----------------|
| **Tomcat** | Incluido en `starter-web` | Default. Más usado. Servlet-based. |
| **Jetty** | Reemplazar Tomcat | Más ligero. Bueno para microservicios. |
| **Undertow** | Reemplazar Tomcat | Alto rendimiento. Non-blocking. |
| **Netty** | `starter-webflux` | Reactivo. No es Servlet. |

### Cambiar de Tomcat a Jetty

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
        </exclusion>
    </exclusions>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jetty</artifactId>
</dependency>
```

### Configuración del servidor

```properties
# Puerto
server.port=8080
server.port=0                              # Puerto aleatorio (tests)

# Contexto
server.servlet.context-path=/api

# Compresión
server.compression.enabled=true
server.compression.min-response-size=1024

# Threads de Tomcat
server.tomcat.threads.max=200
server.tomcat.threads.min-spare=10
server.tomcat.max-connections=8192

# Shutdown graceful — espera a que terminen requests en curso
server.shutdown=graceful
spring.lifecycle.timeout-per-shutdown-phase=30s

# SSL/TLS
server.ssl.enabled=true
server.ssl.key-store=classpath:keystore.p12
server.ssl.key-store-password=${SSL_PASSWORD}
server.ssl.key-store-type=PKCS12
```

---

## 8. Empaquetado y Ejecución

### Crear JAR ejecutable

```bash
# Con Maven
./mvnw clean package

# El JAR se crea en target/
# target/sistema-gestion-1.0.0.jar

# Con Gradle
./gradlew bootJar
```

### Ejecutar

```bash
# Ejecutar el JAR
java -jar target/sistema-gestion-1.0.0.jar

# Con perfil de producción
java -jar sistema-gestion-1.0.0.jar --spring.profiles.active=prod

# Con propiedades adicionales
java -jar sistema-gestion-1.0.0.jar \
    --server.port=9090 \
    --spring.datasource.url=jdbc:postgresql://db:5432/prod

# Con variables de entorno
export SPRING_PROFILES_ACTIVE=prod
export DB_URL=jdbc:postgresql://db:5432/prod
java -jar sistema-gestion-1.0.0.jar

# Con Maven (desarrollo)
./mvnw spring-boot:run

# Con Gradle (desarrollo)
./gradlew bootRun
```

### Dockerfile para producción

```dockerfile
# Build stage — compilar con Maven
FROM eclipse-temurin:21-jdk-alpine AS build
WORKDIR /app
COPY pom.xml mvnw ./
COPY .mvn .mvn
RUN ./mvnw dependency:resolve
COPY src src
RUN ./mvnw clean package -DskipTests

# Runtime stage — solo JRE, más ligero
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar

# Parámetros de JVM optimizados para contenedores
ENV JAVA_OPTS="-XX:+UseContainerSupport -XX:MaxRAMPercentage=75.0"

EXPOSE 8080
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
```

### Fat JAR — estructura interna

```mermaid
graph TB
    subgraph "Fat JAR (Spring Boot)"
        FAT["sistema-gestion-1.0.0.jar<br/>(50-100 MB)"]
        FAT --> BOOT["BOOT-INF/"]
        BOOT --> CLASSES["classes/<br/>(tu código compilado)"]
        BOOT --> LIBS["lib/<br/>(JARs de dependencias:<br/>Spring, Jackson, Tomcat...)"]
        FAT --> ORG["org/springframework/boot/loader/<br/>(classloader de Spring Boot)"]
        FAT --> META["META-INF/MANIFEST.MF<br/>Main-Class: JarLauncher<br/>Start-Class: tu.app.Application"]
    end
```

---

## 9. Errores Comunes en Entrevistas

| Error | Realidad |
|-------|---------|
| "Spring Boot es un framework diferente a Spring" | Spring Boot es una **capa sobre** Spring Framework que facilita la configuración |
| "Spring Boot genera código" | No genera código — configura beans automáticamente en runtime basándose en el classpath |
| "La auto-configuración no se puede desactivar" | Se puede excluir con `@SpringBootApplication(exclude = ...)` o en properties |
| "Spring Boot solo sirve para microservicios" | Sirve para cualquier aplicación: monolitos, microservicios, batch, CLI, desktop |
| "Los starters agregan funcionalidad mágica" | Solo agrupan dependencias con versiones compatibles. La auto-configuración hace el resto |
| "Spring Boot obliga a usar Tomcat" | Puedes cambiar a Jetty, Undertow o Netty fácilmente |
| "El JAR de Spring Boot es un JAR normal" | Es un **fat JAR** con estructura especial y classloader propio |
| "Spring Boot y Spring MVC son lo mismo" | Spring MVC es el módulo **web** de Spring Framework. Spring Boot puede usar MVC o WebFlux |
| "Spring Boot 3.x usa javax.*" | Spring Boot 3.x migró a **jakarta.*** (Jakarta EE 10) |

---

## 10. Ejercicios

### Ejercicio 1: Primera Aplicación

1. Crear un proyecto en [start.spring.io](https://start.spring.io/) con:
   - Java 21, Maven, Spring Boot 3.3.x
   - Starters: Web, Validation, Actuator
2. Crear un `SaludoController` con endpoint `GET /api/saludo?nombre=Juan`
3. Configurar el puerto a 9090 en `application.properties`
4. Verificar que `/actuator/health` responde

### Ejercicio 2: Controlador con Múltiples Endpoints

Crear un `CalculadoraController` con:
- `GET /api/calc/sumar/{a}/{b}` — retorna la suma
- `GET /api/calc/restar/{a}/{b}` — retorna la resta
- `GET /api/calc/multiplicar/{a}/{b}` — retorna el producto
- `GET /api/calc/dividir/{a}/{b}` — retorna el cociente (manejar división por cero)
- Usar `@PathVariable` y retornar JSON con operación, operandos y resultado

### Ejercicio 3: Explorar Auto-configuración

1. Ejecutar la aplicación con `--debug`
2. Identificar 5 auto-configuraciones que SÍ se aplicaron (Positive matches)
3. Identificar 5 que NO se aplicaron (Negative matches)
4. Excluir `DataSourceAutoConfiguration` y verificar el efecto

---

## 11. FAQ

**P: ¿Spring Boot reemplaza a Spring Framework?**
R: No. Spring Boot **usa** Spring Framework internamente. Es una capa de productividad encima del framework base.

**P: ¿Puedo usar Spring Framework sin Spring Boot?**
R: Sí, pero tendrás que configurar todo manualmente. No se recomienda para proyectos nuevos.

**P: ¿Spring Boot es más lento que Spring Framework puro?**
R: El arranque puede ser ligeramente más lento por la evaluación de auto-configuraciones, pero el rendimiento en runtime es idéntico.

**P: ¿Qué versión de Spring Framework usa mi Spring Boot?**
R: Spring Boot 3.3.x usa Spring Framework 6.1.x. La versión está gestionada por el parent POM.

**P: ¿Cuál es la versión mínima de Java para Spring Boot 3.x?**
R: Java 17 es el mínimo obligatorio. Se recomienda Java 21 (LTS).

---

## Checklist de Aprendizaje

- [ ] Entender la diferencia entre Spring Framework y Spring Boot
- [ ] Conocer los 4 pilares: auto-config, starters, actuator, devtools
- [ ] Saber qué hace `@SpringBootApplication` (3 anotaciones combinadas)
- [ ] Conocer al menos 8 starters y qué incluyen
- [ ] Usar Spring Initializr para crear proyectos
- [ ] Configurar el servidor embebido
- [ ] Empaquetar como JAR ejecutable
- [ ] Ejecutar con diferentes perfiles y propiedades
- [ ] Crear un Dockerfile multi-stage para producción

---

> **Anterior:** [README](./README.md) · **Siguiente:** [02 - Configuración](./02-configuracion.md)
