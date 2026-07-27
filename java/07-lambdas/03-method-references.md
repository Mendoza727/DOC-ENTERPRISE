# 03 - Method References (Referencias a Métodos)

## ¿Qué es una Method Reference?

Una **method reference** (referencia a método) es una forma abreviada de escribir una lambda que simplemente **delega** a un método existente. Usa el operador `::` para referirse al método sin invocarlo.

```java
// Lambda que delega a un método existente
Function<String, Integer> lambda = s -> Integer.parseInt(s);

// Method reference equivalente (más concisa)
Function<String, Integer> ref = Integer::parseInt;

// Ambas hacen exactamente lo mismo
```

### ¿Cuándo usar method reference vs lambda?

```java
// Usar method reference: cuando la lambda SOLO delega
nombres.stream().map(s -> s.toUpperCase())      // Lambda
nombres.stream().map(String::toUpperCase)        // Method reference - más limpio

// Usar lambda: cuando hay lógica adicional
nombres.stream().map(s -> s.substring(0, 3).toUpperCase())  // Lambda necesaria
```

## Cuatro Tipos de Method References

### Tabla resumen

| Tipo | Sintaxis | Lambda equivalente | Ejemplo |
|------|----------|-------------------|---------|
| Método estático | `Clase::metodoEstatico` | `x -> Clase.metodoEstatico(x)` | `Integer::parseInt` |
| Método de instancia particular | `instancia::metodo` | `x -> instancia.metodo(x)` | `System.out::println` |
| Método de instancia por tipo | `Tipo::metodo` | `(obj, args) -> obj.metodo(args)` | `String::toUpperCase` |
| Constructor | `Clase::new` | `x -> new Clase(x)` | `ArrayList::new` |

### Diagrama de los cuatro tipos

```mermaid
graph TD
    A[Method References ::] --> B["Estático<br/>Clase::metodoEstatico"]
    A --> C["Instancia particular<br/>objeto::metodo"]
    A --> D["Instancia por tipo<br/>Tipo::metodo"]
    A --> E["Constructor<br/>Clase::new"]

    B --> B1["Integer::parseInt<br/>Math::abs<br/>Collections::sort"]
    C --> C1["System.out::println<br/>miLista::add<br/>this::procesar"]
    D --> D1["String::toUpperCase<br/>String::length<br/>Object::toString"]
    E --> E1["ArrayList::new<br/>String::new<br/>int[]::new"]
```

## 1. Referencia a Método Estático

Referencia a un método **static** de una clase. La forma más directa.

```java
// Sintaxis: Clase::metodoEstatico
// Lambda equivalente: args -> Clase.metodoEstatico(args)

// Integer.parseInt(String) -> int
Function<String, Integer> parsear = Integer::parseInt;
int numero = parsear.apply("42"); // 42

// Math.abs(int) -> int
IntUnaryOperator absoluto = Math::abs;
int positivo = absoluto.applyAsInt(-5); // 5

// String.valueOf(Object) -> String
Function<Object, String> aTexto = String::valueOf;
String texto = aTexto.apply(42); // "42"

// Uso con streams
List<Integer> numeros = List.of("1", "2", "3", "4", "5").stream()
    .map(Integer::parseInt)        // Method reference a método estático
    .toList();
// [1, 2, 3, 4, 5]

// Filtrar con método estático de validación
List<String> emails = datos.stream()
    .filter(EmailValidator::esValido)  // Method reference a validador estático
    .toList();
```

## 2. Referencia a Método de Instancia Particular

Referencia a un método de una **instancia específica** (un objeto concreto ya existente).

