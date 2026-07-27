# 03 - Arquitectura Hexagonal (Ports & Adapters)

## Que es la Arquitectura Hexagonal?

La arquitectura hexagonal, propuesta por Alistair Cockburn, organiza el codigo de manera que
la logica de negocio (dominio) queda en el centro, completamente aislada de la infraestructura.
Se comunica con el exterior mediante **puertos** (interfaces) y **adaptadores** (implementaciones).

## Principio Fundamental

> "La aplicacion debe poder funcionar sin framework, sin base de datos y sin interfaz de usuario."

## Diagrama de la Arquitectura

```mermaid
graph TB
    subgraph "Adaptadores de Entrada (Driving)"
        A1[REST Controller]
        A2[GraphQL]
        A3[CLI]
        A4[Eventos / MQ]
    end

    subgraph "Puertos de Entrada"
        P1[CrearPedidoUseCase]
        P2[ConsultarPedidoUseCase]
    end

    subgraph "Dominio (Nucleo)"
        D1[Pedido]
        D2[Cliente]
        D3[DomainService]
    end

    subgraph "Puertos de Salida"
        P3[PedidoRepositoryPort]
        P4[NotificacionPort]
    end

    subgraph "Adaptadores de Salida (Driven)"
        A5[JPA Repository]
        A6[Email Service]
        A7[Redis Cache]
        A8[Kafka Producer]
    end

    A1 --> P1
    A2 --> P1
    A3 --> P2
    A4 --> P1
    P1 --> D1
    P2 --> D1
    D1 --> D3
    D3 --> P3
    D3 --> P4
    P3 --> A5
    P3 --> A7
    P4 --> A6
    P4 --> A8

    style D1 fill:#f44336,color:#fff
    style D2 fill:#f44336,color:#fff
    style D3 fill:#f44336,color:#fff
```

## Estructura del Proyecto

```
src/main/java/com/example/pedidos/
├── domain/                          # NUCLEO - Sin dependencias externas
│   ├── model/
│   │   ├── Pedido.java              # Entidad de dominio (NO JPA)
│   │   ├── LineaPedido.java
│   │   ├── EstadoPedido.java
│   │   └── PedidoId.java            # Value Object
│   ├── port/
│   │   ├── in/                      # Puertos de entrada (use cases)
│   │   │   ├── CrearPedidoUseCase.java
│   │   │   └── ConsultarPedidoUseCase.java
│   │   └── out/                     # Puertos de salida (driven)
│   │       ├── PedidoRepositoryPort.java
│   │       └── NotificacionPort.java
│   ├── service/
│   │   └── PedidoDomainService.java # Implementa los use cases
│   └── exception/
│       └── DomainException.java
├── application/                     # Orquestacion
│   └── PedidoApplicationService.java
├── infrastructure/                  # Adaptadores
│   ├── adapter/
│   │   ├── in/
│   │   │   ├── rest/
│   │   │   │   ├── PedidoRestAdapter.java
│   │   │   │   ├── PedidoRequestDTO.java
│   │   │   │   └── PedidoResponseDTO.java
│   │   │   └── graphql/
│   │   │       └── PedidoGraphQLAdapter.java
│   │   └── out/
│   │       ├── persistence/
│   │       │   ├── PedidoJpaAdapter.java
│   │       │   ├── PedidoJpaEntity.java
│   │       │   ├── PedidoJpaRepository.java
│   │       │   └── PedidoMapper.java
│   │       └── notification/
│   │           └── EmailNotificacionAdapter.java
│   └── config/
│       └── BeanConfiguration.java
```

## Implementacion Paso a Paso

### 1. Dominio - Modelo (Sin dependencias externas)

