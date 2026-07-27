# 04 - Wildcards en Java

## ¿Qué son los Wildcards?

Los **wildcards** (comodines) representados por el símbolo `?` son un mecanismo de los genéricos en Java que permite expresar **tipos desconocidos** o **familias de tipos**. Son fundamentales para escribir APIs flexibles que acepten diferentes tipos parametrizados manteniendo la seguridad de tipos.

### El problema que resuelven

Los genéricos en Java son **invariantes**: `List<Integer>` NO es subtipo de `List<Number>`, aunque `Integer` sí es subtipo de `Number`.

```java
// Integer extiende Number
Integer num = 42;
Number n = num; // OK: polimorfismo normal

// PERO List<Integer> NO extiende List<Number>
List<Integer> enteros = List.of(1, 2, 3);
// List<Number> numeros = enteros; // ERROR DE COMPILACIÓN

// ¿Por qué? Porque sería inseguro:
// Si esto compilara, podrías hacer:
// numeros.add(3.14); // Agregar un Double a una lista de Integers!
```

Los wildcards permiten expresar relaciones de subtipo entre tipos parametrizados:

```java
// Con wildcard: acepta List<Integer>, List<Double>, List<Number>, etc.
public void imprimir(List<? extends Number> numeros) {
    for (Number n : numeros) {
        System.out.println(n);
    }
}

imprimir(List.of(1, 2, 3));           // List<Integer> - OK
imprimir(List.of(1.1, 2.2));          // List<Double> - OK
imprimir(List.of(new BigDecimal("5"))); // List<BigDecimal> - OK
```

## Tipos de Wildcards

### Diagrama general

```mermaid
graph TD
    A["Wildcards (?)"] --> B["Unbounded<br/>List&lt;?&gt;"]
    A --> C["Upper Bounded<br/>List&lt;? extends T&gt;"]
    A --> D["Lower Bounded<br/>List&lt;? super T&gt;"]

    B --> B1["Acepta cualquier tipo<br/>Solo lectura como Object"]
    C --> C1["Acepta T y sus subtipos<br/>Solo lectura como T"]
    D --> D1["Acepta T y sus supertipos<br/>Permite escritura de T"]
```

## 1. Unbounded Wildcard: `<?>`

El wildcard sin límites acepta **cualquier tipo**. Solo puedes leer elementos como `Object` y no puedes agregar nada (excepto `null`).

```java
/**
 * Imprime cualquier lista, sin importar su tipo parametrizado.
 * Útil cuando solo necesitas operaciones de Object (toString, equals).
 */
public static void imprimirLista(List<?> lista) {
    for (Object elemento : lista) {
        System.out.println(elemento);
    }
    System.out.println("Tamaño: " + lista.size());

    // NO puedes agregar elementos (no sabes el tipo)
    // lista.add("algo"); // ERROR DE COMPILACIÓN
    // lista.add(42);     // ERROR DE COMPILACIÓN
    lista.add(null);      // null es el único valor permitido
}

// Acepta cualquier tipo de lista
imprimirLista(List.of("a", "b", "c"));       // List<String>
imprimirLista(List.of(1, 2, 3));             // List<Integer>
imprimirLista(List.of(LocalDate.now()));     // List<LocalDate>
```

### ¿Cuándo usar `<?>`?

```java
// Cuando solo necesitas métodos que no dependen del tipo:
public static boolean esVacia(Collection<?> coleccion) {
    return coleccion.isEmpty();
}

public static int contar(Collection<?> coleccion) {
    return coleccion.size();
}

// Cuando usas Class<?>
public static void mostrarInfo(Class<?> clase) {
    System.out.println("Clase: " + clase.getName());
    System.out.println("Interfaces: " + Arrays.toString(clase.getInterfaces()));
}
```

## 2. Upper Bounded Wildcard: `<? extends T>`

Acepta `T` y **cualquier subtipo** de `T`. Permite **leer** como tipo `T`, pero **no escribir** (el compilador no sabe el tipo exacto).

