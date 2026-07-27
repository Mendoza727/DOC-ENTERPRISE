# 02 - Interfaces Funcionales en Java

## ¿Qué es una Interface Funcional?

Una **interface funcional** es una interface que tiene exactamente **un método abstracto** (SAM - Single Abstract Method). Es el "tipo" que las expresiones lambda implementan. Puede tener múltiples métodos `default` y `static`, pero solo un abstracto.

```java
// Interface funcional: exactamente 1 método abstracto
@FunctionalInterface
public interface Saludo {
    String saludar(String nombre);

    // Métodos default no cuentan - puede tener varios
    default String saludarFormal(String nombre) {
        return saludar("Sr./Sra. " + nombre);
    }

    // Métodos static no cuentan
    static Saludo mayusculas() {
        return nombre -> "HOLA, " + nombre.toUpperCase();
    }
}

// Uso con lambda
Saludo simple = nombre -> "Hola, " + nombre;
Saludo formal = nombre -> "Estimado/a " + nombre + ", le saluda atentamente";

System.out.println(simple.saludar("Ana"));      // Hola, Ana
System.out.println(formal.saludarFormal("Ana")); // Estimado/a Sr./Sra. Ana, le saluda atentamente
```

## @FunctionalInterface

La anotación `@FunctionalInterface` es **opcional** pero recomendada. Le indica al compilador que la interface debe ser funcional, y produce un error si tiene más de un método abstracto.

```java
// CORRECTO: un solo método abstracto
@FunctionalInterface
public interface Transformador<T> {
    T transformar(T valor);
}

// ERROR DE COMPILACIÓN: dos métodos abstractos
// @FunctionalInterface
// public interface NoFuncional {
//     void metodoA();
//     void metodoB(); // Error: Multiple non-overriding abstract methods
// }

// CORRECTO: métodos de Object no cuentan como abstractos
@FunctionalInterface
public interface MiInterface {
    void ejecutar();

    // Estos no cuentan porque los hereda de Object
    String toString();
    boolean equals(Object o);
    int hashCode();
}
```

## Interfaces Funcionales del JDK (java.util.function)

El paquete `java.util.function` contiene 43 interfaces funcionales. Las más importantes se organizan en cuatro familias:

### Diagrama de las principales interfaces funcionales

```mermaid
graph TD
    A[Interfaces Funcionales] --> B["Predicate&lt;T&gt;<br/>T → boolean"]
    A --> C["Function&lt;T,R&gt;<br/>T → R"]
    A --> D["Consumer&lt;T&gt;<br/>T → void"]
    A --> E["Supplier&lt;T&gt;<br/>() → T"]
    A --> F["UnaryOperator&lt;T&gt;<br/>T → T"]
    A --> G["BinaryOperator&lt;T&gt;<br/>(T, T) → T"]

    C --> C1["BiFunction&lt;T,U,R&gt;<br/>(T, U) → R"]
    B --> B1["BiPredicate&lt;T,U&gt;<br/>(T, U) → boolean"]
    D --> D1["BiConsumer&lt;T,U&gt;<br/>(T, U) → void"]
```

### Tabla resumen completa

| Interface | Parámetros | Retorno | Método | Uso típico |
|-----------|-----------|---------|--------|------------|
| `Predicate<T>` | `T` | `boolean` | `test(T)` | Filtrar, validar |
| `Function<T,R>` | `T` | `R` | `apply(T)` | Transformar |
| `Consumer<T>` | `T` | `void` | `accept(T)` | Ejecutar acción |
| `Supplier<T>` | ninguno | `T` | `get()` | Proveer valores |
| `UnaryOperator<T>` | `T` | `T` | `apply(T)` | Transformar mismo tipo |
| `BinaryOperator<T>` | `T, T` | `T` | `apply(T,T)` | Combinar dos valores |
| `BiFunction<T,U,R>` | `T, U` | `R` | `apply(T,U)` | Transformar dos inputs |
| `BiPredicate<T,U>` | `T, U` | `boolean` | `test(T,U)` | Validar con dos inputs |
| `BiConsumer<T,U>` | `T, U` | `void` | `accept(T,U)` | Acción con dos inputs |

## Predicate\<T\>

Recibe un argumento y retorna `boolean`. Ideal para **filtros y validaciones**.

