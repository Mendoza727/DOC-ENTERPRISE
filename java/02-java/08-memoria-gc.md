# 08 - Java Memory Model y Garbage Collection

## Explicacion Teorica

El **Java Memory Model (JMM)** define como los threads interactuan a traves de la memoria y que comportamientos son permitidos en programas concurrentes. El **Garbage Collector (GC)** es el subsistema de la JVM que automaticamente libera memoria de objetos que ya no son referenciados.

```mermaid
graph TD
    subgraph "Memoria por Thread"
        T1S[Stack Thread 1]
        T2S[Stack Thread 2]
        T1S --> |frames| LV1[Variables Locales]
        T2S --> |frames| LV2[Variables Locales]
    end

    subgraph "Memoria Compartida"
        H[Heap]
        H --> YG[Young Generation]
        H --> OG[Old Generation]
        YG --> Eden
        YG --> S0[Survivor 0]
        YG --> S1[Survivor 1]
    end

    subgraph "Non-Heap"
        MS[Metaspace]
        CC[Code Cache]
        DS[Direct Memory]
    end

    T1S -.->|referencias| H
    T2S -.->|referencias| H

    style H fill:#f44336,color:#fff
    style MS fill:#2196F3,color:#fff
```

## Java Memory Model (JMM)

### Happens-Before

La relacion **happens-before** garantiza visibilidad de cambios entre threads:

```java
// 1. Program Order: dentro del mismo thread, instrucciones en orden
int a = 1;     // happens-before
int b = a + 1; // esta linea

// 2. Monitor Lock: unlock happens-before proximo lock
synchronized(lock) {
    sharedVar = 42; // visible para el proximo thread que tome el lock
}

// 3. Volatile: write happens-before read posterior
private volatile boolean running = true;
// Thread 1: running = false;  --> happens-before
// Thread 2: if (running) ...  --> ve el cambio

// 4. Thread Start: thread.start() happens-before cualquier accion en el thread
// 5. Thread Join: acciones del thread happens-before join() retorna
```

### Volatile vs Synchronized

```java
// volatile: visibilidad, NO atomicidad
private volatile int counter = 0;
counter++; // NO es atomico! (read-increment-write)

// synchronized: visibilidad + atomicidad + exclusion mutua
synchronized(this) {
    counter++; // Atomico
}

// AtomicInteger: visibilidad + atomicidad sin lock
private final AtomicInteger counter = new AtomicInteger(0);
counter.incrementAndGet(); // Atomico sin bloqueo
```

## Stack vs Heap

| Aspecto | Stack | Heap |
|---------|-------|------|
| Almacena | Primitivos, referencias locales, frames | Objetos, arrays |
| Tamano | Fijo por thread (-Xss, default 512K-1M) | Configurable (-Xms/-Xmx) |
| Velocidad | Muy rapida (LIFO) | Mas lenta (GC) |
| Thread-safety | Privado por thread | Compartido |
| Limpieza | Automatica al salir del scope | Garbage Collector |
| Error | StackOverflowError | OutOfMemoryError |

## Garbage Collectors en Java 21

### Comparativa

| GC | Pausa Maxima | Throughput | Heap Recomendado | Uso Ideal |
|----|-------------|------------|------------------|-----------|
| **G1GC** (default) | 200ms configurable | Alto | 4GB-64GB | General purpose |
| **ZGC** | < 1ms | Medio-Alto | 8GB-16TB | Latencia critica |
| **Shenandoah** | < 10ms | Medio | 4GB-256GB | Baja latencia |
| **Parallel GC** | Segundos | Muy Alto | Cualquiera | Batch processing |
| **Serial GC** | Segundos | Bajo | < 256MB | Containers minimos |

### Algoritmo de G1GC

