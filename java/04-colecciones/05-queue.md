# 05 - Queue y Deque: Colas y Colas de Doble Extremo

## Tabla de contenidos

1. [Introduccion](#introduccion)
2. [Interfaz Queue](#interfaz-queue)
3. [Interfaz Deque](#interfaz-deque)
4. [PriorityQueue](#priorityqueue)
5. [ArrayDeque](#arraydeque)
6. [LinkedList como Queue](#linkedlist-como-queue)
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

Las colas (`Queue`) y colas de doble extremo (`Deque`) son estructuras de datos fundamentales para el procesamiento ordenado de elementos. Se usan extensamente en sistemas de mensajeria, planificacion de tareas, algoritmos de grafos y procesamiento de eventos.

```mermaid
graph TD
    Collection["Collection&lt;E&gt;"]
    Queue["Queue&lt;E&gt;"]
    Deque["Deque&lt;E&gt;"]

    PriorityQueue["PriorityQueue&lt;E&gt;"]
    ArrayDeque["ArrayDeque&lt;E&gt;"]
    LinkedList["LinkedList&lt;E&gt;"]
    PriorityBlockingQueue["PriorityBlockingQueue&lt;E&gt;"]
    LinkedBlockingQueue["LinkedBlockingQueue&lt;E&gt;"]
    ConcurrentLinkedQueue["ConcurrentLinkedQueue&lt;E&gt;"]

    Collection --> Queue
    Queue --> Deque
    Queue --> PriorityQueue
    Deque --> ArrayDeque
    Deque --> LinkedList
    Queue --> PriorityBlockingQueue
    Queue --> LinkedBlockingQueue
    Queue --> ConcurrentLinkedQueue

    style Queue fill:#f3e5f5
    style Deque fill:#e1bee7
    style PriorityQueue fill:#ce93d8
    style ArrayDeque fill:#ce93d8
    style LinkedList fill:#ce93d8
```

---

## Interfaz Queue

`Queue<E>` modela una coleccion disenada para almacenar elementos que esperan ser procesados. Tipicamente sigue el orden **FIFO** (First-In, First-Out), aunque `PriorityQueue` ordena por prioridad.

### Metodos de Queue

Queue ofrece dos conjuntos de operaciones: uno que lanza excepciones y otro que retorna valores especiales (null o false).

| Operacion | Lanza excepcion | Retorna valor especial |
|-----------|:--------------:|:---------------------:|
| Insertar | `add(e)` - `IllegalStateException` | `offer(e)` - `false` |
| Eliminar | `remove()` - `NoSuchElementException` | `poll()` - `null` |
| Examinar | `element()` - `NoSuchElementException` | `peek()` - `null` |

```mermaid
flowchart LR
    subgraph "Cola FIFO"
        direction LR
        IN["offer(e)<br/>Entrada"] --> E1["A"] --> E2["B"] --> E3["C"] --> OUT["poll()<br/>Salida"]
    end

    PEEK["peek()"] -.-> E1

    style IN fill:#c8e6c9
    style OUT fill:#ffccbc
    style PEEK fill:#e1f5fe
```

### Ejemplo basico

```java
/**
 * Operaciones basicas de Queue.
 */
public class QueueBasica {

    public static void main(String[] args) {
        Queue<String> cola = new ArrayDeque<>(); // Implementacion recomendada

        // Insertar - offer (retorna false si no puede)
        cola.offer("Ana");
        cola.offer("Carlos");
        cola.offer("Diana");
        System.out.println("Cola: " + cola); // [Ana, Carlos, Diana]

        // Examinar sin eliminar
        String cabeza = cola.peek(); // "Ana" (null si esta vacia)
        System.out.println("Cabeza (peek): " + cabeza);

        // Eliminar y retornar
        String primero = cola.poll(); // "Ana" (null si esta vacia)
        System.out.println("Eliminado (poll): " + primero);
        System.out.println("Cola despues: " + cola); // [Carlos, Diana]

        // Metodos que lanzan excepcion
        String elemento = cola.element(); // Como peek, pero lanza excepcion si vacia
        String eliminado = cola.remove(); // Como poll, pero lanza excepcion si vacia

        // Verificar si esta vacia antes de operar
        while (!cola.isEmpty()) {
            System.out.println("Procesando: " + cola.poll());
        }

        // peek/poll en cola vacia retornan null
        System.out.println("Cola vacia, peek: " + cola.peek());   // null
        System.out.println("Cola vacia, poll: " + cola.poll());   // null
        // cola.element(); // NoSuchElementException!
        // cola.remove();  // NoSuchElementException!
    }
}
```

---

## Interfaz Deque

`Deque<E>` (Double-Ended Queue, pronunciado "deck") extiende `Queue` y permite insercion y eliminacion en **ambos extremos**. Puede funcionar como cola FIFO o como pila LIFO.

### Metodos de Deque

| Operacion | Primer elemento (cabeza) | Ultimo elemento (cola) |
|-----------|:------------------------:|:---------------------:|
| Insertar (excepcion) | `addFirst(e)` | `addLast(e)` |
| Insertar (valor especial) | `offerFirst(e)` | `offerLast(e)` |
| Eliminar (excepcion) | `removeFirst()` | `removeLast()` |
| Eliminar (valor especial) | `pollFirst()` | `pollLast()` |
| Examinar (excepcion) | `getFirst()` | `getLast()` |
| Examinar (valor especial) | `peekFirst()` | `peekLast()` |

### Deque como pila (LIFO)

| Operacion de pila | Metodo de Deque equivalente |
|-------------------|-----------------------------|
| `push(e)` | `addFirst(e)` |
| `pop()` | `removeFirst()` |
| `peek()` | `peekFirst()` |

```mermaid
flowchart LR
    subgraph "Deque: doble extremo"
        direction LR
        LEFT["addFirst(e)<br/>pollFirst()"] --> E1["A"] --> E2["B"] --> E3["C"] --> RIGHT["addLast(e)<br/>pollLast()"]
    end

    style LEFT fill:#c8e6c9
    style RIGHT fill:#c8e6c9
```

### Ejemplo de Deque

```java
/**
 * Deque como cola de doble extremo.
 */
public class DequeDemo {

    public static void main(String[] args) {
        Deque<String> deque = new ArrayDeque<>();

        // Agregar en ambos extremos
        deque.addFirst("B");
        deque.addFirst("A");  // A se pone al inicio
        deque.addLast("C");
        deque.addLast("D");   // D se pone al final
        System.out.println("Deque: " + deque); // [A, B, C, D]

        // Examinar extremos
        System.out.println("Primero: " + deque.peekFirst()); // A
        System.out.println("Ultimo: " + deque.peekLast());   // D

        // Eliminar de ambos extremos
        String primero = deque.pollFirst(); // A
        String ultimo = deque.pollLast();   // D
        System.out.println("Despues de poll: " + deque); // [B, C]

        // --- Usar como PILA (LIFO) ---
        Deque<String> pila = new ArrayDeque<>();
        pila.push("Base");     // addFirst
        pila.push("Medio");   // addFirst
        pila.push("Tope");    // addFirst
        System.out.println("\nPila: " + pila); // [Tope, Medio, Base]

        String tope = pila.peek(); // peekFirst -> "Tope"
        String sacado = pila.pop(); // removeFirst -> "Tope"
        System.out.println("Pop: " + sacado);
        System.out.println("Pila despues: " + pila); // [Medio, Base]

        // --- Usar como COLA (FIFO) ---
        Deque<String> cola = new ArrayDeque<>();
        cola.offerLast("Primero");  // Agregar al final
        cola.offerLast("Segundo");
        cola.offerLast("Tercero");

        String atendido = cola.pollFirst(); // Sacar del inicio
        System.out.println("\nAtendido: " + atendido); // Primero
    }
}
```

---

## PriorityQueue

### Que es

`PriorityQueue` es una cola que ordena los elementos segun su **prioridad** (orden natural o un `Comparator`). Internamente usa un **heap binario** (min-heap por defecto).

**El elemento con menor valor (o mayor prioridad) siempre esta en la cabeza.**

### Estructura interna

```mermaid
graph TD
    subgraph "Min-Heap (arbol binario)"
        A["1<br/>(raiz = minimo)"]
        B["3"]
        C["2"]
        D["7"]
        E["5"]
        F["4"]

        A --> B
        A --> C
        B --> D
        B --> E
        C --> F
    end

    subgraph "Array interno"
        direction LR
        I0["[0] 1"] --- I1["[1] 3"] --- I2["[2] 2"] --- I3["[3] 7"] --- I4["[4] 5"] --- I5["[5] 4"]
    end

    style A fill:#c8e6c9
```

### Caracteristicas

| Propiedad | Valor |
|-----------|-------|
| Estructura interna | Heap binario (array) |
| Orden | Menor primero (min-heap) o segun Comparator |
| Permite null | **No** |
| Permite duplicados | Si |
| Thread-safe | No |
| `offer(e)` / `add(e)` | **O(log n)** |
| `poll()` / `remove()` | **O(log n)** |
| `peek()` | **O(1)** |
| `contains(e)` | O(n) |
| `remove(Object)` | O(n) |
| Iteracion ordenada | **No** (solo peek/poll garantiza el orden) |

### Ejemplo basico

```java
/**
 * PriorityQueue: cola con prioridad.
 */
public class PriorityQueueBasica {

    public static void main(String[] args) {
        // Min-heap por defecto (menor primero)
        PriorityQueue<Integer> minHeap = new PriorityQueue<>();
        minHeap.offer(30);
        minHeap.offer(10);
        minHeap.offer(50);
        minHeap.offer(20);
        minHeap.offer(40);

        System.out.println("Peek (minimo): " + minHeap.peek()); // 10

        // IMPORTANTE: iterar NO garantiza orden
        System.out.println("Iteracion (sin orden garantizado): " + minHeap);

        // Para obtener en orden, hay que usar poll repetidamente
        System.out.println("En orden de prioridad:");
        while (!minHeap.isEmpty()) {
            System.out.println("  " + minHeap.poll()); // 10, 20, 30, 40, 50
        }

        // Max-heap (mayor primero)
        PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
        maxHeap.offer(30);
        maxHeap.offer(10);
        maxHeap.offer(50);
        System.out.println("\nMax-heap peek: " + maxHeap.peek()); // 50

        // Con Strings (orden alfabetico por defecto)
        PriorityQueue<String> nombres = new PriorityQueue<>();
        nombres.addAll(List.of("Diana", "Ana", "Carlos", "Beatriz"));
        while (!nombres.isEmpty()) {
            System.out.println("  " + nombres.poll()); // Ana, Beatriz, Carlos, Diana
        }
    }
}
```

### PriorityQueue con objetos personalizados

```java
/**
 * PriorityQueue con objetos personalizados y Comparator.
 */
public class PriorityQueuePersonalizada {

    public record Tarea(String nombre, int prioridad, String descripcion)
            implements Comparable<Tarea> {
        // Menor numero = mayor prioridad (1 es la mas urgente)
        @Override
        public int compareTo(Tarea otra) {
            return Integer.compare(this.prioridad, otra.prioridad);
        }
    }

    public static void main(String[] args) {
        // Usando Comparable (definido en el record)
        PriorityQueue<Tarea> colaTareas = new PriorityQueue<>();
        colaTareas.offer(new Tarea("Backup", 3, "Hacer backup de la base de datos"));
        colaTareas.offer(new Tarea("Bug critico", 1, "Servidor caido en produccion"));
        colaTareas.offer(new Tarea("Feature", 5, "Nueva funcionalidad de reportes"));
        colaTareas.offer(new Tarea("Seguridad", 1, "Parche de seguridad urgente"));
        colaTareas.offer(new Tarea("Refactor", 4, "Refactorizar modulo de pagos"));

        System.out.println("Procesando tareas por prioridad:");
        while (!colaTareas.isEmpty()) {
            Tarea t = colaTareas.poll();
            System.out.println("  [P%d] %s - %s".formatted(t.prioridad(), t.nombre(), t.descripcion()));
        }
        // [P1] Bug critico, [P1] Seguridad, [P3] Backup, [P4] Refactor, [P5] Feature

        // Usando Comparator externo (por nombre)
        PriorityQueue<Tarea> porNombre = new PriorityQueue<>(
            Comparator.comparing(Tarea::nombre)
        );

        // Comparator complejo: prioridad primero, luego nombre
        PriorityQueue<Tarea> compleja = new PriorityQueue<>(
            Comparator.comparingInt(Tarea::prioridad)
                      .thenComparing(Tarea::nombre)
        );
    }
}
```

### Top-K con PriorityQueue

```java
/**
 * Patron comun: encontrar los K elementos mas grandes/pequenos.
 * Usa un min-heap de tamano K para encontrar los K mas grandes.
 */
public class TopK {

    /**
     * Encuentra los K numeros mas grandes en O(n log k).
     * Mas eficiente que ordenar toda la lista O(n log n) cuando k << n.
     */
    public static List<Integer> topK(List<Integer> numeros, int k) {
        // Min-heap de tamano K
        PriorityQueue<Integer> minHeap = new PriorityQueue<>(k);

        for (int num : numeros) {
            if (minHeap.size() < k) {
                minHeap.offer(num);
            } else if (num > minHeap.peek()) {
                minHeap.poll();   // Eliminar el minimo
                minHeap.offer(num); // Agregar el nuevo
            }
        }

        // Extraer en orden descendente
        List<Integer> resultado = new ArrayList<>();
        while (!minHeap.isEmpty()) {
            resultado.addFirst(minHeap.poll()); // Java 21: addFirst
        }
        return resultado;
    }

    public static void main(String[] args) {
        List<Integer> datos = List.of(3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5, 8, 9, 7, 9);

        List<Integer> top5 = topK(datos, 5);
        System.out.println("Top 5: " + top5); // [9, 9, 9, 8, 7]
    }
}
```

---

## ArrayDeque

### Que es

`ArrayDeque` es la implementacion mas eficiente de `Deque`. Usa un **array circular** redimensionable. Es la opcion recomendada tanto para colas como para pilas.

### Estructura interna

```mermaid
graph LR
    subgraph "Array circular"
        direction LR
        P0["[0]<br/>D"]
        P1["[1]<br/>E"]
        P2["[2]<br/>(vacio)"]
        P3["[3]<br/>(vacio)"]
        P4["[4]<br/>A"]
        P5["[5]<br/>B"]
        P6["[6]<br/>C"]
        P7["[7]<br/>(vacio)"]
    end

    HEAD["head = 4"] -.-> P4
    TAIL["tail = 2"] -.-> P2

    style P2 fill:#f5f5f5,stroke-dasharray: 5 5
    style P3 fill:#f5f5f5,stroke-dasharray: 5 5
    style P7 fill:#f5f5f5,stroke-dasharray: 5 5
    style HEAD fill:#c8e6c9
    style TAIL fill:#ffccbc
```

### Caracteristicas

| Propiedad | Valor |
|-----------|-------|
| Estructura interna | Array circular redimensionable |
| Capacidad inicial por defecto | 16 (Java 21) |
| Crecimiento | Duplica capacidad |
| Permite null | **No** |
| Thread-safe | No |
| `addFirst/addLast` | **O(1)** amortizado |
| `pollFirst/pollLast` | **O(1)** |
| `peekFirst/peekLast` | **O(1)** |
| `contains(e)` | O(n) |
| `remove(Object)` | O(n) |
| Mejor que LinkedList para | Pilas y colas (menos overhead de memoria) |

### Ejemplo completo

```java
/**
 * ArrayDeque: implementacion eficiente de Deque.
 * Recomendada sobre Stack y LinkedList para pilas y colas.
 */
public class ArrayDequeCompleto {

    public static void main(String[] args) {
        // --- Como COLA FIFO ---
        Queue<String> cola = new ArrayDeque<>();
        cola.offer("Tarea 1");
        cola.offer("Tarea 2");
        cola.offer("Tarea 3");

        while (!cola.isEmpty()) {
            System.out.println("Procesando: " + cola.poll());
        }
        // Procesando: Tarea 1, Tarea 2, Tarea 3

        // --- Como PILA LIFO ---
        Deque<String> pila = new ArrayDeque<>();
        pila.push("Pagina 1");
        pila.push("Pagina 2");
        pila.push("Pagina 3");

        while (!pila.isEmpty()) {
            System.out.println("Volviendo a: " + pila.pop());
        }
        // Volviendo a: Pagina 3, Pagina 2, Pagina 1

        // --- Como DEQUE ---
        Deque<Integer> deque = new ArrayDeque<>();
        deque.offerFirst(2);   // [2]
        deque.offerFirst(1);   // [1, 2]
        deque.offerLast(3);    // [1, 2, 3]
        deque.offerLast(4);    // [1, 2, 3, 4]

        System.out.println("Primero: " + deque.peekFirst()); // 1
        System.out.println("Ultimo: " + deque.peekLast());   // 4

        // Eliminar de ambos extremos
        deque.pollFirst(); // Elimina 1
        deque.pollLast();  // Elimina 4
        System.out.println("Despues: " + deque); // [2, 3]

        // Con capacidad inicial
        Deque<String> optimizada = new ArrayDeque<>(100);

        // Iterar (orden de cabeza a cola)
        Deque<String> ciudades = new ArrayDeque<>(List.of("Madrid", "Barcelona", "Valencia"));
        for (String ciudad : ciudades) {
            System.out.println(ciudad); // Madrid, Barcelona, Valencia
        }

        // Iterador descendente
        var descIt = ciudades.descendingIterator();
        while (descIt.hasNext()) {
            System.out.println("Desc: " + descIt.next()); // Valencia, Barcelona, Madrid
        }
    }
}
```

### Por que ArrayDeque es mejor que Stack y LinkedList

```mermaid
graph TD
    subgraph "Comparacion para Pilas y Colas"
        AD["ArrayDeque<br/>- Array circular<br/>- Sin sincronizacion<br/>- Memoria contigua<br/>- No permite null"]
        S["Stack (legacy)<br/>- Sincronizado<br/>- Extiende Vector<br/>- Permite acceso por indice<br/>- Overhead de sincronizacion"]
        LL["LinkedList<br/>- Nodos enlazados<br/>- Overhead de memoria<br/>- Cache misses<br/>- Permite null"]
    end

    AD -->|"Recomendado"| R["Mejor rendimiento<br/>Menor uso de memoria<br/>API limpia"]

    style AD fill:#c8e6c9
    style S fill:#ffccbc
    style LL fill:#fff9c4
    style R fill:#c8e6c9
```

| Aspecto | ArrayDeque | Stack | LinkedList |
|---------|:----------:|:-----:|:----------:|
| Rendimiento | Mejor | Peor (sincronizado) | Medio |
| Memoria | Menor | Medio | Mayor (nodos) |
| Cache CPU | Mejor (contiguo) | Medio | Peor (disperso) |
| Permite null | No | Si | Si |
| Thread-safe | No | Si (innecesariamente) | No |
| Rompe abstraccion | No | Si (acceso por indice) | No |

---

## LinkedList como Queue

`LinkedList` implementa tanto `List` como `Deque`, por lo que puede usarse como cola. Sin embargo, **`ArrayDeque` es preferida** en la mayoria de los casos.

### Cuando LinkedList es aceptable como Queue

```java
/**
 * LinkedList como Queue: cuando tiene sentido.
 */
public class LinkedListComoQueue {

    public static void main(String[] args) {
        // LinkedList como Queue FIFO
        Queue<String> cola = new LinkedList<>();
        cola.offer("A");
        cola.offer("B");
        cola.offer("C");

        while (!cola.isEmpty()) {
            System.out.println(cola.poll());
        }

        // Caso donde LinkedList puede ser preferida:
        // Cuando necesitas null como elemento valido
        Queue<String> colaNullable = new LinkedList<>();
        colaNullable.offer(null); // PERMITIDO en LinkedList
        colaNullable.offer("valor");

        // ArrayDeque NO permite null
        // Queue<String> ad = new ArrayDeque<>();
        // ad.offer(null); // NullPointerException!

        // Caso donde LinkedList es util: implementar cola con iterador
        // LinkedList permite eliminar elementos del medio con iterador en O(1)
        LinkedList<String> lista = new LinkedList<>(List.of("A", "B", "C", "D"));
        var it = lista.listIterator();
        while (it.hasNext()) {
            if (it.next().equals("B")) {
                it.remove(); // O(1) con LinkedList
            }
        }
    }
}
```

---

## Comparacion de rendimiento Big-O

| Operacion | ArrayDeque | PriorityQueue | LinkedList (como Queue) |
|-----------|:----------:|:-------------:|:---------------------:|
| `offer(e)` / `add(e)` | **O(1)** amort. | O(log n) | **O(1)** |
| `offerFirst(e)` | **O(1)** amort. | N/A | **O(1)** |
| `offerLast(e)` | **O(1)** amort. | N/A | **O(1)** |
| `poll()` | **O(1)** | O(log n) | **O(1)** |
| `pollFirst()` | **O(1)** | N/A | **O(1)** |
| `pollLast()` | **O(1)** | N/A | **O(1)** |
| `peek()` | **O(1)** | **O(1)** | **O(1)** |
| `contains(e)` | O(n) | O(n) | O(n) |
| `remove(Object)` | O(n) | O(n) | O(n) |
| `size()` | **O(1)** | **O(1)** | **O(1)** |
| Memoria por elemento | Baja (array) | Baja (array) | Alta (nodos) |
| Permite null | **No** | **No** | Si |

---

## Cuando usar cada implementacion

```mermaid
flowchart TD
    Start["Necesito una cola"] --> Prioridad{"Necesito orden<br/>por prioridad?"}

    Prioridad -->|Si| Concurrent{"Concurrente?"}
    Concurrent -->|No| PQ["PriorityQueue"]
    Concurrent -->|Si| PBQ["PriorityBlockingQueue"]

    Prioridad -->|No| Tipo{"Que tipo de cola?"}

    Tipo -->|FIFO simple| AD_FIFO["ArrayDeque<br/>(declarar como Queue)"]
    Tipo -->|LIFO (pila)| AD_LIFO["ArrayDeque<br/>(declarar como Deque, usar push/pop)"]
    Tipo -->|Doble extremo| AD_DEQUE["ArrayDeque<br/>(declarar como Deque)"]
    Tipo -->|Concurrente FIFO| CLQ["ConcurrentLinkedQueue"]
    Tipo -->|Concurrente con limite| LBQ["LinkedBlockingQueue"]

    style PQ fill:#e1bee7
    style AD_FIFO fill:#c8e6c9
    style AD_LIFO fill:#c8e6c9
    style AD_DEQUE fill:#c8e6c9
    style PBQ fill:#ffccbc
    style CLQ fill:#ffccbc
    style LBQ fill:#ffccbc
```

| Situacion | Implementacion |
|-----------|---------------|
| Cola FIFO general | `ArrayDeque` (como Queue) |
| Pila LIFO | `ArrayDeque` (como Deque, push/pop) |
| Cola de doble extremo | `ArrayDeque` (como Deque) |
| Cola con prioridad | `PriorityQueue` |
| Cola concurrente simple | `ConcurrentLinkedQueue` |
| Cola concurrente con limite | `LinkedBlockingQueue` |
| Cola con prioridad concurrente | `PriorityBlockingQueue` |
| Necesito null en la cola | `LinkedList` (unico caso valido) |

---

## Buenas practicas

### 1. Usar ArrayDeque en vez de Stack

```java
// INCORRECTO (legacy)
Stack<String> pila = new Stack<>();

// CORRECTO
Deque<String> pila = new ArrayDeque<>();
pila.push("elemento");
String tope = pila.pop();
```

### 2. Usar ArrayDeque en vez de LinkedList para colas

```java
// NO RECOMENDADO (mas overhead de memoria)
Queue<String> cola = new LinkedList<>();

// RECOMENDADO
Queue<String> cola = new ArrayDeque<>();
```

### 3. Declarar con la interfaz adecuada

```java
// Como cola FIFO: declarar como Queue
Queue<String> cola = new ArrayDeque<>();

// Como pila LIFO: declarar como Deque
Deque<String> pila = new ArrayDeque<>();

// Como cola de doble extremo: declarar como Deque
Deque<String> deque = new ArrayDeque<>();
```

### 4. Usar offer/poll/peek en vez de add/remove/element

```java
Queue<String> cola = new ArrayDeque<>();

// PREFERIDO: retorna null o false en caso de error
cola.offer("elemento");
String cabeza = cola.peek();   // null si vacia
String sacado = cola.poll();   // null si vacia

// EVITAR en la mayoria de casos: lanza excepcion
cola.add("elemento");
String cabeza2 = cola.element(); // NoSuchElementException si vacia
String sacado2 = cola.remove();  // NoSuchElementException si vacia
```

### 5. Especificar capacidad inicial si se conoce

```java
// Evita redimensionamientos del array circular
Deque<String> cola = new ArrayDeque<>(1000);
```

### 6. Usar PriorityQueue con Comparator explicito

```java
// Hacer la intencion clara con un Comparator
PriorityQueue<Tarea> cola = new PriorityQueue<>(
    Comparator.comparingInt(Tarea::prioridad)
              .thenComparing(Tarea::fechaCreacion)
);
```

---

## Errores comunes

### 1. Iterar PriorityQueue esperando orden

```java
PriorityQueue<Integer> pq = new PriorityQueue<>(List.of(5, 1, 3, 2, 4));

// INCORRECTO: la iteracion NO garantiza orden
for (int n : pq) {
    System.out.print(n + " "); // Puede ser: 1 2 3 5 4 (NO necesariamente ordenado)
}

// CORRECTO: usar poll para obtener en orden
while (!pq.isEmpty()) {
    System.out.print(pq.poll() + " "); // 1 2 3 4 5 (siempre ordenado)
}
```

### 2. Agregar null a ArrayDeque o PriorityQueue

```java
Deque<String> deque = new ArrayDeque<>();
deque.offer(null); // NullPointerException!

PriorityQueue<String> pq = new PriorityQueue<>();
pq.offer(null); // NullPointerException!

// Solucion: validar antes de agregar o usar LinkedList si null es necesario
```

### 3. Usar Stack en codigo nuevo

```java
// NUNCA usar Stack (legacy, sincronizado innecesariamente)
Stack<String> stack = new Stack<>();

// SIEMPRE usar ArrayDeque
Deque<String> pila = new ArrayDeque<>();
```

### 4. Confundir la direccion de push/pop en ArrayDeque

```java
Deque<Integer> pila = new ArrayDeque<>();
pila.push(1); // Agrega al INICIO (addFirst)
pila.push(2);
pila.push(3);

// toString muestra: [3, 2, 1]
// push/pop operan en el INICIO (First)
System.out.println(pila.pop()); // 3 (removeFirst)
```

### 5. Modificar prioridad sin re-insertar en PriorityQueue

```java
// PriorityQueue NO detecta cambios en el objeto despues de insertar
class Tarea {
    int prioridad;
    // ...
}

PriorityQueue<Tarea> pq = new PriorityQueue<>(Comparator.comparingInt(t -> t.prioridad));
Tarea t = new Tarea();
t.prioridad = 5;
pq.offer(t);

t.prioridad = 1; // Cambiar prioridad NO re-ordena la cola

// SOLUCION: remover y re-insertar
pq.remove(t);
t.prioridad = 1;
pq.offer(t);
```

---

## Ejemplos empresariales

### Sistema de procesamiento de tareas con prioridad

```java
import java.time.LocalDateTime;
import java.util.*;

/**
 * Ejemplo empresarial: Sistema de procesamiento de tareas
 * con multiples niveles de prioridad.
 */
public class SistemaTareas {

    public enum Severidad {
        CRITICA(1), ALTA(2), MEDIA(3), BAJA(4);

        private final int nivel;

        Severidad(int nivel) {
            this.nivel = nivel;
        }

        public int getNivel() {
            return nivel;
        }
    }

    public record Tarea(
        String id,
        String titulo,
        Severidad severidad,
        LocalDateTime creada,
        String asignadoA
    ) {}

    private final PriorityQueue<Tarea> colaPendientes;
    private final Deque<Tarea> historialProcesadas;
    private final Map<String, Integer> contadorPorSeveridad;

    public SistemaTareas() {
        // Ordenar por severidad (menor nivel = mas urgente), luego por fecha de creacion
        this.colaPendientes = new PriorityQueue<>(
            Comparator.comparingInt((Tarea t) -> t.severidad().getNivel())
                      .thenComparing(Tarea::creada)
        );
        this.historialProcesadas = new ArrayDeque<>();
        this.contadorPorSeveridad = new EnumMap<>(Severidad.class);
    }

    /**
     * Agrega una tarea a la cola de pendientes.
     */
    public void agregarTarea(Tarea tarea) {
        colaPendientes.offer(tarea);
        System.out.println("[+] Tarea agregada: [%s] %s".formatted(tarea.severidad(), tarea.titulo()));
    }

    /**
     * Procesa la siguiente tarea de mayor prioridad.
     */
    public Optional<Tarea> procesarSiguiente() {
        Tarea tarea = colaPendientes.poll();
        if (tarea == null) {
            return Optional.empty();
        }

        historialProcesadas.push(tarea); // Agrega al inicio del historial
        contadorPorSeveridad.merge(tarea.severidad().name(), 1, Integer::sum);

        System.out.println("[*] Procesada: [%s] %s (asignada a %s)".formatted(
            tarea.severidad(), tarea.titulo(), tarea.asignadoA()
        ));
        return Optional.of(tarea);
    }

    /**
     * Obtiene las ultimas N tareas procesadas.
     */
    public List<Tarea> ultimasProcesadas(int n) {
        List<Tarea> ultimas = new ArrayList<>();
        var it = historialProcesadas.iterator();
        int count = 0;
        while (it.hasNext() && count < n) {
            ultimas.add(it.next());
            count++;
        }
        return ultimas;
    }

    /**
     * Procesa todas las tareas de una severidad especifica.
     */
    public int procesarPorSeveridad(Severidad severidad) {
        int procesadas = 0;
        // Necesitamos una cola temporal porque no podemos iterar y modificar PriorityQueue
        PriorityQueue<Tarea> noCoinciden = new PriorityQueue<>(colaPendientes.comparator());

        while (!colaPendientes.isEmpty()) {
            Tarea t = colaPendientes.poll();
            if (t.severidad() == severidad) {
                historialProcesadas.push(t);
                contadorPorSeveridad.merge(severidad.name(), 1, Integer::sum);
                procesadas++;
            } else {
                noCoinciden.offer(t);
            }
        }

        // Re-insertar las que no coincidieron
        colaPendientes.addAll(noCoinciden);
        return procesadas;
    }

    public int pendientes() {
        return colaPendientes.size();
    }

    public static void main(String[] args) {
        var sistema = new SistemaTareas();

        // Agregar tareas en orden aleatorio
        sistema.agregarTarea(new Tarea("T001", "Actualizar dependencias", Severidad.BAJA,
            LocalDateTime.now().minusHours(2), "Diana"));
        sistema.agregarTarea(new Tarea("T002", "Servidor caido", Severidad.CRITICA,
            LocalDateTime.now().minusMinutes(5), "Carlos"));
        sistema.agregarTarea(new Tarea("T003", "Bug en login", Severidad.ALTA,
            LocalDateTime.now().minusHours(1), "Ana"));
        sistema.agregarTarea(new Tarea("T004", "Memory leak", Severidad.CRITICA,
            LocalDateTime.now().minusMinutes(30), "Elena"));
        sistema.agregarTarea(new Tarea("T005", "Mejorar UI", Severidad.MEDIA,
            LocalDateTime.now().minusHours(3), "Fernando"));

        System.out.println("\n--- Procesando tareas por prioridad ---");
        // Las criticas se procesan primero, luego altas, etc.
        while (sistema.pendientes() > 0) {
            sistema.procesarSiguiente();
        }

        System.out.println("\n--- Ultimas 3 procesadas ---");
        sistema.ultimasProcesadas(3).forEach(t ->
            System.out.println("  [%s] %s".formatted(t.severidad(), t.titulo()))
        );
    }
}
```

### Buffer circular para logs

```java
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.*;

/**
 * Ejemplo empresarial: Buffer circular de logs usando ArrayDeque.
 * Mantiene los ultimos N mensajes de log en memoria.
 */
public class BufferCircularLogs {

    public enum NivelLog {
        DEBUG, INFO, WARN, ERROR, FATAL
    }

    public record EntradaLog(
        LocalDateTime timestamp,
        NivelLog nivel,
        String origen,
        String mensaje
    ) {
        private static final DateTimeFormatter FMT = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss.SSS");

        @Override
        public String toString() {
            return "[%s] [%s] [%s] %s".formatted(
                timestamp.format(FMT), nivel, origen, mensaje
            );
        }
    }

    private final int capacidadMaxima;
    private final Deque<EntradaLog> buffer;

    public BufferCircularLogs(int capacidadMaxima) {
        this.capacidadMaxima = capacidadMaxima;
        this.buffer = new ArrayDeque<>(capacidadMaxima);
    }

    /**
     * Agrega una entrada de log. Si el buffer esta lleno,
     * elimina la entrada mas antigua.
     */
    public void log(NivelLog nivel, String origen, String mensaje) {
        if (buffer.size() >= capacidadMaxima) {
            buffer.pollFirst(); // Eliminar la mas antigua
        }
        buffer.offerLast(new EntradaLog(LocalDateTime.now(), nivel, origen, mensaje));
    }

    /**
     * Obtiene las ultimas N entradas.
     */
    public List<EntradaLog> ultimasEntradas(int n) {
        List<EntradaLog> resultado = new ArrayList<>();
        var it = buffer.descendingIterator(); // Desde la mas reciente
        int count = 0;
        while (it.hasNext() && count < n) {
            resultado.add(it.next());
            count++;
        }
        return resultado;
    }

    /**
     * Obtiene entradas filtradas por nivel.
     */
    public List<EntradaLog> filtrarPorNivel(NivelLog nivel) {
        return buffer.stream()
            .filter(e -> e.nivel() == nivel)
            .toList();
    }

    /**
     * Obtiene entradas filtradas por nivel minimo (WARN muestra WARN, ERROR y FATAL).
     */
    public List<EntradaLog> filtrarPorNivelMinimo(NivelLog nivelMinimo) {
        return buffer.stream()
            .filter(e -> e.nivel().ordinal() >= nivelMinimo.ordinal())
            .toList();
    }

    /**
     * Busca entradas que contengan un texto en el mensaje.
     */
    public List<EntradaLog> buscar(String texto) {
        return buffer.stream()
            .filter(e -> e.mensaje().toLowerCase().contains(texto.toLowerCase()))
            .toList();
    }

    /**
     * Estadisticas del buffer.
     */
    public Map<NivelLog, Long> estadisticas() {
        Map<NivelLog, Long> stats = new EnumMap<>(NivelLog.class);
        for (NivelLog nivel : NivelLog.values()) {
            stats.put(nivel, 0L);
        }
        buffer.forEach(e -> stats.merge(e.nivel(), 1L, Long::sum));
        return stats;
    }

    public static void main(String[] args) {
        var logs = new BufferCircularLogs(100); // Maximo 100 entradas

        // Simular logs
        logs.log(NivelLog.INFO, "App", "Aplicacion iniciada");
        logs.log(NivelLog.DEBUG, "DB", "Conexion establecida a PostgreSQL");
        logs.log(NivelLog.INFO, "API", "Servidor escuchando en puerto 8080");
        logs.log(NivelLog.WARN, "Auth", "Intento de login fallido para usuario admin");
        logs.log(NivelLog.ERROR, "DB", "Timeout en consulta SELECT * FROM users");
        logs.log(NivelLog.INFO, "API", "Request GET /api/users - 200 OK (45ms)");
        logs.log(NivelLog.WARN, "Memory", "Uso de heap al 85%");
        logs.log(NivelLog.FATAL, "DB", "Conexion a base de datos perdida");

        // Ultimas 3 entradas
        System.out.println("=== Ultimas 3 entradas ===");
        logs.ultimasEntradas(3).forEach(System.out::println);

        // Solo errores y superiores
        System.out.println("\n=== Errores y superiores ===");
        logs.filtrarPorNivelMinimo(NivelLog.ERROR).forEach(System.out::println);

        // Buscar
        System.out.println("\n=== Buscar 'DB' ===");
        logs.buscar("DB").forEach(System.out::println);

        // Estadisticas
        System.out.println("\n=== Estadisticas ===");
        logs.estadisticas().forEach((nivel, count) ->
            System.out.println("  %s: %d".formatted(nivel, count))
        );
    }
}
```

### BFS con ArrayDeque

```java
import java.util.*;

/**
 * Ejemplo algoritmico: BFS (Breadth-First Search) usando ArrayDeque como cola.
 * Patron comun en algoritmos de grafos.
 */
public class BFSConArrayDeque {

    /**
     * Encuentra el camino mas corto entre dos nodos usando BFS.
     */
    public static List<String> caminoMasCorto(
            Map<String, List<String>> grafo, String origen, String destino) {

        if (!grafo.containsKey(origen) || !grafo.containsKey(destino)) {
            return List.of();
        }

        Queue<List<String>> cola = new ArrayDeque<>();
        Set<String> visitados = new HashSet<>();

        cola.offer(List.of(origen));
        visitados.add(origen);

        while (!cola.isEmpty()) {
            List<String> camino = cola.poll();
            String nodoActual = camino.getLast(); // Java 21

            if (nodoActual.equals(destino)) {
                return camino; // Camino encontrado
            }

            for (String vecino : grafo.getOrDefault(nodoActual, List.of())) {
                if (!visitados.contains(vecino)) {
                    visitados.add(vecino);
                    List<String> nuevoCamino = new ArrayList<>(camino);
                    nuevoCamino.add(vecino);
                    cola.offer(nuevoCamino);
                }
            }
        }

        return List.of(); // No hay camino
    }

    public static void main(String[] args) {
        // Grafo de ejemplo (ciudades conectadas)
        Map<String, List<String>> grafo = Map.of(
            "Madrid", List.of("Barcelona", "Valencia", "Sevilla"),
            "Barcelona", List.of("Madrid", "Zaragoza"),
            "Valencia", List.of("Madrid", "Barcelona"),
            "Sevilla", List.of("Madrid", "Malaga"),
            "Zaragoza", List.of("Barcelona", "Bilbao"),
            "Malaga", List.of("Sevilla"),
            "Bilbao", List.of("Zaragoza")
        );

        List<String> ruta = caminoMasCorto(grafo, "Madrid", "Bilbao");
        System.out.println("Ruta mas corta Madrid -> Bilbao: " + ruta);
        // [Madrid, Barcelona, Zaragoza, Bilbao]
    }
}
```

---

## Checklist final

- [ ] Uso `ArrayDeque` como implementacion por defecto para colas y pilas
- [ ] Nunca uso `Stack` en codigo nuevo
- [ ] Uso `PriorityQueue` cuando necesito orden por prioridad
- [ ] Se que iterar una `PriorityQueue` NO garantiza orden
- [ ] Declaro como `Queue<>` para colas FIFO y como `Deque<>` para pilas/deques
- [ ] Uso `offer/poll/peek` en vez de `add/remove/element`
- [ ] Se que `ArrayDeque` y `PriorityQueue` no permiten null
- [ ] Uso `Comparator` explicito con `PriorityQueue` para claridad
- [ ] Conozco el patron Top-K con `PriorityQueue`
- [ ] Se que `push/pop` en `ArrayDeque` operan en el inicio (First)

---

## Ejercicios propuestos

### Ejercicio 1: Simulador de impresora
Implementa un simulador de cola de impresion con prioridades. Los trabajos de impresion tienen: nombre, paginas, prioridad (urgente, normal, baja). Procesa los trabajos por prioridad.

### Ejercicio 2: Verificador de parentesis
Usa un `Deque` como pila para verificar si una expresion tiene parentesis `()`, corchetes `[]` y llaves `{}` balanceados.

### Ejercicio 3: Ventana deslizante
Implementa el algoritmo de "maximo en ventana deslizante": dado un array y un tamano de ventana k, encuentra el maximo en cada ventana. Usa un `Deque` para lograr O(n).

### Ejercicio 4: Sistema de deshacer/rehacer
Implementa un sistema de undo/redo para un editor de texto simple usando dos `Deque` (pila de deshacer y pila de rehacer).

### Ejercicio 5: Planificador de procesos
Simula un planificador Round-Robin usando una cola. Cada proceso tiene un nombre y un tiempo restante. En cada turno, el proceso de la cabeza ejecuta por un quantum de tiempo y, si no termina, vuelve al final de la cola.

---

## Preguntas frecuentes

### Cual es la diferencia entre Queue y Deque?
`Queue` es una cola simple (FIFO) con operaciones en la cabeza. `Deque` extiende `Queue` y permite operaciones en ambos extremos (cabeza y cola), pudiendo funcionar como cola FIFO o pila LIFO.

### Por que ArrayDeque no permite null?
Porque `poll()` y `peek()` usan `null` como indicador de "cola vacia". Si se permitiera `null` como elemento, seria imposible distinguir entre "la cola esta vacia" y "el elemento es null".

### PriorityQueue es un heap minimo o maximo?
Por defecto es un **min-heap** (el menor elemento tiene mayor prioridad). Para crear un max-heap, usar `new PriorityQueue<>(Comparator.reverseOrder())`.

### Como hago una cola thread-safe?
Usar `ConcurrentLinkedQueue` para cola no bloqueante, `LinkedBlockingQueue` para cola bloqueante con limite, o `PriorityBlockingQueue` para cola con prioridad bloqueante. Todas estan en `java.util.concurrent`.

### Puedo ordenar un ArrayDeque?
No directamente. `ArrayDeque` no tiene metodo `sort()`. Para ordenar, convierte a `List`, ordena, y crea un nuevo `ArrayDeque`:
```java
List<Integer> lista = new ArrayList<>(deque);
Collections.sort(lista);
Deque<Integer> ordenada = new ArrayDeque<>(lista);
```

---

## Preguntas de entrevista

1. **Cual es la diferencia entre offer/poll/peek y add/remove/element en Queue?**
   - `offer/poll/peek` retornan valores especiales (false/null) cuando la operacion no es posible. `add/remove/element` lanzan excepciones. Se prefieren los primeros en la mayoria de los casos.

2. **Por que se recomienda ArrayDeque sobre Stack y LinkedList?**
   - `Stack` es legacy y sincronizado innecesariamente. `LinkedList` tiene mayor overhead de memoria (nodos con punteros). `ArrayDeque` usa un array circular eficiente con mejor localidad de cache.

3. **Como funciona internamente PriorityQueue?**
   - Usa un heap binario implementado con un array. El elemento minimo siempre esta en la posicion 0. `offer` sube el elemento (sift-up, O(log n)). `poll` elimina la raiz y reestructura (sift-down, O(log n)).

4. **La iteracion de PriorityQueue esta ordenada?**
   - No. Solo `peek()` y `poll()` garantizan retornar el elemento de mayor prioridad. Para iterar en orden, hay que usar `poll()` repetidamente.

5. **Como implementarias una cola circular de tamano fijo?**
   - Usando `ArrayDeque` y verificando el tamano antes de insertar: si `size() >= max`, hacer `pollFirst()` antes de `offerLast()`.

6. **Que diferencia hay entre ArrayDeque y LinkedList como implementaciones de Deque?**
   - `ArrayDeque` usa array circular (mejor rendimiento, menos memoria, mejor cache locality). `LinkedList` usa nodos enlazados (permite null, consume mas memoria por nodo). `ArrayDeque` es preferida en la gran mayoria de los casos.

---

## Enlaces oficiales

- [Queue - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Queue.html)
- [Deque - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Deque.html)
- [PriorityQueue - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/PriorityQueue.html)
- [ArrayDeque - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayDeque.html)
- [The Queue Interface - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/collections/interfaces/queue.html)
- [The Deque Interface - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/collections/interfaces/deque.html)
