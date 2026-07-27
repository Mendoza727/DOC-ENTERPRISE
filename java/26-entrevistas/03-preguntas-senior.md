# 03 - Preguntas de Entrevista: Senior (4-7 anios)

## JVM y Performance

### 1. Explica el modelo de memoria de la JVM.

**Respuesta**: La JVM divide la memoria en areas:

| Area | Compartida | Contenido |
|------|:---------:|-----------|
| **Heap** | Si | Objetos (Young Gen + Old Gen) |
| **Metaspace** | Si | Metadata de clases (reemplaza PermGen) |
| **Stack** | No (por thread) | Frames de metodos, variables locales |
| **PC Register** | No (por thread) | Instruccion actual del thread |
| **Native Stack** | No (por thread) | Llamadas a metodos nativos |

```mermaid
graph TD
    subgraph "Heap"
        subgraph "Young Generation"
            E[Eden] --> S0[Survivor 0]
            S0 --> S1[Survivor 1]
        end
        S1 -->|Promocion| O[Old Generation]
    end
```

Los objetos nuevos se crean en Eden. Si sobreviven un Minor GC, van a Survivor. Despues de N ciclos (default 15), se promueven a Old Gen. Major GC limpia Old Gen.

### 2. Cuales son los Garbage Collectors disponibles en Java 21 y cuando usar cada uno?

| GC | Caso de Uso | Pausa | Throughput |
|----|-------------|-------|------------|
| **G1GC** (default) | General, heaps 4-16GB | Media | Alto |
| **ZGC** | Latencia < 1ms, heaps grandes | Sub-milisegundo | Medio |
| **Shenandoah** | Baja latencia, similar a ZGC | Baja | Medio |
| **Parallel GC** | Throughput maximo, batch processing | Alta | Muy Alto |
| **Serial GC** | Containers pequenos < 512MB | Alta | Bajo |

```bash
# ZGC Generacional (recomendado para latencia baja en Java 21)
java -XX:+UseZGC -XX:+ZGenerational -Xms4g -Xmx4g -jar app.jar
```

### 3. Que es un memory leak en Java si hay Garbage Collector?

**Respuesta**: Un memory leak ocurre cuando objetos **referenciados** ya no son necesarios pero el GC no puede recolectarlos porque aun tienen referencias activas.

```java
// Causas comunes:
// 1. Colecciones estaticas que crecen sin limite
private static final Map<String, Object> cache = new HashMap<>(); // LEAK

// 2. Listeners no removidos
eventSource.addListener(listener); // Si nunca se remueve = leak

// 3. ThreadLocal sin limpiar (critico en thread pools)
private static final ThreadLocal<Session> context = new ThreadLocal<>();
// Si no se llama context.remove() al final = leak

// 4. Conexiones/Streams no cerrados
Connection conn = dataSource.getConnection(); // Sin try-with-resources

// Solucion: Caffeine cache con limites, try-with-resources, ThreadLocal.remove()
```

### 4. Que son los Virtual Threads de Java 21 y cuando usarlos?

**Respuesta**: Virtual Threads son threads ligeros gestionados por la JVM (no el OS). Permiten crear millones de threads para operaciones I/O bloqueantes sin agotar recursos.

```java
// Platform thread: 1MB de stack, gestionado por el OS
Thread platformThread = new Thread(() -> tarea());

// Virtual thread: ~few KB, gestionado por la JVM
Thread virtualThread = Thread.ofVirtual().start(() -> tarea());

// Executor con Virtual Threads
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    // Cada tarea en su propio virtual thread
    for (int i = 0; i < 100_000; i++) {
        executor.submit(() -> {
            // Operacion I/O bloqueante - IDEAL para virtual threads
            HttpResponse response = client.send(request, BodyHandlers.ofString());
            return response.body();
        });
    }
}
```

**Cuando usarlos**: I/O intensivo (HTTP calls, DB queries, file I/O).
**Cuando NO usarlos**: CPU intensivo (calculos matematicos), codigo con synchronized blocks (puede causar pinning).

