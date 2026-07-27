# 02 - Profiling y Herramientas de Diagnostico

## Explicacion Teorica

El **profiling** es el proceso sistematico de analizar el comportamiento de una aplicacion en ejecucion para identificar cuellos de botella, fugas de memoria, threads bloqueados y otros problemas de rendimiento. Las herramientas de profiling permiten obtener datos cuantitativos sobre CPU, memoria, I/O y concurrencia.

Existen dos enfoques principales: **sampling** (toma muestras periodicas del estado) e **instrumentation** (modifica el bytecode para registrar cada llamada). El sampling tiene menor overhead pero menor precision; la instrumentacion es mas precisa pero mas intrusiva.

## Metodologia de Profiling

```mermaid
graph TD
    A[1. Detectar Sintoma] --> B[2. Reproducir Problema]
    B --> C[3. Seleccionar Herramienta]
    C --> D[4. Capturar Datos]
    D --> E[5. Analizar Resultados]
    E --> F[6. Identificar Causa Raiz]
    F --> G[7. Aplicar Correccion]
    G --> H[8. Validar Mejora]
    H --> I{Resuelto?}
    I -->|Si| J[Documentar]
    I -->|No| B

    style A fill:#f44336,color:#fff
    style D fill:#FF9800,color:#fff
    style G fill:#4CAF50,color:#fff
    style J fill:#2196F3,color:#fff
```

## Comparativa de Herramientas de Profiling

| Herramienta | Tipo | Costo | Overhead | Mejor Para | Produccion |
|-------------|------|-------|----------|-----------|-----------|
| **VisualVM** | GUI Profiler | Gratis | Medio | Desarrollo, analisis general | No recomendado |
| **JProfiler** | GUI Profiler | Comercial | Bajo-Medio | Profiling completo, JDBC | Con cuidado |
| **async-profiler** | Sampling nativo | Gratis | Muy bajo | CPU, allocations, locks | Si |
| **JFR** | Recording | Gratis (JDK) | Muy bajo | Grabacion continua | Si |
| **IntelliJ Profiler** | IDE integrado | Incluido | Medio | Desarrollo rapido | No |
| **Arthas** | CLI diagnostico | Gratis | Bajo | Diagnostico en vivo | Si |
| **YourKit** | GUI Profiler | Comercial | Bajo | Memoria, CPU | Con cuidado |

## Cuando Usar / Cuando NO Usar

### Cuando Hacer Profiling

- La aplicacion tiene tiempos de respuesta inaceptables
- Se detectan errores OutOfMemoryError o memory leaks
- El uso de CPU es anormalmente alto
- Hay threads bloqueados o deadlocks
- Antes de un lanzamiento critico a produccion
- Para validar el impacto de una optimizacion

### Cuando NO Hacer Profiling

- Sin un problema concreto que investigar (profiling exploratorio sin objetivo)
- En produccion con herramientas de alto overhead (JProfiler con instrumentacion)
- Sin entender la arquitectura de la aplicacion primero
- Como sustituto de buenas practicas de diseno

## VisualVM

VisualVM es una herramienta gratuita incluida en el JDK que permite monitoreo, profiling y analisis de heap dumps.

```bash
# Iniciar VisualVM (incluida en JDK o descargar separado)
jvisualvm

# Conectar a un proceso remoto via JMX
java -Dcom.sun.management.jmxremote \
     -Dcom.sun.management.jmxremote.port=9010 \
     -Dcom.sun.management.jmxremote.authenticate=false \
     -Dcom.sun.management.jmxremote.ssl=false \
     -jar app.jar
```

### Funcionalidades Principales de VisualVM

| Funcionalidad | Descripcion |
|--------------|-------------|
| Monitor | CPU, memoria, threads, clases en tiempo real |
| Sampler | Muestreo de CPU y memoria con bajo overhead |
| Profiler | Profiling por instrumentacion (mas detallado) |
| Heap Dump | Captura y analisis de heap dumps |
| Thread Dump | Visualizacion de threads y deteccion de deadlocks |
| MBeans | Acceso a MBeans de JMX |

