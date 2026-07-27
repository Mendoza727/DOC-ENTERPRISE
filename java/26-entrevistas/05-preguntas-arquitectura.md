# 05 - Preguntas de Arquitectura

## 1. Explica la diferencia entre Hexagonal, Clean Architecture y Onion

```mermaid
graph TD
    subgraph "Hexagonal / Ports & Adapters"
        direction TB
        HA[Adapters Externos] --> HP[Ports - Interfaces]
        HP --> HD[Domain Core]
    end

    subgraph "Clean Architecture"
        direction TB
        CF[Frameworks/Drivers] --> CA[Interface Adapters]
        CA --> CU[Use Cases]
        CU --> CE[Entities]
    end

    subgraph "Onion"
        direction TB
        OI[Infrastructure] --> OA[Application Services]
        OA --> OD[Domain Services]
        OD --> OE[Domain Model]
    end
```

| Aspecto | Hexagonal | Clean Architecture | Onion |
|---------|-----------|-------------------|-------|
| Autor | Alistair Cockburn | Robert C. Martin | Jeffrey Palermo |
| Concepto central | Ports & Adapters | Dependency Rule | Capas concentricas |
| Dominio | Centro | Entities | Domain Model |
| Entrada/Salida | Adapters | Frameworks | Infrastructure |
| Similitudes | Todas comparten: dominio al centro, dependencias apuntan hacia adentro, infraestructura externa |

**En la practica son equivalentes.** La diferencia es la terminologia.

## 2. ¿Como implementas DDD en un proyecto real?

### Strategic DDD

```mermaid
graph TD
    subgraph "E-Commerce - Bounded Contexts"
        OC[Order Context] ---|ACL| PC[Payment Context]
        OC ---|Published Language| IC[Inventory Context]
        OC ---|Shared Kernel| SC[Shipping Context]
        UC[User Context] ---|Conformist| OC
    end
```

### Tactical DDD

```java
// Aggregate Root
public class Order {
    private OrderId id;
    private CustomerId customerId;
    private List<OrderLine> lines;  // Entidades dentro del aggregate
    private Money total;            // Value Object
    private OrderStatus status;

    // Solo el Aggregate Root expone comportamiento
    public void addItem(ProductId productId, int quantity, Money unitPrice) {
        if (status != OrderStatus.DRAFT) {
            throw new BusinessRuleException("Cannot modify confirmed order");
        }
        OrderLine line = new OrderLine(productId, quantity, unitPrice);
        lines.add(line);
        recalculateTotal();
    }

    public void confirm() {
        if (lines.isEmpty()) {
            throw new BusinessRuleException("Cannot confirm empty order");
        }
        this.status = OrderStatus.CONFIRMED;
        registerEvent(new OrderConfirmedEvent(id, customerId, total));
    }
}

// Value Object - inmutable, igualdad por valor
public record Money(BigDecimal amount, Currency currency) {
    public Money {
        if (amount.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Amount cannot be negative");
        }
    }

    public Money add(Money other) {
        assertSameCurrency(other);
        return new Money(amount.add(other.amount), currency);
    }
}

// Domain Event
public record OrderConfirmedEvent(
    OrderId orderId,
    CustomerId customerId,
    Money total,
    Instant occurredAt
) implements DomainEvent {
    public OrderConfirmedEvent(OrderId orderId, CustomerId customerId, Money total) {
        this(orderId, customerId, total, Instant.now());
    }
}

// Repository - solo para Aggregate Roots
public interface OrderRepository {
    Optional<Order> findById(OrderId id);
    void save(Order order);
}
```

## 3. ¿Cuando usar CQRS? ¿Y Event Sourcing?

**CQRS (sin Event Sourcing):**
- Lectura y escritura tienen modelos de datos diferentes
- Read model optimizado para queries (desnormalizado)
- Write model con reglas de negocio (normalizado)
- **Usar cuando:** Reads >> Writes, queries complejas, diferentes requisitos de escalado

**Event Sourcing:**
- Estado = replay de eventos desde el inicio
- **Usar cuando:** Auditoria total requerida, temporal queries, undo/redo, regulaciones
- **NO usar:** CRUD simple, requisitos de latencia extrema en reads

