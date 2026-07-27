# 01 - JVM y Gestion de Memoria

## Arquitectura de la JVM

```mermaid
graph TD
    subgraph "JVM"
        subgraph "Class Loader Subsystem"
            CL[Class Loader]
        end

        subgraph "Runtime Data Areas"
            H[Heap]
            S[Stack por Thread]
            MA[Metaspace]
            PC[Program Counter]
            NS[Native Stack]
        end

        subgraph "Execution Engine"
            INT[Interpreter]
            JIT[JIT Compiler]
            GC[Garbage Collector]
        end
    end

    CL --> H
    CL --> MA
    INT --> S
    JIT --> S
    GC --> H

    style H fill:#f44336,color:#fff
    style GC fill:#FF9800,color:#fff
    style JIT fill:#4CAF50,color:#fff
```

## Modelo de Memoria

### Heap (Memoria Principal)

```mermaid
graph LR
    subgraph "Heap"
        subgraph "Young Generation"
            E[Eden]
            S0[Survivor 0]
            S1[Survivor 1]
        end

        subgraph "Old Generation"
            O[Tenured]
        end
    end

    subgraph "Non-Heap"
        M[Metaspace]
        CC[Code Cache]
    end

    E -->|Minor GC| S0
    S0 -->|Promueve| S1
    S1 -->|Promueve| O
    O -->|Major GC| O

    style E fill:#4CAF50,color:#fff
    style O fill:#f44336,color:#fff
    style M fill:#2196F3,color:#fff
```

### Ciclo de Vida de un Objeto

| Etapa | Ubicacion | Descripcion |
|-------|-----------|-------------|
| 1. Creacion | Eden | `new Object()` - se asigna en Eden |
| 2. Sobrevive Minor GC | Survivor | Se copia a Survivor si aun tiene referencias |
| 3. Envejecimiento | Survivor | Se mueve entre S0 y S1 en cada Minor GC |
| 4. Promocion | Old Gen | Despues de N ciclos (default 15), se promueve |
| 5. Recoleccion | - | Major GC limpia Old Gen si no hay referencias |

## Configuracion de Memoria JVM

```bash
# Configuracion basica de memoria
java -Xms512m \          # Tamano inicial del heap
     -Xmx2g \            # Tamano maximo del heap
     -XX:MetaspaceSize=128m \  # Tamano inicial de Metaspace
     -XX:MaxMetaspaceSize=256m \ # Tamano maximo de Metaspace
     -jar app.jar

# Configuracion para Spring Boot en produccion
java -Xms1g -Xmx1g \    # Min = Max para evitar redimensionamiento
     -XX:+UseG1GC \      # Garbage Collector G1 (default en Java 21)
     -XX:MaxGCPauseMillis=200 \ # Pausa maxima deseada de GC
     -XX:+HeapDumpOnOutOfMemoryError \ # Dump en OOM
     -XX:HeapDumpPath=/tmp/heapdump.hprof \
     -jar app.jar
```

## Configuracion en Spring Boot

```yaml
# application.yml - Configuracion de rendimiento
spring:
  jpa:
    properties:
      hibernate:
        # Connection pooling con HikariCP (default en Spring Boot)
        jdbc:
          batch_size: 25              # Batch inserts/updates
          fetch_size: 100             # Fetch size para queries
        order_inserts: true           # Ordenar inserts para batching
        order_updates: true
        generate_statistics: true     # Estadisticas de Hibernate (dev only)

  datasource:
    hikari:
      maximum-pool-size: 10          # Conexiones maximas
      minimum-idle: 5                # Conexiones minimas
      connection-timeout: 20000      # Timeout de conexion (ms)
      idle-timeout: 300000           # Tiempo idle antes de cerrar
      max-lifetime: 1200000          # Vida maxima de una conexion

# Actuator para metricas de memoria
management:
  endpoints:
    web:
      exposure:
        include: health,metrics,prometheus
```