```java
// Predicados simples
Predicate<String> noVacio = s -> !s.isBlank();
Predicate<Integer> esPar = n -> n % 2 == 0;
Predicate<Integer> esPositivo = n -> n > 0;

// Usar con stream
List<String> filtrados = nombres.stream()
    .filter(noVacio)
    .toList();

// Composición de predicados
Predicate<Integer> esParYPositivo = esPar.and(esPositivo);
Predicate<Integer> esParOPositivo = esPar.or(esPositivo);
Predicate<Integer> noEsPar = esPar.negate();

// Ejemplo empresarial: validación de clientes
Predicate<Cliente> esActivo = Cliente::isActivo;
Predicate<Cliente> tieneEmail = c -> c.email() != null && !c.email().isBlank();
Predicate<Cliente> esMayorDeEdad = c -> c.edad() >= 18;

Predicate<Cliente> clienteValido = esActivo
    .and(tieneEmail)
    .and(esMayorDeEdad);

List<Cliente> clientesValidos = clientes.stream()
    .filter(clienteValido)
    .toList();
```

### Predicate estáticos útiles

```java
// Predicate.isEqual: compara con equals
Predicate<String> esJava = Predicate.isEqual("Java");
boolean resultado = esJava.test("Java"); // true

// Predicate.not (Java 11+): niega un method reference
List<String> noVacias = strings.stream()
    .filter(Predicate.not(String::isBlank))
    .toList();
```

## Function\<T, R\>

Recibe un argumento de tipo `T` y retorna un resultado de tipo `R`. Ideal para **transformaciones**.

```java
// Funciones de transformación
Function<String, Integer> longitud = String::length;
Function<String, String> mayusculas = String::toUpperCase;
Function<Integer, String> aTexto = i -> "Número: " + i;

// Usar con stream
List<Integer> longitudes = nombres.stream()
    .map(longitud)
    .toList();

// Composición
Function<String, String> trimYMayusculas = ((Function<String, String>) String::trim)
    .andThen(String::toUpperCase);

// Ejemplo empresarial: pipeline de transformación de datos
Function<Pedido, PedidoDTO> pedidoADTO = pedido -> new PedidoDTO(
    pedido.id(),
    pedido.cliente().nombre(),
    pedido.total().setScale(2, RoundingMode.HALF_UP),
    pedido.estado().name(),
    pedido.fecha().format(DateTimeFormatter.ISO_LOCAL_DATE)
);

List<PedidoDTO> dtos = pedidos.stream()
    .map(pedidoADTO)
    .toList();

// Function.identity(): retorna el mismo elemento
Map<Long, Pedido> mapaPedidos = pedidos.stream()
    .collect(Collectors.toMap(Pedido::id, Function.identity()));
```

## Consumer\<T\>

Recibe un argumento y **no retorna nada** (void). Ideal para **efectos secundarios** como imprimir, guardar, enviar.

```java
// Consumers simples
Consumer<String> imprimir = System.out::println;
Consumer<String> guardarEnLog = s -> logger.info("Procesado: {}", s);

// Usar con forEach
nombres.forEach(imprimir);

// Composición con andThen
Consumer<Pedido> procesarPedido = ((Consumer<Pedido>) p -> validar(p))
    .andThen(p -> calcularImpuestos(p))
    .andThen(p -> guardarEnBD(p))
    .andThen(p -> enviarConfirmacion(p));

pedidos.forEach(procesarPedido);

// Ejemplo empresarial: notificaciones
Consumer<Usuario> enviarBienvenida = usuario -> {
    emailService.enviar(
        usuario.email(),
        "Bienvenido, " + usuario.nombre(),
        plantilla.renderizar("bienvenida", Map.of("nombre", usuario.nombre()))
    );
};

Consumer<Usuario> registrarActividad = usuario -> {
    actividadService.registrar(usuario.id(), "REGISTRO", Instant.now());
};

Consumer<Usuario> onboardingCompleto = enviarBienvenida.andThen(registrarActividad);
nuevosUsuarios.forEach(onboardingCompleto);
```

## Supplier\<T\>

No recibe argumentos y **retorna un valor**. Ideal para **fábricas, lazy evaluation y valores por defecto**.

