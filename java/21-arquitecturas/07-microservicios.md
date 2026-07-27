# 07 - Microservicios con Spring Boot 3.x

## Que son los Microservicios?

Los microservicios son un estilo arquitectonico que estructura una aplicacion como una coleccion
de servicios pequenos, independientes, que se comunican entre si. Cada servicio se despliega,
escala y desarrolla de forma independiente.

## Arquitectura de Microservicios

```mermaid
graph TB
    subgraph "API Gateway"
        GW[Spring Cloud Gateway]
    end

    subgraph "Servicios de Negocio"
        S1[Servicio Pedidos]
        S2[Servicio Productos]
        S3[Servicio Usuarios]
        S4[Servicio Pagos]
    end

    subgraph "Infraestructura"
        SR[Service Registry / Eureka]
        CF[Config Server]
        MQ[RabbitMQ / Kafka]
    end

    subgraph "Bases de Datos"
        DB1[(PostgreSQL)]
        DB2[(MongoDB)]
        DB3[(PostgreSQL)]
        DB4[(Redis)]
    end

    GW --> S1
    GW --> S2
    GW --> S3
    GW --> S4

    S1 --> DB1
    S2 --> DB2
    S3 --> DB3
    S4 --> DB4

    S1 --> MQ
    S4 --> MQ

    S1 -.->|Registra| SR
    S2 -.->|Registra| SR
    S3 -.->|Registra| SR
    S4 -.->|Registra| SR

    S1 -.->|Config| CF
    S2 -.->|Config| CF

    style GW fill:#2196F3,color:#fff
    style SR fill:#FF9800,color:#fff
    style MQ fill:#9C27B0,color:#fff
```

## Monolito vs Microservicios

| Aspecto | Monolito | Microservicios |
|---------|----------|----------------|
| Despliegue | Todo junto | Independiente por servicio |
| Escalabilidad | Vertical | Horizontal por servicio |
| Tecnologia | Una sola stack | Poliglota |
| Base de datos | Compartida | Una por servicio |
| Complejidad | En el codigo | En la infraestructura |
| Equipos | Un equipo grande | Equipos pequenos por servicio |
| Latencia | Baja (llamadas en proceso) | Mayor (llamadas de red) |
| Consistencia | ACID | Eventual |

## Implementacion con Spring Boot 3.x

### 1. Servicio de Productos (Ejemplo Base)

```java
// Dependencias en pom.xml / build.gradle
// spring-boot-starter-web
// spring-boot-starter-data-jpa
// spring-cloud-starter-netflix-eureka-client
// spring-boot-starter-actuator

// Aplicacion principal
@SpringBootApplication
@EnableDiscoveryClient // Registro en Eureka
public class ProductoServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(ProductoServiceApplication.class, args);
    }
}
```

### 2. Configuracion del Servicio

```yaml
# application.yml del servicio de productos
spring:
  application:
    name: producto-service   # Nombre para Service Discovery
  datasource:
    url: jdbc:postgresql://localhost:5432/productos_db
    username: ${DB_USER:admin}
    password: ${DB_PASS:secret}
  jpa:
    hibernate:
      ddl-auto: validate
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect

server:
  port: 8081

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
  instance:
    prefer-ip-address: true

# Actuator para health checks
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      show-details: always
```

### 3. API Gateway con Spring Cloud Gateway

```java
// Gateway que rutea todas las peticiones a los microservicios
@SpringBootApplication
public class GatewayApplication {
    public static void main(String[] args) {
        SpringApplication.run(GatewayApplication.class, args);
    }
}
```

```yaml
# application.yml del Gateway
spring:
  application:
    name: api-gateway
  cloud:
    gateway:
      routes:
        - id: producto-service
          uri: lb://producto-service    # Load Balancer via Eureka
          predicates:
            - Path=/api/productos/**
          filters:
            - StripPrefix=1
            - name: CircuitBreaker      # Resiliencia
              args:
                name: productoCB
                fallbackUri: forward:/fallback/productos

        - id: pedido-service
          uri: lb://pedido-service
          predicates:
            - Path=/api/pedidos/**
          filters:
            - StripPrefix=1

        - id: usuario-service
          uri: lb://usuario-service
          predicates:
            - Path=/api/usuarios/**
          filters:
            - StripPrefix=1

      # Rate Limiting global
      default-filters:
        - name: RequestRateLimiter
          args:
            redis-rate-limiter.replenishRate: 10
            redis-rate-limiter.burstCapacity: 20
```

