# 08 - TestContainers: Contenedores Docker para Testing

## Tabla de Contenidos

- [Introducción](#introducción)
- [Configuración de TestContainers](#configuración-de-testcontainers)
- [@Container y @Testcontainers](#container-y-testcontainers)
- [PostgreSQLContainer](#postgresqlcontainer)
- [Contenedores para Redis, Kafka y otros](#contenedores-para-redis-kafka-y-otros)
- [Singleton Pattern con TestContainers](#singleton-pattern-con-testcontainers)
- [Dynamic Properties](#dynamic-properties)
- [Tests de Integración con TestContainers](#tests-de-integración-con-testcontainers)
- [Docker Compose con TestContainers](#docker-compose-con-testcontainers)
- [Ejercicios](#ejercicios)
- [FAQ y Errores en Entrevistas](#faq-y-errores-en-entrevistas)

---

## Introducción

TestContainers es una librería Java que permite ejecutar contenedores Docker durante los tests. Esto resuelve el problema de testear con bases de datos reales: en lugar de usar H2 (que puede comportarse diferente a PostgreSQL o MySQL), TestContainers levanta un contenedor real de la base de datos.

```mermaid
graph TB
    subgraph "Sin TestContainers"
        APP1["Aplicación"] --> H2["H2 en memoria<br/>No es la BD de producción"]
    end

    subgraph "Con TestContainers"
        APP2["Aplicación"] --> TC["TestContainers"]
        TC --> DOCKER["Docker"]
        DOCKER --> PG["PostgreSQL Container<br/>BD real de producción"]
        DOCKER --> REDIS["Redis Container"]
        DOCKER --> KAFKA["Kafka Container"]
    end

    style H2 fill:#e74c3c,color:#fff
    style PG fill:#27ae60,color:#fff
    style REDIS fill:#27ae60,color:#fff
    style KAFKA fill:#27ae60,color:#fff
    style TC fill:#3498db,color:#fff
```

### ¿Por qué TestContainers?

| Problema con H2 | Solución con TestContainers |
|-----------------|---------------------------|
| No soporta funciones de PostgreSQL (jsonb, arrays) | PostgreSQL real |
| Diferencias en SQL nativo | Mismo motor de BD que producción |
| No refleja el comportamiento real de la BD | Comportamiento idéntico a producción |
| No permite testear Redis, Kafka, etc. | Contenedores para cualquier servicio |
| Resultados inconsistentes entre dev y CI/CD | Misma BD en todos los entornos |

---

## Configuración de TestContainers

### Maven

```xml
<!-- BOM de TestContainers para gestión de versiones -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.testcontainers</groupId>
            <artifactId>testcontainers-bom</artifactId>
            <version>1.19.7</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <!-- TestContainers core -->
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>testcontainers</artifactId>
        <scope>test</scope>
    </dependency>

    <!-- Integración con JUnit Jupiter -->
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>junit-jupiter</artifactId>
        <scope>test</scope>
    </dependency>

    <!-- Módulo específico para PostgreSQL -->
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>postgresql</artifactId>
        <scope>test</scope>
    </dependency>

    <!-- Driver de PostgreSQL -->
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <scope>test</scope>
    </dependency>

    <!-- Módulos opcionales para otros servicios -->
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>kafka</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

### Gradle

```groovy
// Gradle
testImplementation 'org.testcontainers:testcontainers'
testImplementation 'org.testcontainers:junit-jupiter'
testImplementation 'org.testcontainers:postgresql'
testImplementation 'org.postgresql:postgresql'
```

---

## @Container y @Testcontainers

```java
// @Testcontainers habilita la integración con JUnit 5
// Gestiona automáticamente el ciclo de vida de los contenedores
@Testcontainers
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ActiveProfiles("test")
class UsuarioTestContainersTest {

    // @Container marca un contenedor gestionado por TestContainers
    // static = compartido entre todos los tests de la clase (más rápido)
    // no static = nuevo contenedor por cada test (más aislado, más lento)
    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine")
        .withDatabaseName("testdb")              // Nombre de la BD
        .withUsername("test")                      // Usuario
        .withPassword("test")                      // Contraseña
        .withInitScript("schema.sql");             // Script de inicialización opcional

    // DynamicPropertySource inyecta las propiedades del contenedor
    // en el contexto de Spring (URL, usuario, password dinámicos)
    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
        registry.add("spring.datasource.driver-class-name", postgres::getDriverClassName);
    }

    @Autowired
    private TestRestTemplate restTemplate;

    @Autowired
    private UsuarioRepository usuarioRepository;

    @BeforeEach
    void setUp() {
        usuarioRepository.deleteAll();
    }

    @Test
    @DisplayName("Debe crear y recuperar usuario con PostgreSQL real")
    void debeCrearYRecuperarUsuarioConPostgresReal() {
        // Arrange
        UsuarioCreateDTO dto = new UsuarioCreateDTO();
        dto.setNombre("Ana García");
        dto.setEmail("ana@email.com");
        dto.setPassword("Password123!");

        // Act: crear usuario
        ResponseEntity<UsuarioResponseDTO> createResponse = restTemplate.postForEntity(
            "/api/usuarios", dto, UsuarioResponseDTO.class
        );

        // Assert
        assertEquals(HttpStatus.CREATED, createResponse.getStatusCode());
        Long id = createResponse.getBody().getId();

        // Verificar en la BD PostgreSQL real
        ResponseEntity<UsuarioResponseDTO> getResponse = restTemplate.getForEntity(
            "/api/usuarios/{id}", UsuarioResponseDTO.class, id
        );

        assertEquals(HttpStatus.OK, getResponse.getStatusCode());
        assertEquals("Ana García", getResponse.getBody().getNombre());
    }

    @Test
    @DisplayName("Debe respetar constraints de PostgreSQL")
    void debeRespetarConstraintsDePostgres() {
        // Crear primer usuario
        UsuarioCreateDTO dto1 = new UsuarioCreateDTO();
        dto1.setNombre("Pedro");
        dto1.setEmail("pedro@email.com");
        dto1.setPassword("Password123!");
        restTemplate.postForEntity("/api/usuarios", dto1, UsuarioResponseDTO.class);

        // Intentar crear con mismo email (constraint UNIQUE)
        UsuarioCreateDTO dto2 = new UsuarioCreateDTO();
        dto2.setNombre("Otro Pedro");
        dto2.setEmail("pedro@email.com");
        dto2.setPassword("Password123!");

        ResponseEntity<ErrorResponse> response = restTemplate.postForEntity(
            "/api/usuarios", dto2, ErrorResponse.class
        );

        assertEquals(HttpStatus.CONFLICT, response.getStatusCode());
    }

    @Test
    @DisplayName("El contenedor PostgreSQL está corriendo")
    void contenedorEstaCorriendo() {
        assertTrue(postgres.isRunning());
        assertNotNull(postgres.getJdbcUrl());
        System.out.println("PostgreSQL URL: " + postgres.getJdbcUrl());
        System.out.println("PostgreSQL Port: " + postgres.getMappedPort(5432));
    }
}
```

---

## PostgreSQLContainer

### Configuración Avanzada

```java
@Container
static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>(
        DockerImageName.parse("postgres:16-alpine"))
    // Configuración de la BD
    .withDatabaseName("mi_app_test")
    .withUsername("testuser")
    .withPassword("testpass")

    // Scripts de inicialización (se ejecutan en orden)
    .withInitScript("db/schema.sql")

    // Variables de entorno adicionales
    .withEnv("POSTGRES_INITDB_ARGS", "--encoding=UTF-8")

    // Comando personalizado
    .withCommand("postgres", "-c", "max_connections=200")

    // Esperar hasta que la BD esté lista
    .waitingFor(Wait.forLogMessage(".*database system is ready to accept connections.*", 2))

    // Reutilizar el contenedor entre ejecuciones (más rápido en desarrollo)
    .withReuse(true)

    // Configurar recursos
    .withCreateContainerCmdModifier(cmd ->
        cmd.getHostConfig()
            .withMemory(512 * 1024 * 1024L) // 512 MB
            .withCpuCount(1L)
    );
```

### Testear Funciones Específicas de PostgreSQL

```java
@Testcontainers
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class PostgresSpecificFeaturesTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine");

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }

    @Autowired
    private TestEntityManager entityManager;

    @Test
    @DisplayName("Debe soportar JSONB de PostgreSQL")
    void debeSoportarJsonb() {
        // Query nativa que usa JSONB (no funciona en H2)
        // Ejemplo: tabla con columna JSONB para metadatos
        entityManager.getEntityManager()
            .createNativeQuery("""
                CREATE TABLE IF NOT EXISTS configuracion (
                    id SERIAL PRIMARY KEY,
                    nombre VARCHAR(100),
                    metadata JSONB DEFAULT '{}'
                )
                """)
            .executeUpdate();

        entityManager.getEntityManager()
            .createNativeQuery("""
                INSERT INTO configuracion (nombre, metadata)
                VALUES ('app', '{"version": "1.0", "features": ["auth", "cache"]}'::jsonb)
                """)
            .executeUpdate();

        // Consulta JSONB
        Object resultado = entityManager.getEntityManager()
            .createNativeQuery("""
                SELECT metadata->>'version' FROM configuracion WHERE nombre = 'app'
                """)
            .getSingleResult();

        assertEquals("1.0", resultado.toString());
    }

    @Test
    @DisplayName("Debe soportar full-text search de PostgreSQL")
    void debeSoportarFullTextSearch() {
        // Full-text search nativo de PostgreSQL
        entityManager.getEntityManager()
            .createNativeQuery("""
                CREATE TABLE IF NOT EXISTS articulos (
                    id SERIAL PRIMARY KEY,
                    titulo VARCHAR(200),
                    contenido TEXT,
                    tsv tsvector
                )
                """)
            .executeUpdate();

        // Este tipo de query no funciona en H2
        // pero funciona perfectamente con TestContainers + PostgreSQL
    }
}
```

---

## Contenedores para Redis, Kafka y otros

### Redis

```java
@Testcontainers
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class RedisIntegrationTest {

    @Container
    static GenericContainer<?> redis = new GenericContainer<>(
            DockerImageName.parse("redis:7-alpine"))
        .withExposedPorts(6379)
        .waitingFor(Wait.forLogMessage(".*Ready to accept connections.*", 1));

    @DynamicPropertySource
    static void configureRedis(DynamicPropertyRegistry registry) {
        registry.add("spring.data.redis.host", redis::getHost);
        registry.add("spring.data.redis.port", () -> redis.getMappedPort(6379));
    }

    @Autowired
    private StringRedisTemplate redisTemplate;

    @Test
    @DisplayName("Debe guardar y recuperar valor en Redis real")
    void debeGuardarEnRedis() {
        // Act
        redisTemplate.opsForValue().set("test-key", "test-value");
        String valor = redisTemplate.opsForValue().get("test-key");

        // Assert
        assertEquals("test-value", valor);
    }

    @Test
    @DisplayName("Debe soportar TTL en Redis")
    void debeSoportarTTL() throws InterruptedException {
        redisTemplate.opsForValue().set("temp-key", "temp-value",
            Duration.ofSeconds(2));

        assertEquals("temp-value", redisTemplate.opsForValue().get("temp-key"));

        Thread.sleep(3000);

        assertNull(redisTemplate.opsForValue().get("temp-key"));
    }
}
```

### Kafka

```java
@Testcontainers
@SpringBootTest
class KafkaIntegrationTest {

    @Container
    static KafkaContainer kafka = new KafkaContainer(
            DockerImageName.parse("confluentinc/cp-kafka:7.6.0"))
        .withKraft(); // Usa KRaft en lugar de ZooKeeper

    @DynamicPropertySource
    static void configureKafka(DynamicPropertyRegistry registry) {
        registry.add("spring.kafka.bootstrap-servers", kafka::getBootstrapServers);
    }

    @Autowired
    private KafkaTemplate<String, String> kafkaTemplate;

    @Autowired
    private KafkaConsumerService consumerService;

    @Test
    @DisplayName("Debe enviar y recibir mensaje en Kafka real")
    void debeEnviarYRecibirMensaje() throws Exception {
        // Act
        kafkaTemplate.send("test-topic", "clave", "mensaje de prueba").get();

        // Assert: esperar a que el consumer procese el mensaje
        await().atMost(Duration.ofSeconds(10))
            .until(() -> consumerService.getUltimoMensaje() != null);

        assertEquals("mensaje de prueba", consumerService.getUltimoMensaje());
    }
}
```

---

## Singleton Pattern con TestContainers

Para evitar levantar un nuevo contenedor en cada clase de test, se usa el patrón Singleton.

```java
// Clase base abstracta que todos los tests de integración extienden
// El contenedor se levanta UNA SOLA VEZ para toda la suite de tests
public abstract class AbstractIntegrationTest {

    // Contenedor compartido entre TODAS las clases de test
    // Se inicia una vez y se reutiliza
    static final PostgreSQLContainer<?> POSTGRES;
    static final GenericContainer<?> REDIS;

    static {
        // Inicialización estática: se ejecuta una sola vez en toda la JVM
        POSTGRES = new PostgreSQLContainer<>("postgres:16-alpine")
            .withDatabaseName("testdb")
            .withUsername("test")
            .withPassword("test");

        REDIS = new GenericContainer<>(DockerImageName.parse("redis:7-alpine"))
            .withExposedPorts(6379);

        // Iniciar los contenedores
        POSTGRES.start();
        REDIS.start();
    }

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        // PostgreSQL
        registry.add("spring.datasource.url", POSTGRES::getJdbcUrl);
        registry.add("spring.datasource.username", POSTGRES::getUsername);
        registry.add("spring.datasource.password", POSTGRES::getPassword);

        // Redis
        registry.add("spring.data.redis.host", REDIS::getHost);
        registry.add("spring.data.redis.port", () -> REDIS.getMappedPort(6379));
    }
}

// Los tests extienden la clase base
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class UsuarioIT extends AbstractIntegrationTest {

    @Autowired
    private TestRestTemplate restTemplate;

    @Test
    void debeCrearUsuario() {
        // Los contenedores ya están corriendo
        // Este test reutiliza el mismo contenedor PostgreSQL
    }
}

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class ProductoIT extends AbstractIntegrationTest {

    @Autowired
    private TestRestTemplate restTemplate;

    @Test
    void debeCrearProducto() {
        // Reutiliza el MISMO contenedor PostgreSQL
    }
}
```

```mermaid
graph TB
    subgraph "Patrón Singleton"
        ABSTRACT["AbstractIntegrationTest<br/>(clase base)"]
        PG["PostgreSQL Container<br/>(static, compartido)"]
        REDIS["Redis Container<br/>(static, compartido)"]

        ABSTRACT --> PG
        ABSTRACT --> REDIS
    end

    subgraph "Tests que heredan"
        T1["UsuarioIT<br/>extends AbstractIntegrationTest"]
        T2["ProductoIT<br/>extends AbstractIntegrationTest"]
        T3["PedidoIT<br/>extends AbstractIntegrationTest"]
    end

    T1 --> ABSTRACT
    T2 --> ABSTRACT
    T3 --> ABSTRACT

    style ABSTRACT fill:#3498db,color:#fff
    style PG fill:#27ae60,color:#fff
    style REDIS fill:#27ae60,color:#fff
```

---

## Dynamic Properties

`@DynamicPropertySource` permite inyectar propiedades dinámicas en el contexto de Spring en tiempo de ejecución.

```java
@DynamicPropertySource
static void configureProperties(DynamicPropertyRegistry registry) {
    // Las propiedades se resuelven CADA VEZ que se acceden
    // Esto es necesario porque el puerto del contenedor es dinámico

    // Forma con method reference
    registry.add("spring.datasource.url", postgres::getJdbcUrl);

    // Forma con lambda
    registry.add("spring.datasource.url",
        () -> String.format("jdbc:postgresql://%s:%d/testdb",
            postgres.getHost(),
            postgres.getMappedPort(5432)));

    // Múltiples propiedades
    registry.add("spring.datasource.username", () -> "test");
    registry.add("spring.datasource.password", () -> "test");
    registry.add("spring.jpa.hibernate.ddl-auto", () -> "create-drop");

    // Propiedades personalizadas
    registry.add("app.external-service.url",
        () -> "http://" + externalService.getHost() + ":"
            + externalService.getMappedPort(8080));
}
```

---

## Docker Compose con TestContainers

```java
// Usar un docker-compose.yml existente en los tests
@Testcontainers
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class DockerComposeIntegrationTest {

    @Container
    static DockerComposeContainer<?> environment =
        new DockerComposeContainer<>(
            new File("src/test/resources/docker-compose-test.yml"))
            .withExposedService("postgres", 5432,
                Wait.forListeningPort())
            .withExposedService("redis", 6379,
                Wait.forListeningPort())
            .withLocalCompose(true);

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        String pgHost = environment.getServiceHost("postgres", 5432);
        Integer pgPort = environment.getServicePort("postgres", 5432);

        registry.add("spring.datasource.url",
            () -> String.format("jdbc:postgresql://%s:%d/testdb", pgHost, pgPort));
        registry.add("spring.datasource.username", () -> "test");
        registry.add("spring.datasource.password", () -> "test");

        String redisHost = environment.getServiceHost("redis", 6379);
        Integer redisPort = environment.getServicePort("redis", 6379);
        registry.add("spring.data.redis.host", () -> redisHost);
        registry.add("spring.data.redis.port", () -> redisPort);
    }

    @Test
    void debeConectarseALosServicios() {
        assertTrue(environment.getContainerByServiceName("postgres").isPresent());
        assertTrue(environment.getContainerByServiceName("redis").isPresent());
    }
}
```

```yaml
# src/test/resources/docker-compose-test.yml
version: '3.8'
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: testdb
      POSTGRES_USER: test
      POSTGRES_PASSWORD: test
    ports:
      - "5432"

  redis:
    image: redis:7-alpine
    ports:
      - "6379"
```

---

## Ejercicios

### Ejercicio 1: PostgreSQL Básico
Configura TestContainers con PostgreSQL y escribe un test de integración que cree, lea, actualice y elimine un recurso usando la BD real.

### Ejercicio 2: Funciones Nativas
Escribe tests que usen funciones específicas de PostgreSQL (JSONB, arrays, full-text search) que no funcionarían con H2.

### Ejercicio 3: Múltiples Contenedores
Configura TestContainers con PostgreSQL y Redis simultáneamente. Escribe un test que guarde datos en la BD y los cachee en Redis.

### Ejercicio 4: Singleton Pattern
Implementa el patrón Singleton para reutilizar contenedores entre múltiples clases de test. Mide la diferencia de tiempo con y sin el patrón.

### Ejercicio 5: Migración con Flyway
Configura TestContainers con PostgreSQL y Flyway. Verifica que las migraciones se ejecutan correctamente y que el esquema de la BD es el esperado.

---

## FAQ y Errores en Entrevistas

### Preguntas Frecuentes

**P: ¿Necesito Docker instalado para usar TestContainers?**
R: Sí, Docker debe estar corriendo en la máquina donde se ejecutan los tests. Esto incluye el servidor de CI/CD.

**P: ¿TestContainers es lento?**
R: El primer inicio del contenedor tarda unos segundos (5-15s). Después, con el patrón Singleton o `withReuse(true)`, los tests subsiguientes son rápidos porque reutilizan el contenedor.

**P: ¿Puedo usar TestContainers en CI/CD?**
R: Sí, la mayoría de servicios CI/CD soportan Docker. GitHub Actions, GitLab CI, Jenkins con Docker, etc. En algunos casos necesitas Docker-in-Docker (DinD).

**P: ¿Cuál es la diferencia entre @Container static y no static?**
R: `static` = el contenedor se comparte entre todos los tests de la clase (se crea una vez). Sin `static` = se crea un nuevo contenedor para cada test (más aislado pero mucho más lento).

**P: ¿TestContainers reemplaza a H2?**
R: Para tests de integración que necesitan comportamiento real de la BD, sí. Para tests rápidos de repository que no usan features nativas, H2 sigue siendo válido y más rápido.

### Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| No saber que TestContainers necesita Docker | Docker debe estar instalado y corriendo |
| No usar el patrón Singleton | Sin él, cada clase de test levanta nuevos contenedores |
| Olvidar `@DynamicPropertySource` | Sin ella, Spring no sabe cómo conectar al contenedor |
| Usar `@Container` sin `@Testcontainers` | La anotación `@Testcontainers` gestiona el ciclo de vida |
| No entender puertos dinámicos | Los puertos del contenedor son mapeados dinámicamente |
| Confundir con Docker Compose de producción | TestContainers es solo para testing, no reemplaza la config de producción |

### Checklist de TestContainers

- [ ] Docker está instalado y corriendo
- [ ] Las dependencias de TestContainers están en el pom.xml
- [ ] Se usa `@Testcontainers` y `@Container` correctamente
- [ ] `@DynamicPropertySource` inyecta las propiedades del contenedor
- [ ] Se implementa el patrón Singleton para reutilizar contenedores
- [ ] Los tests verifican que el contenedor está corriendo
- [ ] Se testean funciones específicas de la BD de producción
- [ ] Los tests pasan en CI/CD con Docker disponible
- [ ] El tiempo de ejecución es razonable gracias a la reutilización
- [ ] Se usan scripts de inicialización cuando es necesario

---

> **Siguiente:** [09 - Cobertura y Buenas Prácticas](./09-cobertura-buenas-practicas.md) - Aprende a medir y mejorar la calidad de tus tests.
