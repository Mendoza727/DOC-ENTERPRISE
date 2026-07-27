# Mensajeria: RabbitMQ y Apache Kafka con Spring

## Tabla de Contenidos

- [Introduccion a la Mensajeria](#introduccion-a-la-mensajeria)
- [RabbitMQ con Spring Boot](#rabbitmq-con-spring-boot)
- [Apache Kafka con Spring Boot](#apache-kafka-con-spring-boot)
- [Comparativa RabbitMQ vs Kafka](#comparativa-rabbitmq-vs-kafka)
- [Patrones de Mensajeria](#patrones-de-mensajeria)
- [Spring Cloud Stream](#spring-cloud-stream)
- [Ejercicios](#ejercicios)
- [FAQ](#faq)

---

## Introduccion a la Mensajeria

La mensajeria asincrona permite la comunicacion entre servicios sin acoplamiento temporal. El productor envia un mensaje a un broker y el consumidor lo procesa cuando puede.

### Beneficios

```mermaid
graph LR
    P[Productor] -->|Mensaje| B[Broker]
    B -->|Mensaje| C1[Consumidor 1]
    B -->|Mensaje| C2[Consumidor 2]
    B -->|Mensaje| C3[Consumidor 3]

    style B fill:#FF9800,color:white
```

| Beneficio | Descripcion |
|-----------|-------------|
| **Desacoplamiento** | Productor y consumidor no se conocen entre si |
| **Resiliencia** | Si el consumidor cae, los mensajes esperan en el broker |
| **Escalabilidad** | Multiples consumidores procesan en paralelo |
| **Peak shaving** | Absorbe picos de trafico sin saturar servicios |
| **Comunicacion asincrona** | El productor no espera respuesta inmediata |

---

## RabbitMQ con Spring Boot

RabbitMQ implementa el protocolo AMQP y es ideal para enrutamiento complejo de mensajes, colas de trabajo y patrones pub/sub.

### Conceptos Clave de RabbitMQ

```mermaid
graph LR
    P[Producer] -->|Publish| E[Exchange]
    E -->|Routing Key: pedidos.crear| Q1[Queue: cola-pedidos]
    E -->|Routing Key: pedidos.cancelar| Q2[Queue: cola-cancelaciones]
    E -->|Routing Key: notif.*| Q3[Queue: cola-notificaciones]
    Q1 --> C1[Consumer 1]
    Q2 --> C2[Consumer 2]
    Q3 --> C3[Consumer 3]

    style E fill:#FF6600,color:white
```

| Concepto | Descripcion |
|----------|-------------|
| **Exchange** | Recibe mensajes y los enruta a colas segun reglas |
| **Queue** | Almacena mensajes hasta que un consumidor los procese |
| **Binding** | Vincula un exchange con una cola usando una routing key |
| **Routing Key** | Clave usada para determinar a que cola va el mensaje |

#### Tipos de Exchange

| Tipo | Comportamiento | Caso de Uso |
|------|---------------|-------------|
| **Direct** | Envia a la cola con routing key exacta | Tareas especificas |
| **Topic** | Patron con comodines (`*`, `#`) | Eventos por categoria |
| **Fanout** | Envia a todas las colas vinculadas | Broadcast |
| **Headers** | Enruta por headers del mensaje | Enrutamiento complejo |

### Configuracion

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-amqp</artifactId>
</dependency>
```

```yaml
# application.yml
spring:
  rabbitmq:
    host: ${RABBITMQ_HOST:localhost}
    port: ${RABBITMQ_PORT:5672}
    username: ${RABBITMQ_USER:guest}
    password: ${RABBITMQ_PASS:guest}
    virtual-host: /
    # Configuracion del listener
    listener:
      simple:
        acknowledge-mode: manual   # Confirmacion manual de mensajes
        prefetch: 10               # Maximo 10 mensajes sin confirmar por consumidor
        retry:
          enabled: true
          initial-interval: 1000ms
          max-attempts: 3
          multiplier: 2.0
        default-requeue-rejected: false  # No reencolar mensajes rechazados
    # Confirmacion del productor
    publisher-confirm-type: correlated
    publisher-returns: true
```

### Configuracion de Exchanges, Queues y Bindings

```java
@Configuration
public class RabbitMQConfig {

    // === Constantes ===
    public static final String EXCHANGE_PEDIDOS = "exchange.pedidos";
    public static final String QUEUE_PEDIDOS_CREAR = "cola.pedidos.crear";
    public static final String QUEUE_PEDIDOS_CANCELAR = "cola.pedidos.cancelar";
    public static final String QUEUE_NOTIFICACIONES = "cola.notificaciones";
    public static final String QUEUE_DLQ = "cola.pedidos.dlq";  // Dead Letter Queue

    public static final String RK_PEDIDO_CREADO = "pedido.creado";
    public static final String RK_PEDIDO_CANCELADO = "pedido.cancelado";

    // === Exchange ===
    @Bean
    public TopicExchange pedidosExchange() {
        return ExchangeBuilder
            .topicExchange(EXCHANGE_PEDIDOS)
            .durable(true)  // Sobrevive reinicios del broker
            .build();
    }

    // === Dead Letter Exchange ===
    @Bean
    public DirectExchange dlxExchange() {
        return ExchangeBuilder
            .directExchange("exchange.dlx")
            .durable(true)
            .build();
    }

    // === Queues ===
    @Bean
    public Queue colaPedidosCrear() {
        return QueueBuilder
            .durable(QUEUE_PEDIDOS_CREAR)
            .withArgument("x-dead-letter-exchange", "exchange.dlx")  // DLQ
            .withArgument("x-dead-letter-routing-key", "dlq")
            .withArgument("x-message-ttl", 60000)  // TTL: 60 segundos
            .build();
    }

    @Bean
    public Queue colaPedidosCancelar() {
        return QueueBuilder
            .durable(QUEUE_PEDIDOS_CANCELAR)
            .withArgument("x-dead-letter-exchange", "exchange.dlx")
            .withArgument("x-dead-letter-routing-key", "dlq")
            .build();
    }

    @Bean
    public Queue colaNotificaciones() {
        return QueueBuilder.durable(QUEUE_NOTIFICACIONES).build();
    }

    @Bean
    public Queue colaDLQ() {
        return QueueBuilder.durable(QUEUE_DLQ).build();
    }

    // === Bindings ===
    @Bean
    public Binding bindingPedidosCrear(Queue colaPedidosCrear, TopicExchange pedidosExchange) {
        return BindingBuilder
            .bind(colaPedidosCrear)
            .to(pedidosExchange)
            .with(RK_PEDIDO_CREADO);
    }

    @Bean
    public Binding bindingPedidosCancelar(Queue colaPedidosCancelar, TopicExchange pedidosExchange) {
        return BindingBuilder
            .bind(colaPedidosCancelar)
            .to(pedidosExchange)
            .with(RK_PEDIDO_CANCELADO);
    }

    // Notificaciones recibe TODOS los eventos de pedidos (comodin #)
    @Bean
    public Binding bindingNotificaciones(Queue colaNotificaciones, TopicExchange pedidosExchange) {
        return BindingBuilder
            .bind(colaNotificaciones)
            .to(pedidosExchange)
            .with("pedido.#");  // Recibe pedido.creado, pedido.cancelado, etc.
    }

    @Bean
    public Binding bindingDLQ(Queue colaDLQ, DirectExchange dlxExchange) {
        return BindingBuilder
            .bind(colaDLQ)
            .to(dlxExchange)
            .with("dlq");
    }

    // === Serializacion JSON ===
    @Bean
    public Jackson2JsonMessageConverter messageConverter() {
        ObjectMapper mapper = new ObjectMapper();
        mapper.registerModule(new JavaTimeModule());
        mapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
        return new Jackson2JsonMessageConverter(mapper);
    }

    @Bean
    public RabbitTemplate rabbitTemplate(ConnectionFactory connectionFactory,
                                         Jackson2JsonMessageConverter converter) {
        RabbitTemplate template = new RabbitTemplate(connectionFactory);
        template.setMessageConverter(converter);
        // Callback cuando el mensaje llega al exchange
        template.setConfirmCallback((correlationData, ack, cause) -> {
            if (!ack) {
                System.err.println("Mensaje no confirmado: " + cause);
            }
        });
        // Callback cuando el mensaje no puede ser enrutado a ninguna cola
        template.setReturnsCallback(returned -> {
            System.err.println("Mensaje retornado: " + returned.getMessage());
        });
        return template;
    }
}
```

### Productor de Mensajes

```java
// Evento que se envia como mensaje
public record PedidoEvent(
    Long pedidoId,
    Long clienteId,
    String productoNombre,
    int cantidad,
    BigDecimal total,
    String estado,
    LocalDateTime timestamp
) {
    public static PedidoEvent fromPedido(Pedido pedido) {
        return new PedidoEvent(
            pedido.getId(),
            pedido.getClienteId(),
            pedido.getProductoNombre(),
            pedido.getCantidad(),
            pedido.getTotal(),
            pedido.getEstado().name(),
            LocalDateTime.now()
        );
    }
}

// Servicio productor
@Service
@Slf4j
public class PedidoEventPublisher {

    private final RabbitTemplate rabbitTemplate;

    public PedidoEventPublisher(RabbitTemplate rabbitTemplate) {
        this.rabbitTemplate = rabbitTemplate;
    }

    // Publicar evento de pedido creado
    public void publicarPedidoCreado(Pedido pedido) {
        PedidoEvent event = PedidoEvent.fromPedido(pedido);
        log.info("Publicando evento PedidoCreado: pedidoId={}", pedido.getId());

        rabbitTemplate.convertAndSend(
            RabbitMQConfig.EXCHANGE_PEDIDOS,      // Exchange
            RabbitMQConfig.RK_PEDIDO_CREADO,      // Routing key
            event,                                 // Payload (se serializa a JSON)
            message -> {
                // Headers adicionales
                message.getMessageProperties().setHeader("evento", "PEDIDO_CREADO");
                message.getMessageProperties().setCorrelationId(UUID.randomUUID().toString());
                message.getMessageProperties().setContentType("application/json");
                return message;
            }
        );
    }

    // Publicar evento de pedido cancelado
    public void publicarPedidoCancelado(Pedido pedido) {
        PedidoEvent event = PedidoEvent.fromPedido(pedido);
        log.info("Publicando evento PedidoCancelado: pedidoId={}", pedido.getId());

        rabbitTemplate.convertAndSend(
            RabbitMQConfig.EXCHANGE_PEDIDOS,
            RabbitMQConfig.RK_PEDIDO_CANCELADO,
            event
        );
    }
}
```

### Consumidor de Mensajes

```java
@Service
@Slf4j
public class PedidoEventConsumer {

    private final InventarioService inventarioService;

    public PedidoEventConsumer(InventarioService inventarioService) {
        this.inventarioService = inventarioService;
    }

    // Consumir eventos de pedido creado
    @RabbitListener(queues = RabbitMQConfig.QUEUE_PEDIDOS_CREAR)
    public void procesarPedidoCreado(PedidoEvent event, Channel channel,
                                      @Header(AmqpHeaders.DELIVERY_TAG) long deliveryTag) {
        log.info("Recibido evento PedidoCreado: pedidoId={}", event.pedidoId());

        try {
            // Procesar el evento: reservar stock
            inventarioService.reservarStock(event.productoNombre(), event.cantidad());

            // Confirmar que el mensaje fue procesado correctamente (ACK)
            channel.basicAck(deliveryTag, false);
            log.info("Pedido {} procesado exitosamente", event.pedidoId());

        } catch (StockInsuficienteException e) {
            // Error de negocio: NO reencolar (va a DLQ)
            log.warn("Stock insuficiente para pedido {}: {}", event.pedidoId(), e.getMessage());
            channel.basicNack(deliveryTag, false, false);  // false = no requeue

        } catch (Exception e) {
            // Error tecnico: reencolar para reintentar
            log.error("Error procesando pedido {}: {}", event.pedidoId(), e.getMessage());
            channel.basicNack(deliveryTag, false, true);  // true = requeue
        }
    }

    // Consumir mensajes de la Dead Letter Queue
    @RabbitListener(queues = RabbitMQConfig.QUEUE_DLQ)
    public void procesarDLQ(Message message) {
        log.error("Mensaje en DLQ: headers={}, body={}",
            message.getMessageProperties().getHeaders(),
            new String(message.getBody()));

        // Guardar en base de datos para revision manual
        // O enviar alerta al equipo
    }
}

// Consumidor de notificaciones
@Service
@Slf4j
public class NotificacionConsumer {

    private final EmailService emailService;

    public NotificacionConsumer(EmailService emailService) {
        this.emailService = emailService;
    }

    // Recibe TODOS los eventos de pedidos gracias al binding con "pedido.#"
    @RabbitListener(queues = RabbitMQConfig.QUEUE_NOTIFICACIONES, concurrency = "3-5")
    public void procesarNotificacion(PedidoEvent event, Channel channel,
                                      @Header(AmqpHeaders.DELIVERY_TAG) long tag) {
        try {
            log.info("Enviando notificacion para pedido {}, estado: {}",
                event.pedidoId(), event.estado());

            emailService.enviarNotificacionPedido(event);

            channel.basicAck(tag, false);
        } catch (Exception e) {
            log.error("Error enviando notificacion: {}", e.getMessage());
            channel.basicNack(tag, false, false);
        }
    }
}
```

---

## Apache Kafka con Spring Boot

Apache Kafka es una plataforma de streaming distribuida, ideal para alto throughput, procesamiento de eventos en tiempo real y event sourcing.

### Conceptos Clave de Kafka

```mermaid
graph TD
    P1[Producer 1] --> T[Topic: pedidos]
    P2[Producer 2] --> T

    T --> PA0[Particion 0]
    T --> PA1[Particion 1]
    T --> PA2[Particion 2]

    PA0 --> CG1_C1[Consumer Group A - Consumer 1]
    PA1 --> CG1_C2[Consumer Group A - Consumer 2]
    PA2 --> CG1_C1

    PA0 --> CG2_C1[Consumer Group B - Consumer 1]
    PA1 --> CG2_C1
    PA2 --> CG2_C1

    style T fill:#231F20,color:white
```

| Concepto | Descripcion |
|----------|-------------|
| **Topic** | Canal logico de mensajes (como una tabla de log) |
| **Particion** | Subdivision de un topic para paralelismo |
| **Offset** | Posicion de un mensaje dentro de una particion |
| **Consumer Group** | Grupo de consumidores que comparten la lectura de un topic |
| **Broker** | Servidor Kafka que almacena los datos |
| **Key** | Clave del mensaje, determina la particion destino |

### Configuracion

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
```

```yaml
# application.yml
spring:
  kafka:
    bootstrap-servers: ${KAFKA_BROKERS:localhost:9092}

    # Configuracion del productor
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      acks: all                    # Confirmacion de todos los replicas
      retries: 3                   # Reintentos automaticos
      properties:
        enable.idempotence: true   # Evita duplicados
        max.in.flight.requests.per.connection: 5
        delivery.timeout.ms: 120000
        spring.json.add.type.headers: false

    # Configuracion del consumidor
    consumer:
      group-id: ${spring.application.name}
      auto-offset-reset: earliest    # Leer desde el inicio si no hay offset
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      enable-auto-commit: false      # Commit manual para control total
      properties:
        spring.json.trusted.packages: "com.miapp.eventos.*"
        spring.json.use.type.headers: false
        spring.json.value.default.type: "com.miapp.eventos.PedidoEvent"
        max.poll.records: 100        # Maximo 100 registros por poll
        max.poll.interval.ms: 300000

    # Listener
    listener:
      ack-mode: manual              # Confirmacion manual de offsets
      concurrency: 3                # 3 hilos consumidores
      type: batch                   # Procesar en lotes (o SINGLE para uno a uno)
```

### Configuracion Avanzada

```java
@Configuration
public class KafkaConfig {

    // === Topics ===
    @Bean
    public NewTopic topicPedidos() {
        return TopicBuilder.name("pedidos")
            .partitions(6)            // 6 particiones para paralelismo
            .replicas(3)              // 3 replicas para alta disponibilidad
            .config(TopicConfig.RETENTION_MS_CONFIG, "604800000")  // 7 dias
            .config(TopicConfig.CLEANUP_POLICY_CONFIG, "delete")
            .build();
    }

    @Bean
    public NewTopic topicPedidosDLT() {
        // Dead Letter Topic
        return TopicBuilder.name("pedidos.DLT")
            .partitions(1)
            .replicas(3)
            .config(TopicConfig.RETENTION_MS_CONFIG, "2592000000")  // 30 dias
            .build();
    }

    @Bean
    public NewTopic topicEventos() {
        return TopicBuilder.name("eventos-dominio")
            .partitions(12)
            .replicas(3)
            .config(TopicConfig.CLEANUP_POLICY_CONFIG, "compact")  // Event sourcing
            .build();
    }

    // === Productor con serializacion JSON ===
    @Bean
    public ProducerFactory<String, Object> producerFactory(KafkaProperties kafkaProperties) {
        Map<String, Object> props = kafkaProperties.buildProducerProperties(null);
        props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, JsonSerializer.class);
        props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);
        return new DefaultKafkaProducerFactory<>(props);
    }

    @Bean
    public KafkaTemplate<String, Object> kafkaTemplate(
            ProducerFactory<String, Object> producerFactory) {
        return new KafkaTemplate<>(producerFactory);
    }

    // === Consumidor con manejo de errores ===
    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, String> kafkaListenerContainerFactory(
            ConsumerFactory<String, String> consumerFactory,
            KafkaTemplate<String, Object> kafkaTemplate) {

        ConcurrentKafkaListenerContainerFactory<String, String> factory =
            new ConcurrentKafkaListenerContainerFactory<>();

        factory.setConsumerFactory(consumerFactory);
        factory.setConcurrency(3);
        factory.getContainerProperties().setAckMode(ContainerProperties.AckMode.MANUAL);

        // Error handler con reintentos y Dead Letter Topic
        factory.setCommonErrorHandler(new DefaultErrorHandler(
            new DeadLetterPublishingRecoverer(kafkaTemplate,
                (record, exception) -> new TopicPartition(record.topic() + ".DLT", 0)),
            new FixedBackOff(1000L, 3)  // 3 reintentos con 1 segundo entre cada uno
        ));

        return factory;
    }
}
```

### Productor Kafka

```java
@Service
@Slf4j
public class PedidoKafkaProducer {

    private final KafkaTemplate<String, Object> kafkaTemplate;

    private static final String TOPIC_PEDIDOS = "pedidos";

    public PedidoKafkaProducer(KafkaTemplate<String, Object> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    // Envio asincrono con callback
    public CompletableFuture<SendResult<String, Object>> publicarPedidoCreado(Pedido pedido) {
        PedidoEvent event = PedidoEvent.fromPedido(pedido);
        String key = String.valueOf(pedido.getClienteId());  // Misma key = misma particion

        log.info("Publicando en Kafka: topic={}, key={}, pedidoId={}",
            TOPIC_PEDIDOS, key, pedido.getId());

        return kafkaTemplate.send(TOPIC_PEDIDOS, key, event)
            .whenComplete((result, ex) -> {
                if (ex != null) {
                    log.error("Error publicando en Kafka: {}", ex.getMessage());
                } else {
                    log.info("Mensaje enviado: topic={}, partition={}, offset={}",
                        result.getRecordMetadata().topic(),
                        result.getRecordMetadata().partition(),
                        result.getRecordMetadata().offset());
                }
            });
    }

    // Envio con headers personalizados
    public void publicarConHeaders(PedidoEvent event) {
        ProducerRecord<String, Object> record = new ProducerRecord<>(
            TOPIC_PEDIDOS,
            null,                               // particion (null = key-based)
            String.valueOf(event.clienteId()),   // key
            event                                // value
        );

        // Headers para trazabilidad
        record.headers()
            .add("evento-tipo", "PEDIDO_CREADO".getBytes())
            .add("origen", "servicio-pedidos".getBytes())
            .add("correlation-id", UUID.randomUUID().toString().getBytes())
            .add("timestamp", Instant.now().toString().getBytes());

        kafkaTemplate.send(record);
    }

    // Envio sincrono (bloqueante) - para casos criticos
    public void publicarSincrono(PedidoEvent event) {
        try {
            SendResult<String, Object> result = kafkaTemplate
                .send(TOPIC_PEDIDOS, String.valueOf(event.clienteId()), event)
                .get(10, TimeUnit.SECONDS);  // Bloquea hasta 10 segundos

            log.info("Mensaje enviado sincronamente: offset={}",
                result.getRecordMetadata().offset());
        } catch (InterruptedException | ExecutionException | TimeoutException e) {
            log.error("Error en envio sincrono: {}", e.getMessage());
            throw new MessagePublishException("No se pudo publicar el evento", e);
        }
    }
}
```

### Consumidor Kafka

```java
@Service
@Slf4j
public class PedidoKafkaConsumer {

    private final PedidoService pedidoService;

    public PedidoKafkaConsumer(PedidoService pedidoService) {
        this.pedidoService = pedidoService;
    }

    // Consumidor basico con confirmacion manual
    @KafkaListener(
        topics = "pedidos",
        groupId = "servicio-inventario",
        containerFactory = "kafkaListenerContainerFactory"
    )
    public void consumirPedido(
            @Payload String payload,
            @Header(KafkaHeaders.RECEIVED_TOPIC) String topic,
            @Header(KafkaHeaders.RECEIVED_PARTITION) int partition,
            @Header(KafkaHeaders.OFFSET) long offset,
            @Header(KafkaHeaders.RECEIVED_KEY) String key,
            Acknowledgment acknowledgment) {

        log.info("Mensaje recibido: topic={}, partition={}, offset={}, key={}",
            topic, partition, offset, key);

        try {
            // Deserializar manualmente para mas control
            ObjectMapper mapper = new ObjectMapper();
            mapper.registerModule(new JavaTimeModule());
            PedidoEvent event = mapper.readValue(payload, PedidoEvent.class);

            // Procesar el evento
            pedidoService.procesarEvento(event);

            // Confirmar que el mensaje fue procesado (commit offset)
            acknowledgment.acknowledge();
            log.info("Offset {} confirmado", offset);

        } catch (Exception e) {
            log.error("Error procesando mensaje en offset {}: {}", offset, e.getMessage());
            // No hacer acknowledge -> el mensaje sera reprocesado
            // O lanzar excepcion para que el error handler lo envie a DLT
            throw new RuntimeException("Error procesando pedido", e);
        }
    }

    // Consumidor por lotes (batch)
    @KafkaListener(
        topics = "pedidos",
        groupId = "servicio-analytics",
        containerFactory = "batchKafkaListenerContainerFactory"
    )
    public void consumirLote(
            List<ConsumerRecord<String, String>> records,
            Acknowledgment acknowledgment) {

        log.info("Lote recibido: {} mensajes", records.size());

        try {
            List<PedidoEvent> eventos = records.stream()
                .map(record -> {
                    try {
                        return new ObjectMapper()
                            .registerModule(new JavaTimeModule())
                            .readValue(record.value(), PedidoEvent.class);
                    } catch (JsonProcessingException e) {
                        log.error("Error deserializando: {}", e.getMessage());
                        return null;
                    }
                })
                .filter(Objects::nonNull)
                .toList();

            // Procesar todos los eventos del lote
            pedidoService.procesarLote(eventos);

            // Confirmar todo el lote
            acknowledgment.acknowledge();

        } catch (Exception e) {
            log.error("Error procesando lote: {}", e.getMessage());
            throw e;
        }
    }

    // Consumidor con filtro
    @KafkaListener(
        topics = "pedidos",
        groupId = "servicio-facturacion",
        filter = "pedidoConfirmadoFilter"
    )
    public void consumirSoloPedidosConfirmados(PedidoEvent event, Acknowledgment ack) {
        log.info("Facturando pedido confirmado: {}", event.pedidoId());
        // Solo recibe eventos donde estado = CONFIRMADO (filtrado por RecordFilterStrategy)
        ack.acknowledge();
    }
}

// Filtro de registros
@Component("pedidoConfirmadoFilter")
public class PedidoConfirmadoFilter implements RecordFilterStrategy<String, String> {
    @Override
    public boolean filter(ConsumerRecord<String, String> record) {
        try {
            PedidoEvent event = new ObjectMapper()
                .registerModule(new JavaTimeModule())
                .readValue(record.value(), PedidoEvent.class);
            // true = filtrar (descartar), false = mantener
            return !"CONFIRMADO".equals(event.estado());
        } catch (Exception e) {
            return true;  // Descartar si no se puede deserializar
        }
    }
}
```

### Transacciones en Kafka

```java
@Configuration
public class KafkaTransactionalConfig {

    @Bean
    public ProducerFactory<String, Object> producerFactory() {
        Map<String, Object> props = new HashMap<>();
        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
        props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, JsonSerializer.class);
        props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);
        props.put(ProducerConfig.TRANSACTIONAL_ID_CONFIG, "tx-pedidos-");  // Prefijo transaccional

        return new DefaultKafkaProducerFactory<>(props);
    }

    @Bean
    public KafkaTransactionManager<String, Object> kafkaTransactionManager(
            ProducerFactory<String, Object> producerFactory) {
        return new KafkaTransactionManager<>(producerFactory);
    }
}

@Service
public class PedidoTransactionalService {

    private final KafkaTemplate<String, Object> kafkaTemplate;

    // Publicar multiples mensajes en una transaccion
    public void crearPedidoConTransaccion(Pedido pedido) {
        kafkaTemplate.executeInTransaction(operations -> {
            // Todos los mensajes se envian o ninguno
            operations.send("pedidos", "pedido-creado", PedidoEvent.fromPedido(pedido));
            operations.send("inventario", "reservar-stock",
                new ReservarStockEvent(pedido.getProductoId(), pedido.getCantidad()));
            operations.send("auditoria", "nuevo-pedido",
                new AuditoriaEvent("PEDIDO_CREADO", pedido.getId()));

            return true;
        });
    }
}
```

---

## Comparativa RabbitMQ vs Kafka

| Aspecto | RabbitMQ | Apache Kafka |
|---------|----------|--------------|
| **Modelo** | Message Queue (push) | Event Log (pull) |
| **Throughput** | Miles/seg | Millones/seg |
| **Retencion** | Hasta consumir | Configurable (dias/ilimitado) |
| **Orden** | Por cola | Por particion |
| **Replay** | No (una vez consumido, se borra) | Si (releer desde cualquier offset) |
| **Enrutamiento** | Complejo (exchanges, bindings) | Simple (topics, particiones) |
| **Protocolo** | AMQP | Protocolo propio TCP |
| **Caso ideal** | Colas de trabajo, RPC, routing complejo | Event streaming, event sourcing, analytics |
| **Latencia** | Muy baja (microsegundos) | Baja (milisegundos) |
| **Complejidad** | Baja | Media-Alta |
| **Escalabilidad** | Vertical (clustering limitado) | Horizontal (brokers + particiones) |

### Cuando usar cual

```mermaid
graph TD
    Q[Necesitas...] --> A{Replay de eventos?}
    A -->|Si| K[Kafka]
    A -->|No| B{Alto throughput?}
    B -->|>100K msg/s| K
    B -->|<100K msg/s| C{Enrutamiento complejo?}
    C -->|Si| R[RabbitMQ]
    C -->|No| D{Event sourcing?}
    D -->|Si| K
    D -->|No| R

    style K fill:#231F20,color:white
    style R fill:#FF6600,color:white
```

---

## Patrones de Mensajeria

### Patron Saga con Mensajeria

```java
// Saga coreografiada: cada servicio escucha eventos y reacciona
// Servicio de Pedidos -> publica PedidoCreado
// Servicio de Inventario -> escucha PedidoCreado, publica StockReservado o StockInsuficiente
// Servicio de Pagos -> escucha StockReservado, publica PagoCompletado o PagoRechazado
// Servicio de Pedidos -> escucha PagoCompletado, confirma el pedido

@Service
@Slf4j
public class SagaPedidoService {

    private final KafkaTemplate<String, Object> kafka;

    // Paso 1: Crear pedido y publicar evento
    @Transactional
    public Pedido iniciarSaga(CrearPedidoRequest request) {
        Pedido pedido = Pedido.builder()
            .clienteId(request.clienteId())
            .productoId(request.productoId())
            .cantidad(request.cantidad())
            .estado(EstadoPedido.PENDIENTE)
            .build();

        pedido = pedidoRepository.save(pedido);

        kafka.send("saga-pedidos", String.valueOf(pedido.getId()),
            new PedidoCreadoEvent(pedido.getId(), pedido.getProductoId(),
                pedido.getCantidad(), pedido.getClienteId()));

        return pedido;
    }

    // Paso compensatorio: si el pago falla, cancelar el pedido
    @KafkaListener(topics = "saga-pago-rechazado", groupId = "servicio-pedidos")
    public void compensarPedido(PagoRechazadoEvent event, Acknowledgment ack) {
        log.warn("Pago rechazado para pedido {}, compensando...", event.pedidoId());

        pedidoRepository.findById(event.pedidoId()).ifPresent(pedido -> {
            pedido.setEstado(EstadoPedido.CANCELADO);
            pedido.setMotivoCancelacion("Pago rechazado: " + event.motivo());
            pedidoRepository.save(pedido);

            // Publicar evento de compensacion para que inventario libere stock
            kafka.send("saga-pedido-cancelado", String.valueOf(pedido.getId()),
                new PedidoCanceladoEvent(pedido.getId(), pedido.getProductoId(),
                    pedido.getCantidad()));
        });

        ack.acknowledge();
    }

    // Paso final: confirmar pedido si el pago fue exitoso
    @KafkaListener(topics = "saga-pago-completado", groupId = "servicio-pedidos")
    public void confirmarPedido(PagoCompletadoEvent event, Acknowledgment ack) {
        log.info("Pago completado para pedido {}", event.pedidoId());

        pedidoRepository.findById(event.pedidoId()).ifPresent(pedido -> {
            pedido.setEstado(EstadoPedido.CONFIRMADO);
            pedidoRepository.save(pedido);
        });

        ack.acknowledge();
    }
}
```

### Outbox Pattern (Transactional Outbox)

Garantiza que el evento se publica si y solo si la transaccion de base de datos fue exitosa.

```java
// Tabla outbox en la base de datos
@Entity
@Table(name = "outbox_events")
public class OutboxEvent {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String aggregateType;   // "Pedido"

    @Column(nullable = false)
    private String aggregateId;     // "123"

    @Column(nullable = false)
    private String eventType;       // "PedidoCreado"

    @Column(columnDefinition = "TEXT", nullable = false)
    private String payload;         // JSON del evento

    @Column(nullable = false)
    private LocalDateTime createdAt;

    @Column(nullable = false)
    private boolean processed;
}

// El servicio guarda el evento en la misma transaccion que la entidad
@Service
@Transactional
public class PedidoService {

    private final PedidoRepository pedidoRepository;
    private final OutboxRepository outboxRepository;
    private final ObjectMapper objectMapper;

    public Pedido crearPedido(CrearPedidoRequest request) {
        // 1. Guardar pedido
        Pedido pedido = pedidoRepository.save(
            Pedido.builder()
                .clienteId(request.clienteId())
                .productoId(request.productoId())
                .cantidad(request.cantidad())
                .estado(EstadoPedido.CREADO)
                .build()
        );

        // 2. Guardar evento en la tabla outbox (misma transaccion)
        OutboxEvent event = new OutboxEvent();
        event.setAggregateType("Pedido");
        event.setAggregateId(String.valueOf(pedido.getId()));
        event.setEventType("PedidoCreado");
        event.setPayload(objectMapper.writeValueAsString(PedidoEvent.fromPedido(pedido)));
        event.setCreatedAt(LocalDateTime.now());
        event.setProcessed(false);

        outboxRepository.save(event);

        return pedido;
    }
}

// Publicador que lee la tabla outbox y envia a Kafka
@Component
@Slf4j
public class OutboxPublisher {

    private final OutboxRepository outboxRepository;
    private final KafkaTemplate<String, Object> kafkaTemplate;

    // Ejecutar cada 5 segundos
    @Scheduled(fixedDelay = 5000)
    @Transactional
    public void publicarEventosPendientes() {
        List<OutboxEvent> pendientes = outboxRepository.findByProcessedFalse();

        for (OutboxEvent event : pendientes) {
            try {
                String topic = event.getAggregateType().toLowerCase() + "-events";

                kafkaTemplate.send(topic, event.getAggregateId(), event.getPayload())
                    .get(5, TimeUnit.SECONDS);  // Esperar confirmacion

                event.setProcessed(true);
                outboxRepository.save(event);

                log.info("Evento publicado: {} -> {}", event.getEventType(), topic);

            } catch (Exception e) {
                log.error("Error publicando evento {}: {}", event.getId(), e.getMessage());
                // Se reintentara en la siguiente ejecucion
            }
        }
    }
}
```

---

## Spring Cloud Stream

Spring Cloud Stream abstrae el broker de mensajeria, permitiendo cambiar entre RabbitMQ y Kafka sin modificar codigo.

### Dependencias

```xml
<!-- Para Kafka -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-stream-kafka</artifactId>
</dependency>

<!-- Para RabbitMQ -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-stream-rabbit</artifactId>
</dependency>
```

### Modelo Funcional (Recomendado desde Spring Cloud Stream 3.x)

```java
// Productor, consumidor y procesador como funciones Java
@Configuration
public class StreamFunctions {

    // Consumidor: recibe mensajes del topic "pedidos-in-0"
    @Bean
    public Consumer<PedidoEvent> procesarPedido() {
        return event -> {
            System.out.println("Procesando pedido: " + event.pedidoId());
            // Logica de procesamiento
        };
    }

    // Proveedor: envia mensajes al topic "eventos-out-0"
    @Bean
    public Supplier<PedidoEvent> generarEvento() {
        return () -> {
            // Se invoca periodicamente (por defecto cada segundo)
            return new PedidoEvent(1L, 100L, "Producto X", 2,
                BigDecimal.valueOf(29.99), "CREADO", LocalDateTime.now());
        };
    }

    // Procesador: recibe, transforma y reenvía
    @Bean
    public Function<PedidoEvent, NotificacionEvent> transformarEvento() {
        return pedidoEvent -> {
            return new NotificacionEvent(
                pedidoEvent.clienteId(),
                "Su pedido #" + pedidoEvent.pedidoId() + " fue " + pedidoEvent.estado(),
                LocalDateTime.now()
            );
        };
    }
}
```

```yaml
# application.yml
spring:
  cloud:
    stream:
      function:
        definition: procesarPedido;transformarEvento
      bindings:
        # Consumidor
        procesarPedido-in-0:
          destination: pedidos           # Topic/Queue real
          group: servicio-inventario     # Consumer group
          content-type: application/json
        # Procesador: entrada
        transformarEvento-in-0:
          destination: pedidos
          group: servicio-notificaciones
        # Procesador: salida
        transformarEvento-out-0:
          destination: notificaciones
      kafka:
        binder:
          brokers: localhost:9092
        bindings:
          procesarPedido-in-0:
            consumer:
              start-offset: latest
              enable-dlq: true
              dlq-name: pedidos.DLT
```

---

## Ejercicios

### Ejercicio 1: Chat con RabbitMQ
1. Crear un exchange tipo `fanout` para un chat grupal.
2. Cada instancia de la aplicacion crea su propia cola temporal.
3. Los mensajes enviados por un usuario llegan a todas las instancias.
4. Implementar ACK manual.

### Ejercicio 2: Event Sourcing con Kafka
1. Crear un topic de eventos con `cleanup.policy=compact`.
2. Publicar eventos de un aggregate (Pedido) con la key = pedidoId.
3. Implementar un consumidor que reconstruya el estado del pedido a partir de los eventos.
4. Implementar replay: releer todos los eventos desde el offset 0.

### Ejercicio 3: Saga Coreografiada
1. Implementar 3 microservicios (Pedidos, Inventario, Pagos).
2. Orquestar una transaccion distribuida usando eventos Kafka.
3. Implementar compensacion cuando un paso falla.
4. Agregar el Outbox Pattern para garantizar publicacion.

---

## FAQ

### Como evitar mensajes duplicados?
- **Idempotencia**: Disenar consumidores idempotentes (procesar el mismo mensaje 2 veces produce el mismo resultado).
- **Deduplicacion**: Guardar el ID del mensaje procesado en base de datos y verificar antes de procesar.
- **Kafka Exactly-Once**: Usar `enable.idempotence=true` y `transactional.id`.

### Que pasa si el consumidor se cae mientras procesa un mensaje?
- **RabbitMQ**: Si no se envio ACK, el mensaje se reencola automaticamente.
- **Kafka**: Si no se comitio el offset, el mensaje se reproceara cuando el consumidor vuelva.

### Como monitorear la salud de la mensajeria?
- **RabbitMQ Management UI**: `http://localhost:15672` (guest/guest)
- **Kafka**: Herramientas como Kafka UI, AKHQ, Confluent Control Center
- **Spring Boot Actuator**: `/actuator/health` muestra el estado de la conexion al broker

### Cuantas particiones necesito en Kafka?
Regla general: numero de particiones >= numero maximo de consumidores en un consumer group. Si tienes 6 consumidores, necesitas al menos 6 particiones. Mas particiones = mas paralelismo, pero tambien mas complejidad y memoria.
