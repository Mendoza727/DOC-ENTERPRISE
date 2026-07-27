# 01 - Introducción a Genéricos en Java

## ¿Qué son los Genéricos?

Los genéricos (generics) son un mecanismo del lenguaje Java introducido en Java 5 que permite **parametrizar tipos** en clases, interfaces y métodos. En lugar de trabajar con `Object` y realizar casts manuales, los genéricos permiten al compilador verificar la compatibilidad de tipos en tiempo de compilación, eliminando una categoría entera de errores en tiempo de ejecución.

### El problema que resuelven

Antes de los genéricos (Java 1.4 y anteriores), las colecciones almacenaban objetos de tipo `Object`:

```java
// Antes de genéricos - Java 1.4
List listaVieja = new ArrayList();
listaVieja.add("Hola");
listaVieja.add(42); // Se puede agregar cualquier cosa - NO hay error en compilación

// Al recuperar, necesitamos cast manual
String texto = (String) listaVieja.get(0); // OK
String oops = (String) listaVieja.get(1);  // ClassCastException en runtime!
```

Con genéricos, el compilador atrapa estos errores:

```java
// Con genéricos - Java 5+
List<String> listaSegura = new ArrayList<>();
listaSegura.add("Hola");
// listaSegura.add(42); // ERROR DE COMPILACIÓN - el compilador lo detecta

String texto = listaSegura.get(0); // No necesita cast
```

## Type Safety (Seguridad de Tipos)

La seguridad de tipos es la principal ventaja de los genéricos. El compilador garantiza que solo se almacenen objetos del tipo correcto.

### Sin type safety (raw types)

```java
// Ejemplo empresarial: Sistema de notificaciones SIN genéricos
public class ColaMensajes {
    private List mensajes = new ArrayList(); // raw type

    public void agregar(Object mensaje) {
        mensajes.add(mensaje);
    }

    public Object obtener(int indice) {
        return mensajes.get(indice);
    }
}

// Uso problemático
ColaMensajes cola = new ColaMensajes();
cola.agregar("Pedido #1234 procesado");
cola.agregar(new Date()); // Nadie impide esto
cola.agregar(12345);      // Ni esto

// En otro módulo del sistema, alguien asume que son Strings...
String msg = (String) cola.obtener(1); // BOOM: ClassCastException
```

### Con type safety (genéricos)

```java
// Sistema de notificaciones CON genéricos
public class ColaMensajes<T> {
    private List<T> mensajes = new ArrayList<>();

    public void agregar(T mensaje) {
        mensajes.add(mensaje);
    }

    public T obtener(int indice) {
        return mensajes.get(indice);
    }
}

// Uso seguro
ColaMensajes<String> cola = new ColaMensajes<>();
cola.agregar("Pedido #1234 procesado");
// cola.agregar(new Date()); // ERROR DE COMPILACIÓN
// cola.agregar(12345);      // ERROR DE COMPILACIÓN

String msg = cola.obtener(0); // Sin cast, sin riesgo
```

## Type Erasure (Borrado de Tipos)

El **type erasure** es el mecanismo mediante el cual el compilador de Java elimina toda la información de tipos genéricos durante la compilación. Esto significa que los genéricos existen **solo en tiempo de compilación**; en el bytecode resultante, no hay rastro de ellos.

### ¿Cómo funciona?

```java
// Lo que tú escribes:
public class Caja<T> {
    private T contenido;

    public T obtener() {
        return contenido;
    }

    public void guardar(T item) {
        this.contenido = item;
    }
}

// Lo que el compilador genera (después del type erasure):
public class Caja {
    private Object contenido;  // T se reemplaza por Object

    public Object obtener() {
        return contenido;
    }

    public void guardar(Object item) {
        this.contenido = item;
    }
}
```

### Diagrama del proceso de Type Erasure

```mermaid
flowchart TD
    A["Código fuente<br/>Caja&lt;String&gt; caja = new Caja&lt;&gt;()"] --> B[Compilador javac]
    B --> C{Type Erasure}
    C --> D["Verifica tipos genéricos"]
    C --> E["Inserta casts automáticos"]
    C --> F["Elimina parámetros de tipo"]
    D --> G["Bytecode (.class)<br/>Caja caja = new Caja()<br/>// Sin información de tipo"]
    E --> G
    F --> G
    G --> H[JVM ejecuta sin genéricos]
```

### Consecuencias del Type Erasure

| Aspecto | Permitido | No permitido | Razón |
|---------|-----------|--------------|-------|
| Crear instancia | `new ArrayList<String>()` | `new T()` | El tipo T no existe en runtime |
| instanceof | `obj instanceof List` | `obj instanceof List<String>` | No hay info de tipo en runtime |
| Arrays genéricos | `Object[] arr` | `new T[10]` | Arrays necesitan tipo real en runtime |
| Static con tipo | `static void metodo()` | `static T campo` | T pertenece a la instancia, no a la clase |
| Clase Exception | `class MiError extends Exception` | `class MiError<T> extends Exception` | JVM no puede atrapar tipos genéricos |

