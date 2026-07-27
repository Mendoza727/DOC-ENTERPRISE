# 04 - Preguntas de Entrevista Nivel Staff/Principal

## 1. ¿Como diseñarias un sistema de notificaciones que envie millones de mensajes diarios?

**Respuesta:**

```mermaid
graph LR
    API[API Gateway] --> Q[Message Queue - Kafka]
    Q --> W1[Worker 1]
    Q --> W2[Worker 2]
    Q --> W3[Worker N]
    W1 --> R[Router]
    R --> Email[Email Service]
    R --> Push[Push Service]
    R --> SMS[SMS Service]
    Email --> DLQ[Dead Letter Queue]
    Push --> DLQ
    SMS --> DLQ
    DLQ --> Retry[Retry Processor]
```

Componentes clave:
- **Message Queue (Kafka):** Desacopla productores de consumidores, permite escalar workers independientemente
- **Particionamiento:** Por user_id para garantizar orden por usuario
- **Idempotencia:** Deduplication key para evitar duplicados
- **Rate Limiting:** Por canal (email providers tienen limites)
- **Circuit Breaker:** Si un provider falla, failover al siguiente
- **Dead Letter Queue:** Mensajes que fallan despues de N reintentos
- **Observabilidad:** Metricas de delivery rate, latencia, tasa de error

## 2. Explica el CAP Theorem y como aplica en microservicios

**Respuesta:**

**CAP:** En un sistema distribuido, solo puedes garantizar 2 de 3:
- **Consistency:** Todos los nodos ven los mismos datos al mismo tiempo
- **Availability:** Toda peticion recibe respuesta (exitosa o fallida)
- **Partition Tolerance:** El sistema sigue funcionando ante particiones de red

En la practica, las particiones de red siempre ocurren, asi que la decision real es **CP vs AP:**

| Patron | Tipo | Ejemplo |
|--------|------|---------|
| Base de datos unica | CP | PostgreSQL con replicas sincronas |
| Eventual consistency | AP | Cassandra, DynamoDB |
| Saga Pattern | AP | Transacciones distribuidas |
| Two-Phase Commit | CP | Transacciones XA (evitar si es posible) |

**Decision arquitectonica:** Para un e-commerce:
- **Inventario:** CP - no vender lo que no hay
- **Catalogo:** AP - mejor mostrar datos stale que no mostrar nada
- **Carrito:** AP - eventual consistency es aceptable

## 3. ¿Como manejas transacciones distribuidas en microservicios?

**Respuesta:**

**Saga Pattern** con dos variantes:

```java
// Orquestracion (Saga Orchestrator)
@Service
public class OrderSagaOrchestrator {

    public void createOrder(OrderRequest request) {
        try {
            // Step 1: Reservar inventario
            inventoryService.reserve(request.items());

            // Step 2: Procesar pago
            paymentService.charge(request.payment());

            // Step 3: Confirmar orden
            orderService.confirm(request.orderId());

        } catch (PaymentFailedException e) {
            // Compensacion: liberar inventario
            inventoryService.release(request.items());
            orderService.cancel(request.orderId());
            throw e;
        }
    }
}
```

**Coreografia** (Event-driven):
- Cada servicio publica eventos al completar su paso
- Otros servicios escuchan y reaccionan
- Mas desacoplado pero mas dificil de debuggear

**Cuando usar cada uno:**
- **Orquestracion:** < 5 pasos, logica compleja de compensacion, necesitas visibilidad
- **Coreografia:** Servicios muy independientes, equipos separados, alta escala

## 4. ¿Como identificas y manejas technical debt?

**Respuesta:**

**Framework de clasificacion:**

| Tipo | Impacto | Ejemplo | Accion |
|------|---------|---------|--------|
| Deliberado-prudente | Bajo a corto plazo | "Sabemos que deberiamos refactorizar pero entregamos primero" | Ticket con deadline |
| Deliberado-imprudente | Alto | "No tenemos tiempo para tests" | Escalar inmediatamente |
| Inadvertido-prudente | Medio | "Ahora que sabemos mas, lo hariamos distinto" | Refactorizar incrementalmente |
| Inadvertido-imprudente | Alto | Codigo espagueti por inexperiencia | Training + refactor planificado |

**Estrategia de pago:**
1. **Medir:** Metricas de deployment frequency, change failure rate, MTTR
2. **Priorizar:** Impacto en velocidad del equipo vs esfuerzo de correccion
3. **Regla 20%:** Dedicar ~20% del sprint a pagar deuda tecnica
4. **Boy Scout Rule:** Dejar el codigo mejor de como lo encontraste
5. **Strangler Fig:** Para legacy, reemplazar incrementalmente