```java
// Sintaxis: instancia::metodo
// Lambda equivalente: args -> instancia.metodo(args)

// System.out es una instancia específica de PrintStream
Consumer<String> imprimir = System.out::println;
imprimir.accept("Hola"); // Imprime "Hola"

// Una lista específica
List<String> resultados = new ArrayList<>();
Consumer<String> agregar = resultados::add;
agregar.accept("item1");
agregar.accept("item2");
// resultados = ["item1", "item2"]

// this como instancia
public class PedidoService {
    public void procesarPedidos(List<Pedido> pedidos) {
        pedidos.stream()
            .filter(this::esValido)        // this::esValido
            .forEach(this::procesar);       // this::procesar
    }

    private boolean esValido(Pedido p) {
        return p.total().compareTo(BigDecimal.ZERO) > 0;
    }

    private void procesar(Pedido p) {
        // Lógica de procesamiento
    }
}

// Ejemplo empresarial: logger como instancia
Logger logger = LoggerFactory.getLogger(MiServicio.class);
Consumer<String> logInfo = logger::info;
List.of("Paso 1", "Paso 2", "Paso 3").forEach(logInfo);

// Ejemplo: comparador como instancia
Collator collator = Collator.getInstance(new Locale("es"));
nombres.sort(collator::compare); // Ordenar con reglas del español
```

## 3. Referencia a Método de Instancia por Tipo (Unbound)

Referencia a un método de instancia donde la **instancia se pasa como primer argumento**. El tipo declara el método, pero no hay instancia fija.

```java
// Sintaxis: Tipo::metodoInstancia
// Lambda equivalente: (obj, args) -> obj.metodoInstancia(args)

// String::toUpperCase -> el String se pasa como argumento
Function<String, String> upper = String::toUpperCase;
// Equivalente a: s -> s.toUpperCase()
String resultado = upper.apply("hola"); // "HOLA"

// String::length
Function<String, Integer> longitud = String::length;
// Equivalente a: s -> s.length()

// String::compareTo -> recibe la instancia Y el argumento
BiFunction<String, String, Integer> comparar = String::compareTo;
// Equivalente a: (a, b) -> a.compareTo(b)

// Uso con streams: cada String invoca su propio método
List<String> mayusculas = nombres.stream()
    .map(String::toUpperCase)
    .toList();

// Ejemplo empresarial: extraer campos de objetos
List<String> emailsClientes = clientes.stream()
    .map(Cliente::email)           // cliente.email()
    .filter(Predicate.not(String::isBlank))
    .toList();

// Ordenar por método de instancia
clientes.sort(Comparator.comparing(Cliente::nombre));
```

### Diferencia visual: Instancia particular vs Por tipo

```java
// INSTANCIA PARTICULAR: el objeto YA existe
String saludo = "Hola";
Predicate<String> empiezaConHola = saludo::startsWith;
// Equivale a: s -> saludo.startsWith(s)
empiezaConHola.test("Hol"); // true -> "Hola".startsWith("Hol")

// POR TIPO: el objeto se pasa como argumento
Predicate<String> estaVacio = String::isEmpty;
// Equivale a: s -> s.isEmpty()
estaVacio.test(""); // true -> "".isEmpty()
```

```mermaid
flowchart TD
    subgraph bound ["Instancia particular (bound)"]
        A1["saludo::startsWith"] --> A2["saludo.startsWith(argumento)"]
        A3["El objeto está FIJO: saludo"]
    end

    subgraph unbound ["Por tipo (unbound)"]
        B1["String::isEmpty"] --> B2["argumento.isEmpty()"]
        B3["El objeto ES el argumento"]
    end
```

## 4. Referencia a Constructor

Referencia al constructor de una clase. Usa `::new`.

```java
// Sintaxis: Clase::new
// Lambda equivalente: args -> new Clase(args)

// Constructor sin argumentos
Supplier<ArrayList<String>> crearLista = ArrayList::new;
ArrayList<String> lista = crearLista.get();

// Constructor con un argumento
Function<String, StringBuilder> crearSB = StringBuilder::new;
StringBuilder sb = crearSB.apply("Hola");

// Constructor con dos argumentos
BiFunction<String, Integer, Empleado> crearEmpleado = Empleado::new;
// Requiere que Empleado tenga constructor (String, Integer)

// Constructor de array
IntFunction<String[]> crearArray = String[]::new;
String[] array = crearArray.apply(10); // new String[10]

// Uso con toArray
String[] arrayDeNombres = nombres.stream()
    .toArray(String[]::new);

// Constructor de Records
record Producto(String nombre, double precio) {}
BiFunction<String, Double, Producto> factory = Producto::new;
Producto p = factory.apply("Laptop", 999.99);

// Ejemplo empresarial: transformar datos a objetos
List<Configuracion> configs = datosRaw.stream()
    .map(Configuracion::new) // Constructor reference
    .toList();
```

