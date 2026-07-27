# 01 - Preguntas de Entrevista: Junior (0-2 anios)

## Java Core

### 1. Cual es la diferencia entre `==` y `.equals()`?

**Respuesta**: `==` compara **referencias** (si apuntan al mismo objeto en memoria). `.equals()` compara **contenido** (valor logico). Para objetos siempre usar `.equals()`.

```java
String a = new String("Java");
String b = new String("Java");

a == b;        // false - son objetos diferentes en memoria
a.equals(b);   // true  - tienen el mismo contenido

// Caso especial: String Pool
String c = "Java";
String d = "Java";
c == d;        // true  - el String Pool reutiliza la misma referencia
c.equals(d);   // true
```

### 2. Que son los tipos primitivos en Java? Cuantos hay?

**Respuesta**: Son 8 tipos que NO son objetos y se almacenan directamente en el stack:
`byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean`.

| Primitivo | Wrapper | Tamano | Valor Default |
|-----------|---------|--------|---------------|
| int | Integer | 32 bits | 0 |
| long | Long | 64 bits | 0L |
| double | Double | 64 bits | 0.0 |
| boolean | Boolean | 1 bit | false |
| char | Character | 16 bits | '\u0000' |
| byte | Byte | 8 bits | 0 |
| short | Short | 16 bits | 0 |
| float | Float | 32 bits | 0.0f |

### 3. Que es autoboxing y unboxing?

**Respuesta**: Autoboxing es la conversion automatica de primitivo a wrapper. Unboxing es lo inverso.

```java
// Autoboxing: int -> Integer
Integer num = 42;  // Equivale a Integer.valueOf(42)

// Unboxing: Integer -> int
int valor = num;   // Equivale a num.intValue()

// Cuidado con null en unboxing
Integer nulo = null;
int crash = nulo;  // NullPointerException!
```

### 4. Cual es la diferencia entre String, StringBuilder y StringBuffer?

**Respuesta**:

| Caracteristica | String | StringBuilder | StringBuffer |
|----------------|--------|---------------|--------------|
| Mutabilidad | Inmutable | Mutable | Mutable |
| Thread-safe | Si (inmutable) | No | Si (synchronized) |
| Performance | Lenta en concatenacion | Rapida | Media |
| Uso | General | Concatenacion en loops | Concatenacion multithreaded |

```java
// String: cada operacion crea nuevo objeto
String s = "Hello";
s += " World";  // Nuevo String creado

// StringBuilder: modifica el mismo objeto (rapido)
StringBuilder sb = new StringBuilder("Hello");
sb.append(" World");  // Modifica in-place
```

### 5. Que es final en Java?

**Respuesta**: `final` tiene tres usos:
- **Variable**: No se puede reasignar (constante)
- **Metodo**: No se puede sobreescribir (override)
- **Clase**: No se puede heredar (extender)

```java
final int MAX = 100;         // Variable: no se puede cambiar
// MAX = 200;                // ERROR de compilacion

final class Inmutable { }    // Clase: no se puede extender
// class Hija extends Inmutable { }  // ERROR

class Padre {
    final void metodo() { }  // Metodo: no se puede override
}
```

### 6. Que es la diferencia entre abstract class e interface?

**Respuesta**:

| Aspecto | Abstract Class | Interface |
|---------|---------------|-----------|
| Herencia | Una sola (extends) | Multiples (implements) |
| Constructor | Si puede tener | No |
| Estado | Si (variables de instancia) | Solo constantes (static final) |
| Metodos | Abstractos y concretos | Abstractos, default, static |
| Modificadores | Cualquiera | Siempre public |
| Uso | "Es un" (IS-A) | "Puede hacer" (CAN-DO) |

```java
// Interface: define contrato
public interface Volador {
    void volar();
    default String tipo() { return "Volador"; }
}

// Abstract class: comparte implementacion
public abstract class Animal {
    protected String nombre;
    public Animal(String nombre) { this.nombre = nombre; }
    abstract void hacerSonido();
    public String getNombre() { return nombre; }
}
```

### 7. Que son los modificadores de acceso?