```mermaid
graph LR
    subgraph "G1 Regions"
        E1[Eden] --> |Minor GC| S[Survivor]
        E2[Eden] --> |Minor GC| S
        S --> |Promotion| O[Old]
        O --> |Mixed GC| F[Free]
        H[Humongous] --> |Full GC| F
    end

    style E1 fill:#4CAF50,color:#fff
    style E2 fill:#4CAF50,color:#fff
    style S fill:#FFC107,color:#000
    style O fill:#f44336,color:#fff
    style H fill:#9C27B0,color:#fff
```

### Configuracion de GC

```bash
# G1GC (default en Java 21) - General purpose
java -XX:+UseG1GC \
     -XX:MaxGCPauseMillis=200 \
     -XX:G1HeapRegionSize=16m \
     -Xms2g -Xmx2g \
     -jar app.jar

# ZGC Generacional (Java 21) - Ultra-baja latencia
java -XX:+UseZGC \
     -XX:+ZGenerational \
     -Xms4g -Xmx4g \
     -jar app.jar

# Parallel GC - Maximo throughput (batch jobs)
java -XX:+UseParallelGC \
     -XX:ParallelGCThreads=8 \
     -Xms4g -Xmx4g \
     -jar app.jar

# GC Logging (diagnostico)
java -Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=10m \
     -jar app.jar
```

## Arbol de Decision - Elegir GC

```mermaid
graph TD
    Q1{Requisito principal?}
    Q1 -->|Latencia < 10ms| ZGC[ZGC Generacional]
    Q1 -->|Throughput maximo| PGC[Parallel GC]
    Q1 -->|Balance general| Q2{Tamano del Heap?}

    Q2 -->|< 512MB| SGC[Serial GC]
    Q2 -->|512MB - 4GB| G1[G1GC]
    Q2 -->|> 4GB| Q3{Latencia importa?}

    Q3 -->|Si < 50ms| ZGC2[ZGC]
    Q3 -->|No tanto| G1B[G1GC tuned]

    style ZGC fill:#4CAF50,color:#fff
    style G1 fill:#2196F3,color:#fff
    style PGC fill:#FF9800,color:#fff
```

## Memory Leaks - Deteccion y Prevencion

```java
// CAUSA 1: Colecciones estaticas sin limite
public class LeakyCache {
    // MAL - crece indefinidamente
    private static final Map<String, byte[]> cache = new HashMap<>();

    // BIEN - con limite y expiracion (Caffeine)
    private static final Cache<String, byte[]> cache = Caffeine.newBuilder()
        .maximumSize(1000)
        .expireAfterWrite(Duration.ofMinutes(10))
        .build();
}

// CAUSA 2: Listeners no desregistrados
public class EventBus {
    private final List<WeakReference<EventListener>> listeners = new ArrayList<>();

    public void register(EventListener listener) {
        listeners.add(new WeakReference<>(listener));
    }
}

// CAUSA 3: ThreadLocal sin limpiar (critico en thread pools)
public class RequestScope {
    private static final ThreadLocal<Map<String, Object>> context = new ThreadLocal<>();

    public static void init() { context.set(new HashMap<>()); }
    public static void clear() { context.remove(); } // OBLIGATORIO en finally

    // En Spring Boot usar @RequestScope o implementar Filter
}

// CAUSA 4: Conexiones no cerradas
// SIEMPRE usar try-with-resources
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement(sql);
     ResultSet rs = ps.executeQuery()) {
    // procesar resultados
}

// CAUSA 5: Strings internalizados de input del usuario
// NUNCA hacer: userInput.intern()
```

## Herramientas de Diagnostico

```bash
# Ver procesos Java
jps -lv

# Heap dump manual
jmap -dump:format=b,file=heap.hprof <PID>

# Heap dump automatico en OOM
java -XX:+HeapDumpOnOutOfMemoryError \
     -XX:HeapDumpPath=/var/dumps/ \
     -jar app.jar

# Estadisticas de GC en vivo
jstat -gcutil <PID> 1000

# Thread dump (deadlock detection)
jstack <PID> > threads.txt

# Flight Recorder (profiling en produccion)
java -XX:+FlightRecorder \
     -XX:StartFlightRecording=duration=60s,filename=recording.jfr \
     -jar app.jar

# Herramientas graficas
# - VisualVM (gratis)
# - Eclipse MAT (analisis de heap dumps)
# - IntelliJ Profiler (integrado)
# - async-profiler (bajo overhead)
```

