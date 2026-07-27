# 02 — Configuración en Spring Boot

> **Spring Boot 3.x · Java 21**
> Properties vs YAML, perfiles, variables de entorno y `@ConfigurationProperties`.

---

## Tabla de Contenidos

1. [application.properties vs application.yml](#1-applicationproperties-vs-applicationyml)
2. [Propiedades comunes](#2-propiedades-comunes)
3. [Perfiles de configuración](#3-perfiles-de-configuración)
4. [Variables de entorno](#4-variables-de-entorno)
5. [Orden de precedencia](#5-orden-de-precedencia)
6. [@ConfigurationProperties](#6-configurationproperties)
7. [Configuración con Records (Java 21)](#7-configuración-con-records-java-21)
8. [Validación de propiedades](#8-validación-de-propiedades)
9. [Propiedades externalizadas](#9-propiedades-externalizadas)
10. [Errores comunes en entrevistas](#10-errores-comunes-en-entrevistas)
11. [Ejercicios](#11-ejercicios)
12. [FAQ](#12-faq)

---

## 1. application.properties vs application.yml

Spring Boot soporta dos formatos de configuración. Ambos son equivalentes en funcionalidad.

### application.properties

```properties
# Formato clave=valor — simple y directo
server.port=8080
server.servlet.context-path=/api

spring.application.name=sistema-gestion

# Base de datos
spring.datasource.url=jdbc:postgresql://localhost:5432/gestion
spring.datasource.username=app_user
spring.datasource.password=${DB_PASSWORD}
spring.datasource.driver-class-name=org.postgresql.Driver

# JPA / Hibernate
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.properties.hibernate.default_schema=public

# Pool de conexiones HikariCP
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.idle-timeout=300000
spring.datasource.hikari.connection-timeout=20000

# Logging
logging.level.root=INFO
logging.level.com.empresa=DEBUG
logging.level.org.springframework.web=WARN
```

### application.yml (equivalente)

```yaml
# Formato YAML — jerárquico, más legible para configuraciones complejas
server:
  port: 8080
  servlet:
    context-path: /api

spring:
  application:
    name: sistema-gestion

  # Base de datos
  datasource:
    url: jdbc:postgresql://localhost:5432/gestion
    username: app_user
    password: ${DB_PASSWORD}
    driver-class-name: org.postgresql.Driver
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      idle-timeout: 300000
      connection-timeout: 20000

  # JPA / Hibernate
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false
    properties:
      hibernate:
        format_sql: true
        default_schema: public

# Logging
logging:
  level:
    root: INFO
    com.empresa: DEBUG
    org.springframework.web: WARN
```

### Comparativa

| Aspecto | .properties | .yml |
|---------|------------|------|
| **Sintaxis** | `clave=valor` (plano) | Jerárquico (indentación) |
| **Repetición** | Prefijos repetidos | Sin repetición (herencia) |
| **Listas** | `app.emails[0]=a@e.com` | `- a@e.com` |
| **Multi-documento** | No soportado | Soportado con `---` |
| **Errores** | Más difícil equivocarse | Sensible a indentación |
| **Legibilidad** | Buena para pocos valores | Mejor para muchos valores |
| **IntelliJ** | Autocompletado completo | Autocompletado completo |

> **Buena práctica:** Elige un formato y sé consistente en todo el proyecto. YAML es más popular en la comunidad Spring Boot.

---

## 2. Propiedades Comunes

### Servidor

```yaml
server:
  port: 8080                              # Puerto del servidor
  servlet:
    context-path: /api                     # Prefijo de URL
  compression:
    enabled: true                          # Compresión GZIP
    min-response-size: 1024                # Mínimo para comprimir
  shutdown: graceful                       # Esperar requests en curso
  error:
    include-message: always                # Incluir mensaje en errores
    include-binding-errors: always
    include-stacktrace: never              # NUNCA en producción
```

### Base de datos

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/empresa
    username: ${DB_USER:app_user}          # Variable de entorno con default
    password: ${DB_PASSWORD}               # Sin default — obligatoria
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 20000            # 20 segundos
      idle-timeout: 300000                 # 5 minutos
      max-lifetime: 1800000                # 30 minutos
      pool-name: HikariPool-Empresa

  jpa:
    hibernate:
      ddl-auto: validate                   # validate, update, create, create-drop, none
    show-sql: false
    open-in-view: false                    # Desactivar OSIV (buena práctica)
    properties:
      hibernate:
        format_sql: true
        jdbc:
          batch_size: 50                   # Batch inserts
        order_inserts: true
        order_updates: true
```

### Jackson (serialización JSON)

```yaml
spring:
  jackson:
    serialization:
      write-dates-as-timestamps: false     # ISO 8601 en lugar de timestamps
      indent-output: false                 # No indentar en producción
    deserialization:
      fail-on-unknown-properties: true     # Fallar si hay campos desconocidos
    default-property-inclusion: non_null    # No incluir campos null
    date-format: yyyy-MM-dd'T'HH:mm:ss    # Formato de fechas
    time-zone: UTC                         # Zona horaria
```

### Aplicación

```yaml
spring:
  application:
    name: sistema-gestion                  # Nombre para service discovery
  main:
    banner-mode: off                       # Desactivar banner ASCII
    lazy-initialization: false             # Lazy init global
  lifecycle:
    timeout-per-shutdown-phase: 30s        # Timeout de shutdown graceful
```

---

## 3. Perfiles de Configuración

Los perfiles permiten tener configuraciones diferentes por ambiente.

```mermaid
graph LR
    subgraph "Archivos de configuración"
        COMMON["application.yml<br/>(común a todos)"]
        DEV["application-dev.yml"]
        TEST["application-test.yml"]
        STAGING["application-staging.yml"]
        PROD["application-prod.yml"]
    end

    COMMON --> DEV
    COMMON --> TEST
    COMMON --> STAGING
    COMMON --> PROD

    style COMMON fill:#4CAF50,color:#fff
```

### application.yml (base — siempre se carga)

```yaml
spring:
  application:
    name: sistema-gestion

# Propiedades comunes a TODOS los ambientes
app:
  nombre: "Sistema de Gestión Empresarial"
  version: "3.2.1"
  soporte-email: soporte@empresa.com
```

### application-dev.yml

```yaml
spring:
  config:
    activate:
      on-profile: dev                      # Solo se activa con perfil "dev"

  datasource:
    url: jdbc:h2:mem:devdb                 # H2 en memoria
    username: sa
    password:
  h2:
    console:
      enabled: true                        # Consola web de H2

  jpa:
    hibernate:
      ddl-auto: create-drop               # Recrear schema en cada arranque
    show-sql: true

server:
  port: 8080

logging:
  level:
    com.empresa: DEBUG
    org.springframework: DEBUG
    org.hibernate.SQL: DEBUG
    org.hibernate.type.descriptor.sql: TRACE  # Ver valores de parámetros
```

### application-prod.yml

```yaml
spring:
  config:
    activate:
      on-profile: prod

  datasource:
    url: jdbc:postgresql://${DB_HOST:db.empresa.com}:5432/produccion
    username: ${DB_USER}                   # Obligatoria — falla si no existe
    password: ${DB_PASSWORD}
    hikari:
      maximum-pool-size: 30
      minimum-idle: 10

  jpa:
    hibernate:
      ddl-auto: validate                   # Solo validar — NUNCA modificar en prod
    show-sql: false

server:
  port: ${PORT:8443}
  ssl:
    enabled: true
    key-store: classpath:keystore.p12
    key-store-password: ${SSL_PASSWORD}

logging:
  level:
    root: WARN
    com.empresa: INFO
    org.springframework: WARN
```

### Activar perfiles

```bash
# Opción 1: Variable de entorno (más común en producción)
export SPRING_PROFILES_ACTIVE=prod
java -jar app.jar

# Opción 2: Argumento JVM
java -Dspring.profiles.active=prod -jar app.jar

# Opción 3: Argumento de línea de comandos (mayor prioridad)
java -jar app.jar --spring.profiles.active=prod

# Opción 4: En application.yml (no recomendado para producción)
spring:
  profiles:
    active: dev

# Opción 5: Múltiples perfiles simultáneos
java -jar app.jar --spring.profiles.active=prod,metrics,ssl

# Opción 6: Perfil por defecto si no se especifica ninguno
spring:
  profiles:
    default: dev
```

---

## 4. Variables de Entorno

Spring Boot mapea automáticamente variables de entorno a propiedades.

### Reglas de mapeo

| Propiedad | Variable de entorno equivalente |
|-----------|-------------------------------|
| `server.port` | `SERVER_PORT` |
| `spring.datasource.url` | `SPRING_DATASOURCE_URL` |
| `app.mi-propiedad.valor` | `APP_MI_PROPIEDAD_VALOR` |
| `spring.jpa.hibernate.ddl-auto` | `SPRING_JPA_HIBERNATE_DDL_AUTO` |

**Regla:** cambiar puntos (`.`) y guiones (`-`) por guiones bajos (`_`) y poner en MAYÚSCULAS.

### Uso en application.yml

```yaml
spring:
  datasource:
    url: ${DB_URL:jdbc:h2:mem:default}         # Variable con valor por defecto
    username: ${DB_USER:sa}                     # Si DB_USER no existe, usa "sa"
    password: ${DB_PASSWORD}                    # Sin default — obligatoria

app:
  jwt:
    secreto: ${JWT_SECRET}                      # Obligatoria
    expiracion: ${JWT_EXPIRATION:3600}           # Default: 3600 segundos
  cors:
    origenes: ${CORS_ORIGINS:http://localhost:3000}
```

### Variables de entorno en Docker

```yaml
# docker-compose.yml
services:
  app:
    image: empresa/sistema-gestion:latest
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - DB_HOST=postgres
      - DB_USER=app_user
      - DB_PASSWORD=secreto123
      - JWT_SECRET=mi-clave-secreta-256-bits
      - SERVER_PORT=8080
    env_file:
      - .env.prod   # Archivo con variables sensibles (no commitear)
```

---

## 5. Orden de Precedencia

Spring Boot tiene un orden estricto de precedencia para las fuentes de configuración (de mayor a menor):

```mermaid
graph TB
    A["1. Argumentos de línea de comandos<br/>--server.port=9090"] --> B
    B["2. SPRING_APPLICATION_JSON<br/>(JSON en variable de entorno)"] --> C
    C["3. Propiedades del sistema (JVM)<br/>-Dserver.port=9090"] --> D
    D["4. Variables de entorno del SO<br/>SERVER_PORT=9090"] --> E
    E["5. application-{profile}.yml<br/>(perfil específico)"] --> F
    F["6. application.yml<br/>(archivo base)"] --> G
    G["7. @PropertySource<br/>(fuentes adicionales)"] --> H
    H["8. Valores por defecto<br/>(SpringApplication.setDefaultProperties)"]

    style A fill:#F44336,color:#fff
    style E fill:#4CAF50,color:#fff
    style H fill:#9E9E9E,color:#fff
```

| Prioridad | Fuente | Ejemplo |
|-----------|--------|---------|
| 1 (mayor) | Argumentos CLI | `--server.port=9090` |
| 2 | SPRING_APPLICATION_JSON | `{"server.port": 9090}` |
| 3 | System properties (JVM) | `-Dserver.port=9090` |
| 4 | Variables de entorno del SO | `SERVER_PORT=9090` |
| 5 | `application-{profile}.yml` | Perfil activo |
| 6 | `application.yml` | Base |
| 7 | `@PropertySource` | Fuentes custom |
| 8 (menor) | Defaults | `SpringApplication.setDefaultProperties()` |

> **Clave:** Las fuentes de mayor prioridad **sobreescriben** las de menor prioridad. Los perfiles sobreescriben el archivo base.

---

## 6. @ConfigurationProperties

`@ConfigurationProperties` mapea un grupo de propiedades a un **objeto Java tipado**. Es la forma recomendada para configuraciones complejas.

### application.yml

```yaml
app:
  empresa:
    nombre: "Corporación Acme S.A."
    rfc: "ACM901231XY9"
    email-contacto: contacto@acme.com
    max-empleados: 5000

  seguridad:
    jwt:
      secreto: ${JWT_SECRET:clave-desarrollo-no-usar-en-prod}
      expiracion-minutos: 60
      refresh-expiracion-dias: 30
      issuer: "sistema-gestion"
    cors:
      origenes-permitidos:
        - https://app.acme.com
        - https://admin.acme.com
      metodos-permitidos:
        - GET
        - POST
        - PUT
        - DELETE
      max-age-segundos: 3600

  almacenamiento:
    tipo: s3
    bucket: acme-documentos
    region: us-east-1
    max-tamano-mb: 50
    extensiones-permitidas:
      - pdf
      - docx
      - xlsx
      - png
      - jpg
```

### Clase de propiedades (clase tradicional)

```java
/**
 * Configuración tipada de la aplicación.
 * @ConfigurationProperties mapea el prefijo "app" del yml a este objeto.
 */
@ConfigurationProperties(prefix = "app")
@Validated
public class AppProperties {

    @Valid
    @NotNull
    private EmpresaProperties empresa;

    @Valid
    @NotNull
    private SeguridadProperties seguridad;

    @Valid
    @NotNull
    private AlmacenamientoProperties almacenamiento;

    // Getters y setters obligatorios para binding clásico

    public EmpresaProperties getEmpresa() { return empresa; }
    public void setEmpresa(EmpresaProperties empresa) { this.empresa = empresa; }

    public SeguridadProperties getSeguridad() { return seguridad; }
    public void setSeguridad(SeguridadProperties seguridad) { this.seguridad = seguridad; }

    public AlmacenamientoProperties getAlmacenamiento() { return almacenamiento; }
    public void setAlmacenamiento(AlmacenamientoProperties almacenamiento) { this.almacenamiento = almacenamiento; }

    // Clases internas para estructura jerárquica
    public static class EmpresaProperties {
        @NotBlank private String nombre;
        @NotBlank private String rfc;
        @Email private String emailContacto;
        @Positive private int maxEmpleados;

        // Getters y setters...
        public String getNombre() { return nombre; }
        public void setNombre(String nombre) { this.nombre = nombre; }
        public String getRfc() { return rfc; }
        public void setRfc(String rfc) { this.rfc = rfc; }
        public String getEmailContacto() { return emailContacto; }
        public void setEmailContacto(String emailContacto) { this.emailContacto = emailContacto; }
        public int getMaxEmpleados() { return maxEmpleados; }
        public void setMaxEmpleados(int maxEmpleados) { this.maxEmpleados = maxEmpleados; }
    }

    // ... más clases internas para seguridad y almacenamiento
}
```

### Habilitar

```java
@SpringBootApplication
@ConfigurationPropertiesScan // Escanea @ConfigurationProperties automáticamente
public class GestionApplication { }

// O habilitar manualmente:
@Configuration
@EnableConfigurationProperties(AppProperties.class)
public class AppConfig { }
```

### Uso en servicios

```java
@Service
public class DocumentoService {

    private final AppProperties.AlmacenamientoProperties config;

    public DocumentoService(AppProperties appProperties) {
        this.config = appProperties.getAlmacenamiento();
    }

    public String guardarDocumento(MultipartFile archivo) {
        // Validar tamaño
        long maxBytes = config.getMaxTamanoMb() * 1024L * 1024L;
        if (archivo.getSize() > maxBytes) {
            throw new ArchivoMuyGrandeException(
                    "El archivo excede el límite de %d MB".formatted(config.getMaxTamanoMb()));
        }

        // Validar extensión
        String extension = obtenerExtension(archivo.getOriginalFilename());
        if (!config.getExtensionesPermitidas().contains(extension)) {
            throw new ExtensionNoPermitidaException(extension);
        }

        // Guardar en S3
        return s3Client.guardar(config.getBucket(), archivo);
    }
}
```

---

## 7. Configuración con Records (Java 21)

Los **records** son la forma moderna e inmutable de definir `@ConfigurationProperties`. Spring Boot 3.x los soporta nativamente con **constructor binding**.

```java
/**
 * Record inmutable con constructor binding automático.
 * No necesita getters/setters — el record los genera.
 * No necesita @ConstructorBinding (implícito en records desde Boot 3.x).
 */
@ConfigurationProperties(prefix = "app.seguridad.jwt")
@Validated
public record JwtProperties(

        @NotBlank(message = "El secreto JWT es obligatorio")
        @Size(min = 32, message = "El secreto debe tener al menos 32 caracteres")
        String secreto,

        @Positive(message = "La expiración debe ser positiva")
        int expiracionMinutos,

        @Positive
        int refreshExpiracionDias,

        @NotBlank
        String issuer
) {
    // Valores por defecto con constructor compacto
    public JwtProperties {
        if (expiracionMinutos == 0) expiracionMinutos = 60;
        if (refreshExpiracionDias == 0) refreshExpiracionDias = 30;
        if (issuer == null || issuer.isBlank()) issuer = "sistema-gestion";
    }

    // Métodos de conveniencia
    public Duration expiracion() {
        return Duration.ofMinutes(expiracionMinutos);
    }

    public Duration refreshExpiracion() {
        return Duration.ofDays(refreshExpiracionDias);
    }
}

/**
 * Configuración CORS como record.
 */
@ConfigurationProperties(prefix = "app.seguridad.cors")
public record CorsProperties(
        List<String> origenesPermitidos,
        List<String> metodosPermitidos,
        @Positive int maxAgeSegundos
) {
    public CorsProperties {
        if (origenesPermitidos == null) origenesPermitidos = List.of("*");
        if (metodosPermitidos == null) metodosPermitidos = List.of("GET", "POST");
        if (maxAgeSegundos == 0) maxAgeSegundos = 3600;
    }
}

/**
 * Configuración completa de la aplicación con records anidados.
 */
@ConfigurationProperties(prefix = "app")
@Validated
public record AppProperties(
        @Valid @NotNull EmpresaConfig empresa,
        @Valid @NotNull AlmacenamientoConfig almacenamiento
) {
    public record EmpresaConfig(
            @NotBlank String nombre,
            @NotBlank String rfc,
            @Email String emailContacto,
            @Positive int maxEmpleados
    ) {}

    public record AlmacenamientoConfig(
            @NotBlank String tipo,
            @NotBlank String bucket,
            @NotBlank String region,
            @Positive int maxTamanoMb,
            List<String> extensionesPermitidas
    ) {}
}
```

### Uso del record en servicios

```java
@Service
public class AuthService {

    private final JwtProperties jwtProps;

    // Inyección directa del record
    public AuthService(JwtProperties jwtProps) {
        this.jwtProps = jwtProps;
    }

    public String generarToken(Usuario usuario) {
        return Jwts.builder()
                .subject(usuario.getEmail())
                .issuer(jwtProps.issuer())              // Acceso directo al campo
                .issuedAt(Date.from(Instant.now()))
                .expiration(Date.from(
                        Instant.now().plus(jwtProps.expiracion())))  // Método de conveniencia
                .signWith(getSigningKey())
                .compact();
    }

    private SecretKey getSigningKey() {
        byte[] keyBytes = Decoders.BASE64.decode(jwtProps.secreto());
        return Keys.hmacShaKeyFor(keyBytes);
    }
}
```

---

## 8. Validación de Propiedades

Las propiedades se validan al arrancar la aplicación. Si fallan, la app **no arranca** (fail-fast).

```java
@ConfigurationProperties(prefix = "app.email")
@Validated // Activa Bean Validation en las propiedades
public record EmailProperties(

        @NotBlank(message = "El host SMTP es obligatorio")
        String host,

        @Min(value = 1, message = "El puerto mínimo es 1")
        @Max(value = 65535, message = "El puerto máximo es 65535")
        int puerto,

        @NotBlank(message = "El usuario SMTP es obligatorio")
        String username,

        @NotBlank(message = "La contraseña SMTP es obligatoria")
        String password,

        boolean tlsHabilitado,

        @Email(message = "El remitente debe ser un email válido")
        @NotBlank
        String remitentePorDefecto,

        @Positive(message = "El timeout debe ser positivo")
        int timeoutSegundos
) {
    public EmailProperties {
        if (timeoutSegundos == 0) timeoutSegundos = 30;
    }
}
```

### Mensaje de error al fallar

```
***************************
APPLICATION FAILED TO START
***************************

Description:

Binding to target com.empresa.config.EmailProperties failed:

    Property: app.email.host
    Value:    ""
    Origin:   class path resource [application.yml] - 15:10
    Reason:   El host SMTP es obligatorio

    Property: app.email.puerto
    Value:    0
    Reason:   El puerto mínimo es 1

Action:

Update your application's configuration
```

---

## 9. Propiedades Externalizadas

### Archivo externo al JAR

```bash
# Spring Boot busca automáticamente en estas ubicaciones (en orden):
# 1. ./config/application.yml  (directorio config/ junto al JAR)
# 2. ./application.yml         (junto al JAR)
# 3. classpath:/config/application.yml
# 4. classpath:/application.yml (dentro del JAR)

# Ejecutar con archivo externo
java -jar app.jar --spring.config.location=file:/etc/app/application.yml

# Agregar ubicaciones adicionales (no reemplaza las default)
java -jar app.jar --spring.config.additional-location=file:/etc/app/
```

### Spring Cloud Config Server

```yaml
# Para configuración centralizada en microservicios
spring:
  config:
    import: configserver:http://config-server:8888
  cloud:
    config:
      uri: http://config-server:8888
      fail-fast: true
      retry:
        max-attempts: 5
```

### Propiedades tipadas con @Value vs @ConfigurationProperties

```java
// @Value — bueno para 1-3 propiedades simples
@Service
public class SimpleService {
    @Value("${app.nombre}")
    private String nombre;
}

// @ConfigurationProperties — bueno para grupos de propiedades
// Ventajas: tipado, validación, autocompletado en IDE, inmutable con records
@ConfigurationProperties(prefix = "app")
public record AppProperties(String nombre, String version) {}
```

---

## 10. Errores Comunes en Entrevistas

| Error | Realidad |
|-------|---------|
| "properties y yml no pueden coexistir" | Sí pueden. Si ambos existen, `.properties` tiene prioridad |
| "Los perfiles solo sirven para dev/prod" | Se pueden crear perfiles para cualquier propósito: `ssl`, `metrics`, `kafka` |
| "Las variables de entorno no se pueden usar en yml" | Sí se pueden con `${VARIABLE:default}` |
| "@Value es lo mejor para toda configuración" | `@ConfigurationProperties` es mejor para grupos de propiedades (tipado, validado, inmutable) |
| "El orden de precedencia no importa" | Es crucial: los argumentos CLI sobreescriben todo, incluyendo variables de entorno |
| "@ConfigurationProperties no soporta records" | Desde Spring Boot 3.x soporta records con constructor binding automático |
| "application-prod.yml sobreescribe TODA la configuración" | Solo sobreescribe las propiedades que define; el resto viene del archivo base |

---

## 11. Ejercicios

### Ejercicio 1: Configuración Multi-perfil

Crear:
- `application.yml` con propiedades comunes (nombre, versión)
- `application-dev.yml` con H2, puerto 8080, logs DEBUG
- `application-prod.yml` con PostgreSQL, puerto 8443, SSL, logs WARN
- Probar que al activar cada perfil se aplica la configuración correcta

### Ejercicio 2: @ConfigurationProperties con Record

Crear un `@ConfigurationProperties` con record para:
- Configuración de un sistema de pagos (API key, URL, timeout, moneda por defecto)
- Validaciones: API key mínimo 20 caracteres, timeout entre 5 y 120 segundos
- Inyectarlo en un `PagoService` y usar sus valores

### Ejercicio 3: Variables de Entorno

Configurar una aplicación para que:
- El puerto venga de `$PORT` (o 8080 por defecto)
- La URL de BD venga de `$DATABASE_URL`
- El secreto JWT venga de `$JWT_SECRET` (obligatorio, sin default)
- El perfil activo venga de `$SPRING_PROFILES_ACTIVE`

---

## 12. FAQ

**P: ¿Puedo tener application.properties Y application.yml?**
R: Sí. Si ambos existen, `.properties` tiene prioridad. Pero no es recomendable mezclar formatos.

**P: ¿Cómo oculto contraseñas en el repositorio?**
R: Usa variables de entorno (`${DB_PASSWORD}`), archivos `.env` no commiteados, o Spring Cloud Config con Vault.

**P: ¿@ConfigurationProperties funciona sin Spring Boot?**
R: Requiere Spring Boot o configuración manual equivalente con `@EnableConfigurationProperties`.

**P: ¿Puedo recargar propiedades en caliente?**
R: Con Spring Cloud Config y `@RefreshScope`, sí. Sin Spring Cloud, requiere reiniciar.

**P: ¿Cuál es la diferencia entre `spring.profiles.active` y `spring.profiles.default`?**
R: `active` establece explícitamente qué perfiles usar. `default` se activa solo si no hay ningún perfil activo.

---

## Checklist de Aprendizaje

- [ ] Conocer la sintaxis de properties y yml
- [ ] Configurar propiedades comunes (servidor, BD, JPA, Jackson)
- [ ] Crear perfiles de configuración por ambiente
- [ ] Activar perfiles por CLI, variable de entorno o properties
- [ ] Usar variables de entorno con `${VAR:default}`
- [ ] Conocer el orden de precedencia de las fuentes
- [ ] Crear `@ConfigurationProperties` con clases y con records
- [ ] Validar propiedades con Bean Validation
- [ ] Externalizar configuración fuera del JAR

---

> **Anterior:** [01 - Qué es Spring Boot](./01-que-es-springboot.md) · **Siguiente:** [03 - Starters y Auto-configuración](./03-starters-autoconfiguration.md)