```java
/**
 * Suma una lista de cualquier tipo numérico.
 * Acepta List<Integer>, List<Double>, List<BigDecimal>, etc.
 */
public static double sumar(List<? extends Number> numeros) {
    double total = 0;
    for (Number n : numeros) {
        total += n.doubleValue(); // Puedo leer como Number
    }
    // numeros.add(42); // ERROR: no puedo agregar (no sé si es List<Integer> o List<Double>)
    return total;
}

// Funciona con cualquier subtipo de Number
sumar(List.of(1, 2, 3));                    // List<Integer> -> 6.0
sumar(List.of(1.5, 2.5));                   // List<Double> -> 4.0
sumar(List.of(new BigDecimal("10.50")));     // List<BigDecimal> -> 10.5
```

### ¿Por qué no puedes agregar elementos con `extends`?

```java
List<? extends Number> numeros = new ArrayList<Integer>();
// numeros.add(3.14); // ERROR: ¿y si la lista real es de Integer?
// numeros.add(42);   // ERROR: ¿y si la lista real es de Double?
// El compilador no puede verificar, así que prohíbe agregar.
// Solo lectura es seguro.
```

### Ejemplo empresarial con upper bounded wildcard

```java
/**
 * Sistema de reportes que procesa diferentes tipos de transacciones.
 */
public sealed interface Transaccion permits Compra, Venta, Transferencia {
    BigDecimal monto();
    LocalDateTime fecha();
    String descripcion();
}

public record Compra(BigDecimal monto, LocalDateTime fecha, String descripcion, String proveedor)
        implements Transaccion {}

public record Venta(BigDecimal monto, LocalDateTime fecha, String descripcion, String cliente)
        implements Transaccion {}

public record Transferencia(BigDecimal monto, LocalDateTime fecha, String descripcion, String cuentaDestino)
        implements Transaccion {}

public class ReporteService {
    /**
     * Genera un reporte de cualquier tipo de transacciones.
     * Acepta List<Compra>, List<Venta>, List<Transferencia>, o List<Transaccion>.
     */
    public BigDecimal calcularTotal(List<? extends Transaccion> transacciones) {
        return transacciones.stream()
                .map(Transaccion::monto)
                .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    /**
     * Filtra transacciones por rango de fechas.
     * Retorna lista de solo lectura.
     */
    public List<? extends Transaccion> filtrarPorFecha(
            List<? extends Transaccion> transacciones,
            LocalDateTime desde,
            LocalDateTime hasta) {
        return transacciones.stream()
                .filter(t -> !t.fecha().isBefore(desde) && !t.fecha().isAfter(hasta))
                .toList();
    }
}

// Uso
List<Compra> compras = List.of(
    new Compra(new BigDecimal("500"), LocalDateTime.now(), "Insumos", "Proveedor A"),
    new Compra(new BigDecimal("300"), LocalDateTime.now(), "Material", "Proveedor B")
);

List<Venta> ventas = List.of(
    new Venta(new BigDecimal("1000"), LocalDateTime.now(), "Producto X", "Cliente 1")
);

ReporteService reporte = new ReporteService();
BigDecimal totalCompras = reporte.calcularTotal(compras); // 800
BigDecimal totalVentas = reporte.calcularTotal(ventas);   // 1000
```

## 3. Lower Bounded Wildcard: `<? super T>`

Acepta `T` y **cualquier supertipo** de `T`. Permite **escribir** elementos de tipo `T`, pero solo puedes **leer** como `Object`.

```java
/**
 * Agrega enteros a cualquier lista que pueda contener Integer.
 * Acepta List<Integer>, List<Number>, List<Object>.
 */
public static void agregarEnteros(List<? super Integer> lista) {
    lista.add(1);    // OK: Integer es compatible con Integer, Number y Object
    lista.add(2);
    lista.add(3);

    // Al leer, solo puedes obtener Object (no sabes el tipo exacto)
    Object obj = lista.get(0); // Solo Object
    // Integer i = lista.get(0); // ERROR: podría ser List<Number> o List<Object>
}

// Funciona con Integer y sus supertipos
List<Integer> listaInt = new ArrayList<>();
List<Number> listaNum = new ArrayList<>();
List<Object> listaObj = new ArrayList<>();

agregarEnteros(listaInt);  // OK
agregarEnteros(listaNum);  // OK
agregarEnteros(listaObj);  // OK
// agregarEnteros(new ArrayList<Double>()); // ERROR: Double no es supertipo de Integer
```

