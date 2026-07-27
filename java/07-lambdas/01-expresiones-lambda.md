# 01 - Expresiones Lambda en Java

## ¿Qué es una Expresión Lambda?

Una expresión lambda es una **función anónima** (sin nombre) que puede pasarse como argumento a un método o almacenarse en una variable. Introducidas en Java 8, las lambdas permiten tratar la funcionalidad como un "ciudadano de primera clase" en Java.

```java
// Clase anónima (pre-Java 8)
Comparator<String> comparadorViejo = new Comparator<String>() {
    @Override
    public int compare(String a, String b) {
        return a.length() - b.length();
    }
};

// Lambda equivalente (Java 8+)
Comparator<String> comparadorLambda = (a, b) -> a.length() - b.length();
```

## Sintaxis de las Expresiones Lambda

### Formas sintácticas

```java
// 1. Con paréntesis, tipos explícitos y llaves
(String a, String b) -> { return a.length() - b.length(); }

// 2. Con paréntesis, tipos inferidos y llaves
(a, b) -> { return a.length() - b.length(); }

// 3. Con paréntesis, tipos inferidos, sin llaves (expresión simple)
(a, b) -> a.length() - b.length()

// 4. Sin paréntesis (un solo parámetro, tipo inferido)
x -> x * 2

// 5. Sin parámetros
() -> System.out.println("Hola")

// 6. Bloque con múltiples sentencias
(a, b) -> {
    int diff = a.length() - b.length();
    System.out.println("Comparando: " + a + " vs " + b);
    return diff;
}
```

### Tabla resumen de sintaxis

| Parámetros | Con tipo explícito | Con tipo inferido | Ejemplo |
|-----------|-------------------|-------------------|---------|
| Ninguno | N/A | `() -> expr` | `() -> 42` |
| Uno | `(String s) -> expr` | `s -> expr` | `s -> s.length()` |
| Dos | `(String a, int b) -> expr` | `(a, b) -> expr` | `(a, b) -> a + b` |
| Múltiples | `(T a, U b, V c) -> expr` | `(a, b, c) -> expr` | `(a, b, c) -> a + b + c` |

### Reglas de sintaxis

```java
// CORRECTO: todos con tipo o ninguno con tipo
(String a, String b) -> a + b    // OK: ambos con tipo
(a, b) -> a + b                  // OK: ambos sin tipo

// INCORRECTO: mezclar con y sin tipo
// (String a, b) -> a + b        // ERROR: no se puede mezclar

// CORRECTO: sin paréntesis para un parámetro sin tipo
x -> x * 2                       // OK

// INCORRECTO: sin paréntesis con tipo
// String x -> x.length()        // ERROR: necesita paréntesis
(String x) -> x.length()         // OK

// CORRECTO: paréntesis obligatorios con cero o 2+ parámetros
() -> "hola"
(a, b) -> a + b
```

## Variables Capturadas (Closures)

Las lambdas pueden **capturar** (usar) variables del ámbito exterior. Estas variables deben ser **final** o **effectively final**.

### ¿Qué es Effectively Final?

Una variable es effectively final si su valor **no cambia** después de la inicialización, aunque no tenga la palabra `final`.

```java
// Final explícito
final String saludo = "Hola";
Runnable r1 = () -> System.out.println(saludo); // OK

// Effectively final: no tiene 'final' pero nunca se modifica
String despedida = "Adiós";
Runnable r2 = () -> System.out.println(despedida); // OK

// NO effectively final: se modifica después
String mensaje = "Hola";
mensaje = "Adiós"; // Modificación
// Runnable r3 = () -> System.out.println(mensaje); // ERROR DE COMPILACIÓN
// "Variable used in lambda expression should be final or effectively final"
```

### ¿Por qué esta restricción?

```mermaid
flowchart TD
    A["Lambda captura variable 'x'"] --> B["La lambda se ejecuta en otro thread"]
    B --> C{"¿x fue modificada<br/>después de la captura?"}
    C -->|"Sí"| D["¿Qué valor de x usa?<br/>INCONSISTENCIA"]
    C -->|"No (effectively final)"| E["Valor predecible<br/>SEGURO"]

    D --> F["Java prohíbe esto"]
    E --> G["Java permite esto"]
```