## Configuracion para Spring Boot en Produccion

```bash
# Configuracion tipica para un microservicio Spring Boot
java \
    -Xms512m -Xmx512m \          # Min = Max (evita resize)
    -XX:+UseZGC \                  # ZGC para baja latencia
    -XX:+ZGenerational \           # Generacional (Java 21)
    -XX:+HeapDumpOnOutOfMemoryError \
    -XX:HeapDumpPath=/tmp/ \
    -Xlog:gc*:file=/var/log/gc.log:time:filecount=3,filesize=10m \
    -XX:+ExitOnOutOfMemoryError \  # Kill rapido en OOM (K8s restart)
    -jar app.jar

# Para containers Docker - respetar limites de memoria
java \
    -XX:+UseContainerSupport \     # Default en Java 21
    -XX:MaxRAMPercentage=75.0 \    # Usar 75% del limite del container
    -jar app.jar
```

## Buenas Practicas

1. **Siempre setear Xms = Xmx en produccion** - Evita resize y GC innecesarios
2. **Usar try-with-resources** - Para todo lo que implemente AutoCloseable
3. **Preferir objetos inmutables** - Simplifica GC (no hay mutaciones que trackear)
4. **No llamar System.gc()** - El GC sabe mejor cuando ejecutar
5. **Monitorear metricas JVM** - Heap usage, GC pause time, GC frequency
6. **Usar MaxRAMPercentage en containers** - En vez de Xmx fijo
7. **Habilitar HeapDumpOnOutOfMemoryError siempre** - Para post-mortem analysis

## Errores Comunes

1. No configurar memoria en contenedores Docker (la JVM ve toda la RAM del host en versiones viejas)
2. Usar finalize() para limpiar recursos (deprecated, usar Cleaner o try-with-resources)
3. Crear objetos innecesarios en loops calientes
4. No cerrar streams/conexiones
5. Usar -XX:+UseCompressedOops manualmente (ya es default)

## Checklist

- [ ] Configurar Xms = Xmx en produccion
- [ ] Seleccionar GC apropiado para el caso de uso
- [ ] Habilitar GC logging
- [ ] Habilitar HeapDumpOnOutOfMemoryError
- [ ] Usar MaxRAMPercentage en containers
- [ ] Monitorear con Actuator/Micrometer/Prometheus
- [ ] Revisar N+1 queries (causa indirecta de memory pressure)
- [ ] Limitar tamano de caches
- [ ] Limpiar ThreadLocals
- [ ] Usar try-with-resources consistentemente

## Links Oficiales

- [JVM Garbage Collection Tuning](https://docs.oracle.com/en/java/javase/21/gctuning/)
- [ZGC - OpenJDK](https://wiki.openjdk.org/display/zgc)
- [Java Memory Model - JSR 133](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html)
- [JDK Tools Reference](https://docs.oracle.com/en/java/javase/21/docs/specs/man/)

## Ejercicios

1. Configurar una app Spring Boot con ZGC y analizar GC logs con GCViewer
2. Provocar un OutOfMemoryError, capturar el heap dump y analizarlo con Eclipse MAT
3. Crear un memory leak intencional con ThreadLocal y detectarlo
4. Comparar latencia de G1GC vs ZGC bajo carga con JMH + wrk

## Errores Tipicos en Entrevistas

1. **No saber que es happens-before** - Es la base del JMM para programacion concurrente
2. **Confundir Stack y Heap** - Primitivos van en stack, objetos en heap
3. **No conocer ZGC** - Es el GC moderno de Java 21 con pausas < 1ms
4. **Decir que GC elimina memory leaks** - GC no puede liberar objetos que aun tienen referencias
5. **No saber configurar memoria en containers** - MaxRAMPercentage es clave