### 5. Explica el JIT Compiler y sus niveles de compilacion.

**Respuesta**: El JIT (Just-In-Time) Compiler convierte bytecode a codigo nativo en runtime para mejorar performance. Java usa compilacion en niveles:

| Nivel | Compilador | Optimizacion | Uso |
|-------|-----------|-------------|-----|
| 0 | Interprete | Ninguna | Codigo frio |
| 1-3 | C1 (Client) | Basica | Codigo tibio |
| 4 | C2 (Server) | Agresiva | Codigo caliente (hot spots) |

Esto explica por que las aplicaciones Java necesitan "warm-up" para alcanzar rendimiento optimo.

## Arquitectura y Diseno

### 6. Cuando usarias arquitectura hexagonal vs capas tradicionales?

**Respuesta**:

| Criterio | Capas | Hexagonal |
|----------|-------|-----------|
| Complejidad del dominio | Baja-Media | Alta |
| Necesidad de cambiar infraestructura | Baja | Alta |
| Tamano del equipo | 1-5 | 5+ |
| Testabilidad requerida | Standard | Muy alta |
| Time-to-market inicial | Rapido | Mas lento |

Usar hexagonal cuando el dominio de negocio es complejo y necesitas independencia del framework. Usar capas para CRUDs y aplicaciones simples.

### 7. Que es CQRS y cuando lo aplicarias?

**Respuesta**: Command Query Responsibility Segregation separa el modelo de lectura del de escritura.

```java
// Modelo de escritura (commands)
public record CrearPedidoCommand(Long clienteId, List<LineaDTO> lineas) {}

@Service
public class PedidoCommandHandler {
    @Transactional
    public void handle(CrearPedidoCommand cmd) {
        Pedido pedido = Pedido.crear(cmd.clienteId());
        cmd.lineas().forEach(l -> pedido.agregarLinea(l));
        pedidoWriteRepo.save(pedido);
        eventPublisher.publish(new PedidoCreadoEvent(pedido));
    }
}

// Modelo de lectura (queries) - optimizado, puede estar desnormalizado
@Service
public class PedidoQueryHandler {
    @Transactional(readOnly = true)
    public PedidoResumenDTO obtenerResumen(Long id) {
        return pedidoReadRepo.findResumenById(id); // Vista desnormalizada
    }
}
```

**Usar CQRS cuando**: Lectura y escritura tienen requisitos muy diferentes, alta carga de lectura, necesitas vistas desnormalizadas.
**NO usar cuando**: CRUD simple, equipo sin experiencia.

### 8. Como descompondrias un monolito en microservicios?

**Respuesta**: Seguir la estrategia del "Strangler Fig Pattern":

1. **Identificar Bounded Contexts** - Mapear el dominio del negocio
2. **Empezar por los bordes** - Extraer el servicio mas independiente primero
3. **API Gateway** - Rutear trafico entre monolito y nuevo servicio
4. **Data decomposition** - Separar la base de datos (lo mas dificil)
5. **Event-driven integration** - Comunicacion asincrona entre servicios
6. **Iterar** - Un servicio a la vez, no big-bang

### 9. Que patrones de resiliencia conoces para microservicios?

| Patron | Descripcion | Herramienta |
|--------|-------------|-------------|
| **Circuit Breaker** | Corta llamadas a servicio fallido | Resilience4j |
| **Retry** | Reintenta llamadas fallidas | Resilience4j |
| **Timeout** | Limita tiempo de espera | Resilience4j |
| **Bulkhead** | Aisla recursos por servicio | Resilience4j |
| **Rate Limiter** | Limita tasa de requests | Resilience4j |
| **Fallback** | Respuesta alternativa en caso de fallo | Codigo custom |
| **Saga** | Transacciones distribuidas | Orquestacion/Coreografia |

### 10. Explica el Saga Pattern para transacciones distribuidas.

