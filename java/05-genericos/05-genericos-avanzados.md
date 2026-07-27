# 05 - Genéricos Avanzados en Java

## Type Erasure en Detalle

El **type erasure** (borrado de tipos) es el proceso por el cual el compilador de Java elimina toda la información de tipos genéricos durante la compilación. Este mecanismo fue diseñado para mantener **retrocompatibilidad** con código pre-genéricos (Java 1.4 y anteriores).

### Reglas del Type Erasure

| Regla | Código fuente | Después del erasure |
|-------|--------------|---------------------|
| Tipo sin bound | `T` | `Object` |
| Tipo con bound | `T extends Number` | `Number` |
| Tipo con múltiples bounds | `T extends Number & Comparable` | `Number` (primer bound) |
| Wildcard sin bound | `?` | `Object` |
| Wildcard upper bounded | `? extends Number` | `Number` |
| Wildcard lower bounded | `? super Integer` | `Object` |

### Ejemplo paso a paso

```java
// --- CÓDIGO FUENTE ---
public class Almacen<T extends Comparable<T>> {
    private T valor;
    private List<T> items = new ArrayList<>();

    public T obtener() {
        return valor;
    }

    public void guardar(T item) {
        this.valor = item;
        items.add(item);
    }

    public <U extends Number> double convertir(U numero) {
        return numero.doubleValue();
    }
}

// --- DESPUÉS DEL TYPE ERASURE (lo que ve la JVM) ---
public class Almacen {
    private Comparable valor;            // T -> Comparable (primer bound)
    private List items = new ArrayList(); // List<T> -> List (raw)

    public Comparable obtener() {        // T -> Comparable
        return valor;
    }

    public void guardar(Comparable item) { // T -> Comparable
        this.valor = item;
        items.add(item);
    }

    public double convertir(Number numero) { // U -> Number (bound)
        return numero.doubleValue();
    }
}
```

### Casts insertados por el compilador

```java
// Lo que tú escribes:
Almacen<String> almacen = new Almacen<>();
almacen.guardar("Hola");
String valor = almacen.obtener();

// Lo que el compilador genera (pseudocódigo):
Almacen almacen = new Almacen();
almacen.guardar("Hola");
String valor = (String) almacen.obtener(); // Cast insertado automáticamente
```

### Diagrama del proceso completo

```mermaid
flowchart TD
    A["Código fuente con genéricos<br/>Almacen&lt;String&gt; a = new Almacen&lt;&gt;()"] --> B[Compilador javac]

    B --> C["1. Verificación de tipos<br/>¿String es Comparable? Sí"]
    C --> D["2. Type Erasure<br/>Eliminar &lt;String&gt;"]
    D --> E["3. Insertar casts<br/>(String) almacen.obtener()"]
    E --> F["4. Generar bridge methods<br/>(si hay herencia)"]
    F --> G["Bytecode final<br/>Sin información genérica"]

    G --> H["JVM ejecuta<br/>No sabe nada de genéricos"]

    style A fill:#e1f5fe
    style G fill:#fff3e0
    style H fill:#e8f5e9
```

## Bridge Methods (Métodos Puente)

Los **bridge methods** son métodos sintéticos generados por el compilador para mantener el polimorfismo correcto después del type erasure. Son necesarios cuando una clase genérica implementa o extiende otra y los tipos se fijan.

### ¿Por qué son necesarios?

```java
// Interface genérica
public interface Comparador<T> {
    int comparar(T a, T b);
}

// Implementación con tipo fijo
public class ComparadorString implements Comparador<String> {
    @Override
    public int comparar(String a, String b) {
        return a.compareTo(b);
    }
}
```

Después del type erasure, la interface `Comparador` tiene el método `comparar(Object, Object)`, pero `ComparadorString` tiene `comparar(String, String)`. Estas **no son la misma firma**. El compilador genera un bridge method para conectarlas:

```java
// Lo que el compilador genera en ComparadorString:
public class ComparadorString implements Comparador {

    // Método original del programador
    public int comparar(String a, String b) {
        return a.compareTo(b);
    }

    // BRIDGE METHOD generado por el compilador
    // Tiene la firma "borrada" de la interface
    @Override
    public int comparar(Object a, Object b) {
        return comparar((String) a, (String) b); // Delega al método real con cast
    }
}
```