```java
// Entidad de dominio PURA - Sin anotaciones de framework
// Este es el corazon de la arquitectura hexagonal
package com.example.pedidos.domain.model;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class Pedido {

    private final PedidoId id;
    private final String numeroPedido;
    private final Long clienteId;
    private final List<LineaPedido> lineas;
    private EstadoPedido estado;
    private BigDecimal total;
    private final LocalDateTime fechaCreacion;

    // Constructor privado - se crea solo via factory method
    private Pedido(PedidoId id, String numeroPedido, Long clienteId) {
        this.id = id;
        this.numeroPedido = numeroPedido;
        this.clienteId = clienteId;
        this.lineas = new ArrayList<>();
        this.estado = EstadoPedido.PENDIENTE;
        this.total = BigDecimal.ZERO;
        this.fechaCreacion = LocalDateTime.now();
    }

    // Factory method - unico punto de creacion
    public static Pedido crear(String numeroPedido, Long clienteId) {
        if (numeroPedido == null || numeroPedido.isBlank()) {
            throw new DomainException("El numero de pedido no puede estar vacio");
        }
        return new Pedido(PedidoId.generate(), numeroPedido, clienteId);
    }

    // Logica de negocio DENTRO de la entidad (modelo rico)
    public void agregarLinea(LineaPedido linea) {
        if (estado != EstadoPedido.PENDIENTE) {
            throw new DomainException("Solo se pueden agregar lineas a pedidos pendientes");
        }
        this.lineas.add(linea);
        recalcularTotal();
    }

    public void confirmar() {
        if (lineas.isEmpty()) {
            throw new DomainException("No se puede confirmar un pedido sin lineas");
        }
        this.estado = EstadoPedido.CONFIRMADO;
    }

    public void cancelar() {
        if (estado == EstadoPedido.ENVIADO) {
            throw new DomainException("No se puede cancelar un pedido ya enviado");
        }
        this.estado = EstadoPedido.CANCELADO;
    }

    private void recalcularTotal() {
        this.total = lineas.stream()
            .map(LineaPedido::subtotal)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    // Solo getters - la entidad controla sus propias mutaciones
    public PedidoId getId() { return id; }
    public String getNumeroPedido() { return numeroPedido; }
    public EstadoPedido getEstado() { return estado; }
    public BigDecimal getTotal() { return total; }
    public List<LineaPedido> getLineas() { return Collections.unmodifiableList(lineas); }
}
```

### 2. Value Object

```java
// Value Object - Inmutable, se compara por valor
package com.example.pedidos.domain.model;

import java.util.UUID;

public record PedidoId(String value) {

    public PedidoId {
        // Validacion en constructor compacto del record
        if (value == null || value.isBlank()) {
            throw new DomainException("PedidoId no puede ser nulo");
        }
    }

    public static PedidoId generate() {
        return new PedidoId(UUID.randomUUID().toString());
    }

    public static PedidoId of(String value) {
        return new PedidoId(value);
    }
}
```

### 3. Puerto de Entrada (Use Case)

```java
// Puerto de entrada - Define QUE puede hacer la aplicacion
// Es una interfaz que el dominio expone al exterior
package com.example.pedidos.domain.port.in;

public interface CrearPedidoUseCase {
    // Comando inmutable que describe la intencion
    Pedido ejecutar(CrearPedidoCommand command);

    // Command como record para inmutabilidad
    record CrearPedidoCommand(
        Long clienteId,
        List<LineaPedidoCommand> lineas
    ) {}

    record LineaPedidoCommand(
        Long productoId,
        int cantidad,
        BigDecimal precioUnitario
    ) {}
}
```

### 4. Puerto de Salida (Driven Port)

```java
// Puerto de salida - Define QUE necesita el dominio del exterior
// El dominio NO sabe como se implementa (JPA, MongoDB, etc.)
package com.example.pedidos.domain.port.out;

import java.util.List;
import java.util.Optional;

public interface PedidoRepositoryPort {
    Pedido guardar(Pedido pedido);
    Optional<Pedido> buscarPorId(PedidoId id);
    List<Pedido> buscarPorCliente(Long clienteId);
    void eliminar(PedidoId id);
}
```

### 5. Servicio de Dominio (Implementa Use Cases)

```java
// Servicio de dominio - Implementa los casos de uso
// NO tiene anotaciones de Spring (opcionalmente puede tener @Service)
package com.example.pedidos.domain.service;

public class PedidoDomainService implements CrearPedidoUseCase {

    private final PedidoRepositoryPort repositoryPort;
    private final NotificacionPort notificacionPort;

    public PedidoDomainService(PedidoRepositoryPort repositoryPort,
                                NotificacionPort notificacionPort) {
        this.repositoryPort = repositoryPort;
        this.notificacionPort = notificacionPort;
    }

    @Override
    public Pedido ejecutar(CrearPedidoCommand command) {
        // 1. Crear entidad de dominio
        String numeroPedido = "PED-" + System.currentTimeMillis();
        Pedido pedido = Pedido.crear(numeroPedido, command.clienteId());

        // 2. Agregar lineas (logica de negocio en la entidad)
        command.lineas().forEach(linea -> {
            pedido.agregarLinea(new LineaPedido(
                linea.productoId(), linea.cantidad(), linea.precioUnitario()
            ));
        });

        // 3. Persistir via puerto de salida
        Pedido guardado = repositoryPort.guardar(pedido);

        // 4. Notificar via puerto de salida
        notificacionPort.notificarPedidoCreado(guardado);

        return guardado;
    }
}
```

