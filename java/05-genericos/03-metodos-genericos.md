# 03 - Métodos Genéricos en Java

## ¿Qué es un Método Genérico?

Un método genérico es un método que declara sus **propios parámetros de tipo**, independientes de los parámetros de tipo de la clase que lo contiene. Se reconocen porque el parámetro de tipo aparece **antes del tipo de retorno**.

```java
// Sintaxis: <T> aparece ANTES del tipo de retorno
//           |
//           v
public static <T> T primerElemento(List<T> lista) {
    return lista.isEmpty() ? null : lista.get(0);
}
```

La diferencia clave con los métodos de una clase genérica es que el tipo se resuelve **por invocación del método**, no por instancia de la clase.

```java
// Método de clase genérica: T viene de la clase
public class Contenedor<T> {
    public T obtener() { ... }  // T es el mismo de la clase
}

// Método genérico propio: T se resuelve en cada llamada
public class Utilidades {
    public static <T> List<T> repetir(T elemento, int veces) {
        List<T> resultado = new ArrayList<>();
        for (int i = 0; i < veces; i++) {
            resultado.add(elemento);
        }
        return resultado;
    }
}

// Cada llamada puede tener un tipo diferente
List<String> textos = Utilidades.repetir("hola", 3);    // T = String
List<Integer> numeros = Utilidades.repetir(42, 5);       // T = Integer
List<LocalDate> fechas = Utilidades.repetir(LocalDate.now(), 2); // T = LocalDate
```

## Sintaxis Completa

```java
// Método genérico estático
public static <T> T metodoEstatico(T param) { ... }

// Método genérico de instancia
public <T> T metodoInstancia(T param) { ... }

// Múltiples parámetros de tipo
public static <K, V> Map<K, V> crearMapa(K clave, V valor) { ... }

// Con bounded type parameter
public static <T extends Comparable<T>> T maximo(T a, T b) { ... }

// Con múltiples bounds (intersección)
public static <T extends Serializable & Comparable<T>> void procesar(T item) { ... }

// Método genérico en clase genérica (parámetro independiente)
public class Servicio<E> {
    // R es independiente de E
    public <R> R transformar(E entrada, Function<E, R> transformacion) {
        return transformacion.apply(entrada);
    }
}
```

## Inferencia de Tipos (Type Inference)

El compilador de Java puede **inferir** automáticamente los tipos genéricos a partir del contexto, sin necesidad de especificarlos explícitamente.

### Cómo funciona la inferencia

```java
// El compilador infiere T = String por el argumento
String primero = primerElemento(List.of("a", "b", "c")); // T inferido como String

// Inferencia desde el tipo de retorno esperado
List<String> lista = Collections.emptyList(); // T inferido como String

// Inferencia desde múltiples argumentos
Par<String, Integer> par = Par.de("edad", 30); // A=String, B=Integer inferidos

// Cuando la inferencia NO funciona, especificas explícitamente
// (raro en la práctica)
Utilidades.<String>repetir("hola", 3); // Tipo explícito con <String> antes del método
```

### Diagrama de inferencia de tipos

```mermaid
flowchart TD
    A[Invocación del método genérico] --> B{¿Hay argumentos?}
    B -->|Sí| C[Inferir tipo de los argumentos]
    B -->|No| D{¿Hay contexto de retorno?}
    C --> E[Compilador determina T]
    D -->|Sí| F[Inferir tipo del contexto de asignación]
    D -->|No| G[Usar Object como tipo]
    F --> E
    G --> E
    E --> H[Verificación de tipos]
    H -->|OK| I[Compilación exitosa]
    H -->|Error| J[Error de compilación]
```

### Evolución de la inferencia en Java

| Versión | Mejora | Ejemplo |
|---------|--------|---------|
| Java 5 | Inferencia básica en métodos genéricos | `Collections.<String>emptyList()` necesario |
| Java 7 | Operador diamante `<>` | `new ArrayList<>()` |
| Java 8 | Inferencia mejorada con lambdas | Target typing en lambdas |
| Java 10 | `var` (local variable type inference) | `var lista = List.of("a", "b")` |
| Java 11+ | Inferencia en parámetros lambda | `(var x) -> x.length()` |

```java
// Java 5: había que especificar casi todo
List<String> lista5 = Collections.<String>emptyList();
Map<String, List<Integer>> mapa5 = new HashMap<String, List<Integer>>();

// Java 10+: var infiere el tipo completo
var lista10 = List.of("a", "b", "c");                    // List<String>
var mapa10 = Map.of("nums", List.of(1, 2, 3));           // Map<String, List<Integer>>
var resultado = primerElemento(List.of("x", "y"));       // String
```

