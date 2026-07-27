# 01 - Java Collections Framework: Vision General

## Tabla de contenidos

1. [Introduccion](#introduccion)
2. [Que es el Collections Framework](#que-es-el-collections-framework)
3. [Jerarquia de interfaces](#jerarquia-de-interfaces)
4. [Interfaz Iterable](#interfaz-iterable)
5. [Interfaz Iterator](#interfaz-iterator)
6. [Interfaz Collection](#interfaz-collection)
7. [Subinterfaces principales](#subinterfaces-principales)
8. [Sequenced Collections en Java 21](#sequenced-collections-en-java-21)
9. [Buenas practicas generales](#buenas-practicas-generales)
10. [Errores comunes](#errores-comunes)
11. [Ejemplos empresariales](#ejemplos-empresariales)
12. [Checklist final](#checklist-final)
13. [Ejercicios propuestos](#ejercicios-propuestos)
14. [Preguntas frecuentes](#preguntas-frecuentes)
15. [Preguntas de entrevista](#preguntas-de-entrevista)
16. [Enlaces oficiales](#enlaces-oficiales)

---

## Introduccion

El **Java Collections Framework (JCF)** es uno de los pilares fundamentales de la plataforma Java. Proporciona una arquitectura unificada para representar y manipular **grupos de objetos**. Antes de Java 2 (JDK 1.2), los desarrolladores debian usar clases aisladas como `Vector`, `Hashtable` y arrays primitivos, lo que generaba codigo inconsistente y dificil de mantener.

El JCF resolvio estos problemas ofreciendo:

- **Interfaces estandarizadas** que definen contratos claros
- **Implementaciones de alto rendimiento** listas para produccion
- **Algoritmos reutilizables** (ordenamiento, busqueda, mezcla)
- **Interoperabilidad** entre diferentes tipos de colecciones

---

## Que es el Collections Framework

El Collections Framework se compone de tres elementos:

### 1. Interfaces

Definen los tipos abstractos de datos (TAD). Son los contratos que deben cumplir las implementaciones.

### 2. Implementaciones (Clases concretas)

Clases que implementan las interfaces. Cada una ofrece diferentes caracteristicas de rendimiento, ordenamiento y seguridad en hilos.

### 3. Algoritmos

Metodos estaticos en la clase `Collections` y `Arrays` que operan sobre colecciones (ordenar, buscar, mezclar, etc.).

```mermaid
graph LR
    subgraph "Collections Framework"
        I["Interfaces<br/>(Collection, List, Set, Map...)"]
        C["Implementaciones<br/>(ArrayList, HashMap, TreeSet...)"]
        A["Algoritmos<br/>(Collections.sort, Arrays.sort...)"]
    end

    I --> C
    I --> A
    C --> A

    style I fill:#e1f5fe
    style C fill:#c8e6c9
    style A fill:#fff9c4
```

---

## Jerarquia de interfaces

La jerarquia del JCF se divide en dos arboles principales: uno encabezado por `Collection<E>` y otro por `Map<K,V>`.

```mermaid
graph TD
    Iterable["Iterable&lt;E&gt;"]
    Collection["Collection&lt;E&gt;"]

    List["List&lt;E&gt;"]
    Set["Set&lt;E&gt;"]
    Queue["Queue&lt;E&gt;"]

    SortedSet["SortedSet&lt;E&gt;"]
    NavigableSet["NavigableSet&lt;E&gt;"]
    Deque["Deque&lt;E&gt;"]

    SequencedCollection["SequencedCollection&lt;E&gt;<br/>(Java 21)"]
    SequencedSet["SequencedSet&lt;E&gt;<br/>(Java 21)"]

    Map["Map&lt;K,V&gt;"]
    SortedMap["SortedMap&lt;K,V&gt;"]
    NavigableMap["NavigableMap&lt;K,V&gt;"]
    SequencedMap["SequencedMap&lt;K,V&gt;<br/>(Java 21)"]

    Iterable --> Collection
    Collection --> SequencedCollection
    SequencedCollection --> List
    SequencedCollection --> SequencedSet
    Collection --> Set
    SequencedSet --> SortedSet
    Set --> SequencedSet
    SortedSet --> NavigableSet
    Collection --> Queue
    Queue --> Deque

    Map --> SequencedMap
    SequencedMap --> SortedMap
    SortedMap --> NavigableMap

    style Iterable fill:#e1f5fe
    style Collection fill:#e1f5fe
    style SequencedCollection fill:#b3e5fc
    style SequencedSet fill:#b3e5fc
    style SequencedMap fill:#b3e5fc
    style List fill:#c8e6c9
    style Set fill:#fff9c4
    style Queue fill:#f3e5f5
    style Deque fill:#f3e5f5
    style Map fill:#ffccbc
    style SortedSet fill:#fff9c4
    style NavigableSet fill:#fff9c4
    style SortedMap fill:#ffccbc
    style NavigableMap fill:#ffccbc
```

### Diferencias clave entre Collection y Map

| Caracteristica | Collection | Map |
|---------------|-----------|-----|
| Almacena | Elementos individuales | Pares clave-valor |
| Extiende Iterable | Si | No (pero `entrySet()`, `keySet()` y `values()` si) |
| Duplicados | Depende de la subinterfaz | Claves unicas, valores duplicados permitidos |
| Acceso | Por iteracion o indice (List) | Por clave |

---

## Interfaz Iterable

`Iterable<T>` es la raiz del arbol de colecciones. Cualquier clase que implemente esta interfaz puede ser usada en un bucle `for-each`.

### Metodo principal

```java
public interface Iterable<T> {

    // Retorna un Iterator sobre los elementos
    Iterator<T> iterator();

    // Ejecuta una accion para cada elemento (default method - Java 8+)
    default void forEach(Consumer<? super T> action) {
        Objects.requireNonNull(action);
        for (T t : this) {
            action.accept(t);
        }
    }

    // Crea un Spliterator sobre los elementos (default method - Java 8+)
    default Spliterator<T> spliterator() {
        return Spliterators.spliteratorUnknownSize(iterator(), 0);
    }
}
```

### Ejemplo: Clase personalizada que implementa Iterable

```java
/**
 * Ejemplo de una clase personalizada que implementa Iterable.
 * Representa un rango de numeros enteros.
 */
public class RangoNumerico implements Iterable<Integer> {

    private final int inicio;
    private final int fin;

    public RangoNumerico(int inicio, int fin) {
        if (inicio > fin) {
            throw new IllegalArgumentException(
                "El inicio (%d) no puede ser mayor que el fin (%d)".formatted(inicio, fin)
            );
        }
        this.inicio = inicio;
        this.fin = fin;
    }

    @Override
    public Iterator<Integer> iterator() {
        return new Iterator<>() {
            private int actual = inicio;

            @Override
            public boolean hasNext() {
                return actual <= fin;
            }

            @Override
            public Integer next() {
                if (!hasNext()) {
                    throw new java.util.NoSuchElementException("No hay mas elementos en el rango");
                }
                return actual++;
            }
        };
    }

    // Gracias a implementar Iterable, podemos usar for-each
    public static void main(String[] args) {
        var rango = new RangoNumerico(1, 5);

        // Uso con for-each
        for (int numero : rango) {
            System.out.println("Numero: " + numero);
        }

        // Uso con forEach (method reference)
        rango.forEach(System.out::println);
    }
}
```

---

## Interfaz Iterator

`Iterator<E>` es el mecanismo estandar para recorrer una coleccion elemento a elemento.

### Metodos

```java
public interface Iterator<E> {

    // Retorna true si hay mas elementos
    boolean hasNext();

    // Retorna el siguiente elemento
    E next();

    // Elimina el ultimo elemento retornado por next() (opcional)
    default void remove() {
        throw new UnsupportedOperationException("remove");
    }

    // Ejecuta una accion para cada elemento restante (Java 8+)
    default void forEachRemaining(Consumer<? super E> action) {
        Objects.requireNonNull(action);
        while (hasNext()) {
            action.accept(next());
        }
    }
}
```

### Patron tipico de uso

```java
List<String> nombres = List.of("Ana", "Carlos", "Beatriz");

// Forma clasica con Iterator
Iterator<String> it = nombres.iterator();
while (it.hasNext()) {
    String nombre = it.next();
    System.out.println(nombre);
}
```

### Eliminar elementos con Iterator (unica forma segura durante iteracion)

```java
/**
 * Demuestra como eliminar elementos de forma segura durante la iteracion.
 * NUNCA usar collection.remove() dentro de un for-each: lanza ConcurrentModificationException.
 */
public class EliminacionSegura {

    public static void main(String[] args) {
        List<String> ciudades = new ArrayList<>(
            List.of("Madrid", "Barcelona", "Valencia", "Sevilla", "Malaga")
        );

        // CORRECTO: usar Iterator.remove()
        Iterator<String> it = ciudades.iterator();
        while (it.hasNext()) {
            String ciudad = it.next();
            if (ciudad.startsWith("M")) {
                it.remove(); // Elimina "Madrid" y "Malaga" de forma segura
            }
        }
        System.out.println(ciudades); // [Barcelona, Valencia, Sevilla]

        // ALTERNATIVA MODERNA: removeIf (Java 8+)
        List<String> paises = new ArrayList<>(
            List.of("Espana", "Francia", "Alemania", "Italia", "Portugal")
        );
        paises.removeIf(p -> p.length() > 7); // Elimina "Alemania" y "Portugal"
        System.out.println(paises); // [Espana, Francia, Italia]
    }
}
```

### Error clasico: ConcurrentModificationException

```java
// INCORRECTO - Lanza ConcurrentModificationException
List<String> lista = new ArrayList<>(List.of("A", "B", "C"));
for (String elemento : lista) {
    if (elemento.equals("B")) {
        lista.remove(elemento); // NUNCA hacer esto
    }
}
```

```mermaid
flowchart LR
    A["Necesito eliminar<br/>durante iteracion?"] -->|Si| B{"Que version de Java?"}
    B -->|Java 8+| C["removeIf()"]
    B -->|Cualquiera| D["Iterator.remove()"]
    A -->|No| E["for-each o forEach()"]

    style C fill:#c8e6c9
    style D fill:#c8e6c9
    style E fill:#c8e6c9
```

---

## Interfaz Collection

`Collection<E>` es la interfaz raiz de la jerarquia de colecciones (excluyendo `Map`). Define las operaciones basicas que toda coleccion debe soportar.

### Metodos principales

| Metodo | Descripcion | Retorno |
|--------|-------------|---------|
| `size()` | Numero de elementos | `int` |
| `isEmpty()` | Si la coleccion esta vacia | `boolean` |
| `contains(Object o)` | Si contiene el elemento | `boolean` |
| `add(E e)` | Agrega un elemento | `boolean` |
| `remove(Object o)` | Elimina una ocurrencia del elemento | `boolean` |
| `containsAll(Collection<?> c)` | Si contiene todos los elementos | `boolean` |
| `addAll(Collection<? extends E> c)` | Agrega todos los elementos | `boolean` |
| `removeAll(Collection<?> c)` | Elimina todos los elementos presentes en c | `boolean` |
| `retainAll(Collection<?> c)` | Retiene solo los elementos presentes en c | `boolean` |
| `clear()` | Elimina todos los elementos | `void` |
| `toArray()` | Convierte a array de Object | `Object[]` |
| `toArray(T[] a)` | Convierte a array tipado | `T[]` |
| `stream()` | Retorna un Stream secuencial | `Stream<E>` |
| `parallelStream()` | Retorna un Stream paralelo | `Stream<E>` |

### Ejemplo completo

```java
/**
 * Demuestra las operaciones basicas de Collection.
 */
public class OperacionesCollection {

    public static void main(String[] args) {
        Collection<String> frutas = new ArrayList<>();

        // Agregar elementos
        frutas.add("Manzana");
        frutas.add("Banana");
        frutas.add("Cereza");
        frutas.add("Durazno");

        // Consultas
        System.out.println("Tamano: " + frutas.size());            // 4
        System.out.println("Vacia? " + frutas.isEmpty());          // false
        System.out.println("Contiene Banana? " + frutas.contains("Banana")); // true

        // Operaciones en lote
        Collection<String> tropicales = List.of("Banana", "Mango", "Papaya");
        frutas.addAll(tropicales);
        System.out.println("Despues de addAll: " + frutas);

        // retainAll: mantiene solo la interseccion
        Collection<String> comunes = new ArrayList<>(frutas);
        comunes.retainAll(tropicales);
        System.out.println("Interseccion: " + comunes); // [Banana, Banana, Mango, Papaya]

        // Conversion a array
        String[] arrayFrutas = frutas.toArray(String[]::new); // Java 11+
        System.out.println("Array: " + java.util.Arrays.toString(arrayFrutas));

        // Stream
        long conteoConB = frutas.stream()
            .filter(f -> f.startsWith("B"))
            .count();
        System.out.println("Frutas que empiezan con B: " + conteoConB);
    }
}
```

---

## Subinterfaces principales

### List

- **Coleccion ordenada** (mantiene el orden de insercion)
- **Permite duplicados**
- **Acceso por indice** (posicional)
- Implementaciones: `ArrayList`, `LinkedList`, `Vector`, `Stack`, `CopyOnWriteArrayList`

```java
List<String> nombres = new ArrayList<>();
nombres.add("Ana");
nombres.add("Ana"); // Duplicados permitidos
nombres.get(0);     // Acceso por indice: "Ana"
```

### Set

- **No permite duplicados**
- **No garantiza orden** (excepto LinkedHashSet y TreeSet)
- Se basa en `equals()` y `hashCode()` para determinar unicidad
- Implementaciones: `HashSet`, `LinkedHashSet`, `TreeSet`, `EnumSet`

```java
Set<String> colores = new HashSet<>();
colores.add("Rojo");
colores.add("Rojo"); // No se agrega, ya existe
System.out.println(colores.size()); // 1
```

### Queue

- **Coleccion tipo FIFO** (First-In, First-Out) por defecto
- Operaciones de insercion, extraccion y consulta
- Implementaciones: `PriorityQueue`, `ArrayDeque`, `LinkedList`

```java
Queue<String> cola = new ArrayDeque<>();
cola.offer("Primero");
cola.offer("Segundo");
String cabeza = cola.poll(); // "Primero"
```

### Deque (Double-Ended Queue)

- **Permite insercion y eliminacion en ambos extremos**
- Puede funcionar como pila (LIFO) o cola (FIFO)
- Implementaciones: `ArrayDeque`, `LinkedList`

```java
Deque<String> pila = new ArrayDeque<>();
pila.push("Base");
pila.push("Medio");
pila.push("Tope");
String tope = pila.pop(); // "Tope"
```

### Map (no extiende Collection)

- **Pares clave-valor**
- **Claves unicas**, valores pueden repetirse
- Implementaciones: `HashMap`, `LinkedHashMap`, `TreeMap`, `ConcurrentHashMap`, `EnumMap`

```java
Map<String, Integer> edades = new HashMap<>();
edades.put("Ana", 30);
edades.put("Carlos", 25);
int edadAna = edades.get("Ana"); // 30
```

### Tabla comparativa de subinterfaces

| Caracteristica | List | Set | Queue/Deque | Map |
|---------------|------|-----|-------------|-----|
| Duplicados | Si | No | Si | Claves: No, Valores: Si |
| Orden garantizado | Insercion | Depende impl. | FIFO/LIFO/Prioridad | Depende impl. |
| Acceso por indice | Si | No | No | Por clave |
| Null permitido | Si | Depende impl. | Depende impl. | Depende impl. |
| Extiende Collection | Si | Si | Si | No |

---

## Sequenced Collections en Java 21

Java 21 introdujo las **Sequenced Collections** (JEP 431), que agregan una nocion uniforme de **orden de encuentro** (encounter order) a las colecciones.

### Nuevas interfaces

```mermaid
graph TD
    SequencedCollection["SequencedCollection&lt;E&gt;"]
    SequencedSet["SequencedSet&lt;E&gt;"]
    SequencedMap["SequencedMap&lt;K,V&gt;"]

    SequencedCollection --> SequencedSet

    List_impl["List"] -.->|implementa| SequencedCollection
    LinkedHashSet_impl["LinkedHashSet"] -.->|implementa| SequencedSet
    SortedSet_impl["SortedSet"] -.->|extiende| SequencedSet
    LinkedHashMap_impl["LinkedHashMap"] -.->|implementa| SequencedMap
    SortedMap_impl["SortedMap"] -.->|extiende| SequencedMap

    style SequencedCollection fill:#b3e5fc
    style SequencedSet fill:#b3e5fc
    style SequencedMap fill:#b3e5fc
```

### Metodos de SequencedCollection

```java
public interface SequencedCollection<E> extends Collection<E> {

    // Vista inversa de la coleccion
    SequencedCollection<E> reversed();

    // Agrega al inicio
    void addFirst(E e);

    // Agrega al final
    void addLast(E e);

    // Obtiene el primer elemento
    E getFirst();

    // Obtiene el ultimo elemento
    E getLast();

    // Elimina y retorna el primer elemento
    E removeFirst();

    // Elimina y retorna el ultimo elemento
    E removeLast();
}
```

### Ejemplo practico

```java
/**
 * Demuestra las Sequenced Collections de Java 21.
 */
public class SequencedCollectionsDemo {

    public static void main(String[] args) {
        // SequencedCollection con ArrayList
        var nombres = new ArrayList<>(List.of("Ana", "Carlos", "Beatriz"));

        System.out.println("Primero: " + nombres.getFirst());  // Ana
        System.out.println("Ultimo: " + nombres.getLast());     // Beatriz

        nombres.addFirst("Zara");    // Se agrega al inicio
        nombres.addLast("Daniel");   // Se agrega al final
        System.out.println(nombres); // [Zara, Ana, Carlos, Beatriz, Daniel]

        // Vista inversa
        var invertida = nombres.reversed();
        System.out.println("Invertida: " + invertida); // [Daniel, Beatriz, Carlos, Ana, Zara]

        // SequencedSet con LinkedHashSet
        var coloresOrdenados = new LinkedHashSet<>(List.of("Rojo", "Verde", "Azul"));
        System.out.println("Primer color: " + coloresOrdenados.getFirst()); // Rojo
        System.out.println("Ultimo color: " + coloresOrdenados.getLast());  // Azul

        // SequencedMap con LinkedHashMap
        var mapa = new LinkedHashMap<String, Integer>();
        mapa.put("uno", 1);
        mapa.put("dos", 2);
        mapa.put("tres", 3);

        System.out.println("Primera entrada: " + mapa.firstEntry()); // uno=1
        System.out.println("Ultima entrada: " + mapa.lastEntry());   // tres=3

        var mapaInvertido = mapa.reversed();
        mapaInvertido.forEach((k, v) -> System.out.println(k + " -> " + v));
        // tres -> 3, dos -> 2, uno -> 1
    }
}
```

### Ventajas de Sequenced Collections

| Antes de Java 21 | Con Java 21 |
|-------------------|-------------|
| `list.get(0)` | `list.getFirst()` |
| `list.get(list.size() - 1)` | `list.getLast()` |
| `sortedSet.first()` | `sortedSet.getFirst()` |
| `sortedSet.last()` | `sortedSet.getLast()` |
| `linkedHashSet` - sin acceso directo al ultimo | `linkedHashSet.getLast()` |
| `deque.peekFirst()` | `deque.getFirst()` |
| `navigableMap.firstEntry()` | `sequencedMap.firstEntry()` |

---

## Buenas practicas generales

### 1. Programar contra la interfaz, no contra la implementacion

```java
// CORRECTO: se declara con la interfaz
List<String> nombres = new ArrayList<>();
Map<String, Integer> edades = new HashMap<>();
Set<String> unicos = new HashSet<>();

// INCORRECTO: se declara con la clase concreta
ArrayList<String> nombres = new ArrayList<>();
HashMap<String, Integer> edades = new HashMap<>();
```

### 2. Usar la coleccion adecuada para cada caso

```java
// Necesito acceso por indice -> List (ArrayList)
List<Empleado> empleados = new ArrayList<>();

// Necesito unicidad -> Set (HashSet)
Set<String> codigosUnicos = new HashSet<>();

// Necesito pares clave-valor -> Map (HashMap)
Map<Long, Empleado> empleadosPorId = new HashMap<>();

// Necesito cola FIFO -> Queue (ArrayDeque)
Queue<Tarea> colaTareas = new ArrayDeque<>();
```

### 3. Especificar capacidad inicial cuando se conoce el tamano aproximado

```java
// Si sabemos que habra ~1000 elementos, evitamos redimensionamientos
List<String> datos = new ArrayList<>(1000);
Map<String, String> cache = new HashMap<>(1000, 0.75f);
```

### 4. Preferir colecciones inmutables cuando no se necesite modificacion

```java
// Colecciones inmutables (Java 9+)
List<String> constantes = List.of("A", "B", "C");
Set<Integer> numeros = Set.of(1, 2, 3);
Map<String, Integer> codigos = Map.of("US", 1, "ES", 34);

// Copia inmutable (Java 10+)
List<String> copiaInmutable = List.copyOf(listaModificable);
```

### 5. Usar el operador diamante

```java
// Java 7+: el compilador infiere el tipo
Map<String, List<Integer>> mapa = new HashMap<>(); // No repetir los generics
```

---

## Errores comunes

### 1. Modificar coleccion durante iteracion con for-each

```java
// ERROR: ConcurrentModificationException
for (String s : lista) {
    if (s.equals("eliminar")) {
        lista.remove(s); // NUNCA hacer esto
    }
}

// SOLUCION 1: Iterator
Iterator<String> it = lista.iterator();
while (it.hasNext()) {
    if (it.next().equals("eliminar")) {
        it.remove();
    }
}

// SOLUCION 2: removeIf
lista.removeIf(s -> s.equals("eliminar"));
```

### 2. No sobreescribir equals/hashCode

```java
// ERROR: Persona no sobreescribe equals/hashCode
Set<Persona> personas = new HashSet<>();
personas.add(new Persona("Ana", 30));
personas.add(new Persona("Ana", 30)); // Se agrega como duplicado

// SOLUCION: Sobreescribir equals y hashCode (o usar record)
public record Persona(String nombre, int edad) {} // record genera ambos automaticamente
```

### 3. Usar colecciones raw (sin generics)

```java
// ERROR: coleccion sin tipo (raw type)
List lista = new ArrayList();
lista.add("texto");
lista.add(42); // Compila, pero es un error logico

// CORRECTO
List<String> lista = new ArrayList<>();
// lista.add(42); // Error de compilacion - detectado temprano
```

### 4. Asumir orden en colecciones no ordenadas

```java
// ERROR: HashMap NO garantiza orden
Map<String, Integer> mapa = new HashMap<>();
mapa.put("C", 3);
mapa.put("A", 1);
mapa.put("B", 2);
// El orden de iteracion NO sera necesariamente C, A, B

// SOLUCION: Usar LinkedHashMap o TreeMap si se necesita orden
Map<String, Integer> ordenado = new LinkedHashMap<>(); // Orden de insercion
Map<String, Integer> natural = new TreeMap<>();         // Orden natural de claves
```

### 5. Intentar modificar colecciones inmutables

```java
// ERROR: UnsupportedOperationException
List<String> inmutable = List.of("A", "B", "C");
inmutable.add("D"); // Lanza excepcion en tiempo de ejecucion

// Tambien con Arrays.asList
List<String> fija = Arrays.asList("A", "B", "C");
fija.add("D");    // UnsupportedOperationException
fija.set(0, "Z"); // ESTO SI funciona (modifica el elemento existente)
```

---

## Ejemplos empresariales

### Sistema de gestion de inventario

```java
import java.util.*;

/**
 * Ejemplo empresarial: Sistema de gestion de inventario de un almacen.
 * Demuestra el uso combinado de varias colecciones.
 */
public class SistemaInventario {

    // Record para representar un producto (Java 16+)
    public record Producto(
        String codigo,
        String nombre,
        String categoria,
        double precio
    ) {}

    // Map principal: codigo -> producto
    private final Map<String, Producto> catalogo = new HashMap<>();

    // Map de stock: codigo -> cantidad disponible
    private final Map<String, Integer> stock = new HashMap<>();

    // Set de categorias unicas
    private final Set<String> categorias = new TreeSet<>();

    // Cola de pedidos pendientes (FIFO)
    private final Queue<String> pedidosPendientes = new ArrayDeque<>();

    // Lista de historial de operaciones
    private final List<String> historial = new ArrayList<>();

    /**
     * Registra un producto en el catalogo.
     */
    public void registrarProducto(Producto producto, int cantidadInicial) {
        catalogo.put(producto.codigo(), producto);
        stock.put(producto.codigo(), cantidadInicial);
        categorias.add(producto.categoria());
        historial.add("Registrado: %s (cantidad: %d)".formatted(producto.nombre(), cantidadInicial));
    }

    /**
     * Agrega un pedido a la cola.
     */
    public void agregarPedido(String codigoProducto) {
        if (!catalogo.containsKey(codigoProducto)) {
            throw new IllegalArgumentException("Producto no encontrado: " + codigoProducto);
        }
        pedidosPendientes.offer(codigoProducto);
        historial.add("Pedido agregado: " + codigoProducto);
    }

    /**
     * Procesa el siguiente pedido de la cola.
     */
    public Optional<String> procesarSiguientePedido() {
        String codigo = pedidosPendientes.poll();
        if (codigo == null) {
            return Optional.empty();
        }

        int cantidadActual = stock.getOrDefault(codigo, 0);
        if (cantidadActual > 0) {
            stock.put(codigo, cantidadActual - 1);
            historial.add("Pedido procesado: " + codigo + " (stock restante: " + (cantidadActual - 1) + ")");
            return Optional.of("Pedido de %s procesado exitosamente".formatted(catalogo.get(codigo).nombre()));
        } else {
            historial.add("Pedido fallido (sin stock): " + codigo);
            return Optional.of("Sin stock para: " + catalogo.get(codigo).nombre());
        }
    }

    /**
     * Obtiene productos por categoria.
     */
    public List<Producto> obtenerPorCategoria(String categoria) {
        return catalogo.values().stream()
            .filter(p -> p.categoria().equalsIgnoreCase(categoria))
            .toList(); // Java 16+ (toList() retorna lista inmutable)
    }

    /**
     * Obtiene un reporte de stock bajo (menos de un umbral).
     */
    public Map<String, Integer> reporteStockBajo(int umbral) {
        Map<String, Integer> resultado = new LinkedHashMap<>();
        stock.entrySet().stream()
            .filter(e -> e.getValue() < umbral)
            .sorted(Map.Entry.comparingByValue())
            .forEach(e -> resultado.put(catalogo.get(e.getKey()).nombre(), e.getValue()));
        return resultado;
    }

    public static void main(String[] args) {
        var sistema = new SistemaInventario();

        // Registrar productos
        sistema.registrarProducto(new Producto("LAP001", "Laptop HP", "Electronica", 899.99), 15);
        sistema.registrarProducto(new Producto("MON001", "Monitor Dell", "Electronica", 349.99), 3);
        sistema.registrarProducto(new Producto("TEC001", "Teclado Mecanico", "Perifericos", 79.99), 50);
        sistema.registrarProducto(new Producto("MOU001", "Raton Inalambrico", "Perifericos", 29.99), 2);

        // Agregar pedidos
        sistema.agregarPedido("LAP001");
        sistema.agregarPedido("MON001");
        sistema.agregarPedido("MOU001");

        // Procesar pedidos
        sistema.procesarSiguientePedido().ifPresent(System.out::println);
        sistema.procesarSiguientePedido().ifPresent(System.out::println);

        // Reporte de stock bajo
        System.out.println("\nProductos con stock bajo (< 5):");
        sistema.reporteStockBajo(5).forEach(
            (nombre, cantidad) -> System.out.println("  " + nombre + ": " + cantidad)
        );

        // Categorias disponibles
        System.out.println("\nCategorias: " + sistema.categorias);

        // Historial
        System.out.println("\nHistorial de operaciones:");
        sistema.historial.forEach(h -> System.out.println("  - " + h));
    }
}
```

### Servicio de cache con colecciones

```java
import java.util.*;

/**
 * Ejemplo empresarial: Cache LRU (Least Recently Used) usando LinkedHashMap.
 * Patron comun en aplicaciones empresariales para evitar consultas repetidas a base de datos.
 */
public class CacheLRU<K, V> extends LinkedHashMap<K, V> {

    private final int capacidadMaxima;

    /**
     * Crea un cache LRU con la capacidad maxima especificada.
     *
     * @param capacidadMaxima numero maximo de entradas en el cache
     */
    public CacheLRU(int capacidadMaxima) {
        // accessOrder = true: ordena por acceso (no por insercion)
        super(capacidadMaxima, 0.75f, true);
        this.capacidadMaxima = capacidadMaxima;
    }

    /**
     * Determina si se debe eliminar la entrada mas antigua.
     * Se invoca automaticamente al agregar una nueva entrada.
     */
    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        boolean debeEliminar = size() > capacidadMaxima;
        if (debeEliminar) {
            System.out.println("Eliminando del cache (LRU): " + eldest.getKey());
        }
        return debeEliminar;
    }

    public static void main(String[] args) {
        // Cache que almacena maximo 3 elementos
        var cache = new CacheLRU<String, String>(3);

        cache.put("user:1", "Ana Garcia");
        cache.put("user:2", "Carlos Lopez");
        cache.put("user:3", "Beatriz Ruiz");

        // Acceder a user:1 lo mueve al final (mas reciente)
        cache.get("user:1");

        // Agregar user:4 elimina user:2 (el menos usado recientemente)
        cache.put("user:4", "Daniel Torres");
        // Imprime: Eliminando del cache (LRU): user:2

        System.out.println("Cache actual:");
        cache.forEach((k, v) -> System.out.println("  " + k + " -> " + v));
        // user:3 -> Beatriz Ruiz
        // user:1 -> Ana Garcia
        // user:4 -> Daniel Torres
    }
}
```

---

## Checklist final

- [ ] Entiendo la diferencia entre `Collection` y `Map`
- [ ] Se usar `Iterator` para recorrer y eliminar elementos de forma segura
- [ ] Conozco la diferencia entre `List`, `Set`, `Queue` y `Map`
- [ ] Programo contra interfaces, no contra implementaciones
- [ ] Uso el operador diamante `<>`
- [ ] Se crear colecciones inmutables con `List.of()`, `Set.of()`, `Map.of()`
- [ ] Entiendo las Sequenced Collections de Java 21
- [ ] Nunca modifico una coleccion dentro de un for-each
- [ ] Siempre sobreescribo `equals()` y `hashCode()` en mis objetos de dominio (o uso records)
- [ ] Especifico capacidad inicial cuando conozco el tamano aproximado

---

## Ejercicios propuestos

### Ejercicio 1: Iterador personalizado
Crea una clase `PalabraIterador` que implemente `Iterable<String>` y permita iterar sobre las palabras de una frase. Usa el patron `Iterator` interno.

### Ejercicio 2: Sistema de cola de atencion
Implementa un sistema de atencion al cliente con una cola (`Queue`) que priorice clientes VIP sobre clientes regulares. Usa dos colas internas.

### Ejercicio 3: Registro de operaciones
Crea una clase que almacene un historial de operaciones (usando `List`), un conjunto de usuarios unicos que realizaron operaciones (usando `Set`) y un mapa de conteo de operaciones por tipo (usando `Map`).

### Ejercicio 4: Colecciones inmutables
Dado un `List<String>` modificable con nombres duplicados, crea:
1. Una lista inmutable sin duplicados
2. Un Set inmutable ordenado alfabeticamente
3. Un Map inmutable donde la clave es la primera letra y el valor es la lista de nombres

---

## Preguntas frecuentes

### Por que Map no extiende Collection?
Porque `Map` almacena pares clave-valor, no elementos individuales. La semantica de metodos como `add(E e)` no tiene sentido para un mapa. Sin embargo, sus vistas (`keySet()`, `values()`, `entrySet()`) si son `Collection`.

### Cual es la diferencia entre Collection.remove() e Iterator.remove()?
`Collection.remove(Object)` elimina la primera ocurrencia del objeto especificado. `Iterator.remove()` elimina el ultimo elemento retornado por `next()` y es la unica forma segura de eliminar durante la iteracion.

### Puedo usar null en las colecciones?
Depende de la implementacion:
- `ArrayList`, `LinkedList`, `HashMap`, `LinkedHashMap`, `HashSet`: permiten `null`
- `TreeSet`, `TreeMap`: no permiten `null` (necesitan comparar)
- `ArrayDeque`, `PriorityQueue`: no permiten `null`
- `List.of()`, `Set.of()`, `Map.of()`: no permiten `null`
- `ConcurrentHashMap`: no permite claves ni valores `null`

### Que son las "vistas" de una coleccion?
Son colecciones respaldadas por la coleccion original. Cambios en la vista se reflejan en la original y viceversa. Ejemplos: `subList()`, `headSet()`, `keySet()`.

---

## Preguntas de entrevista

1. **Cual es la diferencia entre `Collection` y `Collections`?**
   - `Collection` es una interfaz raiz de la jerarquia de colecciones.
   - `Collections` es una clase de utilidad con metodos estaticos (`sort`, `unmodifiableList`, `synchronizedList`, etc.).

2. **Que paso con Java 21 respecto a las colecciones?**
   - Se introdujeron `SequencedCollection`, `SequencedSet` y `SequencedMap` (JEP 431) para proporcionar acceso uniforme al primer y ultimo elemento.

3. **Explica fail-fast vs fail-safe.**
   - **Fail-fast**: iteradores que lanzan `ConcurrentModificationException` si la coleccion se modifica durante la iteracion (ejemplo: `ArrayList`, `HashMap`).
   - **Fail-safe**: iteradores que trabajan sobre una copia o permiten modificaciones concurrentes (ejemplo: `CopyOnWriteArrayList`, `ConcurrentHashMap`).

4. **Cuando usarias un `record` en vez de una clase normal para elementos de una coleccion?**
   - Cuando el objeto es un portador de datos inmutable. Los records generan automaticamente `equals()`, `hashCode()` y `toString()`, lo cual es esencial para colecciones basadas en hash.

5. **Que es la "capacidad" y el "factor de carga" en HashMap?**
   - **Capacidad**: numero de buckets en la tabla hash (por defecto 16).
   - **Factor de carga**: umbral para redimensionar (por defecto 0.75). Cuando el 75% de los buckets estan ocupados, se duplica la capacidad.

---

## Enlaces oficiales

- [Iterable - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Iterable.html)
- [Iterator - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Iterator.html)
- [Collection - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collection.html)
- [SequencedCollection - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/SequencedCollection.html)
- [JEP 431: Sequenced Collections](https://openjdk.org/jeps/431)
- [The Collections Framework - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/collections/index.html)