## Garbage Collectors en Java 21

| GC | Flag | Uso Ideal | Pausa | Throughput |
|----|------|-----------|-------|------------|
| **G1GC** | `-XX:+UseG1GC` | General (default) | Media | Alto |
| **ZGC** | `-XX:+UseZGC` | Latencia ultra-baja | < 1ms | Medio |
| **Shenandoah** | `-XX:+UseShenandoahGC` | Baja latencia | Baja | Medio |
| **Parallel GC** | `-XX:+UseParallelGC` | Throughput maximo | Alta | Muy Alto |
| **Serial GC** | `-XX:+UseSerialGC` | Containers pequenos | Alta | Bajo |

### Cuando Usar Cada GC

```mermaid
graph TD
    Q1{Latencia critica < 10ms?}
    Q1 -->|Si| R1[ZGC o Shenandoah]
    Q1 -->|No| Q2{Throughput es prioridad?}
    Q2 -->|Si| R2[Parallel GC]
    Q2 -->|No| Q3{Heap > 4GB?}
    Q3 -->|Si| R3[G1GC]
    Q3 -->|No| Q4{Container < 512MB?}
    Q4 -->|Si| R4[Serial GC]
    Q4 -->|No| R5[G1GC - default]

    style R1 fill:#4CAF50,color:#fff
    style R5 fill:#2196F3,color:#fff
```

### Configuracion de ZGC (Java 21)

```bash
# ZGC para latencia ultra-baja
java -XX:+UseZGC \
     -XX:+ZGenerational \     # ZGC generacional (Java 21, recomendado)
     -Xms4g -Xmx4g \
     -jar app.jar

# Monitorear GC
java -Xlog:gc*:file=gc.log:time,level,tags \
     -jar app.jar
```

## Memory Leaks

### Causas Comunes

```java
// 1. LEAK: Colecciones estaticas que crecen sin limite
public class CacheService {
    // MALO: HashMap estatico que nunca se limpia
    private static final Map<String, Object> cache = new HashMap<>();

    public void agregar(String key, Object value) {
        cache.put(key, value); // Crece indefinidamente -> OOM
    }

    // BIEN: Usar cache con limite y expiracion
    private final Cache<String, Object> cache = Caffeine.newBuilder()
        .maximumSize(10_000)           // Maximo 10,000 entradas
        .expireAfterWrite(Duration.ofMinutes(30)) // Expira en 30 min
        .build();
}

// 2. LEAK: Listeners no removidos
public class EventoService {
    private final List<EventListener> listeners = new ArrayList<>();

    public void registrar(EventListener listener) {
        listeners.add(listener); // Si nunca se remueve = leak
    }

    // BIEN: Usar WeakReference o remover explicitamente
    public void desregistrar(EventListener listener) {
        listeners.remove(listener);
    }
}

// 3. LEAK: Conexiones no cerradas
public class DataService {
    // MALO: Conexion que nunca se cierra
    public String leerDato() {
        Connection conn = dataSource.getConnection();
        // Si hay excepcion, la conexion no se cierra
        Statement stmt = conn.createStatement();
        ResultSet rs = stmt.executeQuery("SELECT ...");
        // ...
    }

    // BIEN: try-with-resources (auto-close)
    public String leerDato() {
        try (Connection conn = dataSource.getConnection();
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery("SELECT ...")) {
            // La conexion se cierra automaticamente
            return rs.getString(1);
        } catch (SQLException e) {
            throw new DataAccessException("Error leyendo datos", e);
        }
    }
}

// 4. LEAK: Strings internalizados excesivamente
// MALO: intern() de strings dinamicos
String key = inputUsuario.intern(); // Llena el String Pool (Metaspace)

// 5. LEAK: ThreadLocal sin limpiar
public class RequestContext {
    // MALO: Sin limpiar al final del request
    private static final ThreadLocal<UserInfo> context = new ThreadLocal<>();

    public static void set(UserInfo info) { context.set(info); }
    public static UserInfo get() { return context.get(); }

    // IMPORTANTE: Limpiar siempre (especialmente en thread pools)
    public static void clear() { context.remove(); }
}

// Filtro que limpia el ThreadLocal
@Component
public class RequestContextFilter implements Filter {
    @Override
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
            throws IOException, ServletException {
        try {
            RequestContext.set(extractUserInfo(req));
            chain.doFilter(req, res);
        } finally {
            RequestContext.clear(); // SIEMPRE limpiar
        }
    }
}
```