## 5. ¿Como diseñas un sistema event-driven con CQRS?

**Respuesta:**

```mermaid
graph TD
    subgraph "Command Side"
        CMD[Command API] --> AGG[Aggregate]
        AGG --> ES[Event Store]
        ES --> BUS[Event Bus]
    end

    subgraph "Query Side"
        BUS --> P1[Projector 1]
        BUS --> P2[Projector 2]
        P1 --> RM1[Read Model - SQL]
        P2 --> RM2[Read Model - Elasticsearch]
    end

    subgraph "Queries"
        Q1[Query API] --> RM1
        Q2[Search API] --> RM2
    end
```

```java
// Command side - Event Sourcing
public class OrderAggregate {
    private OrderId id;
    private OrderStatus status;
    private List<DomainEvent> uncommittedEvents = new ArrayList<>();

    public void place(PlaceOrderCommand cmd) {
        if (status != null) throw new IllegalStateException("Order already exists");
        apply(new OrderPlacedEvent(cmd.orderId(), cmd.items(), cmd.total()));
    }

    public void confirm(ConfirmOrderCommand cmd) {
        if (status != OrderStatus.PLACED) throw new IllegalStateException("Cannot confirm");
        apply(new OrderConfirmedEvent(id, Instant.now()));
    }

    private void apply(DomainEvent event) {
        when(event); // Muta estado
        uncommittedEvents.add(event);
    }

    private void when(DomainEvent event) {
        switch (event) {
            case OrderPlacedEvent e -> { this.id = e.orderId(); this.status = OrderStatus.PLACED; }
            case OrderConfirmedEvent e -> { this.status = OrderStatus.CONFIRMED; }
            default -> {}
        }
    }
}

// Query side - Projector
@Component
public class OrderSummaryProjector {

    @EventHandler
    public void on(OrderPlacedEvent event) {
        orderSummaryRepository.save(new OrderSummary(
            event.orderId(), event.total(), "PLACED", event.timestamp()
        ));
    }

    @EventHandler
    public void on(OrderConfirmedEvent event) {
        orderSummaryRepository.updateStatus(event.orderId(), "CONFIRMED");
    }
}
```

## 6. ¿Como escalaras una API que recibe 100K requests/segundo?

**Respuesta:**

**Capas de escalamiento:**

1. **CDN/Edge:** Cachear respuestas estaticas y semi-estaticas
2. **Load Balancer:** Distribuir entre instancias (round-robin, least connections)
3. **API Gateway:** Rate limiting, authentication, routing
4. **Application:** Horizontal scaling (stateless), async processing
5. **Cache:** Redis para hot data (session, catalogo, rate counters)
6. **Database:** Read replicas, connection pooling, sharding si es necesario

**Optimizaciones clave:**
- Connection pooling (HikariCP: max-pool-size basado en CPU cores)
- Cache agresivo con invalidacion inteligente
- Async para I/O (WebFlux o Virtual Threads en Java 21)
- Pagination obligatoria en listados
- Compresion gzip/brotli en responses
- Database indexes optimizados

## 7. ¿Cuando elegir microservicios vs monolito modular?

| Factor | Monolito Modular | Microservicios |
|--------|-----------------|----------------|
| Equipo | < 10 devs | 10+ devs, multiples equipos |
| Dominio | Bien definido | Limites claros entre bounded contexts |
| Deployment | Junto pero modular | Independiente por servicio |
| Complejidad operativa | Baja | Alta (K8s, service mesh, observability) |
| Consistencia de datos | Transacciones ACID | Eventual consistency, Sagas |
| Time to market inicial | Rapido | Lento (infraestructura necesaria) |

**Recomendacion:** Empezar con monolito modular, extraer a microservicios cuando haya dolor real (deployment coupling, scaling needs, team independence).

## 8. ¿Como implementas observabilidad en un sistema distribuido?

**Los 3 pilares:**

1. **Logs:** Structured logging (JSON), correlation IDs
2. **Metrics:** RED method (Rate, Errors, Duration), USE method (Utilization, Saturation, Errors)
3. **Traces:** Distributed tracing con OpenTelemetry

```java
// Correlation ID propagation
@Component
public class CorrelationFilter implements Filter {
    @Override
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
            throws IOException, ServletException {
        String correlationId = ((HttpServletRequest) req).getHeader("X-Correlation-ID");
        if (correlationId == null) correlationId = UUID.randomUUID().toString();
        MDC.put("correlationId", correlationId);
        try {
            chain.doFilter(req, res);
        } finally {
            MDC.remove("correlationId");
        }
    }
}
```

## 9. ¿Como manejas breaking changes en APIs publicas?