### Ejemplo empresarial con lower bounded wildcard

```java
/**
 * Colector de logs que puede enviar logs a diferentes consumidores.
 */
public record LogEntry(Level nivel, String mensaje, Instant timestamp) {}

public class LogCollector {

    /**
     * Recolecta logs y los deposita en cualquier colección que acepte LogEntry.
     * Podría ser Collection<LogEntry>, Collection<Object>, Collection<Record>, etc.
     */
    public void recolectar(
            List<LogEntry> fuente,
            Collection<? super LogEntry> destino) {
        for (LogEntry log : fuente) {
            destino.add(log); // Puedo agregar LogEntry a cualquier colección que lo acepte
        }
    }

    /**
     * Ordena logs y los deposita en un destino.
     */
    public void recolectarOrdenados(
            List<LogEntry> fuente,
            Collection<? super LogEntry> destino,
            Comparator<LogEntry> comparador) {
        fuente.stream()
              .sorted(comparador)
              .forEach(destino::add);
    }
}

// Uso
List<LogEntry> logs = List.of(
    new LogEntry(Level.INFO, "App iniciada", Instant.now()),
    new LogEntry(Level.ERROR, "Error DB", Instant.now())
);

// Diferentes destinos, todos aceptan LogEntry
List<LogEntry> archivo = new ArrayList<>();
List<Object> auditoria = new ArrayList<>();

LogCollector collector = new LogCollector();
collector.recolectar(logs, archivo);    // destino: List<LogEntry>
collector.recolectar(logs, auditoria);  // destino: List<Object>
```

## Principio PECS: Producer Extends, Consumer Super

**PECS** es la regla de oro para decidir entre `extends` y `super`:

- **Producer Extends**: si la colección **produce** (provee) datos que tú lees, usa `? extends T`
- **Consumer Super**: si la colección **consume** (recibe) datos que tú escribes, usa `? super T`

```mermaid
flowchart LR
    A["Colección"] -->|"Produce datos<br/>(tú lees)"| B["? extends T<br/>LECTURA"]
    C["Tú"] -->|"Envías datos<br/>(tú escribes)"| D["? super T<br/>ESCRITURA"]
    E["Solo Object methods<br/>(ni lees ni escribes tipo)"| --> F["?<br/>NINGUNO"]
```

### Tabla PECS

| Operación | Wildcard | Puedes leer como T | Puedes escribir T | Ejemplo |
|-----------|----------|--------------------|--------------------|---------|
| Producir (leer) | `? extends T` | Sí | No | `sumar(List<? extends Number>)` |
| Consumir (escribir) | `? super T` | No (solo Object) | Sí | `agregar(List<? super Integer>)` |
| Ambos | `T` (sin wildcard) | Sí | Sí | `procesar(List<T>)` |
| Ninguno | `?` | Solo Object | No | `contar(List<?>)` |

### PECS en la práctica: el método `copy` de Collections

```java
// Definición real de Collections.copy:
public static <T> void copy(List<? super T> dest, List<? extends T> src) {
    // src es PRODUCER: provee datos -> extends
    // dest es CONSUMER: recibe datos -> super
    for (int i = 0; i < src.size(); i++) {
        T elemento = src.get(i);   // Lee de producer (extends)
        dest.set(i, elemento);     // Escribe en consumer (super)
    }
}

// Esto permite:
List<Number> destino = new ArrayList<>(Arrays.asList(null, null, null));
List<Integer> fuente = List.of(1, 2, 3);
Collections.copy(destino, fuente); // Integer -> Number funciona por PECS
```

### Ejemplo empresarial completo con PECS

