# 02 - Clases Genéricas en Java

## ¿Qué es una Clase Genérica?

Una clase genérica es una clase que declara uno o más **parámetros de tipo** (type parameters) que actúan como marcadores de posición para tipos reales. Cuando se instancia la clase, se proporcionan los tipos concretos, y el compilador valida que todo sea consistente.

```java
// Declaración de una clase genérica con un parámetro T
public class Contenedor<T> {
    private T valor;

    public Contenedor(T valor) {
        this.valor = valor;
    }

    public T getValor() {
        return valor;
    }

    public void setValor(T valor) {
        this.valor = valor;
    }
}

// Instanciación con tipo concreto
Contenedor<String> textos = new Contenedor<>("Hola Mundo");
Contenedor<Integer> numeros = new Contenedor<>(42);
Contenedor<LocalDate> fechas = new Contenedor<>(LocalDate.now());

String s = textos.getValor();     // Sin cast
Integer n = numeros.getValor();   // Sin cast
LocalDate f = fechas.getValor();  // Sin cast
```

## Convenciones de Nombres para Parámetros de Tipo

Java sigue convenciones estrictas para nombrar parámetros de tipo. Son letras mayúsculas únicas:

| Letra | Significado | Uso típico | Ejemplo |
|-------|-------------|------------|---------|
| `T` | Type (Tipo) | Tipo general | `class Contenedor<T>` |
| `E` | Element (Elemento) | Elementos de colecciones | `interface List<E>` |
| `K` | Key (Clave) | Claves en mapas | `interface Map<K, V>` |
| `V` | Value (Valor) | Valores en mapas | `interface Map<K, V>` |
| `N` | Number (Número) | Tipos numéricos | `class Calculadora<N extends Number>` |
| `S`, `U` | Segundo, Tercer tipo | Múltiples parámetros | `class Tripleta<T, S, U>` |
| `R` | Return (Retorno) | Tipo de retorno | `interface Function<T, R>` |

```java
// Convención en la práctica
public class Cache<K, V> {           // K para clave, V para valor
    private Map<K, V> datos = new HashMap<>();

    public void poner(K clave, V valor) {
        datos.put(clave, valor);
    }

    public V obtener(K clave) {
        return datos.get(clave);
    }
}
```

## Múltiples Parámetros de Tipo

Una clase puede tener varios parámetros de tipo separados por comas:

```java
/**
 * Par inmutable que almacena dos valores de tipos potencialmente diferentes.
 * Ejemplo clásico de múltiples parámetros de tipo.
 */
public record Par<A, B>(A primero, B segundo) {

    /**
     * Intercambia los elementos del par.
     * @return un nuevo Par con los elementos intercambiados
     */
    public Par<B, A> intercambiar() {
        return new Par<>(segundo, primero);
    }

    /**
     * Crea un Par a partir de dos valores (factory method).
     */
    public static <A, B> Par<A, B> de(A primero, B segundo) {
        return new Par<>(primero, segundo);
    }
}

// Uso
Par<String, Integer> entrada = Par.de("edad", 30);
String clave = entrada.primero();   // "edad"
Integer valor = entrada.segundo();  // 30

Par<Integer, String> invertido = entrada.intercambiar();
// invertido.primero() = 30, invertido.segundo() = "edad"
```

### Clase con tres parámetros de tipo

```java
/**
 * Tripleta genérica: útil para retornar tres valores de un método.
 */
public record Tripleta<A, B, C>(A primero, B segundo, C tercero) {

    public static <A, B, C> Tripleta<A, B, C> de(A a, B b, C c) {
        return new Tripleta<>(a, b, c);
    }
}

// Ejemplo empresarial: resultado de una consulta paginada
// (datos, total de páginas, página actual)
Tripleta<List<Producto>, Integer, Integer> resultado =
    Tripleta.de(productos, totalPaginas, paginaActual);
```

## Clase Genérica con Bounded Type Parameter

Puedes restringir qué tipos se aceptan usando `extends`:

```java
/**
 * Calculadora estadística que solo funciona con tipos numéricos.
 * T debe ser un subtipo de Number.
 */
public class EstadisticasNumericas<T extends Number> {
    private final List<T> valores = new ArrayList<>();

    public void agregar(T valor) {
        valores.add(valor);
    }

    public double promedio() {
        if (valores.isEmpty()) {
            throw new IllegalStateException("No hay valores para calcular promedio");
        }
        // .doubleValue() está disponible porque T extiende Number
        return valores.stream()
                .mapToDouble(Number::doubleValue)
                .average()
                .orElse(0.0);
    }

    public T maximo() {
        return valores.stream()
                .max((a, b) -> Double.compare(a.doubleValue(), b.doubleValue()))
                .orElseThrow(() -> new IllegalStateException("No hay valores"));
    }

    public T minimo() {
        return valores.stream()
                .min((a, b) -> Double.compare(a.doubleValue(), b.doubleValue()))
                .orElseThrow(() -> new IllegalStateException("No hay valores"));
    }
}

// Uso
EstadisticasNumericas<Double> stats = new EstadisticasNumericas<>();
stats.agregar(10.5);
stats.agregar(20.3);
stats.agregar(15.7);
System.out.println("Promedio: " + stats.promedio()); // 15.5

// Esto NO compila:
// EstadisticasNumericas<String> noValido = new EstadisticasNumericas<>();
// Error: String no extiende Number
```