## Bounded Type Parameters

Los bounded type parameters restringen qué tipos se aceptan como argumento genérico. Se usan con `extends` para upper bounds.

### Upper Bound simple

```java
/**
 * Encuentra el máximo de una lista de elementos comparables.
 * T debe implementar Comparable<T> para poder comparar elementos.
 */
public static <T extends Comparable<T>> T maximo(List<T> lista) {
    if (lista.isEmpty()) {
        throw new IllegalArgumentException("La lista no puede estar vacía");
    }

    T max = lista.get(0);
    for (T elemento : lista) {
        if (elemento.compareTo(max) > 0) {
            max = elemento;
        }
    }
    return max;
}

// Funciona con cualquier Comparable
String maxTexto = maximo(List.of("banana", "manzana", "cereza")); // "manzana"
Integer maxNum = maximo(List.of(3, 7, 1, 9, 4));                  // 9
LocalDate maxFecha = maximo(List.of(
    LocalDate.of(2024, 1, 1),
    LocalDate.of(2025, 6, 15)
)); // 2025-06-15

// NO compila: Object no implementa Comparable
// Object maxObj = maximo(List.of(new Object(), new Object()));
```

### Multiple Bounds (Intersección de tipos)

Un parámetro puede tener múltiples bounds separados por `&`. Solo puede haber una clase (y debe ir primero), pero varias interfaces.

```java
/**
 * T debe ser Number Y Comparable al mismo tiempo.
 * Esto permite usar métodos de Number (doubleValue) y de Comparable (compareTo).
 */
public static <T extends Number & Comparable<T>> T maximo(T a, T b) {
    // Puedo usar compareTo (de Comparable)
    if (a.compareTo(b) >= 0) {
        return a;
    }
    return b;
}

// Funciona con Integer, Double, BigDecimal... (implementan Number Y Comparable)
Integer maxInt = maximo(5, 10);       // 10
Double maxDbl = maximo(3.14, 2.71);   // 3.14
BigDecimal maxBd = maximo(
    new BigDecimal("100.50"),
    new BigDecimal("99.99")
); // 100.50
```

```java
/**
 * Ejemplo empresarial: procesar entidades que son serializables y auditables.
 */
public interface Auditable {
    String getModificadoPor();
    Instant getModificadoEn();
}

public static <T extends Serializable & Auditable> void exportarConAuditoria(List<T> entidades) {
    for (T entidad : entidades) {
        // Puedo usar métodos de Serializable (es serializable) y de Auditable
        System.out.println("Entidad modificada por: " + entidad.getModificadoPor()
            + " en: " + entidad.getModificadoEn());
        // Serializar la entidad (porque implementa Serializable)
        serializarADisco(entidad);
    }
}
```

### Recursive Bounds (Bounds recursivos)

```java
/**
 * Patrón Comparable recursivo: garantiza que T se compara consigo mismo.
 * Esto es el famoso "Comparable<T>" pattern.
 */
public static <T extends Comparable<T>> List<T> ordenar(List<T> lista) {
    List<T> copia = new ArrayList<>(lista);
    Collections.sort(copia); // Funciona porque T es Comparable<T>
    return copia;
}

/**
 * Builder pattern con recursive generics (F-bounded polymorphism).
 * Permite que los métodos del builder retornen el tipo correcto del builder hijo.
 */
public abstract class BaseBuilder<T, B extends BaseBuilder<T, B>> {
    protected String nombre;
    protected String descripcion;

    @SuppressWarnings("unchecked")
    protected B self() {
        return (B) this;
    }

    public B conNombre(String nombre) {
        this.nombre = nombre;
        return self();
    }

    public B conDescripcion(String descripcion) {
        this.descripcion = descripcion;
        return self();
    }

    public abstract T construir();
}

// Builder concreto
public class ProductoBuilder extends BaseBuilder<Producto, ProductoBuilder> {
    private double precio;

    public ProductoBuilder conPrecio(double precio) {
        this.precio = precio;
        return this;
    }

    @Override
    public Producto construir() {
        return new Producto(nombre, descripcion, precio);
    }
}

// Uso fluido: todos los métodos retornan ProductoBuilder
Producto p = new ProductoBuilder()
    .conNombre("Laptop")          // retorna ProductoBuilder, no BaseBuilder
    .conDescripcion("Gaming")     // retorna ProductoBuilder
    .conPrecio(1299.99)           // retorna ProductoBuilder
    .construir();                 // retorna Producto
```

