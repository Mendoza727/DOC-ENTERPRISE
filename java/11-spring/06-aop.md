# 06 — Programación Orientada a Aspectos (AOP)

> **Spring Framework 6.x · Java 21**
> AOP con Spring: aspectos, advices, pointcuts, join points y proxies.

---

## Tabla de Contenidos

1. [¿Qué es AOP?](#1-qué-es-aop)
2. [Conceptos fundamentales](#2-conceptos-fundamentales)
3. [@Aspect y configuración](#3-aspect-y-configuración)
4. [@Before](#4-before)
5. [@After, @AfterReturning, @AfterThrowing](#5-after-afterreturning-afterthrowing)
6. [@Around](#6-around)
7. [Pointcut expressions](#7-pointcut-expressions)
8. [Proxies en Spring](#8-proxies-en-spring)
9. [Casos de uso empresariales](#9-casos-de-uso-empresariales)
10. [Errores comunes en entrevistas](#10-errores-comunes-en-entrevistas)
11. [Ejercicios](#11-ejercicios)
12. [FAQ](#12-faq)

---

## 1. ¿Qué es AOP?

**Aspect-Oriented Programming (AOP)** permite separar las **preocupaciones transversales** (cross-cutting concerns) del código de negocio.

```mermaid
graph TB
    subgraph "Sin AOP — código mezclado"
        A1["PedidoService.crear()"]
        A1 --> L1["log.info('Iniciando...')"]
        L1 --> S1["verificarSeguridad()"]
        S1 --> T1["iniciarTransaccion()"]
        T1 --> N1["// LÓGICA DE NEGOCIO"]
        N1 --> T2["commitTransaccion()"]
        T2 --> M1["registrarMetrica()"]
        M1 --> L2["log.info('Completado')"]
    end

    subgraph "Con AOP — separación limpia"
        A2["PedidoService.crear()"]
        A2 --> N2["// SOLO LÓGICA DE NEGOCIO"]

        ASP["Aspectos (automáticos)"]
        ASP -.-> LOG["Logging"]
        ASP -.-> SEC["Seguridad"]
        ASP -.-> TX["Transacciones"]
        ASP -.-> MET["Métricas"]
    end

    style N1 fill:#4CAF50,color:#fff
    style N2 fill:#4CAF50,color:#fff
    style ASP fill:#FF9800,color:#fff
```

### Preocupaciones transversales comunes

| Preocupación | Ejemplo |
|-------------|---------|
| **Logging** | Registrar entrada/salida de métodos |
| **Seguridad** | Verificar permisos antes de ejecutar |
| **Transacciones** | `@Transactional` (usa AOP internamente) |
| **Caché** | `@Cacheable` (usa AOP internamente) |
| **Auditoría** | Registrar quién hizo qué y cuándo |
| **Métricas** | Medir tiempo de ejecución |
| **Reintentos** | `@Retryable` |
| **Validación** | Verificar parámetros |

---

## 2. Conceptos Fundamentales

```mermaid
graph LR
    subgraph "Terminología AOP"
        JP["Join Point<br/>(punto de ejecución)"]
        PC["Pointcut<br/>(selector de join points)"]
        AD["Advice<br/>(código a ejecutar)"]
        AS["Aspect<br/>(= Pointcut + Advice)"]
        WV["Weaving<br/>(tejido/inserción)"]
        TG["Target<br/>(objeto original)"]
        PX["Proxy<br/>(objeto envoltorio)"]
    end

    PC -->|"selecciona"| JP
    AD -->|"se ejecuta en"| JP
    AS -->|"contiene"| PC
    AS -->|"contiene"| AD
    WV -->|"aplica aspectos al"| TG
    WV -->|"crea"| PX
```

| Concepto | Definición | Ejemplo |
|----------|-----------|---------|
| **Join Point** | Punto en la ejecución donde se puede insertar un aspecto | Ejecución de un método |
| **Pointcut** | Expresión que selecciona join points | `execution(* com.empresa.service.*.*(..))` |
| **Advice** | Código que se ejecuta en un join point | Método con `@Before`, `@After`, `@Around` |
| **Aspect** | Módulo que combina pointcuts y advices | Clase con `@Aspect` |
| **Target** | Objeto original al que se aplica el aspecto | `PedidoService` |
| **Proxy** | Objeto que envuelve al target e intercepta llamadas | Proxy JDK o CGLIB |
| **Weaving** | Proceso de aplicar aspectos al target | En tiempo de ejecución (Spring) |

---

## 3. @Aspect y Configuración

### Dependencia Maven

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

### Habilitar AOP

```java
@Configuration
@EnableAspectJAutoProxy // Spring Boot lo habilita automáticamente
public class AopConfig {
}
```

### Estructura de un aspecto

```java
/**
 * Aspecto de logging para la capa de servicios.
 * Registra automáticamente la entrada y salida de cada método de servicio.
 */
@Aspect
@Component // Un aspecto DEBE ser un bean de Spring
@Order(1)  // Orden de ejecución si hay múltiples aspectos
public class LoggingAspect {

    private static final Logger log = LoggerFactory.getLogger(LoggingAspect.class);

    // Pointcut reutilizable — selecciona todos los métodos de @Service
    @Pointcut("within(@org.springframework.stereotype.Service *)")
    public void serviceMethods() {
        // Método vacío — solo sirve como definición del pointcut
    }

    @Before("serviceMethods()")
    public void logAntes(JoinPoint joinPoint) {
        log.info("Ejecutando: {}.{}()",
                joinPoint.getTarget().getClass().getSimpleName(),
                joinPoint.getSignature().getName());
    }
}
```

---

## 4. @Before

Se ejecuta **antes** del método interceptado.

```java
@Aspect
@Component
public class ValidacionAspect {

    private static final Logger log = LoggerFactory.getLogger(ValidacionAspect.class);

    /**
     * Valida que los IDs no sean negativos antes de ejecutar métodos find*.
     */
    @Before("execution(* com.empresa.*.service.*.find*(Long, ..)) && args(id, ..)")
    public void validarId(JoinPoint joinPoint, Long id) {
        if (id == null || id <= 0) {
            throw new IllegalArgumentException(
                    "ID inválido (%d) en %s.%s()".formatted(
                            id,
                            joinPoint.getTarget().getClass().getSimpleName(),
                            joinPoint.getSignature().getName()
                    ));
        }
        log.debug("ID {} validado para {}", id, joinPoint.getSignature().getName());
    }

    /**
     * Registra acceso a métodos sensibles antes de ejecutarlos.
     */
    @Before("@annotation(com.empresa.common.annotation.AccesoRestringido)")
    public void registrarAccesoSensible(JoinPoint joinPoint) {
        String usuario = SecurityContextHolder.getContext()
                .getAuthentication().getName();

        log.warn("ACCESO SENSIBLE: {} ejecutó {}.{}()",
                usuario,
                joinPoint.getTarget().getClass().getSimpleName(),
                joinPoint.getSignature().getName());
    }
}
```

---

## 5. @After, @AfterReturning, @AfterThrowing

```java
@Aspect
@Component
public class AuditoriaAspect {

    private static final Logger log = LoggerFactory.getLogger(AuditoriaAspect.class);
    private final AuditoriaRepository auditoriaRepository;

    public AuditoriaAspect(AuditoriaRepository auditoriaRepository) {
        this.auditoriaRepository = auditoriaRepository;
    }

    /**
     * @After — se ejecuta SIEMPRE después del método (éxito o excepción).
     * Equivale a un bloque finally.
     */
    @After("execution(* com.empresa.*.service.*.*(..))")
    public void despuesDeCualquierMetodo(JoinPoint joinPoint) {
        log.trace("Finalizado: {}.{}()",
                joinPoint.getTarget().getClass().getSimpleName(),
                joinPoint.getSignature().getName());
    }

    /**
     * @AfterReturning — se ejecuta solo si el método retorna exitosamente.
     * Tiene acceso al valor de retorno.
     */
    @AfterReturning(
            pointcut = "execution(* com.empresa.pedido.service.PedidoService.crear*(..))",
            returning = "resultado")
    public void despuesDeCrearPedido(JoinPoint joinPoint, PedidoResponse resultado) {
        auditoriaRepository.save(new RegistroAuditoria(
                "PEDIDO_CREADO",
                "Pedido #%d creado exitosamente. Total: %s".formatted(
                        resultado.id(), resultado.total()),
                obtenerUsuarioActual(),
                Instant.now()
        ));
    }

    /**
     * @AfterThrowing — se ejecuta solo si el método lanza una excepción.
     * Tiene acceso a la excepción.
     */
    @AfterThrowing(
            pointcut = "execution(* com.empresa.*.service.*.*(..))",
            throwing = "excepcion")
    public void despuesDeError(JoinPoint joinPoint, Exception excepcion) {
        log.error("ERROR en {}.{}(): {} - {}",
                joinPoint.getTarget().getClass().getSimpleName(),
                joinPoint.getSignature().getName(),
                excepcion.getClass().getSimpleName(),
                excepcion.getMessage());

        // Registrar el error en auditoría
        auditoriaRepository.save(new RegistroAuditoria(
                "ERROR",
                "%s.%s() lanzó %s: %s".formatted(
                        joinPoint.getTarget().getClass().getSimpleName(),
                        joinPoint.getSignature().getName(),
                        excepcion.getClass().getSimpleName(),
                        excepcion.getMessage()),
                obtenerUsuarioActual(),
                Instant.now()
        ));
    }

    private String obtenerUsuarioActual() {
        try {
            return SecurityContextHolder.getContext().getAuthentication().getName();
        } catch (Exception e) {
            return "SISTEMA";
        }
    }
}
```

---

## 6. @Around

El advice más poderoso: controla **completamente** la ejecución del método.

```java
@Aspect
@Component
public class RendimientoAspect {

    private static final Logger log = LoggerFactory.getLogger(RendimientoAspect.class);
    private final MeterRegistry meterRegistry;

    public RendimientoAspect(MeterRegistry meterRegistry) {
        this.meterRegistry = meterRegistry;
    }

    /**
     * Mide el tiempo de ejecución de TODOS los métodos de servicio.
     * ProceedingJoinPoint permite controlar si el método se ejecuta y cuándo.
     */
    @Around("within(@org.springframework.stereotype.Service *)")
    public Object medirTiempoEjecucion(ProceedingJoinPoint joinPoint) throws Throwable {
        String clase = joinPoint.getTarget().getClass().getSimpleName();
        String metodo = joinPoint.getSignature().getName();
        String nombreCompleto = clase + "." + metodo;

        long inicio = System.nanoTime();
        try {
            // proceed() ejecuta el método original
            Object resultado = joinPoint.proceed();

            long duracion = System.nanoTime() - inicio;
            double milisegundos = duracion / 1_000_000.0;

            // Registrar métrica
            meterRegistry.timer("service.execution",
                    "class", clase,
                    "method", metodo,
                    "status", "success"
            ).record(Duration.ofNanos(duracion));

            if (milisegundos > 1000) {
                log.warn("LENTO: {} tomó {:.2f} ms", nombreCompleto, milisegundos);
            } else {
                log.debug("{} completado en {:.2f} ms", nombreCompleto, milisegundos);
            }

            return resultado;

        } catch (Throwable t) {
            long duracion = System.nanoTime() - inicio;

            meterRegistry.timer("service.execution",
                    "class", clase,
                    "method", metodo,
                    "status", "error"
            ).record(Duration.ofNanos(duracion));

            log.error("{} falló después de {:.2f} ms: {}",
                    nombreCompleto, duracion / 1_000_000.0, t.getMessage());

            throw t; // Re-lanzar la excepción
        }
    }
}
```

### @Around con anotación personalizada

```java
// Anotación personalizada
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Reintentar {
    int intentos() default 3;
    long esperaMs() default 1000;
    Class<? extends Exception>[] excepciones() default {Exception.class};
}

// Aspecto que implementa el reintento
@Aspect
@Component
public class ReintentoAspect {

    private static final Logger log = LoggerFactory.getLogger(ReintentoAspect.class);

    @Around("@annotation(reintentar)")
    public Object reintentar(ProceedingJoinPoint joinPoint, Reintentar reintentar) throws Throwable {
        int maxIntentos = reintentar.intentos();
        long esperaMs = reintentar.esperaMs();
        Class<? extends Exception>[] excepciones = reintentar.excepciones();

        Exception ultimaExcepcion = null;

        for (int intento = 1; intento <= maxIntentos; intento++) {
            try {
                return joinPoint.proceed();
            } catch (Exception e) {
                // Verificar si la excepción es reintentable
                boolean reintentable = false;
                for (Class<? extends Exception> tipo : excepciones) {
                    if (tipo.isInstance(e)) {
                        reintentable = true;
                        break;
                    }
                }

                if (!reintentable) {
                    throw e; // No reintentable — propagar inmediatamente
                }

                ultimaExcepcion = e;
                log.warn("Intento {}/{} falló para {}: {}. Reintentando en {} ms...",
                        intento, maxIntentos,
                        joinPoint.getSignature().toShortString(),
                        e.getMessage(), esperaMs);

                if (intento < maxIntentos) {
                    Thread.sleep(esperaMs);
                    esperaMs *= 2; // Backoff exponencial
                }
            }
        }

        log.error("Todos los {} intentos fallaron para {}",
                maxIntentos, joinPoint.getSignature().toShortString());
        throw ultimaExcepcion;
    }
}

// Uso
@Service
public class PagoService {

    @Reintentar(intentos = 3, esperaMs = 500, excepciones = {TimeoutException.class, IOException.class})
    public ResultadoPago procesarPago(OrdenPago orden) {
        // Si falla por timeout, se reintenta hasta 3 veces
        return pasarelaPago.procesar(orden);
    }
}
```

---

## 7. Pointcut Expressions

### Sintaxis de execution

```
execution(modificadores? tipo-retorno patron-clase?.patron-metodo(patron-parametros) excepciones?)
```

### Ejemplos comunes

```java
@Aspect
@Component
public class PointcutEjemplos {

    // --- execution() — por firma del método ---

    // Todos los métodos públicos
    @Pointcut("execution(public * *(..))")
    public void todosLosPublicos() {}

    // Métodos que retornan void en cualquier Service
    @Pointcut("execution(void com.empresa.*.service.*.*(..))")
    public void voidEnServices() {}

    // Métodos que empiezan con "find" y reciben un Long
    @Pointcut("execution(* com.empresa..*.find*(Long))")
    public void findPorId() {}

    // Métodos con cualquier número de parámetros
    @Pointcut("execution(* com.empresa.pedido.service.PedidoService.*(..))")
    public void todoPedidoService() {}

    // --- within() — por tipo/paquete ---

    // Todos los métodos de clases en el paquete service
    @Pointcut("within(com.empresa.*.service.*)")
    public void enServices() {}

    // Todos los métodos de subpaquetes también
    @Pointcut("within(com.empresa..*)")
    public void enTodaLaApp() {}

    // --- @within() — por anotación de clase ---

    // Clases anotadas con @Service
    @Pointcut("@within(org.springframework.stereotype.Service)")
    public void clasesService() {}

    // Clases anotadas con @RestController
    @Pointcut("@within(org.springframework.web.bind.annotation.RestController)")
    public void clasesRestController() {}

    // --- @annotation() — por anotación de método ---

    // Métodos anotados con @Transactional
    @Pointcut("@annotation(org.springframework.transaction.annotation.Transactional)")
    public void metodosTransaccionales() {}

    // Métodos con anotación personalizada
    @Pointcut("@annotation(com.empresa.common.annotation.Auditable)")
    public void metodosAuditables() {}

    // --- args() — por tipo de argumento ---

    // Métodos que reciben un String como primer argumento
    @Pointcut("args(String, ..)")
    public void primerArgString() {}

    // --- bean() — por nombre de bean (Spring específico) ---

    // Bean específico por nombre
    @Pointcut("bean(pedidoService)")
    public void beanPedidoService() {}

    // Beans que terminan en "Service"
    @Pointcut("bean(*Service)")
    public void todosLosServices() {}

    // --- Combinaciones con operadores lógicos ---

    // AND — ambas condiciones
    @Pointcut("enServices() && metodosTransaccionales()")
    public void servicesTransaccionales() {}

    // OR — cualquiera de las condiciones
    @Pointcut("clasesService() || clasesRestController()")
    public void serviceOController() {}

    // NOT — negación
    @Pointcut("enServices() && !execution(* *.get*(..))")
    public void servicesExceptoGetters() {}
}
```

---

## 8. Proxies en Spring

Spring usa **proxies** para implementar AOP. Los proxies interceptan las llamadas y ejecutan los advices.

```mermaid
graph LR
    CL["Cliente"] -->|"llama"| PX["Proxy<br/>(interceptor)"]
    PX -->|"@Before"| B["Advice Before"]
    PX -->|"ejecuta"| TG["Target<br/>(PedidoService real)"]
    TG -->|"retorna"| PX
    PX -->|"@AfterReturning"| A["Advice After"]
    PX -->|"retorna resultado"| CL

    style PX fill:#FF9800,color:#fff
    style TG fill:#4CAF50,color:#fff
```

### JDK Dynamic Proxy vs CGLIB

| Aspecto | JDK Dynamic Proxy | CGLIB |
|---------|-------------------|-------|
| **Requisito** | La clase debe implementar una interfaz | No necesita interfaz |
| **Mecanismo** | Implementa la interfaz dinámicamente | Crea subclase (herencia) |
| **Restricción** | Solo intercepta métodos de la interfaz | No intercepta métodos `final` |
| **Rendimiento** | Ligeramente más rápido en creación | Ligeramente más rápido en ejecución |
| **Spring Boot default** | No | **Sí** (CGLIB por defecto) |

```java
// Forzar tipo de proxy
@EnableAspectJAutoProxy(proxyTargetClass = true)  // CGLIB (default en Boot)
@EnableAspectJAutoProxy(proxyTargetClass = false) // JDK si hay interfaz
```

### Limitación importante: self-invocation

```java
@Service
public class PedidoService {

    @Transactional // Usa AOP
    public void crear(Pedido pedido) {
        // ... crear pedido ...
        this.notificar(pedido); // PROBLEMA: llamada interna NO pasa por el proxy
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void notificar(Pedido pedido) {
        // @Transactional NO se aplica aquí porque no pasó por el proxy
    }
}

// SOLUCIÓN: inyectar el proxy a sí mismo
@Service
public class PedidoService {

    @Lazy
    private final PedidoService self; // Proxy de sí mismo

    public PedidoService(@Lazy PedidoService self) {
        this.self = self;
    }

    @Transactional
    public void crear(Pedido pedido) {
        // ... crear pedido ...
        self.notificar(pedido); // Pasa por el proxy — AOP funciona
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void notificar(Pedido pedido) {
        // @Transactional SÍ se aplica
    }
}
```

---

## 9. Casos de Uso Empresariales

### Aspecto de rate limiting

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface RateLimit {
    int maxLlamadas() default 100;
    int periodoSegundos() default 60;
}

@Aspect
@Component
public class RateLimitAspect {

    private final Map<String, Deque<Instant>> contadores = new ConcurrentHashMap<>();

    @Around("@annotation(rateLimit)")
    public Object aplicarRateLimit(ProceedingJoinPoint joinPoint, RateLimit rateLimit) throws Throwable {
        String clave = joinPoint.getSignature().toShortString();
        Deque<Instant> llamadas = contadores.computeIfAbsent(clave, k -> new ConcurrentLinkedDeque<>());

        Instant ahora = Instant.now();
        Instant limite = ahora.minusSeconds(rateLimit.periodoSegundos());

        // Limpiar llamadas antiguas
        while (!llamadas.isEmpty() && llamadas.peekFirst().isBefore(limite)) {
            llamadas.pollFirst();
        }

        if (llamadas.size() >= rateLimit.maxLlamadas()) {
            throw new RateLimitExceededException(
                    "Rate limit excedido: %d llamadas en %d segundos para %s".formatted(
                            rateLimit.maxLlamadas(), rateLimit.periodoSegundos(), clave));
        }

        llamadas.addLast(ahora);
        return joinPoint.proceed();
    }
}

// Uso
@RestController
@RequestMapping("/api/v1/busqueda")
public class BusquedaController {

    @GetMapping
    @RateLimit(maxLlamadas = 30, periodoSegundos = 60)
    public List<ResultadoBusqueda> buscar(@RequestParam String query) {
        return busquedaService.buscar(query);
    }
}
```

### Aspecto de caché de método

```java
@Aspect
@Component
public class LogMethodCacheAspect {

    @Around("@annotation(org.springframework.cache.annotation.Cacheable)")
    public Object logCache(ProceedingJoinPoint joinPoint) throws Throwable {
        String metodo = joinPoint.getSignature().toShortString();
        Object[] args = joinPoint.getArgs();

        long inicio = System.nanoTime();
        Object resultado = joinPoint.proceed();
        double ms = (System.nanoTime() - inicio) / 1_000_000.0;

        // Si la ejecución fue muy rápida, probablemente fue cache hit
        if (ms < 1.0) {
            log.debug("CACHE HIT: {} con args {} ({:.3f} ms)", metodo, Arrays.toString(args), ms);
        } else {
            log.debug("CACHE MISS: {} con args {} ({:.2f} ms)", metodo, Arrays.toString(args), ms);
        }

        return resultado;
    }
}
```

---

## 10. Errores Comunes en Entrevistas

| Error | Realidad |
|-------|---------|
| "AOP modifica el bytecode original" | Spring AOP usa **proxies** en runtime, NO modifica bytecode (a diferencia de AspectJ nativo) |
| "AOP intercepta llamadas internas (this.método())" | No — las llamadas internas no pasan por el proxy. Es la limitación de **self-invocation** |
| "@Around debe llamar a proceed()" | Sí — si no llamas a `proceed()`, el método original **no se ejecuta** |
| "AOP funciona con métodos privados" | No — Spring AOP solo intercepta métodos **públicos** (o protected con CGLIB) |
| "@Transactional no usa AOP" | Sí lo usa — `@Transactional` se implementa internamente con un aspecto que gestiona la transacción |
| "Los pointcuts se evalúan en cada llamada" | Spring cachea las evaluaciones de pointcuts para rendimiento |

---

## 11. Ejercicios

### Ejercicio 1: Aspecto de Logging

Crear un aspecto que:
- Registre el nombre del método, los argumentos y el resultado para todos los `@Service`
- Mida el tiempo de ejecución
- Registre errores con stack trace completo

### Ejercicio 2: Anotación @Auditable

Crear:
- Anotación `@Auditable` con campo `accion` (String)
- Aspecto que intercepte métodos con `@Auditable`
- Registre usuario, acción, argumentos y timestamp en una tabla de auditoría

### Ejercicio 3: Rate Limiter por Usuario

Extender el `RateLimitAspect` para que el límite sea **por usuario** (no por método global). Usar `SecurityContextHolder` para obtener el usuario.

---

## 12. FAQ

**P: ¿Spring AOP o AspectJ nativo?**
R: Spring AOP cubre el 90% de los casos. Usa AspectJ nativo solo si necesitas interceptar métodos privados, constructores o campo access.

**P: ¿Los aspectos afectan el rendimiento?**
R: Mínimamente. La creación del proxy tiene costo, pero una vez creado, la sobrecarga por invocación es de nanosegundos.

**P: ¿Puedo aplicar múltiples aspectos al mismo método?**
R: Sí. Usa `@Order(n)` para controlar el orden. El aspecto con menor número se ejecuta primero.

**P: ¿AOP funciona con Kotlin?**
R: Sí, pero las clases Kotlin son `final` por defecto. Usa el plugin `kotlin-spring` para hacerlas open automáticamente.

---

## Checklist de Aprendizaje

- [ ] Entender qué es AOP y por qué se usa
- [ ] Conocer la terminología: join point, pointcut, advice, aspect, proxy
- [ ] Crear aspectos con `@Aspect` y `@Component`
- [ ] Usar `@Before`, `@After`, `@AfterReturning`, `@AfterThrowing`
- [ ] Usar `@Around` con `ProceedingJoinPoint`
- [ ] Escribir pointcut expressions con `execution()`, `within()`, `@annotation()`
- [ ] Entender la limitación de self-invocation
- [ ] Conocer la diferencia entre JDK Proxy y CGLIB
- [ ] Crear anotaciones personalizadas con aspectos

---

> **Anterior:** [05 - Profiles y Eventos](./05-profiles-eventos.md) · **Siguiente:** [07 - Scheduling, Async y Caching](./07-scheduling-async-caching.md)
