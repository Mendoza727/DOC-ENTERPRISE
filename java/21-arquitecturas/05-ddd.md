# 05 - Domain-Driven Design (DDD)

## Que es DDD?

Domain-Driven Design es un enfoque de desarrollo de software propuesto por Eric Evans que pone
el **dominio del negocio** en el centro del diseno. Se enfoca en modelar la complejidad del negocio
usando un lenguaje ubicuo (Ubiquitous Language) compartido entre desarrolladores y expertos del dominio.

## Conceptos Fundamentales

```mermaid
graph TD
    subgraph "DDD Estrategico"
        BC[Bounded Context]
        UL[Ubiquitous Language]
        CM[Context Map]
        SD[Subdomain]
    end

    subgraph "DDD Tactico"
        E[Entity]
        VO[Value Object]
        AG[Aggregate]
        AR[Aggregate Root]
        DS[Domain Service]
        DE[Domain Event]
        R[Repository]
        F[Factory]
    end

    BC --> UL
    BC --> SD
    SD --> CM
    AG --> AR
    AG --> E
    AG --> VO
    AR --> R
    DS --> AG
    AG --> DE

    style BC fill:#f44336,color:#fff
    style AG fill:#FF9800,color:#fff
    style AR fill:#4CAF50,color:#fff
```

## DDD Estrategico

### Bounded Context

Un Bounded Context es un limite explicito dentro del cual un modelo de dominio es definido y aplicable.

```mermaid
graph LR
    subgraph "BC: Ventas"
        V_C[Cliente]
        V_P[Producto]
        V_O[Orden]
    end

    subgraph "BC: Inventario"
        I_P[Producto]
        I_S[Stock]
        I_A[Almacen]
    end

    subgraph "BC: Facturacion"
        F_C[Cliente]
        F_F[Factura]
        F_P[Pago]
    end

    V_O -->|"Evento: OrdenCreada"| I_S
    V_O -->|"Evento: OrdenConfirmada"| F_F

    style V_C fill:#2196F3,color:#fff
    style I_P fill:#4CAF50,color:#fff
    style F_C fill:#FF9800,color:#fff
```

> **Nota**: "Producto" en Ventas NO es el mismo que "Producto" en Inventario.
> Cada Bounded Context tiene su propio modelo.

### Context Map - Relaciones entre Contextos

| Patron | Descripcion | Ejemplo |
|--------|-------------|---------|
| **Shared Kernel** | Codigo compartido entre contextos | Libreria comun de tipos |
| **Customer-Supplier** | Un contexto provee, otro consume | Ventas (supplier) -> Facturacion (customer) |
| **Conformist** | El consumidor se adapta al proveedor | Integracion con API externa |
| **Anti-Corruption Layer** | Capa de traduccion entre contextos | Adaptador para sistema legacy |
| **Published Language** | Formato comun de comunicacion | JSON Schema, Protobuf |

## DDD Tactico - Implementacion en Java 21

### Entity (Entidad)

