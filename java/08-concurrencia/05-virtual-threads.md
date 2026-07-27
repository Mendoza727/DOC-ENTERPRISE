# Virtual Threads en Java 21

## Explicación Teórica

Los **Virtual Threads** (hilos virtuales) son hilos ligeros introducidos en Java 21 (JEP 444) como parte del Proyecto Loom. A diferencia de los hilos de plataforma (OS threads), los hilos virtuales son gestionados por la JVM y son extremadamente baratos de crear — puedes tener millones simultáneamente.

```mermaid
graph TD
    subgraph "Hilos de Plataforma (OS)"
        PT1["Platform Thread 1"]
        PT2["Platform Thread 2"]
    end

    subgraph "Hilos Virtuales (JVM)"
        VT1["Virtual Thread 1"]
        VT2["Virtual Thread 2"]
        VT3["Virtual Thread 3"]
        VT4["Virtual Thread 4"]
        VT5["Virtual Thread ...N"]
    end

    VT1 --> PT1
    VT2 --> PT1
    VT3 --> PT2
    VT4 --> PT1
    VT5 --> PT2

    style VT1 fill:#4CAF50
    style VT2 fill:#4CAF50
    style VT3 fill:#4CAF50
    style VT4 fill:#4CAF50
    style VT5 fill:#4CAF50
```

---

## Creación de Virtual Threads

```java
// 1. Thread.startVirtualThread
Thread vt = Thread.startVirtualThread(() -> {
    System.out.println("Hilo: " + Thread.currentThread());
});

// 2. Thread.ofVirtual()
Thread vt2 = Thread.ofVirtual()
    .name("mi-vt")
    .start(() -> System.out.println("Virtual thread con nombre"));

// 3. Thread.ofVirtual().unstarted()
Thread vt3 = Thread.ofVirtual()
    .name("lazy-vt")
    .unstarted(() -> System.out.println("Iniciado manualmente"));
vt3.start();

// 4. ExecutorService con Virtual Threads (RECOMENDADO)
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 100_000; i++) {
        executor.submit(() -> {
            Thread.sleep(Duration.ofSeconds(1));
            return "resultado";
        });
    }
} // auto-close espera a que terminen todos
```

---

## Virtual Threads vs Platform Threads

| Aspecto | Platform Threads | Virtual Threads |
|---------|-----------------|-----------------|
| Gestionado por | SO (kernel) | JVM (user-space) |
| Costo de creación | ~1MB stack, lento | ~KB, muy rápido |
| Cantidad máxima | Miles | Millones |
| Scheduling | OS scheduler | JVM (ForkJoinPool) |
| Bloqueo I/O | Bloquea OS thread | Desmonta del carrier |
| Pool recomendado | Sí (ThreadPool) | No (crear por tarea) |
| Uso ideal | CPU-intensive | I/O-intensive |

```java
// Demostración: 1 millón de hilos virtuales
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    IntStream.range(0, 1_000_000).forEach(i ->
        executor.submit(() -> {
            Thread.sleep(Duration.ofSeconds(1));
            return i;
        })
    );
} // Esto funciona. Con platform threads: OutOfMemoryError
```

---

## Cómo Funcionan Internamente

```mermaid
sequenceDiagram
    participant VT as Virtual Thread
    participant CT as Carrier Thread (OS)
    participant IO as Operación I/O

    VT->>CT: Montado en carrier
    CT->>IO: Solicita I/O (blocking)
    Note over VT,CT: VT se desmonta del carrier
    Note over CT: Carrier ejecuta otro VT
    IO-->>CT: I/O completa
    CT->>VT: VT se remonta en carrier
```

Cuando un hilo virtual ejecuta una operación de bloqueo (I/O, sleep, locks), la JVM lo **desmonta** del hilo carrier (plataforma) y monta otro hilo virtual. Esto permite escalar masivamente sin desperdiciar hilos del SO.

---

## Structured Concurrency (Preview)

```java
// Java 21+ (Preview - JEP 453)
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    Subtask<Usuario> usuario = scope.fork(() -> obtenerUsuario(id));
    Subtask<List<Pedido>> pedidos = scope.fork(() -> obtenerPedidos(id));

    scope.join();           // esperar a todos
    scope.throwIfFailed();  // propagar errores

    return new Dashboard(usuario.get(), pedidos.get());
}

// ShutdownOnSuccess - retorna el primero que tenga éxito
try (var scope = new StructuredTaskScope.ShutdownOnSuccess<String>()) {
    scope.fork(() -> buscarEnCache(key));
    scope.fork(() -> buscarEnBD(key));
    scope.fork(() -> buscarEnAPI(key));

    scope.join();
    return scope.result(); // el primero exitoso
}
```

---

## Scoped Values (Preview)