### Cómo verificar bridge methods

```java
// Puedes ver los bridge methods usando reflexión
public class InspeccionarBridges {
    public static void main(String[] args) {
        for (Method m : ComparadorString.class.getDeclaredMethods()) {
            System.out.println(m.getName()
                + " - isBridge: " + m.isBridge()
                + " - params: " + Arrays.toString(m.getParameterTypes()));
        }
        // Output:
        // comparar - isBridge: false - params: [class java.lang.String, class java.lang.String]
        // comparar - isBridge: true  - params: [class java.lang.Object, class java.lang.Object]
    }
}
```

### Bridge methods con tipos de retorno covariantes

```java
public interface Productor<T> {
    T producir();
}

public class ProductorString implements Productor<String> {
    @Override
    public String producir() {  // Retorna String, no Object
        return "Hola";
    }
}

// El compilador genera:
public class ProductorString implements Productor {
    public String producir() {
        return "Hola";
    }

    // BRIDGE: retorno covariante
    public Object producir() {          // Bridge method
        return this.producir();         // Delega al método con retorno String
    }
    // Nota: en Java normal no puedes tener dos métodos con misma firma y diferente retorno,
    // pero la JVM sí lo permite en bytecode. Los bridge methods explotan esto.
}
```

### Diagrama de bridge methods

```mermaid
classDiagram
    class Comparador_T_ {
        <<interface>>
        +comparar(Object, Object) int
        Note: Después del erasure
    }

    class ComparadorString {
        +comparar(String, String) int
        +comparar(Object, Object) int
        Note: Bridge method generado
    }

    Comparador_T_ <|.. ComparadorString

    note for ComparadorString "El bridge method delega:<br/>comparar(Object a, Object b) {<br/>  return comparar((String)a, (String)b);<br/>}"
```

## Restricciones de los Genéricos

### Tabla completa de restricciones

| Restricción | Ejemplo que NO compila | Razón | Alternativa |
|------------|------------------------|-------|-------------|
| No primitivos | `List<int>` | Erasure usa Object | `List<Integer>` |
| No `new T()` | `T obj = new T()` | No hay info de tipo en runtime | `Class<T>.newInstance()` o `Supplier<T>` |
| No `new T[]` | `T[] arr = new T[10]` | Arrays necesitan tipo real | `(T[]) new Object[10]` o `Array.newInstance()` |
| No `instanceof T` | `if (x instanceof T)` | T no existe en runtime | `Class<T>.isInstance(x)` |
| No `T.class` | `Class<T> c = T.class` | T no existe en runtime | Pasar `Class<T>` como parámetro |
| No static con T de clase | `static T campo` | T es por instancia | Método genérico estático propio |
| No catch genérico | `catch (T e)` | JVM no puede verificar tipo | `catch (Exception e)` |
| No extends Throwable genérico | `class E<T> extends Exception` | JVM no puede manejar excepciones genéricas | Clase no genérica que extiende Exception |

### Soluciones a las restricciones más comunes

#### Restricción: No se puede hacer `new T()`

```java
// PROBLEMA
public class Fabrica<T> {
    // public T crear() { return new T(); } // NO COMPILA
}

// SOLUCIÓN 1: Usar Class<T>
public class Fabrica<T> {
    private final Class<T> tipo;

    public Fabrica(Class<T> tipo) {
        this.tipo = tipo;
    }

    public T crear() throws ReflectiveOperationException {
        return tipo.getDeclaredConstructor().newInstance();
    }
}

// SOLUCIÓN 2: Usar Supplier<T> (preferida en Java moderno)
public class Fabrica<T> {
    private final Supplier<T> constructor;

    public Fabrica(Supplier<T> constructor) {
        this.constructor = constructor;
    }

    public T crear() {
        return constructor.get();
    }
}

// Uso
Fabrica<ArrayList<String>> fabrica = new Fabrica<>(ArrayList::new);
ArrayList<String> lista = fabrica.crear();
```

#### Restricción: No se puede hacer `new T[]`