### 6. Adaptador de Entrada (REST)

```java
// Adaptador de entrada REST - Traduce HTTP a llamadas al dominio
package com.example.pedidos.infrastructure.adapter.in.rest;

import org.springframework.http.*;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/v1/pedidos")
public class PedidoRestAdapter {

    private final CrearPedidoUseCase crearPedidoUseCase;
    private final ConsultarPedidoUseCase consultarPedidoUseCase;

    public PedidoRestAdapter(CrearPedidoUseCase crearPedidoUseCase,
                              ConsultarPedidoUseCase consultarPedidoUseCase) {
        this.crearPedidoUseCase = crearPedidoUseCase;
        this.consultarPedidoUseCase = consultarPedidoUseCase;
    }

    @PostMapping
    public ResponseEntity<PedidoResponseDTO> crear(@RequestBody PedidoRequestDTO request) {
        // Traducir DTO a Command del dominio
        var command = new CrearPedidoUseCase.CrearPedidoCommand(
            request.clienteId(),
            request.lineas().stream()
                .map(l -> new CrearPedidoUseCase.LineaPedidoCommand(
                    l.productoId(), l.cantidad(), l.precioUnitario()))
                .toList()
        );

        Pedido pedido = crearPedidoUseCase.ejecutar(command);
        return ResponseEntity.status(HttpStatus.CREATED)
            .body(PedidoResponseDTO.fromDomain(pedido));
    }
}
```

### 7. Adaptador de Salida (JPA)

```java
// Adaptador de salida JPA - Implementa el puerto de repositorio
package com.example.pedidos.infrastructure.adapter.out.persistence;

import org.springframework.stereotype.Component;

@Component // Registrado como bean de Spring
public class PedidoJpaAdapter implements PedidoRepositoryPort {

    private final PedidoJpaRepository jpaRepository;
    private final PedidoPersistenceMapper mapper;

    public PedidoJpaAdapter(PedidoJpaRepository jpaRepository,
                             PedidoPersistenceMapper mapper) {
        this.jpaRepository = jpaRepository;
        this.mapper = mapper;
    }

    @Override
    public Pedido guardar(Pedido pedido) {
        // Convertir dominio -> JPA Entity -> guardar -> convertir de vuelta
        PedidoJpaEntity entity = mapper.toJpaEntity(pedido);
        PedidoJpaEntity saved = jpaRepository.save(entity);
        return mapper.toDomain(saved);
    }

    @Override
    public Optional<Pedido> buscarPorId(PedidoId id) {
        return jpaRepository.findById(id.value())
            .map(mapper::toDomain); // Convertir JPA -> Dominio
    }
}
```

### 8. Configuracion de Beans

```java
// Configuracion manual de beans - El dominio no depende de Spring
package com.example.pedidos.infrastructure.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class BeanConfiguration {

    @Bean
    public CrearPedidoUseCase crearPedidoUseCase(
            PedidoRepositoryPort repositoryPort,
            NotificacionPort notificacionPort) {
        // Aqui conectamos los puertos con los adaptadores
        return new PedidoDomainService(repositoryPort, notificacionPort);
    }
}
```

## Tabla Comparativa: Hexagonal vs Capas

| Aspecto | Capas | Hexagonal |
|---------|-------|-----------|
| Dependencia del dominio | Depende de infraestructura | Cero dependencias externas |
| Testabilidad | Requiere mocks de framework | Tests unitarios puros |
| Flexibilidad | Rigida | Muy flexible |
| Complejidad | Baja | Media-Alta |
| Cambio de BD | Afecta multiples capas | Solo cambiar adaptador |

## Errores Comunes

1. **Usar anotaciones JPA en entidades de dominio** - El dominio debe ser POJO puro
2. **No crear mappers** entre dominio y entidades JPA
3. **Poner logica en adaptadores** - Los adaptadores solo traducen
4. **Dominio que depende de Spring** - Verificar imports

## Ejercicios

1. Migrar una app MVC a hexagonal manteniendo la funcionalidad
2. Implementar un segundo adaptador de persistencia (MongoDB) sin tocar el dominio
3. Crear tests unitarios del dominio sin Spring ni base de datos
4. Agregar un adaptador de entrada por CLI

## Links

- [Hexagonal Architecture - Alistair Cockburn](https://alistair.cockburn.us/hexagonal-architecture/)
- [Netflix Hexagonal Architecture](https://netflixtechblog.com/ready-for-changes-with-hexagonal-architecture-b315ec967749)