### Cómo se selecciona el constructor

```java
// El contexto (tipo de interface funcional) determina cuál constructor se usa
// Si Producto tiene:
// - Producto()
// - Producto(String nombre)
// - Producto(String nombre, double precio)

Supplier<Producto> s = Producto::new;                   // Usa Producto()
Function<String, Producto> f = Producto::new;           // Usa Producto(String)
BiFunction<String, Double, Producto> bf = Producto::new; // Usa Producto(String, Double)
```

## Ejemplo Empresarial Completo: Pipeline con Method References

```java
/**
 * Pipeline de procesamiento de pedidos usando extensivamente method references.
 */
public class ProcesadorPedidos {

    private final PedidoRepository repositorio;
    private final ValidadorPedido validador;
    private final CalculadorImpuestos calculador;
    private final NotificacionService notificador;
    private final Logger log = LoggerFactory.getLogger(getClass());

    record PedidoResumen(Long id, String cliente, BigDecimal totalConImpuestos) {}

    /**
     * Pipeline con method references: claro y legible.
     */
    public List<PedidoResumen> procesarPendientes() {
        return repositorio.findAll().stream()
            .filter(this::estaPendiente)               // instancia::metodo
            .filter(validador::esValido)                // instancia::metodo
            .map(this::aplicarImpuestos)                // instancia::metodo
            .map(this::crearResumen)                    // instancia::metodo
            .peek(notificador::enviarConfirmacion)      // instancia::metodo
            .toList();
    }

    /**
     * Misma lógica con lambdas (para comparar legibilidad).
     */
    public List<PedidoResumen> procesarConLambdas() {
        return repositorio.findAll().stream()
            .filter(p -> this.estaPendiente(p))
            .filter(p -> validador.esValido(p))
            .map(p -> this.aplicarImpuestos(p))
            .map(p -> this.crearResumen(p))
            .peek(r -> notificador.enviarConfirmacion(r))
            .toList();
    }

    private boolean estaPendiente(Pedido p) {
        return p.estado() == EstadoPedido.PENDIENTE;
    }

    private Pedido aplicarImpuestos(Pedido p) {
        BigDecimal impuesto = calculador.calcular(p);
        return new Pedido(p.id(), p.cliente(), p.total().add(impuesto),
                         p.estado(), p.items());
    }

    private PedidoResumen crearResumen(Pedido p) {
        return new PedidoResumen(p.id(), p.cliente(), p.total());
    }
}
```

## Tabla Comparativa: Lambda vs Method Reference

| Lambda | Method Reference | Tipo |
|--------|-----------------|------|
| `s -> Integer.parseInt(s)` | `Integer::parseInt` | Estático |
| `s -> System.out.println(s)` | `System.out::println` | Instancia particular |
| `s -> s.toUpperCase()` | `String::toUpperCase` | Instancia por tipo |
| `s -> s.length()` | `String::length` | Instancia por tipo |
| `() -> new ArrayList<>()` | `ArrayList::new` | Constructor |
| `n -> new int[n]` | `int[]::new` | Constructor de array |
| `(a, b) -> a.compareTo(b)` | `String::compareTo` | Instancia por tipo |
| `p -> this.validar(p)` | `this::validar` | Instancia particular |

## Cuándo Usar Method References

### Usar cuando:
- La lambda **solo delega** a un método existente sin lógica adicional
- Mejora la **legibilidad**: `String::toUpperCase` vs `s -> s.toUpperCase()`
- El **nombre del método** es descriptivo