| Modificador | Misma Clase | Mismo Paquete | Subclase | Todo |
|-------------|:-----------:|:-------------:|:--------:|:----:|
| `public` | Si | Si | Si | Si |
| `protected` | Si | Si | Si | No |
| (default) | Si | Si | No | No |
| `private` | Si | No | No | No |

### 8. Que es un constructor?

**Respuesta**: Un metodo especial que se llama al crear un objeto con `new`. Tiene el mismo nombre que la clase y no tiene tipo de retorno.

```java
public class Producto {
    private String nombre;
    private double precio;

    // Constructor sin parametros (default)
    public Producto() {
        this("Sin nombre", 0.0);  // Llama al otro constructor
    }

    // Constructor con parametros
    public Producto(String nombre, double precio) {
        this.nombre = nombre;  // this diferencia el parametro del atributo
        this.precio = precio;
    }
}
```

### 9. Que es la herencia en Java?

**Respuesta**: Mecanismo por el cual una clase (hija) adquiere propiedades y comportamientos de otra (padre). Java solo permite herencia simple (una sola clase padre).

```java
public class Animal {
    protected String nombre;
    public void comer() { System.out.println(nombre + " come"); }
}

public class Perro extends Animal {
    @Override
    public void comer() {
        System.out.println(nombre + " come croquetas");  // Override del metodo
    }

    public void ladrar() { System.out.println("Guau!"); }  // Metodo propio
}
```

### 10. Que es polimorfismo?

**Respuesta**: La capacidad de un objeto de tomar multiples formas. Se manifiesta de dos maneras:
- **Compile-time** (overloading): Mismo nombre de metodo, diferentes parametros
- **Runtime** (overriding): Subclase redefine metodo de la superclase

```java
// Overloading (compile-time)
public int sumar(int a, int b) { return a + b; }
public double sumar(double a, double b) { return a + b; }

// Overriding (runtime)
Animal animal = new Perro();  // Variable tipo Animal, objeto tipo Perro
animal.comer();  // Ejecuta el metodo de Perro (runtime dispatch)
```

## Colecciones

### 11. Cual es la diferencia entre ArrayList y LinkedList?

| Aspecto | ArrayList | LinkedList |
|---------|-----------|------------|
| Estructura | Array dinamico | Lista doblemente enlazada |
| Acceso por indice | O(1) | O(n) |
| Insercion al final | O(1) amortizado | O(1) |
| Insercion al inicio | O(n) | O(1) |
| Memoria | Menos (solo datos) | Mas (datos + punteros) |
| **Uso recomendado** | **Casi siempre** | Inserciones frecuentes al inicio |

### 12. Como funciona HashMap internamente?

**Respuesta**: HashMap usa un array de buckets. Cada key se pasa por `hashCode()` para determinar el bucket. Si hay colision (dos keys en el mismo bucket), se usa una LinkedList (o TreeMap si hay muchas colisiones en Java 8+).

```java
Map<String, Integer> mapa = new HashMap<>();
mapa.put("Java", 21);    // hashCode("Java") -> indice del bucket
mapa.put("Spring", 3);
mapa.get("Java");         // 21 - O(1) en promedio

// Siempre implementar hashCode() y equals() juntos
// Si equals() es true, hashCode() DEBE ser igual
```

### 13. Cual es la diferencia entre HashMap y HashTable?

| Aspecto | HashMap | HashTable |
|---------|---------|-----------|
| Thread-safe | No | Si (synchronized) |
| Nulls | Permite key y value null | No permite nulls |
| Performance | Rapido | Lento (synchronized) |
| Herencia | AbstractMap | Dictionary (legacy) |
| **Recomendacion** | **Usar este** | No usar (legacy) |

> Para thread-safety, usar `ConcurrentHashMap` en lugar de `HashTable`.

### 14. Que es la interfaz Iterable y como funciona for-each?

```java
// for-each funciona con cualquier Iterable
List<String> nombres = List.of("Ana", "Carlos", "Diana");

for (String nombre : nombres) {
    System.out.println(nombre);
}

// Es equivalente a:
Iterator<String> it = nombres.iterator();
while (it.hasNext()) {
    String nombre = it.next();
    System.out.println(nombre);
}
```