## Analisis de Heap Dump

```bash
# Generar heap dump manualmente
jmap -dump:format=b,file=heapdump.hprof <PID>

# Generar heap dump automatico en OOM
java -XX:+HeapDumpOnOutOfMemoryError \
     -XX:HeapDumpPath=/var/dumps/ \
     -jar app.jar

# Analizar con jhat (basico)
jhat heapdump.hprof

# Herramientas recomendadas para analisis:
# - Eclipse MAT (Memory Analyzer Tool)
# - VisualVM
# - IntelliJ Profiler
```

## Metricas de Memoria con Micrometer

```java
// Exponer metricas de memoria via Actuator/Prometheus
@Component
public class MemoriaMetrics {

    private final MeterRegistry meterRegistry;

    public MemoriaMetrics(MeterRegistry meterRegistry) {
        this.meterRegistry = meterRegistry;

        // Metricas custom de memoria
        Gauge.builder("app.cache.size", cache, Cache::estimatedSize)
            .description("Tamano actual del cache")
            .register(meterRegistry);
    }
}
```

```bash
# Endpoints utiles de Actuator
# GET /actuator/metrics/jvm.memory.used
# GET /actuator/metrics/jvm.memory.max
# GET /actuator/metrics/jvm.gc.pause
# GET /actuator/metrics/jvm.gc.memory.allocated
# GET /actuator/metrics/hikaricp.connections.active
```

## Tabla de Tamanos de Tipos

| Tipo | Bytes | Notas |
|------|-------|-------|
| boolean | 1 | En arrays, puede ser 1 byte por elemento |
| byte | 1 | |
| char | 2 | UTF-16 |
| short | 2 | |
| int | 4 | |
| float | 4 | |
| long | 8 | |
| double | 8 | |
| Object header | 12-16 | 12 con compressed oops, 16 sin |
| Reference | 4-8 | 4 con compressed oops |

## Checklist de Gestion de Memoria

- [ ] Configurar Xms = Xmx en produccion
- [ ] Elegir el GC adecuado segun el caso de uso
- [ ] Habilitar HeapDumpOnOutOfMemoryError
- [ ] Usar try-with-resources para recursos
- [ ] Limpiar ThreadLocals despues de su uso
- [ ] Limitar el tamano de caches
- [ ] Monitorear metricas JVM en produccion
- [ ] Conocer el baseline de memoria de la aplicacion

## Errores Comunes

1. **No configurar Xmx** - La JVM usara 1/4 de la RAM disponible por defecto
2. **Xms != Xmx en produccion** - Causa redimensionamiento y pausas
3. **Ignorar GC logs** - Son la primera herramienta de diagnostico
4. **No cerrar recursos** - Conexiones, streams, etc.
5. **Cache sin limites** - Eventualmente causa OOM

## Ejercicios

1. Configurar una aplicacion Spring Boot con G1GC y analizar GC logs
2. Generar un heap dump y analizarlo con Eclipse MAT
3. Detectar y corregir un memory leak intencional
4. Comparar G1GC vs ZGC en una aplicacion con alta carga

## Links

- [JVM Memory Model](https://docs.oracle.com/en/java/javase/21/vm/garbage-collection-tuning.html)
- [G1GC Tuning](https://docs.oracle.com/en/java/javase/21/gctuning/)
- [ZGC - OpenJDK](https://wiki.openjdk.org/display/zgc)
