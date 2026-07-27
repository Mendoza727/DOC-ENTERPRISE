# 03 — Starters y Auto-configuración

> **Spring Boot 3.x · Java 21**
> Starters comunes, anotaciones @Conditional y auto-configuración personalizada.

---

## Tabla de Contenidos

1. [Starters en profundidad](#1-starters-en-profundidad)
2. [Anatomía de un starter](#2-anatomía-de-un-starter)
3. [Starters comunes con ejemplos](#3-starters-comunes-con-ejemplos)
4. [¿Cómo funciona la auto-configuración?](#4-cómo-funciona-la-auto-configuración)
5. [Anotaciones @Conditional](#5-anotaciones-conditional)
6. [Auto-configuración personalizada](#6-auto-configuración-personalizada)
7. [Crear tu propio starter](#7-crear-tu-propio-starter)
8. [Depurar la auto-configuración](#8-depurar-la-auto-configuración)
9. [Errores comunes en entrevistas](#9-errores-comunes-en-entrevistas)
10. [Ejercicios](#10-ejercicios)
11. [FAQ](#11-faq)

---

## 1. Starters en Profundidad

Un **starter** es un módulo Maven/Gradle que agrupa dependencias transitivas con versiones **compatibles entre sí**.

### ¿Qué problema resuelven?

```mermaid
graph LR
    subgraph "Sin Starters"
        A["Tú eliges cada dependencia"]
        A --> B["spring-webmvc 6.1.12"]
        A --> C["jackson-databind 2.17.2"]
        A --> D["tomcat-embed 10.1.28"]
        A --> E["hibernate-validator 8.0.1"]
        A --> F["¿Son compatibles entre sí? 🤞"]
    end

    subgraph "Con Starters"
        G["spring-boot-starter-web"]
        G --> H["Todo incluido y compatible ✓"]
    end

    style F fill:#F44336,color:#fff
    style H fill:#4CAF50,color:#fff
```

### Convención de nombres

| Tipo | Formato | Ejemplo |
|------|---------|---------|
| **Oficiales** | `spring-boot-starter-{nombre}` | `spring-boot-starter-web` |
| **Terceros** | `{nombre}-spring-boot-starter` | `mybatis-spring-boot-starter` |
| **Base** | `spring-boot-starter` | Incluye core, logging, yaml |

---

## 2. Anatomía de un Starter

Un starter típico contiene:

```mermaid
graph TB
    subgraph "spring-boot-starter-data-jpa"
        STARTER["Starter POM<br/>(sin código propio)"]
        STARTER --> DEP1["spring-boot-starter<br/>(core + logging)"]
        STARTER --> DEP2["spring-boot-starter-aop"]
        STARTER --> DEP3["spring-data-jpa"]
        STARTER --> DEP4["hibernate-core"]
        STARTER --> DEP5["spring-boot-starter-jdbc<br/>(HikariCP + spring-jdbc)"]
        STARTER --> DEP6["jakarta.persistence-api"]
    end

    subgraph "spring-boot-autoconfigure"
        AC["Auto-configuración asociada"]
        AC --> AC1["DataSourceAutoConfiguration"]
        AC --> AC2["HibernateJpaAutoConfiguration"]
        AC --> AC3["JpaRepositoriesAutoConfiguration"]
        AC --> AC4["TransactionAutoConfiguration"]
    end

    STARTER -.->|"activa"| AC

    style STARTER fill:#2196F3,color:#fff
    style AC fill:#4CAF50,color:#fff
```

---

## 3. Starters Comunes con Ejemplos

### spring-boot-starter-web

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

**Incluye:** Tomcat embebido, Spring MVC, Jackson, Hibernate Validator

```java
// Lo que puedes hacer inmediatamente después de agregar el starter:
@RestController
@RequestMapping("/api/v1/productos")
public class ProductoController {

    private final ProductoService productoService;

    public ProductoController(ProductoService productoService) {
        this.productoService = productoService;
    }

    // Jackson serializa automáticamente a JSON
    @GetMapping
    public List<ProductoResponse> listar() {
        return productoService.listarTodos();
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public ProductoResponse crear(@Valid @RequestBody ProductoRequest request) {
        return productoService.crear(request);
    }
}
```

### spring-boot-starter-data-jpa

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

**Incluye:** Hibernate, HikariCP, Spring Data JPA, spring-jdbc

```java
// Entidad JPA — Hibernate se configura automáticamente
@Entity
@Table(name = "productos")
public class Producto {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 200)
    private String nombre;

    @Column(precision = 10, scale = 2)
    private BigDecimal precio;

    // Getters, setters, constructors...
}

// Repositorio — Spring Data JPA genera la implementación automáticamente
public interface ProductoRepository extends JpaRepository<Producto, Long> {

    // Spring Data genera la query automáticamente por el nombre del método
    List<Producto> findByCategoria(String categoria);

    // Query personalizada
    @Query("SELECT p FROM Producto p WHERE p.precio BETWEEN :min AND :max ORDER BY p.precio")
    List<Producto> findByRangoPrecio(@Param("min") BigDecimal min, @Param("max") BigDecimal max);

    boolean existsByNombre(String nombre);
}
```

### spring-boot-starter-security

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

**Incluye:** Spring Security, filtros de autenticación, CSRF, CORS

```java
// Con solo agregar el starter, TODA la app queda protegida con Basic Auth
// Para personalizar:
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/public/**").permitAll()
                        .requestMatchers("/api/admin/**").hasRole("ADMIN")
                        .requestMatchers("/actuator/health").permitAll()
                        .anyRequest().authenticated()
                )
                .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
                .sessionManagement(session ->
                        session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .csrf(csrf -> csrf.disable())  // Deshabilitar CSRF para APIs REST
                .build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12);
    }
}
```

### spring-boot-starter-test

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

**Incluye:** JUnit 5, Mockito, AssertJ, Hamcrest, MockMvc, JSONPath

```java
@SpringBootTest
class ProductoServiceTest {

    @Autowired
    private ProductoService productoService;

    @MockitoBean
    private ProductoRepository productoRepository;

    @Test
    void debeCrearProductoExitosamente() {
        // Given
        var request = new ProductoRequest("Laptop", new BigDecimal("999.99"), "Tecnología");
        var productoGuardado = new Producto(1L, "Laptop", new BigDecimal("999.99"), "Tecnología");

        when(productoRepository.save(any(Producto.class))).thenReturn(productoGuardado);

        // When
        ProductoResponse response = productoService.crear(request);

        // Then
        assertThat(response.id()).isEqualTo(1L);
        assertThat(response.nombre()).isEqualTo("Laptop");
        assertThat(response.precio()).isEqualByComparingTo("999.99");

        verify(productoRepository).save(any(Producto.class));
    }
}
```

---

## 4. ¿Cómo Funciona la Auto-configuración?

La auto-configuración se basa en **clases de configuración condicional** registradas en un archivo especial.

```mermaid
sequenceDiagram
    participant App as Tu Aplicación
    participant Boot as Spring Boot
    participant File as AutoConfiguration.imports
    participant AC as AutoConfig Classes
    participant Cond as @Conditional

    App->>Boot: @EnableAutoConfiguration
    Boot->>File: Lee META-INF/spring/<br/>...AutoConfiguration.imports
    File-->>Boot: Lista de 150+ clases
    loop Para cada clase
        Boot->>Cond: ¿Se cumplen las condiciones?
        alt Condiciones cumplidas
            Cond-->>Boot: Sí → registrar beans
            Boot->>AC: Crear beans de auto-config
        else No cumplidas
            Cond-->>Boot: No → saltar
        end
    end
    Boot-->>App: Contexto listo
```

### Archivo de registro

```
# META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
# (Este archivo está dentro de spring-boot-autoconfigure.jar)

org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration
org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration
org.springframework.boot.autoconfigure.orm.jpa.HibernateJpaAutoConfiguration
org.springframework.boot.autoconfigure.security.servlet.SecurityAutoConfiguration
org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration
# ... 150+ auto-configuraciones más
```

---

## 5. Anotaciones @Conditional

Las anotaciones `@Conditional*` determinan si una auto-configuración se activa.

### Tabla de anotaciones

| Anotación | Se activa si... | Ejemplo |
|-----------|----------------|---------|
| `@ConditionalOnClass` | La clase existe en el classpath | `@ConditionalOnClass(DataSource.class)` |
| `@ConditionalOnMissingClass` | La clase NO existe | `@ConditionalOnMissingClass("com.oracle.Driver")` |
| `@ConditionalOnBean` | El bean ya existe en el contexto | `@ConditionalOnBean(DataSource.class)` |
| `@ConditionalOnMissingBean` | El bean NO existe | `@ConditionalOnMissingBean(ObjectMapper.class)` |
| `@ConditionalOnProperty` | La propiedad tiene cierto valor | `@ConditionalOnProperty(name = "app.cache", havingValue = "true")` |
| `@ConditionalOnResource` | El recurso existe en el classpath | `@ConditionalOnResource(resources = "classpath:schema.sql")` |
| `@ConditionalOnWebApplication` | Es una app web | `@ConditionalOnWebApplication(type = Type.SERVLET)` |
| `@ConditionalOnNotWebApplication` | NO es una app web | — |
| `@ConditionalOnExpression` | La expresión SpEL es true | `@ConditionalOnExpression("${app.feature.enabled:false}")` |
| `@ConditionalOnJava` | La versión de Java coincide | `@ConditionalOnJava(JavaVersion.TWENTY_ONE)` |

### Ejemplo: cómo Spring Boot configura Jackson

```java
// Simplificación de JacksonAutoConfiguration interna de Spring Boot
@AutoConfiguration
@ConditionalOnClass(ObjectMapper.class)  // Solo si Jackson está en el classpath
public class JacksonAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean  // Solo si TÚ no definiste tu propio ObjectMapper
    public ObjectMapper objectMapper(Jackson2ObjectMapperBuilder builder) {
        return builder.createXmlMapper(false).build();
    }

    @Bean
    @ConditionalOnMissingBean
    public Jackson2ObjectMapperBuilder jacksonObjectMapperBuilder(
            List<Jackson2ObjectMapperBuilderCustomizer> customizers) {

        Jackson2ObjectMapperBuilder builder = new Jackson2ObjectMapperBuilder();
        customizers.forEach(c -> c.customize(builder));
        return builder;
    }
}
```

### Cómo sobreescribir la auto-configuración

```java
// Si TÚ defines un ObjectMapper, Spring Boot NO crea el suyo
// (gracias a @ConditionalOnMissingBean)
@Configuration
public class JacksonConfig {

    @Bean
    public ObjectMapper objectMapper() {
        // Tu configuración personalizada tiene prioridad
        return JsonMapper.builder()
                .addModule(new JavaTimeModule())
                .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS)
                .enable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES)
                .serializationInclusion(JsonInclude.Include.NON_NULL)
                .build();
    }
}
```

---

## 6. Auto-configuración Personalizada

Puedes crear tus propias auto-configuraciones para proyectos multi-módulo o librerías internas.

```java
/**
 * Auto-configuración para el módulo de auditoría de la empresa.
 * Se activa automáticamente cuando la clase AuditoriaService está en el classpath.
 */
@AutoConfiguration
@ConditionalOnClass(AuditoriaService.class)
@ConditionalOnProperty(
        prefix = "empresa.auditoria",
        name = "enabled",
        havingValue = "true",
        matchIfMissing = true  // Habilitado por defecto
)
@EnableConfigurationProperties(AuditoriaProperties.class)
public class AuditoriaAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public AuditoriaService auditoriaService(
            AuditoriaRepository repository,
            AuditoriaProperties properties) {
        return new AuditoriaService(repository, properties);
    }

    @Bean
    @ConditionalOnMissingBean
    @ConditionalOnBean(DataSource.class)
    public AuditoriaRepository auditoriaRepository(JdbcTemplate jdbcTemplate) {
        return new JdbcAuditoriaRepository(jdbcTemplate);
    }

    @Bean
    @ConditionalOnMissingBean(AuditoriaRepository.class)
    public AuditoriaRepository inMemoryAuditoriaRepository() {
        // Fallback si no hay base de datos
        return new InMemoryAuditoriaRepository();
    }
}

@ConfigurationProperties(prefix = "empresa.auditoria")
public record AuditoriaProperties(
        boolean enabled,
        @NotBlank String aplicacion,
        int retentionDays
) {
    public AuditoriaProperties {
        if (retentionDays == 0) retentionDays = 90;
    }
}
```

### Registrar la auto-configuración

```
# src/main/resources/META-INF/spring/
# org.springframework.boot.autoconfigure.AutoConfiguration.imports

com.empresa.auditoria.AuditoriaAutoConfiguration
```

---

## 7. Crear Tu Propio Starter

### Estructura del proyecto

```
empresa-auditoria-spring-boot-starter/
├── src/main/java/com/empresa/auditoria/
│   ├── AuditoriaAutoConfiguration.java
│   ├── AuditoriaProperties.java
│   ├── AuditoriaService.java
│   ├── AuditoriaRepository.java
│   └── AuditoriaInterceptor.java
├── src/main/resources/
│   └── META-INF/spring/
│       └── org.springframework.boot.autoconfigure.AutoConfiguration.imports
├── pom.xml
└── README.md
```

### pom.xml del starter

```xml
<project>
    <groupId>com.empresa</groupId>
    <artifactId>empresa-auditoria-spring-boot-starter</artifactId>
    <version>1.0.0</version>

    <dependencies>
        <!-- Dependencia de Spring Boot auto-configure -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-autoconfigure</artifactId>
        </dependency>

        <!-- Genera metadata para autocompletado en IDE -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-configuration-processor</artifactId>
            <optional>true</optional>
        </dependency>

        <!-- Dependencias propias del starter -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-jdbc</artifactId>
            <optional>true</optional>
        </dependency>
    </dependencies>
</project>
```

### Uso por los consumidores

```xml
<!-- En el pom.xml de la aplicación que consume el starter -->
<dependency>
    <groupId>com.empresa</groupId>
    <artifactId>empresa-auditoria-spring-boot-starter</artifactId>
    <version>1.0.0</version>
</dependency>
```

```yaml
# application.yml — configurar el starter
empresa:
  auditoria:
    enabled: true
    aplicacion: sistema-gestion
    retention-days: 180
```

---

## 8. Depurar la Auto-configuración

### Informe de condiciones

```bash
# Opción 1: propiedad debug
java -jar app.jar --debug

# Opción 2: en properties
debug=true

# Opción 3: Actuator
# GET /actuator/conditions
```

### Ejemplo de salida

```
============================
CONDITIONS EVALUATION REPORT
============================

Positive matches: (auto-configuraciones que SÍ se aplicaron)
-----------------
   DataSourceAutoConfiguration matched:
      - @ConditionalOnClass found required classes 'javax.sql.DataSource', 'org.springframework.jdbc.datasource.embedded.EmbeddedDatabaseType'
      - @ConditionalOnMissingBean (types: io.r2dbc.spi.ConnectionFactory; SearchStrategy: all) did not find any beans

   JacksonAutoConfiguration matched:
      - @ConditionalOnClass found required class 'com.fasterxml.jackson.databind.ObjectMapper'

Negative matches: (auto-configuraciones que NO se aplicaron)
-----------------
   RabbitAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.rabbitmq.client.Channel'

   RedisAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.data.redis.core.RedisOperations'
```

### Endpoint de Actuator

```bash
# Ver todas las condiciones evaluadas
curl http://localhost:8080/actuator/conditions | jq .

# Requiere en application.yml:
management:
  endpoints:
    web:
      exposure:
        include: conditions
```

---

## 9. Errores Comunes en Entrevistas

| Error | Realidad |
|-------|---------|
| "Los starters contienen código" | Los starters son solo **POMs** que agrupan dependencias. El código está en `spring-boot-autoconfigure` |
| "La auto-configuración no se puede desactivar" | Se puede excluir con `exclude` en `@SpringBootApplication` o en properties |
| "@ConditionalOnMissingBean es evaluado al arrancar" | Sí — se evalúa durante la creación del contexto y el resultado se cachea |
| "Si defino mi bean, la auto-config falla" | No falla — `@ConditionalOnMissingBean` detecta tu bean y se desactiva silenciosamente |
| "Los starters de terceros siguen el mismo patrón" | Deberían usar el formato `{nombre}-spring-boot-starter`, pero no todos lo cumplen |
| "Auto-configuración = no hay control" | Tienes control total: puedes excluir, sobreescribir o personalizar cualquier auto-configuración |

---

## 10. Ejercicios

### Ejercicio 1: Explorar Starters

Crear un proyecto con `starter-web` y `starter-data-jpa`. Ejecutar con `--debug` y listar:
- 5 auto-configuraciones que se activaron
- 5 que no se activaron y por qué
- Agregar `starter-security` y observar los cambios

### Ejercicio 2: Sobreescribir Auto-configuración

1. Crear un proyecto con `starter-web`
2. Verificar que Jackson serializa fechas como timestamps por defecto
3. Crear tu propio `ObjectMapper` `@Bean` que use ISO 8601
4. Verificar que la auto-configuración se desactivó

### Ejercicio 3: Crear un Mini-Starter

Crear un starter `empresa-logging-spring-boot-starter` que:
- Configure un filtro HTTP que loguee cada request (método, URL, tiempo)
- Se active con `@ConditionalOnWebApplication`
- Se pueda desactivar con `empresa.logging.enabled=false`
- Use `@ConfigurationProperties` para el nivel de log

---

## 11. FAQ

**P: ¿Los starters agregan dependencias que no uso?**
R: Posiblemente. Los starters son opinados e incluyen lo que la mayoría necesita. Si quieres minimizar dependencias, usa las dependencias individuales.

**P: ¿Puedo usar dos starters que incluyan la misma dependencia?**
R: Sí. Maven/Gradle resuelve conflictos de versiones automáticamente (generalmente usa la más reciente compatible).

**P: ¿Cómo sé qué versión de Hibernate incluye mi starter-data-jpa?**
R: Ejecuta `mvn dependency:tree` o revisa el BOM de Spring Boot para tu versión.

**P: ¿Puedo crear un starter sin auto-configuración?**
R: Sí — sería un starter que solo agrupa dependencias. Pero la auto-configuración es lo que hace a los starters verdaderamente útiles.

---

## Checklist de Aprendizaje

- [ ] Entender qué son los starters y qué problema resuelven
- [ ] Conocer los starters principales y qué incluyen
- [ ] Entender cómo funciona la auto-configuración internamente
- [ ] Conocer las anotaciones `@Conditional*` principales
- [ ] Saber cómo sobreescribir una auto-configuración
- [ ] Depurar la auto-configuración con `--debug`
- [ ] Crear una auto-configuración personalizada
- [ ] Conocer la estructura de un starter personalizado

---

> **Anterior:** [02 - Configuración](./02-configuracion.md) · **Siguiente:** [04 - Logging](./04-logging.md)
