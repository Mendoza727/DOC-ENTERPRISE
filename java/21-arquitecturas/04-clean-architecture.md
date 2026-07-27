# 04 - Clean Architecture

## Que es Clean Architecture?

Clean Architecture, propuesta por Robert C. Martin (Uncle Bob), es un enfoque que organiza el codigo
en circulos concentricos donde las dependencias apuntan siempre hacia el centro. El objetivo es
crear sistemas que sean independientes de frameworks, bases de datos e interfaces de usuario.

## La Regla de Dependencia

> "Las dependencias del codigo fuente solo pueden apuntar hacia adentro."
> Los circulos internos no saben nada sobre los circulos externos.

## Diagrama de Circulos

```mermaid
graph TB
    subgraph "Frameworks & Drivers (Capa Externa)"
        FW[Spring Boot / JPA / Web]
    end

    subgraph "Interface Adapters"
        IA[Controllers / Gateways / Presenters]
    end

    subgraph "Application Business Rules"
        UC[Use Cases / Interactors]
    end

    subgraph "Enterprise Business Rules (Centro)"
        E[Entities]
    end

    FW --> IA
    IA --> UC
    UC --> E

    style E fill:#f44336,color:#fff
    style UC fill:#FF9800,color:#fff
    style IA fill:#4CAF50,color:#fff
    style FW fill:#2196F3,color:#fff
```

## Estructura del Proyecto

```
src/main/java/com/example/
├── entity/                    # Circulo 1: Enterprise Business Rules
│   ├── Cuenta.java
│   ├── Transaccion.java
│   └── TipoTransaccion.java
├── usecase/                   # Circulo 2: Application Business Rules
│   ├── TransferirDineroUseCase.java
│   ├── ConsultarSaldoUseCase.java
│   ├── port/
│   │   ├── CuentaGateway.java          # Puerto de salida
│   │   └── NotificacionGateway.java
│   └── dto/
│       ├── TransferenciaInput.java
│       └── TransferenciaOutput.java
├── adapter/                   # Circulo 3: Interface Adapters
│   ├── controller/
│   │   └── CuentaController.java
│   ├── presenter/
│   │   └── CuentaPresenter.java
│   └── gateway/
│       ├── CuentaJpaGateway.java
│       └── EmailNotificacionGateway.java
└── framework/                 # Circulo 4: Frameworks & Drivers
    ├── config/
    │   └── SpringConfig.java
    ├── persistence/
    │   ├── CuentaJpaEntity.java
    │   └── CuentaJpaRepository.java
    └── web/
        └── WebSecurityConfig.java
```

## Implementacion Completa: Sistema Bancario

### Circulo 1 - Entity (Enterprise Business Rules)

```java
// Entidad de negocio PURA - Sin framework, sin anotaciones
// Contiene las reglas de negocio mas criticas
package com.example.entity;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

public class Cuenta {

    private final String id;
    private final String titular;
    private BigDecimal saldo;
    private boolean activa;
    private final List<Transaccion> transacciones;

    public Cuenta(String id, String titular, BigDecimal saldoInicial) {
        this.id = id;
        this.titular = titular;
        this.saldo = saldoInicial;
        this.activa = true;
        this.transacciones = new ArrayList<>();
    }

    // Regla de negocio: depositar dinero
    public void depositar(BigDecimal monto) {
        validarCuentaActiva();
        validarMontoPositivo(monto);
        this.saldo = this.saldo.add(monto);
        registrarTransaccion(TipoTransaccion.DEPOSITO, monto);
    }

    // Regla de negocio: retirar con validacion de fondos
    public void retirar(BigDecimal monto) {
        validarCuentaActiva();
        validarMontoPositivo(monto);
        if (saldo.compareTo(monto) < 0) {
            throw new SaldoInsuficienteException(
                "Saldo insuficiente. Disponible: " + saldo + ", Solicitado: " + monto
            );
        }
        this.saldo = this.saldo.subtract(monto);
        registrarTransaccion(TipoTransaccion.RETIRO, monto);
    }

    // Regla de negocio: limite diario de transferencias
    public boolean excedeLimiteDiario(BigDecimal monto) {
        BigDecimal limiteDiario = new BigDecimal("5000000");
        BigDecimal totalHoy = transacciones.stream()
            .filter(t -> t.fecha().toLocalDate().equals(LocalDateTime.now().toLocalDate()))
            .filter(t -> t.tipo() == TipoTransaccion.TRANSFERENCIA)
            .map(Transaccion::monto)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
        return totalHoy.add(monto).compareTo(limiteDiario) > 0;
    }

    private void validarCuentaActiva() {
        if (!activa) throw new CuentaInactivaException("La cuenta " + id + " esta inactiva");
    }

    private void validarMontoPositivo(BigDecimal monto) {
        if (monto.compareTo(BigDecimal.ZERO) <= 0)
            throw new MontoInvalidoException("El monto debe ser positivo");
    }

    private void registrarTransaccion(TipoTransaccion tipo, BigDecimal monto) {
        transacciones.add(new Transaccion(tipo, monto, LocalDateTime.now()));
    }

    // Getters
    public String getId() { return id; }
    public String getTitular() { return titular; }
    public BigDecimal getSaldo() { return saldo; }
    public boolean isActiva() { return activa; }
}
```