## 4. ¿Como aplicas SOLID en un proyecto real de Spring Boot?

```java
// S - Single Responsibility
// MALO: Un servicio que hace todo
@Service
public class UserService {
    public User create(UserRequest r) { /* ... */ }
    public void sendWelcomeEmail(User u) { /* ... */ } // No pertenece aqui
    public byte[] generateReport() { /* ... */ }       // Tampoco
}

// BIEN: Cada clase una responsabilidad
@Service public class UserService { /* CRUD de usuarios */ }
@Service public class NotificationService { /* Enviar emails/SMS */ }
@Service public class ReportService { /* Generar reportes */ }

// O - Open/Closed (abierto a extension, cerrado a modificacion)
// Patron Strategy con Spring
public interface PaymentProcessor {
    boolean supports(PaymentMethod method);
    PaymentResult process(PaymentRequest request);
}

@Component
public class CreditCardProcessor implements PaymentProcessor {
    public boolean supports(PaymentMethod m) { return m == PaymentMethod.CREDIT_CARD; }
    public PaymentResult process(PaymentRequest r) { /* ... */ }
}

@Component
public class PayPalProcessor implements PaymentProcessor {
    public boolean supports(PaymentMethod m) { return m == PaymentMethod.PAYPAL; }
    public PaymentResult process(PaymentRequest r) { /* ... */ }
}

@Service
public class PaymentService {
    private final List<PaymentProcessor> processors; // Spring inyecta todos

    public PaymentResult pay(PaymentRequest request) {
        return processors.stream()
            .filter(p -> p.supports(request.method()))
            .findFirst()
            .orElseThrow(() -> new UnsupportedPaymentException(request.method()))
            .process(request);
    }
}

// L - Liskov Substitution
// Subtipos deben ser substituibles sin romper el programa
// D - Dependency Inversion
// Depender de abstracciones (interfaces), no de implementaciones concretas
// I - Interface Segregation
// Interfaces pequeñas y especificas, no una interfaz gigante
```

## 5. ¿Como decides entre API Gateway patterns?

| Pattern | Cuando | Herramientas |
|---------|--------|--------------|
| Single Gateway | Pocos servicios, un equipo | Spring Cloud Gateway, Kong |
| BFF (Backend for Frontend) | Multiples clientes (web, mobile, IoT) | Un gateway por cliente |
| Gateway per Team | Muchos equipos independientes | Cada equipo su gateway |
| Service Mesh | Comunicacion service-to-service | Istio, Linkerd |

## 6. ¿Como manejas la comunicacion entre microservicios?

| Tipo | Patron | Uso | Herramienta |
|------|--------|-----|-------------|
| Sincrono | Request/Response | Queries, acciones inmediatas | REST, gRPC |
| Asincrono | Event-driven | Notificaciones, procesos largos | Kafka, RabbitMQ |
| Asincrono | Command Queue | Tareas delegadas | SQS, RabbitMQ |

**Regla general:** Asincrono por defecto, sincrono solo cuando necesitas respuesta inmediata.

## 7. ¿Que es el Saga Pattern y como lo implementas?

**Tipos:**
- **Choreography:** Cada servicio escucha eventos y decide (descentralizado)
- **Orchestration:** Un coordinador central dirige la saga (centralizado)

**Cuando usar Orchestration:**
- Flujos complejos con muchos pasos
- Necesitas visibilidad del estado de la saga
- Logica de compensacion compleja

**Cuando usar Choreography:**
- Servicios muy independientes
- Pocos pasos (2-3)
- Equipos separados que no quieren depender de un orquestador

## 8. ¿Como implementas Circuit Breaker?

```java
// Con Resilience4j
@Configuration
public class ResilienceConfig {
    @Bean
    public CircuitBreakerConfig circuitBreakerConfig() {
        return CircuitBreakerConfig.custom()
            .slidingWindowSize(10)           // Evalua ultimas 10 llamadas
            .failureRateThreshold(50)        // Abre si 50%+ falla
            .waitDurationInOpenState(Duration.ofSeconds(30)) // Espera 30s antes de half-open
            .permittedNumberOfCallsInHalfOpenState(3) // 3 llamadas de prueba
            .build();
    }
}
```