## async-profiler

async-profiler es un profiler de muestreo de bajo overhead para Linux y macOS que soporta CPU profiling, allocations y lock contention.

```bash
# CPU profiling durante 30 segundos
./asprof -d 30 -f profile.html <PID>

# Allocation profiling
./asprof -d 30 -e alloc -f alloc.html <PID>

# Lock contention profiling
./asprof -d 30 -e lock -f locks.html <PID>

# Generar flame graph en formato HTML
./asprof -d 60 -f flamegraph.html --title "Mi App" <PID>

# Wall-clock profiling (incluye tiempo de espera)
./asprof -d 30 -e wall -f wall.html <PID>
```

### Integracion con Spring Boot

```java
// Habilitar async-profiler via API
@RestController
@RequestMapping("/admin/profiler")
public class ProfilerController {

    @PostMapping("/start")
    public String iniciarProfiling(@RequestParam(defaultValue = "cpu") String evento,
                                    @RequestParam(defaultValue = "30") int duracion) {
        try {
            AsyncProfiler profiler = AsyncProfiler.getInstance();
            profiler.execute(String.format(
                "start,event=%s,file=/tmp/profile-%s.jfr",
                evento, System.currentTimeMillis()
            ));
            return "Profiling iniciado para evento: " + evento;
        } catch (Exception e) {
            return "Error: " + e.getMessage();
        }
    }

    @PostMapping("/stop")
    public String detenerProfiling() {
        AsyncProfiler profiler = AsyncProfiler.getInstance();
        profiler.stop();
        return "Profiling detenido";
    }
}
```

## JProfiler

JProfiler es una herramienta comercial que ofrece profiling completo de CPU, memoria, threads y JDBC.

```java
// Anotacion para marcar metodos a perfilar con JProfiler
// (solo como ejemplo conceptual - JProfiler funciona sin modificar codigo)
@Service
public class PedidoService {

    // JProfiler puede interceptar este metodo via probes
    public Pedido procesarPedido(CrearPedidoDTO dto) {
        // JProfiler muestra:
        // - Tiempo de ejecucion
        // - Allocations realizadas
        // - Llamadas JDBC internas
        // - Hot spots dentro del metodo
        return pedidoRepository.save(convertir(dto));
    }
}
```

## Heap Dumps

Un heap dump es una instantanea de todos los objetos en el heap de la JVM en un momento dado.

```bash
# Generar heap dump con jcmd
jcmd <PID> GC.heap_dump /tmp/heapdump.hprof

# Generar heap dump con jmap
jmap -dump:format=b,file=/tmp/heapdump.hprof <PID>

# Heap dump automatico en OOM
java -XX:+HeapDumpOnOutOfMemoryError \
     -XX:HeapDumpPath=/var/dumps/ \
     -jar app.jar
```

### Analisis de Heap Dump

```java
// Ejemplo: clase que causa memory leak
@Service
public class CacheServiceConLeak {

    // ERROR: Map que crece sin limite - memory leak
    private final Map<String, byte[]> cache = new ConcurrentHashMap<>();

    public void agregar(String key, byte[] datos) {
        cache.put(key, datos);  // Nunca se eliminan entradas
    }
}

// CORRECTO: usar cache con limite
@Service
public class CacheServiceCorregido {

    private final Cache<String, byte[]> cache = Caffeine.newBuilder()
        .maximumSize(1000)
        .expireAfterWrite(Duration.ofMinutes(10))
        .build();

    public void agregar(String key, byte[] datos) {
        cache.put(key, datos);
    }
}
```

## Thread Dumps

Un thread dump muestra el estado de todos los threads de la JVM en un momento dado.