### 4. Service Registry (Eureka)

```java
// Servidor Eureka - Registro y descubrimiento de servicios
@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(EurekaServerApplication.class, args);
    }
}
```

```yaml
# application.yml de Eureka
server:
  port: 8761

eureka:
  client:
    register-with-eureka: false  # El server no se registra a si mismo
    fetch-registry: false
  server:
    wait-time-in-ms-when-sync-empty: 0
```

### 5. Comunicacion entre Servicios

```java
// Comunicacion sincrona con WebClient (recomendado sobre RestTemplate)
// RestTemplate esta deprecated en Spring 6
package com.example.pedido.client;

import org.springframework.stereotype.Component;
import org.springframework.web.reactive.function.client.WebClient;

@Component
public class ProductoClient {

    private final WebClient webClient;

    // WebClient con Load Balancer integrado
    public ProductoClient(WebClient.Builder webClientBuilder) {
        this.webClient = webClientBuilder
            .baseUrl("http://producto-service") // Nombre logico del servicio en Eureka
            .build();
    }

    public ProductoDTO obtenerProducto(Long productoId) {
        return webClient.get()
            .uri("/api/productos/{id}", productoId)
            .retrieve()
            .onStatus(
                status -> status.is4xxClientError(),
                response -> Mono.error(new ProductoNoEncontradoException(productoId))
            )
            .bodyToMono(ProductoDTO.class)
            .block(); // Bloquea para uso sincrono
    }

    // Version reactiva (no bloqueante)
    public Mono<ProductoDTO> obtenerProductoReactivo(Long productoId) {
        return webClient.get()
            .uri("/api/productos/{id}", productoId)
            .retrieve()
            .bodyToMono(ProductoDTO.class);
    }
}
```

### 6. Comunicacion Asincrona con RabbitMQ

```java
// Publicar eventos via RabbitMQ
package com.example.pedido.messaging;

import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.stereotype.Component;

@Component
public class PedidoEventPublisher {

    private final RabbitTemplate rabbitTemplate;

    public PedidoEventPublisher(RabbitTemplate rabbitTemplate) {
        this.rabbitTemplate = rabbitTemplate;
    }

    public void publicarPedidoCreado(PedidoCreadoEvent evento) {
        // Exchange: pedidos, Routing key: pedido.creado
        rabbitTemplate.convertAndSend("pedidos-exchange", "pedido.creado", evento);
    }
}

// Consumir eventos en otro servicio
package com.example.inventario.messaging;

import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.stereotype.Component;

@Component
public class PedidoEventListener {

    private final InventarioService inventarioService;

    public PedidoEventListener(InventarioService inventarioService) {
        this.inventarioService = inventarioService;
    }

    @RabbitListener(queues = "inventario-pedidos-queue")
    public void onPedidoCreado(PedidoCreadoEvent evento) {
        // Reservar stock cuando se crea un pedido
        evento.lineas().forEach(linea ->
            inventarioService.reservarStock(linea.productoId(), linea.cantidad())
        );
    }
}
```

### 7. Resiliencia con Resilience4j

```java
// Circuit Breaker, Retry, Rate Limiter con Resilience4j
package com.example.pedido.service;

import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import io.github.resilience4j.retry.annotation.Retry;
import io.github.resilience4j.timelimiter.annotation.TimeLimiter;
import org.springframework.stereotype.Service;

@Service
public class PedidoService {

    private final ProductoClient productoClient;

    public PedidoService(ProductoClient productoClient) {
        this.productoClient = productoClient;
    }

    @CircuitBreaker(name = "productoService", fallbackMethod = "fallbackProducto")
    @Retry(name = "productoService")           // Reintenta en caso de fallo
    @TimeLimiter(name = "productoService")      // Timeout
    public ProductoDTO obtenerProducto(Long id) {
        return productoClient.obtenerProducto(id);
    }

    // Fallback: se ejecuta cuando el circuit breaker esta abierto
    private ProductoDTO fallbackProducto(Long id, Throwable throwable) {
        // Retornar datos en cache o valor por defecto
        return new ProductoDTO(id, "Producto no disponible", BigDecimal.ZERO);
    }
}
```

