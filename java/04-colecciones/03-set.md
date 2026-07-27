# 03 - Set: Colecciones sin Duplicados

## Tabla de contenidos

1. [Introduccion](#introduccion)
2. [Interfaz Set](#interfaz-set)
3. [HashSet](#hashset)
4. [LinkedHashSet](#linkedhashset)
5. [TreeSet](#treeset)
6. [EnumSet](#enumset)
7. [Importancia de equals() y hashCode()](#importancia-de-equals-y-hashcode)
8. [Comparacion de rendimiento Big-O](#comparacion-de-rendimiento-big-o)
9. [Cuando usar cada implementacion](#cuando-usar-cada-implementacion)
10. [Buenas practicas](#buenas-practicas)
11. [Errores comunes](#errores-comunes)
12. [Ejemplos empresariales](#ejemplos-empresariales)
13. [Checklist final](#checklist-final)
14. [Ejercicios propuestos](#ejercicios-propuestos)
15. [Preguntas frecuentes](#preguntas-frecuentes)
16. [Preguntas de entrevista](#preguntas-de-entrevista)
17. [Enlaces oficiales](#enlaces-oficiales)

---

## Introduccion

La interfaz `Set<E>` modela el concepto matematico de **conjunto**: una coleccion que **no permite elementos duplicados**. Dos elementos son considerados iguales si `e1.equals(e2)` retorna `true`.

Los Sets son ideales cuando:
- Necesitas garantizar **unicidad** de elementos
- Necesitas realizar **operaciones de conjuntos** (union, interseccion, diferencia)
- No necesitas acceso por indice

```mermaid
graph TD
    Collection["Collection&lt;E&gt;"]
    Set["Set&lt;E&gt;"]
    SequencedSet["SequencedSet&lt;E&gt;<br/>(Java 21)"]
    SortedSet["SortedSet&lt;E&gt;"]
    NavigableSet["NavigableSet&lt;E&gt;"]

    HashSet["HashSet&lt;E&gt;"]
    LinkedHashSet["LinkedHashSet&lt;E&gt;"]
    TreeSet["TreeSet&lt;E&gt;"]
    EnumSet["EnumSet&lt;E&gt;"]
    CopyOnWriteArraySet["CopyOnWriteArraySet&lt;E&gt;"]

    Collection --> Set
    Set --> SequencedSet
    SequencedSet --> SortedSet
    SortedSet --> NavigableSet

    Set --> HashSet
    HashSet --> LinkedHashSet
    NavigableSet --> TreeSet
    Set --> EnumSet
    Set --> CopyOnWriteArraySet

    style Set fill:#fff9c4
    style SequencedSet fill:#fff59d
    style SortedSet fill:#fff9c4
    style NavigableSet fill:#fff9c4
    style HashSet fill:#ffecb3
    style LinkedHashSet fill:#ffecb3
    style TreeSet fill:#ffecb3
    style EnumSet fill:#ffecb3
```

---

## Interfaz Set

`Set` hereda todos los metodos de `Collection` sin agregar metodos nuevos. La diferencia es el **contrato**: no permite duplicados.

### Operaciones de conjuntos con Set

```java
/**
 * Operaciones matematicas de conjuntos usando Set.
 */
public class OperacionesConjuntos {

    public static void main(String[] args) {
        Set<String> frontend = new HashSet<>(Set.of("Ana", "Carlos", "Diana", "Elena"));
        Set<String> backend = new HashSet<>(Set.of("Carlos", "Elena", "Fernando", "Gabriel"));

        // UNION: todos los elementos de ambos conjuntos
        Set<String> union = new HashSet<>(frontend);
        union.addAll(backend);
        System.out.println("Union: " + union);
        // [Ana, Carlos, Diana, Elena, Fernando, Gabriel]

        // INTERSECCION: elementos comunes
        Set<String> interseccion = new HashSet<>(frontend);
        interseccion.retainAll(backend);
        System.out.println("Interseccion: " + interseccion);
        // [Carlos, Elena]

        // DIFERENCIA: elementos en A que no estan en B
        Set<String> diferencia = new HashSet<>(frontend);
        diferencia.removeAll(backend);
        System.out.println("Diferencia (frontend - backend): " + diferencia);
        // [Ana, Diana]

        // DIFERENCIA SIMETRICA: elementos que estan en uno pero no en ambos
        Set<String> simetrica = new HashSet<>(frontend);
        simetrica.addAll(backend);
        Set<String> comunes = new HashSet<>(frontend);
        comunes.retainAll(backend);
        simetrica.removeAll(comunes);
        System.out.println("Diferencia simetrica: " + simetrica);
        // [Ana, Diana, Fernando, Gabriel]

        // SUBCONJUNTO: A es subconjunto de B?
        Set<String> equipo = Set.of("Carlos", "Elena");
        boolean esSubconjunto = frontend.containsAll(equipo);
        System.out.println("equipo es subconjunto de frontend? " + esSubconjunto); // true

        // CONJUNTOS DISJUNTOS: no tienen elementos en comun?
        boolean disjuntos = Collections.disjoint(frontend, backend);
        System.out.println("Son disjuntos? " + disjuntos); // false
    }
}
```

```mermaid
graph LR
    subgraph "Union (A U B)"
        U1["A"] --- U2["A ∩ B"] --- U3["B"]
    end

    subgraph "Interseccion (A ∩ B)"
        I1["A ∩ B"]
    end

    subgraph "Diferencia (A - B)"
        D1["Solo A"]
    end

    style U1 fill:#c8e6c9
    style U2 fill:#fff9c4
    style U3 fill:#bbdefb
    style I1 fill:#fff9c4
    style D1 fill:#c8e6c9
```

---

## HashSet

### Que es

`HashSet` es la implementacion mas comun de `Set`. Internamente usa un `HashMap` donde los elementos del Set son las claves del mapa (los valores son un objeto constante compartido).

### Estructura interna

```mermaid
graph TD
    subgraph "HashSet internamente usa HashMap"
        direction TB
        HM["HashMap&lt;E, Object&gt;"]

        subgraph "Tabla Hash (buckets)"
            B0["[0] null"]
            B1["[1] -> Ana"]
            B2["[2] null"]
            B3["[3] -> Carlos -> Diana"]
            B4["[4] -> Elena"]
        end

        HM --> B0
        HM --> B1
        HM --> B2
        HM --> B3
        HM --> B4
    end

    style B0 fill:#f5f5f5
    style B2 fill:#f5f5f5
```

### Caracteristicas

| Propiedad | Valor |
|-----------|-------|
| Estructura interna | HashMap |
| Orden | **No garantizado** (puede cambiar al redimensionar) |
| Permite null | Si (un solo null) |
| Thread-safe | No |
| Rendimiento add/remove/contains | **O(1)** promedio |
| Rendimiento en peor caso | O(n) (todas las claves colisionan) |
| Capacidad inicial por defecto | 16 |
| Factor de carga por defecto | 0.75 |

### Ejemplo basico

```java
/**
 * Operaciones basicas con HashSet.
 */
public class HashSetBasico {

    public static void main(String[] args) {
        // Crear HashSet
        Set<String> lenguajes = new HashSet<>();

        // Agregar elementos - O(1)
        lenguajes.add("Java");
        lenguajes.add("Python");
        lenguajes.add("JavaScript");
        lenguajes.add("Java"); // No se agrega (duplicado)
        System.out.println(lenguajes.size()); // 3

        // Verificar existencia - O(1)
        boolean tieneJava = lenguajes.contains("Java"); // true

        // Eliminar - O(1)
        lenguajes.remove("Python");

        // Crear desde otra coleccion (eliminar duplicados de una lista)
        List<String> conDuplicados = List.of("A", "B", "A", "C", "B", "D");
        Set<String> sinDuplicados = new HashSet<>(conDuplicados);
        System.out.println(sinDuplicados); // [A, B, C, D] (orden no garantizado)

        // Crear con Set.of() - inmutable (Java 9+)
        Set<String> inmutable = Set.of("X", "Y", "Z");
        // inmutable.add("W"); // UnsupportedOperationException

        // NOTA: Set.of() NO permite duplicados (lanza IllegalArgumentException)
        // Set.of("A", "A"); // IllegalArgumentException

        // Iterar (orden impredecible)
        for (String lang : lenguajes) {
            System.out.println(lang);
        }

        // Con Stream
        lenguajes.stream()
            .filter(l -> l.startsWith("J"))
            .forEach(System.out::println);
    }
}
```

### Especificar capacidad y factor de carga

```java
/**
 * Optimizacion de HashSet con capacidad inicial y factor de carga.
 */
public class HashSetOptimizado {

    public static void main(String[] args) {
        // Si sabemos que tendremos ~1000 elementos:
        // capacidad = elementos / factor_de_carga = 1000 / 0.75 = 1334
        // Redondeamos a la siguiente potencia de 2: 2048
        Set<String> optimizado = new HashSet<>(2048, 0.75f);

        // O simplemente pasamos el numero de elementos esperados
        // y dejamos que Java calcule la capacidad optima
        Set<String> simple = new HashSet<>(1000);

        // Factor de carga mas bajo = menos colisiones pero mas memoria
        Set<String> menosColisiones = new HashSet<>(1000, 0.5f);

        // Factor de carga mas alto = mas colisiones pero menos memoria
        Set<String> menosMemoria = new HashSet<>(1000, 0.9f);
    }
}
```

---

## LinkedHashSet

### Que es

`LinkedHashSet` extiende `HashSet` pero mantiene una **lista doblemente enlazada** que conecta todas las entradas, preservando el **orden de insercion**.

### Estructura interna

```mermaid
graph TD
    subgraph "LinkedHashSet"
        direction LR
        subgraph "Tabla Hash"
            B0["[0]"]
            B1["[1] Ana"]
            B2["[2]"]
            B3["[3] Carlos"]
            B4["[4] Beatriz"]
        end

        subgraph "Lista enlazada (orden de insercion)"
            L1["Ana"] --> L2["Carlos"] --> L3["Beatriz"]
        end

        B1 -.-> L1
        B3 -.-> L2
        B4 -.-> L3
    end
```

### Caracteristicas

| Propiedad | Valor |
|-----------|-------|
| Estructura interna | LinkedHashMap |
| Orden | **Orden de insercion** |
| Permite null | Si (un solo null) |
| Thread-safe | No |
| Rendimiento | Similar a HashSet (ligeramente mas lento por el mantenimiento de la lista) |
| Memoria | Mayor que HashSet (punteros adicionales) |

### Ejemplo

```java
/**
 * LinkedHashSet mantiene el orden de insercion.
 */
public class LinkedHashSetDemo {

    public static void main(String[] args) {
        // El orden de iteracion es el orden de insercion
        Set<String> paises = new LinkedHashSet<>();
        paises.add("Espana");
        paises.add("Francia");
        paises.add("Alemania");
        paises.add("Italia");
        paises.add("Portugal");

        // Siempre imprime en el orden de insercion
        System.out.println(paises); // [Espana, Francia, Alemania, Italia, Portugal]

        // Re-insertar un elemento existente NO cambia su posicion
        paises.add("Francia"); // Ya existe, no cambia el orden
        System.out.println(paises); // [Espana, Francia, Alemania, Italia, Portugal]

        // Util para eliminar duplicados manteniendo el orden original
        List<String> conDuplicados = List.of("C", "A", "B", "A", "C", "D", "B");
        Set<String> sinDuplicados = new LinkedHashSet<>(conDuplicados);
        System.out.println(sinDuplicados); // [C, A, B, D] - mantiene primer orden de aparicion

        // Convertir de vuelta a lista (sin duplicados, orden preservado)
        List<String> listaLimpia = new ArrayList<>(sinDuplicados);
        System.out.println(listaLimpia); // [C, A, B, D]

        // Java 21: acceso al primer y ultimo elemento
        System.out.println("Primero: " + paises.getFirst()); // Espana
        System.out.println("Ultimo: " + paises.getLast());   // Portugal

        // Vista inversa (Java 21)
        System.out.println("Invertido: " + paises.reversed());
    }
}
```

---

## TreeSet

### Que es

`TreeSet` implementa `NavigableSet` y almacena los elementos en un **arbol rojo-negro** (Red-Black Tree), manteniendo los elementos **ordenados** segun su orden natural (`Comparable`) o un `Comparator` proporcionado.

### Estructura interna

```mermaid
graph TD
    subgraph "TreeSet (arbol rojo-negro)"
        M["Mario<br/>(negro)"]
        C["Carlos<br/>(rojo)"]
        P["Pedro<br/>(rojo)"]
        A["Ana<br/>(negro)"]
        D["Diana<br/>(negro)"]
        N["Natalia<br/>(negro)"]
        Z["Zara<br/>(negro)"]

        M --> C
        M --> P
        C --> A
        C --> D
        P --> N
        P --> Z
    end

    style M fill:#424242,color:#fff
    style C fill:#ef5350,color:#fff
    style P fill:#ef5350,color:#fff
    style A fill:#424242,color:#fff
    style D fill:#424242,color:#fff
    style N fill:#424242,color:#fff
    style Z fill:#424242,color:#fff
```

### Caracteristicas

| Propiedad | Valor |
|-----------|-------|
| Estructura interna | TreeMap (arbol rojo-negro) |
| Orden | **Orden natural** (Comparable) o **Comparator** personalizado |
| Permite null | **No** (necesita comparar elementos) |
| Thread-safe | No |
| Rendimiento add/remove/contains | **O(log n)** |
| Implementa NavigableSet | Si (metodos de navegacion) |

### Ejemplo basico

```java
/**
 * TreeSet: Set ordenado con operaciones de navegacion.
 */
public class TreeSetBasico {

    public static void main(String[] args) {
        // Orden natural (String implementa Comparable -> orden alfabetico)
        Set<String> nombres = new TreeSet<>();
        nombres.add("Diana");
        nombres.add("Ana");
        nombres.add("Carlos");
        nombres.add("Beatriz");

        // Siempre ordenado alfabeticamente
        System.out.println(nombres); // [Ana, Beatriz, Carlos, Diana]

        // Con Comparator personalizado (orden inverso)
        Set<String> inverso = new TreeSet<>(Comparator.reverseOrder());
        inverso.addAll(nombres);
        System.out.println(inverso); // [Diana, Carlos, Beatriz, Ana]

        // Con numeros
        TreeSet<Integer> numeros = new TreeSet<>(Set.of(50, 20, 80, 10, 40, 90, 30));
        System.out.println(numeros); // [10, 20, 30, 40, 50, 80, 90]
    }
}
```

### Metodos de navegacion (NavigableSet)

```java
/**
 * Metodos de navegacion exclusivos de TreeSet/NavigableSet.
 */
public class TreeSetNavegacion {

    public static void main(String[] args) {
        TreeSet<Integer> numeros = new TreeSet<>(List.of(10, 20, 30, 40, 50, 60, 70, 80, 90));

        // Elementos cercanos
        System.out.println("floor(45): " + numeros.floor(45));     // 40 (menor o igual)
        System.out.println("ceiling(45): " + numeros.ceiling(45)); // 50 (mayor o igual)
        System.out.println("lower(50): " + numeros.lower(50));     // 40 (estrictamente menor)
        System.out.println("higher(50): " + numeros.higher(50));   // 60 (estrictamente mayor)

        // Extremos
        System.out.println("first(): " + numeros.first()); // 10
        System.out.println("last(): " + numeros.last());   // 90

        // Eliminar y retornar extremos
        System.out.println("pollFirst(): " + numeros.pollFirst()); // 10 (eliminado)
        System.out.println("pollLast(): " + numeros.pollLast());   // 90 (eliminado)

        // Subconjuntos (vistas)
        System.out.println("headSet(50): " + numeros.headSet(50));         // [20, 30, 40] (< 50)
        System.out.println("headSet(50, true): " + numeros.headSet(50, true)); // [20, 30, 40, 50] (<= 50)
        System.out.println("tailSet(50): " + numeros.tailSet(50));         // [50, 60, 70, 80] (>= 50)
        System.out.println("subSet(30, 70): " + numeros.subSet(30, 70));   // [30, 40, 50, 60] (>= 30, < 70)
        System.out.println("subSet(30, true, 70, true): " + numeros.subSet(30, true, 70, true)); // [30, 40, 50, 60, 70]

        // Iterador descendente
        System.out.print("Descendente: ");
        numeros.descendingIterator().forEachRemaining(n -> System.out.print(n + " "));
        System.out.println(); // 80 70 60 50 40 30 20

        // Vista descendente
        NavigableSet<Integer> desc = numeros.descendingSet();
        System.out.println("Descendente: " + desc); // [80, 70, 60, 50, 40, 30, 20]
    }
}
```

### TreeSet con objetos personalizados

```java
/**
 * Uso de TreeSet con objetos personalizados.
 * Los elementos DEBEN ser Comparable o proporcionarse un Comparator.
 */
public class TreeSetPersonalizado {

    // Record que implementa Comparable (orden por salario descendente)
    public record Empleado(String nombre, String departamento, double salario)
            implements Comparable<Empleado> {

        @Override
        public int compareTo(Empleado otro) {
            // Orden por salario descendente, luego por nombre ascendente
            int comparacionSalario = Double.compare(otro.salario, this.salario);
            if (comparacionSalario != 0) return comparacionSalario;
            return this.nombre.compareTo(otro.nombre);
        }
    }

    public static void main(String[] args) {
        // Usando Comparable (orden definido en el record)
        TreeSet<Empleado> porSalario = new TreeSet<>();
        porSalario.add(new Empleado("Ana", "IT", 55000));
        porSalario.add(new Empleado("Carlos", "RRHH", 48000));
        porSalario.add(new Empleado("Diana", "IT", 62000));
        porSalario.add(new Empleado("Beatriz", "Finanzas", 55000));

        System.out.println("Por salario (descendente):");
        porSalario.forEach(e ->
            System.out.println("  %s - $%.0f".formatted(e.nombre(), e.salario()))
        );
        // Diana - $62000
        // Ana - $55000
        // Beatriz - $55000
        // Carlos - $48000

        // Usando Comparator externo (orden por nombre)
        TreeSet<Empleado> porNombre = new TreeSet<>(
            Comparator.comparing(Empleado::nombre)
        );
        porNombre.addAll(porSalario);

        System.out.println("\nPor nombre:");
        porNombre.forEach(e ->
            System.out.println("  %s".formatted(e.nombre()))
        );
        // Ana, Beatriz, Carlos, Diana

        // Usando Comparator externo (orden por departamento, luego nombre)
        TreeSet<Empleado> porDepartamento = new TreeSet<>(
            Comparator.comparing(Empleado::departamento)
                      .thenComparing(Empleado::nombre)
        );
        porDepartamento.addAll(porSalario);

        System.out.println("\nPor departamento:");
        porDepartamento.forEach(e ->
            System.out.println("  [%s] %s".formatted(e.departamento(), e.nombre()))
        );
    }
}
```

---

## EnumSet

### Que es

`EnumSet` es una implementacion especializada de `Set` disenada exclusivamente para tipos `enum`. Internamente usa un **vector de bits**, lo que la hace extremadamente eficiente en memoria y rendimiento.

### Caracteristicas

| Propiedad | Valor |
|-----------|-------|
| Estructura interna | Vector de bits (bit vector) |
| Orden | Orden de declaracion del enum |
| Permite null | **No** |
| Thread-safe | No |
| Rendimiento | **O(1)** para todas las operaciones |
| Memoria | Extremadamente compacta (1 bit por constante enum) |
| Implementaciones internas | `RegularEnumSet` (hasta 64 constantes) y `JumboEnumSet` (mas de 64) |

### Ejemplo completo

```java
import java.util.EnumSet;
import java.util.Set;

/**
 * EnumSet: implementacion optimizada para enums.
 */
public class EnumSetDemo {

    public enum DiaSemana {
        LUNES, MARTES, MIERCOLES, JUEVES, VIERNES, SABADO, DOMINGO
    }

    public enum Permiso {
        LEER, ESCRIBIR, EJECUTAR, ADMINISTRAR, AUDITAR
    }

    public static void main(String[] args) {
        // Crear con elementos especificos
        Set<DiaSemana> laborales = EnumSet.of(
            DiaSemana.LUNES, DiaSemana.MARTES, DiaSemana.MIERCOLES,
            DiaSemana.JUEVES, DiaSemana.VIERNES
        );
        System.out.println("Laborales: " + laborales);

        // Crear con rango
        Set<DiaSemana> entreSemanaMitad = EnumSet.range(DiaSemana.MARTES, DiaSemana.JUEVES);
        System.out.println("Martes a Jueves: " + entreSemanaMitad);

        // Todos los valores
        Set<DiaSemana> todos = EnumSet.allOf(DiaSemana.class);
        System.out.println("Todos: " + todos);

        // Conjunto vacio (para agregar despues)
        Set<DiaSemana> vacio = EnumSet.noneOf(DiaSemana.class);
        vacio.add(DiaSemana.SABADO);

        // Complemento (todos los que NO estan en el set dado)
        Set<DiaSemana> finDeSemana = EnumSet.complementOf(EnumSet.copyOf(laborales));
        System.out.println("Fin de semana: " + finDeSemana); // [SABADO, DOMINGO]

        // Copiar de otra coleccion
        Set<DiaSemana> copia = EnumSet.copyOf(laborales);

        // --- Ejemplo practico: Sistema de permisos ---
        Set<Permiso> admin = EnumSet.allOf(Permiso.class);
        Set<Permiso> usuario = EnumSet.of(Permiso.LEER);
        Set<Permiso> editor = EnumSet.of(Permiso.LEER, Permiso.ESCRIBIR);

        // Verificar permiso
        System.out.println("\nAdmin puede escribir? " + admin.contains(Permiso.ESCRIBIR)); // true
        System.out.println("Usuario puede escribir? " + usuario.contains(Permiso.ESCRIBIR)); // false

        // Verificar si tiene todos los permisos requeridos
        Set<Permiso> requeridos = EnumSet.of(Permiso.LEER, Permiso.ESCRIBIR);
        System.out.println("Editor cumple requisitos? " + editor.containsAll(requeridos)); // true
        System.out.println("Usuario cumple requisitos? " + usuario.containsAll(requeridos)); // false
    }
}
```

### Por que usar EnumSet en vez de HashSet para enums

```java
// NO RECOMENDADO: HashSet con enum
Set<Permiso> permisos = new HashSet<>(Set.of(Permiso.LEER, Permiso.ESCRIBIR));

// RECOMENDADO: EnumSet
Set<Permiso> permisos = EnumSet.of(Permiso.LEER, Permiso.ESCRIBIR);

// Razones:
// 1. EnumSet usa internamente un long (bit vector) -> 64 bits para hasta 64 constantes
// 2. Todas las operaciones son operaciones de bits (extremadamente rapidas)
// 3. Consumo de memoria minimo (vs objetos Entry en HashSet)
// 4. Iteracion en el orden de declaracion del enum
```

---

## Importancia de equals() y hashCode()

### Contrato entre equals() y hashCode()

Para que un `Set` basado en hash funcione correctamente, es **obligatorio** que:

1. Si `a.equals(b)` es `true`, entonces `a.hashCode() == b.hashCode()` debe ser `true`
2. Si `a.hashCode() != b.hashCode()`, entonces `a.equals(b)` debe ser `false`
3. Si `a.hashCode() == b.hashCode()`, `a.equals(b)` puede ser `true` o `false` (colision)

```mermaid
flowchart TD
    A["a.equals(b)?"] -->|true| B["hashCode DEBE ser igual"]
    A -->|false| C["hashCode PUEDE ser diferente<br/>(idealmente deberia ser diferente)"]

    D["hashCode igual?"] -->|true| E["equals PUEDE ser true o false<br/>(colision de hash)"]
    D -->|false| F["equals DEBE ser false"]

    style B fill:#c8e6c9
    style F fill:#c8e6c9
    style C fill:#fff9c4
    style E fill:#fff9c4
```

### Ejemplo: Problema sin sobreescribir equals/hashCode

```java
/**
 * Demuestra el problema de no sobreescribir equals y hashCode.
 */
public class ProblemaEqualsHashCode {

    // INCORRECTO: clase sin equals/hashCode personalizados
    static class PersonaMala {
        String nombre;
        int edad;

        PersonaMala(String nombre, int edad) {
            this.nombre = nombre;
            this.edad = edad;
        }
    }

    // CORRECTO: usando record (genera equals/hashCode automaticamente)
    record PersonaBuena(String nombre, int edad) {}

    // CORRECTO: sobreescribiendo manualmente
    static class PersonaManual {
        String nombre;
        int edad;

        PersonaManual(String nombre, int edad) {
            this.nombre = nombre;
            this.edad = edad;
        }

        @Override
        public boolean equals(Object o) {
            if (this == o) return true;
            if (o == null || getClass() != o.getClass()) return false;
            PersonaManual that = (PersonaManual) o;
            return edad == that.edad && Objects.equals(nombre, that.nombre);
        }

        @Override
        public int hashCode() {
            return Objects.hash(nombre, edad);
        }
    }

    public static void main(String[] args) {
        // CON CLASE MAL DEFINIDA
        Set<PersonaMala> setMalo = new HashSet<>();
        setMalo.add(new PersonaMala("Ana", 30));
        setMalo.add(new PersonaMala("Ana", 30)); // Se agrega como duplicado!
        System.out.println("Set malo tamano: " + setMalo.size()); // 2 (INCORRECTO)

        // CON RECORD
        Set<PersonaBuena> setBueno = new HashSet<>();
        setBueno.add(new PersonaBuena("Ana", 30));
        setBueno.add(new PersonaBuena("Ana", 30)); // No se agrega (duplicado detectado)
        System.out.println("Set bueno tamano: " + setBueno.size()); // 1 (CORRECTO)

        // Verificar contains
        System.out.println("Contiene Ana? " + setBueno.contains(new PersonaBuena("Ana", 30))); // true
    }
}
```

### Error critico: Mutar objetos en un HashSet

```java
/**
 * NUNCA mutar objetos despues de insertarlos en un HashSet.
 * El hashCode cambia y el Set "pierde" el elemento.
 */
public class MutacionPeligrosa {

    static class Punto {
        int x, y;

        Punto(int x, int y) {
            this.x = x;
            this.y = y;
        }

        @Override
        public boolean equals(Object o) {
            if (this == o) return true;
            if (!(o instanceof Punto p)) return false;
            return x == p.x && y == p.y;
        }

        @Override
        public int hashCode() {
            return Objects.hash(x, y);
        }
    }

    public static void main(String[] args) {
        Set<Punto> puntos = new HashSet<>();
        Punto p = new Punto(1, 2);
        puntos.add(p);

        System.out.println("Contiene (1,2)? " + puntos.contains(p)); // true

        // PELIGRO: mutar el objeto despues de insertarlo
        p.x = 99; // Cambia el hashCode!

        System.out.println("Contiene despues de mutar? " + puntos.contains(p)); // false!!!
        System.out.println("Tamano: " + puntos.size()); // 1 (el elemento sigue ahi pero no se encuentra)

        // SOLUCION: usar objetos inmutables (records) o no mutar despues de insertar
    }
}
```

---

## Comparacion de rendimiento Big-O

| Operacion | HashSet | LinkedHashSet | TreeSet | EnumSet |
|-----------|:-------:|:-------------:|:-------:|:-------:|
| `add(e)` | **O(1)** | **O(1)** | O(log n) | **O(1)** |
| `remove(e)` | **O(1)** | **O(1)** | O(log n) | **O(1)** |
| `contains(e)` | **O(1)** | **O(1)** | O(log n) | **O(1)** |
| `size()` | **O(1)** | **O(1)** | **O(1)** | **O(1)** |
| `iterator().next()` | **O(1)** | **O(1)** | **O(1)** amortizado | **O(1)** |
| `first()` / `last()` | N/A | **O(1)** (Java 21) | **O(log n)** | N/A |
| `floor()` / `ceiling()` | N/A | N/A | **O(log n)** | N/A |
| `subSet()` | N/A | N/A | **O(log n)** | N/A |
| Memoria por elemento | Media | Alta (punteros extra) | Alta (nodo arbol) | **Minima** (1 bit) |
| Iteracion | Impredecible | Orden insercion | Ordenado | Orden declaracion |

---

## Cuando usar cada implementacion

```mermaid
flowchart TD
    Start["Necesito un Set"] --> TipoEnum{"Los elementos<br/>son un enum?"}

    TipoEnum -->|Si| ES["EnumSet<br/>(siempre para enums)"]

    TipoEnum -->|No| Orden{"Necesito orden?"}

    Orden -->|No| HS["HashSet<br/>(mejor rendimiento general)"]

    Orden -->|Insercion| LHS["LinkedHashSet<br/>(orden de insercion)"]

    Orden -->|Natural/Custom| Navegacion{"Necesito operaciones<br/>de navegacion?<br/>(floor, ceiling, subSet)"}

    Navegacion -->|Si| TS["TreeSet"]
    Navegacion -->|No| TS2["TreeSet<br/>(o LinkedHashSet + sort)"]

    Start --> ThreadSafe{"Thread-safe?"}
    ThreadSafe -->|Si, muchas lecturas| COWAS["CopyOnWriteArraySet"]
    ThreadSafe -->|Si, concurrente| CHMS["ConcurrentHashMap.newKeySet()"]

    style ES fill:#c8e6c9
    style HS fill:#c8e6c9
    style LHS fill:#b3e5fc
    style TS fill:#fff9c4
    style TS2 fill:#fff9c4
    style COWAS fill:#ffccbc
    style CHMS fill:#ffccbc
```

### Resumen de decisiones

| Situacion | Implementacion recomendada |
|-----------|---------------------------|
| Caso general, solo unicidad | `HashSet` |
| Unicidad + orden de insercion | `LinkedHashSet` |
| Unicidad + orden natural/custom | `TreeSet` |
| Elementos son enum | `EnumSet` |
| Thread-safe, muchas lecturas | `CopyOnWriteArraySet` |
| Thread-safe, alta concurrencia | `ConcurrentHashMap.newKeySet()` |
| Eliminar duplicados de lista manteniendo orden | `LinkedHashSet` |
| Constantes inmutables | `Set.of()` |

---

## Buenas practicas

### 1. Usar EnumSet para enums, siempre

```java
// INCORRECTO
Set<DiaSemana> dias = new HashSet<>();
dias.add(DiaSemana.LUNES);

// CORRECTO
Set<DiaSemana> dias = EnumSet.of(DiaSemana.LUNES, DiaSemana.MARTES);
```

### 2. Declarar con la interfaz Set

```java
// CORRECTO
Set<String> nombres = new HashSet<>();
NavigableSet<Integer> numeros = new TreeSet<>();

// INCORRECTO
HashSet<String> nombres = new HashSet<>();
TreeSet<Integer> numeros = new TreeSet<>();
```

### 3. Usar Set.of() para constantes inmutables

```java
private static final Set<String> EXTENSIONES_IMAGEN = Set.of("jpg", "png", "gif", "webp");

public boolean esImagen(String extension) {
    return EXTENSIONES_IMAGEN.contains(extension.toLowerCase());
}
```

### 4. Usar records para elementos de Set

```java
// Records generan equals() y hashCode() automaticamente
public record Coordenada(double latitud, double longitud) {}

Set<Coordenada> visitadas = new HashSet<>();
visitadas.add(new Coordenada(40.4168, -3.7038)); // Madrid
```

### 5. Especificar capacidad inicial si se conoce el tamano

```java
// Evita redimensionamientos
Set<String> codigos = new HashSet<>(expectedSize * 4 / 3 + 1);
```

### 6. Preferir Set.copyOf() para copias inmutables

```java
Set<String> original = new HashSet<>(Set.of("A", "B", "C"));
Set<String> copia = Set.copyOf(original); // Inmutable, no afectada por cambios en original
```

---

## Errores comunes

### 1. No sobreescribir equals/hashCode

Ya visto en la seccion anterior. Es el error mas frecuente y grave.

### 2. Usar TreeSet sin Comparable ni Comparator

```java
// ERROR: ClassCastException en tiempo de ejecucion
// porque la clase no implementa Comparable
class Persona {
    String nombre;
    Persona(String nombre) { this.nombre = nombre; }
}

TreeSet<Persona> set = new TreeSet<>();
set.add(new Persona("Ana"));    // ClassCastException!

// SOLUCION 1: implementar Comparable
// SOLUCION 2: pasar Comparator al constructor
TreeSet<Persona> set = new TreeSet<>(Comparator.comparing(p -> p.nombre));
```

### 3. Agregar null a TreeSet

```java
TreeSet<String> set = new TreeSet<>();
set.add(null); // NullPointerException!

// TreeSet necesita comparar elementos, y comparar con null falla
```

### 4. Confundir Set.of() con Set modificable

```java
Set<String> inmutable = Set.of("A", "B");
inmutable.add("C"); // UnsupportedOperationException!

// Set.of() NO permite null
Set.of("A", null); // NullPointerException!

// Set.of() NO permite duplicados
Set.of("A", "A"); // IllegalArgumentException!
```

### 5. Asumir orden en HashSet

```java
Set<String> set = new HashSet<>(Set.of("C", "A", "B"));
// El orden de iteracion NO es predecible
// Puede cambiar entre ejecuciones o versiones de Java
```

### 6. Mutar objetos dentro de un HashSet

Ya visto en detalle. Nunca modificar campos usados en `equals`/`hashCode` despues de insertar en un Set basado en hash.

---

## Ejemplos empresariales

### Sistema de control de acceso basado en roles

```java
import java.util.*;

/**
 * Ejemplo empresarial: Sistema RBAC (Role-Based Access Control).
 * Usa EnumSet para permisos y Set para gestion de roles.
 */
public class SistemaControlAcceso {

    public enum Permiso {
        // Recursos
        USUARIO_LEER, USUARIO_CREAR, USUARIO_EDITAR, USUARIO_ELIMINAR,
        REPORTE_VER, REPORTE_EXPORTAR, REPORTE_CREAR,
        CONFIGURACION_VER, CONFIGURACION_EDITAR,
        AUDITORIA_VER
    }

    public record Rol(String nombre, Set<Permiso> permisos) {
        public Rol {
            // Copia defensiva con EnumSet
            permisos = permisos.isEmpty()
                ? EnumSet.noneOf(Permiso.class)
                : EnumSet.copyOf(permisos);
        }

        /**
         * Verifica si el rol tiene un permiso especifico.
         */
        public boolean tienePermiso(Permiso permiso) {
            return permisos.contains(permiso);
        }

        /**
         * Verifica si el rol tiene todos los permisos indicados.
         */
        public boolean tieneTodosLosPermisos(Set<Permiso> requeridos) {
            return permisos.containsAll(requeridos);
        }
    }

    public record Usuario(String username, Set<Rol> roles) {
        /**
         * Obtiene todos los permisos efectivos del usuario (union de permisos de todos sus roles).
         */
        public Set<Permiso> permisosEfectivos() {
            Set<Permiso> efectivos = EnumSet.noneOf(Permiso.class);
            for (Rol rol : roles) {
                efectivos.addAll(rol.permisos());
            }
            return Collections.unmodifiableSet(efectivos);
        }

        /**
         * Verifica si el usuario tiene un permiso (en cualquiera de sus roles).
         */
        public boolean puedeRealizar(Permiso permiso) {
            return roles.stream().anyMatch(r -> r.tienePermiso(permiso));
        }
    }

    // Roles predefinidos
    private static final Rol ADMIN = new Rol("ADMIN", EnumSet.allOf(Permiso.class));

    private static final Rol EDITOR = new Rol("EDITOR", EnumSet.of(
        Permiso.USUARIO_LEER, Permiso.USUARIO_EDITAR,
        Permiso.REPORTE_VER, Permiso.REPORTE_EXPORTAR
    ));

    private static final Rol VISOR = new Rol("VISOR", EnumSet.of(
        Permiso.USUARIO_LEER, Permiso.REPORTE_VER
    ));

    private static final Rol AUDITOR = new Rol("AUDITOR", EnumSet.of(
        Permiso.AUDITORIA_VER, Permiso.REPORTE_VER, Permiso.REPORTE_EXPORTAR
    ));

    // Almacen de usuarios
    private final Map<String, Usuario> usuarios = new HashMap<>();

    public void registrarUsuario(String username, Set<Rol> roles) {
        usuarios.put(username, new Usuario(username, Set.copyOf(roles)));
    }

    public boolean verificarAcceso(String username, Permiso permiso) {
        Usuario usuario = usuarios.get(username);
        if (usuario == null) {
            System.out.println("Usuario '%s' no encontrado".formatted(username));
            return false;
        }
        boolean permitido = usuario.puedeRealizar(permiso);
        System.out.println("[%s] %s -> %s: %s".formatted(
            permitido ? "PERMITIDO" : "DENEGADO",
            username, permiso,
            permitido ? "OK" : "Acceso denegado"
        ));
        return permitido;
    }

    public static void main(String[] args) {
        var sistema = new SistemaControlAcceso();

        // Registrar usuarios
        sistema.registrarUsuario("admin01", Set.of(ADMIN));
        sistema.registrarUsuario("editor01", Set.of(EDITOR));
        sistema.registrarUsuario("visor01", Set.of(VISOR));
        sistema.registrarUsuario("auditor_editor", Set.of(AUDITOR, EDITOR));

        // Verificar accesos
        sistema.verificarAcceso("admin01", Permiso.CONFIGURACION_EDITAR); // PERMITIDO
        sistema.verificarAcceso("editor01", Permiso.CONFIGURACION_EDITAR); // DENEGADO
        sistema.verificarAcceso("editor01", Permiso.USUARIO_EDITAR); // PERMITIDO
        sistema.verificarAcceso("visor01", Permiso.REPORTE_EXPORTAR); // DENEGADO
        sistema.verificarAcceso("auditor_editor", Permiso.REPORTE_EXPORTAR); // PERMITIDO (por ambos roles)

        // Mostrar permisos efectivos
        Usuario auditorEditor = sistema.usuarios.get("auditor_editor");
        System.out.println("\nPermisos de auditor_editor:");
        auditorEditor.permisosEfectivos().forEach(p -> System.out.println("  - " + p));

        // Diferencia de permisos entre admin y editor
        Set<Permiso> soloAdmin = EnumSet.copyOf(ADMIN.permisos());
        soloAdmin.removeAll(EDITOR.permisos());
        System.out.println("\nPermisos exclusivos de ADMIN:");
        soloAdmin.forEach(p -> System.out.println("  - " + p));
    }
}
```

### Detector de duplicados en procesamiento de datos

```java
import java.util.*;
import java.util.stream.Collectors;

/**
 * Ejemplo empresarial: Detector de duplicados para procesamiento de archivos CSV.
 * Usa diferentes tipos de Set segun la necesidad.
 */
public class DetectorDuplicados {

    public record RegistroCSV(
        int lineaNumero,
        String email,
        String nombre,
        String telefono
    ) {}

    /**
     * Detecta emails duplicados en una lista de registros.
     * Retorna un Map con el email duplicado y las lineas donde aparece.
     */
    public static Map<String, List<Integer>> detectarEmailsDuplicados(List<RegistroCSV> registros) {
        // Set para rastrear emails ya vistos
        Set<String> vistos = new HashSet<>(registros.size());
        // Set para emails que aparecen mas de una vez
        Set<String> duplicados = new LinkedHashSet<>(); // Mantiene orden de primera deteccion

        for (RegistroCSV registro : registros) {
            String emailNormalizado = registro.email().toLowerCase().trim();
            if (!vistos.add(emailNormalizado)) {
                // add() retorna false si el elemento ya existia
                duplicados.add(emailNormalizado);
            }
        }

        // Para cada email duplicado, encontrar las lineas donde aparece
        return duplicados.stream()
            .collect(Collectors.toMap(
                email -> email,
                email -> registros.stream()
                    .filter(r -> r.email().equalsIgnoreCase(email))
                    .map(RegistroCSV::lineaNumero)
                    .toList(),
                (a, b) -> a, // merge function (no deberia haber conflictos)
                LinkedHashMap::new // mantener orden
            ));
    }

    /**
     * Obtiene el conjunto de valores unicos de un campo.
     */
    public static Set<String> valoresUnicos(List<RegistroCSV> registros) {
        return registros.stream()
            .map(r -> r.email().toLowerCase())
            .collect(Collectors.toCollection(TreeSet::new)); // Ordenados
    }

    public static void main(String[] args) {
        List<RegistroCSV> datos = List.of(
            new RegistroCSV(1, "ana@empresa.com", "Ana Garcia", "600111222"),
            new RegistroCSV(2, "carlos@empresa.com", "Carlos Lopez", "600333444"),
            new RegistroCSV(3, "Ana@Empresa.com", "Ana Garcia (duplicado)", "600111222"),
            new RegistroCSV(4, "diana@empresa.com", "Diana Torres", "600555666"),
            new RegistroCSV(5, "CARLOS@EMPRESA.COM", "Carlos Lopez (duplicado)", "600333444"),
            new RegistroCSV(6, "elena@empresa.com", "Elena Ruiz", "600777888"),
            new RegistroCSV(7, "ana@empresa.com", "Ana Garcia (triplicado)", "600999000")
        );

        System.out.println("=== Deteccion de duplicados ===");
        Map<String, List<Integer>> duplicados = detectarEmailsDuplicados(datos);

        if (duplicados.isEmpty()) {
            System.out.println("No se encontraron duplicados.");
        } else {
            System.out.println("Emails duplicados encontrados: " + duplicados.size());
            duplicados.forEach((email, lineas) ->
                System.out.println("  '%s' -> lineas: %s".formatted(email, lineas))
            );
        }

        System.out.println("\n=== Emails unicos (ordenados) ===");
        valoresUnicos(datos).forEach(e -> System.out.println("  " + e));
    }
}
```

---

## Checklist final

- [ ] Uso `HashSet` como implementacion por defecto cuando solo necesito unicidad
- [ ] Uso `LinkedHashSet` cuando necesito preservar el orden de insercion
- [ ] Uso `TreeSet` cuando necesito elementos ordenados o navegacion
- [ ] Uso `EnumSet` siempre que los elementos sean un enum
- [ ] Mis objetos de dominio sobreescriben `equals()` y `hashCode()` (o uso records)
- [ ] Nunca muto objetos despues de insertarlos en un HashSet
- [ ] Uso `Set.of()` para crear conjuntos inmutables
- [ ] Conozco las operaciones de conjuntos: union, interseccion, diferencia
- [ ] Declaro con la interfaz `Set<>`, no con la implementacion concreta
- [ ] Entiendo que `TreeSet` no permite null
- [ ] Se que `Set.of()` no permite duplicados ni null

---

## Ejercicios propuestos

### Ejercicio 1: Verificador de anagramas
Dados dos strings, determina si son anagramas usando `Set` (y otras colecciones si es necesario). Un anagrama tiene las mismas letras con la misma frecuencia.

### Ejercicio 2: Operaciones de conjuntos
Crea una clase `ConjuntoOperaciones<T>` que encapsule un `Set<T>` y ofrezca metodos para: union, interseccion, diferencia, diferencia simetrica, es subconjunto, es superconjunto, son disjuntos.

### Ejercicio 3: Sistema de etiquetas
Implementa un sistema de etiquetas (tags) para articulos de un blog. Cada articulo tiene un conjunto de etiquetas. Implementa: buscar articulos por etiqueta, etiquetas mas populares, articulos con al menos N etiquetas en comun con otro.

### Ejercicio 4: Filtro de palabras prohibidas
Crea un filtro de contenido que use un `Set` de palabras prohibidas para censurar texto. Mide la diferencia de rendimiento entre `HashSet`, `TreeSet` y `LinkedHashSet` con 10,000 palabras.

### Ejercicio 5: Validador de unicidad
Implementa un validador que reciba una `List<T>` y retorne: los elementos duplicados, los elementos unicos, la cantidad de cada duplicado, y la lista sin duplicados preservando el orden original.

---

## Preguntas frecuentes

### Cual es la diferencia entre HashSet y TreeSet?
`HashSet` usa una tabla hash con O(1) para operaciones basicas pero sin orden. `TreeSet` usa un arbol rojo-negro con O(log n) pero mantiene los elementos ordenados y permite operaciones de navegacion (`floor`, `ceiling`, `subSet`).

### Como elimino duplicados de una lista manteniendo el orden?
```java
List<String> sinDuplicados = new ArrayList<>(new LinkedHashSet<>(listaOriginal));
```

### Por que Set.of() lanza excepcion con duplicados?
Es una decision de diseno para detectar errores temprano. Si se permite silenciosamente, podria enmascarar bugs. Si necesitas crear un Set desde datos que pueden tener duplicados, usa `new HashSet<>(lista)`.

### Puedo obtener un elemento especifico de un Set?
No directamente. `Set` no tiene `get(index)` ni `get(key)`. Si necesitas recuperar un elemento, usa `contains()` para verificar existencia o itera hasta encontrarlo. Si necesitas busqueda frecuente, considera usar un `Map`.

### Como creo un Set thread-safe?
```java
// Opcion 1: Envolver con synchronizedSet
Set<String> sync = Collections.synchronizedSet(new HashSet<>());

// Opcion 2: CopyOnWriteArraySet (pocas escrituras)
Set<String> cow = new CopyOnWriteArraySet<>();

// Opcion 3: ConcurrentHashMap.newKeySet()
Set<String> concurrent = ConcurrentHashMap.newKeySet();
```

---

## Preguntas de entrevista

1. **Como funciona internamente un HashSet?**
   - Usa un `HashMap` internamente. Los elementos del Set son las claves del mapa. Los valores son una constante (`PRESENT = new Object()`). La unicidad se determina por `hashCode()` y `equals()`.

2. **Que pasa si dos objetos tienen el mismo hashCode() pero equals() retorna false?**
   - Es una **colision de hash**. Ambos se almacenan en el mismo bucket. En Java 8+, cuando hay muchas colisiones en un bucket, la lista enlazada se convierte en un arbol rojo-negro para mejorar el rendimiento de O(n) a O(log n).

3. **Cual es la diferencia entre Set.of() y Set.copyOf()?**
   - `Set.of()` crea un Set inmutable a partir de elementos individuales (no permite duplicados ni null). `Set.copyOf()` crea una copia inmutable de una coleccion existente (elimina duplicados silenciosamente si la fuente es una List).

4. **Por que se recomienda usar objetos inmutables como elementos de un Set?**
   - Porque si se mutan campos usados en `equals`/`hashCode` despues de insertar, el Set no podra encontrar el elemento (el hash apunta al bucket incorrecto). Con objetos inmutables, esto es imposible.

5. **Explica las diferencias entre `Collections.unmodifiableSet()`, `Set.of()` y `Set.copyOf()`.**
   - `unmodifiableSet()`: vista no modificable respaldada por el set original (cambios en el original se reflejan).
   - `Set.of()`: set inmutable nuevo, no permite null ni duplicados.
   - `Set.copyOf()`: copia inmutable independiente, no permite null.

6. **Cuando usarias TreeSet sobre HashSet?**
   - Cuando necesito los elementos ordenados, cuando necesito operaciones de navegacion (`floor`, `ceiling`, `subSet`, `headSet`, `tailSet`), o cuando necesito iterar en un orden predecible.

---

## Enlaces oficiales

- [Set - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Set.html)
- [HashSet - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashSet.html)
- [LinkedHashSet - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedHashSet.html)
- [TreeSet - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/TreeSet.html)
- [EnumSet - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/EnumSet.html)
- [NavigableSet - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/NavigableSet.html)
- [The Set Interface - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/collections/interfaces/set.html)
