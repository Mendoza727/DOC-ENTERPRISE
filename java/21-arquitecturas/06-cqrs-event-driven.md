# 06 - CQRS y Event-Driven Architecture

## Que es CQRS?

CQRS (Command Query Responsibility Segregation) es un patron que separa las operaciones de
**lectura** (Queries) de las operaciones de **escritura** (Commands) en modelos distintos.
Combinado con Event Sourcing y arquitectura orientada a eventos, permite construir sistemas
altamente escalables y desacoplados.

## Diagrama CQRS

```mermaid
graph LR
    subgraph "Escritura (Commands)"
        C[Command] --> CH[Command Handler]
        CH --> WM[Write Model]
        WM --> WDB[(Write DB)]
    end

    subgraph "Sincronizacion"
        WDB -->|Eventos| EB[Event Bus]
        EB -->|Proyeccion| RM[Read Model]
    end

    subgraph "Lectura (Queries)"
        Q[Query] --> QH[Query Handler]
        QH --> RM
        RM --> RDB[(Read DB)]
    end

    style C fill:#f44336,color:#fff
    style Q fill:#4CAF50,color:#fff
    style EB fill:#FF9800,color:#fff
```

## CQRS vs CRUD Tradicional

| Aspecto | CRUD Tradicional | CQRS |
|---------|-----------------|------|
| Modelo | Un solo modelo para leer y escribir | Modelos separados |
| Escalabilidad | Escala uniforme | Escala lectura y escritura independientemente |
| Complejidad | Baja | Alta |
| Consistencia | Inmediata | Eventual (tipicamente) |
| Performance | Limitada por un solo modelo | Optimizada por operacion |
| Caso de uso | CRUD simple | Dominios complejos, alta carga |

## Implementacion en Java 21 + Spring Boot 3.x

### Command (Escritura)

```java
// Command: representa una INTENCION de cambio
// Es inmutable y expresa QUE quiere hacer el usuario
package com.example.cqrs.command;

import java.math.BigDecimal;

// Sealed interface para Commands del dominio de cuentas
public sealed interface CuentaCommand permits
        CrearCuentaCommand, DepositarCommand, RetirarCommand, TransferirCommand {
}

// Comando para crear una cuenta
public record CrearCuentaCommand(
    String cuentaId,
    String titular,
    BigDecimal saldoInicial
) implements CuentaCommand {
    public CrearCuentaCommand {
        if (saldoInicial.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("El saldo inicial no puede ser negativo");
        }
    }
}

// Comando para depositar
public record DepositarCommand(
    String cuentaId,
    BigDecimal monto,
    String concepto
) implements CuentaCommand {}

// Comando para transferir
public record TransferirCommand(
    String cuentaOrigenId,
    String cuentaDestinoId,
    BigDecimal monto,
    String concepto
) implements CuentaCommand {}
```

### Command Handler

```java
// Command Handler: procesa los comandos y produce eventos
package com.example.cqrs.command.handler;

import org.springframework.stereotype.Service;
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.transaction.annotation.Transactional;

@Service
public class CuentaCommandHandler {

    private final CuentaWriteRepository writeRepository;
    private final ApplicationEventPublisher eventPublisher;

    public CuentaCommandHandler(CuentaWriteRepository writeRepository,
                                 ApplicationEventPublisher eventPublisher) {
        this.writeRepository = writeRepository;
        this.eventPublisher = eventPublisher;
    }

    @Transactional
    public void handle(CrearCuentaCommand command) {
        // Verificar que no exista
        if (writeRepository.existsById(command.cuentaId())) {
            throw new CuentaYaExisteException(command.cuentaId());
        }

        // Crear en el Write Model
        CuentaWriteModel cuenta = new CuentaWriteModel(
            command.cuentaId(),
            command.titular(),
            command.saldoInicial()
        );
        writeRepository.save(cuenta);

        // Publicar evento para sincronizar el Read Model
        eventPublisher.publishEvent(new CuentaCreadaEvent(
            command.cuentaId(),
            command.titular(),
            command.saldoInicial()
        ));
    }

    @Transactional
    public void handle(DepositarCommand command) {
        CuentaWriteModel cuenta = writeRepository.findById(command.cuentaId())
            .orElseThrow(() -> new CuentaNoEncontradaException(command.cuentaId()));

        cuenta.depositar(command.monto());
        writeRepository.save(cuenta);

        // Publicar evento
        eventPublisher.publishEvent(new DepositoRealizadoEvent(
            command.cuentaId(),
            command.monto(),
            cuenta.getSaldo(),
            command.concepto()
        ));
    }

    @Transactional
    public void handle(TransferirCommand command) {
        CuentaWriteModel origen = writeRepository.findById(command.cuentaOrigenId())
            .orElseThrow(() -> new CuentaNoEncontradaException(command.cuentaOrigenId()));

        CuentaWriteModel destino = writeRepository.findById(command.cuentaDestinoId())
            .orElseThrow(() -> new CuentaNoEncontradaException(command.cuentaDestinoId()));

        origen.retirar(command.monto());
        destino.depositar(command.monto());

        writeRepository.save(origen);
        writeRepository.save(destino);

        eventPublisher.publishEvent(new TransferenciaRealizadaEvent(
            command.cuentaOrigenId(),
            command.cuentaDestinoId(),
            command.monto(),
            command.concepto()
        ));
    }
}
```