```java
// El problema: la lambda captura una COPIA del valor
// Si la variable cambiara, la lambda tendría un valor desactualizado

// Ejemplo del problema (si Java lo permitiera):
int contador = 0;
// Runnable r = () -> System.out.println(contador); // ERROR
// contador++; // ¿La lambda vería 0 o 1? Ambigüedad

// Solución 1: usar AtomicInteger (objeto mutable)
AtomicInteger contadorAtomic = new AtomicInteger(0);
Runnable r = () -> System.out.println(contadorAtomic.get()); // OK
contadorAtomic.incrementAndGet(); // Modifica el contenido, no la referencia

// Solución 2: usar array de un elemento
int[] contadorArr = {0};
Runnable r2 = () -> System.out.println(contadorArr[0]); // OK
contadorArr[0]++; // Modifica el contenido, no la referencia
```

### Captura de variables de instancia vs locales

```java
public class Servicio {
    private String nombre = "Servicio A"; // Variable de instancia

    public Runnable crearTarea() {
        String local = "tarea local"; // Variable local - must be effectively final

        return () -> {
            // Puede acceder a variable de instancia (a través de 'this')
            System.out.println(this.nombre); // OK - accede via 'this'

            // Puede acceder a variable local effectively final
            System.out.println(local);        // OK - effectively final

            // Puede modificar variable de instancia (a través de 'this')
            this.nombre = "Modificado";       // OK - modifica el campo, no 'this'
        };
    }
}
```

## Lambdas vs Clases Anónimas

### Tabla comparativa

| Aspecto | Lambda | Clase Anónima |
|---------|--------|---------------|
| **Sintaxis** | Concisa | Verbosa |
| **Tipo** | Interface funcional (1 método abstracto) | Cualquier interface/clase |
| **`this`** | Se refiere a la clase contenedora | Se refiere a la instancia anónima |
| **Campos propios** | No puede tener | Sí puede tener |
| **Variables capturadas** | Effectively final | Effectively final |
| **Estado propio** | No tiene | Puede tener |
| **Serialización** | Posible (con cast a Serializable) | Sí |
| **Bytecode** | `invokedynamic` (eficiente) | Nueva clase interna ($1, $2...) |
| **Múltiples métodos** | No | Sí |

### Ejemplo comparativo

```java
// CLASE ANÓNIMA: verbosa pero puede tener estado y múltiples métodos
ActionListener listener = new ActionListener() {
    private int clickCount = 0; // Estado propio

    @Override
    public void actionPerformed(ActionEvent e) {
        clickCount++;
        System.out.println("Click #" + clickCount);
    }
};

// LAMBDA: concisa pero sin estado propio
ActionListener lambdaListener = e -> System.out.println("Click: " + e.getSource());
```

### La diferencia de `this`

```java
public class MiClase {
    private String nombre = "MiClase";

    public void demo() {
        // En clase anónima: 'this' es la instancia anónima
        Runnable anonimo = new Runnable() {
            @Override
            public void run() {
                // System.out.println(this.nombre); // ERROR: Runnable no tiene 'nombre'
                System.out.println(this.getClass().getName()); // MiClase$1
            }
        };

        // En lambda: 'this' es la instancia de MiClase
        Runnable lambda = () -> {
            System.out.println(this.nombre);          // "MiClase" - funciona
            System.out.println(this.getClass().getName()); // MiClase
        };
    }
}
```

## Inferencia de Tipos en Lambdas

El compilador infiere los tipos de los parámetros de la lambda a partir del **contexto** (la interface funcional esperada).

```java
// El compilador sabe que Comparator<String>.compare recibe (String, String)
Comparator<String> comp = (a, b) -> a.compareTo(b);
// a y b se infieren como String

// El compilador sabe que Predicate<Integer>.test recibe Integer
Predicate<Integer> esPar = n -> n % 2 == 0;
// n se infiere como Integer

// En contexto de método: el tipo esperado determina la inferencia
List<String> nombres = List.of("Ana", "Bruno", "Carlos");
nombres.sort((a, b) -> a.length() - b.length());
// sort espera Comparator<String>, así que a y b son String

// Con var en parámetros (Java 11+): permite anotaciones
BiFunction<String, String, String> concat =
    (@NonNull var a, @NonNull var b) -> a + b;
```

## Ejemplo Empresarial: Procesador de Reglas de Negocio