## Ejemplo Empresarial: Servicio de Validación Genérico

```java
/**
 * Sistema de validación genérico para una aplicación empresarial.
 * Demuestra métodos genéricos, bounded types y composición funcional.
 */

// Resultado de validación
public record ErrorValidacion(String campo, String mensaje) {}

// Interface funcional para una regla de validación
@FunctionalInterface
public interface ReglaValidacion<T> {
    Optional<ErrorValidacion> validar(T objeto);
}

// Servicio de validación con métodos genéricos
public class ServicioValidacion {

    /**
     * Método genérico: valida un objeto contra un conjunto de reglas.
     * T puede ser cualquier tipo.
     */
    public <T> List<ErrorValidacion> validar(T objeto, List<ReglaValidacion<T>> reglas) {
        return reglas.stream()
                .map(regla -> regla.validar(objeto))
                .filter(Optional::isPresent)
                .map(Optional::get)
                .toList();
    }

    /**
     * Método genérico con bound: valida y ordena errores.
     * El tipo del campo debe ser Comparable para poder ordenar.
     */
    public <T> List<ErrorValidacion> validarYOrdenar(T objeto, List<ReglaValidacion<T>> reglas) {
        return validar(objeto, reglas).stream()
                .sorted(Comparator.comparing(ErrorValidacion::campo))
                .toList();
    }

    /**
     * Método genérico estático: crea una regla de "campo requerido".
     */
    public static <T> ReglaValidacion<T> campoRequerido(
            String nombreCampo,
            Function<T, Object> extractor) {
        return objeto -> {
            Object valor = extractor.apply(objeto);
            if (valor == null || (valor instanceof String s && s.isBlank())) {
                return Optional.of(new ErrorValidacion(nombreCampo, "es requerido"));
            }
            return Optional.empty();
        };
    }

    /**
     * Método genérico estático: crea una regla de rango numérico.
     */
    public static <T, N extends Number & Comparable<N>> ReglaValidacion<T> enRango(
            String nombreCampo,
            Function<T, N> extractor,
            N minimo,
            N maximo) {
        return objeto -> {
            N valor = extractor.apply(objeto);
            if (valor != null && (valor.compareTo(minimo) < 0 || valor.compareTo(maximo) > 0)) {
                return Optional.of(new ErrorValidacion(
                    nombreCampo,
                    "debe estar entre " + minimo + " y " + maximo
                ));
            }
            return Optional.empty();
        };
    }
}

// Uso
record Empleado(String nombre, String email, Integer edad, BigDecimal salario) {}

public class Main {
    public static void main(String[] args) {
        ServicioValidacion validador = new ServicioValidacion();

        // Definir reglas para Empleado
        List<ReglaValidacion<Empleado>> reglas = List.of(
            ServicioValidacion.campoRequerido("nombre", Empleado::nombre),
            ServicioValidacion.campoRequerido("email", Empleado::email),
            ServicioValidacion.enRango("edad", Empleado::edad, 18, 65),
            ServicioValidacion.enRango("salario", Empleado::salario,
                new BigDecimal("1000"), new BigDecimal("500000"))
        );

        Empleado emp = new Empleado("", null, 17, new BigDecimal("800"));
        List<ErrorValidacion> errores = validador.validar(emp, reglas);

        errores.forEach(e ->
            System.out.println(e.campo() + ": " + e.mensaje())
        );
        // nombre: es requerido
        // email: es requerido
        // edad: debe estar entre 18 y 65
        // salario: debe estar entre 1000 y 500000
    }
}
```

## Tabla Comparativa: Método Genérico vs Método de Clase Genérica

| Aspecto | Método genérico propio | Método de clase genérica |
|---------|----------------------|-------------------------|
| Declaración del tipo | En el método: `<T> void foo(T x)` | En la clase: `class Foo<T>` |
| Alcance del tipo | Solo el método | Toda la instancia |
| Puede ser static | Sí | No (el T de la clase no aplica a static) |
| Inferencia | Por argumentos del método | Al crear la instancia |
| Independencia | Cada llamada puede tener tipo diferente | Fijo por instancia |
| Cuándo usar | Utilidades, factories, transformaciones | Estado parametrizado |

## Cuándo Usar Métodos Genéricos

### Usar cuando:
- Creas **métodos utilitarios** que operan sobre cualquier tipo
- El tipo genérico **no necesita persistir** como estado de la clase
- Necesitas un método **estático** genérico
- El tipo del método es **independiente** del tipo de la clase contenedora

