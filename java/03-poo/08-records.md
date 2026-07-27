# 08 - Records en Java (Java 16+)

## Tabla de contenidos

- [Introduccion](#introduccion)
- [Que es un record](#que-es-un-record)
- [Declaracion basica](#declaracion-basica)
- [Que genera Java automaticamente](#que-genera-java-automaticamente)
- [Constructores en records](#constructores-en-records)
- [Metodos personalizados](#metodos-personalizados)
- [Restricciones de los records](#restricciones-de-los-records)
- [Records e interfaces](#records-e-interfaces)
- [Records genericos](#records-genericos)
- [Records locales](#records-locales)
- [Records y sealed classes](#records-y-sealed-classes)
- [Cuando usar y cuando no](#cuando-usar-y-cuando-no)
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

Los records fueron introducidos como preview en Java 14 y se estabilizaron en **Java 16**. Son una forma compacta de declarar clases que son **portadoras de datos inmutables**. Eliminan la necesidad de escribir el boilerplate de constructores, getters, `equals()`, `hashCode()` y `toString()`.

Los records son la respuesta de Java al problema historico de la verbosidad excesiva para clases de datos simples.

---

## Que es un record

Un record es una clase especial de Java que actua como un contenedor inmutable y transparente de datos. Es el equivalente a una clase con:

- Todos los campos `private final`.
- Un constructor que inicializa todos los campos.
- Getters para todos los campos (sin prefijo `get`).
- `equals()`, `hashCode()` y `toString()` generados automaticamente.

```mermaid
flowchart LR
    A["Clase tradicional<br/>(~50 lineas)"] -->|Records| B["Record<br/>(1-3 lineas)"]

    subgraph "Lo que incluye"
        C[Campos final]
        D[Constructor canonico]
        E[Accessors sin get]
        F[equals + hashCode]
        G[toString]
    end
    B --> C
    B --> D
    B --> E
    B --> F
    B --> G
```

---

## Declaracion basica

### Clase tradicional vs Record

```java
// ANTES: clase tradicional para datos (~45 lineas)
public final class Punto {
    private final double x;
    private final double y;

    public Punto(double x, double y) {
        this.x = x;
        this.y = y;
    }

    public double x() { return x; }
    public double y() { return y; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        Punto punto = (Punto) o;
        return Double.compare(x, punto.x) == 0
            && Double.compare(y, punto.y) == 0;
    }

    @Override
    public int hashCode() {
        return Objects.hash(x, y);
    }

    @Override
    public String toString() {
        return "Punto[x=%s, y=%s]".formatted(x, y);
    }
}

// AHORA: record (1 linea)
public record Punto(double x, double y) { }
```

### Uso

```java
Punto p1 = new Punto(3.0, 4.0);
Punto p2 = new Punto(3.0, 4.0);

System.out.println(p1.x());         // 3.0 (accessor, sin "get")
System.out.println(p1.y());         // 4.0
System.out.println(p1);             // Punto[x=3.0, y=4.0]
System.out.println(p1.equals(p2));  // true (por valor, no por referencia)
System.out.println(p1.hashCode() == p2.hashCode()); // true
```

---

## Que genera Java automaticamente

Cuando declaras `record Punto(double x, double y)`, Java genera:

| Elemento generado | Descripcion |
|-------------------|-------------|
| `private final double x` | Campo inmutable |
| `private final double y` | Campo inmutable |
| `Punto(double x, double y)` | Constructor canonico |
| `double x()` | Accessor para x |
| `double y()` | Accessor para y |
| `equals(Object)` | Basado en todos los componentes |
| `hashCode()` | Basado en todos los componentes |
| `toString()` | `Punto[x=3.0, y=4.0]` |

### Herencia implicita

- Todos los records extienden `java.lang.Record` (implicitamente).
- Son implicitamente `final` (no se pueden extender con `extends`).
- No pueden extender otras clases.
- Pueden implementar interfaces.

---

## Constructores en records

### Constructor canonico (por defecto)

El constructor que recibe todos los componentes se llama **canonico**:

```java
public record Usuario(String nombre, String email, int edad) { }

// Java genera:
// public Usuario(String nombre, String email, int edad) {
//     this.nombre = nombre;
//     this.email = email;
//     this.edad = edad;
// }
```

### Constructor canonico compacto

Permite agregar validacion sin repetir la asignacion de campos:

```java
public record Usuario(String nombre, String email, int edad) {

    // Constructor compacto: sin parentesis ni parametros
    // La asignacion a campos ocurre AUTOMATICAMENTE al final
    public Usuario {
        // Validaciones
        if (nombre == null || nombre.isBlank()) {
            throw new IllegalArgumentException("El nombre no puede estar vacio");
        }
        if (email == null || !email.contains("@")) {
            throw new IllegalArgumentException("Email invalido: " + email);
        }
        if (edad < 0 || edad > 150) {
            throw new IllegalArgumentException("Edad invalida: " + edad);
        }

        // Normalizacion (modifica los parametros, no los campos)
        nombre = nombre.trim();
        email = email.trim().toLowerCase();

        // NO escribir this.nombre = nombre; -> Java lo hace automaticamente
    }
}
```

### Constructor canonico explicito (no compacto)

```java
public record Rango(int min, int max) {

    // Constructor canonico explicito (con parametros)
    public Rango(int min, int max) {
        if (min > max) {
            throw new IllegalArgumentException(
                "min (%d) no puede ser mayor que max (%d)".formatted(min, max));
        }
        // Aqui SI debes asignar manualmente
        this.min = min;
        this.max = max;
    }
}
```

### Constructores adicionales

```java
public record Color(int r, int g, int b) {

    // Constructor compacto con validacion
    public Color {
        if (r < 0 || r > 255 || g < 0 || g > 255 || b < 0 || b > 255) {
            throw new IllegalArgumentException("Los valores RGB deben estar entre 0 y 255");
        }
    }

    // Constructor adicional: DEBE delegar al canonico
    public Color(String hex) {
        this(
            Integer.parseInt(hex.substring(1, 3), 16),
            Integer.parseInt(hex.substring(3, 5), 16),
            Integer.parseInt(hex.substring(5, 7), 16)
        );
    }

    // Fabrica estatica
    public static Color rojo() { return new Color(255, 0, 0); }
    public static Color verde() { return new Color(0, 255, 0); }
    public static Color azul() { return new Color(0, 0, 255); }

    public String toHex() {
        return "#%02X%02X%02X".formatted(r, g, b);
    }
}

// Uso
Color c1 = new Color(255, 128, 0);
Color c2 = new Color("#FF8000");
Color c3 = Color.rojo();
System.out.println(c1.toHex()); // #FF8000
```

---

## Metodos personalizados

Los records pueden tener metodos propios (solo no pueden ser mutadores):

```java
public record Rectangulo(double ancho, double alto) {

    public Rectangulo {
        if (ancho <= 0 || alto <= 0) {
            throw new IllegalArgumentException("Dimensiones deben ser positivas");
        }
    }

    // Metodos calculados
    public double area() {
        return ancho * alto;
    }

    public double perimetro() {
        return 2 * (ancho + alto);
    }

    public boolean esCuadrado() {
        return Double.compare(ancho, alto) == 0;
    }

    // Metodo que retorna un NUEVO record (inmutabilidad)
    public Rectangulo escalar(double factor) {
        return new Rectangulo(ancho * factor, alto * factor);
    }

    public Rectangulo conAncho(double nuevoAncho) {
        return new Rectangulo(nuevoAncho, alto);
    }

    // Sobreescribir accessor
    @Override
    public double ancho() {
        return Math.round(ancho * 100.0) / 100.0; // Redondear a 2 decimales
    }

    // Sobreescribir toString
    @Override
    public String toString() {
        return "%.2f x %.2f".formatted(ancho, alto);
    }

    // Metodos estaticos
    public static Rectangulo cuadrado(double lado) {
        return new Rectangulo(lado, lado);
    }
}
```

---

## Restricciones de los records

| Restriccion | Razon |
|-------------|-------|
| No pueden extender clases | Ya extienden `Record` implicitamente |
| Son implicitamente `final` | No se pueden crear subclases |
| Campos son `private final` | Inmutabilidad garantizada |
| No pueden tener campos de instancia adicionales | Solo los componentes declarados |
| Pueden tener campos `static` | Los campos `static` si estan permitidos |
| No pueden ser `abstract` | Deben ser instanciables |
| Los componentes no pueden ser marcados como `volatile`, `transient` | Restriccion de diseno |

```java
public record Ejemplo(String dato) {
    // OK: campo estatico
    private static final Logger log = LoggerFactory.getLogger(Ejemplo.class);
    public static final int MAX_LENGTH = 100;

    // ERROR: no se puede agregar campo de instancia
    // private String otroCampo; // No compila

    // ERROR: no puede extender otra clase
    // record OtroRecord extends MiClase {} // No compila
}
```

---

## Records e interfaces

Los records pueden implementar interfaces, lo que les da polimorfismo:

```java
public interface Medible {
    double getMedida();
    String getUnidad();
}

public record Distancia(double valor, String unidad) implements Medible {
    @Override
    public double getMedida() { return valor; }

    @Override
    public String getUnidad() { return unidad; }
}

public record Peso(double valor, String unidad) implements Medible {
    @Override
    public double getMedida() { return valor; }

    @Override
    public String getUnidad() { return unidad; }
}

// Uso polimorfico
List<Medible> medidas = List.of(
    new Distancia(100, "km"),
    new Peso(75.5, "kg")
);
medidas.forEach(m -> System.out.println(m.getMedida() + " " + m.getUnidad()));
```

### Record implementando Comparable

```java
public record Temperatura(double celsius) implements Comparable<Temperatura> {

    public Temperatura {
        if (celsius < -273.15) {
            throw new IllegalArgumentException("Temperatura por debajo del cero absoluto");
        }
    }

    @Override
    public int compareTo(Temperatura otra) {
        return Double.compare(this.celsius, otra.celsius);
    }

    public double toFahrenheit() {
        return celsius * 9.0 / 5.0 + 32;
    }

    public double toKelvin() {
        return celsius + 273.15;
    }

    public static Temperatura fromFahrenheit(double fahrenheit) {
        return new Temperatura((fahrenheit - 32) * 5.0 / 9.0);
    }
}
```

---

## Records genericos

```java
public record Par<A, B>(A primero, B segundo) {

    public static <A, B> Par<A, B> of(A primero, B segundo) {
        return new Par<>(primero, segundo);
    }

    public <C> Par<C, B> mapPrimero(Function<A, C> mapper) {
        return new Par<>(mapper.apply(primero), segundo);
    }

    public <C> Par<A, C> mapSegundo(Function<B, C> mapper) {
        return new Par<>(primero, mapper.apply(segundo));
    }
}

public record Resultado<T>(T valor, boolean exitoso, String mensaje) {

    public static <T> Resultado<T> exito(T valor) {
        return new Resultado<>(valor, true, "OK");
    }

    public static <T> Resultado<T> error(String mensaje) {
        return new Resultado<>(null, false, mensaje);
    }

    public <R> Resultado<R> map(Function<T, R> mapper) {
        if (exitoso) {
            return Resultado.exito(mapper.apply(valor));
        }
        return Resultado.error(mensaje);
    }
}

// Uso
Resultado<String> r1 = Resultado.exito("Hola");
Resultado<Integer> r2 = r1.map(String::length);
Resultado<String> r3 = Resultado.error("Algo fallo");
```

---

## Records locales

Se pueden declarar records dentro de un metodo (locales):

```java
public List<String> procesarEmpleados(List<Empleado> empleados) {
    // Record local: solo visible dentro de este metodo
    record EmpleadoConSalarioNeto(String nombre, BigDecimal salarioNeto) {}

    return empleados.stream()
        .map(e -> new EmpleadoConSalarioNeto(
            e.getNombre(),
            calcularSalarioNeto(e.getSalarioBruto())))
        .filter(e -> e.salarioNeto().compareTo(new BigDecimal("3000")) > 0)
        .map(EmpleadoConSalarioNeto::nombre)
        .toList();
}
```

---

## Records y sealed classes

Los records combinan perfectamente con sealed classes/interfaces para crear tipos de datos algebraicos:

```java
public sealed interface Resultado<T>
    permits Resultado.Exito, Resultado.Error, Resultado.Cargando {

    record Exito<T>(T valor) implements Resultado<T> { }
    record Error<T>(String mensaje, Exception causa) implements Resultado<T> { }
    record Cargando<T>() implements Resultado<T> { }
}

// Uso con pattern matching (Java 21)
public String mostrar(Resultado<String> resultado) {
    return switch (resultado) {
        case Resultado.Exito<String> e    -> "Valor: " + e.valor();
        case Resultado.Error<String> err  -> "Error: " + err.mensaje();
        case Resultado.Cargando<String> c -> "Cargando...";
    };
}
```

```java
// Tipo de datos algebraico para expresiones matematicas
public sealed interface Expresion
    permits Expresion.Numero, Expresion.Suma, Expresion.Multiplicacion, Expresion.Negacion {

    record Numero(double valor) implements Expresion { }
    record Suma(Expresion izq, Expresion der) implements Expresion { }
    record Multiplicacion(Expresion izq, Expresion der) implements Expresion { }
    record Negacion(Expresion expr) implements Expresion { }

    default double evaluar() {
        return switch (this) {
            case Numero n           -> n.valor();
            case Suma s             -> s.izq().evaluar() + s.der().evaluar();
            case Multiplicacion m   -> m.izq().evaluar() * m.der().evaluar();
            case Negacion neg       -> -neg.expr().evaluar();
        };
    }
}

// Uso: (3 + 4) * -2
Expresion expr = new Expresion.Multiplicacion(
    new Expresion.Suma(new Expresion.Numero(3), new Expresion.Numero(4)),
    new Expresion.Negacion(new Expresion.Numero(2))
);
System.out.println(expr.evaluar()); // -14.0
```

---

## Cuando usar y cuando no

### Usar records cuando

| Escenario | Ejemplo |
|-----------|---------|
| DTOs (Data Transfer Objects) | `CrearUsuarioRequest`, `UsuarioResponse` |
| Value Objects | `Coordenada`, `Dinero`, `Rango` |
| Resultados de consultas | `EstadisticaVenta`, `ResumenPedido` |
| Eventos de dominio | `PedidoCreado`, `PagoRealizado` |
| Claves compuestas | `ClavePedido(Long clienteId, Long productoId)` |
| Tuplas con nombre | `Par<A,B>`, `Triple<A,B,C>` |
| Tipos intermedios en streams | Records locales para agrupacion |

### NO usar records cuando

| Escenario | Razon | Alternativa |
|-----------|-------|-------------|
| Entidades JPA | Necesitan campos mutables y constructor sin args | Clase normal |
| Necesitas herencia | Records son `final` | Clase abstracta/sealed |
| Estado mutable | Records son inmutables | Clase normal |
| Builders | No se benefician de inmutabilidad en construccion | Clase con Builder |
| Objetos con identidad | Records usan igualdad por valor | Clase con equals por id |

---

## Ejemplos empresariales con Spring Boot

### DTOs como records

```java
// Request DTO
public record CrearProductoRequest(
    @NotBlank(message = "El nombre es obligatorio")
    @Size(max = 200, message = "El nombre no puede exceder 200 caracteres")
    String nombre,

    @NotNull(message = "El precio es obligatorio")
    @Positive(message = "El precio debe ser positivo")
    BigDecimal precio,

    @NotNull(message = "El stock es obligatorio")
    @Min(value = 0, message = "El stock no puede ser negativo")
    Integer stock,

    @Size(max = 500, message = "La descripcion no puede exceder 500 caracteres")
    String descripcion
) {
    // Constructor compacto con normalizacion
    public CrearProductoRequest {
        if (nombre != null) nombre = nombre.trim();
        if (descripcion != null) descripcion = descripcion.trim();
    }
}

// Response DTO
public record ProductoResponse(
    Long id,
    String nombre,
    BigDecimal precio,
    Integer stock,
    String descripcion,
    LocalDateTime fechaCreacion
) {
    // Fabrica estatica desde entidad
    public static ProductoResponse fromEntity(Producto producto) {
        return new ProductoResponse(
            producto.getId(),
            producto.getNombre(),
            producto.getPrecio(),
            producto.getStock(),
            producto.getDescripcion(),
            producto.getFechaCreacion()
        );
    }
}
```

### Controller con records

```java
@RestController
@RequestMapping("/api/v1/productos")
public class ProductoController {

    private final ProductoService service;

    public ProductoController(ProductoService service) {
        this.service = service;
    }

    @PostMapping
    public ResponseEntity<ProductoResponse> crear(
            @Valid @RequestBody CrearProductoRequest request) {
        ProductoResponse response = service.crear(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(response);
    }

    @GetMapping
    public ResponseEntity<PaginaResponse<ProductoResponse>> listar(
            @RequestParam(defaultValue = "0") int pagina,
            @RequestParam(defaultValue = "20") int tamano) {
        return ResponseEntity.ok(service.listar(pagina, tamano));
    }
}

// Record para paginacion generica
public record PaginaResponse<T>(
    List<T> contenido,
    int paginaActual,
    int totalPaginas,
    long totalElementos,
    boolean esPrimera,
    boolean esUltima
) {
    public static <T> PaginaResponse<T> from(Page<T> page) {
        return new PaginaResponse<>(
            page.getContent(),
            page.getNumber(),
            page.getTotalPages(),
            page.getTotalElements(),
            page.isFirst(),
            page.isLast()
        );
    }
}
```

### Eventos de dominio como records

```java
public sealed interface EventoDominio
    permits PedidoCreado, PedidoPagado, PedidoEnviado, PedidoCancelado {

    LocalDateTime timestamp();
    String tipo();
}

public record PedidoCreado(
    Long pedidoId,
    Long clienteId,
    BigDecimal total,
    List<Long> productIds,
    LocalDateTime timestamp
) implements EventoDominio {

    public PedidoCreado {
        Objects.requireNonNull(pedidoId);
        Objects.requireNonNull(clienteId);
        if (timestamp == null) timestamp = LocalDateTime.now();
    }

    @Override
    public String tipo() { return "PEDIDO_CREADO"; }
}

public record PedidoPagado(
    Long pedidoId,
    String metodoPago,
    BigDecimal montoPagado,
    LocalDateTime timestamp
) implements EventoDominio {

    @Override
    public String tipo() { return "PEDIDO_PAGADO"; }
}
```

### Value Objects como records

```java
// Value Object: Dinero
public record Dinero(BigDecimal cantidad, Moneda moneda) implements Comparable<Dinero> {

    public Dinero {
        Objects.requireNonNull(cantidad, "La cantidad no puede ser nula");
        Objects.requireNonNull(moneda, "La moneda no puede ser nula");
        cantidad = cantidad.setScale(moneda.getDecimales(), RoundingMode.HALF_UP);
    }

    public static Dinero of(double cantidad, Moneda moneda) {
        return new Dinero(BigDecimal.valueOf(cantidad), moneda);
    }

    public static Dinero cero(Moneda moneda) {
        return new Dinero(BigDecimal.ZERO, moneda);
    }

    public Dinero sumar(Dinero otro) {
        validarMismaMoneda(otro);
        return new Dinero(cantidad.add(otro.cantidad), moneda);
    }

    public Dinero restar(Dinero otro) {
        validarMismaMoneda(otro);
        return new Dinero(cantidad.subtract(otro.cantidad), moneda);
    }

    public Dinero multiplicar(int factor) {
        return new Dinero(cantidad.multiply(BigDecimal.valueOf(factor)), moneda);
    }

    public boolean esPositivo() {
        return cantidad.compareTo(BigDecimal.ZERO) > 0;
    }

    private void validarMismaMoneda(Dinero otro) {
        if (this.moneda != otro.moneda) {
            throw new IllegalArgumentException(
                "No se pueden operar monedas diferentes: %s vs %s"
                    .formatted(moneda, otro.moneda));
        }
    }

    @Override
    public int compareTo(Dinero otro) {
        validarMismaMoneda(otro);
        return cantidad.compareTo(otro.cantidad);
    }

    @Override
    public String toString() {
        return "%s %s".formatted(moneda.getSimbolo(), cantidad);
    }
}
```

---

## Comparaciones y tablas

### Record vs Clase vs Enum

| Aspecto | Record | Clase | Enum |
|---------|:------:|:-----:|:----:|
| Instancias | Ilimitadas | Ilimitadas | Fijas |
| Mutabilidad | Inmutable | Mutable o inmutable | Tipicamente inmutable |
| Herencia | No (final) | Si | No |
| Interfaces | Si | Si | Si |
| Constructores | Canonico + adicionales | Cualquiera | Private |
| Igualdad | Por valor (todos los campos) | Por referencia (default) | Por identidad (==) |
| Uso principal | Datos inmutables | Comportamiento + estado | Constantes fijas |

### Record vs Lombok @Value

| Aspecto | Record | Lombok @Value |
|---------|:------:|:-------------:|
| Dependencia | Ninguna (core Java) | Requiere Lombok |
| Generacion | Compilador | Procesador de anotaciones |
| Accessors | `nombre()` | `getNombre()` |
| Herencia | No | Configurable |
| Builder | Manual | `@Builder` integrado |
| With methods | Manual | `@With` |
| IDE support | Nativo | Requiere plugin |

---

## Errores comunes

### 1. Intentar mutar un record

```java
public record Persona(String nombre, int edad) { }

Persona p = new Persona("Ana", 30);
// p.nombre = "Maria"; // ERROR: campos son final
// p.setNombre("Maria"); // ERROR: no hay setters

// CORRECTO: crear uno nuevo
Persona p2 = new Persona("Maria", p.edad());
```

### 2. Usar record como entidad JPA

```java
// MAL: JPA necesita constructor sin argumentos y campos mutables
// @Entity
// public record Producto(Long id, String nombre) { } // No funciona con JPA

// BIEN: usar record como DTO, clase normal como entidad
@Entity
public class Producto { /* ... */ }

public record ProductoDTO(Long id, String nombre) {
    public static ProductoDTO from(Producto p) {
        return new ProductoDTO(p.getId(), p.getNombre());
    }
}
```

### 3. Olvidar que los accessors no tienen prefijo "get"

```java
public record Persona(String nombre, int edad) { }

Persona p = new Persona("Ana", 30);
// p.getNombre(); // ERROR: no existe
p.nombre();       // CORRECTO
```

### 4. Records con colecciones mutables

```java
// MAL: la lista interna puede ser modificada
public record Equipo(String nombre, List<String> miembros) { }
Equipo e = new Equipo("Dev", new ArrayList<>(List.of("Ana", "Pedro")));
e.miembros().add("Carlos"); // La lista original se modifica!

// BIEN: copia defensiva en el constructor compacto
public record Equipo(String nombre, List<String> miembros) {
    public Equipo {
        miembros = List.copyOf(miembros); // Copia inmutable
    }
}
```

### 5. No usar el constructor compacto para validacion

```java
// MAL: record sin validacion
public record Email(String valor) { } // Acepta cualquier string

// BIEN: validar en constructor compacto
public record Email(String valor) {
    public Email {
        if (valor == null || !valor.matches("^[\\w.-]+@[\\w.-]+\\.[a-zA-Z]{2,}$")) {
            throw new IllegalArgumentException("Email invalido: " + valor);
        }
        valor = valor.toLowerCase().trim();
    }
}
```

---

## Buenas practicas

1. **Usar records para DTOs**: es el caso de uso mas comun y beneficioso.
2. **Validar en el constructor compacto**: usar `Objects.requireNonNull()` y validaciones de negocio.
3. **Copias defensivas para colecciones**: usar `List.copyOf()`, `Set.copyOf()`, `Map.copyOf()`.
4. **Preferir fabricas estaticas** cuando la creacion tiene semantica: `Dinero.of(100, Moneda.EUR)`.
5. **Combinar con sealed interfaces** para tipos de datos algebraicos.
6. **Records locales en streams** para resultados intermedios con nombre.
7. **No usar records para entidades JPA** (necesitan mutabilidad y constructor vacio).
8. **Agregar anotaciones de validacion** de Bean Validation (`@NotNull`, `@Size`, etc.).
9. **Sobreescribir `toString()`** solo cuando el formato por defecto no sea adecuado.
10. **Usar records genericos** para patrones reutilizables: `Resultado<T>`, `Par<A,B>`.

---

## Preguntas frecuentes en entrevistas

### 1. "Que diferencia hay entre un record y una clase inmutable?"

Un record ES una clase inmutable, pero con generacion automatica de constructor, accessors, `equals()`, `hashCode()` y `toString()`. La principal diferencia conceptual es que los records son **transparentes**: su API publica expone exactamente los componentes que lo definen.

### 2. "Se puede heredar de un record?"

No. Los records son implicitamente `final`. No puedes hacer `class MiClase extends MiRecord`. Sin embargo, los records si pueden implementar interfaces.

### 3. "Se pueden usar records con JPA/Hibernate?"

No como entidades `@Entity` (necesitan constructor sin args y campos mutables). Si como **DTOs**, **projections** y **value objects**. Spring Data soporta records en query projections.

### 4. "Los accessors de records siguen la convencion JavaBeans?"

No. Los accessors de records se llaman igual que el componente: `nombre()` en lugar de `getNombre()`. Esto puede causar problemas con frameworks que esperan la convencion `getXxx()`. Jackson lo soporta nativamente desde versiones recientes.

### 5. "Cual es la diferencia entre el constructor compacto y el canonico?"

El **constructor compacto** no tiene parametros entre parentesis y la asignacion a campos es automatica al final. El **constructor canonico** (si lo declaras explicitamente) tiene los parametros y requiere asignacion manual.

### 6. "Se puede tener un record sin componentes?"

Si: `record Vacio() {}`. Es raro pero valido. Puede ser util como tipo marker o en sealed hierarchies.

---

## Ejercicios propuestos

### Nivel basico

1. **Record Coordenada**: Crea un record `Coordenada(double latitud, double longitud)` con validacion (latitud -90 a 90, longitud -180 a 180). Agrega metodo `distanciaA(Coordenada otra)`.

2. **Record Persona**: Crea un record con nombre, apellido y fecha de nacimiento. Agrega metodos `nombreCompleto()`, `edad()` y fabrica estatica `of()`.

### Nivel intermedio

3. **DTOs para API REST**: Crea un conjunto completo de records para una API de tareas: `CrearTareaRequest`, `ActualizarTareaRequest`, `TareaResponse`, `PaginaResponse<T>`. Incluye validaciones de Bean Validation.

4. **Value Object Dinero**: Implementa el record `Dinero` completo con operaciones aritmeticas, validacion de moneda compatible, y formateo. Incluye fabrica estatica y `Comparable`.

### Nivel avanzado

5. **AST con sealed + records**: Modela un lenguaje de expresiones simple usando `sealed interface Expresion` con records: `Numero`, `Variable`, `Suma`, `Resta`, `Multiplicacion`, `Division`, `Negacion`. Implementa `evaluar(Map<String, Double> variables)`.

6. **Result Monad**: Implementa un `sealed interface Result<T>` con records `Ok<T>(T value)` y `Err<T>(String error)`. Agrega metodos `map()`, `flatMap()`, `orElse()`, `ifOk()`, `ifErr()`.

---

## Checklist final

- [ ] Se crear records con componentes y constructor compacto
- [ ] Entiendo que los records son inmutables y finales
- [ ] Uso el constructor compacto para validacion y normalizacion
- [ ] Se agregar constructores adicionales (siempre delegando al canonico)
- [ ] Hago copias defensivas de colecciones mutables
- [ ] Conozco la diferencia entre accessors de record (`nombre()`) y JavaBeans (`getNombre()`)
- [ ] Se combinar records con sealed interfaces
- [ ] Uso records como DTOs en Spring Boot
- [ ] Entiendo cuando NO usar records (JPA, mutabilidad, herencia)
- [ ] Se crear records genericos y locales

---

## Enlaces oficiales

- [Records - JEP 395 (Java 16)](https://openjdk.org/jeps/395)
- [Record Classes - Oracle Tutorial](https://docs.oracle.com/en/java/javase/21/language/records.html)
- [java.lang.Record - API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Record.html)
- [Java Language Specification - Record Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.10)