**Estrategia de versionado:**
- URL versioning: `/api/v1/users`, `/api/v2/users`
- Header versioning: `Accept: application/vnd.company.v2+json`
- Deprecation policy: Mantener N-1 por 6-12 meses
- Feature flags para transiciones graduales
- Consumer-driven contract testing (Pact)

## 10. ¿Como tomas decisiones arquitectonicas y las comunicas?

**ADR (Architecture Decision Records):**

```markdown
# ADR-001: Usar Event Sourcing para el modulo de pagos

## Status: Accepted
## Context: Necesitamos auditoria completa y reconstruir estado historico
## Decision: Implementar Event Sourcing con Kafka como event store
## Consequences:
- (+) Auditoria completa gratis
- (+) Temporal queries
- (-) Complejidad de infraestructura
- (-) Eventual consistency
```

**Proceso de decision:**
1. Identificar el problema y constraints
2. Investigar opciones (minimo 3)
3. Prototipar si hay incertidumbre alta
4. Documentar en ADR
5. Comunicar al equipo con contexto
6. Revisar y ajustar despues de implementar

## 11. ¿Que metricas usas para medir la salud de un equipo de ingenieria?

**DORA Metrics:**
- **Deployment Frequency:** Que tan seguido desplegamos (goal: multiple/dia)
- **Lead Time for Changes:** De commit a produccion (goal: < 1 dia)
- **Change Failure Rate:** % de deploys que causan incidentes (goal: < 15%)
- **Mean Time to Recovery (MTTR):** Tiempo para recuperarse de un fallo (goal: < 1 hora)

## 12. ¿Como diseñas un sistema de rate limiting distribuido?

```java
// Token Bucket con Redis (distribuido)
@Component
public class DistributedRateLimiter {

    private final StringRedisTemplate redis;

    public boolean isAllowed(String clientId, int maxRequests, Duration window) {
        String key = "rate:" + clientId;
        Long current = redis.opsForValue().increment(key);

        if (current == 1) {
            redis.expire(key, window);
        }

        return current <= maxRequests;
    }
}

// Sliding Window con Redis Sorted Set (mas preciso)
public boolean isAllowedSlidingWindow(String clientId, int maxRequests, Duration window) {
    String key = "rate:sliding:" + clientId;
    long now = Instant.now().toEpochMilli();
    long windowStart = now - window.toMillis();

    redis.opsForZSet().removeRangeByScore(key, 0, windowStart);
    Long count = redis.opsForZSet().size(key);

    if (count != null && count < maxRequests) {
        redis.opsForZSet().add(key, UUID.randomUUID().toString(), now);
        redis.expire(key, window);
        return true;
    }
    return false;
}
```

## 13. ¿Como migras un monolito a microservicios sin downtime?

**Strangler Fig Pattern:**

1. **Identificar bounded context** a extraer (el mas independiente primero)
2. **Crear el nuevo servicio** con su propia BD
3. **Dual write/read** temporal durante migracion de datos
4. **Proxy/Router** que envia trafico gradualmente al nuevo servicio
5. **Feature flag** para rollback instantaneo
6. **Eliminar codigo viejo** del monolito una vez estable

## 14. ¿Que estrategia usas para database migrations en sistemas criticos?

- **Expand-Contract pattern:** Agregar primero, migrar, luego remover lo viejo
- **Blue-Green databases:** Dos schemas, switch atomico
- **Zero-downtime migrations:** Nunca hacer ALTER que bloquee tabla (ej: no renombrar columnas directamente)
- **Flyway/Liquibase:** Migraciones versionadas y reproducibles
- **Backward compatible:** Cada migracion debe funcionar con la version N y N+1 del codigo

## 15. ¿Como diseñas un sistema resiliente ante fallos?

**Patrones de resiliencia:**
- **Circuit Breaker:** Evitar cascading failures (Resilience4j)
- **Bulkhead:** Aislar pools de recursos por servicio
- **Retry con backoff:** Para errores transitorios
- **Timeout:** Nunca esperar indefinidamente
- **Fallback:** Respuesta degradada es mejor que no responder
- **Health checks:** Liveness + Readiness en K8s

```java
@CircuitBreaker(name = "paymentService", fallbackMethod = "paymentFallback")
@Retry(name = "paymentService")
@TimeLimiter(name = "paymentService")
public CompletableFuture<PaymentResponse> processPayment(PaymentRequest request) {
    return CompletableFuture.supplyAsync(() -> paymentClient.charge(request));
}

public CompletableFuture<PaymentResponse> paymentFallback(PaymentRequest request, Throwable t) {
    // Encolar para procesamiento posterior
    paymentQueue.enqueue(request);
    return CompletableFuture.completedFuture(PaymentResponse.pending());
}
```