## Interfaces Genéricas

Las interfaces también pueden ser genéricas:

```java
/**
 * Interface genérica para un repositorio de datos.
 * Patrón Repository ampliamente usado en arquitectura empresarial.
 */
public interface Repositorio<T, ID> {
    T guardar(T entidad);
    Optional<T> buscarPorId(ID id);
    List<T> buscarTodos();
    void eliminar(ID id);
    boolean existe(ID id);
    long contar();
}

/**
 * Implementación concreta para Producto.
 */
public class ProductoRepositorio implements Repositorio<Producto, Long> {
    private final Map<Long, Producto> almacen = new ConcurrentHashMap<>();
    private final AtomicLong secuencia = new AtomicLong(0);

    @Override
    public Producto guardar(Producto producto) {
        long id = secuencia.incrementAndGet();
        Producto conId = new Producto(id, producto.nombre(), producto.precio());
        almacen.put(id, conId);
        return conId;
    }

    @Override
    public Optional<Producto> buscarPorId(Long id) {
        return Optional.ofNullable(almacen.get(id));
    }

    @Override
    public List<Producto> buscarTodos() {
        return List.copyOf(almacen.values());
    }

    @Override
    public void eliminar(Long id) {
        almacen.remove(id);
    }

    @Override
    public boolean existe(Long id) {
        return almacen.containsKey(id);
    }

    @Override
    public long contar() {
        return almacen.size();
    }
}
```

## Herencia con Clases Genéricas

```mermaid
classDiagram
    class Repositorio~T, ID~ {
        <<interface>>
        +guardar(T) T
        +buscarPorId(ID) Optional~T~
        +buscarTodos() List~T~
        +eliminar(ID) void
    }

    class RepositorioEnMemoria~T, ID~ {
        <<abstract>>
        -Map almacen
        +guardar(T) T
        +buscarPorId(ID) Optional~T~
    }

    class ProductoRepositorio {
        +guardar(Producto) Producto
        +buscarPorId(Long) Optional~Producto~
    }

    class ClienteRepositorio {
        +guardar(Cliente) Cliente
        +buscarPorId(UUID) Optional~Cliente~
    }

    Repositorio <|.. RepositorioEnMemoria
    RepositorioEnMemoria <|-- ProductoRepositorio
    RepositorioEnMemoria <|-- ClienteRepositorio
```

```java
/**
 * Implementación base abstracta que proporciona funcionalidad común.
 */
public abstract class RepositorioEnMemoria<T, ID> implements Repositorio<T, ID> {
    protected final Map<ID, T> almacen = new ConcurrentHashMap<>();

    // Método abstracto: cada entidad genera su ID de forma diferente
    protected abstract ID generarId();
    protected abstract T asignarId(T entidad, ID id);

    @Override
    public T guardar(T entidad) {
        ID id = generarId();
        T conId = asignarId(entidad, id);
        almacen.put(id, conId);
        return conId;
    }

    @Override
    public Optional<T> buscarPorId(ID id) {
        return Optional.ofNullable(almacen.get(id));
    }

    @Override
    public List<T> buscarTodos() {
        return List.copyOf(almacen.values());
    }

    @Override
    public void eliminar(ID id) {
        almacen.remove(id);
    }

    @Override
    public boolean existe(ID id) {
        return almacen.containsKey(id);
    }

    @Override
    public long contar() {
        return almacen.size();
    }
}

/**
 * Implementación concreta: fija los tipos T=Producto y ID=Long.
 */
public class ProductoRepo extends RepositorioEnMemoria<Producto, Long> {
    private final AtomicLong secuencia = new AtomicLong(0);

    @Override
    protected Long generarId() {
        return secuencia.incrementAndGet();
    }

    @Override
    protected Producto asignarId(Producto p, Long id) {
        return new Producto(id, p.nombre(), p.precio());
    }
}
```

## Genéricos con Records (Java 16+)

Los records pueden ser genéricos, proporcionando contenedores inmutables elegantes:

```java
/**
 * Resultado de una operación que puede ser exitosa o fallida.
 * Patrón muy utilizado en APIs.
 */
public sealed interface Resultado<T> {

    record Exito<T>(T valor) implements Resultado<T> {}

    record Error<T>(String mensaje, String codigo) implements Resultado<T> {}

    // Factory methods
    static <T> Resultado<T> exito(T valor) {
        return new Exito<>(valor);
    }

    static <T> Resultado<T> error(String mensaje, String codigo) {
        return new Error<>(mensaje, codigo);
    }

    // Método por defecto para mapear el resultado
    default <R> Resultado<R> map(Function<T, R> transformacion) {
        return switch (this) {
            case Exito<T> e -> Resultado.exito(transformacion.apply(e.valor()));
            case Error<T> err -> Resultado.error(err.mensaje(), err.codigo());
        };
    }
}

// Uso en servicio empresarial
public class PedidoService {

    public Resultado<Pedido> crearPedido(CrearPedidoDTO dto) {
        if (dto.items().isEmpty()) {
            return Resultado.error("El pedido debe tener al menos un item", "PED-001");
        }

        Pedido pedido = new Pedido(generarId(), dto.items(), EstadoPedido.CREADO);
        repositorio.guardar(pedido);

        return Resultado.exito(pedido);
    }
}

// El consumidor maneja el resultado de forma segura
Resultado<Pedido> resultado = servicio.crearPedido(dto);
switch (resultado) {
    case Resultado.Exito<Pedido> e -> System.out.println("Pedido creado: " + e.valor().id());
    case Resultado.Error<Pedido> err -> System.out.println("Error: " + err.mensaje());
}
```

## Ejemplo Empresarial Completo: Sistema de Eventos

```java
/**
 * Sistema de eventos genérico tipo pub/sub para una aplicación empresarial.
 * Demuestra clases genéricas, interfaces genéricas y herencia genérica.
 */

// Evento base
public sealed interface EventoDominio permits PedidoCreado, PagoProcesado, StockActualizado {
    String id();
    Instant timestamp();
}

// Eventos concretos
public record PedidoCreado(String id, Instant timestamp, Long pedidoId, BigDecimal total)
        implements EventoDominio {}

public record PagoProcesado(String id, Instant timestamp, Long pagoId, String estado)
        implements EventoDominio {}

public record StockActualizado(String id, Instant timestamp, String productoSku, int cantidad)
        implements EventoDominio {}

// Listener genérico: solo recibe eventos del tipo que le interesa
@FunctionalInterface
public interface EventoListener<E extends EventoDominio> {
    void manejar(E evento);
}

// Bus de eventos con type safety
public class BusEventos {
    // Mapa de tipo de evento a lista de listeners
    private final Map<Class<?>, List<EventoListener<?>>> listeners = new ConcurrentHashMap<>();

    /**
     * Registra un listener para un tipo específico de evento.
     */
    public <E extends EventoDominio> void registrar(Class<E> tipoEvento, EventoListener<E> listener) {
        listeners.computeIfAbsent(tipoEvento, k -> new CopyOnWriteArrayList<>())
                 .add(listener);
    }

    /**
     * Publica un evento a todos los listeners registrados para ese tipo.
     */
    @SuppressWarnings("unchecked") // Seguro porque registrar() garantiza la consistencia
    public <E extends EventoDominio> void publicar(E evento) {
        List<EventoListener<?>> handlers = listeners.getOrDefault(evento.getClass(), List.of());
        for (EventoListener<?> handler : handlers) {
            ((EventoListener<E>) handler).manejar(evento);
        }
    }
}

// Uso del sistema
public class Aplicacion {
    public static void main(String[] args) {
        BusEventos bus = new BusEventos();

        // Registrar listeners type-safe
        bus.registrar(PedidoCreado.class, evento ->
            System.out.println("Nuevo pedido #" + evento.pedidoId() + " por $" + evento.total())
        );

        bus.registrar(PagoProcesado.class, evento ->
            System.out.println("Pago #" + evento.pagoId() + " estado: " + evento.estado())
        );

        bus.registrar(StockActualizado.class, evento ->
            System.out.println("Stock de " + evento.productoSku() + ": " + evento.cantidad())
        );

        // Publicar eventos
        bus.publicar(new PedidoCreado(UUID.randomUUID().toString(), Instant.now(), 1001L, new BigDecimal("299.99")));
        bus.publicar(new PagoProcesado(UUID.randomUUID().toString(), Instant.now(), 5001L, "APROBADO"));
    }
}
```

## Cuándo Usar / No Usar Clases Genéricas

### Usar cuando:
- Necesitas **reutilizar lógica** para múltiples tipos (repositorios, caches, contenedores)
- Quieres **eliminar casts** y ganar type safety
- Diseñas **APIs o frameworks** que otros consumirán
- Implementas **patrones de diseño** (Strategy, Factory, Observer) con tipos variables