**Respuesta**: Saga es una secuencia de transacciones locales donde cada paso tiene una accion compensatoria en caso de fallo.

```mermaid
graph LR
    A[Crear Pedido] -->|Ok| B[Reservar Stock]
    B -->|Ok| C[Cobrar Pago]
    C -->|Ok| D[Confirmar Envio]
    C -->|Fallo| E[Devolver Stock]
    E --> F[Cancelar Pedido]
    B -->|Fallo| F

    style A fill:#4CAF50,color:#fff
    style C fill:#FF9800,color:#fff
    style F fill:#f44336,color:#fff
```

Dos enfoques:
- **Coreografia**: Cada servicio publica eventos y escucha eventos. Simple pero dificil de debuggear.
- **Orquestacion**: Un servicio central coordina todos los pasos. Mas complejo pero mas controlable.

## DDD y Patrones

### 11. Cual es la diferencia entre Entity y Value Object en DDD?

| Aspecto | Entity | Value Object |
|---------|--------|-------------|
| Identidad | Si (ID unico) | No (se compara por valor) |
| Mutabilidad | Si (controlada) | Inmutable |
| Ciclo de vida | Independiente | Pertenece a una Entity |
| Igualdad | Por ID | Por todos los atributos |
| Ejemplo | Pedido, Cliente | Email, Dinero, Direccion |

### 12. Que es un Aggregate y cual es la regla de oro?

**Respuesta**: Un Aggregate es un cluster de entidades y value objects que se tratan como una unidad para cambios de estado. La **regla de oro**: solo acceder a entidades internas a traves del Aggregate Root.

```java
// Pedido es el Aggregate Root
public class Pedido {
    private final PedidoId id;
    private final List<LineaPedido> lineas; // Entidad interna

    // La linea SOLO se accede via Pedido (Aggregate Root)
    public void agregarLinea(ProductoId productoId, int cantidad, Dinero precio) {
        // Invariante: maximo 50 lineas
        if (lineas.size() >= 50) throw new DomainException("Maximo 50 lineas");
        lineas.add(new LineaPedido(productoId, cantidad, precio));
    }

    // NO exponer las lineas para modificacion directa
    public List<LineaPedido> getLineas() {
        return Collections.unmodifiableList(lineas);
    }
}
```

### 13. Que son los Domain Events y como los implementarias?

```java
// Evento de dominio: algo que sucedio en el pasado
public record PedidoConfirmadoEvent(
    PedidoId pedidoId,
    ClienteId clienteId,
    Dinero total,
    Instant occurredOn
) {
    public PedidoConfirmadoEvent(PedidoId pedidoId, ClienteId clienteId, Dinero total) {
        this(pedidoId, clienteId, total, Instant.now());
    }
}

// El agregado registra eventos internamente
public class Pedido {
    private final List<DomainEvent> eventos = new ArrayList<>();

    public void confirmar() {
        if (estado != EstadoPedido.BORRADOR) throw new DomainException("...");
        this.estado = EstadoPedido.CONFIRMADO;
        eventos.add(new PedidoConfirmadoEvent(this.id, this.clienteId, this.total));
    }

    public List<DomainEvent> getEventosPendientes() {
        List<DomainEvent> pending = List.copyOf(eventos);
        eventos.clear();
        return pending;
    }
}

// El Application Service publica los eventos despues de guardar
@Service
public class PedidoApplicationService {
    @Transactional
    public void confirmarPedido(PedidoId id) {
        Pedido pedido = repository.buscar(id);
        pedido.confirmar();
        repository.guardar(pedido);
        // Publicar eventos despues de guardar exitosamente
        pedido.getEventosPendientes().forEach(eventPublisher::publish);
    }
}
```

## Spring Boot Avanzado

### 14. Como funciona la auto-configuracion de Spring Boot?

**Respuesta**: Spring Boot usa `@Conditional` anotaciones para configurar beans automaticamente segun el classpath y las propiedades.