```java
/**
 * Sistema de reglas de negocio usando lambdas.
 * Demuestra cómo las lambdas simplifican patrones como Strategy.
 */
public class MotorReglas {

    record Pedido(Long id, BigDecimal total, String pais,
                  TipoPago tipoPago, boolean clienteVIP) {}

    enum TipoPago { TARJETA, TRANSFERENCIA, CRIPTOMONEDA }

    // Regla = lambda que recibe Pedido y retorna Optional<String> (error message)
    // Interface funcional: Function<Pedido, Optional<String>>

    // Definir reglas como lambdas
    private final List<Function<Pedido, Optional<String>>> reglas = List.of(

        // Regla 1: monto máximo
        pedido -> pedido.total().compareTo(new BigDecimal("100000")) > 0
            ? Optional.of("El monto excede el máximo permitido ($100,000)")
            : Optional.empty(),

        // Regla 2: restricciones por país
        pedido -> Set.of("XX", "YY").contains(pedido.pais())
            ? Optional.of("País " + pedido.pais() + " no está permitido para pedidos")
            : Optional.empty(),

        // Regla 3: cripto solo para VIP
        pedido -> pedido.tipoPago() == TipoPago.CRIPTOMONEDA && !pedido.clienteVIP()
            ? Optional.of("Pago con criptomoneda solo disponible para clientes VIP")
            : Optional.empty(),

        // Regla 4: mínimo para transferencia
        pedido -> pedido.tipoPago() == TipoPago.TRANSFERENCIA
                  && pedido.total().compareTo(new BigDecimal("50")) < 0
            ? Optional.of("Monto mínimo para transferencia: $50")
            : Optional.empty()
    );

    /**
     * Valida un pedido contra todas las reglas.
     * @return lista de errores (vacía si el pedido es válido)
     */
    public List<String> validar(Pedido pedido) {
        return reglas.stream()
            .map(regla -> regla.apply(pedido))
            .filter(Optional::isPresent)
            .map(Optional::get)
            .toList();
    }

    /**
     * Verifica si un pedido es válido.
     */
    public boolean esValido(Pedido pedido) {
        return reglas.stream()
            .map(regla -> regla.apply(pedido))
            .noneMatch(Optional::isPresent);
    }
}

// Uso
MotorReglas motor = new MotorReglas();
Pedido pedido = new Pedido(1L, new BigDecimal("200000"), "US", TipoPago.TARJETA, false);
List<String> errores = motor.validar(pedido);
errores.forEach(System.out::println);
// "El monto excede el máximo permitido ($100,000)"
```

## Lambdas y Excepciones

Las interfaces funcionales estándar **no declaran excepciones checked**. Si tu lambda necesita lanzar una excepción checked, tienes varias opciones:

```java
// PROBLEMA: Function.apply() no declara excepciones checked
// Function<String, Integer> parse = s -> Integer.parseInt(s); // OK (unchecked)
// Function<Path, String> read = p -> Files.readString(p); // ERROR: IOException es checked

// SOLUCIÓN 1: Envolver en RuntimeException
Function<Path, String> leer = path -> {
    try {
        return Files.readString(path);
    } catch (IOException e) {
        throw new UncheckedIOException(e);
    }
};

// SOLUCIÓN 2: Crear tu propia interfaz funcional que declare la excepción
@FunctionalInterface
public interface CheckedFunction<T, R> {
    R apply(T t) throws Exception;
}

// SOLUCIÓN 3: Método utilitario wrapper
public static <T, R> Function<T, R> unchecked(CheckedFunction<T, R> f) {
    return t -> {
        try {
            return f.apply(t);
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    };
}

// Uso del wrapper
List<String> contenidos = archivos.stream()
    .map(unchecked(Files::readString))  // Ahora funciona con Stream
    .toList();
```

## Ventajas de las Lambdas

1. **Concisión**: reducen significativamente el boilerplate
2. **Legibilidad**: expresan la intención más claramente que las clases anónimas
3. **Composición**: se pueden combinar con andThen, compose, etc.
4. **Integración**: son la base de Streams, Optional y APIs modernas
5. **Eficiencia**: `invokedynamic` es más eficiente que clases anónimas

## Desventajas y Limitaciones

1. **Debugging**: los stack traces son menos claros
2. **Complejidad**: lambdas anidadas o muy largas son difíciles de leer
3. **Sin estado**: no pueden tener campos propios (a diferencia de clases anónimas)
4. **Solo interfaces funcionales**: necesitan exactamente un método abstracto
5. **Excepciones checked**: las interfaces estándar no las soportan

## Cuándo Usar Lambdas

### Usar cuando:
- La implementación es **corta** (idealmente una línea)
- Se pasa **comportamiento** como argumento (callbacks, estrategias)
- Se trabaja con **Streams, Optional, CompletableFuture**
- Se implementa una **interface funcional** con lógica simple

### No usar cuando:
- La lógica es **compleja** (más de 3 líneas): extraer a un método
- Necesitas **estado propio** o **múltiples métodos**: usar clase
- La **lectura se dificulta** por lambdas anidadas
- Necesitas **reutilizar** la implementación en varios lugares: usar method reference o clase