### No usar cuando:
- La clase solo trabaja con **un tipo concreto** (no la hagas genérica por las dudas)
- Necesitas **operaciones específicas** del tipo (mejor usa la clase concreta)
- El genérico solo se usa en **un lugar** (posible sobreingeniería)
- La complejidad del genérico **excede el beneficio** para el equipo

## Errores Comunes

### 1. Crear clases genéricas innecesarias
```java
// MAL: sobreingeniería - solo se usa con String
public class Validador<T> {
    public boolean esValido(T valor) {
        return valor.toString().length() > 0; // Solo usa métodos de Object
    }
}

// BIEN: si solo necesitas String, usa String
public class ValidadorTexto {
    public boolean esValido(String valor) {
        return !valor.isBlank();
    }
}
```

### 2. No usar el operador diamante
```java
// MAL: redundante
Map<String, List<Integer>> mapa = new HashMap<String, List<Integer>>();

// BIEN: operador diamante
Map<String, List<Integer>> mapa = new HashMap<>();
```

### 3. Confundir herencia de tipos con herencia de genéricos
```java
// Integer extiende Number, PERO:
// List<Integer> NO extiende List<Number>
List<Number> numeros = new ArrayList<Integer>(); // ERROR DE COMPILACIÓN
// Los genéricos son INVARIANTES
```

## Buenas Prácticas

- Sigue las **convenciones de nombres** (T, E, K, V, R)
- Usa **bounded types** cuando necesites invocar métodos específicos del parámetro
- Prefiere **interfaces genéricas** sobre clases abstractas genéricas cuando sea posible
- Documenta las **restricciones del tipo** en Javadoc: `@param <T> el tipo de entidad, debe implementar Serializable`
- Usa **records genéricos** para DTOs y value objects inmutables (Java 16+)
- Aplica el **principio de mínimo privilegio**: no expongas más parámetros genéricos de los necesarios

## Checklist de Aprendizaje

- [ ] Puedo crear una clase genérica con uno o más parámetros de tipo
- [ ] Conozco las convenciones de nombres T, E, K, V, N, R
- [ ] Sé usar bounded type parameters (`T extends Comparable<T>`)
- [ ] Entiendo que los genéricos son invariantes
- [ ] Puedo implementar interfaces genéricas con tipos concretos
- [ ] Sé usar records genéricos (Java 16+)
- [ ] Puedo diseñar una jerarquía de clases con genéricos

## FAQ

**P: ¿Cuántos parámetros de tipo puede tener una clase?**
R: No hay límite formal, pero más de 3 es señal de mal diseño. Si necesitas más, considera dividir la clase.

**P: ¿Puedo tener un constructor genérico en una clase no genérica?**
R: Sí. Un constructor puede declarar sus propios parámetros de tipo independientes de la clase.

**P: ¿Los genéricos afectan al patrón Singleton?**
R: Sí, un singleton genérico es complicado por el type erasure. Todas las instancias de `Singleton<String>` y `Singleton<Integer>` comparten la misma clase en runtime.

**P: ¿Puedo extender de un tipo genérico y agregar más parámetros?**
R: Sí. `class MiClase<T, U> extends Base<T>` es perfectamente válido.

## Errores en Entrevistas

1. **"Se puede hacer `T.class`"** - Falso. El tipo T no existe en runtime.
2. **"Una clase genérica genera múltiples clases en bytecode"** - Falso. Solo hay una clase; el type erasure produce una sola versión.
3. **"Los campos estáticos pueden usar el parámetro de tipo de la clase"** - Falso. Los campos estáticos pertenecen a la clase, no a la instancia, y los parámetros de tipo son por instancia.

## Links Oficiales

- [Generic Types - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/java/generics/types.html)
- [Bounded Type Parameters](https://docs.oracle.com/javase/tutorial/java/generics/bounded.html)
- [Record Classes - JEP 395](https://openjdk.org/jeps/395)

## Ejercicios

1. **Básico**: Crea una clase `Pila<T>` (stack) con métodos `push(T)`, `pop()`, `peek()`, `isEmpty()` y `size()`. Usa internamente un `ArrayList<T>`.
2. **Intermedio**: Implementa la interfaz `Repositorio<T, ID>` mostrada arriba para una entidad `Empleado` con ID de tipo `UUID`.
3. **Avanzado**: Diseña un sistema `Pipeline<I, O>` que encadene transformaciones: `Pipeline.de(String.class).agregar(s -> s.trim()).agregar(s -> s.toUpperCase()).ejecutar("  hola  ")` debe retornar `"HOLA"`.

---

> **Anterior**: [01 - Introducción a Genéricos](./01-introduccion-genericos.md) | **Siguiente**: [03 - Métodos Genéricos](./03-metodos-genericos.md)