### Events (Eventos de Dominio)

```java
// Eventos: representan algo que YA sucedio (pasado)
package com.example.cqrs.event;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.UUID;

// Interfaz base para todos los eventos
public sealed interface CuentaEvent permits
        CuentaCreadaEvent, DepositoRealizadoEvent, TransferenciaRealizadaEvent {
    String eventId();
    Instant timestamp();
}

public record CuentaCreadaEvent(
    String eventId,
    String cuentaId,
    String titular,
    BigDecimal saldoInicial,
    Instant timestamp
) implements CuentaEvent {
    public CuentaCreadaEvent(String cuentaId, String titular, BigDecimal saldoInicial) {
        this(UUID.randomUUID().toString(), cuentaId, titular, saldoInicial, Instant.now());
    }
}

public record DepositoRealizadoEvent(
    String eventId,
    String cuentaId,
    BigDecimal monto,
    BigDecimal nuevoSaldo,
    String concepto,
    Instant timestamp
) implements CuentaEvent {
    public DepositoRealizadoEvent(String cuentaId, BigDecimal monto,
                                   BigDecimal nuevoSaldo, String concepto) {
        this(UUID.randomUUID().toString(), cuentaId, monto, nuevoSaldo, concepto, Instant.now());
    }
}

public record TransferenciaRealizadaEvent(
    String eventId,
    String cuentaOrigenId,
    String cuentaDestinoId,
    BigDecimal monto,
    String concepto,
    Instant timestamp
) implements CuentaEvent {
    public TransferenciaRealizadaEvent(String origenId, String destinoId,
                                       BigDecimal monto, String concepto) {
        this(UUID.randomUUID().toString(), origenId, destinoId, monto, concepto, Instant.now());
    }
}
```

### Event Handler (Proyecciones)

```java
// Event Handler: escucha eventos y actualiza el modelo de lectura
// Este es el mecanismo de proyeccion
package com.example.cqrs.event.handler;

import org.springframework.context.event.EventListener;
import org.springframework.scheduling.annotation.Async;
import org.springframework.stereotype.Component;

@Component
public class CuentaProjection {

    private final CuentaReadRepository readRepository;
    private final MovimientoReadRepository movimientoRepository;

    public CuentaProjection(CuentaReadRepository readRepository,
                             MovimientoReadRepository movimientoRepository) {
        this.readRepository = readRepository;
        this.movimientoRepository = movimientoRepository;
    }

    @EventListener // Spring escucha automaticamente este evento
    @Async         // Procesamiento asincrono para consistencia eventual
    public void on(CuentaCreadaEvent event) {
        // Crear la vista de lectura optimizada
        CuentaReadModel readModel = new CuentaReadModel(
            event.cuentaId(),
            event.titular(),
            event.saldoInicial(),
            0, // total movimientos
            event.timestamp()
        );
        readRepository.save(readModel);
    }

    @EventListener
    @Async
    public void on(DepositoRealizadoEvent event) {
        // Actualizar saldo en el read model
        CuentaReadModel cuenta = readRepository.findById(event.cuentaId()).orElseThrow();
        cuenta.setSaldo(event.nuevoSaldo());
        cuenta.incrementarMovimientos();
        readRepository.save(cuenta);

        // Guardar movimiento para historial (modelo desnormalizado)
        movimientoRepository.save(new MovimientoReadModel(
            event.eventId(),
            event.cuentaId(),
            "DEPOSITO",
            event.monto(),
            event.nuevoSaldo(),
            event.concepto(),
            event.timestamp()
        ));
    }

    @EventListener
    @Async
    public void on(TransferenciaRealizadaEvent event) {
        // Actualizar ambas cuentas en el read model
        // El read model puede estar desnormalizado para consultas rapidas
        movimientoRepository.save(new MovimientoReadModel(
            event.eventId(),
            event.cuentaOrigenId(),
            "TRANSFERENCIA_ENVIADA",
            event.monto().negate(),
            null,
            event.concepto(),
            event.timestamp()
        ));

        movimientoRepository.save(new MovimientoReadModel(
            UUID.randomUUID().toString(),
            event.cuentaDestinoId(),
            "TRANSFERENCIA_RECIBIDA",
            event.monto(),
            null,
            event.concepto(),
            event.timestamp()
        ));
    }
}
```

### Query (Lectura)

