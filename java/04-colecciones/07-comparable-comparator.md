# 07 - Comparable y Comparator: Ordenamiento en Java

## Tabla de contenidos

1. [Introduccion](#introduccion)
2. [Interfaz Comparable](#interfaz-comparable)
3. [Interfaz Comparator](#interfaz-comparator)
4. [Comparable vs Comparator](#comparable-vs-comparator)
5. [Comparator.comparing() y metodos de fabrica](#comparator-comparing)
6. [Encadenamiento de comparadores](#encadenamiento-de-comparadores)
7. [Manejo de nulls](#manejo-de-nulls)
8. [Ordenamiento natural y clases del JDK](#ordenamiento-natural)
9. [Buenas practicas](#buenas-practicas)
10. [Errores comunes](#errores-comunes)
11. [Ejemplos empresariales](#ejemplos-empresariales)
12. [Checklist final](#checklist-final)
13. [Ejercicios propuestos](#ejercicios-propuestos)
14. [Preguntas frecuentes](#preguntas-frecuentes)
15. [Preguntas de entrevista](#preguntas-de-entrevista)
16. [Enlaces oficiales](#enlaces-oficiales)

---

## Introduccion

Ordenar datos es una de las operaciones mas frecuentes en cualquier aplicacion. Java ofrece dos mecanismos para definir el orden de los objetos:

- **`Comparable<T>`**: define el **orden natural** de un objeto (intrinseco a la clase)
- **`Comparator<T>`**: define un **orden externo** y reutilizable (no modifica la clase)

```mermaid
graph TD
    subgraph "Comparable (java.lang)"
        C["Interfaz Comparable&lt;T&gt;"]
        CM["int compareTo(T other)"]
        C --> CM
        CN["Orden NATURAL<br/>(definido dentro de la clase)"]
    end

    subgraph "Comparator (java.util)"
        CP["Interfaz Comparator&lt;T&gt;"]
        CMP["int compare(T o1, T o2)"]
        CP --> CMP
        CPN["Orden EXTERNO<br/>(definido fuera de la clase)"]
    end

    style C fill:#c8e6c9
    style CP fill:#b3e5fc
```

---

## Interfaz Comparable

### Que es

`Comparable<T>` es una interfaz de `java.lang` que define el **orden natural** de los objetos de una clase. La clase que la implementa se compromete a definir como se comparan sus instancias.

### El metodo compareTo

```java
public interface Comparable<T> {
    /**
     * Compara este objeto con el especificado.
     *
     * @return valor negativo si this < other
     *         cero si this == other
     *         valor positivo si this > other
     */
    int compareTo(T other);
}
```

### Reglas del contrato de compareTo

| Regla | Descripcion |
|-------|-------------|
| Antisimetria | `sgn(x.compareTo(y)) == -sgn(y.compareTo(x))` |
| Transitividad | Si `x.compareTo(y) > 0` y `y.compareTo(z) > 0`, entonces `x.compareTo(z) > 0` |
| Consistencia | Si `x.compareTo(y) == 0`, entonces `sgn(x.compareTo(z)) == sgn(y.compareTo(z))` |
| Consistencia con equals | Recomendado: `x.compareTo(y) == 0` debe ser consistente con `x.equals(y)` |
| NullPointerException | `x.compareTo(null)` debe lanzar `NullPointerException` |

### Ejemplo basico

```java
/**
 * Implementacion de Comparable con orden natural.
 */
public class Producto implements Comparable<Producto> {

    private final String nombre;
    private final double precio;

    public Producto(String nombre, double precio) {
        this.nombre = nombre;
        this.precio = precio;
    }

    /**
     * Orden natural: por precio ascendente.
     * Si los precios son iguales, por nombre alfabetico.
     */
    @Override
    public int compareTo(Producto otro) {
        // Comparar por precio
        int comparacionPrecio = Double.compare(this.precio, otro.precio);
        if (comparacionPrecio != 0) {
            return comparacionPrecio;
        }
        // Desempate: por nombre
        return this.nombre.compareTo(otro.nombre);
    }

    // equals y hashCode deben ser consistentes con compareTo
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Producto p)) return false;
        return Double.compare(p.precio, precio) == 0
            && Objects.equals(nombre, p.nombre);
    }

    @Override
    public int hashCode() {
        return Objects.hash(nombre, precio);
    }

    @Override
    public String toString() {
        return "%s ($%.2f)".formatted(nombre, precio);
    }

    // Getters
    public String getNombre() { return nombre; }
    public double getPrecio() { return precio; }

    public static void main(String[] args) {
        List<Producto> productos = new ArrayList<>(List.of(
            new Producto("Monitor", 349.99),
            new Producto("Laptop", 899.99),
            new Producto("Teclado", 79.99),
            new Producto("Raton", 29.99),
            new Producto("Webcam", 79.99)
        ));

        // Ordenar usando el orden natural (compareTo)
        Collections.sort(productos);
        // o: productos.sort(null); // null = orden natural
        // o: productos.sort(Comparator.naturalOrder());

        System.out.println("Orden natural (por precio):");
        productos.forEach(p -> System.out.println("  " + p));
        // Raton ($29.99)
        // Teclado ($79.99)
        // Webcam ($79.99)
        // Monitor ($349.99)
        // Laptop ($899.99)

        // Uso en TreeSet (usa compareTo automaticamente)
        TreeSet<Producto> setOrdenado = new TreeSet<>(productos);
        System.out.println("\nEn TreeSet:");
        setOrdenado.forEach(p -> System.out.println("  " + p));
    }
}
```

### Comparable con record

```java
/**
 * Records pueden implementar Comparable.
 * Records generan automaticamente equals, hashCode y toString.
 */
public record Empleado(String nombre, String departamento, double salario)
        implements Comparable<Empleado> {

    /**
     * Orden natural: por salario descendente, desempate por nombre.
     */
    @Override
    public int compareTo(Empleado otro) {
        int cmpSalario = Double.compare(otro.salario, this.salario); // Descendente
        if (cmpSalario != 0) return cmpSalario;
        return this.nombre.compareTo(otro.nombre); // Ascendente
    }

    public static void main(String[] args) {
        List<Empleado> empleados = List.of(
            new Empleado("Ana", "IT", 55000),
            new Empleado("Carlos", "RRHH", 48000),
            new Empleado("Diana", "IT", 62000),
            new Empleado("Beatriz", "Finanzas", 55000)
        );

        // sorted() usa compareTo
        empleados.stream()
            .sorted()
            .forEach(e -> System.out.println("  %s - $%.0f".formatted(e.nombre(), e.salario())));
        // Diana - $62000
        // Ana - $55000
        // Beatriz - $55000
        // Carlos - $48000
    }
}
```

### Errores comunes al implementar compareTo

```java
// ERROR 1: Usar resta para comparar enteros (puede causar overflow)
@Override
public int compareTo(Producto otro) {
    return (int)(this.precio - otro.precio); // INCORRECTO: pierde precision, overflow posible
}

// CORRECTO: Usar metodos de comparacion
@Override
public int compareTo(Producto otro) {
    return Double.compare(this.precio, otro.precio); // Siempre correcto
}

// ERROR 2: No manejar el desempate (elementos "iguales" se pierden en TreeSet)
@Override
public int compareTo(Producto otro) {
    return Double.compare(this.precio, otro.precio); // Dos productos con mismo precio son "iguales"
    // En TreeSet, uno de los dos se pierde!
}

// CORRECTO: Siempre incluir desempate
@Override
public int compareTo(Producto otro) {
    int cmp = Double.compare(this.precio, otro.precio);
    if (cmp != 0) return cmp;
    return this.nombre.compareTo(otro.nombre); // Desempate
}
```

---

## Interfaz Comparator

### Que es

`Comparator<T>` es una interfaz funcional de `java.util` que define un orden **externo** para objetos. Permite ordenar sin modificar la clase y crear multiples criterios de ordenamiento.

### El metodo compare

```java
@FunctionalInterface
public interface Comparator<T> {
    /**
     * Compara dos objetos.
     *
     * @return valor negativo si o1 < o2
     *         cero si o1 == o2
     *         valor positivo si o1 > o2
     */
    int compare(T o1, T o2);
}
```

### Formas de crear un Comparator

```java
/**
 * Diferentes formas de crear Comparators.
 */
public class CrearComparators {

    record Persona(String nombre, int edad, String ciudad) {}

    public static void main(String[] args) {
        List<Persona> personas = List.of(
            new Persona("Diana", 30, "Madrid"),
            new Persona("Ana", 25, "Barcelona"),
            new Persona("Carlos", 35, "Madrid"),
            new Persona("Beatriz", 25, "Valencia")
        );

        // 1. Clase anonima (pre-Java 8)
        Comparator<Persona> porEdadClasico = new Comparator<>() {
            @Override
            public int compare(Persona p1, Persona p2) {
                return Integer.compare(p1.edad(), p2.edad());
            }
        };

        // 2. Lambda expression (Java 8+)
        Comparator<Persona> porEdadLambda = (p1, p2) -> Integer.compare(p1.edad(), p2.edad());

        // 3. Method reference con Comparator.comparing() (Java 8+, PREFERIDO)
        Comparator<Persona> porEdad = Comparator.comparingInt(Persona::edad);
        Comparator<Persona> porNombre = Comparator.comparing(Persona::nombre);
        Comparator<Persona> porCiudad = Comparator.comparing(Persona::ciudad);

        // 4. Orden inverso
        Comparator<Persona> porEdadDesc = Comparator.comparingInt(Persona::edad).reversed();

        // 5. Orden natural y reverso
        Comparator<String> natural = Comparator.naturalOrder();
        Comparator<String> reverso = Comparator.reverseOrder();

        // Usar los comparadores
        List<Persona> ordenadas = new ArrayList<>(personas);

        ordenadas.sort(porEdad);
        System.out.println("Por edad:");
        ordenadas.forEach(p -> System.out.println("  %s (%d)".formatted(p.nombre(), p.edad())));

        ordenadas.sort(porNombre);
        System.out.println("\nPor nombre:");
        ordenadas.forEach(p -> System.out.println("  " + p.nombre()));

        ordenadas.sort(porEdadDesc);
        System.out.println("\nPor edad (descendente):");
        ordenadas.forEach(p -> System.out.println("  %s (%d)".formatted(p.nombre(), p.edad())));
    }
}
```

---

## Comparable vs Comparator

```mermaid
graph LR
    subgraph "Comparable"
        C1["Definido en la CLASE"]
        C2["Un solo orden natural"]
        C3["compareTo(T other)"]
        C4["java.lang"]
        C5["Modifica la clase"]
    end

    subgraph "Comparator"
        CP1["Definido FUERA de la clase"]
        CP2["Multiples ordenes posibles"]
        CP3["compare(T o1, T o2)"]
        CP4["java.util"]
        CP5["No modifica la clase"]
    end

    style C1 fill:#c8e6c9
    style CP1 fill:#b3e5fc
```

### Tabla comparativa

| Aspecto | Comparable | Comparator |
|---------|:----------:|:----------:|
| Paquete | `java.lang` | `java.util` |
| Metodo | `compareTo(T)` | `compare(T, T)` |
| Numero de ordenes | 1 (natural) | Multiples |
| Modifica la clase | Si | No |
| Interfaz funcional | No | Si (lambda) |
| Uso en sort | `list.sort(null)` o sin argumento | `list.sort(comparator)` |
| Uso en TreeSet/TreeMap | Automatico | Pasado al constructor |
| String, Integer, etc. | Ya implementan Comparable | Se pueden crear Comparators adicionales |
| Metodos de fabrica | N/A | `comparing()`, `comparingInt()`, etc. |
| Encadenamiento | Manual (if/else) | `thenComparing()` |
| Null-safe | No (debe lanzar NPE) | `nullsFirst()`, `nullsLast()` |

### Cuando usar cada uno

```mermaid
flowchart TD
    Start["Necesito ordenar objetos"] --> Control{"Tengo control<br/>sobre la clase?"}

    Control -->|Si| UnOrden{"Solo necesito<br/>UN criterio de orden?"}
    UnOrden -->|Si| Comparable_R["Implementar Comparable<br/>(orden natural)"]
    UnOrden -->|No| Ambos["Comparable para el natural +<br/>Comparators para los demas"]

    Control -->|No| Comparator_R["Crear Comparator<br/>(orden externo)"]

    Start --> Multiple{"Necesito multiples<br/>ordenes?"}
    Multiple -->|Si| Comparator_R2["Crear multiples Comparators"]

    Start --> Lambda{"Orden de una sola vez?"}
    Lambda -->|Si| LambdaR["Lambda inline"]

    style Comparable_R fill:#c8e6c9
    style Comparator_R fill:#b3e5fc
    style Comparator_R2 fill:#b3e5fc
    style Ambos fill:#fff9c4
    style LambdaR fill:#e1bee7
```

| Situacion | Usar |
|-----------|------|
| Orden principal/natural del objeto | `Comparable` |
| Multiples criterios de ordenamiento | `Comparator` |
| No se puede modificar la clase | `Comparator` |
| Ordenamiento de una sola vez | Lambda con `Comparator` |
| Clases del JDK (String, Integer...) | Ya son `Comparable` |
| Ordenamiento complejo y reutilizable | `Comparator` con `comparing()` |

---

## Comparator.comparing()

### Metodos de fabrica estaticos

Java 8+ introdujo metodos de fabrica en `Comparator` que simplifican enormemente la creacion de comparadores.

| Metodo | Descripcion | Ejemplo |
|--------|-------------|---------|
| `comparing(keyExtractor)` | Compara por una clave Object | `comparing(Persona::nombre)` |
| `comparing(keyExtractor, keyComparator)` | Con comparador para la clave | `comparing(Persona::nombre, String.CASE_INSENSITIVE_ORDER)` |
| `comparingInt(keyExtractor)` | Compara por int (sin autoboxing) | `comparingInt(Persona::edad)` |
| `comparingLong(keyExtractor)` | Compara por long | `comparingLong(Persona::id)` |
| `comparingDouble(keyExtractor)` | Compara por double | `comparingDouble(Persona::salario)` |
| `naturalOrder()` | Orden natural (Comparable) | `Comparator.naturalOrder()` |
| `reverseOrder()` | Orden natural inverso | `Comparator.reverseOrder()` |
| `nullsFirst(comparator)` | Nulls al inicio | `nullsFirst(naturalOrder())` |
| `nullsLast(comparator)` | Nulls al final | `nullsLast(naturalOrder())` |

### Ejemplos

```java
/**
 * Metodos de fabrica de Comparator.
 */
public class ComparatorFactoryDemo {

    record Empleado(String nombre, String departamento, double salario, Integer antiguedad) {}

    public static void main(String[] args) {
        List<Empleado> empleados = new ArrayList<>(List.of(
            new Empleado("Ana Garcia", "IT", 55000, 5),
            new Empleado("carlos lopez", "RRHH", 48000, 8),
            new Empleado("Diana Torres", "IT", 62000, 3),
            new Empleado("Beatriz Ruiz", "Finanzas", 55000, null)
        ));

        // comparing con Function
        empleados.sort(Comparator.comparing(Empleado::nombre));
        System.out.println("Por nombre (case-sensitive):");
        empleados.forEach(e -> System.out.println("  " + e.nombre()));
        // Ana Garcia, Beatriz Ruiz, Diana Torres, carlos lopez (c minuscula va despues)

        // comparing con comparador de clave personalizado
        empleados.sort(Comparator.comparing(Empleado::nombre, String.CASE_INSENSITIVE_ORDER));
        System.out.println("\nPor nombre (case-insensitive):");
        empleados.forEach(e -> System.out.println("  " + e.nombre()));
        // Ana Garcia, Beatriz Ruiz, carlos lopez, Diana Torres

        // comparingDouble (evita autoboxing)
        empleados.sort(Comparator.comparingDouble(Empleado::salario));
        System.out.println("\nPor salario:");
        empleados.forEach(e -> System.out.println("  %s: $%.0f".formatted(e.nombre(), e.salario())));

        // reversed
        empleados.sort(Comparator.comparingDouble(Empleado::salario).reversed());
        System.out.println("\nPor salario (descendente):");
        empleados.forEach(e -> System.out.println("  %s: $%.0f".formatted(e.nombre(), e.salario())));
    }
}
```

---

## Encadenamiento de comparadores

### thenComparing

El metodo `thenComparing()` permite encadenar multiples criterios de ordenamiento. Se aplica el segundo criterio solo cuando el primero produce un empate.

```java
/**
 * Encadenamiento de comparadores con thenComparing().
 */
public class EncadenamientoDemo {

    record Empleado(String nombre, String departamento, double salario, int antiguedad) {}

    public static void main(String[] args) {
        List<Empleado> empleados = new ArrayList<>(List.of(
            new Empleado("Ana", "IT", 55000, 5),
            new Empleado("Carlos", "IT", 48000, 8),
            new Empleado("Diana", "RRHH", 62000, 3),
            new Empleado("Beatriz", "IT", 55000, 2),
            new Empleado("Elena", "RRHH", 55000, 6),
            new Empleado("Fernando", "Finanzas", 48000, 4)
        ));

        // Criterio 1: departamento (ascendente)
        // Criterio 2: salario (descendente)
        // Criterio 3: nombre (ascendente)
        Comparator<Empleado> ordenComplejo = Comparator
            .comparing(Empleado::departamento)
            .thenComparing(Comparator.comparingDouble(Empleado::salario).reversed())
            .thenComparing(Empleado::nombre);

        empleados.sort(ordenComplejo);

        System.out.println("Departamento | Salario | Nombre");
        System.out.println("-".repeat(45));
        empleados.forEach(e ->
            System.out.println("  %-10s | $%,.0f | %s".formatted(
                e.departamento(), e.salario(), e.nombre()))
        );
        // Finanzas  | $48,000 | Fernando
        // IT        | $55,000 | Ana
        // IT        | $55,000 | Beatriz
        // IT        | $48,000 | Carlos
        // RRHH      | $62,000 | Diana
        // RRHH      | $55,000 | Elena

        // Variantes de thenComparing
        Comparator<Empleado> otro = Comparator
            .comparing(Empleado::departamento)
            .thenComparingDouble(Empleado::salario)     // Primitivo double
            .thenComparingInt(Empleado::antiguedad)      // Primitivo int
            .thenComparing(Empleado::nombre,             // Con comparador de clave
                String.CASE_INSENSITIVE_ORDER);

        // Guardar comparadores como constantes reutilizables
        Comparator<Empleado> POR_DEPARTAMENTO_Y_SALARIO = Comparator
            .comparing(Empleado::departamento)
            .thenComparingDouble(Empleado::salario)
            .reversed(); // Invertir TODO el comparador

        empleados.sort(POR_DEPARTAMENTO_Y_SALARIO);
    }
}
```

### Diagrama de encadenamiento

```mermaid
flowchart TD
    A["Comparar por departamento"] --> B{"Empate?"}
    B -->|No| R1["Retornar resultado"]
    B -->|Si| C["Comparar por salario (desc)"]
    C --> D{"Empate?"}
    D -->|No| R2["Retornar resultado"]
    D -->|Si| E["Comparar por nombre"]
    E --> R3["Retornar resultado"]

    style A fill:#c8e6c9
    style C fill:#b3e5fc
    style E fill:#fff9c4
```

---

## Manejo de nulls

### Comparator.nullsFirst() y nullsLast()

```java
/**
 * Manejo de null en comparadores.
 */
public class NullsDemo {

    record Empleado(String nombre, Integer puntuacion) {}

    public static void main(String[] args) {
        List<Empleado> empleados = new ArrayList<>(List.of(
            new Empleado("Ana", 85),
            new Empleado("Carlos", null),   // Sin puntuacion
            new Empleado("Diana", 92),
            new Empleado("Beatriz", null),  // Sin puntuacion
            new Empleado("Elena", 78)
        ));

        // Sin manejo de nulls: NullPointerException!
        // empleados.sort(Comparator.comparing(Empleado::puntuacion)); // NPE

        // nullsLast: los null van al final
        empleados.sort(Comparator.comparing(
            Empleado::puntuacion,
            Comparator.nullsLast(Comparator.naturalOrder())
        ));

        System.out.println("nullsLast:");
        empleados.forEach(e ->
            System.out.println("  %s: %s".formatted(e.nombre(),
                e.puntuacion() != null ? e.puntuacion().toString() : "N/A"))
        );
        // Elena: 78, Ana: 85, Diana: 92, Beatriz: N/A, Carlos: N/A

        // nullsFirst: los null van al inicio
        empleados.sort(Comparator.comparing(
            Empleado::puntuacion,
            Comparator.nullsFirst(Comparator.naturalOrder())
        ));

        System.out.println("\nnullsFirst:");
        empleados.forEach(e ->
            System.out.println("  %s: %s".formatted(e.nombre(),
                e.puntuacion() != null ? e.puntuacion().toString() : "N/A"))
        );
        // Beatriz: N/A, Carlos: N/A, Elena: 78, Ana: 85, Diana: 92

        // nullsLast con orden descendente
        empleados.sort(Comparator.comparing(
            Empleado::puntuacion,
            Comparator.nullsLast(Comparator.reverseOrder())
        ));

        System.out.println("\nnullsLast + descendente:");
        empleados.forEach(e ->
            System.out.println("  %s: %s".formatted(e.nombre(),
                e.puntuacion() != null ? e.puntuacion().toString() : "N/A"))
        );
        // Diana: 92, Ana: 85, Elena: 78, Beatriz: N/A, Carlos: N/A

        // Encadenar con nullsFirst/nullsLast
        List<String> nombres = new ArrayList<>(
            Arrays.asList("Diana", null, "Ana", "Carlos", null, "Beatriz")
        );
        nombres.sort(Comparator.nullsFirst(Comparator.naturalOrder()));
        System.out.println("\nNombres con null: " + nombres);
        // [null, null, Ana, Beatriz, Carlos, Diana]
    }
}
```

---

## Ordenamiento natural

### Clases del JDK que implementan Comparable

| Clase | Orden natural |
|-------|---------------|
| `String` | Lexicografico (Unicode) |
| `Integer`, `Long`, `Double`... | Numerico ascendente |
| `BigDecimal`, `BigInteger` | Numerico ascendente |
| `Character` | Valor Unicode |
| `Boolean` | `false` < `true` |
| `LocalDate`, `LocalDateTime` | Cronologico |
| `Instant` | Cronologico |
| `Duration` | Por duracion |
| `Enum` | Por ordinal de declaracion |
| `Path` | Lexicografico de componentes |
| `UUID` | Por valor |

### Ejemplos con clases del JDK

```java
/**
 * Ordenamiento natural con clases estandar.
 */
public class OrdenamientoNaturalDemo {

    public static void main(String[] args) {
        // String: lexicografico
        List<String> palabras = new ArrayList<>(List.of("banana", "Cereza", "arbol", "Durazno"));
        Collections.sort(palabras);
        System.out.println("String natural: " + palabras);
        // [Cereza, Durazno, arbol, banana] (mayusculas antes que minusculas)

        // String case-insensitive
        palabras.sort(String.CASE_INSENSITIVE_ORDER);
        System.out.println("Case-insensitive: " + palabras);
        // [arbol, banana, Cereza, Durazno]

        // Integer
        List<Integer> numeros = new ArrayList<>(List.of(5, 2, 8, 1, 9));
        Collections.sort(numeros);
        System.out.println("Integer: " + numeros); // [1, 2, 5, 8, 9]

        // LocalDate
        List<LocalDate> fechas = new ArrayList<>(List.of(
            LocalDate.of(2024, 3, 15),
            LocalDate.of(2024, 1, 1),
            LocalDate.of(2024, 12, 31)
        ));
        Collections.sort(fechas);
        System.out.println("Fechas: " + fechas);
        // [2024-01-01, 2024-03-15, 2024-12-31]

        // Enum (por ordinal)
        enum Prioridad { BAJA, MEDIA, ALTA, CRITICA }
        List<Prioridad> prioridades = new ArrayList<>(
            List.of(Prioridad.ALTA, Prioridad.BAJA, Prioridad.CRITICA, Prioridad.MEDIA)
        );
        Collections.sort(prioridades);
        System.out.println("Enum: " + prioridades); // [BAJA, MEDIA, ALTA, CRITICA]

        // Boolean
        List<Boolean> booleanos = new ArrayList<>(List.of(true, false, true, false, true));
        Collections.sort(booleanos);
        System.out.println("Boolean: " + booleanos); // [false, false, true, true, true]
    }
}
```

---

## Buenas practicas

### 1. Preferir Comparator.comparing() sobre implementacion manual

```java
// PREFERIDO: claro y legible
Comparator<Persona> porNombre = Comparator.comparing(Persona::nombre);
Comparator<Persona> porEdad = Comparator.comparingInt(Persona::edad);

// NO PREFERIDO: mas verboso y propenso a errores
Comparator<Persona> porNombreManual = (p1, p2) -> p1.nombre().compareTo(p2.nombre());
Comparator<Persona> porEdadManual = (p1, p2) -> Integer.compare(p1.edad(), p2.edad());
```

### 2. Usar comparingInt/Long/Double para primitivos

```java
// CORRECTO: evita autoboxing
Comparator<Persona> porEdad = Comparator.comparingInt(Persona::edad);

// SUBOPTIMO: causa autoboxing int -> Integer
Comparator<Persona> porEdad2 = Comparator.comparing(Persona::edad);
```

### 3. Usar Double.compare() e Integer.compare() en compareTo

```java
// CORRECTO
@Override
public int compareTo(Producto otro) {
    return Double.compare(this.precio, otro.precio);
}

// INCORRECTO: overflow posible, pierde precision con doubles
@Override
public int compareTo(Producto otro) {
    return (int)(this.precio - otro.precio); // NUNCA hacer esto
}
```

### 4. Hacer compareTo consistente con equals

```java
// Si compareTo retorna 0 para dos objetos, equals deberia retornar true
// Especialmente importante para TreeSet y TreeMap
// (usan compareTo para determinar igualdad)
```

### 5. Guardar comparadores como constantes

```java
public class EmpleadoComparators {

    public static final Comparator<Empleado> POR_NOMBRE =
        Comparator.comparing(Empleado::nombre);

    public static final Comparator<Empleado> POR_SALARIO_DESC =
        Comparator.comparingDouble(Empleado::salario).reversed();

    public static final Comparator<Empleado> POR_DEPARTAMENTO_Y_NOMBRE =
        Comparator.comparing(Empleado::departamento)
                  .thenComparing(Empleado::nombre);

    public static final Comparator<Empleado> POR_ANTIGUEDAD_DESC_NOMBRE_ASC =
        Comparator.comparingInt(Empleado::antiguedad).reversed()
                  .thenComparing(Empleado::nombre);
}

// Uso:
empleados.sort(EmpleadoComparators.POR_DEPARTAMENTO_Y_NOMBRE);
```

### 6. Incluir desempate en compareTo para TreeSet/TreeMap

```java
// PROBLEMATICO en TreeSet: dos empleados con mismo salario son "iguales"
// y TreeSet mantiene solo uno
@Override
public int compareTo(Empleado otro) {
    return Double.compare(this.salario, otro.salario);
}

// CORRECTO: siempre incluir desempate
@Override
public int compareTo(Empleado otro) {
    int cmp = Double.compare(this.salario, otro.salario);
    if (cmp != 0) return cmp;
    return this.nombre.compareTo(otro.nombre);
}
```

---

## Errores comunes

### 1. Usar resta para comparar (overflow e imprecision)

```java
// ERROR: overflow si a es MAX_VALUE y b es negativo
Comparator<Integer> malo = (a, b) -> a - b;

// CORRECTO
Comparator<Integer> bueno = Integer::compare;

// ERROR con doubles: imprecision de punto flotante
Comparator<Double> maloDouble = (a, b) -> (int)(a - b); // 0.5 se trunca a 0

// CORRECTO
Comparator<Double> buenoDouble = Double::compare;
```

### 2. Violar la transitividad

```java
// ERROR: comparador no transitivo
Comparator<Integer> noTransitivo = (a, b) -> {
    if (Math.abs(a - b) < 10) return 0; // "iguales" si estan cerca
    return Integer.compare(a, b);
};
// a=1 "equals" b=5, b=5 "equals" c=9, pero a=1 < c=9
// Viola transitividad: puede causar IllegalArgumentException en sort

// REGLA: si compare(a,b)==0 y compare(b,c)==0, entonces compare(a,c) DEBE ser 0
```

### 3. Olvidar manejar nulls en campos opcionales

```java
record Persona(String nombre, String apodo) {} // apodo puede ser null

// ERROR: NullPointerException si apodo es null
Comparator<Persona> porApodo = Comparator.comparing(Persona::apodo);

// CORRECTO
Comparator<Persona> porApodoSeguro = Comparator.comparing(
    Persona::apodo,
    Comparator.nullsLast(Comparator.naturalOrder())
);
```

### 4. Comparar objetos de diferente tipo

```java
// ERROR: ClassCastException en runtime
@SuppressWarnings("unchecked")
Comparable<Object> c = (Comparable<Object>) new Producto("test", 10);
c.compareTo("string"); // ClassCastException

// CORRECTO: Comparable<Producto> solo compara con Producto
```

### 5. No proporcionar Comparator a TreeSet con objetos no Comparable

```java
record Punto(int x, int y) {} // No implementa Comparable

// ERROR: ClassCastException al insertar
TreeSet<Punto> puntos = new TreeSet<>();
puntos.add(new Punto(1, 2)); // ClassCastException

// CORRECTO: proporcionar Comparator
TreeSet<Punto> puntos = new TreeSet<>(
    Comparator.comparingInt(Punto::x).thenComparingInt(Punto::y)
);
```

### 6. reversed() invierte todo el comparador encadenado

```java
// CUIDADO: reversed() invierte TODO lo anterior
Comparator<Empleado> comp = Comparator
    .comparing(Empleado::departamento)
    .thenComparingDouble(Empleado::salario)
    .reversed(); // Invierte AMBOS criterios!

// Para invertir solo el salario:
Comparator<Empleado> comp2 = Comparator
    .comparing(Empleado::departamento)
    .thenComparing(Comparator.comparingDouble(Empleado::salario).reversed());
```

---

## Ejemplos empresariales

### Sistema de ordenamiento configurable para reportes

```java
import java.util.*;
import java.util.function.Function;

/**
 * Ejemplo empresarial: Sistema de ordenamiento dinamico y configurable
 * para generacion de reportes.
 */
public class SistemaOrdenamientoReportes {

    public record Transaccion(
        String id,
        String cliente,
        String tipo,       // COMPRA, VENTA, DEVOLUCION
        double monto,
        String moneda,
        java.time.LocalDate fecha,
        String estado       // COMPLETADA, PENDIENTE, CANCELADA
    ) {}

    /**
     * Direccion del ordenamiento.
     */
    public enum Direccion { ASC, DESC }

    /**
     * Criterio de ordenamiento.
     */
    public record CriterioOrden(String campo, Direccion direccion) {}

    /**
     * Mapa de extractores de campo -> Comparator.
     */
    private static final Map<String, Comparator<Transaccion>> COMPARADORES = Map.of(
        "id", Comparator.comparing(Transaccion::id),
        "cliente", Comparator.comparing(Transaccion::cliente, String.CASE_INSENSITIVE_ORDER),
        "tipo", Comparator.comparing(Transaccion::tipo),
        "monto", Comparator.comparingDouble(Transaccion::monto),
        "moneda", Comparator.comparing(Transaccion::moneda),
        "fecha", Comparator.comparing(Transaccion::fecha),
        "estado", Comparator.comparing(Transaccion::estado)
    );

    /**
     * Construye un Comparator compuesto a partir de una lista de criterios.
     *
     * @param criterios lista de criterios de ordenamiento (se aplican en orden)
     * @return Comparator compuesto
     */
    public static Comparator<Transaccion> construirComparador(List<CriterioOrden> criterios) {
        if (criterios.isEmpty()) {
            return Comparator.comparing(Transaccion::fecha); // Por defecto
        }

        Comparator<Transaccion> resultado = null;

        for (CriterioOrden criterio : criterios) {
            Comparator<Transaccion> comp = COMPARADORES.get(criterio.campo().toLowerCase());
            if (comp == null) {
                throw new IllegalArgumentException("Campo desconocido: " + criterio.campo());
            }

            if (criterio.direccion() == Direccion.DESC) {
                comp = comp.reversed();
            }

            resultado = (resultado == null) ? comp : resultado.thenComparing(comp);
        }

        return resultado;
    }

    /**
     * Genera un reporte ordenado segun los criterios dados.
     */
    public static List<Transaccion> generarReporte(
            List<Transaccion> transacciones,
            List<CriterioOrden> criterios,
            int limite) {

        Comparator<Transaccion> comparador = construirComparador(criterios);

        return transacciones.stream()
            .sorted(comparador)
            .limit(limite > 0 ? limite : Long.MAX_VALUE)
            .toList();
    }

    public static void main(String[] args) {
        List<Transaccion> transacciones = List.of(
            new Transaccion("T001", "Empresa ABC", "COMPRA", 15000, "EUR",
                java.time.LocalDate.of(2024, 3, 15), "COMPLETADA"),
            new Transaccion("T002", "Empresa XYZ", "VENTA", 8500, "USD",
                java.time.LocalDate.of(2024, 3, 14), "PENDIENTE"),
            new Transaccion("T003", "Empresa ABC", "DEVOLUCION", 2000, "EUR",
                java.time.LocalDate.of(2024, 3, 15), "COMPLETADA"),
            new Transaccion("T004", "Empresa DEF", "COMPRA", 15000, "EUR",
                java.time.LocalDate.of(2024, 3, 16), "CANCELADA"),
            new Transaccion("T005", "Empresa ABC", "COMPRA", 5000, "USD",
                java.time.LocalDate.of(2024, 3, 13), "COMPLETADA"),
            new Transaccion("T006", "Empresa XYZ", "VENTA", 12000, "EUR",
                java.time.LocalDate.of(2024, 3, 16), "PENDIENTE")
        );

        // Reporte 1: Por cliente, luego por monto descendente
        System.out.println("=== Reporte: Cliente + Monto (desc) ===");
        var criterios1 = List.of(
            new CriterioOrden("cliente", Direccion.ASC),
            new CriterioOrden("monto", Direccion.DESC)
        );
        generarReporte(transacciones, criterios1, 0).forEach(t ->
            System.out.println("  %s | %s | %,.0f %s | %s".formatted(
                t.cliente(), t.tipo(), t.monto(), t.moneda(), t.estado()))
        );

        // Reporte 2: Top 3 por monto descendente
        System.out.println("\n=== Top 3 por monto ===");
        var criterios2 = List.of(new CriterioOrden("monto", Direccion.DESC));
        generarReporte(transacciones, criterios2, 3).forEach(t ->
            System.out.println("  %s: %,.0f %s".formatted(t.id(), t.monto(), t.moneda()))
        );

        // Reporte 3: Por fecha descendente, estado, tipo
        System.out.println("\n=== Por fecha (desc), estado, tipo ===");
        var criterios3 = List.of(
            new CriterioOrden("fecha", Direccion.DESC),
            new CriterioOrden("estado", Direccion.ASC),
            new CriterioOrden("tipo", Direccion.ASC)
        );
        generarReporte(transacciones, criterios3, 0).forEach(t ->
            System.out.println("  %s | %s | %s | %s".formatted(t.fecha(), t.estado(), t.tipo(), t.cliente()))
        );
    }
}
```

### Tabla de clasificacion (Leaderboard)

```java
import java.util.*;

/**
 * Ejemplo empresarial: Tabla de clasificacion con multiples criterios
 * de ordenamiento usando Comparable y Comparator.
 */
public class TablaClasificacion {

    /**
     * Jugador que implementa Comparable con orden natural.
     */
    public record Jugador(
        String nombre,
        int puntos,
        int partidasGanadas,
        int partidasJugadas,
        double ratioVictorias
    ) implements Comparable<Jugador> {

        public Jugador(String nombre, int puntos, int ganadas, int jugadas) {
            this(nombre, puntos, ganadas, jugadas,
                jugadas > 0 ? (double) ganadas / jugadas : 0.0);
        }

        /**
         * Orden natural: por puntos (desc), empate por ratio de victorias (desc),
         * empate por nombre (asc).
         */
        @Override
        public int compareTo(Jugador otro) {
            int cmpPuntos = Integer.compare(otro.puntos, this.puntos);
            if (cmpPuntos != 0) return cmpPuntos;

            int cmpRatio = Double.compare(otro.ratioVictorias, this.ratioVictorias);
            if (cmpRatio != 0) return cmpRatio;

            return this.nombre.compareTo(otro.nombre);
        }
    }

    /**
     * Comparadores predefinidos para diferentes vistas del ranking.
     */
    public static final Comparator<Jugador> POR_PUNTOS_DESC =
        Comparator.comparingInt(Jugador::puntos).reversed()
                  .thenComparing(Jugador::nombre);

    public static final Comparator<Jugador> POR_VICTORIAS_DESC =
        Comparator.comparingInt(Jugador::partidasGanadas).reversed()
                  .thenComparing(Jugador::nombre);

    public static final Comparator<Jugador> POR_RATIO_DESC =
        Comparator.comparingDouble(Jugador::ratioVictorias).reversed()
                  .thenComparingInt(Jugador::partidasJugadas) // Mas partidas = mas confiable
                  .thenComparing(Jugador::nombre);

    // Almacenamiento con orden natural
    private final TreeSet<Jugador> clasificacion = new TreeSet<>();

    public void agregarJugador(Jugador jugador) {
        clasificacion.add(jugador);
    }

    /**
     * Obtiene el ranking con un comparador especifico.
     */
    public List<Jugador> getRanking(Comparator<Jugador> comparador, int top) {
        return clasificacion.stream()
            .sorted(comparador)
            .limit(top)
            .toList();
    }

    /**
     * Obtiene el ranking natural (por puntos desc).
     */
    public List<Jugador> getRankingNatural(int top) {
        return clasificacion.stream()
            .limit(top)
            .toList();
    }

    /**
     * Imprime un ranking formateado.
     */
    public void imprimirRanking(String titulo, List<Jugador> ranking) {
        System.out.println("\n=== " + titulo + " ===");
        System.out.println("  #  | Nombre          | Puntos | Ganadas | Jugadas | Ratio");
        System.out.println("  " + "-".repeat(70));
        int pos = 1;
        for (Jugador j : ranking) {
            System.out.println("  %2d | %-15s | %6d | %7d | %7d | %.1f%%".formatted(
                pos++, j.nombre(), j.puntos(), j.partidasGanadas(),
                j.partidasJugadas(), j.ratioVictorias() * 100
            ));
        }
    }

    public static void main(String[] args) {
        var tabla = new TablaClasificacion();

        tabla.agregarJugador(new Jugador("AlphaPlayer", 2500, 80, 100));
        tabla.agregarJugador(new Jugador("BetaGamer", 2500, 75, 90));
        tabla.agregarJugador(new Jugador("GammaPro", 2800, 90, 120));
        tabla.agregarJugador(new Jugador("DeltaNoob", 1500, 30, 100));
        tabla.agregarJugador(new Jugador("EpsilonAce", 2200, 85, 95));
        tabla.agregarJugador(new Jugador("ZetaMaster", 2800, 70, 80));

        // Ranking natural (por puntos desc, ratio desc, nombre asc)
        tabla.imprimirRanking("Ranking por puntos", tabla.getRankingNatural(10));

        // Ranking por victorias
        tabla.imprimirRanking("Ranking por victorias",
            tabla.getRanking(POR_VICTORIAS_DESC, 5));

        // Ranking por ratio
        tabla.imprimirRanking("Ranking por ratio de victorias",
            tabla.getRanking(POR_RATIO_DESC, 5));
    }
}
```

---

## Checklist final

- [ ] Uso `Comparable` para definir el orden natural de mis clases
- [ ] Uso `Comparator.comparing()` en vez de lambdas manuales
- [ ] Uso `comparingInt/Long/Double` para evitar autoboxing
- [ ] Uso `thenComparing()` para encadenar criterios
- [ ] Uso `Double.compare()` / `Integer.compare()` en vez de resta
- [ ] Mi `compareTo` es consistente con `equals`
- [ ] Incluyo desempate en `compareTo` para evitar perdida de elementos en TreeSet
- [ ] Manejo nulls con `Comparator.nullsFirst()` / `nullsLast()`
- [ ] Guardo comparadores complejos como constantes reutilizables
- [ ] Entiendo que `reversed()` invierte todo el comparador encadenado previo
- [ ] Nunca violo la transitividad en mis comparadores
- [ ] Conozco el orden natural de las clases del JDK (String, Integer, LocalDate, etc.)

---

## Ejercicios propuestos

### Ejercicio 1: Ordenamiento multicriterio de estudiantes
Crea una clase `Estudiante` con nombre, nota media, edad y fecha de ingreso. Implementa `Comparable` (por nota media desc) y crea al menos 4 `Comparator` diferentes. Ordena una lista con cada uno.

### Ejercicio 2: Comparador generico desde String
Implementa un metodo que reciba un nombre de campo como String (e.g., "nombre", "edad") y retorne el `Comparator` adecuado para una clase `Persona`. Usa un `Map<String, Comparator<Persona>>`.

### Ejercicio 3: Top-K con Comparator
Implementa un metodo generico `<T> List<T> topK(Collection<T> datos, int k, Comparator<T> comparador)` que retorne los K elementos segun el comparador dado, sin ordenar toda la coleccion.

### Ejercicio 4: Estabilidad del ordenamiento
Demuestra con codigo que el ordenamiento de Java es **estable**: elementos con el mismo valor mantienen su orden relativo original. Usa una lista de objetos con campos duplicados.

### Ejercicio 5: Ordenamiento por campos dinamicos
Crea un sistema que permita al usuario especificar campos de ordenamiento en tiempo de ejecucion (similar al ejemplo empresarial). Soporta al menos 5 campos, direccion ASC/DESC, y encadenamiento.

---

## Preguntas frecuentes

### Debo implementar Comparable o crear un Comparator?
Si hay un **unico orden logico y natural** para tu clase (como edad para personas, nombre para paises), implementa `Comparable`. Si hay **multiples formas de ordenar** o no puedes modificar la clase, usa `Comparator`.

### Que pasa si compareTo retorna 0 para dos objetos distintos en TreeSet?
TreeSet usa `compareTo` (o `compare`) para determinar igualdad. Si retorna 0, TreeSet considera que los objetos son **iguales** y no agrega el segundo. Por eso es importante incluir un desempate.

### El sort de Java es estable?
Si. `Arrays.sort()` para objetos y `List.sort()` usan **TimSort**, que es un algoritmo estable: los elementos con el mismo valor mantienen su orden relativo original. Esto es crucial para ordenamiento multicriterio.

### Como ordeno un Map por valor?
```java
Map<String, Integer> mapa = Map.of("A", 3, "B", 1, "C", 2);
List<Map.Entry<String, Integer>> ordenado = mapa.entrySet().stream()
    .sorted(Map.Entry.comparingByValue())
    .toList();
```

### Puedo usar Comparator con streams?
Si, `Stream.sorted(Comparator)` acepta cualquier Comparator:
```java
lista.stream()
    .sorted(Comparator.comparing(Persona::nombre).reversed())
    .toList();
```

### Que es un "natural ordering inconsistent with equals"?
Significa que `a.compareTo(b) == 0` no garantiza `a.equals(b)`. Ejemplo: `BigDecimal` donde `new BigDecimal("1.0").compareTo(new BigDecimal("1.00")) == 0` pero `equals` retorna `false`. Esto puede causar problemas en TreeSet y TreeMap.

---

## Preguntas de entrevista

1. **Cual es la diferencia entre Comparable y Comparator?**
   - `Comparable` define el orden natural dentro de la clase (`compareTo`). `Comparator` define un orden externo sin modificar la clase (`compare`). `Comparable` permite un solo orden; `Comparator` permite multiples.

2. **Por que no se debe usar la resta para implementar compareTo?**
   - Puede causar **overflow** con enteros grandes (e.g., `Integer.MAX_VALUE - (-1)` desborda). Con doubles causa imprecision. Siempre usar `Integer.compare()`, `Double.compare()`, etc.

3. **Que es un Comparator estable? El sort de Java es estable?**
   - Un sort estable mantiene el orden relativo de elementos iguales. Si, Java usa TimSort (estable) para objetos. Los primitivos usan dual-pivot quicksort (no estable, pero irrelevante para primitivos).

4. **Como funciona Comparator.thenComparing()?**
   - Encadena un segundo comparador que se aplica solo cuando el primero retorna 0 (empate). Permite ordenamiento multicriterio de forma declarativa.

5. **Que pasa si implemento Comparable de forma inconsistente con equals?**
   - En colecciones como `TreeSet` y `TreeMap`, que usan `compareTo` para determinar igualdad, puede haber comportamiento inesperado: elementos "iguales" segun compareTo pero distintos segun equals se pierden.

6. **Como manejas nulls en comparadores?**
   - Usando `Comparator.nullsFirst(comparator)` o `Comparator.nullsLast(comparator)`. Estos envuelven otro comparador y manejan null antes de delegar la comparacion real.

7. **Puedes explicar la diferencia entre reversed() al final de una cadena vs en medio?**
   - `reversed()` al final invierte TODO el comparador compuesto. Para invertir solo un criterio especifico, aplicar `reversed()` directamente a ese subcomparador antes de encadenar con `thenComparing()`.

8. **Cuando usar Comparator.comparingInt() vs Comparator.comparing()?**
   - `comparingInt()` evita autoboxing de int a Integer, siendo mas eficiente. Siempre usar las variantes primitivas (`comparingInt`, `comparingLong`, `comparingDouble`) cuando el campo es primitivo.

---

## Enlaces oficiales

- [Comparable - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Comparable.html)
- [Comparator - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Comparator.html)
- [Object Ordering - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/collections/interfaces/order.html)
- [Sorting - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/collections/algorithms/index.html)