```bash
# Generar thread dump con jcmd
jcmd <PID> Thread.print

# Generar thread dump con jstack
jstack <PID> > threaddump.txt

# Thread dump con informacion de locks
jstack -l <PID> > threaddump_locks.txt

# En Linux, enviar SIGQUIT
kill -3 <PID>
```

### Analisis de Thread Dump

```
// Ejemplo de thread dump con deadlock
"Thread-1" #12 prio=5 BLOCKED
  waiting to lock monitor 0x00007f... (object 0x00000..., a java.lang.Object)
  which is held by "Thread-2"
  at com.example.DeadlockDemo.metodoA(DeadlockDemo.java:15)

"Thread-2" #13 prio=5 BLOCKED
  waiting to lock monitor 0x00007f... (object 0x00000..., a java.lang.Object)
  which is held by "Thread-1"
  at com.example.DeadlockDemo.metodoB(DeadlockDemo.java:25)

Found one Java-level deadlock:
=============================
"Thread-1":
  waiting to lock monitor 0x00007f...
  which is held by "Thread-2"
"Thread-2":
  waiting to lock monitor 0x00007f...
  which is held by "Thread-1"
```

## Flame Graphs

Los flame graphs son visualizaciones que muestran la distribucion del tiempo de CPU en forma de grafos apilados. El eje X representa el porcentaje de muestras y el eje Y la profundidad del stack.

```mermaid
graph TD
    subgraph "Flame Graph - Lectura"
        ROOT[main - 100%]
        ROOT --> A[procesarPedido - 60%]
        ROOT --> B[enviarEmail - 30%]
        ROOT --> C[otros - 10%]
        A --> D[consultarDB - 45%]
        A --> E[validar - 15%]
        D --> F[executeQuery - 40%]
        B --> G[smtpSend - 25%]
    end

    style ROOT fill:#f44336,color:#fff
    style A fill:#FF9800,color:#fff
    style D fill:#FF5722,color:#fff
    style F fill:#E91E63,color:#fff
```

```bash
# Generar flame graph con async-profiler
./asprof -d 60 -f flamegraph.html <PID>

# Flame graph de allocations
./asprof -d 60 -e alloc -f alloc-flame.html <PID>

# Convertir JFR a flame graph
jfr2flame recording.jfr flamegraph.html
```

## Ejemplo Empresarial - Endpoint de Diagnostico

```java
@RestController
@RequestMapping("/actuator/diagnostico")
@PreAuthorize("hasRole('ADMIN')")
public class DiagnosticoController {

    @GetMapping("/memoria")
    public Map<String, Object> obtenerEstadoMemoria() {
        MemoryMXBean memory = ManagementFactory.getMemoryMXBean();
        MemoryUsage heap = memory.getHeapMemoryUsage();
        MemoryUsage nonHeap = memory.getNonHeapMemoryUsage();

        Map<String, Object> estado = new LinkedHashMap<>();
        estado.put("heap_usado_mb", heap.getUsed() / (1024 * 1024));
        estado.put("heap_max_mb", heap.getMax() / (1024 * 1024));
        estado.put("heap_porcentaje", (double) heap.getUsed() / heap.getMax() * 100);
        estado.put("non_heap_usado_mb", nonHeap.getUsed() / (1024 * 1024));

        // Info de GC
        List<Map<String, Object>> gcInfo = new ArrayList<>();
        for (GarbageCollectorMXBean gc : ManagementFactory.getGarbageCollectorMXBeans()) {
            Map<String, Object> gcData = new LinkedHashMap<>();
            gcData.put("nombre", gc.getName());
            gcData.put("colecciones", gc.getCollectionCount());
            gcData.put("tiempo_total_ms", gc.getCollectionTime());
            gcInfo.add(gcData);
        }
        estado.put("garbage_collectors", gcInfo);

        return estado;
    }

    @GetMapping("/threads")
    public Map<String, Object> obtenerEstadoThreads() {
        ThreadMXBean threads = ManagementFactory.getThreadMXBean();
        Map<String, Object> estado = new LinkedHashMap<>();
        estado.put("threads_activos", threads.getThreadCount());
        estado.put("threads_daemon", threads.getDaemonThreadCount());
        estado.put("threads_pico", threads.getPeakThreadCount());

        long[] deadlocked = threads.findDeadlockedThreads();
        estado.put("deadlocks_detectados", deadlocked != null ? deadlocked.length : 0);

        return estado;
    }
}
```