```yaml
# Configuracion de Resilience4j
resilience4j:
  circuitbreaker:
    instances:
      productoService:
        sliding-window-size: 10            # Ventana de 10 llamadas
        failure-rate-threshold: 50         # 50% de fallos abre el circuito
        wait-duration-in-open-state: 10s   # Espera 10s antes de semi-abrir
        permitted-number-of-calls-in-half-open-state: 3
  retry:
    instances:
      productoService:
        max-attempts: 3
        wait-duration: 1s
  timelimiter:
    instances:
      productoService:
        timeout-duration: 3s
```

### 8. Trazabilidad Distribuida

```java
// Spring Boot 3.x usa Micrometer Tracing (reemplaza Spring Cloud Sleuth)
// Agrega traceId y spanId automaticamente a los logs

// Dependencia: micrometer-tracing-bridge-brave + zipkin-reporter-brave

// application.yml
// management:
//   tracing:
//     sampling:
//       probability: 1.0  # 100% de trazas en desarrollo
//   zipkin:
//     tracing:
//       endpoint: http://localhost:9411/api/v2/spans
```

## Patrones de Microservicios

```mermaid
graph TD
    subgraph "Patrones de Comunicacion"
        P1[API Gateway]
        P2[Service Discovery]
        P3[Load Balancing]
    end

    subgraph "Patrones de Datos"
        P4[Database per Service]
        P5[Saga Pattern]
        P6[Event Sourcing]
    end

    subgraph "Patrones de Resiliencia"
        P7[Circuit Breaker]
        P8[Retry]
        P9[Bulkhead]
    end

    subgraph "Patrones de Observabilidad"
        P10[Distributed Tracing]
        P11[Health Check]
        P12[Log Aggregation]
    end
```

## Saga Pattern para Transacciones Distribuidas

| Tipo | Descripcion | Uso |
|------|-------------|-----|
| **Coreografia** | Cada servicio publica eventos y escucha eventos | Flujos simples |
| **Orquestacion** | Un orquestador central coordina los pasos | Flujos complejos |

## Docker Compose para Desarrollo

```yaml
# docker-compose.yml para levantar toda la infraestructura
version: '3.8'
services:
  eureka:
    build: ./eureka-server
    ports:
      - "8761:8761"

  gateway:
    build: ./api-gateway
    ports:
      - "8080:8080"
    depends_on:
      - eureka
    environment:
      - EUREKA_URI=http://eureka:8761/eureka/

  producto-service:
    build: ./producto-service
    depends_on:
      - eureka
      - postgres-productos
    environment:
      - DB_HOST=postgres-productos
      - EUREKA_URI=http://eureka:8761/eureka/

  postgres-productos:
    image: postgres:16
    environment:
      POSTGRES_DB: productos_db
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data

  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "5672:5672"
      - "15672:15672"

volumes:
  pgdata:
```

## Errores Comunes

1. **Microservicios demasiado pequenos** (nano-servicios) - Genera overhead de red
2. **Base de datos compartida** - Viola el principio de independencia
3. **Comunicacion sincrona excesiva** - Crea acoplamiento temporal
4. **No implementar circuit breaker** - Fallos en cascada
5. **No centralizar logs y trazas** - Debugging imposible

## Checklist de Produccion

- [ ] Health checks configurados en cada servicio
- [ ] Circuit breakers en todas las llamadas inter-servicio
- [ ] Logs centralizados (ELK, Loki)
- [ ] Trazabilidad distribuida (Zipkin, Jaeger)
- [ ] Metricas con Prometheus + Grafana
- [ ] Rate limiting en el API Gateway
- [ ] Secrets en vault (no en codigo)

## Ejercicios

1. Crear un sistema e-commerce con 3 microservicios
2. Implementar comunicacion asincrona con RabbitMQ/Kafka
3. Agregar circuit breaker con fallback
4. Configurar trazabilidad distribuida con Zipkin

## Links

- [Spring Cloud](https://spring.io/projects/spring-cloud)
- [Microservices Patterns - Chris Richardson](https://microservices.io/patterns/)
- [12 Factor App](https://12factor.net/)
