# 04 - Colecciones en Java

## Indice del modulo

Este modulo cubre el **Java Collections Framework** de forma exhaustiva, desde los fundamentos hasta patrones avanzados de uso empresarial. Todos los ejemplos estan basados en **Java 21**.

---

## Contenido

| # | Documento | Descripcion |
|---|-----------|-------------|
| 01 | [Collection Framework](./01-collection-framework.md) | Vision general, jerarquia, Iterable, Iterator |
| 02 | [List](./02-list.md) | ArrayList, LinkedList, Vector, Stack, List.of() |
| 03 | [Set](./03-set.md) | HashSet, LinkedHashSet, TreeSet, EnumSet |
| 04 | [Map](./04-map.md) | HashMap, LinkedHashMap, TreeMap, ConcurrentHashMap, EnumMap |
| 05 | [Queue y Deque](./05-queue.md) | Queue, Deque, PriorityQueue, ArrayDeque |
| 06 | [Utilidades de Collections](./06-collections-utility.md) | Clase Collections, Arrays, conversiones |
| 07 | [Comparable y Comparator](./07-comparable-comparator.md) | Ordenamiento natural, Comparator.comparing(), encadenamiento |

---

## Diagrama general del Collections Framework

```mermaid
graph TD
    subgraph "Interfaces principales"
        Iterable["Iterable&lt;E&gt;"]
        Collection["Collection&lt;E&gt;"]
        List["List&lt;E&gt;"]
        Set["Set&lt;E&gt;"]
        Queue["Queue&lt;E&gt;"]
        Deque["Deque&lt;E&gt;"]
        SortedSet["SortedSet&lt;E&gt;"]
        NavigableSet["NavigableSet&lt;E&gt;"]
        Map["Map&lt;K,V&gt;"]
        SortedMap["SortedMap&lt;K,V&gt;"]
        NavigableMap["NavigableMap&lt;K,V&gt;"]
    end

    subgraph "Implementaciones de List"
        ArrayList["ArrayList"]
        LinkedList["LinkedList"]
        Vector["Vector"]
        Stack["Stack"]
        CopyOnWriteArrayList["CopyOnWriteArrayList"]
    end

    subgraph "Implementaciones de Set"
        HashSet["HashSet"]
        LinkedHashSet["LinkedHashSet"]
        TreeSet["TreeSet"]
        EnumSet["EnumSet"]
        CopyOnWriteArraySet["CopyOnWriteArraySet"]
    end

    subgraph "Implementaciones de Queue / Deque"
        PriorityQueue["PriorityQueue"]
        ArrayDeque["ArrayDeque"]
        LinkedListQ["LinkedList (como Queue)"]
    end

    subgraph "Implementaciones de Map"
        HashMap["HashMap"]
        LinkedHashMap["LinkedHashMap"]
        TreeMap["TreeMap"]
        ConcurrentHashMap["ConcurrentHashMap"]
        EnumMap["EnumMap"]
        Hashtable["Hashtable"]
        WeakHashMap["WeakHashMap"]
    end

    Iterable --> Collection
    Collection --> List
    Collection --> Set
    Collection --> Queue
    Queue --> Deque

    Set --> SortedSet
    SortedSet --> NavigableSet

    Map --> SortedMap
    SortedMap --> NavigableMap

    List --> ArrayList
    List --> LinkedList
    List --> Vector
    Vector --> Stack
    List --> CopyOnWriteArrayList

    Set --> HashSet
    HashSet --> LinkedHashSet
    NavigableSet --> TreeSet
    Set --> EnumSet
    Set --> CopyOnWriteArraySet

    Queue --> PriorityQueue
    Deque --> ArrayDeque
    Deque --> LinkedListQ

    Map --> HashMap
    HashMap --> LinkedHashMap
    NavigableMap --> TreeMap
    Map --> ConcurrentHashMap
    Map --> EnumMap
    Map --> Hashtable
    Map --> WeakHashMap

    style Iterable fill:#e1f5fe
    style Collection fill:#e1f5fe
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

---

## Diagrama de decision: cual coleccion usar

```mermaid
flowchart TD
    Start["Necesito almacenar datos"] --> KV{"Necesito pares clave-valor?"}

    KV -->|Si| OrderMap{"Necesito orden?"}
    OrderMap -->|No| HashMap_R["HashMap"]
    OrderMap -->|Insercion| LinkedHashMap_R["LinkedHashMap"]
    OrderMap -->|Natural/Comparador| TreeMap_R["TreeMap"]
    KV -->|Si, concurrente| ConcurrentHashMap_R["ConcurrentHashMap"]

    KV -->|No| Duplicates{"Permite duplicados?"}

    Duplicates -->|Si| AccessPattern{"Patron de acceso?"}
    AccessPattern -->|Indice aleatorio| ArrayList_R["ArrayList"]
    AccessPattern -->|Inserciones/eliminaciones frecuentes| LinkedList_R["LinkedList"]
    AccessPattern -->|FIFO| ArrayDeque_R["ArrayDeque"]
    AccessPattern -->|Prioridad| PriorityQueue_R["PriorityQueue"]

    Duplicates -->|No| OrderSet{"Necesito orden?"}
    OrderSet -->|No| HashSet_R["HashSet"]
    OrderSet -->|Insercion| LinkedHashSet_R["LinkedHashSet"]
    OrderSet -->|Natural/Comparador| TreeSet_R["TreeSet"]

    style Start fill:#e3f2fd
    style HashMap_R fill:#ffccbc
    style LinkedHashMap_R fill:#ffccbc
    style TreeMap_R fill:#ffccbc
    style ConcurrentHashMap_R fill:#ffccbc
    style ArrayList_R fill:#c8e6c9
    style LinkedList_R fill:#c8e6c9
    style ArrayDeque_R fill:#f3e5f5
    style PriorityQueue_R fill:#f3e5f5
    style HashSet_R fill:#fff9c4
    style LinkedHashSet_R fill:#fff9c4
    style TreeSet_R fill:#fff9c4