```java
/**
 * Procesador de eventos que aplica PECS para máxima flexibilidad.
 */
public class ProcesadorEventos<E> {

    /**
     * Transfiere eventos de una fuente a un destino con filtrado.
     *
     * @param fuente   PRODUCER: provee eventos (extends)
     * @param destino  CONSUMER: recibe eventos (super)
     * @param filtro   Predicado para filtrar eventos
     */
    public void transferir(
            Collection<? extends E> fuente,    // Producer Extends
            Collection<? super E> destino,      // Consumer Super
            Predicate<E> filtro) {

        for (E evento : fuente) {           // Lectura: extends permite leer como E
            if (filtro.test(evento)) {
                destino.add(evento);         // Escritura: super permite agregar E
            }
        }
    }

    /**
     * Merge de múltiples fuentes en un solo destino.
     */
    public void merge(
            List<? extends Collection<? extends E>> fuentes,  // Lista de producers
            Collection<? super E> destino) {                   // Consumer

        for (Collection<? extends E> fuente : fuentes) {
            for (E evento : fuente) {
                destino.add(evento);
            }
        }
    }
}

// Uso con jerarquía de eventos
sealed interface Evento permits EventoUsuario, EventoSistema {}
record EventoUsuario(String usuario, String accion) implements Evento {}
record EventoSistema(String componente, String detalle) implements Evento {}

ProcesadorEventos<Evento> procesador = new ProcesadorEventos<>();

List<EventoUsuario> eventosUsuario = List.of(
    new EventoUsuario("admin", "login"),
    new EventoUsuario("user1", "compra")
);

List<EventoSistema> eventosSistema = List.of(
    new EventoSistema("DB", "conexión establecida")
);

// El destino acepta cualquier Evento
List<Evento> todosLosEventos = new ArrayList<>();

// Transferir solo eventos de usuario que sean "login"
procesador.transferir(
    eventosUsuario,                                 // Producer: List<EventoUsuario>
    todosLosEventos,                                // Consumer: List<Evento>
    e -> e instanceof EventoUsuario eu && eu.accion().equals("login")
);

// Merge de todas las fuentes
procesador.merge(
    List.of(eventosUsuario, eventosSistema),        // Producers
    todosLosEventos                                  // Consumer
);
```

## Tabla Comparativa Completa de Wildcards

| Wildcard | Acepta | Lectura | Escritura | Uso principal |
|----------|--------|---------|-----------|---------------|
| `List<?>` | Cualquier `List<X>` | Como `Object` | Solo `null` | Métodos que no dependen del tipo |
| `List<? extends Number>` | `List<Integer>`, `List<Double>`, `List<Number>` | Como `Number` | No | Leer/procesar datos numéricos |
| `List<? super Integer>` | `List<Integer>`, `List<Number>`, `List<Object>` | Como `Object` | `Integer` y subtipos | Agregar datos a una colección |
| `List<Number>` | Solo `List<Number>` | Como `Number` | `Number` y subtipos | Cuando necesitas leer Y escribir |

## Wildcards en Retorno de Métodos

Generalmente **no uses wildcards en tipos de retorno** porque obliga al consumidor a tratar con tipos desconocidos:

```java
// MAL: el consumidor no puede hacer mucho con List<?>
public List<?> buscarTodos() { ... }

// MAL: el consumidor solo puede leer como Number
public List<? extends Number> obtenerEstadisticas() { ... }

// BIEN: retorna un tipo concreto
public List<Producto> buscarTodos() { ... }

// ACEPTABLE: en APIs genéricas donde el tipo depende del parámetro
public <T> List<T> buscarPorTipo(Class<T> tipo) { ... }
```

## Errores Comunes

### 1. Usar extends cuando necesitas escribir
```java
// MAL: no puedes agregar a un producer
public void llenar(List<? extends Number> lista) {
    lista.add(42); // ERROR DE COMPILACIÓN
}

// BIEN: usa super si necesitas agregar
public void llenar(List<? super Integer> lista) {
    lista.add(42); // OK
}
```

### 2. Usar raw types en vez de wildcards
```java
// MAL: raw type, pierde type safety
public void procesar(List lista) { ... }

// BIEN: wildcard, mantiene type safety
public void procesar(List<?> lista) { ... }
```