```java
// Suppliers simples
Supplier<String> uuid = () -> UUID.randomUUID().toString();
Supplier<LocalDateTime> ahora = LocalDateTime::now;
Supplier<List<String>> listaVacia = ArrayList::new;

// Usar con Optional (lazy)
String valor = optional.orElseGet(() -> calcularValorCostoso());

// Usar con fábricas
Supplier<Connection> conexionFactory = () -> {
    try {
        return DriverManager.getConnection(DB_URL, USER, PASS);
    } catch (SQLException e) {
        throw new RuntimeException("Error de conexión", e);
    }
};

// Ejemplo empresarial: lazy initialization
public class ConfiguracionLazy {
    private final Supplier<Map<String, String>> configSupplier;
    private Map<String, String> config;

    public ConfiguracionLazy(Supplier<Map<String, String>> configSupplier) {
        this.configSupplier = configSupplier;
    }

    public String obtener(String clave) {
        if (config == null) {
            config = configSupplier.get(); // Solo se carga cuando se necesita
        }
        return config.get(clave);
    }
}

// Uso: la configuración se lee del disco solo cuando se pide por primera vez
ConfiguracionLazy config = new ConfiguracionLazy(
    () -> leerConfiguracionDeDisco("/app/config.properties")
);
```

## UnaryOperator\<T\>

Caso especial de `Function<T, T>`: recibe un valor y retorna **el mismo tipo**. Ideal para **transformaciones in-place**.

```java
// UnaryOperator<T> extends Function<T, T>
UnaryOperator<String> trim = String::trim;
UnaryOperator<String> upper = String::toUpperCase;
UnaryOperator<String> exclamar = s -> s + "!";

// Composición
UnaryOperator<String> limpiarYFormatear = s -> upper.apply(trim.apply(exclamar.apply(s)));

// Uso con replaceAll de List
List<String> nombres = new ArrayList<>(List.of("  ana  ", "  bruno  ", "  carlos  "));
nombres.replaceAll(String::trim); // Modifica in-place: ["ana", "bruno", "carlos"]
nombres.replaceAll(String::toUpperCase); // ["ANA", "BRUNO", "CARLOS"]

// Ejemplo empresarial: pipeline de sanitización de datos
UnaryOperator<String> sanitizarEmail = email ->
    email.trim().toLowerCase().replaceAll("\\s+", "");

UnaryOperator<String> sanitizarNombre = nombre ->
    nombre.trim()
        .replaceAll("\\s+", " ")
        .replaceAll("[^\\p{L}\\s]", "");

// Stream.iterate usa UnaryOperator
Stream.iterate(1, n -> n * 2)  // UnaryOperator: int -> int
    .limit(10)
    .forEach(System.out::println);
```

## BinaryOperator\<T\>

Caso especial de `BiFunction<T, T, T>`: recibe **dos valores del mismo tipo** y retorna uno del mismo tipo. Ideal para **reducciones y combinaciones**.

```java
// BinaryOperator<T> extends BiFunction<T, T, T>
BinaryOperator<Integer> suma = Integer::sum;
BinaryOperator<Integer> maximo = Integer::max;
BinaryOperator<String> concatenar = String::concat;
BinaryOperator<BigDecimal> sumarDecimales = BigDecimal::add;

// Usar con reduce
int total = numeros.stream().reduce(0, suma);
Optional<Integer> max = numeros.stream().reduce(maximo);

// BinaryOperator.maxBy y minBy
BinaryOperator<Empleado> mayorSalario =
    BinaryOperator.maxBy(Comparator.comparing(Empleado::salario));

BinaryOperator<Empleado> menorSalario =
    BinaryOperator.minBy(Comparator.comparing(Empleado::salario));

// Ejemplo empresarial: merge de configuraciones
BinaryOperator<Map<String, String>> mergeMaps = (map1, map2) -> {
    Map<String, String> merged = new HashMap<>(map1);
    merged.putAll(map2); // map2 tiene prioridad
    return merged;
};

Map<String, String> configFinal = listaDeConfigs.stream()
    .reduce(Map.of(), mergeMaps);
```

## BiFunction, BiPredicate, BiConsumer

Las variantes "Bi" aceptan **dos parámetros**:

```java
// BiFunction<T, U, R>: dos inputs, un output
BiFunction<String, Integer, String> repetir = String::repeat;
String resultado = repetir.apply("Ha", 3); // "HaHaHa"

// BiPredicate<T, U>: dos inputs, boolean output
BiPredicate<String, Integer> longitudMayorQue = (s, n) -> s.length() > n;
boolean test = longitudMayorQue.test("Hola", 3); // true

// BiConsumer<T, U>: dos inputs, sin output
BiConsumer<String, Integer> imprimirRepetido = (s, n) -> {
    for (int i = 0; i < n; i++) System.out.println(s);
};

// Uso con Map.forEach
Map<String, Integer> edades = Map.of("Ana", 25, "Bruno", 30);
edades.forEach((nombre, edad) -> System.out.println(nombre + ": " + edad));
// Map.forEach recibe BiConsumer<K, V>
```

## Variantes Especializadas para Primitivos