### Circulo 2 - Use Case (Application Business Rules)

```java
// Caso de uso: Transferir dinero entre cuentas
// Orquesta las entidades y usa los gateways (puertos de salida)
package com.example.usecase;

public class TransferirDineroUseCase {

    private final CuentaGateway cuentaGateway;
    private final NotificacionGateway notificacionGateway;

    public TransferirDineroUseCase(CuentaGateway cuentaGateway,
                                    NotificacionGateway notificacionGateway) {
        this.cuentaGateway = cuentaGateway;
        this.notificacionGateway = notificacionGateway;
    }

    public TransferenciaOutput ejecutar(TransferenciaInput input) {
        // 1. Obtener cuentas
        Cuenta origen = cuentaGateway.buscarPorId(input.cuentaOrigenId())
            .orElseThrow(() -> new CuentaNoEncontradaException(input.cuentaOrigenId()));

        Cuenta destino = cuentaGateway.buscarPorId(input.cuentaDestinoId())
            .orElseThrow(() -> new CuentaNoEncontradaException(input.cuentaDestinoId()));

        // 2. Validar limite diario (logica en la entidad)
        if (origen.excedeLimiteDiario(input.monto())) {
            throw new LimiteDiarioExcedidoException("Limite diario excedido");
        }

        // 3. Ejecutar transferencia (logica en las entidades)
        origen.retirar(input.monto());
        destino.depositar(input.monto());

        // 4. Persistir cambios via gateway
        cuentaGateway.guardar(origen);
        cuentaGateway.guardar(destino);

        // 5. Notificar
        notificacionGateway.enviarConfirmacion(origen.getTitular(), input.monto());

        // 6. Retornar resultado
        return new TransferenciaOutput(
            origen.getId(),
            destino.getId(),
            input.monto(),
            origen.getSaldo(),
            "EXITOSA"
        );
    }
}
```

### Gateway (Puerto de Salida)

```java
// Gateway - Interfaz que define lo que el use case necesita
// Equivalente al "puerto de salida" en hexagonal
package com.example.usecase.port;

import java.util.Optional;

public interface CuentaGateway {
    Optional<Cuenta> buscarPorId(String id);
    Cuenta guardar(Cuenta cuenta);
    void eliminar(String id);
}
```

### Input/Output DTOs

```java
// Input DTO - Datos que entran al use case
package com.example.usecase.dto;

import java.math.BigDecimal;

public record TransferenciaInput(
    String cuentaOrigenId,
    String cuentaDestinoId,
    BigDecimal monto,
    String concepto
) {
    // Validacion en el constructor del record
    public TransferenciaInput {
        if (cuentaOrigenId.equals(cuentaDestinoId)) {
            throw new IllegalArgumentException("No se puede transferir a la misma cuenta");
        }
    }
}

// Output DTO - Datos que salen del use case
public record TransferenciaOutput(
    String cuentaOrigenId,
    String cuentaDestinoId,
    BigDecimal montoTransferido,
    BigDecimal saldoRestante,
    String estado
) {}
```