```java
// Entidad: tiene identidad unica que persiste en el tiempo
// Dos entidades con los mismos atributos pero diferente ID son DIFERENTES
package com.example.ventas.domain;

import java.time.LocalDateTime;
import java.util.Objects;

public class Cliente {

    private final ClienteId id; // Identidad unica
    private String nombre;
    private Email email;
    private Direccion direccionEnvio;
    private NivelCliente nivel;
    private final LocalDateTime fechaRegistro;

    // Constructor protegido - se crea via Factory
    protected Cliente(ClienteId id, String nombre, Email email) {
        this.id = Objects.requireNonNull(id, "El ID es obligatorio");
        this.nombre = Objects.requireNonNull(nombre, "El nombre es obligatorio");
        this.email = Objects.requireNonNull(email, "El email es obligatorio");
        this.nivel = NivelCliente.BRONCE;
        this.fechaRegistro = LocalDateTime.now();
    }

    // Comportamiento de dominio
    public void actualizarDireccion(Direccion nuevaDireccion) {
        Objects.requireNonNull(nuevaDireccion);
        this.direccionEnvio = nuevaDireccion;
    }

    public void ascenderNivel() {
        this.nivel = switch (this.nivel) {
            case BRONCE -> NivelCliente.PLATA;
            case PLATA -> NivelCliente.ORO;
            case ORO -> NivelCliente.PLATINO;
            case PLATINO -> NivelCliente.PLATINO; // Ya es maximo
        };
    }

    // Igualdad por IDENTIDAD, no por atributos
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Cliente other)) return false;
        return id.equals(other.id);
    }

    @Override
    public int hashCode() {
        return id.hashCode();
    }

    // Getters (sin setters publicos - las mutaciones son controladas)
    public ClienteId getId() { return id; }
    public String getNombre() { return nombre; }
    public NivelCliente getNivel() { return nivel; }
}
```

### Value Object (Objeto de Valor)

```java
// Value Object: inmutable, sin identidad, se compara por VALOR
// Ideal para modelar con Records de Java 21
package com.example.ventas.domain;

// Email como Value Object
public record Email(String valor) {

    // Validacion en constructor compacto
    public Email {
        if (valor == null || !valor.matches("^[\\w.-]+@[\\w.-]+\\.[a-zA-Z]{2,}$")) {
            throw new DomainException("Email invalido: " + valor);
        }
        valor = valor.toLowerCase().trim();
    }
}

// Dinero como Value Object con operaciones
public record Dinero(BigDecimal cantidad, Moneda moneda) {

    public Dinero {
        if (cantidad == null) throw new DomainException("La cantidad no puede ser nula");
        if (moneda == null) throw new DomainException("La moneda no puede ser nula");
        cantidad = cantidad.setScale(2, RoundingMode.HALF_UP);
    }

    // Operaciones que retornan NUEVAS instancias (inmutabilidad)
    public Dinero sumar(Dinero otro) {
        validarMismaMoneda(otro);
        return new Dinero(this.cantidad.add(otro.cantidad), this.moneda);
    }

    public Dinero restar(Dinero otro) {
        validarMismaMoneda(otro);
        return new Dinero(this.cantidad.subtract(otro.cantidad), this.moneda);
    }

    public Dinero multiplicar(int factor) {
        return new Dinero(this.cantidad.multiply(BigDecimal.valueOf(factor)), this.moneda);
    }

    public boolean esMayorQue(Dinero otro) {
        validarMismaMoneda(otro);
        return this.cantidad.compareTo(otro.cantidad) > 0;
    }

    private void validarMismaMoneda(Dinero otro) {
        if (!this.moneda.equals(otro.moneda)) {
            throw new DomainException("No se pueden operar monedas diferentes");
        }
    }

    // Factory methods
    public static Dinero pesos(double cantidad) {
        return new Dinero(BigDecimal.valueOf(cantidad), Moneda.COP);
    }

    public static Dinero dolares(double cantidad) {
        return new Dinero(BigDecimal.valueOf(cantidad), Moneda.USD);
    }

    public static Dinero cero(Moneda moneda) {
        return new Dinero(BigDecimal.ZERO, moneda);
    }
}

// Direccion como Value Object compuesto
public record Direccion(
    String calle,
    String ciudad,
    String departamento,
    String codigoPostal,
    String pais
) {
    public Direccion {
        if (calle == null || calle.isBlank()) throw new DomainException("La calle es obligatoria");
        if (ciudad == null || ciudad.isBlank()) throw new DomainException("La ciudad es obligatoria");
    }

    public String direccionCompleta() {
        return String.join(", ", calle, ciudad, departamento, codigoPostal, pais);
    }
}
```

### Aggregate y Aggregate Root