## Errores Comunes

### 1. Lambdas demasiado largas
```java
// MAL: lambda de 10+ líneas
lista.stream().map(item -> {
    String normalized = item.trim().toLowerCase();
    String[] parts = normalized.split(",");
    if (parts.length < 3) return null;
    String name = parts[0];
    int age = Integer.parseInt(parts[1]);
    // ... más lógica
    return new Persona(name, age);
}).toList();

// BIEN: extraer a método con nombre descriptivo
lista.stream()
    .map(this::parsearPersona)
    .toList();

private Persona parsearPersona(String linea) {
    // Toda la lógica aquí, testeable independientemente
}
```

### 2. Mutar variables locales
```java
// MAL: intentar mutar variable local
int total = 0;
// lista.forEach(x -> total += x); // ERROR: total no es effectively final

// BIEN: usar reduce o sum
int total = lista.stream().mapToInt(Integer::intValue).sum();
```

### 3. Confundir el scope de this
```java
// En lambdas, 'this' se refiere a la clase contenedora, NO a la lambda
public class MiServicio {
    public void metodo() {
        Runnable r = () -> {
            System.out.println(this); // Se refiere a MiServicio, no al Runnable
        };
    }
}
```

## Buenas Prácticas

- Mantén las **lambdas cortas** (1-2 líneas idealmente)
- **Extrae lambdas complejas** a métodos privados con nombres descriptivos
- Prefiere **method references** cuando la lambda solo delega: `s -> s.length()` a `String::length`
- **No captures variables mutables**; usa AtomicInteger o similar si necesitas mutación
- Usa **var** en parámetros de lambda (Java 11+) cuando necesites anotaciones
- **Documenta** el tipo de interface funcional esperada en APIs públicas

## Checklist

- [ ] Conozco todas las variantes sintácticas de lambdas
- [ ] Entiendo qué es effectively final y por qué existe la restricción
- [ ] Sé la diferencia entre lambda y clase anónima (this, estado, bytecode)
- [ ] Puedo manejar excepciones checked en lambdas
- [ ] Sé cuándo extraer una lambda a un método
- [ ] Entiendo la inferencia de tipos en lambdas

## FAQ

**P: ¿Las lambdas crean objetos nuevos cada vez?**
R: No necesariamente. La JVM puede cachear y reutilizar instancias de lambdas que no capturan variables (lambdas "stateless"). Las que capturan variables sí crean un objeto cada vez.

**P: ¿Puedo usar lambdas con interfaces que tienen más de un método abstracto?**
R: No. Las lambdas solo funcionan con **interfaces funcionales** (exactamente un método abstracto). Los métodos default y static no cuentan.

**P: ¿Las lambdas son más rápidas que las clases anónimas?**
R: En general sí, porque usan `invokedynamic` y no generan un archivo .class adicional. La JVM puede optimizarlas mejor.

**P: ¿Se puede serializar una lambda?**
R: Sí, pero no es recomendado como práctica general. Necesitas un cast a la intersección: `(Runnable & Serializable) () -> {...}`.

## Errores en Entrevistas

1. **"Las lambdas son azúcar sintáctico de clases anónimas"** - Falso a nivel de implementación. Usan `invokedynamic`, no clases internas.
2. **"Las lambdas pueden capturar cualquier variable"** - Falso. Solo variables final o effectively final.
3. **"'this' en una lambda se refiere a la lambda misma"** - Falso. Se refiere a la clase contenedora.
4. **"Las lambdas solo funcionan con interfaces"** - Correcto, pero debe ser una interface funcional (un solo método abstracto).

## Links Oficiales

- [Lambda Expressions - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)
- [JLS 15.27 - Lambda Expressions](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.27)
- [JSR 335 - Lambda Expressions for Java](https://jcp.org/en/jsr/detail?id=335)

## Ejercicios

1. **Básico**: Reescribe los siguientes fragmentos usando lambdas: a) un `Comparator<String>` por longitud descendente, b) un `Runnable` que imprima la fecha actual, c) un filtro para números pares.
2. **Intermedio**: Crea un sistema de callbacks donde un `EventEmitter` permita registrar lambdas para diferentes tipos de eventos (`on("click", evento -> ...)`) y dispararlas (`emit("click", evento)`).
3. **Avanzado**: Implementa un wrapper `unchecked()` que convierta cualquier lambda con excepciones checked en una lambda sin excepciones checked, y úsalo con Streams para leer el contenido de múltiples archivos.

---

> **Siguiente**: [02 - Interfaces Funcionales](./02-interfaces-funcionales.md)
