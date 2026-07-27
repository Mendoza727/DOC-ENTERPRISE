# 04 — ApplicationContext, BeanFactory, @Value y @ConfigurationProperties

> **Spring Framework 6.x · Java 21**
> El contenedor de Spring: cómo acceder al contexto, leer propiedades y configurar la aplicación.

---

## Tabla de Contenidos

1. [BeanFactory vs ApplicationContext](#1-beanfactory-vs-applicationcontext)
2. [Tipos de ApplicationContext](#2-tipos-de-applicationcontext)
3. [Acceso programático al contexto](#3-acceso-programático-al-contexto)
4. [@Value — Inyección de propiedades](#4-value--inyección-de-propiedades)
5. [SpEL en @Value](#5-spel-en-value)
6. [@ConfigurationProperties](#6-configurationproperties)
7. [Validación de propiedades](#7-validación-de-propiedades)
8. [Perfiles y propiedades](#8-perfiles-y-propiedades)
9. [Environment API](#9-environment-api)
10. [Errores comunes en entrevistas](#10-errores-comunes-en-entrevistas)
11. [Ejercicios](#11-ejercicios)
12. [FAQ](#12-faq)

---

## 1. BeanFactory vs ApplicationContext

```mermaid
graph TB
    BF["BeanFactory<br/>(interfaz raíz)"]
    BF --> LBF["ListableBeanFactory"]
    BF --> HBF["HierarchicalBeanFactory"]
    LBF --> AC["ApplicationContext<br/>(interfaz principal)"]
    HBF --> AC
    AC --> WAC["WebApplicationContext"]
    AC --> CAC["ConfigurableApplicationContext"]
    CAC --> AAAC["AnnotationConfigApplicationContext"]
    WAC --> SAAC["AnnotationConfigServletWebServerApplicationContext"]

    style BF fill:#FF9800,color:#fff
    style AC fill:#4CAF50,color:#fff
    style CAC fill:#2196F3,color:#fff
```

### Comparativa

| Característica | BeanFactory | ApplicationContext |
|---------------|-------------|-------------------|
| **Creación de beans** | Lazy (bajo demanda) | Eager (al arrancar) |
| **Eventos** | No | Sí (`ApplicationEvent`) |
| **Internacionalización** | No | Sí (`MessageSource`) |
| **Resolución de recursos** | No | Sí (`ResourceLoader`) |
| **AOP automático** | No | Sí |
| **BeanPostProcessor** | Registro manual | Registro automático |
| **Uso recomendado** | Casi nunca | Siempre |

```java
// ApplicationContext es la interfaz que usarás el 99% del tiempo
// BeanFactory es su padre — más básico y limitado

// Spring Boot crea el ApplicationContext automáticamente
@SpringBootApplication
public class App {
    public static void main(String[] args) {
        // run() devuelve un ConfigurableApplicationContext
        ConfigurableApplicationContext ctx = SpringApplication.run(App.class, args);

        // Acceder a beans programáticamente (no recomendado como práctica general)
        EmpleadoService service = ctx.getBean(EmpleadoService.class);
    }
}
```

---

## 2. Tipos de ApplicationContext

| Implementación | Uso |
|---------------|-----|
| `AnnotationConfigApplicationContext` | Aplicaciones standalone con configuración Java |
| `ClassPathXmlApplicationContext` | Legacy — configuración XML |
| `AnnotationConfigServletWebServerApplicationContext` | Spring Boot Web (Servlet) |
| `AnnotationConfigReactiveWebServerApplicationContext` | Spring Boot WebFlux (Reactivo) |
| `GenericWebApplicationContext` | Testing y configuración programática |

```java
// Crear ApplicationContext manualmente (sin Spring Boot)
public class AppSinBoot {
    public static void main(String[] args) {
        // Contexto basado en anotaciones
        var ctx = new AnnotationConfigApplicationContext(AppConfig.class);

        PedidoService pedidoService = ctx.getBean(PedidoService.class);
        pedidoService.procesarPedido(1L);

        // Cerrar el contexto (ejecuta @PreDestroy en los beans)
        ctx.close();
    }
}

@Configuration
@ComponentScan("com.empresa")
public class AppConfig {
    // Configuración de beans
}
```

---

## 3. Acceso Programático al Contexto

### ApplicationContextAware

```java
/**
 * Permite acceder al ApplicationContext desde un bean.
 * Usar con moderación — prefiere inyección por constructor.
 */
@Component
public class BeanLocator implements ApplicationContextAware {

    private static ApplicationContext context;

    @Override
    public void setApplicationContext(ApplicationContext applicationContext) {
        BeanLocator.context = applicationContext;
    }

    /**
     * Obtiene un bean por tipo — útil en clases no gestionadas por Spring.
     * Ejemplo: entidades JPA, utilidades estáticas.
     */
    public static <T> T getBean(Class<T> beanClass) {
        if (context == null) {
            throw new IllegalStateException("ApplicationContext no inicializado");
        }
        return context.getBean(beanClass);
    }

    /**
     * Obtiene un bean por nombre y tipo.
     */
    public static <T> T getBean(String name, Class<T> beanClass) {
        return context.getBean(name, beanClass);
    }

    /**
     * Verifica si un bean existe en el contexto.
     */
    public static boolean existeBean(String name) {
        return context.containsBean(name);
    }
}
```

### Consultar beans del contexto

```java
@Component
public class DiagnosticoService {

    private final ApplicationContext context;

    public DiagnosticoService(ApplicationContext context) {
        this.context = context;
    }

    /**
     * Lista todos los beans registrados — útil para depuración.
     */
    public Map<String, String> listarBeans() {
        Map<String, String> beans = new TreeMap<>();
        for (String nombre : context.getBeanDefinitionNames()) {
            Object bean = context.getBean(nombre);
            beans.put(nombre, bean.getClass().getSimpleName());
        }
        return beans;
    }

    /**
     * Encuentra todas las implementaciones de una interfaz.
     */
    public <T> Map<String, T> encontrarImplementaciones(Class<T> tipo) {
        return context.getBeansOfType(tipo);
    }

    /**
     * Información del contexto.
     */
    public Map<String, Object> info() {
        return Map.of(
                "id", context.getId(),
                "displayName", context.getDisplayName(),
                "startupDate", Instant.ofEpochMilli(context.getStartupDate()),
                "totalBeans", context.getBeanDefinitionCount(),
                "activeProfiles", context.getEnvironment().getActiveProfiles()
        );
    }
}
```

---

## 4. @Value — Inyección de Propiedades

`@Value` inyecta valores desde propiedades, variables de entorno o expresiones SpEL.

### application.properties

```properties
# application.properties
app.nombre=Sistema de Gestión Empresarial
app.version=3.2.1
app.max-intentos=3
app.timeout-segundos=30
app.modo-debug=false

# Datos de conexión
db.url=jdbc:postgresql://localhost:5432/empresa
db.username=app_user
db.pool-size=20

# API externa
api.clave=sk_live_abc123
api.url=https://api.proveedor.com/v2
api.rate-limit=100
```

### Uso de @Value

```java
@Service
public class ConfiguracionService {

    // Valor directo desde properties
    @Value("${app.nombre}")
    private String nombreApp;

    // Valor con default si la propiedad no existe
    @Value("${app.version:1.0.0}")
    private String version;

    // Tipos primitivos — Spring convierte automáticamente
    @Value("${app.max-intentos:3}")
    private int maxIntentos;

    @Value("${app.timeout-segundos:30}")
    private long timeoutSegundos;

    @Value("${app.modo-debug:false}")
    private boolean modoDebug;

    // Variables de entorno del sistema operativo
    @Value("${JAVA_HOME:no-definido}")
    private String javaHome;

    @Value("${USER:desconocido}")
    private String usuario;

    // Inyección en constructor (RECOMENDADO)
    private final String apiUrl;
    private final String apiClave;
    private final int rateLimit;

    public ConfiguracionService(
            @Value("${api.url}") String apiUrl,
            @Value("${api.clave}") String apiClave,
            @Value("${api.rate-limit:50}") int rateLimit) {
        this.apiUrl = apiUrl;
        this.apiClave = apiClave;
        this.rateLimit = rateLimit;
    }

    public void mostrarConfiguracion() {
        System.out.printf("App: %s v%s%n", nombreApp, version);
        System.out.printf("Debug: %s, Max intentos: %d%n", modoDebug, maxIntentos);
        System.out.printf("API: %s (rate limit: %d/min)%n", apiUrl, rateLimit);
    }
}
```

### @Value con listas y mapas

```java
@Component
public class NotificacionConfig {

    // Lista desde propiedad separada por comas
    // app.emails-admin=admin@empresa.com,soporte@empresa.com,cto@empresa.com
    @Value("${app.emails-admin}")
    private List<String> emailsAdmin;

    // Array
    @Value("${app.dominios-permitidos:empresa.com,empresa.es}")
    private String[] dominiosPermitidos;

    // Map usando SpEL
    @Value("#{${app.limites:{carga:100, descarga:50, consultas:1000}}}")
    private Map<String, Integer> limites;
}
```

---

## 5. SpEL en @Value

**Spring Expression Language (SpEL)** permite expresiones dinámicas dentro de `@Value`.

```java
@Component
public class SpelEjemplos {

    // Expresión literal
    @Value("#{42}")
    private int respuestaUniversal;

    // Acceso a propiedades del sistema
    @Value("#{systemProperties['java.version']}")
    private String javaVersion;

    // Variables de entorno
    @Value("#{systemEnvironment['PATH']}")
    private String path;

    // Operaciones matemáticas
    @Value("#{${app.pool-size} * 2}")
    private int poolSizeDuplicado;

    // Condicional (ternario)
    @Value("#{${app.modo-debug} ? 'DEBUG' : 'INFO'}")
    private String nivelLog;

    // Acceso a otro bean
    @Value("#{configuracionService.getVersion()}")
    private String versionDesdeBean;

    // Operador Elvis (?:)
    @Value("#{${app.custom-timeout} ?: 30}")
    private int timeout;

    // Expresión con método de String
    @Value("#{'${app.nombre}'.toUpperCase()}")
    private String nombreMayusculas;

    // Concatenación
    @Value("#{'Versión: ' + '${app.version}'}")
    private String versionCompleta;

    // Expresión regex
    @Value("#{T(java.util.regex.Pattern).matches('^[a-z]+$', '${app.codigo}')}")
    private boolean codigoValido;

    // Acceso a clase estática
    @Value("#{T(java.lang.Math).PI}")
    private double pi;

    // Fecha actual
    @Value("#{T(java.time.LocalDate).now()}")
    private LocalDate hoy;
}
```

---

## 6. @ConfigurationProperties

`@ConfigurationProperties` mapea un grupo de propiedades a un objeto Java tipado. Es la forma **recomendada** para configuraciones complejas.

### application.yml

```yaml
# application.yml
empresa:
  nombre: "Corporación Acme S.A."
  rfc: "ACM901231XY9"
  email-contacto: "contacto@acme.com"

  base-datos:
    url: "jdbc:postgresql://db.acme.com:5432/produccion"
    username: "app_user"
    pool:
      max-size: 20
      min-idle: 5
      timeout-ms: 30000

  notificaciones:
    email:
      habilitado: true
      servidor-smtp: "smtp.acme.com"
      puerto: 587
      remitente: "noreply@acme.com"
    sms:
      habilitado: false
      proveedor: "twilio"
      telefono-origen: "+34600000000"

  seguridad:
    jwt:
      secreto: "mi-clave-secreta-muy-larga-256-bits"
      expiracion-minutos: 60
      refresh-expiracion-dias: 30
    cors:
      origenes-permitidos:
        - "https://app.acme.com"
        - "https://admin.acme.com"
      metodos-permitidos:
        - GET
        - POST
        - PUT
        - DELETE
```

### Clase de propiedades con record (Java 21)

```java
/**
 * Mapeo tipado de propiedades con @ConfigurationProperties.
 * Usar record para inmutabilidad (Spring Boot 3.x+).
 */
@ConfigurationProperties(prefix = "empresa")
@Validated
public record EmpresaProperties(
        @NotBlank String nombre,
        @NotBlank String rfc,
        @Email String emailContacto,
        @Valid BaseDatosProperties baseDatos,
        @Valid NotificacionesProperties notificaciones,
        @Valid SeguridadProperties seguridad
) {
    // Record anidado para base de datos
    public record BaseDatosProperties(
            @NotBlank String url,
            @NotBlank String username,
            @Valid PoolProperties pool
    ) {
        public record PoolProperties(
                @Min(1) @Max(100) int maxSize,
                @Min(0) int minIdle,
                @Positive long timeoutMs
        ) {}
    }

    // Record anidado para notificaciones
    public record NotificacionesProperties(
            @Valid EmailProperties email,
            @Valid SmsProperties sms
    ) {
        public record EmailProperties(
                boolean habilitado,
                String servidorSmtp,
                @Min(1) @Max(65535) int puerto,
                @Email String remitente
        ) {}

        public record SmsProperties(
                boolean habilitado,
                String proveedor,
                String telefonoOrigen
        ) {}
    }

    // Record anidado para seguridad
    public record SeguridadProperties(
            @Valid JwtProperties jwt,
            @Valid CorsProperties cors
    ) {
        public record JwtProperties(
                @NotBlank @Size(min = 32) String secreto,
                @Positive int expiracionMinutos,
                @Positive int refreshExpiracionDias
        ) {}

        public record CorsProperties(
                List<String> origenesPermitidos,
                List<String> metodosPermitidos
        ) {}
    }
}
```

### Habilitar @ConfigurationProperties

```java
@SpringBootApplication
@ConfigurationPropertiesScan // Escanea @ConfigurationProperties automáticamente
public class AplicacionEmpresarial {
    public static void main(String[] args) {
        SpringApplication.run(AplicacionEmpresarial.class, args);
    }
}

// Alternativa: habilitar manualmente
@Configuration
@EnableConfigurationProperties(EmpresaProperties.class)
public class AppConfig { }
```

### Uso en servicios

```java
@Service
public class EmailService {

    private final EmpresaProperties.NotificacionesProperties.EmailProperties emailConfig;
    private final JavaMailSender mailSender;

    public EmailService(EmpresaProperties empresaProps, JavaMailSender mailSender) {
        this.emailConfig = empresaProps.notificaciones().email();
        this.mailSender = mailSender;
    }

    public void enviarNotificacion(String destinatario, String asunto, String cuerpo) {
        if (!emailConfig.habilitado()) {
            log.info("Envío de email deshabilitado — mensaje descartado para: {}", destinatario);
            return;
        }

        SimpleMailMessage mensaje = new SimpleMailMessage();
        mensaje.setFrom(emailConfig.remitente());
        mensaje.setTo(destinatario);
        mensaje.setSubject(asunto);
        mensaje.setText(cuerpo);

        mailSender.send(mensaje);
        log.info("Email enviado a {} vía {}", destinatario, emailConfig.servidorSmtp());
    }
}
```

---

## 7. Validación de Propiedades

```java
@ConfigurationProperties(prefix = "api")
@Validated // Activa la validación Bean Validation
public record ApiProperties(
        @NotBlank(message = "La URL de la API es obligatoria")
        @Pattern(regexp = "^https://.*", message = "La URL debe usar HTTPS")
        String url,

        @NotBlank(message = "La clave API es obligatoria")
        @Size(min = 20, message = "La clave API debe tener al menos 20 caracteres")
        String clave,

        @Min(value = 1, message = "El timeout mínimo es 1 segundo")
        @Max(value = 120, message = "El timeout máximo es 120 segundos")
        int timeoutSegundos,

        @Min(1) @Max(10000)
        int rateLimitPorMinuto
) {}
```

Si la validación falla, la aplicación **no arranca** y muestra el error claramente:

```
***************************
APPLICATION FAILED TO START
***************************

Reason: Binding to target EmpresaProperties failed:
    Property: api.url
    Value:    http://insecure.com
    Reason:   La URL debe usar HTTPS
```

---

## 8. Perfiles y Propiedades

```java
// Propiedades específicas por perfil
// application-dev.yml, application-prod.yml, application-test.yml

@ConfigurationProperties(prefix = "app")
public record AppProperties(
        String entorno,
        boolean debug,
        DatabaseProperties database
) {
    public record DatabaseProperties(
            String url,
            String username,
            int poolSize
    ) {}
}
```

```yaml
# application-dev.yml
app:
  entorno: "desarrollo"
  debug: true
  database:
    url: "jdbc:h2:mem:devdb"
    username: "sa"
    pool-size: 5

# application-prod.yml
app:
  entorno: "produccion"
  debug: false
  database:
    url: "jdbc:postgresql://db-prod:5432/empresa"
    username: "${DB_USER}"
    pool-size: 30
```

---

## 9. Environment API

```java
@Service
public class EntornoService {

    private final Environment environment;

    public EntornoService(Environment environment) {
        this.environment = environment;
    }

    /**
     * Accede a propiedades programáticamente.
     */
    public String obtenerPropiedad(String clave) {
        return environment.getProperty(clave);
    }

    public String obtenerConDefault(String clave, String valorDefault) {
        return environment.getProperty(clave, valorDefault);
    }

    public <T> T obtenerTipado(String clave, Class<T> tipo) {
        return environment.getProperty(clave, tipo);
    }

    /**
     * Verifica si un perfil está activo.
     */
    public boolean esProduccion() {
        return environment.acceptsProfiles(Profiles.of("prod", "produccion"));
    }

    public boolean esDesarrollo() {
        return environment.acceptsProfiles(Profiles.of("dev", "desarrollo"));
    }

    /**
     * Obtiene todos los perfiles activos.
     */
    public String[] getPerfilesActivos() {
        return environment.getActiveProfiles();
    }

    /**
     * Resumen del entorno para diagnóstico.
     */
    public Map<String, Object> resumen() {
        return Map.of(
                "perfilesActivos", Arrays.asList(environment.getActiveProfiles()),
                "perfilesDefault", Arrays.asList(environment.getDefaultProfiles()),
                "javaVersion", environment.getProperty("java.version", "desconocida"),
                "osName", environment.getProperty("os.name", "desconocido"),
                "appNombre", environment.getProperty("app.nombre", "sin-nombre"),
                "esProduccion", esProduccion()
        );
    }
}
```

---

## 10. Errores Comunes en Entrevistas

| Error | Realidad |
|-------|---------|
| "BeanFactory y ApplicationContext son lo mismo" | ApplicationContext **extiende** BeanFactory con funcionalidades adicionales (eventos, i18n, etc.) |
| "@Value es la forma recomendada para muchas propiedades" | Para grupos de propiedades, `@ConfigurationProperties` es preferible (tipado, validación, autocompletado) |
| "Las propiedades solo se leen de application.properties" | Se pueden leer de yml, variables de entorno, argumentos de línea de comandos, config servers, etc. |
| "@ConfigurationProperties solo funciona con clases" | Desde Spring Boot 3.x funciona con **records** para inmutabilidad |
| "Environment solo lee properties locales" | Lee de múltiples fuentes con orden de precedencia definido |
| "SpEL es lo mismo que property placeholders ${}" | `${}` resuelve propiedades; `#{}` evalúa expresiones SpEL — son mecanismos distintos |

---

## 11. Ejercicios

### Ejercicio 1: Configuración de Correo

Crear un `@ConfigurationProperties` para configurar un servidor de correo con:
- Host, puerto, usuario, contraseña
- TLS habilitado (boolean)
- Tiempo máximo de conexión
- Validaciones (`@NotBlank`, `@Min`, etc.)

### Ejercicio 2: Environment Condicional

Crear un servicio que:
- Inyecte `Environment`
- Tenga un método que retorne configuración diferente según el perfil activo
- Use `acceptsProfiles()` para determinar si es producción o desarrollo

### Ejercicio 3: SpEL Avanzado

Usar `@Value` con SpEL para:
- Obtener la versión de Java del sistema
- Calcular el doble de una propiedad numérica
- Obtener un valor condicional basado en una propiedad booleana

---

## 12. FAQ

**P: ¿Cuál es el orden de precedencia de las fuentes de propiedades?**
R: Argumentos CLI > variables de entorno > application-{profile}.yml > application.yml > valores por defecto.

**P: ¿Puedo inyectar @Value en un constructor?**
R: Sí, y es la forma recomendada. Los campos pueden ser `final`.

**P: ¿@ConfigurationProperties con record requiere setters?**
R: No. Los records usan constructor binding automáticamente.

**P: ¿Puedo recargar propiedades en caliente?**
R: Con Spring Cloud Config y `@RefreshScope`, sí. Sin Spring Cloud, requiere reiniciar.

---

## Checklist de Aprendizaje

- [ ] Entender la diferencia entre BeanFactory y ApplicationContext
- [ ] Usar `@Value` para inyectar propiedades simples
- [ ] Manejar valores por defecto con `${prop:default}`
- [ ] Usar SpEL con `#{}` para expresiones dinámicas
- [ ] Crear `@ConfigurationProperties` con records
- [ ] Validar propiedades con Bean Validation
- [ ] Acceder al `Environment` programáticamente
- [ ] Conocer el orden de precedencia de fuentes de propiedades

---

> **Anterior:** [03 - Bean Lifecycle](./03-bean-lifecycle.md) · **Siguiente:** [05 - Profiles y Eventos](./05-profiles-eventos.md)