Para evitar boxing/unboxing, existen versiones especializadas:

| Genérica | Int | Long | Double |
|----------|-----|------|--------|
| `Predicate<T>` | `IntPredicate` | `LongPredicate` | `DoublePredicate` |
| `Function<T,R>` | `IntFunction<R>` | `LongFunction<R>` | `DoubleFunction<R>` |
| `Consumer<T>` | `IntConsumer` | `LongConsumer` | `DoubleConsumer` |
| `Supplier<T>` | `IntSupplier` | `LongSupplier` | `DoubleSupplier` |
| `UnaryOperator<T>` | `IntUnaryOperator` | `LongUnaryOperator` | `DoubleUnaryOperator` |
| `BinaryOperator<T>` | `IntBinaryOperator` | `LongBinaryOperator` | `DoubleBinaryOperator` |
| N/A | `ToIntFunction<T>` | `ToLongFunction<T>` | `ToDoubleFunction<T>` |

```java
// Sin especialización: boxing
Predicate<Integer> esPar = n -> n % 2 == 0; // Integer (boxing)

// Con especialización: sin boxing
IntPredicate esParPrim = n -> n % 2 == 0;   // int (primitivo)

// ToIntFunction: convierte objeto a int
ToIntFunction<String> longitud = String::length;
int len = longitud.applyAsInt("Hola"); // 4
```

## Ejemplo Empresarial Completo: Sistema de Procesamiento Configurable

```java
/**
 * Pipeline de procesamiento de datos configurable usando interfaces funcionales.
 * Cada paso del pipeline es una función que se puede intercambiar.
 */
public class PipelineProcesamiento<T> {

    private final Supplier<List<T>> fuenteDatos;
    private final List<Predicate<T>> filtros = new ArrayList<>();
    private final List<Consumer<T>> acciones = new ArrayList<>();
    private Function<T, T> transformacion = Function.identity();

    public PipelineProcesamiento(Supplier<List<T>> fuenteDatos) {
        this.fuenteDatos = fuenteDatos;
    }

    public PipelineProcesamiento<T> filtrar(Predicate<T> filtro) {
        filtros.add(filtro);
        return this;
    }

    public PipelineProcesamiento<T> transformar(UnaryOperator<T> transformacion) {
        this.transformacion = this.transformacion.andThen(transformacion);
        return this;
    }

    public PipelineProcesamiento<T> alProcesar(Consumer<T> accion) {
        acciones.add(accion);
        return this;
    }

    public List<T> ejecutar() {
        Predicate<T> filtroCompuesto = filtros.stream()
            .reduce(Predicate::and)
            .orElse(t -> true);

        Consumer<T> accionCompuesta = acciones.stream()
            .reduce(Consumer::andThen)
            .orElse(t -> {});

        return fuenteDatos.get().stream()
            .filter(filtroCompuesto)
            .map(transformacion)
            .peek(accionCompuesta)
            .toList();
    }
}

// Uso
record Producto(String nombre, String categoria, double precio) {}

Supplier<List<Producto>> fuente = () -> repositorio.obtenerTodos();

List<Producto> procesados = new PipelineProcesamiento<>(fuente)
    .filtrar(p -> p.precio() > 0)
    .filtrar(p -> p.categoria().equals("ELECTRONICA"))
    .transformar(p -> new Producto(p.nombre().toUpperCase(), p.categoria(), p.precio() * 0.9))
    .alProcesar(p -> logger.info("Procesado: {}", p.nombre()))
    .alProcesar(p -> metricas.incrementar("productos_procesados"))
    .ejecutar();
```

## Crear Interfaces Funcionales Personalizadas

```java
// Cuando las interfaces estándar no son suficientes
@FunctionalInterface
public interface TriFunction<A, B, C, R> {
    R apply(A a, B b, C c);
}

// Interface funcional con excepciones checked
@FunctionalInterface
public interface CheckedSupplier<T> {
    T get() throws Exception;
}

// Interface funcional para validaciones con mensaje
@FunctionalInterface
public interface Validador<T> {
    Optional<String> validar(T objeto);

    default Validador<T> and(Validador<T> otro) {
        return objeto -> {
            Optional<String> resultado = this.validar(objeto);
            return resultado.isPresent() ? resultado : otro.validar(objeto);
        };
    }
}

// Uso
Validador<String> noVacio = s -> s.isBlank()
    ? Optional.of("No puede estar vacío")
    : Optional.empty();

Validador<String> minLongitud = s -> s.length() < 3
    ? Optional.of("Mínimo 3 caracteres")
    : Optional.empty();

Validador<String> validadorNombre = noVacio.and(minLongitud);
```