### 15. Cual es la diferencia entre List, Set y Map?

| Interfaz | Duplicados | Orden | Acceso | Ejemplo |
|----------|:---------:|:-----:|--------|---------|
| List | Si | Mantiene insercion | Por indice | ArrayList |
| Set | No | Sin garantia* | Sin indice | HashSet |
| Map | Keys unicas | Sin garantia* | Por key | HashMap |

*TreeSet/TreeMap mantienen orden natural, LinkedHashSet/LinkedHashMap mantienen orden de insercion.

## Excepciones

### 16. Cual es la diferencia entre checked y unchecked exceptions?

| Tipo | Hereda de | Verificacion | Ejemplo |
|------|-----------|-------------|---------|
| Checked | Exception | Compilador obliga try/catch o throws | IOException, SQLException |
| Unchecked | RuntimeException | No se verifica en compilacion | NullPointerException, IllegalArgumentException |
| Error | Error | No se debe atrapar | OutOfMemoryError, StackOverflowError |

```java
// Checked: OBLIGATORIO manejar
try {
    FileReader fr = new FileReader("archivo.txt");
} catch (FileNotFoundException e) {
    System.out.println("Archivo no encontrado");
}

// Unchecked: No obliga manejo pero puede ocurrir
String s = null;
s.length();  // NullPointerException en runtime
```

### 17. Que es try-with-resources?

**Respuesta**: Cierra automaticamente recursos que implementan `AutoCloseable`. Introducido en Java 7.

```java
// Sin try-with-resources (viejo, propenso a leaks)
BufferedReader br = null;
try {
    br = new BufferedReader(new FileReader("file.txt"));
    String linea = br.readLine();
} finally {
    if (br != null) br.close();  // Facil de olvidar
}

// Con try-with-resources (moderno, seguro)
try (var br = new BufferedReader(new FileReader("file.txt"))) {
    String linea = br.readLine();
}  // Se cierra automaticamente, incluso si hay excepcion
```

## OOP

### 18. Que son los pilares de la OOP?

1. **Encapsulamiento**: Ocultar datos internos, exponer via metodos
2. **Herencia**: Reutilizar codigo de una clase padre
3. **Polimorfismo**: Un objeto puede tomar multiples formas
4. **Abstraccion**: Mostrar solo lo esencial, ocultar complejidad

### 19. Que es encapsulamiento?

```java
// MALO: Atributos publicos
public class Cuenta {
    public double saldo;  // Cualquiera puede modificar directamente
}

// BIEN: Encapsulado con getters/setters y validacion
public class Cuenta {
    private double saldo;  // Privado

    public double getSaldo() { return saldo; }

    public void depositar(double monto) {
        if (monto <= 0) throw new IllegalArgumentException("Monto debe ser positivo");
        this.saldo += monto;
    }

    public void retirar(double monto) {
        if (monto > saldo) throw new IllegalStateException("Saldo insuficiente");
        this.saldo -= monto;
    }
}
```

### 20. Que es `this` y `super`?

```java
// this: referencia al objeto actual
public class Producto {
    private String nombre;

    public Producto(String nombre) {
        this.nombre = nombre;  // this.nombre = atributo, nombre = parametro
    }

    public Producto() {
        this("Default");  // Llama al otro constructor
    }
}

// super: referencia a la clase padre
public class ProductoDigital extends Producto {
    private String url;

    public ProductoDigital(String nombre, String url) {
        super(nombre);  // Llama al constructor del padre
        this.url = url;
    }
}
```

## Preguntas Adicionales (21-50)

### 21. Que es el String Pool?
Java mantiene un pool de Strings literales para reutilizar memoria. Los literales de String (`"hola"`) van al pool; `new String("hola")` crea un nuevo objeto fuera del pool.

### 22. Puede un constructor ser privado?
Si. Se usa en patrones como Singleton, Factory, y clases utilitarias.

### 23. Que es static en Java?
Pertenece a la clase, no a la instancia. Se comparte entre todos los objetos.

### 24. Que es un enum?
Tipo de dato que define un conjunto fijo de constantes: `enum Estado { ACTIVO, INACTIVO, PENDIENTE }`