```java
// Query Handler: maneja las consultas sobre el Read Model
package com.example.cqrs.query;

import org.springframework.stereotype.Service;
import java.util.List;

@Service
public class CuentaQueryHandler {

    private final CuentaReadRepository cuentaReadRepository;
    private final MovimientoReadRepository movimientoReadRepository;

    public CuentaQueryHandler(CuentaReadRepository cuentaReadRepository,
                               MovimientoReadRepository movimientoReadRepository) {
        this.cuentaReadRepository = cuentaReadRepository;
        this.movimientoReadRepository = movimientoReadRepository;
    }

    // Consulta simple: obtener cuenta
    public CuentaReadModel obtenerCuenta(String cuentaId) {
        return cuentaReadRepository.findById(cuentaId)
            .orElseThrow(() -> new CuentaNoEncontradaException(cuentaId));
    }

    // Consulta compleja: historial de movimientos con filtros
    public List<MovimientoReadModel> obtenerMovimientos(
            String cuentaId, String tipo, int pagina, int tamano) {
        return movimientoReadRepository
            .findByCuentaIdAndTipoOrderByTimestampDesc(
                cuentaId, tipo,
                PageRequest.of(pagina, tamano)
            );
    }

    // Consulta desnormalizada: resumen de cuenta
    public ResumenCuentaDTO obtenerResumen(String cuentaId) {
        CuentaReadModel cuenta = obtenerCuenta(cuentaId);
        var ultimosMovimientos = movimientoReadRepository
            .findTop5ByCuentaIdOrderByTimestampDesc(cuentaId);

        return new ResumenCuentaDTO(
            cuenta.getCuentaId(),
            cuenta.getTitular(),
            cuenta.getSaldo(),
            cuenta.getTotalMovimientos(),
            ultimosMovimientos
        );
    }
}
```

### REST Controller con CQRS

```java
// Controller separado para Commands y Queries
package com.example.cqrs.api;

import org.springframework.http.*;
import org.springframework.web.bind.annotation.*;

// Controller de ESCRITURA
@RestController
@RequestMapping("/api/v1/cuentas")
public class CuentaCommandController {

    private final CuentaCommandHandler commandHandler;

    public CuentaCommandController(CuentaCommandHandler commandHandler) {
        this.commandHandler = commandHandler;
    }

    @PostMapping
    public ResponseEntity<Void> crear(@RequestBody CrearCuentaRequest request) {
        commandHandler.handle(new CrearCuentaCommand(
            UUID.randomUUID().toString(), request.titular(), request.saldoInicial()
        ));
        return ResponseEntity.status(HttpStatus.ACCEPTED).build(); // 202 Accepted
    }

    @PostMapping("/{id}/depositos")
    public ResponseEntity<Void> depositar(@PathVariable String id,
                                           @RequestBody DepositoRequest request) {
        commandHandler.handle(new DepositarCommand(id, request.monto(), request.concepto()));
        return ResponseEntity.accepted().build();
    }
}

// Controller de LECTURA (puede escalar independientemente)
@RestController
@RequestMapping("/api/v1/cuentas")
public class CuentaQueryController {

    private final CuentaQueryHandler queryHandler;

    public CuentaQueryController(CuentaQueryHandler queryHandler) {
        this.queryHandler = queryHandler;
    }

    @GetMapping("/{id}")
    public ResponseEntity<CuentaReadModel> obtenerCuenta(@PathVariable String id) {
        return ResponseEntity.ok(queryHandler.obtenerCuenta(id));
    }

    @GetMapping("/{id}/resumen")
    public ResponseEntity<ResumenCuentaDTO> obtenerResumen(@PathVariable String id) {
        return ResponseEntity.ok(queryHandler.obtenerResumen(id));
    }
}
```

## Event Sourcing (Complemento)

```mermaid
graph LR
    subgraph "Event Store"
        E1[CuentaCreada] --> E2[DepositoRealizado]
        E2 --> E3[RetiroRealizado]
        E3 --> E4[TransferenciaRealizada]
    end

    E4 -->|"Replay"| S[Estado Actual]

    style E1 fill:#2196F3,color:#fff
    style E2 fill:#4CAF50,color:#fff
    style E3 fill:#f44336,color:#fff
    style E4 fill:#FF9800,color:#fff
```

> En Event Sourcing, el estado se reconstruye reproduciendo todos los eventos.
> La "fuente de verdad" es la secuencia de eventos, no el estado actual.

## Cuando Usar CQRS

| Usar CQRS cuando... | NO usar cuando... |
|---------------------|-------------------|
| Lectura y escritura tienen diferentes necesidades | CRUD simple |
| Alta carga de lectura | Dominio sencillo |
| Consultas complejas y variadas | Equipo pequeno sin experiencia |
| Se necesita escalabilidad independiente | Consistencia inmediata es critica |
| Se combina con Event Sourcing | No se justifica la complejidad |

## Errores Comunes

1. **Asumir consistencia inmediata** - CQRS tipicamente usa consistencia eventual
2. **CQRS en todas partes** - Solo usarlo donde aporte valor
3. **No manejar duplicados de eventos** - Los handlers deben ser idempotentes
4. **Read model demasiado normalizado** - El read model DEBE estar desnormalizado

## Ejercicios

1. Implementar CQRS para un sistema de inventario
2. Agregar Event Sourcing con un Event Store
3. Crear multiples proyecciones del mismo flujo de eventos
4. Implementar un mecanismo de replay de eventos

## Links

- [CQRS - Martin Fowler](https://martinfowler.com/bliki/CQRS.html)
- [Event Sourcing - Microsoft](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing)
- [Axon Framework](https://www.axoniq.io/)