```java
// Reemplazo de ThreadLocal para Virtual Threads
// ThreadLocal NO se recomienda con virtual threads (costo de memoria)

private static final ScopedValue<Usuario> USUARIO_ACTUAL = ScopedValue.newInstance();

// Establecer valor
ScopedValue.where(USUARIO_ACTUAL, usuario)
    .run(() -> {
        // Dentro de este scope, USUARIO_ACTUAL está disponible
        procesarPedido();
    });

// Leer valor
void procesarPedido() {
    Usuario usuario = USUARIO_ACTUAL.get(); // disponible en el scope
}
```

---

## Ejemplo Empresarial con Spring Boot

```java
// Configuración en application.yml
// spring.threads.virtual.enabled=true  (Spring Boot 3.2+)

@Configuration
public class VirtualThreadConfig {

    @Bean
    public TomcatProtocolHandlerCustomizer<?> protocolHandlerVirtualThreadCustomizer() {
        return protocolHandler -> {
            protocolHandler.setExecutor(Executors.newVirtualThreadPerTaskExecutor());
        };
    }
}

// Servicio con múltiples llamadas I/O
@Service
@RequiredArgsConstructor
public class ReporteService {

    private final UsuarioRepository usuarioRepo;
    private final PedidoRepository pedidoRepo;
    private final MetricasClient metricasClient;

    public ReporteDTO generarReporte(Long empresaId) {
        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            var usuarios = executor.submit(() -> usuarioRepo.findByEmpresaId(empresaId));
            var pedidos = executor.submit(() -> pedidoRepo.findByEmpresaId(empresaId));
            var metricas = executor.submit(() -> metricasClient.obtener(empresaId));

            return ReporteDTO.builder()
                .totalUsuarios(usuarios.get().size())
                .pedidosRecientes(pedidos.get())
                .metricas(metricas.get())
                .build();
        } catch (Exception e) {
            throw new ServiceException("Error generando reporte", e);
        }
    }
}
```

---

## Cuándo Usar Virtual Threads

| Escenario | ¿Virtual Threads? | Razón |
|-----------|-------------------|-------|
| Llamadas HTTP/API | ✅ Sí | I/O blocking |
| Consultas BD | ✅ Sí | I/O blocking |
| Lectura de archivos | ✅ Sí | I/O blocking |
| Cálculos CPU intensivos | ❌ No | No hay I/O que liberar |
| Operaciones con `synchronized` largo | ⚠️ Cuidado | Puede pinear el carrier |
| Código existente con ThreadLocal | ⚠️ Evaluar | Migrar a ScopedValue |

---

## Pinning (Problema Importante)

```java
// ❌ synchronized pinea el carrier thread (no se desmonta)
synchronized (lock) {
    Thread.sleep(1000); // El carrier thread queda bloqueado
}

// ✅ Usar ReentrantLock en su lugar
private final ReentrantLock lock = new ReentrantLock();

lock.lock();
try {
    Thread.sleep(1000); // El virtual thread se desmonta correctamente
} finally {
    lock.unlock();
}

// Detectar pinning con flag JVM:
// -Djdk.tracePinnedThreads=full
```

---

## Errores Comunes

1. **Usar thread pools con virtual threads** → No necesitan pool, crear uno por tarea
2. **Usar ThreadLocal excesivamente** → Millones de copias, usar ScopedValue
3. **Esperar mejoras en tareas CPU-bound** → Solo beneficia I/O-bound
4. **Usar synchronized con I/O dentro** → Causa pinning, usar ReentrantLock
5. **No configurar Spring Boot para virtual threads** → Agregar `spring.threads.virtual.enabled=true`

---

## Buenas Prácticas

- Usar `Executors.newVirtualThreadPerTaskExecutor()` como patrón principal
- Reemplazar `synchronized` con `ReentrantLock` cuando hay I/O dentro
- Migrar de `ThreadLocal` a `ScopedValue` gradualmente
- Habilitar en Spring Boot 3.2+ con una sola propiedad
- Usar `-Djdk.tracePinnedThreads=full` para detectar pinning
- No limitar el número de virtual threads con pools

---

## Checklist Final

- [ ] Sé crear virtual threads (startVirtualThread, ofVirtual, executor)
- [ ] Conozco la diferencia entre virtual y platform threads
- [ ] Entiendo el concepto de carrier thread y desmontaje
- [ ] Conozco el problema de pinning con synchronized
- [ ] Sé configurar Spring Boot para virtual threads
- [ ] Entiendo Structured Concurrency (preview)

---

## Links Oficiales

- [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
- [JEP 453: Structured Concurrency](https://openjdk.org/jeps/453)
- [JEP 464: Scoped Values](https://openjdk.org/jeps/464)

---

## Errores Típicos en Entrevistas

1. **No saber qué es un carrier thread** → Hilo de plataforma que ejecuta virtual threads
2. **Pensar que mejora rendimiento CPU-bound** → Solo mejora I/O-bound
3. **No conocer el problema de pinning** → synchronized bloquea el carrier
4. **No saber la relación con Project Loom** → Virtual Threads es parte de Loom
5. **No conocer Structured Concurrency** → Patrón complementario para composición

---

[← Anterior: CompletableFuture](./04-completable-future.md) | [Volver al índice →](./README.md)