```java
// Ejemplo: ¿por qué no puedes hacer new T()?
public class Fabrica<T> {
    // public T crear() {
    //     return new T(); // ERROR: el compilador no sabe qué constructor invocar
    // }

    // Solución: pasar la clase como parámetro
    public T crear(Class<T> tipo) throws Exception {
        return tipo.getDeclaredConstructor().newInstance();
    }
}

// Uso
Fabrica<String> fabrica = new Fabrica<>();
String s = fabrica.crear(String.class); // Funciona
```

## Raw Types (Tipos Crudos)

Un **raw type** es usar una clase genérica sin especificar sus parámetros de tipo. Esto existe por compatibilidad retroactiva con código anterior a Java 5.

```java
// Raw type - NO recomendado
List lista = new ArrayList();        // Raw type
lista.add("texto");
lista.add(42);                       // Sin error de compilación
String s = (String) lista.get(1);    // ClassCastException en runtime

// Tipo parametrizado - Recomendado
List<String> listaSegura = new ArrayList<>();  // Parametrizado
listaSegura.add("texto");
// listaSegura.add(42);                        // Error de compilación
String s = listaSegura.get(0);                 // Sin cast necesario
```

### Diferencia entre Raw Type, `<Object>` y `<?>`

```java
// Raw type: acepta cualquier cosa, sin verificación
List rawList = new ArrayList();
rawList.add("hola");
rawList.add(42);

// List<Object>: acepta cualquier cosa, PERO con verificación de tipo
List<Object> objectList = new ArrayList<>();
objectList.add("hola");
objectList.add(42);
// List<String> noCompila = objectList; // ERROR: List<Object> != List<String>

// List<?>: solo lectura, no puedes agregar nada (excepto null)
List<?> wildcardList = new ArrayList<String>();
// wildcardList.add("hola"); // ERROR DE COMPILACIÓN
Object item = wildcardList.get(0); // Solo puedes leer como Object
```

### Tabla comparativa: Raw Type vs Parametrizado vs Wildcard

| Característica | `List` (raw) | `List<Object>` | `List<?>` |
|---------------|--------------|-----------------|-----------|
| Type safety | No | Sí | Sí |
| Puede agregar elementos | Sí (warning) | Sí | No (solo null) |
| Puede leer elementos | Sí (como Object) | Sí (como Object) | Sí (como Object) |
| Compatible con `List<String>` | Sí (warning) | No | Sí (solo lectura) |
| Genera warnings del compilador | Sí | No | No |
| Recomendado | Nunca | Cuando necesitas heterogeneidad | Para lectura genérica |

## Ejemplo Empresarial Completo: Repositorio Genérico

```java
/**
 * Ejemplo empresarial: Repositorio genérico para una aplicación de e-commerce.
 * Demuestra cómo los genéricos eliminan duplicación de código
 * manteniendo la seguridad de tipos.
 */

// Sin genéricos: necesitarías un repositorio por cada entidad
// ProductoRepositorio, ClienteRepositorio, PedidoRepositorio... (código duplicado)

// Con genéricos: un solo repositorio reutilizable
public class Repositorio<T> {
    private final List<T> almacen = new ArrayList<>();
    private final String nombreEntidad;

    public Repositorio(String nombreEntidad) {
        this.nombreEntidad = nombreEntidad;
    }

    // Guardar una entidad
    public void guardar(T entidad) {
        almacen.add(entidad);
        System.out.println(nombreEntidad + " guardado: " + entidad);
    }

    // Buscar por índice (simplificado)
    public T buscarPorIndice(int indice) {
        if (indice < 0 || indice >= almacen.size()) {
            throw new IndexOutOfBoundsException(
                nombreEntidad + " no encontrado en índice: " + indice
            );
        }
        return almacen.get(indice); // Retorna el tipo correcto, sin cast
    }

    // Obtener todos
    public List<T> obtenerTodos() {
        return Collections.unmodifiableList(almacen);
    }

    // Contar
    public long contar() {
        return almacen.size();
    }
}

// Uso en el sistema
record Producto(String nombre, double precio) {}
record Cliente(String nombre, String email) {}
record Pedido(long id, String estado) {}

public class SistemaEcommerce {
    public static void main(String[] args) {
        // Cada repositorio es type-safe
        Repositorio<Producto> productos = new Repositorio<>("Producto");
        Repositorio<Cliente> clientes = new Repositorio<>("Cliente");
        Repositorio<Pedido> pedidos = new Repositorio<>("Pedido");

        productos.guardar(new Producto("Laptop", 999.99));
        clientes.guardar(new Cliente("Ana", "ana@mail.com"));
        pedidos.guardar(new Pedido(1L, "PROCESANDO"));

        // El compilador garantiza los tipos correctos
        Producto p = productos.buscarPorIndice(0); // Retorna Producto
        Cliente c = clientes.buscarPorIndice(0);    // Retorna Cliente
        Pedido o = pedidos.buscarPorIndice(0);      // Retorna Pedido

        // Esto NO compilaría:
        // productos.guardar(new Cliente("Ana", "ana@mail.com")); // ERROR
    }
}
```