```java
// PROBLEMA
public class Coleccion<T> {
    // private T[] items = new T[10]; // NO COMPILA
}

// SOLUCIÓN 1: usar Object[] internamente (como hace ArrayList)
public class Coleccion<T> {
    private Object[] items;
    private int size = 0;

    public Coleccion(int capacidad) {
        items = new Object[capacidad];
    }

    public void agregar(T item) {
        items[size++] = item;
    }

    @SuppressWarnings("unchecked")
    public T obtener(int indice) {
        return (T) items[indice]; // Cast seguro si solo agregamos T
    }
}

// SOLUCIÓN 2: usar Array.newInstance()
public class Coleccion<T> {
    private T[] items;

    @SuppressWarnings("unchecked")
    public Coleccion(Class<T> tipo, int capacidad) {
        items = (T[]) Array.newInstance(tipo, capacidad);
    }
}
```

#### Restricción: No se puede verificar tipo genérico en runtime

```java
// PROBLEMA
public <T> boolean esListaDeStrings(List<T> lista) {
    // return lista instanceof List<String>; // NO COMPILA
    return false;
}

// SOLUCIÓN: pasar Class<T> como token de tipo
public <T> boolean esTipoCorrecto(Object obj, Class<T> tipo) {
    return tipo.isInstance(obj);
}

// Uso
boolean esString = esTipoCorrecto("hola", String.class);   // true
boolean esInteger = esTipoCorrecto("hola", Integer.class);  // false
```

## Tipos Intersección

Los tipos intersección permiten que un parámetro de tipo requiera **múltiples interfaces** (y opcionalmente una clase). Se expresan con `&`.

### Sintaxis

```java
// T debe ser Number Y Comparable Y Serializable
public <T extends Number & Comparable<T> & Serializable> void procesar(T valor) {
    // Puedo usar métodos de Number
    double d = valor.doubleValue();

    // Puedo usar métodos de Comparable
    int comparacion = valor.compareTo(valor);

    // Puedo serializar (Serializable)
    ObjectOutputStream oos = new ObjectOutputStream(new ByteArrayOutputStream());
    oos.writeObject(valor);
}
```

### Reglas de los tipos intersección

1. **Solo una clase** puede aparecer, y debe ir **primero**
2. Se pueden tener **múltiples interfaces** separadas por `&`
3. Si no hay clase, el bound implícito es `Object`

```java
// CORRECTO: clase primero, luego interfaces
<T extends MiClase & InterfaceA & InterfaceB>

// INCORRECTO: clase no va primero
// <T extends InterfaceA & MiClase> // ERROR

// INCORRECTO: dos clases
// <T extends ClaseA & ClaseB> // ERROR (Java es single inheritance)
```

### Ejemplo empresarial: sistema de serialización con auditoría

```java
/**
 * Interfaces para el sistema.
 */
public interface Identificable {
    String getId();
}

public interface Auditable {
    String getCreadoPor();
    Instant getCreadoEn();
    String getModificadoPor();
    Instant getModificadoEn();
}

public interface Exportable {
    Map<String, Object> toMap();
}

/**
 * Servicio que solo acepta entidades que son Identificables,
 * Auditables Y Exportables al mismo tiempo.
 */
public class ServicioExportacion {

    /**
     * Exporta entidades que cumplen los tres contratos simultáneamente.
     * Sin intersección, necesitarías una interface que combine las tres.
     */
    public <T extends Identificable & Auditable & Exportable> List<Map<String, Object>> exportar(
            List<T> entidades) {

        return entidades.stream()
                .map(e -> {
                    Map<String, Object> datos = new LinkedHashMap<>(e.toMap());
                    // Puedo usar métodos de Identificable
                    datos.put("_id", e.getId());
                    // Puedo usar métodos de Auditable
                    datos.put("_creadoPor", e.getCreadoPor());
                    datos.put("_creadoEn", e.getCreadoEn().toString());
                    datos.put("_modificadoPor", e.getModificadoPor());
                    datos.put("_modificadoEn", e.getModificadoEn().toString());
                    return datos;
                })
                .toList();
    }

    /**
     * Solo exporta entidades modificadas después de cierta fecha.
     */
    public <T extends Identificable & Auditable & Exportable> List<Map<String, Object>> exportarDesde(
            List<T> entidades,
            Instant desde) {

        return entidades.stream()
                .filter(e -> e.getModificadoEn().isAfter(desde))
                .map(e -> {
                    Map<String, Object> datos = new LinkedHashMap<>(e.toMap());
                    datos.put("_id", e.getId());
                    return datos;
                })
                .toList();
    }
}

/**
 * Entidad que implementa las tres interfaces.
 */
public record Producto(
        String id,
        String nombre,
        double precio,
        String creadoPor,
        Instant creadoEn,
        String modificadoPor,
        Instant modificadoEn
) implements Identificable, Auditable, Exportable {

    @Override
    public String getId() { return id; }

    @Override
    public String getCreadoPor() { return creadoPor; }

    @Override
    public Instant getCreadoEn() { return creadoEn; }

    @Override
    public String getModificadoPor() { return modificadoPor; }

    @Override
    public Instant getModificadoEn() { return modificadoEn; }

    @Override
    public Map<String, Object> toMap() {
        return Map.of("nombre", nombre, "precio", precio);
    }
}

// Uso
ServicioExportacion servicio = new ServicioExportacion();
List<Producto> productos = List.of(
    new Producto("P001", "Laptop", 999.99, "admin", Instant.now(),
                 "admin", Instant.now())
);
List<Map<String, Object>> exportados = servicio.exportar(productos);
```

