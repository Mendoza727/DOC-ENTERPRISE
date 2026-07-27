# 04 - Map: Pares Clave-Valor

## Tabla de contenidos

1. [Introduccion](#introduccion)
2. [Interfaz Map](#interfaz-map)
3. [HashMap](#hashmap)
4. [LinkedHashMap](#linkedhashmap)
5. [TreeMap](#treemap)
6. [ConcurrentHashMap](#concurrenthashmap)
7. [EnumMap](#enummap)
8. [Mapas inmutables: Map.of() y Map.copyOf()](#mapas-inmutables)
9. [Metodos avanzados: computeIfAbsent, merge y mas](#metodos-avanzados)
10. [Comparacion de rendimiento Big-O](#comparacion-de-rendimiento-big-o)
11. [Cuando usar cada implementacion](#cuando-usar-cada-implementacion)
12. [Buenas practicas](#buenas-practicas)
13. [Errores comunes](#errores-comunes)
14. [Ejemplos empresariales](#ejemplos-empresariales)
15. [Checklist final](#checklist-final)
16. [Ejercicios propuestos](#ejercicios-propuestos)
17. [Preguntas frecuentes](#preguntas-frecuentes)
18. [Preguntas de entrevista](#preguntas-de-entrevista)
19. [Enlaces oficiales](#enlaces-oficiales)

---

## Introduccion

La interfaz `Map<K, V>` representa una estructura de datos que almacena **pares clave-valor**. Cada clave es unica y se mapea exactamente a un valor. `Map` **no extiende** `Collection`, pero es parte fundamental del Java Collections Framework.

Los Maps son la estructura de datos mas utilizada junto con las listas en aplicaciones empresariales Java.

```mermaid
graph TD
    Map["Map&lt;K,V&gt;"]
    SequencedMap["SequencedMap&lt;K,V&gt;<br/>(Java 21)"]
    SortedMap["SortedMap&lt;K,V&gt;"]
    NavigableMap["NavigableMap&lt;K,V&gt;"]

    HashMap["HashMap&lt;K,V&gt;"]
    LinkedHashMap["LinkedHashMap&lt;K,V&gt;"]
    TreeMap["TreeMap&lt;K,V&gt;"]
    ConcurrentHashMap["ConcurrentHashMap&lt;K,V&gt;"]
    EnumMap["EnumMap&lt;K,V&gt;"]
    Hashtable["Hashtable&lt;K,V&gt;<br/>(legacy)"]
    WeakHashMap["WeakHashMap&lt;K,V&gt;"]
    IdentityHashMap["IdentityHashMap&lt;K,V&gt;"]

    Map --> SequencedMap
    SequencedMap --> SortedMap
    SortedMap --> NavigableMap

    Map --> HashMap
    SequencedMap --> LinkedHashMap
    HashMap --> LinkedHashMap
    NavigableMap --> TreeMap
    Map --> ConcurrentHashMap
    Map --> EnumMap
    Map --> Hashtable
    Map --> WeakHashMap
    Map --> IdentityHashMap

    style Map fill:#ffccbc
    style SequencedMap fill:#ffab91
    style SortedMap fill:#ffccbc
    style NavigableMap fill:#ffccbc
    style HashMap fill:#ffe0b2
    style LinkedHashMap fill:#ffe0b2
    style TreeMap fill:#ffe0b2
    style ConcurrentHashMap fill:#ffe0b2
    style EnumMap fill:#ffe0b2
    style Hashtable fill:#ffcc80
```

---

## Interfaz Map

### Metodos principales

| Metodo | Descripcion | Retorno |
|--------|-------------|---------|
| `put(K key, V value)` | Inserta o reemplaza | Valor anterior (o null) |
| `get(Object key)` | Obtiene por clave | Valor (o null) |
| `getOrDefault(Object key, V defaultValue)` | Obtiene con valor por defecto | Valor o default |
| `containsKey(Object key)` | Verifica si existe la clave | `boolean` |
| `containsValue(Object value)` | Verifica si existe el valor | `boolean` |
| `remove(Object key)` | Elimina por clave | Valor eliminado (o null) |
| `remove(Object key, Object value)` | Elimina si clave y valor coinciden | `boolean` |
| `replace(K key, V value)` | Reemplaza si la clave existe | Valor anterior |
| `replace(K key, V oldValue, V newValue)` | Reemplaza si clave y valor coinciden | `boolean` |
| `putIfAbsent(K key, V value)` | Inserta solo si la clave no existe | Valor existente o null |
| `size()` | Numero de pares | `int` |
| `isEmpty()` | Si el mapa esta vacio | `boolean` |
| `clear()` | Elimina todos los pares | `void` |
| `keySet()` | Vista de todas las claves | `Set<K>` |
| `values()` | Vista de todos los valores | `Collection<V>` |
| `entrySet()` | Vista de todos los pares | `Set<Map.Entry<K,V>>` |
| `forEach(BiConsumer)` | Itera sobre todos los pares | `void` |

### Map.Entry

Cada par clave-valor en un Map esta representado por un `Map.Entry<K,V>`.

```java
/**
 * Operaciones basicas con Map y Map.Entry.
 */
public class MapBasico {

    public static void main(String[] args) {
        Map<String, Integer> edades = new HashMap<>();

        // Insertar
        edades.put("Ana", 30);
        edades.put("Carlos", 25);
        edades.put("Diana", 35);

        // Obtener
        int edadAna = edades.get("Ana"); // 30
        int edadDesconocido = edades.getOrDefault("Zara", -1); // -1

        // Verificar
        boolean tieneCarlos = edades.containsKey("Carlos"); // true
        boolean tieneEdad40 = edades.containsValue(40); // false

        // Reemplazar
        edades.put("Ana", 31); // Sobreescribe el valor anterior
        edades.replace("Carlos", 26); // Solo si la clave existe
        edades.replace("Diana", 35, 36); // Solo si clave=Diana y valor=35

        // putIfAbsent: no sobreescribe si la clave ya existe
        edades.putIfAbsent("Ana", 99); // No hace nada (Ana ya existe con valor 31)
        edades.putIfAbsent("Elena", 28); // Inserta (Elena no existia)

        // Eliminar
        edades.remove("Diana"); // Elimina Diana
        edades.remove("Carlos", 99); // No elimina (valor no coincide)

        // Iterar - Forma 1: forEach con lambda
        edades.forEach((nombre, edad) ->
            System.out.println(nombre + " tiene " + edad + " anos")
        );

        // Iterar - Forma 2: entrySet
        for (Map.Entry<String, Integer> entry : edades.entrySet()) {
            System.out.println(entry.getKey() + " -> " + entry.getValue());
        }

        // Iterar - Forma 3: keySet (solo claves)
        for (String nombre : edades.keySet()) {
            System.out.println(nombre);
        }

        // Iterar - Forma 4: values (solo valores)
        for (int edad : edades.values()) {
            System.out.println(edad);
        }

        // Vistas: keySet(), values() y entrySet() son VISTAS del mapa
        // Modificar la vista modifica el mapa y viceversa
        edades.keySet().remove("Ana"); // Elimina la entrada "Ana" del mapa
    }
}
```

---

## HashMap

### Que es

`HashMap` es la implementacion mas usada de `Map`. Usa una **tabla hash** con un array de buckets. En caso de colision, usa una lista enlazada que se convierte en un arbol rojo-negro cuando hay muchas colisiones (8+ elementos en el mismo bucket, desde Java 8).

### Estructura interna

```mermaid
graph TD
    subgraph "HashMap: tabla de buckets"
        B0["Bucket[0]: null"]
        B1["Bucket[1]: Ana->30"]
        B2["Bucket[2]: null"]
        B3["Bucket[3]: Carlos->25 --> Diana->35"]
        B4["Bucket[4]: Elena->28"]
        B5["Bucket[5]: null"]
        Bn["Bucket[n]: ..."]
    end

    subgraph "Cuando hay 8+ colisiones en un bucket"
        Tree["Arbol rojo-negro<br/>(busqueda O(log n)<br/>en vez de O(n))"]
    end

    B3 -.->|"8+ colisiones"| Tree

    style B0 fill:#f5f5f5
    style B2 fill:#f5f5f5
    style B5 fill:#f5f5f5
    style Tree fill:#ffccbc
```

### Proceso de insercion (put)

```mermaid
flowchart TD
    A["put(key, value)"] --> B["Calcular hashCode de key"]
    B --> C["Calcular indice del bucket<br/>index = hash & (n-1)"]
    C --> D{"Bucket vacio?"}
    D -->|Si| E["Crear nuevo nodo"]
    D -->|No| F{"Clave ya existe?<br/>(equals)"}
    F -->|Si| G["Reemplazar valor"]
    F -->|No| H["Agregar al bucket<br/>(lista o arbol)"]
    H --> I{"Colisiones >= 8?"}
    I -->|Si| J["Convertir lista a arbol"]
    I -->|No| K["Mantener como lista"]
    E --> L{"size > threshold?"}
    G --> L
    H --> L
    L -->|Si| M["Redimensionar tabla<br/>(duplicar capacidad)"]
    L -->|No| N["Fin"]

    style A fill:#e1f5fe
    style M fill:#ffccbc
```

### Caracteristicas

| Propiedad | Valor |
|-----------|-------|
| Estructura interna | Array de buckets (Node[]) |
| Capacidad inicial | 16 |
| Factor de carga | 0.75 |
| Threshold (umbral) | capacidad * factor_carga |
| Crecimiento | x2 al superar el umbral |
| Permite null key | Si (una sola) |
| Permite null value | Si (multiples) |
| Orden | **No garantizado** |
| Thread-safe | No |
| get/put/remove | **O(1)** promedio, O(log n) peor caso (arbol) |

### Ejemplo completo

```java
/**
 * HashMap: operaciones y comportamiento detallado.
 */
public class HashMapDetallado {

    public static void main(String[] args) {
        // Crear con capacidad inicial y factor de carga
        Map<String, Double> precios = new HashMap<>(32, 0.75f);

        // Agregar elementos
        precios.put("Laptop", 899.99);
        precios.put("Monitor", 349.99);
        precios.put("Teclado", 79.99);
        precios.put("Raton", 29.99);

        // put retorna el valor anterior (o null si no existia)
        Double anterior = precios.put("Laptop", 949.99); // Retorna 899.99

        // getOrDefault
        double precioTablet = precios.getOrDefault("Tablet", 0.0); // 0.0

        // putIfAbsent - no sobreescribe
        precios.putIfAbsent("Laptop", 1000.0); // No hace nada, Laptop ya existe
        precios.putIfAbsent("Webcam", 59.99); // Inserta Webcam

        // Null como clave (solo un null permitido)
        precios.put(null, 0.0); // Clave null con valor 0.0
        Double valorNull = precios.get(null); // 0.0

        // Tamano y verificaciones
        System.out.println("Tamano: " + precios.size());
        System.out.println("Contiene Laptop? " + precios.containsKey("Laptop"));
        System.out.println("Contiene precio 29.99? " + precios.containsValue(29.99));

        // Iterar con entrySet (mas eficiente que keySet + get)
        for (var entry : precios.entrySet()) {
            System.out.println("%s: $%.2f".formatted(entry.getKey(), entry.getValue()));
        }

        // Stream sobre entries
        precios.entrySet().stream()
            .filter(e -> e.getKey() != null) // Excluir null key
            .filter(e -> e.getValue() > 100)
            .sorted(Map.Entry.comparingByValue(Comparator.reverseOrder()))
            .forEach(e -> System.out.println("Caro: %s ($%.2f)".formatted(e.getKey(), e.getValue())));
    }
}
```

---

## LinkedHashMap

### Que es

`LinkedHashMap` extiende `HashMap` y mantiene una **lista doblemente enlazada** entre las entradas, preservando el **orden de insercion** (o el **orden de acceso** si se configura).

### Caracteristicas

| Propiedad | Valor |
|-----------|-------|
| Estructura interna | HashMap + lista doblemente enlazada |
| Orden | **Insercion** (defecto) o **acceso** (configurable) |
| Permite null key/value | Si |
| Thread-safe | No |
| Rendimiento | Ligeramente inferior a HashMap (por la lista) |
| Memoria | Mayor que HashMap (punteros adicionales) |

### Ejemplo

```java
/**
 * LinkedHashMap: Map con orden de insercion.
 */
public class LinkedHashMapDemo {

    public static void main(String[] args) {
        // Orden de insercion (por defecto)
        Map<String, Integer> insercion = new LinkedHashMap<>();
        insercion.put("Tercero", 3);
        insercion.put("Primero", 1);
        insercion.put("Segundo", 2);

        System.out.println("Orden de insercion:");
        insercion.forEach((k, v) -> System.out.println("  " + k + " -> " + v));
        // Tercero -> 3, Primero -> 1, Segundo -> 2

        // Orden de acceso (accessOrder = true)
        Map<String, Integer> acceso = new LinkedHashMap<>(16, 0.75f, true);
        acceso.put("A", 1);
        acceso.put("B", 2);
        acceso.put("C", 3);

        acceso.get("A"); // Mueve "A" al final (mas reciente)
        System.out.println("\nOrden de acceso (despues de get A):");
        acceso.forEach((k, v) -> System.out.println("  " + k + " -> " + v));
        // B -> 2, C -> 3, A -> 1

        // Java 21: SequencedMap
        System.out.println("\nPrimera entrada: " + insercion.firstEntry()); // Tercero=3
        System.out.println("Ultima entrada: " + insercion.lastEntry());     // Segundo=2

        // Vista inversa (Java 21)
        System.out.println("\nInvertido:");
        insercion.reversed().forEach((k, v) -> System.out.println("  " + k + " -> " + v));
    }
}
```

### Cache LRU con LinkedHashMap

```java
/**
 * Implementacion de cache LRU (Least Recently Used) con LinkedHashMap.
 * Patron comun en aplicaciones empresariales.
 */
public class CacheLRU<K, V> extends LinkedHashMap<K, V> {

    private final int capacidadMaxima;

    public CacheLRU(int capacidadMaxima) {
        super(capacidadMaxima, 0.75f, true); // accessOrder = true
        this.capacidadMaxima = capacidadMaxima;
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacidadMaxima;
    }

    public static void main(String[] args) {
        var cache = new CacheLRU<String, String>(3);
        cache.put("A", "valor_A");
        cache.put("B", "valor_B");
        cache.put("C", "valor_C");

        cache.get("A"); // Mueve A al final (mas reciente)

        cache.put("D", "valor_D"); // Expulsa B (el menos usado)
        System.out.println(cache); // {C=valor_C, A=valor_A, D=valor_D}
    }
}
```

---

## TreeMap

### Que es

`TreeMap` implementa `NavigableMap` y almacena las entradas en un **arbol rojo-negro**, manteniendo las claves **ordenadas** segun su orden natural o un `Comparator` proporcionado.

### Caracteristicas

| Propiedad | Valor |
|-----------|-------|
| Estructura interna | Arbol rojo-negro (Red-Black Tree) |
| Orden | Natural (Comparable) o Comparator |
| Permite null key | **No** |
| Permite null value | Si |
| Thread-safe | No |
| get/put/remove | **O(log n)** |
| Implementa NavigableMap | Si |

### Ejemplo con navegacion

```java
/**
 * TreeMap: Map ordenado con operaciones de navegacion.
 */
public class TreeMapDemo {

    public static void main(String[] args) {
        TreeMap<String, Integer> poblaciones = new TreeMap<>();
        poblaciones.put("Madrid", 3_300_000);
        poblaciones.put("Barcelona", 1_600_000);
        poblaciones.put("Valencia", 800_000);
        poblaciones.put("Sevilla", 690_000);
        poblaciones.put("Zaragoza", 680_000);
        poblaciones.put("Malaga", 570_000);
        poblaciones.put("Bilbao", 345_000);

        // Siempre ordenado por clave (orden natural de String = alfabetico)
        System.out.println("Todas las ciudades:");
        poblaciones.forEach((ciudad, pob) ->
            System.out.println("  %s: %,d".formatted(ciudad, pob))
        );

        // Metodos de navegacion
        System.out.println("\nfirstKey(): " + poblaciones.firstKey()); // Barcelona
        System.out.println("lastKey(): " + poblaciones.lastKey());     // Zaragoza
        System.out.println("firstEntry(): " + poblaciones.firstEntry()); // Barcelona=1600000
        System.out.println("lastEntry(): " + poblaciones.lastEntry());   // Zaragoza=680000

        // Claves cercanas
        System.out.println("\nlowerKey(Madrid): " + poblaciones.lowerKey("Madrid"));     // Malaga
        System.out.println("higherKey(Madrid): " + poblaciones.higherKey("Madrid"));     // Sevilla
        System.out.println("floorKey(Madrid): " + poblaciones.floorKey("Madrid"));       // Madrid
        System.out.println("ceilingKey(Madrid): " + poblaciones.ceilingKey("Madrid"));   // Madrid

        // Submapas (vistas)
        System.out.println("\nCiudades antes de Madrid (exclusivo):");
        poblaciones.headMap("Madrid").forEach((c, p) ->
            System.out.println("  " + c + ": " + p)
        ); // Barcelona, Bilbao, Malaga

        System.out.println("\nCiudades desde Madrid (inclusivo):");
        poblaciones.tailMap("Madrid").forEach((c, p) ->
            System.out.println("  " + c + ": " + p)
        ); // Madrid, Sevilla, Valencia, Zaragoza

        System.out.println("\nCiudades entre C y S:");
        poblaciones.subMap("C", "S").forEach((c, p) ->
            System.out.println("  " + c + ": " + p)
        ); // Madrid, Malaga

        // Eliminar y retornar extremos
        Map.Entry<String, Integer> primera = poblaciones.pollFirstEntry(); // Barcelona
        Map.Entry<String, Integer> ultima = poblaciones.pollLastEntry();   // Zaragoza
        System.out.println("\nEliminadas: " + primera.getKey() + ", " + ultima.getKey());

        // Vista descendente
        NavigableMap<String, Integer> descendente = poblaciones.descendingMap();
        System.out.println("\nOrden descendente:");
        descendente.forEach((c, p) -> System.out.println("  " + c));
    }
}
```

### TreeMap con Comparator personalizado

```java
/**
 * TreeMap con ordenamiento personalizado.
 */
public class TreeMapComparator {

    public record Empleado(String id, String nombre, double salario) {}

    public static void main(String[] args) {
        // Ordenar por valor (salario) usando TreeMap con Comparator
        // Nota: TreeMap ordena por CLAVE, no por valor
        // Para ordenar por valor, usamos un enfoque diferente

        Map<String, Double> salarios = new HashMap<>();
        salarios.put("Ana", 55000.0);
        salarios.put("Carlos", 48000.0);
        salarios.put("Diana", 62000.0);
        salarios.put("Beatriz", 55000.0);

        // Ordenar por valor: convertir a lista de entries y ordenar
        List<Map.Entry<String, Double>> ordenadoPorSalario = salarios.entrySet().stream()
            .sorted(Map.Entry.<String, Double>comparingByValue().reversed())
            .toList();

        System.out.println("Ordenado por salario (descendente):");
        ordenadoPorSalario.forEach(e ->
            System.out.println("  %s: $%.0f".formatted(e.getKey(), e.getValue()))
        );

        // TreeMap con Comparator personalizado para claves
        // Orden case-insensitive
        TreeMap<String, Integer> caseInsensitive = new TreeMap<>(String.CASE_INSENSITIVE_ORDER);
        caseInsensitive.put("banana", 1);
        caseInsensitive.put("BANANA", 2); // Reemplaza "banana" (son iguales case-insensitive)
        caseInsensitive.put("Apple", 3);
        System.out.println(caseInsensitive); // {Apple=3, banana=2}
    }
}
```

---

## ConcurrentHashMap

### Que es

`ConcurrentHashMap` es una implementacion thread-safe de `Map` disenada para alta concurrencia. En lugar de sincronizar todo el mapa, divide la estructura en segmentos que se bloquean independientemente.

### Caracteristicas

| Propiedad | Valor |
|-----------|-------|
| Thread-safe | **Si** (sin bloqueo global) |
| Permite null key | **No** |
| Permite null value | **No** |
| Rendimiento lectura | O(1) sin bloqueo |
| Rendimiento escritura | O(1) con bloqueo parcial |
| Iteradores | **Weakly consistent** (no lanzan ConcurrentModificationException) |

### Ejemplo

```java
import java.util.concurrent.*;

/**
 * ConcurrentHashMap: Map thread-safe de alto rendimiento.
 */
public class ConcurrentHashMapDemo {

    public static void main(String[] args) throws InterruptedException {
        ConcurrentHashMap<String, Integer> contadores = new ConcurrentHashMap<>();

        // Operaciones atomicas - seguras para multihilo

        // putIfAbsent: inserta solo si no existe (atomico)
        contadores.putIfAbsent("paginas_vistas", 0);

        // compute: calcula nuevo valor basado en clave y valor actual (atomico)
        contadores.compute("paginas_vistas", (key, valor) -> (valor == null ? 0 : valor) + 1);

        // merge: combina valor existente con nuevo valor (atomico)
        contadores.merge("paginas_vistas", 1, Integer::sum);

        // Ejemplo multihilo: contador concurrente
        ConcurrentHashMap<String, Long> visitasPorPagina = new ConcurrentHashMap<>();

        // Simular visitas concurrentes
        ExecutorService executor = Executors.newFixedThreadPool(4);

        for (int i = 0; i < 1000; i++) {
            final String pagina = "/pagina/" + (i % 5); // 5 paginas diferentes
            executor.submit(() -> {
                visitasPorPagina.merge(pagina, 1L, Long::sum);
            });
        }

        executor.shutdown();
        executor.awaitTermination(5, TimeUnit.SECONDS);

        System.out.println("Visitas por pagina:");
        visitasPorPagina.forEach((pagina, visitas) ->
            System.out.println("  %s: %d visitas".formatted(pagina, visitas))
        );

        // Operaciones en lote (Java 8+)
        // forEach con paralelismo (umbral de paralelismo)
        visitasPorPagina.forEach(1, // umbral de paralelismo
            (pagina, visitas) -> System.out.println(Thread.currentThread().getName() + ": " + pagina)
        );

        // search: busca un valor que cumpla una condicion
        Long resultado = visitasPorPagina.search(1,
            (pagina, visitas) -> visitas > 100 ? visitas : null
        );

        // reduce: reduce todos los valores
        Long totalVisitas = visitasPorPagina.reduce(1,
            (pagina, visitas) -> visitas, // transformacion
            Long::sum                      // reduccion
        );
        System.out.println("Total visitas: " + totalVisitas);
    }
}
```

### ConcurrentHashMap vs HashMap sincronizado

| Caracteristica | ConcurrentHashMap | Collections.synchronizedMap | Hashtable |
|---------------|:-----------------:|:---------------------------:|:---------:|
| Bloqueo | Por segmento | Global | Global |
| Lectura sin bloqueo | Si | No | No |
| Null key/value | No | Depende del mapa base | No |
| Iterador | Weakly consistent | Fail-fast | Fail-fast |
| Rendimiento concurrente | **Alto** | Bajo | Bajo |
| Recomendado | **Si** | Casos simples | **No** (legacy) |

---

## EnumMap

### Que es

`EnumMap` es una implementacion especializada de `Map` donde las claves son constantes de un `enum`. Internamente usa un **array** indexado por el ordinal del enum, lo que lo hace extremadamente eficiente.

### Caracteristicas

| Propiedad | Valor |
|-----------|-------|
| Estructura interna | Array (indexado por ordinal del enum) |
| Orden | Orden de declaracion del enum |
| Permite null key | **No** |
| Permite null value | Si |
| Rendimiento | **O(1)** para todas las operaciones |
| Memoria | **Muy compacto** |

### Ejemplo

```java
/**
 * EnumMap: Map optimizado para claves enum.
 */
public class EnumMapDemo {

    public enum DiaSemana {
        LUNES, MARTES, MIERCOLES, JUEVES, VIERNES, SABADO, DOMINGO
    }

    public record Horario(String apertura, String cierre) {
        @Override
        public String toString() {
            return apertura + " - " + cierre;
        }
    }

    public static void main(String[] args) {
        // Crear EnumMap (SIEMPRE requiere la clase del enum)
        Map<DiaSemana, Horario> horarios = new EnumMap<>(DiaSemana.class);

        // Agregar horarios
        horarios.put(DiaSemana.LUNES, new Horario("09:00", "18:00"));
        horarios.put(DiaSemana.MARTES, new Horario("09:00", "18:00"));
        horarios.put(DiaSemana.MIERCOLES, new Horario("09:00", "18:00"));
        horarios.put(DiaSemana.JUEVES, new Horario("09:00", "18:00"));
        horarios.put(DiaSemana.VIERNES, new Horario("09:00", "15:00"));
        horarios.put(DiaSemana.SABADO, new Horario("10:00", "14:00"));
        // DOMINGO no se agrega (cerrado)

        // Iterar (siempre en orden de declaracion del enum)
        System.out.println("Horarios de atencion:");
        horarios.forEach((dia, horario) ->
            System.out.println("  %s: %s".formatted(dia, horario))
        );

        // Verificar si hay servicio
        DiaSemana hoy = DiaSemana.DOMINGO;
        if (horarios.containsKey(hoy)) {
            System.out.println("Horario hoy: " + horarios.get(hoy));
        } else {
            System.out.println(hoy + ": CERRADO");
        }

        // Ejemplo: conteo de ventas por dia
        Map<DiaSemana, Integer> ventas = new EnumMap<>(DiaSemana.class);
        // Inicializar todos los dias en 0
        for (DiaSemana dia : DiaSemana.values()) {
            ventas.put(dia, 0);
        }
        // Incrementar ventas
        ventas.merge(DiaSemana.LUNES, 5, Integer::sum);
        ventas.merge(DiaSemana.LUNES, 3, Integer::sum);
        ventas.merge(DiaSemana.MARTES, 7, Integer::sum);

        System.out.println("\nVentas por dia: " + ventas);
    }
}
```

---

## Mapas inmutables

### Map.of() y Map.ofEntries() (Java 9+)

```java
/**
 * Mapas inmutables en Java moderno.
 */
public class MapasInmutables {

    public static void main(String[] args) {
        // Map.of() - hasta 10 pares clave-valor
        Map<String, Integer> codigos = Map.of(
            "ES", 34,
            "FR", 33,
            "UK", 44,
            "US", 1
        );

        // Map.ofEntries() - para mas de 10 pares
        Map<String, String> capitales = Map.ofEntries(
            Map.entry("Espana", "Madrid"),
            Map.entry("Francia", "Paris"),
            Map.entry("Alemania", "Berlin"),
            Map.entry("Italia", "Roma"),
            Map.entry("Portugal", "Lisboa"),
            Map.entry("Paises Bajos", "Amsterdam"),
            Map.entry("Belgica", "Bruselas"),
            Map.entry("Austria", "Viena"),
            Map.entry("Suiza", "Berna"),
            Map.entry("Grecia", "Atenas"),
            Map.entry("Polonia", "Varsovia")
        );

        // Map.copyOf() - copia inmutable (Java 10+)
        Map<String, Integer> original = new HashMap<>(codigos);
        original.put("DE", 49);
        Map<String, Integer> copia = Map.copyOf(original); // Inmutable

        // Intentar modificar lanza UnsupportedOperationException
        try {
            codigos.put("MX", 52);
        } catch (UnsupportedOperationException e) {
            System.out.println("Map.of() es inmutable");
        }

        // Map.of() NO permite null en claves NI en valores
        try {
            Map.of("clave", null); // NullPointerException
        } catch (NullPointerException e) {
            System.out.println("Map.of() no permite null");
        }

        // Map.of() NO permite claves duplicadas
        try {
            Map.of("A", 1, "A", 2); // IllegalArgumentException
        } catch (IllegalArgumentException e) {
            System.out.println("Map.of() no permite claves duplicadas");
        }
    }
}
```

### Tabla comparativa de inmutabilidad en Map

| Metodo | Inmutable | Permite null | Copia defensiva | Desde Java |
|--------|:---------:|:------------:|:---------------:|:----------:|
| `Map.of()` | Si | No | N/A | 9 |
| `Map.ofEntries()` | Si | No | N/A | 9 |
| `Map.copyOf()` | Si | No | Si | 10 |
| `Collections.unmodifiableMap()` | Vista no modificable | Si | No (vista) | 1.2 |
| `new HashMap<>(map)` | No | Si | Si | 1.2 |

---

## Metodos avanzados

### computeIfAbsent

Calcula el valor **solo si la clave no existe** (o esta mapeada a null). Ideal para patrones de cache y agrupacion.

```java
/**
 * computeIfAbsent: calcula y almacena un valor si la clave no existe.
 */
public class ComputeIfAbsentDemo {

    public static void main(String[] args) {
        // Patron: agrupar elementos (multimap casero)
        Map<String, List<String>> empleadosPorDepartamento = new HashMap<>();

        // SIN computeIfAbsent (verboso)
        String dept1 = "IT";
        if (!empleadosPorDepartamento.containsKey(dept1)) {
            empleadosPorDepartamento.put(dept1, new ArrayList<>());
        }
        empleadosPorDepartamento.get(dept1).add("Ana");

        // CON computeIfAbsent (elegante)
        empleadosPorDepartamento.computeIfAbsent("IT", k -> new ArrayList<>()).add("Carlos");
        empleadosPorDepartamento.computeIfAbsent("RRHH", k -> new ArrayList<>()).add("Diana");
        empleadosPorDepartamento.computeIfAbsent("IT", k -> new ArrayList<>()).add("Elena");

        System.out.println(empleadosPorDepartamento);
        // {IT=[Ana, Carlos, Elena], RRHH=[Diana]}

        // Patron: cache de resultados costosos
        Map<Integer, Long> cacheFactorial = new HashMap<>();
        // Solo calcula si no esta en cache
        long resultado = cacheFactorial.computeIfAbsent(10, n -> {
            System.out.println("Calculando factorial de " + n);
            long fact = 1;
            for (int i = 2; i <= n; i++) fact *= i;
            return fact;
        });
        System.out.println("10! = " + resultado); // 3628800

        // Segunda llamada: usa el cache (no recalcula)
        long cached = cacheFactorial.computeIfAbsent(10, n -> {
            System.out.println("Este mensaje NO deberia aparecer");
            return 0L;
        });
        System.out.println("10! (cached) = " + cached); // 3628800
    }
}
```

### computeIfPresent

Recalcula el valor **solo si la clave ya existe**.

```java
Map<String, Integer> inventario = new HashMap<>();
inventario.put("Laptop", 10);
inventario.put("Monitor", 5);

// Decrementar stock solo si el producto existe
inventario.computeIfPresent("Laptop", (key, stock) -> stock - 1);
System.out.println(inventario.get("Laptop")); // 9

// Si el resultado es null, la entrada se elimina
inventario.computeIfPresent("Monitor", (key, stock) -> stock <= 1 ? null : stock - 1);
```

### compute

Calcula un nuevo valor independientemente de si la clave existe o no.

```java
Map<String, Integer> conteo = new HashMap<>();
String[] palabras = {"hola", "mundo", "hola", "java", "hola", "mundo"};

for (String palabra : palabras) {
    conteo.compute(palabra, (key, valor) -> valor == null ? 1 : valor + 1);
}
System.out.println(conteo); // {hola=3, mundo=2, java=1}
```

### merge

Combina un nuevo valor con el valor existente usando una funcion de combinacion. Si la clave no existe, simplemente inserta el nuevo valor.

```java
/**
 * merge: combinar valores existentes con nuevos valores.
 */
public class MergeDemo {

    public static void main(String[] args) {
        // Conteo de palabras con merge
        Map<String, Integer> conteo = new HashMap<>();
        String[] palabras = {"java", "python", "java", "go", "java", "python"};

        for (String palabra : palabras) {
            conteo.merge(palabra, 1, Integer::sum);
            // Si la clave no existe: inserta (palabra, 1)
            // Si existe: conteo.put(palabra, existente + 1)
        }
        System.out.println(conteo); // {java=3, python=2, go=1}

        // Concatenar valores con merge
        Map<String, String> mensajes = new HashMap<>();
        mensajes.merge("error", "Error 1", (viejo, nuevo) -> viejo + "; " + nuevo);
        mensajes.merge("error", "Error 2", (viejo, nuevo) -> viejo + "; " + nuevo);
        mensajes.merge("info", "Info 1", (viejo, nuevo) -> viejo + "; " + nuevo);
        System.out.println(mensajes);
        // {error=Error 1; Error 2, info=Info 1}

        // Merge para combinar mapas
        Map<String, Integer> ventas1 = Map.of("Laptop", 5, "Monitor", 3);
        Map<String, Integer> ventas2 = Map.of("Laptop", 2, "Teclado", 8);

        Map<String, Integer> total = new HashMap<>(ventas1);
        ventas2.forEach((producto, cantidad) ->
            total.merge(producto, cantidad, Integer::sum)
        );
        System.out.println("Ventas totales: " + total); // {Laptop=7, Monitor=3, Teclado=8}

        // Si la funcion de merge retorna null, la entrada se elimina
        Map<String, Integer> stock = new HashMap<>();
        stock.put("item", 5);
        stock.merge("item", 5, (viejo, nuevo) -> {
            int resultado = viejo - nuevo;
            return resultado <= 0 ? null : resultado; // Eliminar si stock <= 0
        });
        System.out.println("Stock: " + stock); // {} (eliminado porque 5-5=0)
    }
}
```

### replaceAll

Reemplaza todos los valores aplicando una funcion.

```java
Map<String, Double> precios = new HashMap<>();
precios.put("Laptop", 1000.0);
precios.put("Monitor", 400.0);

// Aplicar 10% de descuento a todos los precios
precios.replaceAll((producto, precio) -> precio * 0.9);
System.out.println(precios); // {Laptop=900.0, Monitor=360.0}
```

---

## Comparacion de rendimiento Big-O

| Operacion | HashMap | LinkedHashMap | TreeMap | ConcurrentHashMap | EnumMap |
|-----------|:-------:|:-------------:|:-------:|:-----------------:|:-------:|
| `get(key)` | **O(1)** | **O(1)** | O(log n) | **O(1)** | **O(1)** |
| `put(key, value)` | **O(1)** | **O(1)** | O(log n) | **O(1)** | **O(1)** |
| `remove(key)` | **O(1)** | **O(1)** | O(log n) | **O(1)** | **O(1)** |
| `containsKey` | **O(1)** | **O(1)** | O(log n) | **O(1)** | **O(1)** |
| `containsValue` | O(n) | O(n) | O(n) | O(n) | O(n) |
| `size()` | **O(1)** | **O(1)** | **O(1)** | O(n)* | **O(1)** |
| Orden | No | Insercion | Natural/Custom | No | Enum ordinal |
| Null key | 1 | 1 | No | **No** | **No** |
| Null value | Si | Si | Si | **No** | Si |
| Thread-safe | No | No | No | **Si** | No |

> *`ConcurrentHashMap.size()` puede ser O(n) en alta concurrencia; `mappingCount()` es mas preciso.

---

## Cuando usar cada implementacion

```mermaid
flowchart TD
    Start["Necesito un Map"] --> Concurrent{"Thread-safe?"}

    Concurrent -->|Si| CHM["ConcurrentHashMap"]
    Concurrent -->|No| TipoKey{"Tipo de clave?"}

    TipoKey -->|Enum| EM["EnumMap"]
    TipoKey -->|Otro| Orden{"Necesito orden?"}

    Orden -->|No| HM["HashMap<br/>(mejor rendimiento)"]
    Orden -->|Insercion/Acceso| LHM["LinkedHashMap"]
    Orden -->|Natural/Custom| Nav{"Necesito navegacion?<br/>(floor, ceiling, subMap)"}
    Nav -->|Si| TM["TreeMap"]
    Nav -->|No| TM2["TreeMap"]

    style HM fill:#c8e6c9
    style LHM fill:#b3e5fc
    style TM fill:#fff9c4
    style TM2 fill:#fff9c4
    style CHM fill:#ffccbc
    style EM fill:#e1bee7
```

| Situacion | Implementacion |
|-----------|---------------|
| Caso general | `HashMap` |
| Mantener orden de insercion | `LinkedHashMap` |
| Cache LRU | `LinkedHashMap` (accessOrder=true) |
| Claves ordenadas | `TreeMap` |
| Alta concurrencia | `ConcurrentHashMap` |
| Claves enum | `EnumMap` |
| Constantes inmutables | `Map.of()` / `Map.ofEntries()` |
| Legacy (NO usar) | `Hashtable` |

---

## Buenas practicas

### 1. Declarar con la interfaz Map

```java
// CORRECTO
Map<String, Integer> edades = new HashMap<>();
NavigableMap<String, Integer> ordenado = new TreeMap<>();

// INCORRECTO
HashMap<String, Integer> edades = new HashMap<>();
```

### 2. Usar EnumMap para claves enum

```java
// INCORRECTO
Map<DiaSemana, String> horario = new HashMap<>();

// CORRECTO (mucho mas eficiente)
Map<DiaSemana, String> horario = new EnumMap<>(DiaSemana.class);
```

### 3. Especificar capacidad inicial

```java
// Si esperamos ~1000 entradas
Map<String, Integer> mapa = new HashMap<>(1334); // 1000 / 0.75 ~= 1334
```

### 4. Usar getOrDefault en vez de verificar null

```java
// VERBOSO
Integer valor = mapa.get(clave);
if (valor == null) {
    valor = valorPorDefecto;
}

// LIMPIO
int valor = mapa.getOrDefault(clave, valorPorDefecto);
```

### 5. Usar computeIfAbsent para inicializacion lazy

```java
// Patron multimap
Map<String, List<String>> grupos = new HashMap<>();
grupos.computeIfAbsent("grupo1", k -> new ArrayList<>()).add("elemento");
```

### 6. Usar merge para conteo y acumulacion

```java
// Conteo de frecuencias
mapa.merge(clave, 1, Integer::sum);
```

### 7. Iterar con entrySet, no con keySet + get

```java
// INEFICIENTE (doble busqueda en TreeMap: O(n log n) total)
for (String key : mapa.keySet()) {
    Integer value = mapa.get(key); // Busqueda adicional
}

// EFICIENTE (una sola iteracion)
for (var entry : mapa.entrySet()) {
    String key = entry.getKey();
    Integer value = entry.getValue();
}
```

### 8. Usar Map.of() para constantes

```java
private static final Map<String, String> CODIGOS_ERROR = Map.of(
    "E001", "Error de conexion",
    "E002", "Timeout",
    "E003", "No autorizado"
);
```

---

## Errores comunes

### 1. Usar objeto mutable como clave

```java
// PELIGROSO: si se muta la clave, se "pierde" la entrada
List<String> clave = new ArrayList<>(List.of("A", "B"));
Map<List<String>, String> mapa = new HashMap<>();
mapa.put(clave, "valor");
System.out.println(mapa.get(clave)); // "valor"

clave.add("C"); // Muta la clave -> cambia el hashCode
System.out.println(mapa.get(clave)); // null!!! (no se encuentra)

// SOLUCION: usar claves inmutables (String, Integer, record, List.of(), etc.)
```

### 2. Asumir orden en HashMap

```java
Map<String, Integer> mapa = new HashMap<>();
mapa.put("C", 3);
mapa.put("A", 1);
mapa.put("B", 2);
// El orden de iteracion NO es predecible
// Usar LinkedHashMap o TreeMap si se necesita orden
```

### 3. Null en ConcurrentHashMap

```java
ConcurrentHashMap<String, String> mapa = new ConcurrentHashMap<>();
mapa.put("key", null);  // NullPointerException!
mapa.put(null, "value"); // NullPointerException!
```

### 4. Confundir put con putIfAbsent

```java
Map<String, String> config = new HashMap<>();
config.put("host", "localhost");

// put SIEMPRE sobreescribe
config.put("host", "produccion.com"); // Sobreescribe

// putIfAbsent NO sobreescribe si la clave ya existe
config.putIfAbsent("host", "otro.com"); // No hace nada (host ya existe)
```

### 5. ConcurrentModificationException al iterar y modificar

```java
// INCORRECTO
Map<String, Integer> mapa = new HashMap<>(Map.of("A", 1, "B", 2, "C", 3));
for (var entry : mapa.entrySet()) {
    if (entry.getValue() > 1) {
        mapa.remove(entry.getKey()); // ConcurrentModificationException
    }
}

// CORRECTO: usar Iterator o removeIf sobre entrySet
mapa.entrySet().removeIf(entry -> entry.getValue() > 1);

// O usar un nuevo mapa
Map<String, Integer> filtrado = mapa.entrySet().stream()
    .filter(e -> e.getValue() <= 1)
    .collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue));
```

---

## Ejemplos empresariales

### Sistema de configuracion por entorno

```java
import java.util.*;

/**
 * Ejemplo empresarial: Sistema de configuracion por entorno.
 * Usa Map para almacenar configuraciones con soporte para multiples entornos.
 */
public class SistemaConfiguracion {

    public enum Entorno {
        DESARROLLO, PRUEBAS, PRE_PRODUCCION, PRODUCCION
    }

    // Configuraciones por entorno
    private final Map<Entorno, Map<String, String>> configuraciones;

    // Configuraciones por defecto
    private static final Map<String, String> DEFAULTS = Map.of(
        "db.pool.size", "5",
        "cache.ttl", "300",
        "log.level", "INFO",
        "api.timeout", "30000",
        "api.retries", "3"
    );

    public SistemaConfiguracion() {
        configuraciones = new EnumMap<>(Entorno.class);
        for (Entorno env : Entorno.values()) {
            configuraciones.put(env, new LinkedHashMap<>(DEFAULTS));
        }
    }

    /**
     * Establece una configuracion para un entorno especifico.
     */
    public void setConfiguracion(Entorno entorno, String clave, String valor) {
        configuraciones.get(entorno).put(clave, valor);
    }

    /**
     * Obtiene una configuracion con fallback a defaults.
     */
    public String getConfiguracion(Entorno entorno, String clave) {
        return configuraciones.get(entorno)
            .getOrDefault(clave, DEFAULTS.getOrDefault(clave, null));
    }

    /**
     * Obtiene todas las configuraciones de un entorno.
     */
    public Map<String, String> getTodasConfiguraciones(Entorno entorno) {
        return Collections.unmodifiableMap(configuraciones.get(entorno));
    }

    /**
     * Compara configuraciones entre dos entornos.
     */
    public Map<String, String[]> compararEntornos(Entorno env1, Entorno env2) {
        Map<String, String> config1 = configuraciones.get(env1);
        Map<String, String> config2 = configuraciones.get(env2);

        Set<String> todasLasClaves = new TreeSet<>();
        todasLasClaves.addAll(config1.keySet());
        todasLasClaves.addAll(config2.keySet());

        Map<String, String[]> diferencias = new LinkedHashMap<>();
        for (String clave : todasLasClaves) {
            String val1 = config1.getOrDefault(clave, "(no definido)");
            String val2 = config2.getOrDefault(clave, "(no definido)");
            if (!val1.equals(val2)) {
                diferencias.put(clave, new String[]{val1, val2});
            }
        }
        return diferencias;
    }

    public static void main(String[] args) {
        var config = new SistemaConfiguracion();

        // Configurar entornos
        config.setConfiguracion(Entorno.DESARROLLO, "db.pool.size", "2");
        config.setConfiguracion(Entorno.DESARROLLO, "log.level", "DEBUG");
        config.setConfiguracion(Entorno.DESARROLLO, "db.url", "jdbc:h2:mem:dev");

        config.setConfiguracion(Entorno.PRODUCCION, "db.pool.size", "20");
        config.setConfiguracion(Entorno.PRODUCCION, "log.level", "WARN");
        config.setConfiguracion(Entorno.PRODUCCION, "db.url", "jdbc:postgresql://prod:5432/app");
        config.setConfiguracion(Entorno.PRODUCCION, "cache.ttl", "3600");

        // Obtener configuracion
        System.out.println("=== Configuracion de DESARROLLO ===");
        config.getTodasConfiguraciones(Entorno.DESARROLLO)
            .forEach((k, v) -> System.out.println("  %s = %s".formatted(k, v)));

        System.out.println("\n=== Configuracion de PRODUCCION ===");
        config.getTodasConfiguraciones(Entorno.PRODUCCION)
            .forEach((k, v) -> System.out.println("  %s = %s".formatted(k, v)));

        // Comparar entornos
        System.out.println("\n=== Diferencias DEV vs PROD ===");
        config.compararEntornos(Entorno.DESARROLLO, Entorno.PRODUCCION)
            .forEach((clave, valores) ->
                System.out.println("  %s: DEV=%s | PROD=%s".formatted(clave, valores[0], valores[1]))
            );
    }
}
```

### Agrupacion y estadisticas con Map

```java
import java.util.*;
import java.util.stream.Collectors;

/**
 * Ejemplo empresarial: Analisis de ventas usando Map.
 * Demuestra computeIfAbsent, merge, Collectors.groupingBy.
 */
public class AnalisisVentas {

    public record Venta(
        String vendedor,
        String producto,
        String region,
        double monto,
        int cantidad
    ) {}

    public static void main(String[] args) {
        List<Venta> ventas = List.of(
            new Venta("Ana", "Laptop", "Norte", 899.99, 2),
            new Venta("Carlos", "Monitor", "Sur", 349.99, 5),
            new Venta("Ana", "Teclado", "Norte", 79.99, 10),
            new Venta("Diana", "Laptop", "Centro", 899.99, 1),
            new Venta("Carlos", "Laptop", "Sur", 899.99, 3),
            new Venta("Ana", "Monitor", "Norte", 349.99, 2),
            new Venta("Diana", "Teclado", "Centro", 79.99, 8),
            new Venta("Carlos", "Raton", "Sur", 29.99, 20)
        );

        // 1. Total de ventas por vendedor (merge)
        Map<String, Double> totalPorVendedor = new LinkedHashMap<>();
        for (Venta v : ventas) {
            totalPorVendedor.merge(v.vendedor(), v.monto() * v.cantidad(), Double::sum);
        }
        System.out.println("=== Total por vendedor ===");
        totalPorVendedor.entrySet().stream()
            .sorted(Map.Entry.<String, Double>comparingByValue().reversed())
            .forEach(e -> System.out.println("  %s: $%,.2f".formatted(e.getKey(), e.getValue())));

        // 2. Ventas agrupadas por producto (Stream + groupingBy)
        Map<String, List<Venta>> porProducto = ventas.stream()
            .collect(Collectors.groupingBy(Venta::producto));
        System.out.println("\n=== Ventas por producto ===");
        porProducto.forEach((producto, lista) ->
            System.out.println("  %s: %d ventas".formatted(producto, lista.size()))
        );

        // 3. Monto total por region (Stream + groupingBy + summingDouble)
        Map<String, Double> montoPorRegion = ventas.stream()
            .collect(Collectors.groupingBy(
                Venta::region,
                TreeMap::new, // Ordenado por clave
                Collectors.summingDouble(v -> v.monto() * v.cantidad())
            ));
        System.out.println("\n=== Monto total por region ===");
        montoPorRegion.forEach((region, monto) ->
            System.out.println("  %s: $%,.2f".formatted(region, monto))
        );

        // 4. Producto mas vendido por region (computeIfAbsent + merge)
        Map<String, Map<String, Integer>> productoPorRegion = new HashMap<>();
        for (Venta v : ventas) {
            productoPorRegion
                .computeIfAbsent(v.region(), k -> new HashMap<>())
                .merge(v.producto(), v.cantidad(), Integer::sum);
        }

        System.out.println("\n=== Producto mas vendido por region ===");
        productoPorRegion.forEach((region, productos) -> {
            var masVendido = productos.entrySet().stream()
                .max(Map.Entry.comparingByValue())
                .orElseThrow();
            System.out.println("  %s: %s (%d unidades)".formatted(
                region, masVendido.getKey(), masVendido.getValue()
            ));
        });

        // 5. Ranking de vendedores (Stream avanzado)
        Map<String, DoubleSummaryStatistics> estadisticasPorVendedor = ventas.stream()
            .collect(Collectors.groupingBy(
                Venta::vendedor,
                Collectors.summarizingDouble(v -> v.monto() * v.cantidad())
            ));

        System.out.println("\n=== Estadisticas por vendedor ===");
        estadisticasPorVendedor.forEach((vendedor, stats) ->
            System.out.println("  %s: ventas=%d, total=$%,.2f, promedio=$%,.2f, max=$%,.2f".formatted(
                vendedor, stats.getCount(), stats.getSum(), stats.getAverage(), stats.getMax()
            ))
        );
    }
}
```

---

## Checklist final

- [ ] Uso `HashMap` como implementacion por defecto de `Map`
- [ ] Uso `EnumMap` cuando las claves son un enum
- [ ] Uso `ConcurrentHashMap` para escenarios multihilo
- [ ] Uso `LinkedHashMap` cuando necesito orden de insercion
- [ ] Uso `TreeMap` cuando necesito claves ordenadas o navegacion
- [ ] Declaro con la interfaz `Map<>`, no con la implementacion concreta
- [ ] Uso `getOrDefault()` en vez de verificar null
- [ ] Uso `computeIfAbsent()` para inicializacion lazy
- [ ] Uso `merge()` para conteo y acumulacion
- [ ] Itero con `entrySet()` en vez de `keySet()` + `get()`
- [ ] Uso `Map.of()` para constantes inmutables
- [ ] Nunca uso objetos mutables como claves
- [ ] Mis claves personalizadas sobreescriben `equals()` y `hashCode()`
- [ ] Se que `ConcurrentHashMap` no permite null en claves ni valores

---

## Ejercicios propuestos

### Ejercicio 1: Contador de palabras
Lee un texto y cuenta la frecuencia de cada palabra usando `merge()`. Muestra las 10 palabras mas frecuentes ordenadas por frecuencia descendente.

### Ejercicio 2: Indice invertido
Implementa un indice invertido: dado un `Map<String, String>` de documentoId -> contenido, crea un `Map<String, Set<String>>` de palabra -> documentos que la contienen.

### Ejercicio 3: Cache con expiracion
Implementa un cache con TTL (Time-To-Live) usando `ConcurrentHashMap`. Cada entrada debe expirar despues de un tiempo configurable. Usa `computeIfAbsent` con verificacion de timestamp.

### Ejercicio 4: Convertidor bidireccional
Crea una clase `BiMap<K, V>` que mantenga dos HashMap internos para permitir busqueda tanto por clave como por valor en O(1).

### Ejercicio 5: Combinador de mapas
Implementa un metodo `combinarMapas(List<Map<String, Integer>> mapas)` que combine multiples mapas sumando los valores de claves duplicadas.

---

## Preguntas frecuentes

### Cual es la diferencia entre HashMap y Hashtable?
`Hashtable` es legacy (Java 1.0), sincronizado en todos los metodos, no permite null, y es mas lento. `HashMap` es mas rapido, permite null, no es thread-safe (usar `ConcurrentHashMap` para concurrencia).

### Puedo usar null como clave en HashMap?
Si, exactamente una clave null. Se almacena siempre en el bucket 0. Sin embargo, es una practica desaconsejada por legibilidad.

### Como funciona el redimensionamiento de HashMap?
Cuando el numero de entradas supera `capacidad * factor_carga`, se crea una nueva tabla con el doble de capacidad y se re-hashean todas las entradas. Esto es O(n) y puede causar picos de latencia.

### Por que ConcurrentHashMap no permite null?
Porque `get(key)` retornando null seria ambiguo: no se puede distinguir entre "la clave no existe" y "la clave existe con valor null". En un contexto concurrente, esto es especialmente problematico.

### Como convertir un Map a List?

```java
// Claves -> List
List<String> claves = new ArrayList<>(mapa.keySet());

// Valores -> List
List<Integer> valores = new ArrayList<>(mapa.values());

// Entries -> List
List<Map.Entry<String, Integer>> entries = new ArrayList<>(mapa.entrySet());
```

---

## Preguntas de entrevista

1. **Como funciona internamente HashMap?**
   - Usa un array de buckets. Para insertar: calcula `hashCode()`, determina el bucket (`hash & (n-1)`), si hay colision usa lista enlazada (o arbol rojo-negro si hay 8+ colisiones). Factor de carga 0.75, capacidad inicial 16.

2. **Que pasa cuando hay muchas colisiones en un bucket de HashMap?**
   - Desde Java 8, cuando un bucket tiene 8+ entradas, la lista enlazada se convierte en un arbol rojo-negro, mejorando la busqueda de O(n) a O(log n). Se revierte a lista cuando baja de 6 entradas.

3. **Diferencia entre HashMap, LinkedHashMap y TreeMap?**
   - `HashMap`: sin orden, O(1). `LinkedHashMap`: orden de insercion/acceso, O(1). `TreeMap`: orden natural/comparator, O(log n), soporta navegacion.

4. **Explica computeIfAbsent vs putIfAbsent.**
   - `putIfAbsent(key, value)`: inserta el valor dado si la clave no existe. El valor se calcula siempre.
   - `computeIfAbsent(key, function)`: calcula el valor solo si la clave no existe (evaluacion lazy).

5. **Como implementarias un cache LRU con Map?**
   - Usando `LinkedHashMap` con `accessOrder=true` y sobreescribiendo `removeEldestEntry()` para limitar el tamano.

6. **Es seguro usar HashMap en un entorno multihilo? Que alternativas hay?**
   - No es seguro. Alternativas: `ConcurrentHashMap` (mejor rendimiento), `Collections.synchronizedMap()` (bloqueo global), `Hashtable` (legacy, no recomendado).

7. **Que es el "treeification" en HashMap?**
   - El proceso de convertir una lista enlazada en un arbol rojo-negro dentro de un bucket cuando hay 8+ colisiones. Requiere que las claves sean `Comparable` o se use el `identityHashCode` como fallback.

---

## Enlaces oficiales

- [Map - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html)
- [HashMap - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html)
- [LinkedHashMap - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedHashMap.html)
- [TreeMap - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/TreeMap.html)
- [ConcurrentHashMap - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html)
- [EnumMap - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/EnumMap.html)
- [SequencedMap - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/SequencedMap.html)
- [The Map Interface - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/collections/interfaces/map.html)
