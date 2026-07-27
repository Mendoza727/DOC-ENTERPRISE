# 09 - Sealed Classes en Java (Java 17+)

## Tabla de contenidos

- [Introduccion](#introduccion)
- [Que son las sealed classes](#que-son-las-sealed-classes)
- [Declaracion basica](#declaracion-basica)
- [La clausula permits](#la-clausula-permits)
- [Reglas para las subclases](#reglas-para-las-subclases)
- [Sealed interfaces](#sealed-interfaces)
- [Pattern matching con sealed types](#pattern-matching-con-sealed-types)
- [Sealed classes con records](#sealed-classes-con-records)
- [Tipos de datos algebraicos (ADTs)](#tipos-de-datos-algebraicos-adts)
- [Cuando usar sealed classes](#cuando-usar-sealed-classes)
- [Ejemplos empresariales con Spring Boot](#ejemplos-empresariales-con-spring-boot)
- [Comparaciones y tablas](#comparaciones-y-tablas)
- [Errores comunes](#errores-comunes)
- [Buenas practicas](#buenas-practicas)
- [Preguntas frecuentes en entrevistas](#preguntas-frecuentes-en-entrevistas)
- [Ejercicios propuestos](#ejercicios-propuestos)
- [Checklist final](#checklist-final)
- [Enlaces oficiales](#enlaces-oficiales)

---

## Introduccion

Las sealed classes (clases selladas) fueron introducidas como preview en Java 15 y se estabilizaron en **Java 17**. Permiten restringir que clases pueden extender o implementar una clase o interfaz, dando control total sobre la jerarquia de tipos. Combinadas con records y pattern matching, habilitan un estilo de programacion potente basado en **tipos de datos algebraicos**.

---

## Que son las sealed classes

Una clase o interfaz sellada declara explicitamente **que clases tienen permiso** para extenderla o implementarla. Esto cierra la jerarquia y permite al compilador razonar exhaustivamente sobre todos los subtipos posibles.

```mermaid
flowchart TD
    A["Clase normal (open)"]
    B["Clase final (closed)"]
    C["Clase sealed (controlled)"]

    A --> D["Cualquiera puede extender"]
    B --> E["Nadie puede extender"]
    C --> F["Solo las clases permitidas<br/>pueden extender"]
```

### Problema que resuelven

Sin sealed classes, una jerarquia de tipos es **abierta**: cualquiera puede crear una subclase. Esto tiene dos problemas:

1. **Seguridad del diseno**: no puedes garantizar que tu jerarquia es completa.
2. **Exhaustividad en switch**: el compilador no puede verificar que manejas todos los casos.

```java
// Sin sealed: cualquiera puede agregar subtipos
public abstract class Forma { }
public class Circulo extends Forma { }
public class Rectangulo extends Forma { }
// Alguien en otro paquete puede crear: class FormaMisteriosa extends Forma { }

// Con sealed: jerarquia cerrada y controlada
public sealed abstract class Forma permits Circulo, Rectangulo, Triangulo { }
// Nadie mas puede extender Forma
```

---

## Declaracion basica

```java
// Clase sellada: solo Circulo, Rectangulo y Triangulo pueden extenderla
public sealed class Figura permits Circulo, Rectangulo, Triangulo {

    private final String color;

    public Figura(String color) {
        this.color = color;
    }

    public String getColor() { return color; }

    public abstract double area();
}

// Subclase final: no puede ser extendida mas
public final class Circulo extends Figura {
    private final double radio;

    public Circulo(double radio, String color) {
        super(color);
        this.radio = radio;
    }

    @Override
    public double area() {
        return Math.PI * radio * radio;
    }

    public double getRadio() { return radio; }
}

// Subclase final
public final class Rectangulo extends Figura {
    private final double ancho;
    private final double alto;

    public Rectangulo(double ancho, double alto, String color) {
        super(color);
        this.ancho = ancho;
        this.alto = alto;
    }

    @Override
    public double area() {
        return ancho * alto;
    }
}

// Subclase sealed: puede a su vez restringir mas subclases
public sealed class Triangulo extends Figura
    permits TrianguloEquilatero, TrianguloRectangulo {

    private final double base;
    private final double altura;

    public Triangulo(double base, double altura, String color) {
        super(color);
        this.base = base;
        this.altura = altura;
    }

    @Override
    public double area() {
        return (base * altura) / 2;
    }
}

public final class TrianguloEquilatero extends Triangulo {
    public TrianguloEquilatero(double lado, String color) {
        super(lado, lado * Math.sqrt(3) / 2, color);
    }
}

public final class TrianguloRectangulo extends Triangulo {
    public TrianguloRectangulo(double cateto1, double cateto2, String color) {
        super(cateto1, cateto2, color);
    }
}
```

---

## La clausula permits

La clausula `permits` lista explicitamente las clases que tienen permiso para extender la clase sellada.

### Reglas de permits

1. Todas las subclases permitidas deben **existir** y **ser accesibles**.
2. Las subclases deben estar en el **mismo modulo** que la clase sellada (o en el mismo paquete si no hay modulos).
3. Cada subclase permitida debe **directamente** extender la clase sellada.
4. Cada subclase debe ser `final`, `sealed` o `non-sealed`.

### Permits implicito

Si todas las subclases estan en el **mismo archivo**, la clausula `permits` es opcional:

```java
// Todas las subclases en el mismo archivo: permits es implicito
public sealed class Resultado {
    // El compilador infiere: permits Exito, Error, EnProgreso

    public final class Exito extends Resultado {
        private final String valor;
        public Exito(String valor) { this.valor = valor; }
        public String getValor() { return valor; }
    }

    public final class Error extends Resultado {
        private final String mensaje;
        public Error(String mensaje) { this.mensaje = mensaje; }
        public String getMensaje() { return mensaje; }
    }

    public final class EnProgreso extends Resultado {
        private final int porcentaje;
        public EnProgreso(int porcentaje) { this.porcentaje = porcentaje; }
        public int getPorcentaje() { return porcentaje; }
    }
}
```

---

## Reglas para las subclases

Cada subclase directa de una clase sealed debe ser una de:

| Modificador | Significado | Puede tener mas subclases? |
|-------------|-------------|:--------------------------:|
| `final` | Cierra la jerarquia completamente | NO |
| `sealed` | Controla sus propias subclases con `permits` | SI (controladas) |
| `non-sealed` | Abre la jerarquia para ese subtipo | SI (cualquiera) |

```java
public sealed class Vehiculo permits Coche, Moto, Bicicleta {
    // ...
}

// final: nadie mas puede extender Coche
public final class Coche extends Vehiculo { }

// sealed: solo MotoDeportiva y MotoTurismo pueden extender Moto
public sealed class Moto extends Vehiculo permits MotoDeportiva, MotoTurismo { }
public final class MotoDeportiva extends Moto { }
public final class MotoTurismo extends Moto { }

// non-sealed: cualquiera puede extender Bicicleta (abre la jerarquia)
public non-sealed class Bicicleta extends Vehiculo { }
public class BicicletaMontana extends Bicicleta { } // OK
public class BicicletaElectrica extends Bicicleta { } // OK
```

```mermaid
classDiagram
    class Vehiculo {
        <<sealed>>
    }
    class Coche {
        <<final>>
    }
    class Moto {
        <<sealed>>
    }
    class MotoDeportiva {
        <<final>>
    }
    class MotoTurismo {
        <<final>>
    }
    class Bicicleta {
        <<non-sealed>>
    }
    class BicicletaMontana
    class BicicletaElectrica

    Vehiculo <|-- Coche
    Vehiculo <|-- Moto
    Vehiculo <|-- Bicicleta
    Moto <|-- MotoDeportiva
    Moto <|-- MotoTurismo
    Bicicleta <|-- BicicletaMontana
    Bicicleta <|-- BicicletaElectrica
```

---

## Sealed interfaces

Las interfaces tambien pueden ser selladas:

```java
public sealed interface Pago
    permits PagoTarjeta, PagoTransferencia, PagoEfectivo, PagoPayPal {

    BigDecimal getMonto();
    String getDescripcion();
    LocalDateTime getFecha();
}

public record PagoTarjeta(
    BigDecimal monto,
    String ultimosDigitos,
    String tipoTarjeta,
    LocalDateTime fecha
) implements Pago {
    @Override
    public String getDescripcion() {
        return "Tarjeta %s ****%s".formatted(tipoTarjeta, ultimosDigitos);
    }
    @Override
    public BigDecimal getMonto() { return monto; }
    @Override
    public LocalDateTime getFecha() { return fecha; }
}

public record PagoTransferencia(
    BigDecimal monto,
    String bancoOrigen,
    String referencia,
    LocalDateTime fecha
) implements Pago {
    @Override
    public String getDescripcion() {
        return "Transferencia %s (Ref: %s)".formatted(bancoOrigen, referencia);
    }
    @Override
    public BigDecimal getMonto() { return monto; }
    @Override
    public LocalDateTime getFecha() { return fecha; }
}

public record PagoEfectivo(
    BigDecimal monto,
    LocalDateTime fecha
) implements Pago {
    @Override
    public String getDescripcion() { return "Pago en efectivo"; }
    @Override
    public BigDecimal getMonto() { return monto; }
    @Override
    public LocalDateTime getFecha() { return fecha; }
}

public record PagoPayPal(
    BigDecimal monto,
    String emailPaypal,
    LocalDateTime fecha
) implements Pago {
    @Override
    public String getDescripcion() { return "PayPal: " + emailPaypal; }
    @Override
    public BigDecimal getMonto() { return monto; }
    @Override
    public LocalDateTime getFecha() { return fecha; }
}
```

---

## Pattern matching con sealed types

La gran ventaja de las sealed classes es que el compilador conoce **todos** los subtipos posibles, habilitando **switch exhaustivo** sin `default`.

### Switch exhaustivo (Java 21)

```java
public String procesarPago(Pago pago) {
    return switch (pago) {
        case PagoTarjeta pt      -> procesarTarjeta(pt);
        case PagoTransferencia t -> procesarTransferencia(t);
        case PagoEfectivo e      -> procesarEfectivo(e);
        case PagoPayPal pp       -> procesarPayPal(pp);
        // NO necesita default: el switch es exhaustivo
        // Si agregas un nuevo tipo a Pago, el compilador te obliga a agregar un case
    };
}

// Con guarded patterns
public BigDecimal calcularComision(Pago pago) {
    return switch (pago) {
        case PagoTarjeta pt when pt.tipoTarjeta().equals("AMEX")
            -> pt.monto().multiply(new BigDecimal("0.035"));
        case PagoTarjeta pt
            -> pt.monto().multiply(new BigDecimal("0.029"));
        case PagoPayPal pp
            -> pp.monto().multiply(new BigDecimal("0.039"));
        case PagoTransferencia _
            -> BigDecimal.ZERO;
        case PagoEfectivo _
            -> BigDecimal.ZERO;
    };
}
```

### Deconstruccion de records en switch

```java
public sealed interface Evento permits Click, Tecla, Scroll { }
public record Click(int x, int y, String boton) implements Evento { }
public record Tecla(char caracter, boolean ctrl, boolean alt) implements Evento { }
public record Scroll(int delta, String direccion) implements Evento { }

public String describirEvento(Evento evento) {
    return switch (evento) {
        case Click(var x, var y, var boton)
            -> "Click %s en (%d, %d)".formatted(boton, x, y);
        case Tecla(var c, var ctrl, var alt) when ctrl && c == 'S'
            -> "Guardar (Ctrl+S)";
        case Tecla(var c, _, _)
            -> "Tecla presionada: " + c;
        case Scroll(var delta, var dir)
            -> "Scroll %s: %d".formatted(dir, delta);
    };
}
```

---

## Sealed classes con records

La combinacion de sealed interfaces/classes con records es extremadamente poderosa. Permite crear **tipos de datos algebraicos** (ADTs) como en lenguajes funcionales.

```java
// AST (Abstract Syntax Tree) para un lenguaje de consultas simple
public sealed interface Consulta
    permits Consulta.Seleccionar, Consulta.Filtrar, Consulta.Ordenar,
            Consulta.Limitar, Consulta.Unir {

    record Seleccionar(List<String> campos, String tabla) implements Consulta { }

    record Filtrar(Consulta origen, Condicion condicion) implements Consulta { }

    record Ordenar(Consulta origen, String campo, boolean ascendente) implements Consulta { }

    record Limitar(Consulta origen, int cantidad) implements Consulta { }

    record Unir(Consulta izq, Consulta der, String campoUnion) implements Consulta { }
}

public sealed interface Condicion
    permits Condicion.Igual, Condicion.Mayor, Condicion.Y, Condicion.O {

    record Igual(String campo, Object valor) implements Condicion { }
    record Mayor(String campo, Object valor) implements Condicion { }
    record Y(Condicion izq, Condicion der) implements Condicion { }
    record O(Condicion izq, Condicion der) implements Condicion { }
}

// Generador de SQL
public class SqlGenerator {
    public String generar(Consulta consulta) {
        return switch (consulta) {
            case Consulta.Seleccionar s ->
                "SELECT %s FROM %s".formatted(String.join(", ", s.campos()), s.tabla());

            case Consulta.Filtrar f ->
                "%s WHERE %s".formatted(generar(f.origen()), generarCondicion(f.condicion()));

            case Consulta.Ordenar o ->
                "%s ORDER BY %s %s".formatted(
                    generar(o.origen()), o.campo(), o.ascendente() ? "ASC" : "DESC");

            case Consulta.Limitar l ->
                "%s LIMIT %d".formatted(generar(l.origen()), l.cantidad());

            case Consulta.Unir u ->
                "%s JOIN (%s) ON %s".formatted(
                    generar(u.izq()), generar(u.der()), u.campoUnion());
        };
    }

    private String generarCondicion(Condicion cond) {
        return switch (cond) {
            case Condicion.Igual i  -> "%s = '%s'".formatted(i.campo(), i.valor());
            case Condicion.Mayor m  -> "%s > '%s'".formatted(m.campo(), m.valor());
            case Condicion.Y y      -> "(%s AND %s)".formatted(
                generarCondicion(y.izq()), generarCondicion(y.der()));
            case Condicion.O o      -> "(%s OR %s)".formatted(
                generarCondicion(o.izq()), generarCondicion(o.der()));
        };
    }
}
```

---

## Tipos de datos algebraicos (ADTs)

Los ADTs son una tecnica de programacion funcional que Java ahora soporta nativamente con sealed + records.

### Sum type (union discriminada)

```java
// Un Resultado es Exito O Error (nunca ambos)
public sealed interface Resultado<T>
    permits Resultado.Exito, Resultado.Error {

    record Exito<T>(T valor) implements Resultado<T> { }
    record Error<T>(String mensaje, Throwable causa) implements Resultado<T> {
        public Error(String mensaje) {
            this(mensaje, null);
        }
    }

    // Fabricas
    static <T> Resultado<T> ok(T valor) {
        return new Exito<>(valor);
    }

    static <T> Resultado<T> error(String mensaje) {
        return new Error<>(mensaje);
    }

    // Operaciones monadicas
    default <R> Resultado<R> map(Function<T, R> mapper) {
        return switch (this) {
            case Exito<T> e -> Resultado.ok(mapper.apply(e.valor()));
            case Error<T> err -> Resultado.error(err.mensaje());
        };
    }

    default <R> Resultado<R> flatMap(Function<T, Resultado<R>> mapper) {
        return switch (this) {
            case Exito<T> e -> mapper.apply(e.valor());
            case Error<T> err -> Resultado.error(err.mensaje());
        };
    }

    default T orElse(T alternativa) {
        return switch (this) {
            case Exito<T> e -> e.valor();
            case Error<T> _ -> alternativa;
        };
    }

    default boolean esExitoso() {
        return this instanceof Exito;
    }
}

// Uso
Resultado<Integer> r = Resultado.ok("123")
    .map(Integer::parseInt)
    .map(n -> n * 2);

String mensaje = switch (r) {
    case Resultado.Exito<Integer> e -> "Valor: " + e.valor();
    case Resultado.Error<Integer> err -> "Error: " + err.mensaje();
};
```

### Option type

```java
public sealed interface Opcion<T> permits Opcion.Alguno, Opcion.Ninguno {

    record Alguno<T>(T valor) implements Opcion<T> {
        public Alguno {
            Objects.requireNonNull(valor);
        }
    }

    record Ninguno<T>() implements Opcion<T> { }

    static <T> Opcion<T> de(T valor) {
        return valor != null ? new Alguno<>(valor) : new Ninguno<>();
    }

    static <T> Opcion<T> vacia() {
        return new Ninguno<>();
    }

    default <R> Opcion<R> map(Function<T, R> mapper) {
        return switch (this) {
            case Alguno<T> a -> Opcion.de(mapper.apply(a.valor()));
            case Ninguno<T> _ -> Opcion.vacia();
        };
    }

    default T orElse(T alternativa) {
        return switch (this) {
            case Alguno<T> a -> a.valor();
            case Ninguno<T> _ -> alternativa;
        };
    }
}
```

---

## Cuando usar sealed classes

### Usar cuando

| Escenario | Ejemplo |
|-----------|---------|
| Jerarquia cerrada y conocida | Tipos de pago, estados, eventos |
| Pattern matching exhaustivo | Switch sin default |
| Tipos de datos algebraicos | `Result<T>`, `Either<L,R>`, AST |
| Modelado de dominio preciso | Un pedido es exactamente uno de estos estados |
| Seguridad de tipo | Garantizar que no hay subtipos inesperados |

### No usar cuando

| Escenario | Alternativa |
|-----------|-------------|
| Jerarquia abierta extensible | Clase abstracta o interfaz normal |
| Framework o libreria publica | Los usuarios necesitan extender |
| Pocas subclases simples | Puede ser overengineering |
| Solo necesitas prevenir extension | Usa `final` |

---

## Ejemplos empresariales con Spring Boot

### Eventos de dominio con sealed interfaces

```java
public sealed interface EventoPedido
    permits PedidoCreado, PedidoConfirmado, PedidoEnviado,
            PedidoEntregado, PedidoCancelado {

    Long pedidoId();
    LocalDateTime timestamp();
}

public record PedidoCreado(
    Long pedidoId,
    Long clienteId,
    List<LineaPedido> lineas,
    BigDecimal total,
    LocalDateTime timestamp
) implements EventoPedido {
    public PedidoCreado {
        if (timestamp == null) timestamp = LocalDateTime.now();
    }
}

public record PedidoConfirmado(
    Long pedidoId,
    String metodoPago,
    LocalDateTime timestamp
) implements EventoPedido { }

public record PedidoEnviado(
    Long pedidoId,
    String codigoSeguimiento,
    String transportista,
    LocalDateTime timestamp
) implements EventoPedido { }

public record PedidoEntregado(
    Long pedidoId,
    LocalDateTime fechaEntrega,
    String firmadoPor,
    LocalDateTime timestamp
) implements EventoPedido { }

public record PedidoCancelado(
    Long pedidoId,
    String motivo,
    String canceladoPor,
    LocalDateTime timestamp
) implements EventoPedido { }

// Procesador de eventos con switch exhaustivo
@Component
public class EventoPedidoProcessor {

    private final NotificacionService notificacionService;
    private final InventarioService inventarioService;

    public EventoPedidoProcessor(NotificacionService notificacionService,
                                  InventarioService inventarioService) {
        this.notificacionService = notificacionService;
        this.inventarioService = inventarioService;
    }

    public void procesar(EventoPedido evento) {
        switch (evento) {
            case PedidoCreado e -> {
                inventarioService.reservarStock(e.lineas());
                notificacionService.enviarConfirmacionPedido(e.clienteId(), e.pedidoId());
            }
            case PedidoConfirmado e -> {
                notificacionService.enviarConfirmacionPago(e.pedidoId());
            }
            case PedidoEnviado e -> {
                notificacionService.enviarInfoSeguimiento(
                    e.pedidoId(), e.codigoSeguimiento(), e.transportista());
            }
            case PedidoEntregado e -> {
                notificacionService.enviarConfirmacionEntrega(e.pedidoId());
            }
            case PedidoCancelado e -> {
                inventarioService.liberarStock(e.pedidoId());
                notificacionService.enviarNotificacionCancelacion(
                    e.pedidoId(), e.motivo());
            }
            // Sin default: si agregas un nuevo evento, el compilador te obliga a manejarlo
        }
    }
}
```

### Respuestas de API con sealed types

```java
public sealed interface ApiResponse<T>
    permits ApiResponse.Success, ApiResponse.ValidationError,
            ApiResponse.NotFound, ApiResponse.ServerError {

    record Success<T>(T data, String message) implements ApiResponse<T> {
        public Success(T data) { this(data, "OK"); }
    }

    record ValidationError<T>(
        List<FieldError> errores,
        String message
    ) implements ApiResponse<T> {
        public record FieldError(String campo, String mensaje) { }
    }

    record NotFound<T>(String recurso, String id) implements ApiResponse<T> { }

    record ServerError<T>(String message, String traceId) implements ApiResponse<T> { }
}

// En un controller
@RestController
public class ProductoController {

    @GetMapping("/productos/{id}")
    public ResponseEntity<?> buscar(@PathVariable Long id) {
        ApiResponse<ProductoDTO> response = productoService.buscar(id);

        return switch (response) {
            case ApiResponse.Success<ProductoDTO> s ->
                ResponseEntity.ok(s);
            case ApiResponse.NotFound<ProductoDTO> nf ->
                ResponseEntity.status(404).body(nf);
            case ApiResponse.ValidationError<ProductoDTO> ve ->
                ResponseEntity.badRequest().body(ve);
            case ApiResponse.ServerError<ProductoDTO> se ->
                ResponseEntity.internalServerError().body(se);
        };
    }
}
```

### Configuracion multi-ambiente

```java
public sealed interface DatabaseConfig
    permits DatabaseConfig.H2Config, DatabaseConfig.PostgresConfig,
            DatabaseConfig.MySQLConfig {

    String jdbcUrl();
    String driverClass();

    record H2Config(String nombre) implements DatabaseConfig {
        @Override public String jdbcUrl() {
            return "jdbc:h2:mem:" + nombre + ";DB_CLOSE_DELAY=-1";
        }
        @Override public String driverClass() { return "org.h2.Driver"; }
    }

    record PostgresConfig(
        String host, int port, String database, String schema
    ) implements DatabaseConfig {
        @Override public String jdbcUrl() {
            return "jdbc:postgresql://%s:%d/%s?currentSchema=%s"
                .formatted(host, port, database, schema);
        }
        @Override public String driverClass() {
            return "org.postgresql.Driver";
        }
    }

    record MySQLConfig(
        String host, int port, String database
    ) implements DatabaseConfig {
        @Override public String jdbcUrl() {
            return "jdbc:mysql://%s:%d/%s?useSSL=true"
                .formatted(host, port, database);
        }
        @Override public String driverClass() {
            return "com.mysql.cj.jdbc.Driver";
        }
    }

    // Fabrica basada en perfil
    static DatabaseConfig forProfile(String profile) {
        return switch (profile) {
            case "dev", "test" -> new H2Config("testdb");
            case "staging"     -> new PostgresConfig("staging-db", 5432, "app", "public");
            case "prod"        -> new PostgresConfig("prod-db.internal", 5432, "app", "public");
            default            -> throw new IllegalArgumentException("Perfil desconocido: " + profile);
        };
    }
}
```

---

## Comparaciones y tablas

### Sealed vs Final vs Open

| Aspecto | `sealed` | `final` | Normal (open) |
|---------|:--------:|:-------:|:-------------:|
| Extension | Solo `permits` | Ninguna | Cualquiera |
| Switch exhaustivo | SI | N/A | NO |
| Control de jerarquia | Total | Total (cierra) | Ninguno |
| Uso tipico | Jerarquia cerrada | Clase terminal | Jerarquia abierta |

### Sealed classes vs Enum

| Aspecto | Sealed class/interface | Enum |
|---------|:---------------------:|:----:|
| Instancias | Multiples por subtipo | Fijas (singleton) |
| Estado | Variado por subtipo | Mismo para todos |
| Campos diferentes | SI (cada record diferente) | NO (mismos campos) |
| Herencia de comportamiento | SI | NO |
| Pattern matching | SI | SI |
| Uso tipico | Tipos heterogeneos | Valores homogeneos |

### Cuando elegir que

```mermaid
flowchart TD
    A{Valores fijos y finitos?}
    A -->|Si, misma estructura| B[Enum]
    A -->|Si, diferente estructura| C[Sealed + Records]
    A -->|No, extensible| D{Necesita estado compartido?}
    D -->|Si| E[Clase abstracta]
    D -->|No| F[Interfaz]
```

---

## Errores comunes

### 1. Subclase en paquete/modulo diferente

```java
// com.app.modelo
public sealed class Animal permits Perro, Gato { }

// com.app.otro  <-- paquete diferente (sin modulos)
// public final class Perro extends Animal { } // ERROR si no estan en el mismo modulo
```

### 2. Olvidar declarar la subclase como final, sealed o non-sealed

```java
public sealed class Forma permits Circulo { }

// ERROR: la subclase debe ser final, sealed o non-sealed
public class Circulo extends Forma { } // Error de compilacion

// CORRECTO:
public final class Circulo extends Forma { }
// o
public sealed class Circulo extends Forma permits ... { }
// o
public non-sealed class Circulo extends Forma { }
```

### 3. Usar non-sealed y perder la exhaustividad

```java
public sealed interface Animal permits Perro, Gato, Pajaro { }
public final class Perro implements Animal { }
public final class Gato implements Animal { }
public non-sealed class Pajaro implements Animal { }
// Alguien puede crear: class Canario extends Pajaro { }

// El switch YA NO es exhaustivo porque Pajaro es non-sealed
// y podrian existir subtipos desconocidos -> necesitas default
```

### 4. No actualizar el switch al agregar nuevos subtipos

```java
// Si agregas un nuevo tipo a la sealed interface:
public sealed interface Forma permits Circulo, Rectangulo, Triangulo, Pentagono { }

// Los switches existentes que no manejan Pentagono
// daran ERROR DE COMPILACION -> esto es una VENTAJA, no un error
```

### 5. Intentar sellar una clase y dejarla sin permits

```java
// ERROR si no hay subclases en el mismo archivo:
public sealed class Vacia { } // Error: no hay subclases permitidas

// OK si las subclases estan en el mismo archivo:
public sealed class Contenedor {
    public final class Lleno extends Contenedor { }
    public final class Vacio extends Contenedor { }
}
```

---

## Buenas practicas

1. **Combinar sealed con records** para tipos de datos algebraicos claros.
2. **Preferir `final`** como modificador de las subclases a menos que necesites mas niveles.
3. **Evitar `non-sealed`** a menos que sea intencionalmente necesario: rompe la exhaustividad.
4. **Agrupar en el mismo archivo** cuando los subtipos son simples y pocos.
5. **Usar switch exhaustivo** para aprovechar la verificacion del compilador.
6. **Modelar el dominio con precision**: un estado de pedido es exactamente uno de N opciones.
7. **Documentar la intencion** de la jerarquia sellada con Javadoc.
8. **Considerar sealed interfaces sobre sealed classes** para mayor flexibilidad.
9. **Usar para APIs internas**: en APIs publicas, piensa si realmente quieres cerrar la extension.
10. **Aprovechar el compilador**: si agregas un nuevo subtipo, deja que el compilador te guie a todos los switches que debes actualizar.

---

## Preguntas frecuentes en entrevistas

### 1. "Que problema resuelven las sealed classes?"

Resuelven el problema de las jerarquias abiertas no controladas. Antes de Java 17, si querias que solo ciertas clases extendieran tu clase, no habia forma de expresarlo en el lenguaje. `sealed` da control explicito sobre la extension y habilita switch exhaustivo.

### 2. "Que diferencia hay entre sealed y final?"

`final` cierra completamente la extension: nadie puede extender. `sealed` permite extension **controlada**: solo las clases listadas en `permits` pueden extender.

### 3. "Pueden las subclases estar en paquetes diferentes?"

Si, siempre que esten en el **mismo modulo**. Si no usas el sistema de modulos (module-info.java), deben estar en el **mismo paquete**.

### 4. "Como se relacionan sealed classes con pattern matching?"

Las sealed classes habilitan el **switch exhaustivo** en pattern matching. El compilador sabe que los subtipos del sealed type son finitos, por lo que puede verificar que todos los casos estan cubiertos sin necesidad de `default`.

### 5. "Un enum es un tipo de sealed class?"

Conceptualmente si: ambos representan conjuntos cerrados. Los enums son para instancias fijas del mismo tipo. Las sealed classes son para subtipos diferentes con estructura distinta.

### 6. "Que pasa si uso non-sealed?"

`non-sealed` abre la jerarquia en ese punto. Cualquier clase puede extender la subclase `non-sealed`. Se pierde la garantia de exhaustividad para ese rama del arbol de tipos.

---

## Ejercicios propuestos

### Nivel basico

1. **Formas geometricas**: Crea una sealed interface `Forma` con records `Circulo(double radio)`, `Rectangulo(double ancho, double alto)`, `Triangulo(double base, double altura)`. Implementa un metodo con switch exhaustivo que calcule el area.

2. **Semaforo**: Modela un semaforo con sealed class y tres estados finales. Cada estado sabe cual es el siguiente y cuantos segundos dura.

### Nivel intermedio

3. **Result type**: Implementa `sealed interface Result<T>` con `Ok<T>(T value)` y `Err<T>(String message)`. Agrega metodos `map()`, `flatMap()`, `orElse()`, `fold()`.

4. **Expresiones aritmeticas**: Crea un sealed interface para un AST de expresiones matematicas. Implementa un evaluador y un formateador usando switch exhaustivo.

### Nivel avanzado

5. **Sistema de permisos**: Modela un sistema de permisos con sealed types donde un permiso puede ser `PermisoSimple(String recurso, Accion accion)`, `PermisoCompuesto(List<Permiso> permisos)`, `PermisoConCondicion(Permiso permiso, Predicate<Context> condicion)`. Implementa un evaluador.

6. **Query builder type-safe**: Usa sealed interfaces y records para modelar un DSL de consultas que se pueda transformar a SQL, MongoDB query, o Elasticsearch query usando pattern matching.

---

## Checklist final

- [ ] Entiendo el proposito de las sealed classes (jerarquias cerradas)
- [ ] Se usar `sealed`, `permits`, `final`, `non-sealed`
- [ ] Conozco las reglas de ubicacion de subclases (mismo modulo/paquete)
- [ ] Se cuando `permits` es implicito (mismo archivo)
- [ ] Puedo combinar sealed interfaces con records
- [ ] Aprovecho el switch exhaustivo para seguridad de tipos
- [ ] Entiendo los tipos de datos algebraicos (ADTs) con sealed + records
- [ ] Se la diferencia entre sealed, final y open
- [ ] Se la diferencia entre sealed classes y enums
- [ ] Puedo modelar eventos de dominio y respuestas de API con sealed types

---

## Enlaces oficiales

- [Sealed Classes - JEP 409 (Java 17)](https://openjdk.org/jeps/409)
- [Sealed Classes - Oracle Tutorial](https://docs.oracle.com/en/java/javase/21/language/sealed-classes-and-interfaces.html)
- [Pattern Matching for switch - JEP 441 (Java 21)](https://openjdk.org/jeps/441)
- [Java Language Specification - Sealed Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.1.1.2)
- [Record Patterns - JEP 440 (Java 21)](https://openjdk.org/jeps/440)