```

---

## Tabla resumen de complejidad Big-O

| Coleccion | get/contains | add/put | remove | Iteracion ordenada |
|-----------|:------------:|:-------:|:------:|:------------------:|
| ArrayList | O(1) indice / O(n) busqueda | O(1) amortizado | O(n) | No garantizada |
| LinkedList | O(n) | O(1) extremos | O(1) con iterador | No garantizada |
| HashSet | O(1) | O(1) | O(1) | No |
| LinkedHashSet | O(1) | O(1) | O(1) | Insercion |
| TreeSet | O(log n) | O(log n) | O(log n) | Natural/Comparador |
| HashMap | O(1) | O(1) | O(1) | No |
| LinkedHashMap | O(1) | O(1) | O(1) | Insercion |
| TreeMap | O(log n) | O(log n) | O(log n) | Natural/Comparador |
| PriorityQueue | O(n) contains / O(1) peek | O(log n) | O(log n) | Por prioridad |
| ArrayDeque | O(n) | O(1) amortizado | O(n) / O(1) extremos | No |

---

## Requisitos previos

- Java 21 (LTS)
- Conocimiento de generics (`<T>`, `<K, V>`)
- Fundamentos de Programacion Orientada a Objetos
- Conocimiento basico de `equals()` y `hashCode()`

---

## Como estudiar este modulo

1. Leer los documentos en orden numerico
2. Ejecutar cada ejemplo de codigo
3. Completar los ejercicios propuestos
4. Revisar las preguntas frecuentes y errores de entrevista
5. Consultar los enlaces oficiales para profundizar

---

## Enlaces oficiales

- [Java Collections Framework - Oracle](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/package-summary.html)
- [The Collections Framework - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/collections/index.html)
- [JEP 431: Sequenced Collections (Java 21)](https://openjdk.org/jeps/431)

---

> **Nota:** Este modulo forma parte de un curso completo de Java. Cada documento es autocontenido pero se recomienda el estudio secuencial.