### 3. No aplicar PECS
```java
// MAL: demasiado restrictivo
public static <T> void copiar(List<T> src, List<T> dest) {
    // Solo funciona si src y dest tienen EXACTAMENTE el mismo tipo
}

// BIEN: PECS
public static <T> void copiar(List<? extends T> src, List<? super T> dest) {
    // Funciona con diferentes tipos relacionados
}
```

### 4. Wildcards anidados innecesarios
```java
// DIFÍCIL de leer y mantener
public void metodo(Map<? extends String, ? extends List<? extends Number>> mapa) { ... }

// SIMPLIFICAR cuando sea posible
public void metodo(Map<String, List<? extends Number>> mapa) { ... }
```

## Buenas Prácticas

- Aplica **PECS siempre**: Producer Extends, Consumer Super
- **No uses wildcards en tipos de retorno** (salvo en APIs genéricas)
- Prefiere **`<?>`** sobre raw types para mantener type safety
- Si necesitas **leer Y escribir**, usa el tipo concreto sin wildcard
- **Documenta** por qué usas extends o super en parámetros complejos
- Si un método tiene **más de 2 wildcards anidados**, reconsidera el diseño

## Checklist

- [ ] Entiendo la diferencia entre `?`, `? extends T` y `? super T`
- [ ] Puedo aplicar el principio PECS correctamente
- [ ] Sé por qué no puedo agregar elementos a `List<? extends T>`
- [ ] Sé por qué solo puedo leer como Object de `List<? super T>`
- [ ] Conozco la diferencia entre `List<?>`, `List<Object>` y `List` (raw)
- [ ] Sé cuándo NO usar wildcards (tipos de retorno, lectura+escritura)

## FAQ

**P: ¿`List<? extends Object>` es lo mismo que `List<?>`?**
R: Sí, son equivalentes porque Object es el supertipo de todo.

**P: ¿Puedo usar wildcards con arrays?**
R: No directamente, pero los arrays ya son covariantes (`Integer[]` es subtipo de `Number[]`), lo que los hace menos seguros que los genéricos.

**P: ¿PECS se aplica a Map?**
R: Sí. Si lees valores del Map, usa `Map<Key, ? extends Value>`. Si escribes valores, usa `Map<Key, ? super Value>`.

**P: ¿Se puede combinar extends y super en un mismo parámetro?**
R: No. `<? extends X super Y>` no es válido. Un wildcard puede ser upper bounded O lower bounded, no ambos.

## Errores en Entrevistas

1. **"List<?> y List<Object> son lo mismo"** - Falso. `List<?>` acepta `List<String>`, `List<Object>` no.
2. **"Se puede agregar elementos a List<? extends T>"** - Falso. Solo se puede agregar null.
3. **"PECS significa que extends es mejor que super"** - Falso. Cada uno tiene su propósito; depende si produces o consumes.
4. **"Los wildcards existen en runtime"** - Falso. Son completamente borrados por type erasure.

## Links Oficiales

- [Wildcards - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/java/generics/wildcards.html)
- [Upper Bounded Wildcards](https://docs.oracle.com/javase/tutorial/java/generics/upperBounded.html)
- [Lower Bounded Wildcards](https://docs.oracle.com/javase/tutorial/java/generics/lowerBounded.html)
- [Wildcard Guidelines](https://docs.oracle.com/javase/tutorial/java/generics/wildcardGuidelines.html)

## Ejercicios

1. **Básico**: Escribe un método `imprimirNumeros(List<? extends Number> numeros)` que imprima cada número con su clase: "42 (Integer)", "3.14 (Double)".
2. **Intermedio**: Implementa un método `transferir(List<? extends T> fuente, List<? super T> destino, Predicate<T> filtro)` que transfiera elementos filtrados.
3. **Avanzado**: Crea una clase `Pipeline` que use PECS para encadenar transformaciones: recibe datos de un producer (`? extends T`), los transforma, y los deposita en un consumer (`? super R`).

---

> **Anterior**: [03 - Métodos Genéricos](./03-metodos-genericos.md) | **Siguiente**: [05 - Genéricos Avanzados](./05-genericos-avanzados.md)
