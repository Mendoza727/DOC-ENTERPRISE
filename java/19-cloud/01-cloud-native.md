# Cloud Native y 12 Factor App

## Tabla de Contenidos

- [Que es Cloud Native](#que-es-cloud-native)
- [Los 12 Factores](#los-12-factores)
- [Contenedores y Docker](#contenedores-y-docker)
- [Kubernetes para Java](#kubernetes-para-java)
- [GraalVM y Native Images](#graalvm-y-native-images)
- [Ejercicios Practicos](#ejercicios-practicos)
- [FAQ](#faq)

---

## Que es Cloud Native

Cloud Native es un enfoque para construir y ejecutar aplicaciones que aprovechan al maximo las ventajas del modelo de computacion en la nube. La Cloud Native Computing Foundation (CNCF) define las tecnologias cloud-native como aquellas que permiten a las organizaciones construir y ejecutar aplicaciones escalables en entornos modernos y dinamicos.

### Pilares de Cloud Native

```mermaid
graph TD
    CN[Cloud Native] --> MS[Microservicios]
    CN --> CT[Contenedores]
    CN --> CI[CI/CD]
    CN --> DO[DevOps]
    CN --> IaC[Infrastructure as Code]

    MS --> |Descomposicion| SV[Servicios independientes]
    CT --> |Empaquetado| DK[Docker / OCI]
    CI --> |Automatizacion| PP[Pipelines]
    DO --> |Cultura| CO[Colaboracion Dev+Ops]
    IaC --> |Declarativo| TF[Terraform / Pulumi]
```

### Caracteristicas Clave

| Caracteristica | Descripcion | Herramientas Java |
|----------------|-------------|-------------------|
| **Escalabilidad horizontal** | Agregar mas instancias en vez de mas recursos | Spring Boot + K8s HPA |
| **Resiliencia** | Tolerancia a fallos, auto-recuperacion | Resilience4j, Health checks |
| **Observabilidad** | Logs, metricas, trazas distribuidas | Micrometer, OpenTelemetry |
| **Automatizacion** | CI/CD, IaC, GitOps | GitHub Actions, ArgoCD |
| **Desacoplamiento** | Servicios independientes y comunicacion asincrona | Kafka, RabbitMQ |

---

## Los 12 Factores

La metodologia Twelve-Factor App fue creada por ingenieros de Heroku para construir aplicaciones SaaS modernas. Es la base del desarrollo cloud-native.

### Factor 1: Codebase (Codigo Base)

> Un codigo base con control de versiones, muchos despliegues.

```
# Estructura recomendada
mi-servicio/
├── .git/
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── resources/
│   └── test/
├── Dockerfile
├── pom.xml
└── README.md
```

**Regla:** Un repositorio por servicio. Multiples entornos (dev, staging, prod) se despliegan desde el mismo codigo base.

```java
// Ejemplo: Configuracion que cambia por entorno, NO por codigo
@Configuration
public class AppConfig {

    // MAL: hardcoded para un entorno
    // private static final String DB_URL = "jdbc:postgresql://localhost:5432/mydb";

    // BIEN: se inyecta desde configuracion externa
    @Value("${spring.datasource.url}")
    private String dbUrl;
}
```

### Factor 2: Dependencies (Dependencias)

> Declarar y aislar dependencias explicitamente.

```xml
<!-- pom.xml: Todas las dependencias declaradas explicitamente -->
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

**Nunca** depender de herramientas del sistema operativo que deban estar preinstaladas. Usar wrappers:

```bash
# Maven Wrapper: asegura la misma version de Maven en todos los entornos
./mvnw clean package

# Gradle Wrapper
./gradlew build
```

### Factor 3: Config (Configuracion)

> Almacenar la configuracion en el entorno.

```yaml
# application.yml - valores por defecto
server:
  port: ${SERVER_PORT:8080}

spring:
  datasource:
    url: ${DATABASE_URL:jdbc:postgresql://localhost:5432/mydb}
    username: ${DATABASE_USERNAME:admin}
    password: ${DATABASE_PASSWORD:secret}

  jpa:
    hibernate:
      ddl-auto: ${JPA_DDL_AUTO:validate}

# Configuracion personalizada
app:
  jwt:
    secret: ${JWT_SECRET}
    expiration: ${JWT_EXPIRATION:3600}
  email:
    from: ${EMAIL_FROM:no-reply@example.com}
```

```java
// Inyeccion de configuracion con record (Java 21)
@ConfigurationProperties(prefix = "app.jwt")
public record JwtProperties(
    String secret,
    long expiration
) {}

// Uso en un servicio
@Service
public class JwtService {

    private final JwtProperties jwtProperties;

    public JwtService(JwtProperties jwtProperties) {
        this.jwtProperties = jwtProperties;
    }

    public String generarToken(String username) {
        return Jwts.builder()
            .subject(username)
            .issuedAt(new Date())
            .expiration(new Date(System.currentTimeMillis() + jwtProperties.expiration() * 1000))
            .signWith(Keys.hmacShaKeyFor(jwtProperties.secret().getBytes()))
            .compact();
    }
}
```

### Factor 4: Backing Services (Servicios de Respaldo)

> Tratar los servicios de respaldo como recursos conectables.

```mermaid
graph LR
    APP[Aplicacion] --> DB[(PostgreSQL)]
    APP --> CACHE[(Redis)]
    APP --> MQ[RabbitMQ]
    APP --> SMTP[Servidor SMTP]
    APP --> S3[AWS S3]

    style APP fill:#4CAF50,color:white
    style DB fill:#336791,color:white
    style CACHE fill:#DC382D,color:white
    style MQ fill:#FF6600,color:white
```

```java
// Un backing service se puede cambiar sin modificar el codigo
// Solo cambiando la configuracion (variables de entorno)

// Ejemplo: Cambiar de PostgreSQL a MySQL
// Solo se cambia en application.yml:
// spring.datasource.url=jdbc:mysql://...
// Y se agrega la dependencia del driver MySQL

// Ejemplo: Servicio de almacenamiento abstrayendo el proveedor
public interface StorageService {
    String upload(byte[] data, String filename);
    byte[] download(String key);
    void delete(String key);
}

// Implementacion para S3
@Service
@Profile("aws")
public class S3StorageService implements StorageService {
    private final S3Client s3Client;
    private final String bucketName;

    public S3StorageService(S3Client s3Client,
                            @Value("${app.storage.bucket}") String bucketName) {
        this.s3Client = s3Client;
        this.bucketName = bucketName;
    }

    @Override
    public String upload(byte[] data, String filename) {
        s3Client.putObject(
            PutObjectRequest.builder()
                .bucket(bucketName)
                .key(filename)
                .build(),
            RequestBody.fromBytes(data)
        );
        return filename;
    }

    @Override
    public byte[] download(String key) {
        return s3Client.getObject(
            GetObjectRequest.builder()
                .bucket(bucketName)
                .key(key)
                .build()
        ).readAllBytes();
    }

    @Override
    public void delete(String key) {
        s3Client.deleteObject(
            DeleteObjectRequest.builder()
                .bucket(bucketName)
                .key(key)
                .build()
        );
    }
}

// Implementacion local para desarrollo
@Service
@Profile("local")
public class LocalStorageService implements StorageService {
    private final Path storagePath;

    public LocalStorageService(@Value("${app.storage.local-path:/tmp/storage}") String path) {
        this.storagePath = Path.of(path);
    }

    @Override
    public String upload(byte[] data, String filename) {
        try {
            Files.createDirectories(storagePath);
            Files.write(storagePath.resolve(filename), data);
            return filename;
        } catch (IOException e) {
            throw new StorageException("Error al guardar archivo", e);
        }
    }

    // ... otros metodos
}
```

### Factor 5: Build, Release, Run

> Separar estrictamente las etapas de build, release y run.

```mermaid
graph LR
    CODE[Codigo] -->|Build| JAR[Artefacto JAR]
    JAR -->|Release| IMG[Imagen Docker + Config]
    IMG -->|Run| CONT[Contenedor en ejecucion]

    style CODE fill:#2196F3,color:white
    style JAR fill:#FF9800,color:white
    style IMG fill:#4CAF50,color:white
    style CONT fill:#9C27B0,color:white
```

```dockerfile
# Dockerfile multi-stage: separa build de run
# === ETAPA BUILD ===
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app
COPY pom.xml .
COPY mvnw .
COPY .mvn .mvn
# Descargar dependencias primero (cache de Docker)
RUN ./mvnw dependency:go-offline -B
COPY src src
RUN ./mvnw package -DskipTests -B

# === ETAPA RUN ===
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app

# Usuario no-root por seguridad
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

COPY --from=builder /app/target/*.jar app.jar

# Health check integrado
HEALTHCHECK --interval=30s --timeout=3s \
  CMD wget -qO- http://localhost:8080/actuator/health || exit 1

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Factor 6: Processes (Procesos)

> Ejecutar la aplicacion como uno o mas procesos sin estado.

```java
// MAL: Estado en memoria del proceso
@RestController
public class SessionController {
    // Esto se pierde si el proceso se reinicia o si hay multiples instancias
    private final Map<String, Object> sessionData = new ConcurrentHashMap<>();
}

// BIEN: Estado externalizado en Redis
@RestController
public class SessionController {

    private final RedisTemplate<String, Object> redisTemplate;

    public SessionController(RedisTemplate<String, Object> redisTemplate) {
        this.redisTemplate = redisTemplate;
    }

    @PostMapping("/session/{key}")
    public void guardarEnSesion(@PathVariable String key,
                                 @RequestBody Object value,
                                 @RequestHeader("X-Session-Id") String sessionId) {
        // El estado se almacena en Redis, accesible por todas las instancias
        redisTemplate.opsForHash().put("session:" + sessionId, key, value);
    }
}
```

### Factor 7: Port Binding (Vinculacion de Puertos)

> Exportar servicios mediante vinculacion de puertos.

Spring Boot ya cumple este factor de forma nativa: embebe un servidor web (Tomcat/Netty) y expone el servicio en un puerto.

```yaml
# application.yml
server:
  port: ${PORT:8080}  # Kubernetes o PaaS asignan el puerto via variable de entorno
```

### Factor 8: Concurrency (Concurrencia)

> Escalar horizontalmente mediante el modelo de procesos.

```yaml
# docker-compose.yml: escalar horizontalmente
services:
  api:
    image: mi-servicio:latest
    deploy:
      replicas: 3  # 3 instancias del mismo proceso
    environment:
      - DATABASE_URL=jdbc:postgresql://db:5432/mydb
    ports:
      - "8080-8082:8080"

  worker:
    image: mi-worker:latest
    deploy:
      replicas: 2  # 2 workers para tareas en background
    environment:
      - KAFKA_BROKERS=kafka:9092
```

```yaml
# Kubernetes HPA: auto-escalado
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: mi-servicio-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: mi-servicio
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

### Factor 9: Disposability (Desechabilidad)

> Maximizar la robustez con arranque rapido y apagado elegante.

```java
// Graceful shutdown en Spring Boot 3.x
// application.yml
// server:
//   shutdown: graceful
// spring:
//   lifecycle:
//     timeout-per-shutdown-phase: 30s

@Component
public class GracefulShutdownHandler implements DisposableBean {

    private final ExecutorService executor;

    public GracefulShutdownHandler(ExecutorService executor) {
        this.executor = executor;
    }

    @Override
    public void destroy() throws Exception {
        // Apagado elegante: dejar de aceptar trabajo y terminar el pendiente
        System.out.println("Iniciando apagado elegante...");
        executor.shutdown();
        if (!executor.awaitTermination(25, TimeUnit.SECONDS)) {
            System.out.println("Forzando apagado de tareas pendientes");
            executor.shutdownNow();
        }
        System.out.println("Apagado completado");
    }
}

// Usar Virtual Threads de Java 21 para arranque mas rapido
@Configuration
public class VirtualThreadConfig {

    @Bean
    public TomcatProtocolHandlerCustomizer<?> virtualThreadCustomizer() {
        return protocolHandler -> {
            protocolHandler.setExecutor(Executors.newVirtualThreadPerTaskExecutor());
        };
    }
}
```

### Factor 10: Dev/Prod Parity (Paridad Dev/Prod)

> Mantener los entornos de desarrollo, staging y produccion lo mas similares posible.

```yaml
# docker-compose.yml para desarrollo local (mismos servicios que produccion)
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: mydb
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
    ports:
      - "5432:5432"

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  kafka:
    image: confluentinc/cp-kafka:7.5.0
    depends_on:
      - zookeeper
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
    ports:
      - "9092:9092"

  zookeeper:
    image: confluentinc/cp-zookeeper:7.5.0
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
```

```java
// Testcontainers: usar los mismos servicios en tests
@SpringBootTest
@Testcontainers
class IntegrationTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine");

    @Container
    static GenericContainer<?> redis = new GenericContainer<>("redis:7-alpine")
        .withExposedPorts(6379);

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
        registry.add("spring.data.redis.host", redis::getHost);
        registry.add("spring.data.redis.port", () -> redis.getMappedPort(6379));
    }
}
```

### Factor 11: Logs

> Tratar los logs como flujos de eventos.

```java
// La aplicacion NO debe gestionar archivos de log
// Solo escribe a stdout/stderr; la plataforma los recoge

@RestController
@Slf4j  // Lombok: crea logger automaticamente
public class ProductoController {

    @GetMapping("/productos/{id}")
    public ResponseEntity<Producto> obtenerProducto(@PathVariable Long id) {
        log.info("Buscando producto con id={}", id);

        return productoService.buscarPorId(id)
            .map(producto -> {
                log.debug("Producto encontrado: {}", producto.getNombre());
                return ResponseEntity.ok(producto);
            })
            .orElseGet(() -> {
                log.warn("Producto no encontrado: id={}", id);
                return ResponseEntity.notFound().build();
            });
    }
}
```

```yaml
# application.yml: formato JSON para logs (facilita el parsing en ELK/Loki)
logging:
  pattern:
    console: '{"timestamp":"%d{ISO8601}","level":"%level","logger":"%logger","message":"%msg","thread":"%thread"}%n'
  level:
    root: INFO
    com.miapp: DEBUG
```

### Factor 12: Admin Processes (Procesos de Administracion)

> Ejecutar tareas de administracion como procesos puntuales.

```java
// Migraciones de base de datos con Flyway (se ejecutan al arrancar)
// src/main/resources/db/migration/V1__crear_tablas.sql

// Tareas administrativas como CommandLineRunner
@Component
@Profile("seed")  // Solo se activa con el perfil "seed"
public class DataSeeder implements CommandLineRunner {

    private final UserRepository userRepository;

    public DataSeeder(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    @Override
    public void run(String... args) {
        if (userRepository.count() == 0) {
            var admin = User.builder()
                .username("admin")
                .email("admin@example.com")
                .role(Role.ADMIN)
                .build();
            userRepository.save(admin);
            System.out.println("Usuario admin creado");
        }
    }
}
```

```bash
# Ejecutar tarea administrativa como proceso puntual
docker run --rm \
  -e DATABASE_URL=jdbc:postgresql://db:5432/mydb \
  -e SPRING_PROFILES_ACTIVE=seed \
  mi-servicio:latest
```

---

## Contenedores y Docker

### Dockerfile Optimizado para Java 21

```dockerfile
# === BUILD ===
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app

# Copiar archivos de dependencias primero (aprovecha cache de Docker)
COPY pom.xml mvnw ./
COPY .mvn .mvn
RUN ./mvnw dependency:go-offline -B

# Copiar codigo fuente y compilar
COPY src src
RUN ./mvnw package -DskipTests -B

# Extraer capas del JAR (Spring Boot Layered JARs)
RUN java -Djarmode=layertools -jar target/*.jar extract --destination /extracted

# === RUN ===
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app

# Seguridad: usuario no-root
RUN addgroup -S spring && adduser -S spring -G spring
USER spring

# Copiar capas en orden de menor a mayor cambio (optimiza cache)
COPY --from=builder /extracted/dependencies/ ./
COPY --from=builder /extracted/spring-boot-loader/ ./
COPY --from=builder /extracted/snapshot-dependencies/ ./
COPY --from=builder /extracted/application/ ./

EXPOSE 8080

ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]
```

### Docker Compose para Desarrollo

```yaml
# docker-compose.yml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: dev
      DATABASE_URL: jdbc:postgresql://postgres:5432/mydb
      DATABASE_USERNAME: admin
      DATABASE_PASSWORD: secret
      REDIS_HOST: redis
      REDIS_PORT: 6379
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_started

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: mydb
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U admin -d mydb"]
      interval: 5s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  pgdata:
```

---

## Kubernetes para Java

### Deployment Completo

```yaml
# k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mi-servicio
  labels:
    app: mi-servicio
spec:
  replicas: 3
  selector:
    matchLabels:
      app: mi-servicio
  template:
    metadata:
      labels:
        app: mi-servicio
    spec:
      containers:
        - name: mi-servicio
          image: mi-registro/mi-servicio:1.0.0
          ports:
            - containerPort: 8080
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: "prod"
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: url
            - name: DATABASE_USERNAME
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: username
            - name: DATABASE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: password
          resources:
            requests:
              cpu: "250m"
              memory: "512Mi"
            limits:
              cpu: "1000m"
              memory: "1Gi"
          # Verificacion de que la app esta lista
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 10
          # Verificacion de que la app esta viva
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 15
          # Verificacion durante el arranque
          startupProbe:
            httpGet:
              path: /actuator/health
              port: 8080
            failureThreshold: 30
            periodSeconds: 2
---
apiVersion: v1
kind: Service
metadata:
  name: mi-servicio
spec:
  selector:
    app: mi-servicio
  ports:
    - port: 80
      targetPort: 8080
  type: ClusterIP
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: mi-servicio-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: mi-servicio
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
```

### Configuracion de Spring Boot para Kubernetes

```yaml
# application-prod.yml
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s

server:
  shutdown: graceful

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      probes:
        enabled: true  # Habilita /actuator/health/liveness y /readiness
      show-details: never
  health:
    livenessstate:
      enabled: true
    readinessstate:
      enabled: true
```

---

## GraalVM y Native Images

Las imagenes nativas de GraalVM permiten arranques en milisegundos y bajo consumo de memoria, ideales para serverless y funciones en la nube.

### Compilacion Nativa con Spring Boot 3.x

```xml
<!-- pom.xml -->
<plugin>
    <groupId>org.graalvm.buildtools</groupId>
    <artifactId>native-maven-plugin</artifactId>
</plugin>
```

```bash
# Compilar imagen nativa
./mvnw -Pnative native:compile

# Compilar imagen nativa dentro de Docker (sin necesidad de GraalVM local)
./mvnw -Pnative spring-boot:build-image
```

### Comparativa JVM vs Native

| Aspecto | JVM (JIT) | GraalVM Native |
|---------|-----------|----------------|
| **Tiempo de arranque** | 2-10 segundos | 50-200 ms |
| **Uso de memoria** | 200-500 MB | 50-100 MB |
| **Rendimiento pico** | Excelente (JIT optimiza) | Bueno |
| **Tiempo de build** | Rapido | Lento (minutos) |
| **Reflection** | Sin restricciones | Requiere configuracion |
| **Caso de uso ideal** | Servicios long-running | Serverless, CLI |

---

## Ejercicios Practicos

### Ejercicio 1: Dockerizar una Aplicacion Spring Boot
1. Crear un `Dockerfile` multi-stage para una aplicacion Spring Boot 3.x.
2. Usar Spring Boot Layered JARs para optimizar el cache.
3. Crear un `docker-compose.yml` con PostgreSQL y Redis.
4. Verificar que la aplicacion arranca y responde en `http://localhost:8080/actuator/health`.

### Ejercicio 2: Aplicar los 12 Factores
1. Tomar una aplicacion existente y evaluar que factores cumple.
2. Externalizar toda la configuracion a variables de entorno.
3. Agregar health checks y graceful shutdown.
4. Configurar logs en formato JSON.

### Ejercicio 3: Despliegue en Kubernetes
1. Crear manifiestos de Kubernetes (Deployment, Service, HPA).
2. Configurar readiness, liveness y startup probes.
3. Desplegar en un cluster local con `minikube` o `kind`.
4. Verificar el auto-escalado generando carga con `hey` o `k6`.

---

## FAQ

### Cuando usar JVM vs GraalVM Native?
- **JVM**: Para servicios que corren permanentemente y necesitan maximo rendimiento sostenido. El JIT compiler optimiza el codigo en caliente.
- **GraalVM Native**: Para funciones serverless (AWS Lambda, Azure Functions), herramientas de linea de comandos, o cuando el tiempo de arranque es critico.

### Necesito Kubernetes para ser cloud-native?
No. Kubernetes es una herramienta, no un requisito. Puedes ser cloud-native usando PaaS (Heroku, Railway, Fly.io) o contenedores simples (AWS ECS, Azure Container Apps). Lo importante son los principios (12 factores, desacoplamiento, observabilidad).

### Como manejar la configuracion sensible (secrets)?
Nunca en codigo ni en variables de entorno en texto plano. Usar:
- **Kubernetes Secrets** (base64, no cifrado real sin herramientas adicionales)
- **HashiCorp Vault**
- **AWS Secrets Manager / Azure Key Vault / GCP Secret Manager**
- **Spring Cloud Config** con cifrado

### Cual es el tamano ideal de una imagen Docker para Java?
- Base JRE Alpine: ~100 MB
- Con la aplicacion: 150-250 MB
- Con GraalVM Native: 50-100 MB
- Evitar imagenes basadas en Ubuntu/Debian completas (>500 MB)