## Tipos Intersección en Lambdas (Casting)

Java permite usar tipos intersección en **casts** para crear lambdas que implementan múltiples interfaces:

```java
// Lambda que es Serializable (útil para serialización de lambdas)
Comparator<String> comparador = (Comparator<String> & Serializable)
    (a, b) -> a.compareToIgnoreCase(b);

// Lambda que es Runnable y Serializable
Runnable tarea = (Runnable & Serializable) () -> System.out.println("Hola");

// Esto es útil en frameworks como Apache Spark que necesitan serializar lambdas
```

## Type Tokens y Super Type Tokens

Dado que los genéricos se borran en runtime, a veces necesitamos preservar la información de tipo. Los **type tokens** son una solución:

```java
/**
 * Type Token simple: usa Class<T> para preservar el tipo.
 */
public class ContenedorTipado<T> {
    private final Class<T> tipo;
    private T valor;

    public ContenedorTipado(Class<T> tipo) {
        this.tipo = tipo;
    }

    public void guardar(Object valor) {
        // Verificación en runtime usando el type token
        this.valor = tipo.cast(valor);
    }

    public T obtener() {
        return valor;
    }

    public Class<T> getTipo() {
        return tipo;
    }
}

// Uso
ContenedorTipado<String> c = new ContenedorTipado<>(String.class);
c.guardar("Hola");        // OK
// c.guardar(42);          // ClassCastException en runtime (detectado por cast)
```

### Super Type Token (patrón de Neal Gafter)

```java
/**
 * Super Type Token: captura tipos genéricos completos usando clases anónimas.
 * Usado por frameworks como Jackson (TypeReference) y Guice (TypeLiteral).
 */
public abstract class TypeReference<T> {
    private final Type tipo;

    protected TypeReference() {
        // Obtiene el tipo genérico de la subclase anónima
        Type superclass = getClass().getGenericSuperclass();
        this.tipo = ((ParameterizedType) superclass).getActualTypeArguments()[0];
    }

    public Type getTipo() {
        return tipo;
    }
}

// Uso: la clase anónima preserva el tipo genérico
TypeReference<List<String>> ref = new TypeReference<>() {};
System.out.println(ref.getTipo()); // java.util.List<java.lang.String>

// Usado en Jackson para deserialización:
// List<Producto> productos = objectMapper.readValue(json,
//     new TypeReference<List<Producto>>() {});
```

## Genéricos y Reflexión