### Circulo 3 - Adapter (Interface Adapters)

```java
// Controller adapter - Traduce HTTP al use case
package com.example.adapter.controller;

import org.springframework.http.*;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/v1/transferencias")
public class TransferenciaController {

    private final TransferirDineroUseCase transferirDineroUseCase;

    public TransferenciaController(TransferirDineroUseCase transferirDineroUseCase) {
        this.transferirDineroUseCase = transferirDineroUseCase;
    }

    @PostMapping
    public ResponseEntity<?> transferir(@RequestBody TransferenciaRequestDTO request) {
        var input = new TransferenciaInput(
            request.cuentaOrigen(),
            request.cuentaDestino(),
            request.monto(),
            request.concepto()
        );

        TransferenciaOutput resultado = transferirDineroUseCase.ejecutar(input);
        return ResponseEntity.ok(resultado);
    }
}

// Gateway adapter - Implementa el gateway con JPA
package com.example.adapter.gateway;

@Component
public class CuentaJpaGateway implements CuentaGateway {

    private final CuentaJpaRepository repository;
    private final CuentaEntityMapper mapper;

    public CuentaJpaGateway(CuentaJpaRepository repository, CuentaEntityMapper mapper) {
        this.repository = repository;
        this.mapper = mapper;
    }

    @Override
    public Optional<Cuenta> buscarPorId(String id) {
        return repository.findById(id).map(mapper::toDomain);
    }

    @Override
    public Cuenta guardar(Cuenta cuenta) {
        CuentaJpaEntity entity = mapper.toJpa(cuenta);
        return mapper.toDomain(repository.save(entity));
    }
}
```

## Diferencias con Hexagonal

| Aspecto | Clean Architecture | Hexagonal |
|---------|-------------------|-----------|
| Capas | 4 circulos | 3 zonas |
| Terminologia | Entities, Use Cases, Adapters | Domain, Ports, Adapters |
| Enfoque | Regla de dependencia | Puertos y adaptadores |
| Granularidad | Mas detallada | Mas simple |
| Input/Output | Boundaries explicitos | Puertos como interfaces |

## Testing

```java
// Test del use case SIN Spring, SIN base de datos
class TransferirDineroUseCaseTest {

    private TransferirDineroUseCase useCase;
    private CuentaGateway cuentaGateway;

    @BeforeEach
    void setUp() {
        // Gateway en memoria para tests
        cuentaGateway = new InMemoryCuentaGateway();
        useCase = new TransferirDineroUseCase(cuentaGateway, mock(NotificacionGateway.class));
    }

    @Test
    void debeTransferirExitosamente() {
        cuentaGateway.guardar(new Cuenta("1", "Juan", new BigDecimal("1000")));
        cuentaGateway.guardar(new Cuenta("2", "Maria", new BigDecimal("500")));

        var input = new TransferenciaInput("1", "2", new BigDecimal("300"), "Pago");
        var output = useCase.ejecutar(input);

        assertEquals("EXITOSA", output.estado());
        assertEquals(new BigDecimal("700"), output.saldoRestante());
    }
}
```

## Checklist de Implementacion

- [ ] Entidades sin dependencias de framework
- [ ] Use cases como clases independientes
- [ ] Gateways como interfaces en el circulo de use cases
- [ ] Adapters implementan los gateways
- [ ] La regla de dependencia se respeta en todo momento
- [ ] Tests unitarios del dominio sin infraestructura

## Ejercicios

1. Implementar un sistema de reservas de hotel con Clean Architecture
2. Crear tests que verifiquen que no hay imports de framework en entities/usecases
3. Agregar un segundo gateway (Redis) sin modificar el use case

## Links

- [The Clean Architecture - Uncle Bob](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Clean Architecture with Spring Boot](https://www.baeldung.com/spring-boot-clean-architecture)