### No usar cuando:
- El tipo ya está definido por la clase genérica
- Solo usas el tipo para **un parámetro** sin valor añadido
- La complejidad de la firma **dificulta la legibilidad**

## Errores Comunes

### 1. Confundir el parámetro de tipo del método con el de la clase
```java
public class Procesador<T> {
    // CUIDADO: este <T> es DIFERENTE al T de la clase
    // Shadowing: el T del método oculta al T de la clase
    public <T> void procesar(T item) { ... }

    // MEJOR: usa un nombre diferente si es un tipo independiente
    public <U> void procesar(U item) { ... }
}
```

### 2. Especificar tipos cuando no es necesario
```java
// INNECESARIO: el compilador infiere el tipo
String s = Utilidades.<String>primerElemento(List.of("a", "b"));

// MEJOR: dejar que el compilador infiera
String s = Utilidades.primerElemento(List.of("a", "b"));
```

### 3. Bounds excesivamente complejos
```java
// Difícil de leer y mantener
public static <T extends Serializable & Comparable<T> & Cloneable> void metodo(T x) { }

// Considerar: ¿realmente necesitas TODOS esos bounds?
```

## Buenas Prácticas

- Deja que la **inferencia de tipos** haga su trabajo; no especifiques tipos explícitamente a menos que sea necesario
- Usa **nombres descriptivos** si hay múltiples parámetros: `<I, O>` (Input, Output) o `<S, T>` (Source, Target)
- No hagas **shadowing** del parámetro de tipo de la clase (no reutilices la misma letra)
- Prefiere un **solo bound** cuando sea posible; si necesitas más de 2, reconsidera el diseño
- Documenta los bounds en **Javadoc**: explica POR QUÉ T necesita extender algo

## Checklist

- [ ] Sé la diferencia entre método genérico propio y método de clase genérica
- [ ] Entiendo la inferencia de tipos y cuándo falla
- [ ] Puedo usar bounded type parameters con `extends`
- [ ] Conozco la sintaxis de multiple bounds (`&`)
- [ ] Entiendo el patrón F-bounded polymorphism (recursive bounds)
- [ ] Sé cuándo es apropiado un método genérico vs parametrizar la clase

## FAQ

**P: ¿Puede un constructor ser genérico?**
R: Sí. `public <T> MiClase(T param)` es válido. El tipo se infiere del argumento.

**P: ¿Los métodos genéricos son más lentos?**
R: No. Por el type erasure, el bytecode resultante es idéntico al de usar Object con casts.

**P: ¿Por qué `T extends Comparable<T>` y no `T implements Comparable<T>`?**
R: En genéricos siempre se usa `extends`, tanto para clases como para interfaces. Es una decisión de diseño del lenguaje.

**P: ¿Puedo tener un lower bound en un método genérico?**
R: No en el parámetro de tipo (`<T super Number>` no es válido). Solo en wildcards (`? super Number`).

## Errores en Entrevistas

1. **"Se puede usar `super` como bound en parámetros de tipo"** - Falso. `<T super X>` no existe. `super` solo funciona con wildcards.
2. **"El tipo genérico del método siempre es el mismo que el de la clase"** - Falso. Un método puede declarar sus propios parámetros independientes.
3. **"No se pueden tener métodos genéricos estáticos"** - Falso. Los métodos estáticos pueden tener sus propios parámetros de tipo.

## Links Oficiales

- [Generic Methods - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/java/generics/methods.html)
- [Bounded Type Parameters - Oracle](https://docs.oracle.com/javase/tutorial/java/generics/bounded.html)
- [Type Inference - Oracle](https://docs.oracle.com/javase/tutorial/java/generics/genTypeInference.html)

## Ejercicios

1. **Básico**: Escribe un método genérico `<T> List<T> filtrar(List<T> lista, Predicate<T> condicion)` que retorne una nueva lista con los elementos que cumplen la condición.
2. **Intermedio**: Crea un método `<T extends Comparable<T>> T mediana(List<T> lista)` que encuentre la mediana de una lista ordenable.
3. **Avanzado**: Implementa un método `<I, O> List<O> transformarYFiltrar(List<I> entrada, Function<I, O> transformacion, Predicate<O> filtro)` y úsalo para transformar una lista de `String` a `Integer` (por longitud) filtrando solo los mayores a 5.

---

> **Anterior**: [02 - Clases Genéricas](./02-clases-genericas.md) | **Siguiente**: [04 - Wildcards](./04-wildcards.md)
