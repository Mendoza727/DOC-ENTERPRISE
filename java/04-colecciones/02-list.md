# 02 - List: Colecciones Ordenadas con Duplicados

## Tabla de contenidos

1. [Introduccion](#introduccion)
2. [Interfaz List](#interfaz-list)
3. [ArrayList](#arraylist)
4. [LinkedList](#linkedlist)
5. [Vector y Stack](#vector-y-stack)
6. [Colecciones inmutables: List.of() y List.copyOf()](#colecciones-inmutables)
7. [Comparacion de rendimiento Big-O](#comparacion-de-rendimiento-big-o)
8. [Cuando usar cada implementacion](#cuando-usar-cada-implementacion)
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

La interfaz `List<E>` representa una **coleccion ordenada** (tambien llamada **secuencia**). Las listas mantienen el **orden de insercion**, permiten **elementos duplicados** y ofrecen **acceso posicional** (por indice) a los elementos.

Es la estructura de datos mas utilizada en la programacion Java cotidiana.

```mermaid
graph TD
    Collection["Collection&lt;E&gt;"]
    SequencedCollection["SequencedCollection&lt;E&gt;"]
    List["List&lt;E&gt;"]

    ArrayList["ArrayList&lt;E&gt;"]
    LinkedList["LinkedList&lt;E&gt;"]
    Vector["Vector&lt;E&gt;"]
    Stack["Stack&lt;E&gt;"]
    CopyOnWriteArrayList["CopyOnWriteArrayList&lt;E&gt;"]

    Collection --> SequencedCollection
    SequencedCollection --> List
    List --> ArrayList
    List --> LinkedList
    List --> Vector
    Vector --> Stack
    List --> CopyOnWriteArrayList

    style List fill:#c8e6c9
    style ArrayList fill:#a5d6a7
    style LinkedList fill:#a5d6a7
    style Vector fill:#ffcc80
    style Stack fill:#ffcc80
    style CopyOnWriteArrayList fill:#a5d6a7
```

---

## Interfaz List

### Metodos exclusivos de List (ademas de los de Collection)

| Metodo | Descripcion |
|--------|-------------|
| `get(int index)` | Obtiene el elemento en la posicion indicada |
| `set(int index, E element)` | Reemplaza el elemento en la posicion indicada |
| `add(int index, E element)` | Inserta en la posicion indicada, desplazando los demas |
| `remove(int index)` | Elimina el elemento en la posicion indicada |
| `indexOf(Object o)` | Retorna el indice de la primera ocurrencia (-1 si no existe) |
| `lastIndexOf(Object o)` | Retorna el indice de la ultima ocurrencia |
| `subList(int from, int to)` | Retorna una vista parcial de la lista |
| `listIterator()` | Retorna un ListIterator (bidireccional) |
| `sort(Comparator<? super E>)` | Ordena la lista segun el comparador |
| `getFirst()` / `getLast()` | Primer/ultimo elemento (Java 21, de SequencedCollection) |
| `addFirst(E)` / `addLast(E)` | Agrega al inicio/final (Java 21) |
| `removeFirst()` / `removeLast()` | Elimina del inicio/final (Java 21) |
| `reversed()` | Vista inversa (Java 21) |

### ListIterator

A diferencia de `Iterator`, `ListIterator` permite:

- Recorrer en **ambas direcciones** (`hasPrevious()`, `previous()`)
- Obtener el **indice** actual (`nextIndex()`, `previousIndex()`)
- **Modificar** elementos (`set()`)
- **Insertar** elementos (`add()`)

```java
List<String> nombres = new ArrayList<>(List.of("Ana", "Carlos", "Beatriz"));

ListIterator<String> lit = nombres.listIterator();
while (lit.hasNext()) {
    int indice = lit.nextIndex();
    String nombre = lit.next();
    System.out.println("[%d] %s".formatted(indice, nombre));

    // Modificar durante iteracion (permitido con ListIterator)
    if (nombre.equals("Carlos")) {
        lit.set("Carlos Alberto"); // Reemplaza "Carlos"
    }
}

// Recorrer hacia atras
while (lit.hasPrevious()) {
    System.out.println("Reversa: " + lit.previous());
}
```

---

## ArrayList

### Que es

`ArrayList` es la implementacion mas comun de `List`. Internamente usa un **array dinamico** que se redimensiona automaticamente cuando se llena.

### Estructura interna

```mermaid
graph LR
    subgraph "ArrayList internamente"
        direction LR
        A["[0]<br/>Ana"] --- B["[1]<br/>Carlos"] --- C["[2]<br/>Beatriz"] --- D["[3]<br/>null"] --- E["[4]<br/>null"]
    end

    Size["size = 3"]
    Capacity["capacity = 5"]

    Size -.-> A
    Capacity -.-> E

    style D fill:#f5f5f5,stroke-dasharray: 5 5
    style E fill:#f5f5f5,stroke-dasharray: 5 5
```

### Caracteristicas

| Propiedad | Valor |
|-----------|-------|
| Estructura interna | Array redimensionable (`Object[]`) |
| Capacidad inicial por defecto | 10 |
| Factor de crecimiento | 50% (newCapacity = oldCapacity + oldCapacity >> 1) |
| Permite null | Si |
| Thread-safe | No |
| Acceso por indice | O(1) |
| Insercion al final | O(1) amortizado |
| Insercion en medio/inicio | O(n) |
| Eliminacion | O(n) |
| Busqueda | O(n) |

### Ejemplo basico

```java
/**
 * Operaciones basicas con ArrayList.
 */
public class ArrayListBasico {

    public static void main(String[] args) {
        // Crear con capacidad inicial (buena practica si se conoce el tamano)
        List<String> frutas = new ArrayList<>(20);

        // Agregar elementos
        frutas.add("Manzana");
        frutas.add("Banana");
        frutas.add("Cereza");
        frutas.add("Banana"); // Duplicados permitidos

        // Acceso por indice - O(1)
        String primera = frutas.get(0); // "Manzana"
        String ultima = frutas.getLast(); // "Banana" (Java 21)

        // Modificar elemento
        frutas.set(1, "Arandano");

        // Insertar en posicion especifica - O(n) por el desplazamiento
        frutas.add(2, "Durazno");

        // Buscar
        int indice = frutas.indexOf("Cereza"); // 3
        boolean contiene = frutas.contains("Manzana"); // true

        // Eliminar por indice - O(n)
        frutas.remove(0); // Elimina "Manzana"

        // Eliminar por objeto - O(n)
        frutas.remove("Banana"); // Elimina la primera ocurrencia

        // Ordenar
        frutas.sort(Comparator.naturalOrder());

        // Sublista (vista, no copia)
        List<String> subLista = frutas.subList(0, 2);

        // Tamano
        System.out.println("Tamano: " + frutas.size());

        // Recorrer
        for (String fruta : frutas) {
            System.out.println(fruta);
        }

        // Con indice
        for (int i = 0; i < frutas.size(); i++) {
            System.out.println("[%d] %s".formatted(i, frutas.get(i)));
        }

        // Con Stream
        frutas.stream()
            .filter(f -> f.length() > 5)
            .map(String::toUpperCase)
            .forEach(System.out::println);
    }
}
```

### Cuando la capacidad se llena (redimensionamiento)

```java
/**
 * Demuestra el comportamiento del redimensionamiento de ArrayList.
 */
public class RedimensionamientoArrayList {

    public static void main(String[] args) {
        // Capacidad inicial: 3
        ArrayList<Integer> numeros = new ArrayList<>(3);

        System.out.println("Agregando elementos...");
        for (int i = 1; i <= 10; i++) {
            numeros.add(i);
            // Internamente:
            // i=1: [1, null, null]           capacity=3
            // i=2: [1, 2, null]              capacity=3
            // i=3: [1, 2, 3]                 capacity=3
            // i=4: [1, 2, 3, 4, null]        capacity=4 (3 + 3>>1 = 4, minimo)
            // i=5: [1, 2, 3, 4, 5, null]     capacity=6 (4 + 4>>1 = 6)
            // ...y asi sucesivamente
        }

        // Liberar espacio no utilizado
        numeros.trimToSize(); // Reduce la capacidad interna al tamano actual
    }
}
```

### Metodo trimToSize() y ensureCapacity()

```java
List<String> datos = new ArrayList<>();

// Pre-asignar capacidad si sabemos cuantos elementos tendremos
// Evita multiples redimensionamientos
((ArrayList<String>) datos).ensureCapacity(10_000);

for (int i = 0; i < 10_000; i++) {
    datos.add("dato_" + i);
}

// Liberar memoria no usada despues de remover muchos elementos
datos.subList(5_000, 10_000).clear();
((ArrayList<String>) datos).trimToSize();
```

---

## LinkedList

### Que es

`LinkedList` es una implementacion de `List` y `Deque` basada en una **lista doblemente enlazada**. Cada elemento (nodo) contiene una referencia al nodo anterior y al siguiente.

### Estructura interna

```mermaid
graph LR
    HEAD["HEAD"] --> N1

    subgraph "Nodos"
        N1["prev: null<br/>data: Ana<br/>next: -->"] --> N2["prev: <--<br/>data: Carlos<br/>next: -->"] --> N3["prev: <--<br/>data: Beatriz<br/>next: null"]
    end

    N3 --> TAIL["TAIL"]

    style HEAD fill:#e1f5fe
    style TAIL fill:#e1f5fe
```

### Caracteristicas

| Propiedad | Valor |
|-----------|-------|
| Estructura interna | Lista doblemente enlazada |
| Permite null | Si |
| Thread-safe | No |
| Acceso por indice | O(n) (debe recorrer desde el inicio o final) |
| Insercion al inicio/final | O(1) |
| Insercion en medio (con iterador) | O(1) |
| Eliminacion al inicio/final | O(1) |
| Eliminacion en medio (con iterador) | O(1) |
| Busqueda | O(n) |
| Consumo de memoria | Mayor que ArrayList (referencias adicionales por nodo) |

### Ejemplo basico

```java
/**
 * Operaciones con LinkedList.
 * Destacando las operaciones eficientes en los extremos.
 */
public class LinkedListBasico {

    public static void main(String[] args) {
        LinkedList<String> tareas = new LinkedList<>();

        // Operaciones en los extremos - O(1)
        tareas.addFirst("Tarea urgente");
        tareas.addLast("Tarea normal");
        tareas.add("Tarea baja"); // addLast por defecto

        // Acceso a extremos - O(1)
        String primera = tareas.getFirst(); // "Tarea urgente"
        String ultima = tareas.getLast();   // "Tarea baja"

        // Peek (no lanza excepcion si esta vacia)
        String peek = tareas.peek();      // "Tarea urgente" (sin eliminar)
        String peekLast = tareas.peekLast(); // "Tarea baja" (sin eliminar)

        // Poll (elimina y retorna, null si vacia)
        String procesada = tareas.poll(); // "Tarea urgente" (eliminada)

        // Usar como pila (LIFO)
        tareas.push("Tarea critica"); // Agrega al inicio (como push en pila)
        String tope = tareas.pop();   // Elimina del inicio (como pop en pila)

        // Eliminar extremos - O(1)
        tareas.removeFirst();
        tareas.removeLast();

        // Acceso por indice - O(n) CUIDADO: ineficiente
        // tareas.get(5000); // Debe recorrer hasta la posicion 5000

        System.out.println(tareas);
    }
}
```

### LinkedList como implementacion de Deque

```java
/**
 * LinkedList implementa Deque, por lo que puede funcionar como
 * cola de doble extremo, cola FIFO o pila LIFO.
 */
public class LinkedListComoDeque {

    public static void main(String[] args) {
        // Como cola FIFO (First-In, First-Out)
        Deque<String> cola = new LinkedList<>();
        cola.offerLast("Primero");  // Agregar al final
        cola.offerLast("Segundo");
        cola.offerLast("Tercero");
        String atendido = cola.pollFirst(); // "Primero" - Sacar del inicio

        // Como pila LIFO (Last-In, First-Out)
        Deque<String> pila = new LinkedList<>();
        pila.push("Base");   // addFirst internamente
        pila.push("Medio");
        pila.push("Tope");
        String tope = pila.pop(); // "Tope" - removeFirst internamente

        // NOTA: Para colas y pilas, se recomienda ArrayDeque sobre LinkedList
        // por mejor rendimiento en la practica (menos overhead de memoria)
    }
}
```

---

## Vector y Stack

### Vector (Legacy - No usar en codigo nuevo)

`Vector` es identico a `ArrayList` pero con todos sus metodos **sincronizados**. Fue parte de Java 1.0, antes del Collections Framework.

```java
/**
 * Vector: ArrayList sincronizado (legacy).
 * NO usar en codigo nuevo. Usar ArrayList o Collections.synchronizedList().
 */
public class VectorDemo {

    public static void main(String[] args) {
        // NO RECOMENDADO: Vector
        Vector<String> vector = new Vector<>();
        vector.add("A");
        vector.add("B");

        // ALTERNATIVA MODERNA para thread-safety:
        // Opcion 1: Collections.synchronizedList
        List<String> sincronizada = Collections.synchronizedList(new ArrayList<>());

        // Opcion 2: CopyOnWriteArrayList (para lecturas frecuentes, escrituras raras)
        List<String> copyOnWrite = new java.util.concurrent.CopyOnWriteArrayList<>();
    }
}
```

### Stack (Legacy - No usar en codigo nuevo)

`Stack` extiende `Vector` y agrega operaciones de pila (LIFO). Es legacy por las mismas razones que `Vector`.

```java
/**
 * Stack: Pila sincronizada (legacy).
 * NO usar en codigo nuevo. Usar ArrayDeque.
 */
public class StackDemo {

    public static void main(String[] args) {
        // NO RECOMENDADO: Stack
        Stack<String> stack = new Stack<>();
        stack.push("Base");
        stack.push("Medio");
        stack.push("Tope");
        String tope = stack.pop(); // "Tope"
        String ver = stack.peek(); // "Medio" (sin eliminar)

        // ALTERNATIVA MODERNA:
        Deque<String> pila = new ArrayDeque<>();
        pila.push("Base");
        pila.push("Medio");
        pila.push("Tope");
        String topeModerno = pila.pop(); // "Tope"
    }
}
```

### Por que no usar Vector ni Stack

| Razon | Detalle |
|-------|---------|
| Sincronizacion innecesaria | Todos los metodos estan sincronizados aunque no se necesite |
| Rendimiento | La sincronizacion por metodo tiene un coste significativo |
| Diseno deficiente de Stack | Stack extiende Vector, lo que permite acceso por indice (rompe la abstraccion de pila) |
| Alternativas superiores | `ArrayList` + `Collections.synchronizedList()` o `CopyOnWriteArrayList` |
| Consenso de la industria | La documentacion oficial recomienda `ArrayDeque` en lugar de `Stack` |

---

## Colecciones inmutables

### List.of() (Java 9+)

Crea listas **inmutables** (no se pueden modificar despues de crearse).

```java
/**
 * Listas inmutables en Java moderno.
 */
public class ListasInmutables {

    public static void main(String[] args) {
        // List.of() - Java 9+
        List<String> vacia = List.of();
        List<String> uno = List.of("Solo");
        List<String> varios = List.of("A", "B", "C", "D");

        // Propiedades:
        // - Inmutable (add, set, remove lanzan UnsupportedOperationException)
        // - No permite null (lanza NullPointerException)
        // - No permite duplicados en Set.of() (pero si en List.of())
        // - Serializable

        // INTENTAR MODIFICAR:
        try {
            varios.add("E"); // UnsupportedOperationException
        } catch (UnsupportedOperationException e) {
            System.out.println("No se puede modificar una lista inmutable");
        }

        try {
            List.of("A", null, "C"); // NullPointerException
        } catch (NullPointerException e) {
            System.out.println("List.of() no permite null");
        }

        // List.copyOf() - Java 10+
        // Crea una copia inmutable de una coleccion existente
        List<String> original = new ArrayList<>(List.of("X", "Y", "Z"));
        List<String> copia = List.copyOf(original);

        original.add("W"); // Modifica la original
        System.out.println("Original: " + original); // [X, Y, Z, W]
        System.out.println("Copia: " + copia);       // [X, Y, Z] - No afectada

        // Arrays.asList() - NO es inmutable, es de tamano fijo
        List<String> fija = Arrays.asList("1", "2", "3");
        fija.set(0, "X");  // PERMITIDO: modifica elementos
        // fija.add("4");  // UnsupportedOperationException: no puede cambiar tamano

        // Collections.unmodifiableList() - Vista no modificable
        List<String> modificable = new ArrayList<>(List.of("A", "B"));
        List<String> vista = Collections.unmodifiableList(modificable);
        // vista.add("C"); // UnsupportedOperationException
        modificable.add("C"); // CUIDADO: modifica la lista subyacente
        System.out.println(vista); // [A, B, C] - La vista refleja el cambio!
    }
}
```

### Tabla comparativa de inmutabilidad

| Metodo | Modificar elementos | Cambiar tamano | Permite null | Copia defensiva |
|--------|:-------------------:|:--------------:|:------------:|:---------------:|
| `List.of()` | No | No | No | N/A (nueva) |
| `List.copyOf()` | No | No | No | Si |
| `Arrays.asList()` | Si | No | Si | No (respaldada por array) |
| `Collections.unmodifiableList()` | No | No | Si | No (vista) |
| `new ArrayList<>(list)` | Si | Si | Si | Si |

---

## Comparacion de rendimiento Big-O

### Tabla de complejidad

| Operacion | ArrayList | LinkedList | Vector |
|-----------|:---------:|:----------:|:------:|
| `get(index)` | **O(1)** | O(n) | O(1) |
| `set(index, e)` | **O(1)** | O(n) | O(1) |
| `add(e)` (al final) | **O(1)** amortizado | **O(1)** | O(1) amortizado |
| `add(0, e)` (al inicio) | O(n) | **O(1)** | O(n) |
| `add(index, e)` (en medio) | O(n) | O(n)* | O(n) |
| `remove(index)` | O(n) | O(n)* | O(n) |
| `remove(0)` (del inicio) | O(n) | **O(1)** | O(n) |
| `contains(o)` | O(n) | O(n) | O(n) |
| `indexOf(o)` | O(n) | O(n) | O(n) |
| `size()` | **O(1)** | **O(1)** | O(1) |
| `iterator.remove()` | O(n) | **O(1)** | O(n) |
| Memoria por elemento | **Baja** (solo referencia) | Alta (nodo con 2 punteros + referencia) | Baja |

> *LinkedList: la operacion en medio requiere O(n) para localizar el nodo, pero O(1) para la insercion/eliminacion una vez localizado. Con un `ListIterator` posicionado, es O(1).

### Diagrama de decision

```mermaid
flowchart TD
    Start["Necesito una List"] --> AccesoAleatorio{"Acceso aleatorio<br/>frecuente?<br/>(get por indice)"}

    AccesoAleatorio -->|Si| Inserciones{"Inserciones/eliminaciones<br/>frecuentes en medio?"}
    Inserciones -->|No| AL["ArrayList<br/>(mejor opcion general)"]
    Inserciones -->|Si| Tamano{"Tamano de la lista?"}
    Tamano -->|Pequena < 1000| AL2["ArrayList<br/>(la copia es rapida)"]
    Tamano -->|Grande > 1000| Perfil["Hacer profiling<br/>(medir rendimiento real)"]

    AccesoAleatorio -->|No| Extremos{"Operaciones solo<br/>en los extremos?"}
    Extremos -->|Si| LL["LinkedList<br/>(o ArrayDeque)"]
    Extremos -->|No| AL3["ArrayList<br/>(generalmente mejor)"]

    AccesoAleatorio -->|Thread-safe| ThreadSafe{"Patron de acceso?"}
    ThreadSafe -->|Muchas lecturas<br/>pocas escrituras| COWAL["CopyOnWriteArrayList"]
    ThreadSafe -->|Mixto| SYNC["Collections.<br/>synchronizedList()"]

    style AL fill:#c8e6c9
    style AL2 fill:#c8e6c9
    style AL3 fill:#c8e6c9
    style LL fill:#b3e5fc
    style COWAL fill:#fff9c4
    style SYNC fill:#fff9c4
```

---

## Cuando usar cada implementacion

### ArrayList (opcion por defecto)

**Usar cuando:**
- Es la opcion por defecto para casi todos los casos
- Acceso aleatorio frecuente (lectura por indice)
- Iteracion secuencial
- Se conoce el tamano aproximado (para evitar redimensionamientos)
- Agregar elementos al final es la operacion predominante

**No usar cuando:**
- Se necesitan inserciones/eliminaciones frecuentes al inicio
- Se necesita seguridad en hilos (usar CopyOnWriteArrayList o synchronizedList)

### LinkedList

**Usar cuando:**
- Inserciones/eliminaciones frecuentes al inicio y/o final
- Se usa como cola (Queue) o cola doble (Deque)
- Se realizan inserciones/eliminaciones durante la iteracion con ListIterator

**No usar cuando:**
- Se necesita acceso aleatorio (por indice)
- El tamano de la coleccion es grande (mayor overhead de memoria)
- En la mayoria de los casos de uso general (ArrayList es mejor)

### CopyOnWriteArrayList

**Usar cuando:**
- Multiples hilos leen, pocos escriben
- Se necesita iterar sin riesgo de ConcurrentModificationException
- Ejemplo: listas de listeners/observadores

**No usar cuando:**
- Las escrituras son frecuentes (cada escritura copia todo el array)
- La lista es muy grande

---

## Buenas practicas

### 1. Declarar con la interfaz List

```java
// CORRECTO
List<String> nombres = new ArrayList<>();

// INCORRECTO
ArrayList<String> nombres = new ArrayList<>();
```

### 2. Especificar capacidad inicial

```java
// Si sabemos que tendremos ~1000 elementos
List<String> datos = new ArrayList<>(1000);

// Evita redimensionamientos internos (cada uno copia el array entero)
```

### 3. Usar List.of() para constantes

```java
// Constantes de la aplicacion
private static final List<String> ROLES_VALIDOS = List.of("ADMIN", "USER", "GUEST");
private static final List<Integer> PUERTOS_RESERVADOS = List.of(80, 443, 8080);
```

### 4. Preferir metodos de fabrica sobre constructores

```java
// Java 9+
List<String> lista = List.of("A", "B", "C");

// Java 10+ (copia inmutable desde otra coleccion)
List<String> copia = List.copyOf(otraLista);

// Java 16+ (desde Stream)
List<String> desdeStream = stream.toList(); // Inmutable
List<String> modificable = stream.collect(Collectors.toList()); // Modificable
```

### 5. Usar removeIf en vez de Iterator para filtrar

```java
List<String> nombres = new ArrayList<>(List.of("Ana", "", "Carlos", "", "Beatriz"));

// Moderno y limpio
nombres.removeIf(String::isEmpty);

// Equivalente antiguo (mas verboso)
Iterator<String> it = nombres.iterator();
while (it.hasNext()) {
    if (it.next().isEmpty()) {
        it.remove();
    }
}
```

### 6. Usar subList con precaucion

```java
List<String> original = new ArrayList<>(List.of("A", "B", "C", "D", "E"));

// subList retorna una VISTA, no una copia
List<String> sub = original.subList(1, 4); // [B, C, D]

// Modificar la vista afecta la original
sub.clear();
System.out.println(original); // [A, E]

// Para obtener una copia independiente:
List<String> copiaIndependiente = new ArrayList<>(original.subList(1, 3));
```

---

## Errores comunes

### 1. Confundir remove(int) con remove(Object) en listas de Integer

```java
List<Integer> numeros = new ArrayList<>(List.of(10, 20, 30));

// CUIDADO: esto elimina por INDICE, no por valor
numeros.remove(1); // Elimina el elemento en indice 1 (valor 20)

// Para eliminar por VALOR:
numeros.remove(Integer.valueOf(10)); // Elimina el valor 10
```

### 2. Usar Arrays.asList() creyendo que es completamente modificable

```java
List<String> lista = Arrays.asList("A", "B", "C");
lista.set(0, "X");  // OK
lista.add("D");     // UnsupportedOperationException! Tamano fijo

// Solucion: envolver en ArrayList
List<String> modificable = new ArrayList<>(Arrays.asList("A", "B", "C"));
modificable.add("D"); // OK
```

### 3. Acceder por indice en LinkedList dentro de un bucle

```java
LinkedList<Integer> lista = new LinkedList<>();
for (int i = 0; i < 100_000; i++) {
    lista.add(i);
}

// TERRIBLE rendimiento: O(n^2) total
// Cada get(i) recorre desde el inicio o final
for (int i = 0; i < lista.size(); i++) {
    lista.get(i); // O(n) por cada llamada
}

// CORRECTO: usar iterador o for-each
for (int valor : lista) { // O(n) total
    // procesar valor
}
```

### 4. Modificar una lista durante la iteracion con for-each

```java
// INCORRECTO: ConcurrentModificationException
for (String s : lista) {
    if (s.equals("eliminar")) {
        lista.remove(s);
    }
}

// CORRECTO
lista.removeIf(s -> s.equals("eliminar"));
```

### 5. Ignorar que toList() retorna una lista inmutable

```java
// Java 16+: toList() retorna una lista NO modificable
List<String> resultado = nombres.stream()
    .filter(n -> n.length() > 3)
    .toList(); // Inmutable!

// resultado.add("nuevo"); // UnsupportedOperationException

// Si necesitas modificable:
List<String> modificable = nombres.stream()
    .filter(n -> n.length() > 3)
    .collect(Collectors.toCollection(ArrayList::new));
```

---

## Ejemplos empresariales

### Sistema de gestion de pedidos

```java
import java.time.LocalDateTime;
import java.util.*;
import java.util.stream.Collectors;

/**
 * Ejemplo empresarial: Sistema de gestion de pedidos de un e-commerce.
 * Demuestra uso avanzado de List con patrones empresariales.
 */
public class SistemaPedidos {

    // Enumeracion para estados del pedido
    public enum EstadoPedido {
        PENDIENTE, CONFIRMADO, EN_ENVIO, ENTREGADO, CANCELADO
    }

    // Record para items del pedido
    public record ItemPedido(
        String productoId,
        String nombre,
        int cantidad,
        double precioUnitario
    ) {
        public double subtotal() {
            return cantidad * precioUnitario;
        }
    }

    // Record para el pedido completo
    public record Pedido(
        String id,
        String clienteId,
        List<ItemPedido> items,
        EstadoPedido estado,
        LocalDateTime fechaCreacion
    ) {
        /**
         * Calcula el total del pedido sumando todos los items.
         */
        public double total() {
            return items.stream()
                .mapToDouble(ItemPedido::subtotal)
                .sum();
        }

        /**
         * Retorna un nuevo pedido con el estado actualizado (inmutabilidad).
         */
        public Pedido conEstado(EstadoPedido nuevoEstado) {
            return new Pedido(id, clienteId, items, nuevoEstado, fechaCreacion);
        }
    }

    // Lista principal de pedidos
    private final List<Pedido> pedidos = new ArrayList<>();

    /**
     * Registra un nuevo pedido.
     */
    public void registrarPedido(Pedido pedido) {
        Objects.requireNonNull(pedido, "El pedido no puede ser null");
        pedidos.add(pedido);
    }

    /**
     * Obtiene los pedidos de un cliente ordenados por fecha (mas reciente primero).
     */
    public List<Pedido> pedidosPorCliente(String clienteId) {
        return pedidos.stream()
            .filter(p -> p.clienteId().equals(clienteId))
            .sorted(Comparator.comparing(Pedido::fechaCreacion).reversed())
            .toList(); // Lista inmutable (Java 16+)
    }

    /**
     * Obtiene los N pedidos con mayor total.
     */
    public List<Pedido> topPedidosPorTotal(int n) {
        return pedidos.stream()
            .sorted(Comparator.comparingDouble(Pedido::total).reversed())
            .limit(n)
            .toList();
    }

    /**
     * Obtiene pedidos pendientes agrupados por cliente.
     */
    public Map<String, List<Pedido>> pedidosPendientesPorCliente() {
        return pedidos.stream()
            .filter(p -> p.estado() == EstadoPedido.PENDIENTE)
            .collect(Collectors.groupingBy(Pedido::clienteId));
    }

    /**
     * Actualiza el estado de un pedido (retorna nueva lista con el pedido actualizado).
     */
    public boolean actualizarEstado(String pedidoId, EstadoPedido nuevoEstado) {
        for (int i = 0; i < pedidos.size(); i++) {
            if (pedidos.get(i).id().equals(pedidoId)) {
                pedidos.set(i, pedidos.get(i).conEstado(nuevoEstado));
                return true;
            }
        }
        return false;
    }

    /**
     * Reporte de productos mas vendidos.
     */
    public List<Map.Entry<String, Long>> productosMasVendidos(int top) {
        return pedidos.stream()
            .filter(p -> p.estado() != EstadoPedido.CANCELADO)
            .flatMap(p -> p.items().stream())
            .collect(Collectors.groupingBy(
                ItemPedido::nombre,
                Collectors.summingLong(ItemPedido::cantidad)
            ))
            .entrySet().stream()
            .sorted(Map.Entry.<String, Long>comparingByValue().reversed())
            .limit(top)
            .toList();
    }

    public static void main(String[] args) {
        var sistema = new SistemaPedidos();

        // Crear pedidos de ejemplo
        var items1 = List.of(
            new ItemPedido("P001", "Laptop HP", 1, 899.99),
            new ItemPedido("P002", "Raton Logitech", 2, 29.99)
        );

        var items2 = List.of(
            new ItemPedido("P003", "Monitor Dell", 1, 349.99),
            new ItemPedido("P001", "Laptop HP", 1, 899.99)
        );

        var items3 = List.of(
            new ItemPedido("P004", "Teclado", 3, 49.99)
        );

        sistema.registrarPedido(new Pedido("ORD-001", "CLI-001", items1, EstadoPedido.PENDIENTE, LocalDateTime.now().minusDays(2)));
        sistema.registrarPedido(new Pedido("ORD-002", "CLI-002", items2, EstadoPedido.CONFIRMADO, LocalDateTime.now().minusDays(1)));
        sistema.registrarPedido(new Pedido("ORD-003", "CLI-001", items3, EstadoPedido.PENDIENTE, LocalDateTime.now()));

        // Consultas
        System.out.println("=== Pedidos de CLI-001 ===");
        sistema.pedidosPorCliente("CLI-001").forEach(p ->
            System.out.println("  %s - Total: $%.2f - Estado: %s".formatted(p.id(), p.total(), p.estado()))
        );

        System.out.println("\n=== Top 2 pedidos por total ===");
        sistema.topPedidosPorTotal(2).forEach(p ->
            System.out.println("  %s - $%.2f".formatted(p.id(), p.total()))
        );

        System.out.println("\n=== Productos mas vendidos ===");
        sistema.productosMasVendidos(5).forEach(e ->
            System.out.println("  %s: %d unidades".formatted(e.getKey(), e.getValue()))
        );

        // Actualizar estado
        sistema.actualizarEstado("ORD-001", EstadoPedido.CONFIRMADO);
        System.out.println("\n=== Despues de actualizar ORD-001 ===");
        sistema.pedidosPorCliente("CLI-001").forEach(p ->
            System.out.println("  %s - Estado: %s".formatted(p.id(), p.estado()))
        );
    }
}
```

### Paginacion de resultados

```java
import java.util.*;

/**
 * Ejemplo empresarial: Utilidad de paginacion usando List.subList().
 * Patron comun en APIs REST para paginar resultados.
 */
public class Paginador<T> {

    private final List<T> datos;
    private final int elementosPorPagina;

    public Paginador(List<T> datos, int elementosPorPagina) {
        this.datos = List.copyOf(datos); // Copia inmutable
        this.elementosPorPagina = elementosPorPagina;
    }

    /**
     * Retorna la pagina solicitada (base 1).
     *
     * @param numeroPagina numero de pagina (empieza en 1)
     * @return lista con los elementos de la pagina
     * @throws IllegalArgumentException si el numero de pagina es invalido
     */
    public List<T> obtenerPagina(int numeroPagina) {
        if (numeroPagina < 1 || numeroPagina > totalPaginas()) {
            throw new IllegalArgumentException(
                "Pagina %d invalida. Rango valido: 1-%d".formatted(numeroPagina, totalPaginas())
            );
        }

        int inicio = (numeroPagina - 1) * elementosPorPagina;
        int fin = Math.min(inicio + elementosPorPagina, datos.size());

        return datos.subList(inicio, fin);
    }

    /**
     * Retorna el numero total de paginas.
     */
    public int totalPaginas() {
        return (int) Math.ceil((double) datos.size() / elementosPorPagina);
    }

    /**
     * Retorna el numero total de elementos.
     */
    public int totalElementos() {
        return datos.size();
    }

    /**
     * Retorna informacion de la pagina actual.
     */
    public record InfoPagina<T>(
        List<T> contenido,
        int paginaActual,
        int totalPaginas,
        int totalElementos,
        boolean esPrimera,
        boolean esUltima
    ) {}

    public InfoPagina<T> obtenerInfoPagina(int numeroPagina) {
        return new InfoPagina<>(
            obtenerPagina(numeroPagina),
            numeroPagina,
            totalPaginas(),
            totalElementos(),
            numeroPagina == 1,
            numeroPagina == totalPaginas()
        );
    }

    public static void main(String[] args) {
        // Simular datos de una "base de datos"
        List<String> usuarios = new ArrayList<>();
        for (int i = 1; i <= 23; i++) {
            usuarios.add("Usuario_%03d".formatted(i));
        }

        var paginador = new Paginador<>(usuarios, 5);

        System.out.println("Total elementos: " + paginador.totalElementos());
        System.out.println("Total paginas: " + paginador.totalPaginas());

        // Recorrer todas las paginas
        for (int i = 1; i <= paginador.totalPaginas(); i++) {
            var info = paginador.obtenerInfoPagina(i);
            System.out.println("\n--- Pagina %d/%d ---".formatted(info.paginaActual(), info.totalPaginas()));
            info.contenido().forEach(u -> System.out.println("  " + u));
            System.out.println("Primera: %s | Ultima: %s".formatted(info.esPrimera(), info.esUltima()));
        }
    }
}
```

---

## Checklist final

- [ ] Uso `ArrayList` como implementacion por defecto de `List`
- [ ] Declaro variables con el tipo de la interfaz (`List<>`, no `ArrayList<>`)
- [ ] Especifico la capacidad inicial cuando conozco el tamano aproximado
- [ ] Uso `List.of()` para crear listas inmutables
- [ ] Se que `toList()` (Java 16+) retorna una lista inmutable
- [ ] Nunca uso `Vector` ni `Stack` en codigo nuevo
- [ ] No accedo por indice en `LinkedList` dentro de bucles
- [ ] Uso `removeIf()` para filtrar elementos
- [ ] Conozco la diferencia entre `remove(int)` y `remove(Object)` con listas de Integer
- [ ] Entiendo que `subList()` retorna una vista, no una copia
- [ ] Uso los metodos de Java 21: `getFirst()`, `getLast()`, `reversed()`

---

## Ejercicios propuestos

### Ejercicio 1: Lista de reproduccion
Crea una clase `ListaReproduccion` que use `ArrayList` internamente. Debe soportar: agregar canciones, eliminar por nombre, mover una cancion a otra posicion, obtener la cancion actual y avanzar/retroceder.

### Ejercicio 2: Comparar rendimiento
Escribe un programa que mida el tiempo de insercion al inicio, al final y en el medio para `ArrayList` y `LinkedList` con 100,000 elementos. Muestra los resultados en una tabla.

### Ejercicio 3: Historial de navegador
Implementa un historial de navegador web usando `LinkedList` como `Deque`. Soporte: navegar a nueva URL, ir atras, ir adelante, obtener historial completo.

### Ejercicio 4: Merge de listas ordenadas
Implementa un metodo que reciba dos `List<Integer>` ordenadas y retorne una nueva lista ordenada con todos los elementos (como el merge de merge sort).

### Ejercicio 5: Batch processing
Implementa un metodo `procesarEnLotes(List<T> datos, int tamanoBatch, Consumer<List<T>> procesador)` que divida la lista en sublistas del tamano especificado y ejecute el procesador para cada lote.

---

## Preguntas frecuentes

### Cual es la diferencia entre `ArrayList` y `LinkedList`?
`ArrayList` usa un array interno con acceso O(1) por indice. `LinkedList` usa nodos enlazados con insercion/eliminacion O(1) en los extremos pero acceso O(n) por indice. En la practica, `ArrayList` es mejor para casi todos los casos.

### Por que `ArrayList` es casi siempre mejor que `LinkedList`?
Debido a la **localidad de cache**. Los elementos de `ArrayList` estan contiguos en memoria, lo que aprovecha el cache de la CPU. `LinkedList` tiene nodos dispersos en memoria, causando muchos cache misses. Ademas, cada nodo de `LinkedList` consume mas memoria (dos punteros adicionales).

### Puedo usar `ArrayList` en entornos multihilo?
No directamente. Opciones thread-safe:
1. `Collections.synchronizedList(new ArrayList<>())` - sincroniza todos los metodos
2. `CopyOnWriteArrayList` - para muchas lecturas y pocas escrituras
3. Sincronizacion manual con `synchronized` o `ReentrantLock`

### Cual es la diferencia entre `List.of()` y `Arrays.asList()`?
- `List.of()`: completamente inmutable, no permite null
- `Arrays.asList()`: tamano fijo pero permite `set()`, permite null, respaldada por el array original

### Como convertir un array a List y viceversa?

```java
// Array -> List (modificable)
String[] array = {"A", "B", "C"};
List<String> lista = new ArrayList<>(Arrays.asList(array));

// Array -> List (inmutable, Java 9+)
List<String> inmutable = List.of(array);

// List -> Array
String[] nuevoArray = lista.toArray(String[]::new); // Java 11+
String[] nuevoArray2 = lista.toArray(new String[0]); // Antes de Java 11
```

---

## Preguntas de entrevista

1. **Cual es la diferencia interna entre ArrayList y LinkedList?**
   - ArrayList usa un Object[] redimensionable. LinkedList usa nodos doblemente enlazados. ArrayList tiene O(1) para acceso por indice; LinkedList tiene O(n).

2. **Como funciona el redimensionamiento de ArrayList?**
   - Cuando el array interno se llena, se crea uno nuevo con capacidad = oldCapacity + (oldCapacity >> 1) (50% mas). Se copian todos los elementos con `System.arraycopy()`. Por eso es O(1) amortizado.

3. **Por que se recomienda ArrayDeque sobre Stack?**
   - `Stack` extiende `Vector` (sincronizado innecesariamente) y permite acceso por indice (rompe la abstraccion de pila). `ArrayDeque` es mas rapido y tiene una API mas limpia.

4. **Que es fail-fast en el contexto de iteradores de List?**
   - Si la lista se modifica estructuralmente durante la iteracion (excepto a traves del propio iterador), el iterador lanza `ConcurrentModificationException`. Esto se detecta mediante un contador de modificaciones (`modCount`).

5. **Explica la diferencia entre `List.of()`, `List.copyOf()` y `Collections.unmodifiableList()`.**
   - `List.of()`: crea una nueva lista inmutable.
   - `List.copyOf()`: crea una copia inmutable de una coleccion existente.
   - `Collections.unmodifiableList()`: crea una vista inmutable que aun esta respaldada por la lista original (cambios en la original se reflejan).

6. **Como convertirias una List en un Stream y viceversa?**
   - `list.stream()` -> Stream. `stream.toList()` (inmutable) o `stream.collect(Collectors.toList())` (modificable) -> List.

---

## Enlaces oficiales

- [List - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html)
- [ArrayList - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html)
- [LinkedList - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedList.html)
- [SequencedCollection - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/SequencedCollection.html)
- [The List Interface - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/collections/interfaces/list.html)