```java
// Aggregate Root: Orden de compra
// Es la raiz del agregado y controla la consistencia de todo el cluster
package com.example.ventas.domain;

import java.util.*;
import java.math.BigDecimal;

public class Orden {

    private final OrdenId id;
    private final ClienteId clienteId;
    private final List<LineaOrden> lineas; // Parte del agregado
    private EstadoOrden estado;
    private Dinero total;
    private final List<DomainEvent> eventos; // Eventos de dominio

    // Factory method - unico punto de creacion
    public static Orden crear(ClienteId clienteId) {
        Objects.requireNonNull(clienteId, "El cliente es obligatorio");
        Orden orden = new Orden(OrdenId.generate(), clienteId);
        // Registrar evento de dominio
        orden.registrarEvento(new OrdenCreadaEvent(orden.id, clienteId));
        return orden;
    }

    private Orden(OrdenId id, ClienteId clienteId) {
        this.id = id;
        this.clienteId = clienteId;
        this.lineas = new ArrayList<>();
        this.estado = EstadoOrden.BORRADOR;
        this.total = Dinero.pesos(0);
        this.eventos = new ArrayList<>();
    }

    // Invariante: Solo se agregan lineas en estado BORRADOR
    public void agregarProducto(ProductoId productoId, String nombre,
                                 Dinero precioUnitario, int cantidad) {
        if (estado != EstadoOrden.BORRADOR) {
            throw new DomainException("Solo se pueden agregar productos en estado BORRADOR");
        }
        if (cantidad <= 0) {
            throw new DomainException("La cantidad debe ser mayor a cero");
        }

        // Verificar si ya existe el producto
        lineas.stream()
            .filter(l -> l.getProductoId().equals(productoId))
            .findFirst()
            .ifPresentOrElse(
                linea -> linea.incrementarCantidad(cantidad), // Ya existe, incrementar
                () -> lineas.add(new LineaOrden(productoId, nombre, precioUnitario, cantidad))
            );

        recalcularTotal();
    }

    // Transicion de estado controlada
    public void confirmar() {
        if (lineas.isEmpty()) {
            throw new DomainException("No se puede confirmar una orden sin productos");
        }
        if (estado != EstadoOrden.BORRADOR) {
            throw new DomainException("Solo se pueden confirmar ordenes en BORRADOR");
        }
        this.estado = EstadoOrden.CONFIRMADA;
        registrarEvento(new OrdenConfirmadaEvent(this.id, this.total));
    }

    public void cancelar(String motivo) {
        if (estado == EstadoOrden.ENVIADA || estado == EstadoOrden.ENTREGADA) {
            throw new DomainException("No se puede cancelar una orden " + estado);
        }
        this.estado = EstadoOrden.CANCELADA;
        registrarEvento(new OrdenCanceladaEvent(this.id, motivo));
    }

    private void recalcularTotal() {
        this.total = lineas.stream()
            .map(LineaOrden::subtotal)
            .reduce(Dinero.cero(Moneda.COP), Dinero::sumar);
    }

    private void registrarEvento(DomainEvent evento) {
        this.eventos.add(evento);
    }

    // Obtener y limpiar eventos pendientes
    public List<DomainEvent> obtenerEventosPendientes() {
        List<DomainEvent> pending = new ArrayList<>(eventos);
        eventos.clear();
        return Collections.unmodifiableList(pending);
    }

    // Getters
    public OrdenId getId() { return id; }
    public EstadoOrden getEstado() { return estado; }
    public Dinero getTotal() { return total; }
    public List<LineaOrden> getLineas() { return Collections.unmodifiableList(lineas); }
}
```

### Domain Event

