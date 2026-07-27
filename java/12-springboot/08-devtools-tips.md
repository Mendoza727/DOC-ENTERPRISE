# 08 — DevTools y Tips de Productividad

> **Spring Boot 3.x · Java 21**
> Spring Boot DevTools, hot reload, y consejos de productividad para desarrollo.

---

## Tabla de Contenidos

1. [Spring Boot DevTools](#1-spring-boot-devtools)
2. [Restart automático](#2-restart-automático)
3. [LiveReload](#3-livereload)
4. [Configuraciones de desarrollo](#4-configuraciones-de-desarrollo)
5. [Consola H2](#5-consola-h2)
6. [IntelliJ IDEA — Tips](#6-intellij-idea--tips)
7. [Perfiles para desarrollo](#7-perfiles-para-desarrollo)
8. [Testing rápido](#8-testing-rápido)
9. [Docker para desarrollo](#9-docker-para-desarrollo)
10. [Tips de productividad](#10-tips-de-productividad)
11. [Errores comunes en entrevistas](#11-errores-comunes-en-entrevistas)
12. [Ejercicios](#12-ejercicios)
13. [FAQ](#13-faq)

---

## 1. Spring Boot DevTools

**DevTools** es un módulo que acelera el ciclo de desarrollo con restart automático, LiveReload y configuraciones optimizadas para desarrollo.

### Dependencia

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <scope>runtime</scope>
    <optional>true</optional>  <!-- No se incluye en el JAR de producción -->
</dependency>
```

> **Importante:** DevTools se desactiva automáticamente cuando la aplicación se ejecuta como JAR empaquetado (`java -jar app.jar`). Solo funciona durante desarrollo.

### ¿Qué hace DevTools?

```mermaid
graph TB
    subgraph "Spring Boot DevTools"
        AR["Restart Automático<br/>Reinicia al detectar cambios"]
        LR["LiveReload<br/>Refresca el navegador"]
        CP["Configuraciones Dev<br/>Desactiva caché de templates"]
        RC["Remote Development<br/>Debug remoto"]
    end

    AR --> FAST["Arranque rápido<br/>(classloader dual)"]
    LR --> BROWSER["Navegador se refresca<br/>automáticamente"]
    CP --> TEMPLATES["Thymeleaf, Freemarker<br/>sin caché"]

    style AR fill:#4CAF50,color:#fff
    style LR fill:#2196F3,color:#fff
    style CP fill:#FF9800,color:#fff
```

---

## 2. Restart Automático

DevTools monitorea los archivos compilados y reinicia la aplicación cuando detecta cambios.

### Cómo funciona

```mermaid
graph LR
    subgraph "Classloaders"
        BASE["Base Classloader<br/>(dependencias — no cambian)"]
        RESTART["Restart Classloader<br/>(tu código — cambia frecuentemente)"]
    end

    CAMBIO["Cambio en tu código"] -->|"Detectado"| RESTART
    RESTART -->|"Se recrea"| APP["App reiniciada<br/>(~2-5 segundos)"]
    BASE -->|"Se reutiliza"| APP

    style RESTART fill:#FF9800,color:#fff
    style BASE fill:#4CAF50,color:#fff
```

| Aspecto | Restart (DevTools) | Reinicio completo |
|---------|-------------------|-------------------|
| **Tiempo** | 2-5 segundos | 10-30 segundos |
| **Classloader** | Solo recarga tu código | Recarga todo |
| **Dependencias** | Reutiliza | Recarga |
| **Trigger** | Automático al guardar | Manual |

### Configuración

```yaml
# application-dev.yml
spring:
  devtools:
    restart:
      enabled: true                      # Habilitado por defecto
      poll-interval: 1s                  # Intervalo de polling
      quiet-period: 400ms               # Espera antes de reiniciar
      additional-paths:                   # Directorios adicionales a monitorear
        - src/main/resources/templates
      exclude: "static/**,public/**"     # No reiniciar por cambios estáticos

      # Trigger file — solo reinicia cuando se modifica este archivo
      # trigger-file: .reloadtrigger
```

### Excluir directorios

```yaml
spring:
  devtools:
    restart:
      exclude: >
        static/**,
        public/**,
        META-INF/resources/**,
        resources/**,
        templates/**
      # Estos directorios provocan LiveReload pero no restart
```

### IntelliJ IDEA — Habilitar compilación automática

Para que DevTools funcione con IntelliJ:

1. **Settings** > **Build, Execution, Deployment** > **Compiler** > Marcar **"Build project automatically"**
2. **Settings** > **Advanced Settings** > Marcar **"Allow auto-make to start even if developed application is currently running"**
3. O simplemente presiona `Ctrl+F9` (Build) después de cada cambio

---

## 3. LiveReload

DevTools incluye un servidor **LiveReload** que notifica al navegador para que se recargue automáticamente.

### Configuración

```yaml
spring:
  devtools:
    livereload:
      enabled: true     # Habilitado por defecto
      port: 35729       # Puerto del servidor LiveReload
```

### Uso con navegador

1. Instalar la extensión "LiveReload" en Chrome/Firefox
2. Activar la extensión en la página de la aplicación
3. Al guardar cambios en templates o archivos estáticos, el navegador se recarga automáticamente

### Deshabilitar para APIs REST

Si solo desarrollas APIs REST (sin frontend), puedes deshabilitar LiveReload:

```yaml
spring:
  devtools:
    livereload:
      enabled: false
```

---

## 4. Configuraciones de Desarrollo

DevTools aplica automáticamente propiedades optimizadas para desarrollo:

| Propiedad | Con DevTools | Sin DevTools |
|-----------|-------------|-------------|
| `spring.thymeleaf.cache` | `false` | `true` |
| `spring.freemarker.cache` | `false` | `true` |
| `spring.groovy.template.cache` | `false` | `true` |
| `server.error.include-stacktrace` | `always` | `never` |
| `spring.web.resources.cache.period` | `0` | — |
| `spring.template.provider.cache` | `false` | `true` |

### Propiedades globales de DevTools

```properties
# ~/.config/spring-boot/spring-boot-devtools.properties
# (Se aplica a TODOS los proyectos Spring Boot en esta máquina)

spring.devtools.restart.poll-interval=2s
spring.devtools.livereload.enabled=true
spring.jpa.show-sql=true
```

---

## 5. Consola H2

Para desarrollo local, H2 en memoria con consola web es muy útil.

```yaml
# application-dev.yml
spring:
  datasource:
    url: jdbc:h2:mem:devdb;DB_CLOSE_DELAY=-1
    username: sa
    password:
    driver-class-name: org.h2.Driver

  h2:
    console:
      enabled: true         # Habilitar consola web
      path: /h2-console     # URL de acceso
      settings:
        web-allow-others: false  # Solo localhost

  jpa:
    database-platform: org.hibernate.dialect.H2Dialect
    hibernate:
      ddl-auto: create-drop  # Recrear schema cada arranque
    show-sql: true
    properties:
      hibernate:
        format_sql: true
```

### Datos de prueba automáticos

```java
/**
 * Inicializador de datos para desarrollo.
 * Se ejecuta solo con el perfil "dev".
 */
@Component
@Profile("dev")
public class DatosIniciales implements CommandLineRunner {

    private static final Logger log = LoggerFactory.getLogger(DatosIniciales.class);

    private final DepartamentoRepository departamentoRepository;
    private final EmpleadoRepository empleadoRepository;

    public DatosIniciales(
            DepartamentoRepository departamentoRepository,
            EmpleadoRepository empleadoRepository) {
        this.departamentoRepository = departamentoRepository;
        this.empleadoRepository = empleadoRepository;
    }

    @Override
    @Transactional
    public void run(String... args) {
        if (departamentoRepository.count() > 0) {
            log.info("Datos ya inicializados — saltando");
            return;
        }

        log.info("Inicializando datos de desarrollo...");

        Departamento ingenieria = departamentoRepository.save(
                new Departamento("Ingeniería", "ING"));
        Departamento ventas = departamentoRepository.save(
                new Departamento("Ventas", "VNT"));
        Departamento rrhh = departamentoRepository.save(
                new Departamento("Recursos Humanos", "RRH"));

        empleadoRepository.saveAll(List.of(
                new Empleado("Ana", "García", "ana@empresa.com",
                        new BigDecimal("55000"), ingenieria),
                new Empleado("Carlos", "López", "carlos@empresa.com",
                        new BigDecimal("48000"), ventas),
                new Empleado("María", "Rodríguez", "maria@empresa.com",
                        new BigDecimal("52000"), rrhh)
        ));

        log.info("Datos de desarrollo inicializados: {} departamentos, {} empleados",
                departamentoRepository.count(), empleadoRepository.count());
    }
}
```

### Alternativa: data.sql y schema.sql

```sql
-- src/main/resources/data.sql (se ejecuta automáticamente con H2)
INSERT INTO departamentos (nombre, codigo) VALUES ('Ingeniería', 'ING');
INSERT INTO departamentos (nombre, codigo) VALUES ('Ventas', 'VNT');

INSERT INTO empleados (nombre, apellido, email, salario_bruto, departamento_id)
VALUES ('Ana', 'García', 'ana@empresa.com', 55000, 1);
```

```yaml
# Habilitar inicialización por scripts
spring:
  sql:
    init:
      mode: embedded    # Solo para BD embebidas (H2)
      # mode: always    # Para cualquier BD (cuidado en producción)
```

---

## 6. IntelliJ IDEA — Tips

### Atajos esenciales para Spring Boot

| Atajo (Windows/Linux) | Acción |
|----------------------|--------|
| `Ctrl+F9` | Build (trigger para DevTools restart) |
| `Shift+F10` | Run aplicación |
| `Shift+F9` | Debug aplicación |
| `Ctrl+Shift+F10` | Run test actual |
| `Alt+Enter` | Quick fix / sugerencias |
| `Ctrl+Shift+A` | Buscar acciones |
| `Ctrl+N` | Buscar clase |
| `Ctrl+Shift+N` | Buscar archivo |
| `Ctrl+E` | Archivos recientes |
| `Ctrl+B` | Ir a definición |
| `Ctrl+Alt+B` | Ir a implementación |
| `Ctrl+Alt+L` | Formatear código |
| `Ctrl+Shift+T` | Crear/ir al test |
| `Alt+Insert` | Generar (constructor, getters, etc.) |

### Plugins recomendados

| Plugin | Función |
|--------|---------|
| **Spring Boot Assistant** | Autocompletado de properties |
| **JPA Buddy** | Generación de entidades y DTOs |
| **MapStruct Support** | Navegación y autocompletado MapStruct |
| **RestfulTool** | Navegación por endpoints REST |
| **SonarLint** | Análisis de calidad de código |
| **Key Promoter X** | Aprende atajos de teclado |

### HTTP Client integrado (IntelliJ)

```http
### Crear empleado
POST http://localhost:8080/api/v1/empleados
Content-Type: application/json

{
    "nombre": "Ana",
    "apellido": "García",
    "email": "ana@empresa.com",
    "salarioBruto": 55000,
    "departamentoId": 1
}

### Buscar empleado
GET http://localhost:8080/api/v1/empleados/1

### Listar con paginación
GET http://localhost:8080/api/v1/empleados?page=0&size=20&sort=nombre,asc

### Health check
GET http://localhost:8080/actuator/health
```

---

## 7. Perfiles para Desarrollo

```yaml
# application-dev.yml — configuración optimizada para desarrollo
spring:
  # Base de datos H2 en memoria
  datasource:
    url: jdbc:h2:mem:devdb
    username: sa
    password:
  h2:
    console:
      enabled: true

  # JPA con SQL visible
  jpa:
    hibernate:
      ddl-auto: create-drop
    show-sql: true
    properties:
      hibernate:
        format_sql: true

  # Inicialización de datos
  sql:
    init:
      mode: embedded

  # DevTools
  devtools:
    restart:
      enabled: true
    livereload:
      enabled: true

# Puerto de desarrollo
server:
  port: 8080
  error:
    include-message: always
    include-stacktrace: always
    include-binding-errors: always

# Logging detallado
logging:
  level:
    com.empresa: DEBUG
    org.springframework.web: DEBUG
    org.hibernate.SQL: DEBUG
    org.hibernate.type.descriptor.sql.BasicBinder: TRACE

# Actuator — todo expuesto en desarrollo
management:
  endpoints:
    web:
      exposure:
        include: "*"
  endpoint:
    health:
      show-details: always
```

---

## 8. Testing Rápido

### Ejecutar tests rápidamente

```bash
# Ejecutar solo tests que fallaron previamente
./mvnw test -pl :mi-modulo -Dsurefire.rerunFailingTestsCount=2

# Ejecutar un test específico
./mvnw test -Dtest=EmpleadoServiceTest

# Ejecutar un método específico
./mvnw test -Dtest=EmpleadoServiceTest#debeCrearEmpleado

# Ejecutar tests en paralelo
./mvnw test -T 4  # 4 hilos
```

### @SpringBootTest vs @WebMvcTest vs @DataJpaTest

| Anotación | Carga | Velocidad | Uso |
|-----------|-------|-----------|-----|
| `@SpringBootTest` | Contexto completo | Lento (5-15s) | Tests de integración |
| `@WebMvcTest` | Solo MVC (controller) | Rápido (1-3s) | Tests de controllers |
| `@DataJpaTest` | Solo JPA (repository) | Rápido (2-4s) | Tests de repositorios |
| Test unitario (sin Spring) | Nada | Instantáneo | Tests de servicios/lógica |

```java
// Test RÁPIDO de controller — solo carga MVC
@WebMvcTest(EmpleadoController.class)
class EmpleadoControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private EmpleadoService empleadoService;

    @Test
    void debeRetornar200AlListar() throws Exception {
        when(empleadoService.listar(any())).thenReturn(Page.empty());

        mockMvc.perform(get("/api/v1/empleados"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.content").isArray());
    }

    @Test
    void debeRetornar400ConBodyInvalido() throws Exception {
        mockMvc.perform(post("/api/v1/empleados")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("{}"))  // Body vacío — falla validación
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.errores").isNotEmpty());
    }
}

// Test RÁPIDO de servicio — SIN Spring
class EmpleadoServiceTest {

    private EmpleadoService empleadoService;

    @Mock private EmpleadoRepository empleadoRepository;
    @Mock private DepartamentoRepository departamentoRepository;
    @Mock private EmpleadoMapper empleadoMapper;

    @BeforeEach
    void setUp() {
        MockitoAnnotations.openMocks(this);
        empleadoService = new EmpleadoService(
                empleadoRepository, departamentoRepository, empleadoMapper);
    }

    @Test
    void debeLanzarExcepcionSiNoExiste() {
        when(empleadoRepository.findById(999L)).thenReturn(Optional.empty());

        assertThatThrownBy(() -> empleadoService.buscarPorId(999L))
                .isInstanceOf(RecursoNoEncontradoException.class)
                .hasMessageContaining("999");
    }
}
```

---

## 9. Docker para Desarrollo

### docker-compose.yml para servicios locales

```yaml
# docker-compose.yml — servicios de desarrollo
version: "3.9"

services:
  postgres:
    image: postgres:16-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: gestion_dev
      POSTGRES_USER: dev_user
      POSTGRES_PASSWORD: dev_password
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  mailhog:
    image: mailhog/mailhog
    ports:
      - "1025:1025"   # SMTP
      - "8025:8025"   # UI web

  pgadmin:
    image: dpage/pgadmin4
    ports:
      - "5050:80"
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@empresa.com
      PGADMIN_DEFAULT_PASSWORD: admin

volumes:
  postgres_data:
```

```bash
# Levantar servicios de desarrollo
docker compose up -d

# Ver logs
docker compose logs -f postgres

# Parar todo
docker compose down
```

### application-dev.yml para usar Docker

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/gestion_dev
    username: dev_user
    password: dev_password
  data:
    redis:
      host: localhost
      port: 6379
  mail:
    host: localhost
    port: 1025    # MailHog SMTP
```

---

## 10. Tips de Productividad

### 1. Banner personalizado (opcional)

```
# src/main/resources/banner.txt
  _____ _     _                         _____          _   _
 / ____(_)   | |                       / ____|        | | (_)
| (___  _ ___| |_ ___ _ __ ___   __ _| |  __  ___  ___| |_ _  ___  _ __
 \___ \| / __| __/ _ \ '_ ` _ \ / _` | | |_ |/ _ \/ __| __| |/ _ \| '_ \
 ____) | \__ \ ||  __/ | | | | | (_| | |__| |  __/\__ \ |_| | (_) | | | |
|_____/|_|___/\__\___|_| |_| |_|\__,_|\_____|\___||___/\__|_|\___/|_| |_|

  :: Spring Boot ${spring-boot.version} :: Java ${java.version} ::
  :: Profile: ${spring.profiles.active:default} ::
```

### 2. ApplicationRunner para verificación de arranque

```java
@Component
@Profile("dev")
public class StartupVerification implements ApplicationRunner {

    private static final Logger log = LoggerFactory.getLogger(StartupVerification.class);

    @Value("${server.port:8080}")
    private int port;

    @Override
    public void run(ApplicationArguments args) {
        log.info("=".repeat(60));
        log.info("  Aplicación iniciada correctamente");
        log.info("  URL: http://localhost:{}", port);
        log.info("  Swagger: http://localhost:{}/swagger-ui.html", port);
        log.info("  H2 Console: http://localhost:{}/h2-console", port);
        log.info("  Actuator: http://localhost:{}/actuator", port);
        log.info("  Perfil: {}", System.getProperty("spring.profiles.active", "default"));
        log.info("=".repeat(60));
    }
}
```

### 3. httpie en lugar de curl

```bash
# httpie es más legible que curl
# Instalar: pip install httpie

# GET
http :8080/api/v1/empleados

# POST
http POST :8080/api/v1/empleados \
    nombre="Ana" \
    apellido="García" \
    email="ana@empresa.com" \
    salarioBruto:=55000 \
    departamentoId:=1

# Con autenticación Bearer
http :8080/api/v1/empleados "Authorization: Bearer eyJ..."
```

### 4. Alias útiles para desarrollo

```bash
# ~/.bashrc o ~/.zshrc
alias mvnr='./mvnw spring-boot:run'
alias mvnt='./mvnw test'
alias mvnp='./mvnw clean package -DskipTests'
alias mvnd='./mvnw spring-boot:run -Dspring-boot.run.profiles=dev'
alias mvnprod='./mvnw spring-boot:run -Dspring-boot.run.profiles=prod'
```

### 5. Makefile para operaciones comunes

```makefile
# Makefile
.PHONY: run test build docker clean

run:            ## Ejecutar con perfil dev
	./mvnw spring-boot:run -Dspring-boot.run.profiles=dev

test:           ## Ejecutar todos los tests
	./mvnw test

build:          ## Construir JAR sin tests
	./mvnw clean package -DskipTests

docker-up:      ## Levantar servicios de desarrollo
	docker compose up -d

docker-down:    ## Parar servicios de desarrollo
	docker compose down

clean:          ## Limpiar build
	./mvnw clean

help:           ## Mostrar ayuda
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | sort | awk 'BEGIN {FS = ":.*?## "}; {printf "\033[36m%-15s\033[0m %s\n", $$1, $$2}'
```

---

## 11. Errores Comunes en Entrevistas

| Error | Realidad |
|-------|---------|
| "DevTools se incluye en producción" | No — se desactiva automáticamente al ejecutar como JAR empaquetado |
| "DevTools reinicia la JVM completa" | No — solo recarga el **restart classloader** (tu código); las dependencias se reutilizan |
| "Hot reload y restart son lo mismo" | Hot reload (JRebel) modifica clases en memoria; restart (DevTools) recrea el classloader |
| "H2 es para producción" | No — H2 en memoria es solo para desarrollo y testing. Usar PostgreSQL/MySQL en producción |
| "@SpringBootTest es el mejor test" | Es el más lento. Usar `@WebMvcTest` y tests unitarios siempre que sea posible |
| "DevTools funciona con todos los IDEs" | Sí, pero requiere configurar compilación automática (especialmente en IntelliJ) |

---

## 12. Ejercicios

### Ejercicio 1: Configurar DevTools

1. Agregar DevTools al proyecto
2. Configurar IntelliJ para compilación automática
3. Modificar un controller y verificar que se reinicia en ~3 segundos
4. Configurar exclusiones para archivos estáticos

### Ejercicio 2: Entorno de Desarrollo Completo

Crear un `docker-compose.yml` con:
- PostgreSQL 16
- Redis 7
- MailHog
- Configurar `application-dev.yml` para conectar a estos servicios
- Crear un `DatosIniciales` que inserte datos de prueba

### Ejercicio 3: Tests por Capas

Para el módulo de empleados, crear:
- 1 test con `@WebMvcTest` para el controller
- 1 test unitario (sin Spring) para el service
- 1 test con `@DataJpaTest` para el repository
- Comparar tiempos de ejecución de cada tipo

---

## 13. FAQ

**P: ¿DevTools es compatible con Lombok?**
R: Sí, sin problemas. Ambos son procesadores de anotaciones que trabajan en diferentes fases.

**P: ¿Puedo usar DevTools con IntelliJ Community Edition?**
R: Sí, pero necesitas configurar "Build project automatically" y presionar `Ctrl+F9` para trigger el build.

**P: ¿DevTools afecta el rendimiento de la aplicación?**
R: Ligeramente — el classloader dual tiene un overhead mínimo. Pero solo se usa en desarrollo.

**P: ¿Cómo deshabilito DevTools completamente?**
R: Con `spring.devtools.restart.enabled=false` en properties, o simplemente eliminando la dependencia.

**P: ¿El restart de DevTools mantiene el estado de la sesión?**
R: No. Las sesiones HTTP se pierden en cada restart. Usa Redis para sesiones si necesitas persistencia.

---

## Checklist de Aprendizaje

- [ ] Agregar y configurar DevTools
- [ ] Habilitar compilación automática en el IDE
- [ ] Configurar exclusiones de restart
- [ ] Usar H2 con consola web para desarrollo
- [ ] Crear datos iniciales con `CommandLineRunner`
- [ ] Conocer los atajos de IntelliJ para Spring Boot
- [ ] Configurar `docker-compose.yml` para servicios locales
- [ ] Usar tests por capas (`@WebMvcTest`, unitarios, `@DataJpaTest`)
- [ ] Crear alias y Makefile para operaciones frecuentes
- [ ] Aplicar tips de productividad en el flujo de desarrollo

---

> **Anterior:** [07 - Actuator](./07-actuator.md) · **Fin del módulo Spring Boot**
>
> **Siguiente módulo:** Continúa con REST APIs, Spring Data JPA, Spring Security, etc.