## Ventajas y Desventajas del Profiling

| Ventajas | Desventajas |
|----------|-------------|
| Identifica cuellos de botella reales | Puede afectar el rendimiento de la app |
| Datos cuantitativos para decisiones | Curva de aprendizaje con herramientas |
| Detecta memory leaks temprano | Herramientas comerciales son costosas |
| Previene problemas en produccion | Los resultados dependen de la carga simulada |
| Valida el impacto de optimizaciones | Interpretar datos requiere experiencia |

## Errores Comunes

1. **Profiling sin carga realista**: Los resultados no reflejan produccion
2. **Ignorar el overhead del profiler**: Usar instrumentacion en produccion
3. **Solo mirar CPU**: Ignorar memoria, I/O y locks
4. **No comparar antes/despues**: Optimizar sin medir el impacto
5. **Buscar el metodo mas lento en lugar del mas llamado**: Un metodo rapido llamado millones de veces es peor
6. **No considerar el warmup de la JVM**: El JIT Compiler cambia el perfil de rendimiento

## Mejores Practicas

1. Usar async-profiler o JFR en produccion por su bajo overhead
2. Siempre reproducir el problema con carga realista
3. Capturar heap dumps periodicamente para detectar leaks
4. Automatizar la captura de thread dumps cuando se detectan problemas
5. Usar flame graphs para visualizar rapidamente los hot spots
6. Integrar metricas de JVM con Prometheus/Grafana
7. Mantener JFR habilitado permanentemente en produccion
8. Documentar los hallazgos de profiling para el equipo

## Checklist de Profiling

- [ ] Reproducir el problema de rendimiento de forma consistente
- [ ] Seleccionar la herramienta adecuada para el tipo de problema
- [ ] Capturar baseline antes de optimizar
- [ ] Generar heap dump si se sospecha memory leak
- [ ] Analizar thread dump si hay lentitud o bloqueos
- [ ] Generar flame graph para identificar hot spots de CPU
- [ ] Validar mejora con datos cuantitativos
- [ ] Configurar alertas para problemas recurrentes
- [ ] Documentar causa raiz y solucion

## Enlaces Oficiales

- [VisualVM](https://visualvm.github.io/)
- [async-profiler](https://github.com/async-profiler/async-profiler)
- [JProfiler](https://www.ej-technologies.com/products/jprofiler/overview.html)
- [Java Flight Recorder - Oracle](https://docs.oracle.com/en/java/javase/21/jfapi/)
- [Arthas - Alibaba](https://arthas.aliyun.com/en/)
- [Eclipse MAT - Analisis de Heap](https://www.eclipse.org/mat/)

## Errores Comunes en Entrevistas

1. **No conocer la diferencia entre sampling e instrumentation**: Sampling tiene menor overhead, instrumentation mas precision
2. **No saber generar un heap dump**: `jcmd <PID> GC.heap_dump` es la forma recomendada
3. **Confundir heap dump con thread dump**: Heap dump es memoria, thread dump es estado de threads
4. **No mencionar JFR**: Es la herramienta estandar del JDK para produccion
5. **Ignorar flame graphs**: Es la visualizacion mas eficaz para CPU profiling
6. **No saber que es un memory leak en Java**: Objetos referenciados que ya no se necesitan
7. **Creer que el GC elimina memory leaks**: El GC solo elimina objetos sin referencias

---

[← Anterior: Clean Code](../22-clean-code/README.md) | [Siguiente: DevOps →](../24-devops/README.md)
