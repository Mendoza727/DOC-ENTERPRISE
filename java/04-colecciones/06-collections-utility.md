# 06 - Clases de Utilidad: Collections y Arrays

## Tabla de contenidos

1. [Introduccion](#introduccion)
2. [Clase Collections](#clase-collections)
3. [Ordenamiento](#ordenamiento)
4. [Busqueda](#busqueda)
5. [Mezcla y rotacion](#mezcla-y-rotacion)
6. [Colecciones inmutables y no modificables](#colecciones-inmutables-y-no-modificables)
7. [Colecciones sincronizadas](#colecciones-sincronizadas)
8. [Colecciones singleton y vacias](#colecciones-singleton-y-vacias)
9. [Clase Arrays](#clase-arrays)
10. [Conversiones entre colecciones y arrays](#conversiones-entre-colecciones-y-arrays)
11. [Buenas practicas](#buenas-practicas)
12. [Errores comunes](#errores-comunes)
13. [Ejemplos empresariales](#ejemplos-empresariales)
14. [Checklist final](#checklist-final)
15. [Ejercicios propuestos](#ejercicios-propuestos)
16. [Preguntas frecuentes](#preguntas-frecuentes)
17. [Preguntas de entrevista](#preguntas-de-entrevista)
18. [Enlaces oficiales](#enlaces-oficiales)

---

## Introduccion

Java proporciona dos clases de utilidad fundamentales para trabajar con colecciones y arrays:

- **`java.util.Collections`**: Clase de utilidad con metodos estaticos para operar sobre colecciones (`List`, `Set`, `Map`)
- **`java.util.Arrays`**: Clase de utilidad con metodos estaticos para operar sobre arrays

Ambas clases tienen constructores privados y solo contienen metodos estaticos.

```mermaid
graph LR
    subgraph "Collections (java.util)"
        C1["sort / shuffle / reverse"]
        C2["min / max / frequency"]
        C3["binarySearch"]
        C4["unmodifiable*"]
        C5["synchronized*"]
        C6["singleton* / empty*"]
        C7["checkedCollection"]
        C8["disjoint / addAll"]
    end

    subgraph "Arrays (java.util)"
        A1["sort / parallelSort"]
        A2["binarySearch"]
        A3["copyOf / copyOfRange"]
        A4["fill / equals"]
        A5["asList"]
        A6["stream"]
        A7["toString / deepToString"]
        A8["mismatch / compare"]
    end
```

---

## Clase Collections

### Metodos principales

| Metodo | Descripcion | Complejidad |
|--------|-------------|:-----------:|
| `sort(List)` | Ordena la lista (natural order) | O(n log n) |
| `sort(List, Comparator)` | Ordena con comparador | O(n log n) |
| `shuffle(List)` | Mezcla aleatoriamente | O(n) |
| `reverse(List)` | Invierte el orden | O(n) |
| `swap(List, i, j)` | Intercambia dos elementos | O(1) |
| `rotate(List, distance)` | Rota los elementos | O(n) |
| `binarySearch(List, key)` | Busqueda binaria (lista ordenada) | O(log n) |
| `min(Collection)` | Elemento minimo | O(n) |
| `max(Collection)` | Elemento maximo | O(n) |
| `frequency(Collection, obj)` | Cuenta ocurrencias | O(n) |
| `disjoint(C1, C2)` | Sin elementos comunes? | O(n) |
| `addAll(Collection, T...)` | Agrega multiples elementos | O(k) |
| `fill(List, obj)` | Llena con un valor | O(n) |
| `nCopies(n, obj)` | Lista inmutable con n copias | O(1) |
| `replaceAll(List, old, new)` | Reemplaza ocurrencias | O(n) |
| `unmodifiableList/Set/Map` | Vista no modificable | O(1) |
| `synchronizedList/Set/Map` | Vista sincronizada | O(1) |
| `singletonList/Set/Map` | Coleccion de un solo elemento | O(1) |
| `emptyList/Set/Map` | Coleccion vacia inmutable | O(1) |

---

## Ordenamiento

### Collections.sort()

```java
/**
 * Ordenamiento con Collections.sort() y List.sort().
 */
public class OrdenamientoDemo {

    public static void main(String[] args) {
        // --- Orden natural ---
        List<String> nombres = new ArrayList<>(List.of("Diana", "Ana", "Carlos", "Beatriz"));

        // Opcion 1: Collections.sort()
        Collections.sort(nombres);
        System.out.println("Natural: " + nombres); // [Ana, Beatriz, Carlos, Diana]

        // Opcion 2: List.sort() (Java 8+, preferido)
        nombres.sort(Comparator.naturalOrder());

        // --- Orden inverso ---
        nombres.sort(Comparator.reverseOrder());
        System.out.println("Inverso: " + nombres); // [Diana, Carlos, Beatriz, Ana]

        // --- Con Comparator personalizado ---
        // Por longitud del nombre
        nombres.sort(Comparator.comparingInt(String::length));
        System.out.println("Por longitud: " + nombres); // [Ana, Diana, Carlos, Beatriz]

        // Por longitud descendente, luego alfabetico
        nombres.sort(
            Comparator.comparingInt(String::length).reversed()
                      .thenComparing(Comparator.naturalOrder())
        );
        System.out.println("Longitud desc + alfa: " + nombres);

        // --- Con numeros ---
        List<Integer> numeros = new ArrayList<>(List.of(5, 2, 8, 1, 9, 3));
        Collections.sort(numeros);
        System.out.println("Numeros: " + numeros); // [1, 2, 3, 5, 8, 9]

        // --- Con objetos personalizados ---
        record Empleado(String nombre, double salario) {}

        List<Empleado> empleados = new ArrayList<>(List.of(
            new Empleado("Ana", 55000),
            new Empleado("Carlos", 48000),
            new Empleado("Diana", 62000),
            new Empleado("Beatriz", 55000)
        ));

        // Ordenar por salario descendente
        empleados.sort(Comparator.comparingDouble(Empleado::salario).reversed());
        System.out.println("\nPor salario desc:");
        empleados.forEach(e -> System.out.println("  %s: $%.0f".formatted(e.nombre(), e.salario())));

        // Ordenar por salario desc, empates por nombre asc
        empleados.sort(
            Comparator.comparingDouble(Empleado::salario).reversed()
                      .thenComparing(Empleado::nombre)
        );
    }
}
```

### Collections.shuffle()

```java
/**
 * shuffle: mezcla aleatoria de elementos.
 */
public class ShuffleDemo {

    public static void main(String[] args) {
        List<String> cartas = new ArrayList<>();
        String[] palos = {"Oros", "Copas", "Espadas", "Bastos"};
        String[] valores = {"As", "2", "3", "4", "5", "6", "7", "Sota", "Caballo", "Rey"};

        for (String palo : palos) {
            for (String valor : valores) {
                cartas.add(valor + " de " + palo);
            }
        }

        // Mezclar
        Collections.shuffle(cartas);
        System.out.println("Primeras 5 cartas: " + cartas.subList(0, 5));

        // Mezclar con semilla (reproducible)
        Collections.shuffle(cartas, new Random(42));
        System.out.println("Con semilla 42: " + cartas.subList(0, 5));
    }
}
```

### Collections.reverse() y Collections.rotate()

```java
/**
 * reverse y rotate.
 */
public class ReverseRotateDemo {

    public static void main(String[] args) {
        List<Integer> numeros = new ArrayList<>(List.of(1, 2, 3, 4, 5));

        // Invertir
        Collections.reverse(numeros);
        System.out.println("Invertido: " + numeros); // [5, 4, 3, 2, 1]

        // Rotar (distancia positiva = hacia la derecha)
        List<Integer> rotacion = new ArrayList<>(List.of(1, 2, 3, 4, 5));
        Collections.rotate(rotacion, 2);
        System.out.println("Rotacion +2: " + rotacion); // [4, 5, 1, 2, 3]

        // Rotar (distancia negativa = hacia la izquierda)
        rotacion = new ArrayList<>(List.of(1, 2, 3, 4, 5));
        Collections.rotate(rotacion, -1);
        System.out.println("Rotacion -1: " + rotacion); // [2, 3, 4, 5, 1]

        // swap: intercambiar dos elementos
        List<String> letras = new ArrayList<>(List.of("A", "B", "C", "D"));
        Collections.swap(letras, 0, 3);
        System.out.println("Swap 0,3: " + letras); // [D, B, C, A]
    }
}
```

---

## Busqueda

### Collections.binarySearch()

```java
/**
 * Busqueda binaria con Collections.binarySearch().
 * REQUISITO: la lista DEBE estar ordenada.
 */
public class BusquedaBinariaDemo {

    public static void main(String[] args) {
        List<Integer> numeros = new ArrayList<>(List.of(10, 20, 30, 40, 50, 60, 70, 80, 90));

        // La lista ya esta ordenada
        int indice = Collections.binarySearch(numeros, 50);
        System.out.println("50 encontrado en indice: " + indice); // 4

        // Si no se encuentra, retorna -(punto_de_insercion) - 1
        int noEncontrado = Collections.binarySearch(numeros, 45);
        System.out.println("45 no encontrado, retorna: " + noEncontrado); // -5
        // El punto de insercion seria el indice 4 (donde iria el 45)
        // Resultado: -(4) - 1 = -5

        // Con Comparator
        List<String> nombres = new ArrayList<>(List.of("ana", "beatriz", "carlos", "diana"));
        int idx = Collections.binarySearch(nombres, "carlos", String.CASE_INSENSITIVE_ORDER);
        System.out.println("carlos en indice: " + idx); // 2

        // PELIGRO: busqueda binaria en lista no ordenada da resultados incorrectos
        List<Integer> desordenada = List.of(5, 3, 1, 4, 2);
        int resultado = Collections.binarySearch(desordenada, 4);
        System.out.println("Resultado en lista desordenada (impredecible): " + resultado);
    }
}
```

### min, max, frequency

```java
/**
 * Metodos de consulta: min, max, frequency, disjoint.
 */
public class ConsultasCollections {

    public static void main(String[] args) {
        List<Integer> numeros = List.of(3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5);

        // min y max
        int minimo = Collections.min(numeros);
        int maximo = Collections.max(numeros);
        System.out.println("Min: " + minimo + ", Max: " + maximo); // 1, 9

        // Con Comparator
        List<String> nombres = List.of("Ana", "Carlos", "Beatriz", "Diana");
        String masCorto = Collections.min(nombres, Comparator.comparingInt(String::length));
        String masLargo = Collections.max(nombres, Comparator.comparingInt(String::length));
        System.out.println("Mas corto: " + masCorto + ", Mas largo: " + masLargo);

        // frequency: contar ocurrencias
        int frecuencia5 = Collections.frequency(numeros, 5);
        System.out.println("Frecuencia de 5: " + frecuencia5); // 3

        // disjoint: verificar si no tienen elementos en comun
        List<Integer> listA = List.of(1, 2, 3);
        List<Integer> listB = List.of(4, 5, 6);
        List<Integer> listC = List.of(3, 4, 5);
        System.out.println("A y B disjuntos? " + Collections.disjoint(listA, listB)); // true
        System.out.println("A y C disjuntos? " + Collections.disjoint(listA, listC)); // false

        // addAll: agregar multiples elementos
        List<String> colores = new ArrayList<>();
        Collections.addAll(colores, "Rojo", "Verde", "Azul");
        System.out.println("Colores: " + colores);

        // fill: llenar con un valor
        List<String> llena = new ArrayList<>(List.of("A", "B", "C"));
        Collections.fill(llena, "X");
        System.out.println("Llena: " + llena); // [X, X, X]

        // nCopies: lista inmutable con N copias
        List<String> copias = Collections.nCopies(5, "Default");
        System.out.println("nCopies: " + copias); // [Default, Default, Default, Default, Default]

        // replaceAll: reemplazar ocurrencias
        List<String> datos = new ArrayList<>(List.of("A", "B", "A", "C", "A"));
        Collections.replaceAll(datos, "A", "Z");
        System.out.println("replaceAll: " + datos); // [Z, B, Z, C, Z]
    }
}
```

---

## Mezcla y rotacion

Ya cubiertos en la seccion de ordenamiento. Resumen adicional:

```java
/**
 * Operaciones de manipulacion de listas.
 */
public class ManipulacionListas {

    public static void main(String[] args) {
        // copy: copiar elementos de una lista a otra
        List<String> fuente = List.of("A", "B", "C");
        List<String> destino = new ArrayList<>(Arrays.asList("X", "X", "X", "X", "X"));
        // La lista destino debe ser al menos tan grande como la fuente
        Collections.copy(destino, fuente);
        System.out.println("copy: " + destino); // [A, B, C, X, X]

        // indexOfSubList / lastIndexOfSubList
        List<Integer> principal = List.of(1, 2, 3, 4, 5, 1, 2, 3);
        List<Integer> sub = List.of(1, 2, 3);
        int primera = Collections.indexOfSubList(principal, sub);
        int ultima = Collections.lastIndexOfSubList(principal, sub);
        System.out.println("indexOfSubList: " + primera);     // 0
        System.out.println("lastIndexOfSubList: " + ultima); // 5

        // checkedCollection: coleccion con verificacion de tipo en runtime
        List<String> segura = Collections.checkedList(new ArrayList<>(), String.class);
        segura.add("valido");
        // Util cuando se pasa la coleccion a codigo legacy que usa raw types
    }
}
```

---

## Colecciones inmutables y no modificables

### Collections.unmodifiable*

```java
/**
 * Colecciones no modificables vs inmutables.
 */
public class InmutablesDemo {

    public static void main(String[] args) {
        // --- Collections.unmodifiableList: VISTA no modificable ---
        List<String> original = new ArrayList<>(List.of("A", "B", "C"));
        List<String> vista = Collections.unmodifiableList(original);

        // vista.add("D"); // UnsupportedOperationException
        original.add("D"); // La original SI se puede modificar
        System.out.println("Vista refleja cambios: " + vista); // [A, B, C, D]

        // --- List.of(): VERDADERAMENTE inmutable ---
        List<String> inmutable = List.of("X", "Y", "Z");
        // inmutable.add("W"); // UnsupportedOperationException
        // No hay "original" que pueda modificar

        // --- List.copyOf(): COPIA inmutable ---
        List<String> copiaInmutable = List.copyOf(original);
        original.add("E");
        System.out.println("Copia no afectada: " + copiaInmutable); // [A, B, C, D]
        System.out.println("Original: " + original); // [A, B, C, D, E]

        // --- Lo mismo aplica para Set y Map ---
        Map<String, Integer> mapaOriginal = new HashMap<>(Map.of("A", 1));
        Map<String, Integer> mapaVista = Collections.unmodifiableMap(mapaOriginal);
        Map<String, Integer> mapaCopia = Map.copyOf(mapaOriginal);

        mapaOriginal.put("B", 2);
        System.out.println("Vista del mapa: " + mapaVista);  // {A=1, B=2} (refleja cambio)
        System.out.println("Copia del mapa: " + mapaCopia); // {A=1} (no afectada)
    }
}
```

```mermaid
graph TD
    subgraph "unmodifiableList (vista)"
        V["Vista<br/>(no modificable)"] --> O["Original<br/>(modificable)"]
        O -->|"cambios se reflejan"| V
    end

    subgraph "List.of() / List.copyOf()"
        I["Lista inmutable<br/>(independiente)"]
    end

    style V fill:#ffccbc
    style O fill:#c8e6c9
    style I fill:#c8e6c9
```

### Tabla comparativa de inmutabilidad

| Metodo | Tipo | Refleja cambios en original | Permite null | Desde |
|--------|------|:---------------------------:|:------------:|:-----:|
| `Collections.unmodifiableList()` | Vista | **Si** | Si | Java 1.2 |
| `List.of()` | Nueva inmutable | N/A | No | Java 9 |
| `List.copyOf()` | Copia inmutable | **No** | No | Java 10 |
| `Arrays.asList()` | Tamano fijo, respaldada | Parcial* | Si | Java 1.2 |

> *`Arrays.asList()` permite `set()` pero no `add()`/`remove()`.

---

## Colecciones sincronizadas

### Collections.synchronized*

```java
/**
 * Colecciones sincronizadas para entornos multihilo.
 */
public class SincronizadasDemo {

    public static void main(String[] args) {
        // Envolver una lista en una version sincronizada
        List<String> listaSinc = Collections.synchronizedList(new ArrayList<>());
        Set<String> setSinc = Collections.synchronizedSet(new HashSet<>());
        Map<String, Integer> mapaSinc = Collections.synchronizedMap(new HashMap<>());

        // Operaciones individuales son thread-safe
        listaSinc.add("A"); // Thread-safe
        listaSinc.get(0);   // Thread-safe

        // CUIDADO: la iteracion NO es automaticamente thread-safe
        // Debes sincronizar manualmente
        synchronized (listaSinc) {
            for (String s : listaSinc) {
                System.out.println(s);
            }
        }

        // ALTERNATIVA MODERNA para alta concurrencia:
        // ConcurrentHashMap en vez de synchronizedMap
        Map<String, Integer> concurrente = new java.util.concurrent.ConcurrentHashMap<>();

        // CopyOnWriteArrayList en vez de synchronizedList (para muchas lecturas)
        List<String> copyOnWrite = new java.util.concurrent.CopyOnWriteArrayList<>();
    }
}
```

### Comparacion: synchronized vs concurrent

| Aspecto | `Collections.synchronized*` | `Concurrent*` |
|---------|:--------------------------:|:-------------:|
| Granularidad del bloqueo | Toda la coleccion | Por segmento/operacion |
| Rendimiento lectura | Bloqueante | **No bloqueante** |
| Iterador | Fail-fast | Weakly consistent |
| Iteracion segura | Requiere `synchronized` manual | **Automatica** |
| Complejidad de uso | Simple | Simple |
| Rendimiento concurrente | Bajo | **Alto** |

---

## Colecciones singleton y vacias

```java
/**
 * Colecciones singleton (un elemento) y vacias.
 */
public class SingletonVaciasDemo {

    public static void main(String[] args) {
        // --- Colecciones vacias (inmutables) ---
        // Pre-Java 9
        List<String> listaVacia = Collections.emptyList();
        Set<String> setVacio = Collections.emptySet();
        Map<String, Integer> mapaVacio = Collections.emptyMap();

        // Java 9+ (preferido)
        List<String> listaVacia2 = List.of();
        Set<String> setVacio2 = Set.of();
        Map<String, Integer> mapaVacio2 = Map.of();

        // Utiles para retornar colecciones vacias sin crear objetos nuevos
        // Collections.emptyList() siempre retorna la misma instancia
        System.out.println(listaVacia == Collections.emptyList()); // true

        // --- Colecciones singleton (un solo elemento, inmutables) ---
        List<String> unElemento = Collections.singletonList("unico");
        Set<String> unSet = Collections.singleton("unico");
        Map<String, Integer> unMapa = Collections.singletonMap("clave", 42);

        // Java 9+ (preferido)
        List<String> unElemento2 = List.of("unico");
        Set<String> unSet2 = Set.of("unico");
        Map<String, Integer> unMapa2 = Map.of("clave", 42);

        // Caso de uso comun: retornar coleccion vacia en vez de null
        // INCORRECTO
        // return null; // Obliga al llamador a verificar null

        // CORRECTO
        // return Collections.emptyList(); // o List.of()

        // nCopies: N copias del mismo elemento (inmutable)
        List<Integer> ceros = Collections.nCopies(10, 0);
        System.out.println("nCopies: " + ceros); // [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
    }
}
```

---

## Clase Arrays

### Metodos principales

| Metodo | Descripcion |
|--------|-------------|
| `sort(array)` | Ordena el array |
| `parallelSort(array)` | Ordena en paralelo (multihilo) |
| `binarySearch(array, key)` | Busqueda binaria |
| `copyOf(array, newLength)` | Copia con nuevo tamano |
| `copyOfRange(array, from, to)` | Copia de un rango |
| `fill(array, value)` | Llena con un valor |
| `equals(a, b)` | Compara dos arrays |
| `deepEquals(a, b)` | Compara arrays multidimensionales |
| `toString(array)` | Representacion como String |
| `deepToString(array)` | toString para arrays multidimensionales |
| `asList(array)` | Convierte a List (tamano fijo) |
| `stream(array)` | Crea un Stream desde el array |
| `mismatch(a, b)` | Indice de la primera diferencia |
| `compare(a, b)` | Comparacion lexicografica |
| `hashCode(array)` | Hash basado en contenido |

### Ejemplos

```java
import java.util.Arrays;

/**
 * Operaciones con Arrays.
 */
public class ArraysDemo {

    public static void main(String[] args) {
        // --- sort ---
        int[] numeros = {5, 2, 8, 1, 9, 3};
        Arrays.sort(numeros);
        System.out.println("Sorted: " + Arrays.toString(numeros)); // [1, 2, 3, 5, 8, 9]

        // sort parcial
        int[] parcial = {5, 2, 8, 1, 9, 3};
        Arrays.sort(parcial, 1, 4); // Ordena solo indices 1 a 3
        System.out.println("Parcial: " + Arrays.toString(parcial)); // [5, 1, 2, 8, 9, 3]

        // parallelSort (para arrays grandes, usa ForkJoinPool)
        int[] grande = new int[1_000_000];
        Arrays.setAll(grande, i -> (int)(Math.random() * 1_000_000));
        Arrays.parallelSort(grande); // Multihilo, eficiente para arrays grandes

        // sort con Comparator (solo arrays de objetos)
        String[] palabras = {"banana", "cereza", "manzana", "durazno"};
        Arrays.sort(palabras, Comparator.comparingInt(String::length));
        System.out.println("Por longitud: " + Arrays.toString(palabras));

        // --- binarySearch ---
        int[] ordenado = {10, 20, 30, 40, 50};
        int idx = Arrays.binarySearch(ordenado, 30);
        System.out.println("30 en indice: " + idx); // 2

        // --- copyOf y copyOfRange ---
        int[] original = {1, 2, 3, 4, 5};
        int[] copia = Arrays.copyOf(original, 3);     // [1, 2, 3]
        int[] ampliada = Arrays.copyOf(original, 8);   // [1, 2, 3, 4, 5, 0, 0, 0]
        int[] rango = Arrays.copyOfRange(original, 1, 4); // [2, 3, 4]
        System.out.println("copyOf(3): " + Arrays.toString(copia));
        System.out.println("copyOf(8): " + Arrays.toString(ampliada));
        System.out.println("copyOfRange: " + Arrays.toString(rango));

        // --- fill ---
        int[] lleno = new int[5];
        Arrays.fill(lleno, 42);
        System.out.println("fill: " + Arrays.toString(lleno)); // [42, 42, 42, 42, 42]

        // fill parcial
        Arrays.fill(lleno, 1, 4, 0);
        System.out.println("fill parcial: " + Arrays.toString(lleno)); // [42, 0, 0, 0, 42]

        // --- equals ---
        int[] a = {1, 2, 3};
        int[] b = {1, 2, 3};
        int[] c = {1, 2, 4};
        System.out.println("a.equals(b): " + Arrays.equals(a, b)); // true
        System.out.println("a.equals(c): " + Arrays.equals(a, c)); // false

        // deepEquals para arrays multidimensionales
        int[][] matrix1 = {{1, 2}, {3, 4}};
        int[][] matrix2 = {{1, 2}, {3, 4}};
        System.out.println("deepEquals: " + Arrays.deepEquals(matrix1, matrix2)); // true

        // --- toString y deepToString ---
        System.out.println(Arrays.toString(a));           // [1, 2, 3]
        System.out.println(Arrays.deepToString(matrix1)); // [[1, 2], [3, 4]]

        // --- mismatch (Java 9+) ---
        int[] x = {1, 2, 3, 4, 5};
        int[] y = {1, 2, 9, 4, 5};
        int diff = Arrays.mismatch(x, y);
        System.out.println("Primera diferencia en indice: " + diff); // 2

        // --- compare (Java 9+): comparacion lexicografica ---
        int cmp = Arrays.compare(new int[]{1, 2, 3}, new int[]{1, 2, 4});
        System.out.println("compare: " + cmp); // negativo (primer array es "menor")

        // --- setAll / parallelSetAll ---
        int[] generado = new int[10];
        Arrays.setAll(generado, i -> i * i); // Genera cuadrados
        System.out.println("setAll: " + Arrays.toString(generado)); // [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

        // --- stream ---
        int suma = Arrays.stream(numeros).sum();
        double promedio = Arrays.stream(numeros).average().orElse(0);
        System.out.println("Suma: " + suma + ", Promedio: " + promedio);
    }
}
```

---

## Conversiones entre colecciones y arrays

```java
/**
 * Conversiones entre arrays, listas, sets y maps.
 */
public class ConversionesDemo {

    public static void main(String[] args) {
        // ============================
        // ARRAY -> COLECCION
        // ============================

        String[] array = {"A", "B", "C", "D"};

        // Array -> List (tamano fijo, respaldada por el array)
        List<String> listaFija = Arrays.asList(array);
        // Cambios en la lista afectan al array y viceversa
        listaFija.set(0, "Z"); // Modifica array[0]
        System.out.println("Array despues: " + Arrays.toString(array)); // [Z, B, C, D]

        // Array -> List (modificable, copia independiente)
        List<String> listaModificable = new ArrayList<>(Arrays.asList(array));
        listaModificable.add("E"); // OK

        // Array -> List (inmutable, Java 9+)
        String[] array2 = {"X", "Y", "Z"};
        List<String> listaInmutable = List.of(array2);

        // Array -> Set
        Set<String> setDesdeArray = new HashSet<>(Arrays.asList(array));
        Set<String> setInmutable = Set.of(array2); // Java 9+

        // Array de primitivos -> List<Wrapper>
        int[] primitivos = {1, 2, 3, 4, 5};
        List<Integer> listaInt = Arrays.stream(primitivos)
            .boxed()
            .toList(); // Java 16+
        System.out.println("Primitivos -> List: " + listaInt);

        // ============================
        // COLECCION -> ARRAY
        // ============================

        List<String> lista = List.of("A", "B", "C");

        // List -> Array (forma moderna, Java 11+)
        String[] arrayDesdeList = lista.toArray(String[]::new);

        // List -> Array (forma clasica)
        String[] arrayDesdeList2 = lista.toArray(new String[0]);

        // List -> Array de primitivos
        List<Integer> numeros = List.of(1, 2, 3, 4, 5);
        int[] primitivosDesdeList = numeros.stream()
            .mapToInt(Integer::intValue)
            .toArray();
        System.out.println("List -> primitivos: " + Arrays.toString(primitivosDesdeList));

        // ============================
        // ENTRE COLECCIONES
        // ============================

        // List -> Set (elimina duplicados)
        List<String> conDups = List.of("A", "B", "A", "C", "B");
        Set<String> sinDups = new HashSet<>(conDups);
        Set<String> sinDupsOrdenado = new LinkedHashSet<>(conDups); // Mantiene orden

        // Set -> List
        List<String> desdeSet = new ArrayList<>(sinDupsOrdenado);

        // List -> Map (con Stream)
        record Persona(String nombre, int edad) {}
        List<Persona> personas = List.of(
            new Persona("Ana", 30),
            new Persona("Carlos", 25)
        );
        Map<String, Persona> mapa = personas.stream()
            .collect(java.util.stream.Collectors.toMap(Persona::nombre, p -> p));

        // Map -> List de entries
        Map<String, Integer> edades = Map.of("Ana", 30, "Carlos", 25);
        List<Map.Entry<String, Integer>> entries = new ArrayList<>(edades.entrySet());

        // Map -> List de claves
        List<String> claves = new ArrayList<>(edades.keySet());

        // Map -> List de valores
        List<Integer> valores = new ArrayList<>(edades.values());

        System.out.println("Claves: " + claves);
        System.out.println("Valores: " + valores);
    }
}
```

### Diagrama de conversiones

```mermaid
flowchart TD
    Array["Array"] -->|"Arrays.asList()"| ListFija["List (tamano fijo)"]
    Array -->|"new ArrayList(Arrays.asList())"| ListMod["List (modificable)"]
    Array -->|"List.of()"| ListInm["List (inmutable)"]
    Array -->|"new HashSet(Arrays.asList())"| SetMod["Set"]
    Array -->|"Arrays.stream().boxed()"| Stream["Stream"]

    List["List"] -->|"toArray(T[]::new)"| ArrayOut["Array"]
    List -->|"new HashSet(list)"| SetFromList["Set"]
    List -->|"stream().collect()"| MapFromList["Map"]
    List -->|"new LinkedHashSet(list)"| SetOrdenado["Set (sin dups, orden)"]

    Set["Set"] -->|"new ArrayList(set)"| ListFromSet["List"]
    Set -->|"toArray(T[]::new)"| ArrayFromSet["Array"]

    Map["Map"] -->|"new ArrayList(keySet())"| ListKeys["List de claves"]
    Map -->|"new ArrayList(values())"| ListValues["List de valores"]
    Map -->|"new ArrayList(entrySet())"| ListEntries["List de entries"]

    style Array fill:#ffccbc
    style List fill:#c8e6c9
    style Set fill:#fff9c4
    style Map fill:#b3e5fc
```

---

## Buenas practicas

### 1. Retornar colecciones vacias en vez de null

```java
// INCORRECTO
public List<String> buscarNombres(String filtro) {
    if (filtro == null) return null; // Obliga al llamador a verificar null
}

// CORRECTO
public List<String> buscarNombres(String filtro) {
    if (filtro == null) return List.of(); // Coleccion vacia inmutable
    // o return Collections.emptyList();
}
```

### 2. Usar List.sort() en vez de Collections.sort()

```java
// MODERNO (Java 8+)
lista.sort(Comparator.naturalOrder());
lista.sort(Comparator.comparing(Persona::nombre));

// ANTIGUO
Collections.sort(lista);
Collections.sort(lista, comparator);
```

### 3. Copias defensivas en APIs publicas

```java
public class Servicio {
    private final List<String> datos;

    public Servicio(List<String> datos) {
        // Copia defensiva: no guardar referencia al original
        this.datos = List.copyOf(datos); // Inmutable
    }

    public List<String> getDatos() {
        // Retornar copia inmutable
        return List.copyOf(datos); // o Collections.unmodifiableList(datos)
    }
}
```

### 4. Usar toArray(T[]::new) en vez de toArray(new T[0])

```java
// MODERNO (Java 11+, mas claro)
String[] array = lista.toArray(String[]::new);

// CLASICO (funciona en todas las versiones)
String[] array = lista.toArray(new String[0]);

// INCORRECTO (crea array innecesariamente grande)
String[] array = lista.toArray(new String[lista.size()]); // No recomendado
```

### 5. Usar Arrays.stream() para operaciones sobre arrays

```java
int[] numeros = {1, 2, 3, 4, 5};

// Stream de primitivos
int suma = Arrays.stream(numeros).sum();
int max = Arrays.stream(numeros).max().orElse(0);
double promedio = Arrays.stream(numeros).average().orElse(0);

// Filtrar y recolectar
int[] pares = Arrays.stream(numeros)
    .filter(n -> n % 2 == 0)
    .toArray();
```

---

## Errores comunes

### 1. Confundir Arrays.asList() con una lista completamente modificable

```java
List<String> lista = Arrays.asList("A", "B", "C");
lista.set(0, "Z");  // OK (modifica elementos)
lista.add("D");     // UnsupportedOperationException! (no puede cambiar tamano)
lista.remove(0);    // UnsupportedOperationException!

// Solucion: envolver en ArrayList
List<String> modificable = new ArrayList<>(Arrays.asList("A", "B", "C"));
```

### 2. Busqueda binaria en lista no ordenada

```java
List<Integer> desordenada = List.of(5, 3, 1, 4, 2);
// INCORRECTO: resultado impredecible
int idx = Collections.binarySearch(desordenada, 4);

// CORRECTO: ordenar primero
List<Integer> ordenada = new ArrayList<>(desordenada);
Collections.sort(ordenada);
int idx2 = Collections.binarySearch(ordenada, 4); // 3
```

### 3. Olvidar sincronizar la iteracion de colecciones sincronizadas

```java
List<String> sinc = Collections.synchronizedList(new ArrayList<>());
sinc.add("A");
sinc.add("B");

// INCORRECTO: la iteracion NO es thread-safe automaticamente
for (String s : sinc) { // Posible ConcurrentModificationException
    System.out.println(s);
}

// CORRECTO
synchronized (sinc) {
    for (String s : sinc) {
        System.out.println(s);
    }
}
```

### 4. Confundir unmodifiable con inmutable

```java
List<String> original = new ArrayList<>(List.of("A", "B"));
List<String> vista = Collections.unmodifiableList(original);

original.add("C"); // Modifica la lista subyacente
System.out.println(vista); // [A, B, C] - La vista refleja el cambio!

// Para verdadera inmutabilidad, usar List.of() o List.copyOf()
```

### 5. Usar Arrays.equals() con arrays multidimensionales

```java
int[][] a = {{1, 2}, {3, 4}};
int[][] b = {{1, 2}, {3, 4}};

System.out.println(Arrays.equals(a, b));     // false! (compara referencias de sub-arrays)
System.out.println(Arrays.deepEquals(a, b)); // true (compara contenido recursivamente)
```

---

## Ejemplos empresariales

### Procesador de datos CSV con ordenamiento multiple

```java
import java.util.*;
import java.util.stream.Collectors;

/**
 * Ejemplo empresarial: Procesamiento y ordenamiento de datos CSV
 * usando Collections y Arrays.
 */
public class ProcesadorCSV {

    public record RegistroVenta(
        String fecha,
        String vendedor,
        String producto,
        int cantidad,
        double precioUnitario
    ) {
        public double total() {
            return cantidad * precioUnitario;
        }
    }

    /**
     * Ordena registros segun multiples criterios encadenados.
     */
    public static List<RegistroVenta> ordenarMultiple(
            List<RegistroVenta> registros, String... criterios) {

        Comparator<RegistroVenta> comparator = null;

        for (String criterio : criterios) {
            Comparator<RegistroVenta> actual = switch (criterio.toLowerCase()) {
                case "fecha" -> Comparator.comparing(RegistroVenta::fecha);
                case "fecha_desc" -> Comparator.comparing(RegistroVenta::fecha).reversed();
                case "vendedor" -> Comparator.comparing(RegistroVenta::vendedor);
                case "producto" -> Comparator.comparing(RegistroVenta::producto);
                case "total" -> Comparator.comparingDouble(RegistroVenta::total);
                case "total_desc" -> Comparator.comparingDouble(RegistroVenta::total).reversed();
                case "cantidad" -> Comparator.comparingInt(RegistroVenta::cantidad);
                case "cantidad_desc" -> Comparator.comparingInt(RegistroVenta::cantidad).reversed();
                default -> throw new IllegalArgumentException("Criterio desconocido: " + criterio);
            };

            comparator = (comparator == null) ? actual : comparator.thenComparing(actual);
        }

        List<RegistroVenta> resultado = new ArrayList<>(registros);
        if (comparator != null) {
            resultado.sort(comparator);
        }
        return Collections.unmodifiableList(resultado);
    }

    /**
     * Genera estadisticas agrupadas.
     */
    public static Map<String, DoubleSummaryStatistics> estadisticasPorCampo(
            List<RegistroVenta> registros,
            java.util.function.Function<RegistroVenta, String> agrupador) {

        return registros.stream()
            .collect(Collectors.groupingBy(
                agrupador,
                TreeMap::new,
                Collectors.summarizingDouble(RegistroVenta::total)
            ));
    }

    public static void main(String[] args) {
        List<RegistroVenta> ventas = List.of(
            new RegistroVenta("2024-01-15", "Ana", "Laptop", 2, 899.99),
            new RegistroVenta("2024-01-15", "Carlos", "Monitor", 5, 349.99),
            new RegistroVenta("2024-01-16", "Ana", "Teclado", 10, 79.99),
            new RegistroVenta("2024-01-16", "Carlos", "Laptop", 1, 899.99),
            new RegistroVenta("2024-01-17", "Diana", "Monitor", 3, 349.99),
            new RegistroVenta("2024-01-17", "Ana", "Raton", 20, 29.99)
        );

        // Ordenar por total descendente
        System.out.println("=== Por total (descendente) ===");
        ordenarMultiple(ventas, "total_desc").forEach(v ->
            System.out.println("  %s | %s | %s | $%.2f".formatted(
                v.fecha(), v.vendedor(), v.producto(), v.total()))
        );

        // Ordenar por vendedor, luego por fecha
        System.out.println("\n=== Por vendedor, luego fecha ===");
        ordenarMultiple(ventas, "vendedor", "fecha").forEach(v ->
            System.out.println("  %s | %s | $%.2f".formatted(v.vendedor(), v.fecha(), v.total()))
        );

        // Estadisticas por vendedor
        System.out.println("\n=== Estadisticas por vendedor ===");
        estadisticasPorCampo(ventas, RegistroVenta::vendedor).forEach((vendedor, stats) ->
            System.out.println("  %s: ventas=%d, total=$%,.2f, promedio=$%,.2f, max=$%,.2f".formatted(
                vendedor, stats.getCount(), stats.getSum(), stats.getAverage(), stats.getMax()))
        );

        // Buscar el registro con mayor venta
        RegistroVenta maxVenta = Collections.max(ventas,
            Comparator.comparingDouble(RegistroVenta::total));
        System.out.println("\nMayor venta: %s (%s) - $%.2f".formatted(
            maxVenta.vendedor(), maxVenta.producto(), maxVenta.total()));
    }
}
```

### Utilidad de transformacion de colecciones

```java
import java.util.*;
import java.util.function.*;
import java.util.stream.Collectors;

/**
 * Ejemplo empresarial: Clase de utilidad para transformaciones comunes
 * de colecciones en aplicaciones empresariales.
 */
public final class CollectionUtils {

    private CollectionUtils() {} // No instanciable

    /**
     * Particiona una lista en sublistas de tamano maximo especificado.
     * Util para procesamiento por lotes (batch processing).
     */
    public static <T> List<List<T>> particionar(List<T> lista, int tamano) {
        if (tamano <= 0) throw new IllegalArgumentException("Tamano debe ser positivo");
        if (lista.isEmpty()) return List.of();

        List<List<T>> particiones = new ArrayList<>();
        for (int i = 0; i < lista.size(); i += tamano) {
            particiones.add(List.copyOf(
                lista.subList(i, Math.min(i + tamano, lista.size()))
            ));
        }
        return Collections.unmodifiableList(particiones);
    }

    /**
     * Encuentra los N elementos mas frecuentes en una coleccion.
     */
    public static <T> List<Map.Entry<T, Long>> topFrecuentes(Collection<T> coleccion, int n) {
        return coleccion.stream()
            .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()))
            .entrySet().stream()
            .sorted(Map.Entry.<T, Long>comparingByValue().reversed())
            .limit(n)
            .toList();
    }

    /**
     * Transforma un Map intercambiando claves y valores.
     * Si hay valores duplicados, se usa el merge function.
     */
    public static <K, V> Map<V, K> invertirMapa(Map<K, V> mapa) {
        Map<V, K> invertido = new LinkedHashMap<>();
        mapa.forEach((k, v) -> invertido.putIfAbsent(v, k));
        return Collections.unmodifiableMap(invertido);
    }

    /**
     * Crea un histograma (mapa de frecuencias) de los elementos.
     */
    public static <T> Map<T, Integer> histograma(Collection<T> coleccion) {
        Map<T, Integer> hist = new LinkedHashMap<>();
        for (T elemento : coleccion) {
            hist.merge(elemento, 1, Integer::sum);
        }
        return Collections.unmodifiableMap(hist);
    }

    /**
     * Zip: combina dos listas en una lista de pares.
     */
    public static <A, B> List<Map.Entry<A, B>> zip(List<A> a, List<B> b) {
        int tamano = Math.min(a.size(), b.size());
        List<Map.Entry<A, B>> resultado = new ArrayList<>(tamano);
        for (int i = 0; i < tamano; i++) {
            resultado.add(Map.entry(a.get(i), b.get(i)));
        }
        return Collections.unmodifiableList(resultado);
    }

    public static void main(String[] args) {
        // Particionar
        List<Integer> numeros = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
        System.out.println("=== Particiones de 3 ===");
        particionar(numeros, 3).forEach(p -> System.out.println("  " + p));
        // [1, 2, 3], [4, 5, 6], [7, 8, 9], [10]

        // Top frecuentes
        List<String> palabras = List.of("java", "python", "java", "go", "java", "python", "rust");
        System.out.println("\n=== Top 2 frecuentes ===");
        topFrecuentes(palabras, 2).forEach(e ->
            System.out.println("  %s: %d veces".formatted(e.getKey(), e.getValue()))
        );

        // Invertir mapa
        Map<String, Integer> original = Map.of("A", 1, "B", 2, "C", 3);
        System.out.println("\n=== Mapa invertido ===");
        System.out.println("  " + invertirMapa(original));

        // Histograma
        List<Character> letras = List.of('a', 'b', 'a', 'c', 'b', 'a');
        System.out.println("\n=== Histograma ===");
        histograma(letras).forEach((l, c) -> System.out.println("  '%c': %d".formatted(l, c)));

        // Zip
        List<String> nombres = List.of("Ana", "Carlos", "Diana");
        List<Integer> edades = List.of(30, 25, 35);
        System.out.println("\n=== Zip ===");
        zip(nombres, edades).forEach(e ->
            System.out.println("  %s tiene %d anos".formatted(e.getKey(), e.getValue()))
        );
    }
}
```

---

## Checklist final

- [ ] Uso `List.sort()` en vez de `Collections.sort()` (Java 8+)
- [ ] Uso `List.of()` / `Set.of()` / `Map.of()` para constantes inmutables
- [ ] Retorno colecciones vacias (`List.of()`) en vez de null
- [ ] Uso copias defensivas en constructores y getters de APIs publicas
- [ ] Se la diferencia entre `unmodifiable*` (vista) y `List.of/copyOf` (inmutable)
- [ ] Uso `toArray(String[]::new)` para convertir lista a array
- [ ] Se que `Arrays.asList()` retorna lista de tamano fijo
- [ ] Uso `Arrays.stream()` para operaciones sobre arrays
- [ ] Uso `Arrays.deepEquals()` y `Arrays.deepToString()` para arrays multidimensionales
- [ ] Sincronizo manualmente la iteracion de colecciones sincronizadas
- [ ] Conozco `Collections.binarySearch()` y su requisito de lista ordenada

---

## Ejercicios propuestos

### Ejercicio 1: Mezcla ponderada
Implementa un metodo que tome una lista de elementos, cada uno con un "peso", y realice un shuffle ponderado donde los elementos con mayor peso tienen mayor probabilidad de aparecer al inicio.

### Ejercicio 2: Merge de listas ordenadas
Implementa un metodo que reciba N listas ordenadas y las combine en una sola lista ordenada. Usa `Collections.sort()` o un enfoque mas eficiente con `PriorityQueue`.

### Ejercicio 3: Generador de subconjuntos
Dado un array de enteros, genera todos los subconjuntos posibles (power set) usando combinaciones de `Arrays.copyOfRange()` y colecciones.

### Ejercicio 4: Procesamiento por lotes
Implementa un metodo `procesarEnLotes<T>(List<T>, int batchSize, Consumer<List<T>>)` que divida la lista en lotes y ejecute el procesador para cada lote. Usa `Collections.unmodifiableList()` para los lotes.

### Ejercicio 5: Diff de colecciones
Implementa un metodo que compare dos colecciones y retorne: elementos agregados, elementos eliminados y elementos comunes. Similar a un "diff" de versionamiento.

---

## Preguntas frecuentes

### Cual es la diferencia entre Collections.sort() y List.sort()?
`Collections.sort(list)` es un metodo estatico que internamente llama a `list.sort(null)`. `List.sort(comparator)` (Java 8+) es un metodo de instancia. Se prefiere `list.sort()` por ser mas idiomatico.

### Cuando usar parallelSort en vez de sort?
`Arrays.parallelSort()` es beneficioso para arrays grandes (tipicamente > 4,096 elementos). Para arrays pequenos, el overhead de la paralelizacion puede hacerlo mas lento que `sort()`.

### Collections.unmodifiableList vs List.copyOf?
`unmodifiableList()` crea una vista: cambios en la lista original se reflejan. `List.copyOf()` crea una copia independiente. Para verdadera inmutabilidad, usar `copyOf()`.

### Como crear una lista de tamano fijo con un valor por defecto?
```java
List<String> lista = new ArrayList<>(Collections.nCopies(10, "default"));
```

### Arrays.asList() es lo mismo que List.of()?
No. `Arrays.asList()` retorna una lista de tamano fijo respaldada por el array (permite `set()` pero no `add()`/`remove()`, permite null). `List.of()` retorna una lista completamente inmutable que no permite null.

---

## Preguntas de entrevista

1. **Diferencia entre `Collection` y `Collections`?**
   - `Collection` es una interfaz (raiz de la jerarquia). `Collections` es una clase de utilidad con metodos estaticos para operar sobre colecciones.

2. **Como funciona `Collections.synchronizedList()`?**
   - Envuelve la lista en un wrapper que sincroniza cada metodo individual. Sin embargo, la iteracion NO es automaticamente segura; requiere sincronizacion manual con `synchronized(lista)`.

3. **Cual es la diferencia entre `Arrays.sort()` y `Arrays.parallelSort()`?**
   - `sort()` usa un merge sort (TimSort para objetos, dual-pivot quicksort para primitivos). `parallelSort()` usa ForkJoinPool para dividir el trabajo en multiples hilos, beneficioso para arrays grandes.

4. **Como implementa Java internamente `Collections.sort()`?**
   - Usa TimSort (variante de merge sort), que es O(n log n) en el peor caso y O(n) en el mejor caso (datos casi ordenados). Es estable (mantiene el orden relativo de elementos iguales).

5. **Cual es la diferencia entre `Arrays.asList()`, `List.of()` y `List.copyOf()`?**
   - `Arrays.asList()`: tamano fijo, respaldada por array, permite set(), permite null.
   - `List.of()`: completamente inmutable, nueva instancia, no permite null.
   - `List.copyOf()`: copia inmutable de otra coleccion, no permite null.

---

## Enlaces oficiales

- [Collections - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collections.html)
- [Arrays - Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Arrays.html)
- [Algorithms - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/collections/algorithms/index.html)