## Errores Comunes

### 1. No usar @FunctionalInterface
```java
// Sin la anotación, alguien podría agregar otro método abstracto sin darse cuenta
public interface MiInterface {
    void ejecutar();
    // Alguien agrega esto y rompe las lambdas existentes:
    // void otroMetodo();
}

// BIEN: con anotación, el compilador protege la interface
@FunctionalInterface
public interface MiInterface {
    void ejecutar();
}
```

### 2. Usar la interface funcional incorrecta
```java
// MAL: usar Function cuando no hay input
Function<Void, String> generador = v -> "Hola"; // Necesita pasar null

// BIEN: usar Supplier
Supplier<String> generador = () -> "Hola";

// MAL: usar Function cuando no hay output
Function<String, Void> accion = s -> { System.out.println(s); return null; };

// BIEN: usar Consumer
Consumer<String> accion = System.out::println;
```

### 3. Olvidar las variantes primitivas
```java
// MAL: boxing innecesario
Function<Integer, Integer> duplicar = n -> n * 2; // Integer boxing

// BIEN: usar IntUnaryOperator
IntUnaryOperator duplicar = n -> n * 2; // int primitivo
```

## Buenas Prácticas

- Siempre usa **`@FunctionalInterface`** en tus interfaces funcionales
- Prefiere las **interfaces del JDK** (`Predicate`, `Function`, etc.) sobre crear las tuyas
- Usa **variantes primitivas** (`IntPredicate`, `ToDoubleFunction`) para evitar boxing
- **Nombra** tus variables funcionales descriptivamente: `Predicate<Cliente> esActivo` en vez de `Predicate<Cliente> p`
- Usa **composición** (`and`, `or`, `andThen`) en vez de lambdas complejas
- Crea interfaces funcionales **personalizadas** solo cuando las estándar no cubren tu caso

## Checklist

- [ ] Sé qué es una interface funcional y el SAM
- [ ] Conozco @FunctionalInterface y por qué usarla
- [ ] Domino Predicate, Function, Consumer, Supplier
- [ ] Conozco UnaryOperator, BinaryOperator y las variantes Bi
- [ ] Sé cuándo usar variantes primitivas
- [ ] Puedo crear interfaces funcionales personalizadas
- [ ] Sé componer interfaces funcionales (and, or, andThen)

## FAQ

**P: ¿Por qué Runnable y Callable son interfaces funcionales?**
R: Porque tienen exactamente un método abstracto (`run()` y `call()` respectivamente). Se pueden usar con lambdas aunque fueron creadas antes de Java 8.

**P: ¿Comparator es una interface funcional?**
R: Sí. Tiene un solo método abstracto (`compare`). Los demás métodos (`comparing`, `thenComparing`, `reversed`) son default o static.

**P: ¿Puedo tener una interface funcional que extienda otra?**
R: Sí, si la interface hija no agrega nuevos métodos abstractos. `UnaryOperator<T> extends Function<T, T>` es un ejemplo.

## Errores en Entrevistas

1. **"Una interface funcional no puede tener métodos default"** - Falso. Puede tener muchos; solo se limita a un abstracto.
2. **"@FunctionalInterface es obligatorio"** - Falso. Es opcional pero recomendado.
3. **"Consumer siempre imprime por consola"** - Falso. Consumer ejecuta cualquier acción void.
4. **"Function y UnaryOperator son lo mismo"** - No exactamente. UnaryOperator restringe el tipo de retorno al mismo tipo de entrada.

## Links Oficiales

- [java.util.function - Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/function/package-summary.html)
- [Predicate Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/function/Predicate.html)
- [Function Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/function/Function.html)

## Ejercicios

1. **Básico**: Crea un `Predicate<String>` que valide emails (contiene @ y .). Úsalo para filtrar una lista de strings.
2. **Intermedio**: Implementa un sistema de transformaciones encadenables usando `Function<T, R>`. Crea un pipeline que transforme `String -> String[]` (split por coma) -> `List<String>` -> `List<String>` (filtrar vacíos) -> `String` (join con ";").
3. **Avanzado**: Crea una interface funcional `Validador<T>` con método `Optional<String> validar(T obj)`, métodos default `and(Validador)` y `or(Validador)`, y un método static `de(Predicate<T>, String mensajeError)`. Úsala para validar un formulario de registro.

---

> **Anterior**: [01 - Expresiones Lambda](./01-expresiones-lambda.md) | **Siguiente**: [03 - Method References](./03-method-references.md)