```java
// Eventos de dominio - representan algo que sucedio en el pasado
package com.example.ventas.domain;

// Interfaz base para eventos
public sealed interface DomainEvent permits
        OrdenCreadaEvent, OrdenConfirmadaEvent, OrdenCanceladaEvent {
    LocalDateTime occurredOn();
}

// Evento: Orden fue creada
public record OrdenCreadaEvent(
    OrdenId ordenId,
    ClienteId clienteId,
    LocalDateTime occurredOn
) implements DomainEvent {
    public OrdenCreadaEvent(OrdenId ordenId, ClienteId clienteId) {
        this(ordenId, clienteId, LocalDateTime.now());
    }
}

// Evento: Orden fue confirmada
public record OrdenConfirmadaEvent(
    OrdenId ordenId,
    Dinero total,
    LocalDateTime occurredOn
) implements DomainEvent {
    public OrdenConfirmadaEvent(OrdenId ordenId, Dinero total) {
        this(ordenId, total, LocalDateTime.now());
    }
}
```

### Repository (Patron DDD)

```java
// Repository en DDD: opera sobre AGREGADOS completos
// Interfaz definida en el dominio
package com.example.ventas.domain;

import java.util.Optional;
import java.util.List;

public interface OrdenRepository {
    // Guardar/actualizar el agregado completo
    Orden guardar(Orden orden);

    // Buscar por identidad del Aggregate Root
    Optional<Orden> buscarPorId(OrdenId id);

    // Consultas del dominio
    List<Orden> buscarPorCliente(ClienteId clienteId);

    // Eliminar el agregado completo
    void eliminar(OrdenId id);
}
```

### Domain Service

```java
// Domain Service: logica que NO pertenece a una sola entidad
// Coordina multiples agregados
package com.example.ventas.domain;

public class PrecioService {

    // Calculo de precio con descuento basado en nivel del cliente
    // Involucra dos agregados: Orden y Cliente
    public Dinero calcularPrecioConDescuento(Dinero precioBase, NivelCliente nivel) {
        double porcentajeDescuento = switch (nivel) {
            case BRONCE -> 0.0;
            case PLATA -> 0.05;   // 5%
            case ORO -> 0.10;     // 10%
            case PLATINO -> 0.15; // 15%
        };

        BigDecimal descuento = precioBase.cantidad()
            .multiply(BigDecimal.valueOf(porcentajeDescuento));

        return new Dinero(
            precioBase.cantidad().subtract(descuento),
            precioBase.moneda()
        );
    }
}
```

## Tabla Resumen de Building Blocks

| Building Block | Tiene Identidad? | Inmutable? | Ejemplo |
|----------------|:-:|:-:|---------|
| Entity | Si | No | Cliente, Orden |
| Value Object | No | Si | Email, Dinero, Direccion |
| Aggregate Root | Si | No | Orden (raiz de LineaOrden) |
| Domain Event | No | Si | OrdenCreadaEvent |
| Repository | - | - | OrdenRepository |
| Domain Service | - | - | PrecioService |
| Factory | - | - | OrdenFactory |

## Errores Comunes en DDD

1. **Modelo Anemico** - Entidades sin comportamiento, toda la logica en servicios
2. **Agregados demasiado grandes** - Un agregado debe ser lo mas pequeno posible
3. **No definir Bounded Contexts** - Todo el codigo en un solo modelo
4. **Acceder a entidades internas del agregado** - Solo acceder via el Aggregate Root
5. **Repositorios para entidades internas** - Solo hay Repository para Aggregate Roots

## Ejercicios

1. Modelar un sistema de reservas de hotel identificando Bounded Contexts
2. Implementar un Value Object `Telefono` con validaciones
3. Crear un Aggregate `Carrito` con lineas de producto y reglas de negocio
4. Implementar Domain Events para notificar cambios de estado

## Links

- [DDD Reference - Eric Evans](https://www.domainlanguage.com/ddd/reference/)
- [Implementing DDD - Vaughn Vernon](https://www.oreilly.com/library/view/implementing-domain-driven-design/9780133039900/)
- [DDD in Java](https://www.baeldung.com/java-modules-ddd-bounded-contexts)