## Ventajas de los Genéricos

1. **Type safety en compilación**: errores detectados antes de ejecutar
2. **Eliminación de casts**: código más limpio y seguro
3. **Reutilización de código**: una clase/método sirve para múltiples tipos
4. **Autodocumentación**: `List<Pedido>` dice más que `List`
5. **Soporte del IDE**: autocompletado y refactoring más inteligente

## Desventajas y Limitaciones

1. **Type erasure**: no hay información de tipos en runtime
2. **No se pueden usar primitivos**: `List<int>` no es válido, usar `List<Integer>`
3. **No se pueden crear arrays genéricos**: `new T[10]` no compila
4. **No se pueden instanciar tipos genéricos**: `new T()` no compila
5. **Complejidad sintáctica**: wildcards anidados pueden ser difíciles de leer

## Errores Comunes

### 1. Usar raw types en código nuevo
```java
// MAL
List lista = new ArrayList();

// BIEN
List<String> lista = new ArrayList<>();
```

### 2. Ignorar las advertencias del compilador
```java
// El compilador emite "unchecked" warnings por una razón
// SIEMPRE resuelve los warnings, no los suprimas sin justificación
@SuppressWarnings("unchecked") // Solo si estás 100% seguro y documentas por qué
```

### 3. Confundir `List<Object>` con `List<?>`
```java
// List<Object> permite agregar cualquier objeto
// List<?> es de solo lectura (no puedes agregar)
public void procesar(List<?> items) {
    // items.add("algo"); // NO COMPILA
    for (Object item : items) {
        System.out.println(item); // Solo lectura
    }
}
```

## Buenas Prácticas

- **Siempre** especifica los parámetros de tipo (nunca raw types)
- Usa el **operador diamante** `<>` para inferencia: `new ArrayList<>()`
- Prefiere `List<?>` sobre `List<Object>` para parámetros de solo lectura
- Resuelve **todos** los warnings de unchecked antes de hacer merge
- Documenta las restricciones de tipo en el Javadoc

## Checklist de Aprendizaje

- [ ] Entiendo qué problema resuelven los genéricos
- [ ] Sé qué es type safety y por qué importa
- [ ] Comprendo el mecanismo de type erasure
- [ ] Conozco la diferencia entre raw type, `<Object>` y `<?>`
- [ ] Puedo explicar las limitaciones que impone el type erasure
- [ ] Sé cuándo usar `@SuppressWarnings("unchecked")` (casi nunca)

## FAQ - Preguntas Frecuentes

**P: ¿Los genéricos hacen más lento el programa?**
R: No. Debido al type erasure, los genéricos no tienen impacto en el rendimiento en runtime. Son puramente un mecanismo de compilación.

**P: ¿Por qué no puedo usar `int` como parámetro genérico?**
R: Porque los genéricos usan type erasure y se convierten a `Object`. Los primitivos no extienden de `Object`. Usa los wrappers: `Integer`, `Double`, etc.

**P: ¿Qué es el operador diamante `<>`?**
R: Introducido en Java 7, permite que el compilador infiera los tipos: `List<String> lista = new ArrayList<>()` en vez de `new ArrayList<String>()`.

**P: ¿Los genéricos se mantienen en runtime mediante reflexión?**
R: Parcialmente. El type erasure borra los tipos de instancias, pero los tipos genéricos de campos, parámetros de métodos y superclases sí se preservan y son accesibles via reflexión con `getGenericType()`.

## Errores Típicos en Entrevistas

1. **"Los genéricos existen en runtime"** - Falso. Se borran por type erasure.
2. **"List<String> es subclase de List<Object>"** - Falso. Los genéricos son invariantes.
3. **"Se puede hacer `new T()`"** - Falso. No hay info de tipo en runtime.
4. **"List<?> y List<Object> son lo mismo"** - Falso. `List<?>` es de solo lectura; `List<Object>` acepta cualquier objeto.

## Links Oficiales

- [Generics - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/java/generics/index.html)
- [Type Erasure - Oracle](https://docs.oracle.com/javase/tutorial/java/generics/erasure.html)
- [Raw Types - Oracle](https://docs.oracle.com/javase/tutorial/java/generics/rawTypes.html)

## Ejercicios Propuestos

1. **Básico**: Crea una clase `Par<A, B>` que almacene dos valores de tipos diferentes. Implementa `toString()`, `equals()` y `hashCode()`.
2. **Intermedio**: Crea una clase `CacheSimple<K, V>` con métodos `put(K, V)`, `get(K)` y `containsKey(K)`. Usa internamente un `Map<K, V>`.
3. **Avanzado**: Implementa una clase `ResultadoOperacion<T>` que represente el resultado exitoso o fallido de una operación (similar a `Result` en otros lenguajes). Debe tener métodos `exito(T valor)`, `error(String mensaje)` e `isExitoso()`.

---

> **Siguiente**: [02 - Clases Genéricas](./02-clases-genericas.md)