```java
/**
 * Cómo obtener información de tipos genéricos en runtime.
 * Solo funciona para tipos declarados en campos, métodos y superclases.
 */
public class InspeccionGenericos {

    // Campo genérico
    private List<String> nombres;
    private Map<String, List<Integer>> mapaComplejo;

    public static void main(String[] args) throws Exception {
        // Obtener tipo genérico de un campo
        Field campo = InspeccionGenericos.class.getDeclaredField("nombres");
        Type tipoGenerico = campo.getGenericType();

        if (tipoGenerico instanceof ParameterizedType pt) {
            System.out.println("Raw type: " + pt.getRawType());
            // Raw type: interface java.util.List

            Type[] args1 = pt.getActualTypeArguments();
            System.out.println("Type arg: " + args1[0]);
            // Type arg: class java.lang.String
        }

        // Campo con genéricos anidados
        Field campoComplejo = InspeccionGenericos.class.getDeclaredField("mapaComplejo");
        Type tipoComplejo = campoComplejo.getGenericType();

        if (tipoComplejo instanceof ParameterizedType pt) {
            System.out.println("Map args:");
            for (Type arg : pt.getActualTypeArguments()) {
                System.out.println("  " + arg);
            }
            // Map args:
            //   class java.lang.String
            //   java.util.List<java.lang.Integer>
        }
    }
}
```

## Heap Pollution

**Heap pollution** ocurre cuando una variable de un tipo parametrizado apunta a un objeto que NO es de ese tipo. Generalmente causado por el uso de raw types o casts inseguros.

```java
// Ejemplo de heap pollution
public class HeapPollutionDemo {

    public static void main(String[] args) {
        List<String> listaStrings = new ArrayList<>();
        listaStrings.add("Hola");

        // Asignación a raw type (causa heap pollution)
        @SuppressWarnings("unchecked")
        List listaRaw = listaStrings; // Warning: unchecked

        listaRaw.add(42); // Agrega Integer a una List<String> - HEAP POLLUTION

        // Más adelante...
        String s = listaStrings.get(1); // ClassCastException!
        // La lista está "contaminada" (polluted)
    }
}
```

### Heap Pollution con varargs genéricos

```java
// Los métodos con varargs genéricos pueden causar heap pollution
@SafeVarargs // Suprime el warning cuando estamos seguros de que es seguro
public static <T> List<T> crearLista(T... elementos) {
    // PELIGRO POTENCIAL: internamente, T[] es Object[] por el erasure
    // Si alguien manipula el array directamente, puede haber heap pollution
    return Arrays.asList(elementos);
}

// Uso seguro
List<String> lista = crearLista("a", "b", "c"); // OK, @SafeVarargs garantiza

// Método INSEGURO (no poner @SafeVarargs aquí)
public static <T> T[] inseguro(T... elementos) {
    return elementos; // PELIGROSO: retorna Object[] disfrazado de T[]
}
// String[] arr = inseguro("a", "b"); // Podría causar ClassCastException
```

## Cuándo Usar Genéricos Avanzados

### Usar cuando:
- Diseñas **frameworks o bibliotecas** donde la flexibilidad de tipos es crítica
- Implementas **patrones de diseño** que requieren preservación de tipos (Builder, Factory, Strategy)
- Necesitas **intersección de interfaces** para APIs con contratos múltiples
- Trabajas con **serialización/deserialización** de tipos genéricos (TypeReference)

### No usar cuando:
- El código es de **aplicación** (no framework); mantenerlo simple
- Un diseño más simple con **clases concretas** resuelve el problema
- La complejidad del genérico **perjudica la legibilidad** del equipo
- Solo necesitas genéricos **básicos** (List<T>, Map<K,V>)

## Errores Comunes

### 1. No entender el impacto del type erasure
```java
// NO funciona: ambos métodos tienen la MISMA firma después del erasure
public void procesar(List<String> lista) { }
public void procesar(List<Integer> lista) { } // ERROR: clash
// Después del erasure: procesar(List) y procesar(List) -> duplicado
```

### 2. Comparar tipos genéricos con ==
```java
// MAL: siempre true por erasure
if (lista.getClass() == List.class) { } // Siempre true, sin importar el tipo genérico

// BIEN: usar type tokens
if (typeToken.equals(String.class)) { }
```

### 3. Abusar de @SuppressWarnings("unchecked")
```java
// MAL: suprimir sin entender
@SuppressWarnings("unchecked")
public <T> T misterio(Object obj) {
    return (T) obj; // Esto es una bomba de tiempo
}

// BIEN: documentar por qué es seguro
@SuppressWarnings("unchecked") // Seguro: verificamos el tipo con instanceof antes
public <T> Optional<T> buscarPorTipo(Class<T> tipo, List<?> lista) {
    for (Object item : lista) {
        if (tipo.isInstance(item)) {
            return Optional.of(tipo.cast(item));
        }
    }
    return Optional.empty();
}
```