1. `spring.factories` (o `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` en 3.x) lista las clases de auto-configuracion
2. Cada clase usa `@ConditionalOnClass`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty` para decidir si crear el bean
3. Las propiedades en `application.yml` personalizan la configuracion

### 15. Que es el problema de N+1 en JPA y todas las formas de resolverlo?

```java
// PROBLEMA: 1 query + N queries adicionales
List<Pedido> pedidos = pedidoRepo.findAll(); // 1 query
pedidos.forEach(p -> p.getCliente().getNombre()); // N queries (lazy loading)

// SOLUCION 1: JOIN FETCH en JPQL
@Query("SELECT p FROM Pedido p JOIN FETCH p.cliente")
List<Pedido> findAllConCliente();

// SOLUCION 2: @EntityGraph
@EntityGraph(attributePaths = {"cliente", "lineas"})
List<Pedido> findAll();

// SOLUCION 3: @BatchSize (carga en lotes)
@ManyToOne @BatchSize(size = 25) private Cliente cliente;

// SOLUCION 4: Proyeccion con DTO (no carga la entidad)
@Query("SELECT new com.example.PedidoDTO(p.id, c.nombre, p.total) " +
       "FROM Pedido p JOIN p.cliente c")
List<PedidoDTO> findAllComoDTO();