### 25. Que es un array vs ArrayList?
Array tiene tamano fijo y puede ser de primitivos. ArrayList es dinamico y solo objetos.

### 26. Que pasa si no implemento hashCode() al implementar equals()?
Viola el contrato: objetos iguales tendrian diferentes hashCodes. HashMap no funcionaria correctamente.

### 27. Que es el garbage collector?
Proceso automatico que libera memoria de objetos sin referencias.

### 28. Que es NullPointerException y como se evita?
Ocurre al acceder a un metodo/atributo de una referencia null. Se evita con: null checks, Optional, inicializacion.

### 29. Cual es la diferencia entre metodo de instancia y metodo estatico?
- Instancia: requiere un objeto, accede a `this`
- Estatico: se llama en la clase, no accede a `this`

### 30. Que es un package en Java?
Espacio de nombres para organizar clases. Evita conflictos de nombres.

### 31. Que es la sobrecarga de metodos (overloading)?
Mismo nombre, diferentes parametros (tipo o cantidad).

### 32. Que es la sobreescritura de metodos (overriding)?
La subclase redefine un metodo de la superclase con `@Override`.

### 33. Puede un metodo retornar multiples valores?
No directamente. Usar: Record, List, Map, o un objeto wrapper.

### 34. Que es casting en Java?
Convertir un tipo a otro. Upcasting (automatico), downcasting (explicito con riesgo de ClassCastException).

### 35. Que hace el operador instanceof?
Verifica si un objeto es instancia de una clase o interfaz.

### 36. Que son las anotaciones?
Metadata que se agrega al codigo. Ejemplos: `@Override`, `@Deprecated`, `@SuppressWarnings`.

### 37. Que es un wrapper class?
Clase que envuelve un primitivo en un objeto: Integer, Double, Boolean, etc.

### 38. Para que sirve var en Java?
Inferencia de tipos locales (Java 10+). El compilador deduce el tipo.

### 39. Que es Optional?
Contenedor que puede o no tener un valor. Evita null y NullPointerException.

### 40. Que es un record en Java?
Clase inmutable con constructor, getters, equals, hashCode y toString generados automaticamente.

### 41. Que hace Collections.unmodifiableList()?
Retorna una vista inmutable de la lista (no se puede agregar ni eliminar).

### 42. Cual es la diferencia entre Comparable y Comparator?
- `Comparable`: define orden natural EN la clase (`compareTo`)
- `Comparator`: define orden EXTERNO a la clase (`compare`)

### 43. Que es un for-each loop?
Itera sobre Iterable/array sin indice: `for (String s : lista)`

### 44. Que es un ternary operator?
Expresion condicional inline: `resultado = condicion ? valorTrue : valorFalse;`

### 45. Que hace `break` y `continue`?
- `break`: sale del loop/switch
- `continue`: salta a la siguiente iteracion

### 46. Que es el scope de una variable?
El bloque de codigo donde la variable es accesible (entre `{}`).

### 47. Que pasa si divido un entero por cero?
`ArithmeticException` para int/long. Para double: `Infinity` o `NaN`.

### 48. Que es inmutabilidad?
Un objeto inmutable no puede cambiar su estado despues de crearse. Ejemplo: String, Records.

### 49. Para que sirve la anotacion @Override?
Indica al compilador que el metodo sobreescribe uno de la superclase. Da error si no existe.

### 50. Que son los generics?
Permiten escribir clases/metodos que trabajan con cualquier tipo: `List<String>`, `Map<K,V>`.

```java
// Metodo generico
public <T> List<T> filtrar(List<T> lista, Predicate<T> criterio) {
    return lista.stream().filter(criterio).toList();
}
```

## Errores Comunes en Entrevistas Junior

1. **Confundir == con equals()** para Strings
2. **No saber la diferencia entre ArrayList y LinkedList** (casi siempre usar ArrayList)
3. **No mencionar que String es inmutable**
4. **No saber que hashCode y equals van juntos**
5. **No conocer try-with-resources**
6. **Confundir checked y unchecked exceptions**
7. **No saber que null no es un tipo**
8. **No conocer Optional basico**

---

> Todas las respuestas aplican para Java 21. Adaptar segun la version que use la empresa.