### No usar cuando:
- Necesitas **lógica adicional**: `s -> s.substring(0, 3)`
- La lambda tiene **múltiples sentencias**
- El method reference es **ambiguo** o confuso
- Necesitas **reordenar** parámetros: `(a, b) -> metodo(b, a)`

## Errores Comunes

### 1. Intentar method reference con lógica adicional
```java
// NO es posible
// nombres.stream().map(String::substring(0, 3)); // ERROR

// Necesitas lambda
nombres.stream().map(s -> s.substring(0, 3));
```

### 2. Confundir bound con unbound
```java
Supplier<Integer> a = "Hola"::length;         // Bound: siempre retorna 4
Function<String, Integer> b = String::length;  // Unbound: depende del argumento
```

### 3. Ambigüedad con métodos sobrecargados
```java
// Si hay overloading, el contexto (tipo de interface funcional) desambigua
Consumer<String> a = System.out::println;    // println(String)
Consumer<Integer> b = System.out::println;   // println(int) - autoboxing
```

### 4. ::new con constructor incorrecto
```java
// El contexto determina cuál constructor se usa
// Si no hay constructor compatible, error de compilación
Function<String, Producto> f = Producto::new;
// Requiere que exista Producto(String) - si no existe, no compila
```

## Buenas Prácticas

- Prefiere method references sobre lambdas simples que solo delegan
- Usa nombres de métodos **descriptivos** para method references autoexplicativos
- Si un method reference es **confuso**, usa lambda con código explícito
- Mantén **consistencia** en el equipo
- Extrae lambdas complejas a **métodos privados** y luego usa method references
- Aprovecha `this::metodo` para references a **métodos de la misma clase**

## Checklist

- [ ] Conozco los cuatro tipos de method references
- [ ] Sé la diferencia entre bound (instancia particular) y unbound (por tipo)
- [ ] Puedo convertir lambdas simples a method references y viceversa
- [ ] Entiendo cómo `::new` selecciona el constructor correcto
- [ ] Sé cuándo usar method reference y cuándo lambda
- [ ] Puedo usar `this::metodo` y `super::metodo`

## FAQ

**P: ¿Method reference es más rápido que lambda?**
R: No hay diferencia significativa en rendimiento. Ambos usan `invokedynamic`. La ventaja es de legibilidad.

**P: ¿Puedo hacer method reference a un método privado?**
R: Sí, siempre que estés dentro de la misma clase.

**P: ¿`super::metodo` es válido?**
R: Sí. Referencia al método de la superclase.

**P: ¿Puedo hacer method reference a un método genérico?**
R: Sí. El compilador normalmente infiere el tipo, o puedes especificarlo: `Collections::<String>emptyList`.

## Errores en Entrevistas

1. **"Method reference siempre es mejor que lambda"** - Falso. Solo cuando la lambda es simple delegación.
2. **"::new siempre usa el constructor sin argumentos"** - Falso. El contexto determina cuál constructor.
3. **"No se puede hacer method reference a métodos con parámetros"** - Falso. La interface funcional maneja los parámetros.
4. **"String::length y 'hola'::length son equivalentes"** - Falso. El primero es unbound (Function), el segundo es bound (Supplier).

## Links Oficiales

- [Method References - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/java/javaOO/methodreferences.html)
- [JLS 15.13 - Method Reference Expressions](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.13)

## Ejercicios

1. **Básico**: Reescribe como method references: a) `s -> s.toLowerCase()`, b) `s -> System.out.println(s)`, c) `() -> new HashMap<>()`, d) `s -> Integer.valueOf(s)`.
2. **Intermedio**: Dado un servicio con métodos `validar(Pedido)`, `calcularTotal(Pedido)` y `guardar(Pedido)`, escribe un pipeline usando method references.
3. **Avanzado**: Crea un sistema de transformadores encadenables registrados como method references. Implementa `Transformer<T>` que encadene `UnaryOperator<T>` y los aplique a un Stream.

---

> **Anterior**: [02 - Interfaces Funcionales](./02-interfaces-funcionales.md) | **Siguiente**: [04 - Composición Funcional](./04-composicion-funcional.md)