// SOLUCION 5: FetchMode.SUBSELECT
@Fetch(FetchMode.SUBSELECT) @OneToMany private List<Linea> lineas;
```

### 16-50. Preguntas Adicionales

**16. Como implementarias un sistema de cache distribuido?**
Usar Redis/Hazelcast con Spring Cache. Cache-aside pattern: leer del cache, si no existe, leer de BD y guardar en cache. Invalidar en escritura.

**17. Que es el patron Outbox para eventos confiables?**
Guardar el evento en una tabla "outbox" dentro de la misma transaccion que el cambio de datos. Un proceso separado lee la tabla y publica los eventos. Garantiza at-least-once delivery.

**18. Como manejas la consistencia eventual?**
Aceptar que los datos seran consistentes "eventualmente". Usar idempotencia, reintentos con backoff, y reconciliacion periodica.

**19. Que es Optimistic vs Pessimistic Locking?**
- Optimistic: `@Version` - asume que no hay conflictos, verifica al guardar
- Pessimistic: `@Lock(PESSIMISTIC_WRITE)` - bloquea la fila en BD

**20. Como diseñarias una API REST paginada?**
`GET /api/productos?page=0&size=20&sort=precio,desc`. Retornar total de elementos, paginas, links HATEOAS.

**21. Que es el Twelve-Factor App?**
12 principios para aplicaciones cloud-native: codebase, dependencies, config, backing services, build/release/run, processes, port binding, concurrency, disposability, dev/prod parity, logs, admin processes.

**22. Como implementas autenticacion JWT en Spring Boot 3?**
Custom `OncePerRequestFilter` que extrae el token, lo valida, y establece el `SecurityContext`.

**23. Que es el patron API Gateway?**
Punto de entrada unico: routing, rate limiting, auth, load balancing. Spring Cloud Gateway.

**24. Como manejas errores en microservicios?**
Circuit breaker, fallback, retry, error responses estandarizados, dead letter queues.

**25. Que es Event Sourcing?**
Almacenar todos los cambios como eventos inmutables. El estado actual se reconstruye reproduciendo eventos.

**26. Como implementas health checks efectivos?**
Verificar BD, servicios externos, disco, memoria. Liveness vs Readiness probes en K8s.

**27. Que es el patron Bulkhead?**
Aislar recursos (thread pools, conexiones) por servicio para evitar que un fallo afecte todo.

**28. Como manejas migraciones de base de datos?**
Flyway o Liquibase. Migraciones versionadas, idempotentes, con rollback.

**29. Que es Reactive Programming y cuando usarlo?**
Programacion basada en flujos de datos asincronos. WebFlux/Project Reactor. Usar para alta concurrencia I/O.

**30. Como diseñarias un sistema de notificaciones?**
Event-driven con Kafka/RabbitMQ. Diferentes canales (email, push, SMS). Template engine. Rate limiting por usuario.

**31. Que es el CAP Theorem?**
En sistemas distribuidos, solo puedes garantizar 2 de 3: Consistency, Availability, Partition tolerance.

**32. Como haces testing de microservicios?**
Unit tests, integration tests con Testcontainers, contract testing con Pact, E2E tests.

**33. Que es Testcontainers y por que es importante?**
Libreria que crea containers Docker para tests de integracion (PostgreSQL, Redis, Kafka reales).

**34. Como implementas tracing distribuido?**
Micrometer Tracing con Zipkin/Jaeger. PropagateId entre servicios via headers.

**35. Que es el patron Sidecar?**
Un container auxiliar que acompana al principal. Ejemplo: Envoy para service mesh.

**36. Como manejas la configuracion en microservicios?**
Config Server centralizado, variables de entorno, Kubernetes ConfigMaps/Secrets.

**37. Que es Service Mesh?**
Infraestructura dedicada para comunicacion inter-servicio. Istio, Linkerd. Maneja mTLS, retry, observabilidad.

**38. Como diseñarias rate limiting?**
Token bucket o sliding window. Implementar en API Gateway. Redis para estado distribuido.

**39. Que es el patron Strangler Fig?**
Migrar gradualmente un monolito a microservicios redirigiendo trafico feature por feature.

**40. Como manejas secretos en produccion?**
HashiCorp Vault, AWS Secrets Manager, Kubernetes Secrets. Nunca en codigo ni en variables de entorno en texto plano.

**41. Que es Kubernetes y como se relaciona con Spring Boot?**
Orquestador de containers. Spring Boot provee Actuator health, config via env vars, graceful shutdown.

**42. Como implementas graceful shutdown?**
`server.shutdown=graceful` en Spring Boot 3. Timeout configurable. Dejar de aceptar nuevas requests, completar las actuales.

**43. Que es Blue-Green Deployment?**
Dos ambientes identicos. Desplegar en el inactivo, verificar, cambiar trafico. Rollback instantaneo.

**44. Que es Canary Deployment?**
Desplegar nueva version a un % pequeno de trafico. Monitorear. Incrementar gradualmente.

**45. Como haces profiling de una app en produccion?**
JFR (Java Flight Recorder) con bajo overhead. async-profiler para CPU/allocations. Nunca JProfiler en produccion.

**46. Que metricas monitorearias?**
Latencia (P50, P95, P99), throughput, error rate, CPU, memoria heap, GC pauses, conexiones DB activas.

**47. Como manejas logs en microservicios?**
Formato JSON estructurado, MDC con traceId, centralizacion en ELK/Loki, correlacion por traceId.

**48. Que es ArchUnit?**
Framework para tests de arquitectura que verifica reglas de dependencia entre paquetes.

**49. Como escalarias una base de datos?**
Read replicas, partitioning, sharding, caching (Redis), CQRS con read model separado.

**50. Que es el patron Anti-Corruption Layer?**
Capa de traduccion entre tu dominio y un sistema externo/legacy para proteger tu modelo.

## Errores Comunes en Entrevistas Senior

1. **No mencionar trade-offs** - Siempre hay ventajas Y desventajas
2. **Dar respuestas de libro** - Usar ejemplos reales de tu experiencia
3. **No saber cuando NO usar un patron** - "Depende" es una respuesta valida
4. **Ignorar la operabilidad** - Logging, monitoring, alertas son parte del diseno
5. **No considerar la consistencia eventual** - Es la realidad en sistemas distribuidos
6. **No hablar de testing** - Testing es parte integral de la arquitectura
7. **Dar soluciones sobre-diseñadas** - Simplicidad es un valor

---

> Nivel Senior: Se espera que puedas disenar soluciones, justificar decisiones arquitectonicas, y mentorear al equipo.