```mermaid
graph LR
    CLOSED[Closed - Normal] -->|Failure rate > threshold| OPEN[Open - Falla rapido]
    OPEN -->|Wait duration expires| HALF[Half-Open - Prueba]
    HALF -->|Success| CLOSED
    HALF -->|Failure| OPEN

    style CLOSED fill:#4CAF50,color:#fff
    style OPEN fill:#f44336,color:#fff
    style HALF fill:#FFC107,color:#000
```

## 9. ¿Database per Service o Shared Database?

| Aspecto | Database per Service | Shared Database |
|---------|---------------------|-----------------|
| Autonomia | Total | Limitada |
| Consistencia | Eventual (Sagas) | ACID |
| Schema changes | Sin coordinacion | Requiere coordinacion |
| Queries cross-service | API calls o CQRS | JOINs directos |
| Complejidad | Alta | Baja |
| **Recomendacion** | Microservicios maduros | Monolito modular, equipos pequeños |

## 10. ¿Como diseñas una API idempotente?

```java
// Idempotency key en el header
@PostMapping("/payments")
public ResponseEntity<PaymentResponse> createPayment(
        @RequestHeader("Idempotency-Key") String idempotencyKey,
        @RequestBody PaymentRequest request) {

    // Verificar si ya se proceso
    Optional<PaymentResponse> existing = idempotencyStore.get(idempotencyKey);
    if (existing.isPresent()) {
        return ResponseEntity.ok(existing.get()); // Retorna el resultado previo
    }

    // Procesar
    PaymentResponse response = paymentService.process(request);

    // Guardar resultado con TTL
    idempotencyStore.save(idempotencyKey, response, Duration.ofHours(24));

    return ResponseEntity.status(HttpStatus.CREATED).body(response);
}
```

## 11. ¿Cuando usarias gRPC vs REST?

| Aspecto | REST | gRPC |
|---------|------|------|
| Formato | JSON (texto) | Protocol Buffers (binario) |
| Performance | Bueno | Excelente (10x mas rapido) |
| Streaming | No nativo (SSE/WebSocket) | Bidireccional nativo |
| Browser support | Total | Limitado (grpc-web) |
| Curva aprendizaje | Baja | Media |
| **Usar cuando** | APIs publicas, frontends | Service-to-service interno, alto throughput |

## 12. ¿Como garantizas consistencia de datos entre servicios?

**Patrones:**
1. **Outbox Pattern:** Guardar evento en tabla local + publicar asincrono
2. **CDC (Change Data Capture):** Debezium lee el WAL de PostgreSQL
3. **Saga con compensacion:** Revertir pasos previos si uno falla
4. **Idempotent Consumer:** Procesamiento seguro de mensajes duplicados

```java
// Outbox Pattern
@Transactional
public Order createOrder(OrderRequest request) {
    Order order = orderRepository.save(Order.from(request));

    // Guardar evento en la misma transaccion
    outboxRepository.save(new OutboxEvent(
        "OrderCreated",
        order.getId().toString(),
        objectMapper.writeValueAsString(OrderCreatedEvent.from(order))
    ));

    return order; // Un proceso separado publica los eventos del outbox
}
```

## 13. ¿Que es el Strangler Fig Pattern?

Estrategia para migrar gradualmente de un sistema legacy a uno nuevo:

1. Poner un **proxy/router** delante del monolito
2. Implementar nueva funcionalidad en el nuevo sistema
3. Redirigir trafico gradualmente endpoint por endpoint
4. El monolito se "estrangula" hasta desaparecer

**Ventaja:** Zero downtime, rollback facil, migracion incremental.

## 14. ¿Como diseñas para alta disponibilidad (99.99%)?

- **Multi-AZ deployment** (minimo 3 zonas de disponibilidad)
- **Auto-scaling** basado en metricas (CPU, request count, queue depth)
- **Health checks** con readiness y liveness separados
- **Graceful shutdown** (drenar conexiones antes de terminar)
- **Blue-green/Canary deployments** para zero-downtime
- **Database:** Multi-AZ RDS, read replicas, connection pooling
- **Cache:** Redis Cluster con failover automatico
- **Chaos Engineering:** Inyectar fallos controlados para validar resiliencia