## Buenas Prácticas

- Entiende el **type erasure** antes de diseñar APIs genéricas complejas
- Usa **@SafeVarargs** solo cuando estés 100% seguro de que no hay heap pollution
- Documenta cada **@SuppressWarnings("unchecked")** con la razón de seguridad
- Prefiere **Supplier<T>** sobre reflexión para crear instancias genéricas
- Usa **type tokens** (`Class<T>`) cuando necesites información de tipo en runtime
- Evita **overloading con genéricos** que colisionan después del erasure
- Mantén la complejidad de los genéricos **proporcional al beneficio**

## Checklist

- [ ] Entiendo las reglas de type erasure (T -> Object o primer bound)
- [ ] Sé qué son los bridge methods y por qué existen
- [ ] Conozco las restricciones de los genéricos y sus soluciones
- [ ] Puedo usar tipos intersección (`T extends A & B & C`)
- [ ] Entiendo heap pollution y cuándo usar @SafeVarargs
- [ ] Sé usar type tokens y super type tokens
- [ ] Puedo inspeccionar genéricos con reflexión (ParameterizedType)

## FAQ

**P: ¿Los genéricos de Java son como los templates de C++?**
R: No. Los templates de C++ generan código separado para cada tipo (monomorphization). Java usa type erasure y genera una sola versión.

**P: ¿Existe reificación de genéricos en Java?**
R: No en el lenguaje estándar. Hay propuestas (Project Valhalla) para genéricos reificados en futuras versiones, particularmente para value types.

**P: ¿Qué es Project Valhalla y cómo afecta a los genéricos?**
R: Valhalla busca agregar value types y genéricos especializados a Java, permitiendo `List<int>` sin boxing y con potencial reificación parcial.

**P: ¿Por qué el type erasure usa el primer bound para el borrado?**
R: Por eficiencia. El primer bound determina el tipo en bytecode, minimizando casts necesarios.

## Errores en Entrevistas

1. **"Los bridge methods los escribe el programador"** - Falso. Los genera el compilador automáticamente.
2. **"Se puede hacer overloading con List<String> y List<Integer>"** - Falso. Ambos se borran a `List`.
3. **"@SuppressWarnings('unchecked') soluciona el problema"** - Solo oculta el warning; el riesgo de ClassCastException sigue.
4. **"Los arrays genéricos son perfectamente seguros con cast"** - Falso. `(T[]) new Object[n]` puede causar ClassCastException si el array se expone externamente.
5. **"Type erasure es una limitación sin beneficios"** - Falso. Permite retrocompatibilidad binaria con código pre-genéricos.

## Links Oficiales

- [Type Erasure - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/java/generics/erasure.html)
- [Bridge Methods - Oracle](https://docs.oracle.com/javase/tutorial/java/generics/bridgeMethods.html)
- [Non-Reifiable Types - Oracle](https://docs.oracle.com/javase/tutorial/java/generics/nonReifiableVarargsType.html)
- [Restrictions on Generics - Oracle](https://docs.oracle.com/javase/tutorial/java/generics/restrictions.html)
- [Project Valhalla](https://openjdk.org/projects/valhalla/)

## Ejercicios

1. **Básico**: Usa reflexión para inspeccionar los bridge methods de una clase que implementa `Comparable<MiClase>`. Imprime los métodos y cuáles son bridge.
2. **Intermedio**: Implementa un `TypeSafeMap` que use type tokens (`Class<T>`) como claves y valores tipados. El método `put(Class<T>, T)` debe garantizar que el valor es del tipo correcto. El método `get(Class<T>)` debe retornar `Optional<T>`.
3. **Avanzado**: Crea una implementación de `TypeReference<T>` y úsala para construir un mini framework de deserialización que pueda distinguir entre `List<String>` y `List<Integer>` en runtime.

---

> **Anterior**: [04 - Wildcards](./04-wildcards.md) | **Volver al índice**: [README](./README.md)
