# 04 - Composición Funcional en Java

## ¿Qué es la Composición Funcional?

La composición funcional es el proceso de **combinar funciones simples para crear funciones más complejas**. En Java, las interfaces funcionales del paquete `java.util.function` proporcionan métodos `default` que permiten encadenar y componer comportamientos.

```java
// Funciones simples
Function<String, String> trim = String::trim;
Function<String, String> upper = String::toUpperCase;
Function<String, Integer> longitud = String::length;

// Composición: combinar en una sola función
Function<String, Integer> trimUpperLength = trim
    .andThen(upper)
    .andThen(longitud);

int resultado = trimUpperLength.apply("  hola mundo  "); // 10
// trim -> "hola mundo" -> upper -> "HOLA MUNDO" -> length -> 10
```

### Diagrama de composición

```mermaid
flowchart LR
    A["Input: '  hola mundo  '"] --> B["trim()"]
    B --> C["'hola mundo'"]
    C --> D["toUpperCase()"]
    D --> E["'HOLA MUNDO'"]
    E --> F["length()"]
    F --> G["Output: 10"]

    style A fill:#e3f2fd
    style G fill:#e8f5e9
```

## Métodos de Composición por Interface

### Tabla resumen

| Interface | Método | Descripción | Ejemplo |
|-----------|--------|-------------|---------|
| `Function<T,R>` | `andThen(Function)` | Ejecuta después | `f.andThen(g)` = g(f(x)) |
| `Function<T,R>` | `compose(Function)` | Ejecuta antes | `f.compose(g)` = f(g(x)) |
| `Consumer<T>` | `andThen(Consumer)` | Ejecuta después | `c1.andThen(c2)` |
| `Predicate<T>` | `and(Predicate)` | AND lógico | `p1.and(p2)` |
| `Predicate<T>` | `or(Predicate)` | OR lógico | `p1.or(p2)` |
| `Predicate<T>` | `negate()` | NOT lógico | `p.negate()` |
| `UnaryOperator<T>` | `andThen(Function)` | Hereda de Function | `op.andThen(f)` |
| `UnaryOperator<T>` | `compose(Function)` | Hereda de Function | `op.compose(f)` |

## andThen() - Ejecutar Después

`andThen()` ejecuta la función actual **primero** y luego aplica la función pasada como argumento al resultado.

```java
// f.andThen(g) equivale a g(f(x))
// Primero f, luego g

Function<Integer, Integer> duplicar = x -> x * 2;
Function<Integer, Integer> sumar10 = x -> x + 10;

// duplicar primero, luego sumar10
Function<Integer, Integer> duplicarYSumar = duplicar.andThen(sumar10);
int resultado = duplicarYSumar.apply(5); // (5 * 2) + 10 = 20

// Encadenamiento múltiple
Function<String, String> pipeline = ((Function<String, String>) String::trim)
    .andThen(String::toLowerCase)
    .andThen(s -> s.replaceAll("\\s+", "-"))
    .andThen(s -> s.replaceAll("[^a-z0-9-]", ""));

String slug = pipeline.apply("  ¡Hola Mundo!  "); // "hola-mundo"
```

### Diagrama de andThen

```mermaid
flowchart LR
    A["x"] --> B["f(x)"]
    B --> C["g(f(x))"]
    D["f.andThen(g)"] -.-> B
    D -.-> C

    style D fill:#fff3e0
```

## compose() - Ejecutar Antes

`compose()` ejecuta la función pasada como argumento **primero** y luego aplica la función actual al resultado. Es el orden **inverso** de `andThen()`.

```java
// f.compose(g) equivale a f(g(x))
// Primero g, luego f

Function<Integer, Integer> duplicar = x -> x * 2;
Function<Integer, Integer> sumar10 = x -> x + 10;

// sumar10 primero (compose), luego duplicar
Function<Integer, Integer> sumarYDuplicar = duplicar.compose(sumar10);
int resultado = sumarYDuplicar.apply(5); // (5 + 10) * 2 = 30

// Comparación directa
Function<Integer, Integer> conAndThen = duplicar.andThen(sumar10);  // (5*2)+10 = 20
Function<Integer, Integer> conCompose = duplicar.compose(sumar10);  // (5+10)*2 = 30
```

### Diferencia entre andThen y compose

```mermaid
flowchart TD
    subgraph andThen ["f.andThen(g): primero f, luego g"]
        A1["x=5"] --> B1["f: 5*2=10"] --> C1["g: 10+10=20"]
    end

    subgraph compose ["f.compose(g): primero g, luego f"]
        A2["x=5"] --> B2["g: 5+10=15"] --> C2["f: 15*2=30"]
    end
```

| Método | Orden de ejecución | Equivalencia | Mnemónico |
|--------|-------------------|--------------|-----------|
| `f.andThen(g)` | f primero, g después | `g(f(x))` | "f **y entonces** g" |
| `f.compose(g)` | g primero, f después | `f(g(x))` | "f **compuesto con** g" (g va primero) |

### ¿Cuándo usar cada uno?

```java
// andThen: más intuitivo, orden de lectura = orden de ejecución
// Se lee de izquierda a derecha
Function<String, String> pipeline = trim
    .andThen(lower)
    .andThen(slug);
// Ejecuta: trim -> lower -> slug (mismo orden que se lee)

// compose: útil cuando construyes funciones "de afuera hacia adentro"
// Se lee como notación matemática: f(g(x))
Function<String, Integer> contarPalabras = contar.compose(separar).compose(limpiar);
// Ejecuta: limpiar -> separar -> contar (orden inverso a la lectura)

// RECOMENDACIÓN: preferir andThen por ser más legible
```

## Composición de Predicates: and(), or(), negate()

### and() - AND lógico

```java
Predicate<Integer> esPar = n -> n % 2 == 0;
Predicate<Integer> esPositivo = n -> n > 0;
Predicate<Integer> esMenorQue100 = n -> n < 100;

// Combinar con AND
Predicate<Integer> esParPositivoYPequeno = esPar
    .and(esPositivo)
    .and(esMenorQue100);

esParPositivoYPequeno.test(42);   // true (par, positivo, < 100)
esParPositivoYPequeno.test(-2);   // false (par, pero negativo)
esParPositivoYPequeno.test(150);  // false (par, positivo, pero >= 100)

// Uso con stream
List<Integer> filtrados = numeros.stream()
    .filter(esParPositivoYPequeno)
    .toList();
```

### or() - OR lógico

```java
Predicate<String> esEmail = s -> s.contains("@");
Predicate<String> esTelefono = s -> s.matches("\\+?\\d{10,}");

// Combinar con OR
Predicate<String> esContacto = esEmail.or(esTelefono);

esContacto.test("ana@mail.com");   // true
esContacto.test("+1234567890");    // true
esContacto.test("no es contacto"); // false

// Uso empresarial: criterios de búsqueda
Predicate<Producto> buscarPorNombre = p ->
    p.nombre().toLowerCase().contains(termino.toLowerCase());
Predicate<Producto> buscarPorSku = p ->
    p.sku().equalsIgnoreCase(termino);
Predicate<Producto> buscarPorCategoria = p ->
    p.categoria().equalsIgnoreCase(termino);

Predicate<Producto> busquedaGlobal = buscarPorNombre
    .or(buscarPorSku)
    .or(buscarPorCategoria);

List<Producto> resultados = productos.stream()
    .filter(busquedaGlobal)
    .toList();
```

### negate() - NOT lógico

```java
Predicate<String> esVacio = String::isBlank;
Predicate<String> noEsVacio = esVacio.negate();

// Equivalente a Predicate.not() (Java 11+)
Predicate<String> noEsVacio2 = Predicate.not(String::isBlank);

// Uso con stream
List<String> noVacios = strings.stream()
    .filter(noEsVacio)
    .toList();

// Ejemplo empresarial: excluir inactivos
Predicate<Empleado> esInactivo = e -> e.estado() == Estado.INACTIVO;
Predicate<Empleado> esActivo = esInactivo.negate();

List<Empleado> activos = empleados.stream()
    .filter(esActivo)
    .toList();
```

### Combinaciones complejas de predicados

```java
// Ejemplo empresarial: reglas de descuento
Predicate<Cliente> esVIP = Cliente::esVIP;
Predicate<Cliente> tieneAntiguedad = c -> c.antiguedadAnios() > 2;
Predicate<Cliente> compraReciente = c ->
    c.ultimaCompra().isAfter(LocalDate.now().minusMonths(3));
Predicate<Cliente> esMoroso = c -> c.saldoPendiente().compareTo(BigDecimal.ZERO) > 0;

// Elegible para descuento: (VIP O antigüedad > 2) Y compra reciente Y NO moroso
Predicate<Cliente> elegibleDescuento = esVIP
    .or(tieneAntiguedad)
    .and(compraReciente)
    .and(esMoroso.negate());

List<Cliente> beneficiarios = clientes.stream()
    .filter(elegibleDescuento)
    .toList();
```

### Tabla de verdad de predicados compuestos

| `p1` | `p2` | `p1.and(p2)` | `p1.or(p2)` | `p1.negate()` |
|------|------|-------------|-------------|---------------|
| true | true | true | true | false |
| true | false | false | true | false |
| false | true | false | true | true |
| false | false | false | false | true |

## Composición de Consumers: andThen()

Los Consumers se pueden encadenar para ejecutar **múltiples acciones** sobre el mismo elemento:

```java
Consumer<Pedido> validar = p -> {
    if (p.items().isEmpty()) throw new IllegalArgumentException("Pedido sin items");
};

Consumer<Pedido> calcularTotal = p -> {
    BigDecimal total = p.items().stream()
        .map(Item::subtotal)
        .reduce(BigDecimal.ZERO, BigDecimal::add);
    p.setTotal(total);
};

Consumer<Pedido> guardar = p -> repositorio.save(p);

Consumer<Pedido> notificar = p ->
    emailService.enviar(p.cliente().email(), "Pedido #" + p.id() + " procesado");

Consumer<Pedido> logear = p ->
    logger.info("Pedido procesado: {}", p.id());

// Pipeline de procesamiento
Consumer<Pedido> procesarPedido = validar
    .andThen(calcularTotal)
    .andThen(guardar)
    .andThen(notificar)
    .andThen(logear);

// Ejecutar el pipeline para cada pedido
pedidos.forEach(procesarPedido);
```

```mermaid
flowchart LR
    A["Pedido"] --> B["validar"]
    B --> C["calcularTotal"]
    C --> D["guardar"]
    D --> E["notificar"]
    E --> F["logear"]

    style A fill:#e3f2fd
```

## Chaining (Encadenamiento)

El encadenamiento es el patrón de componer múltiples operaciones funcionales en un pipeline fluido:

```java
/**
 * Ejemplo completo de chaining: sistema de transformación de texto.
 */
public class TransformadorTexto {

    // Cada transformación es un UnaryOperator<String>
    private final List<UnaryOperator<String>> transformaciones = new ArrayList<>();

    public TransformadorTexto agregar(UnaryOperator<String> transformacion) {
        transformaciones.add(transformacion);
        return this; // Fluent API
    }

    public UnaryOperator<String> construir() {
        return transformaciones.stream()
            .reduce(UnaryOperator.identity(), (f, g) -> s -> g.apply(f.apply(s)));
        // Equivalente a: f1.andThen(f2).andThen(f3)...
    }

    // Transformaciones predefinidas
    public static UnaryOperator<String> trim() { return String::trim; }
    public static UnaryOperator<String> lower() { return String::toLowerCase; }
    public static UnaryOperator<String> upper() { return String::toUpperCase; }
    public static UnaryOperator<String> reemplazar(String regex, String reemplazo) {
        return s -> s.replaceAll(regex, reemplazo);
    }
    public static UnaryOperator<String> truncar(int maxLength) {
        return s -> s.length() > maxLength ? s.substring(0, maxLength) : s;
    }
}

// Uso
UnaryOperator<String> slugify = new TransformadorTexto()
    .agregar(TransformadorTexto.trim())
    .agregar(TransformadorTexto.lower())
    .agregar(TransformadorTexto.reemplazar("[^a-z0-9\\s]", ""))
    .agregar(TransformadorTexto.reemplazar("\\s+", "-"))
    .agregar(TransformadorTexto.truncar(50))
    .construir();

String slug = slugify.apply("  ¡Hola Mundo! Esto es un Título  ");
// "hola-mundo-esto-es-un-titulo"
```

## Ejemplo Empresarial Completo: Sistema de Validación Composable

```java
/**
 * Sistema de validación empresarial donde las reglas se componen
 * usando programación funcional.
 */
public class SistemaValidacion {

    // Resultado de validación
    record ErrorValidacion(String campo, String mensaje, String severidad) {}

    // Un validador es una Function que retorna lista de errores
    @FunctionalInterface
    interface Validador<T> {
        List<ErrorValidacion> validar(T objeto);

        // Composición: combinar validadores
        default Validador<T> y(Validador<T> otro) {
            return objeto -> {
                List<ErrorValidacion> errores = new ArrayList<>(this.validar(objeto));
                errores.addAll(otro.validar(objeto));
                return errores;
            };
        }

        // Composición: validar solo si el predicado se cumple
        default Validador<T> cuando(Predicate<T> condicion) {
            return objeto -> condicion.test(objeto)
                ? this.validar(objeto)
                : List.of();
        }

        // Factory: crear validador desde predicado
        static <T> Validador<T> de(
                Predicate<T> predicado,
                String campo,
                String mensaje,
                String severidad) {
            return objeto -> predicado.test(objeto)
                ? List.of()
                : List.of(new ErrorValidacion(campo, mensaje, severidad));
        }

        // Factory: campo requerido
        static <T> Validador<T> requerido(
                Function<T, ?> extractor,
                String campo) {
            return objeto -> {
                Object valor = extractor.apply(objeto);
                boolean valido = valor != null
                    && !(valor instanceof String s && s.isBlank());
                return valido
                    ? List.of()
                    : List.of(new ErrorValidacion(campo, "es requerido", "ERROR"));
            };
        }

        // Factory: longitud mínima
        static <T> Validador<T> longitudMinima(
                Function<T, String> extractor,
                String campo,
                int minimo) {
            return objeto -> {
                String valor = extractor.apply(objeto);
                return valor != null && valor.length() >= minimo
                    ? List.of()
                    : List.of(new ErrorValidacion(campo,
                        "debe tener al menos " + minimo + " caracteres", "ERROR"));
            };
        }

        // Factory: rango numérico
        static <T> Validador<T> rango(
                Function<T, ? extends Number> extractor,
                String campo,
                double min,
                double max) {
            return objeto -> {
                Number valor = extractor.apply(objeto);
                if (valor == null) return List.of();
                double d = valor.doubleValue();
                return d >= min && d <= max
                    ? List.of()
                    : List.of(new ErrorValidacion(campo,
                        "debe estar entre " + min + " y " + max, "ERROR"));
            };
        }
    }

    // Uso del sistema
    record Empleado(String nombre, String email, Integer edad, Double salario) {}

    public static void main(String[] args) {
        // Componer validaciones
        Validador<Empleado> validadorEmpleado =
            Validador.<Empleado>requerido(Empleado::nombre, "nombre")
            .y(Validador.longitudMinima(Empleado::nombre, "nombre", 2))
            .y(Validador.requerido(Empleado::email, "email"))
            .y(Validador.de(
                e -> e.email() != null && e.email().contains("@"),
                "email", "debe ser válido", "ERROR"))
            .y(Validador.<Empleado>rango(Empleado::edad, "edad", 18, 70))
            .y(Validador.<Empleado>rango(Empleado::salario, "salario", 1000, 500000)
                .cuando(e -> e.salario() != null)); // Solo validar si tiene salario

        // Validar un empleado
        Empleado emp = new Empleado("", "invalid", 15, null);
        List<ErrorValidacion> errores = validadorEmpleado.validar(emp);

        errores.forEach(e ->
            System.out.printf("[%s] %s: %s%n", e.severidad(), e.campo(), e.mensaje())
        );
        // [ERROR] nombre: es requerido
        // [ERROR] nombre: debe tener al menos 2 caracteres
        // [ERROR] email: debe ser válido
        // [ERROR] edad: debe estar entre 18.0 y 70.0
    }
}
```

## Composición con Comparator

Los `Comparator` también soportan composición funcional:

```java
// Comparadores simples
Comparator<Empleado> porNombre = Comparator.comparing(Empleado::nombre);
Comparator<Empleado> porSalario = Comparator.comparing(Empleado::salario);
Comparator<Empleado> porEdad = Comparator.comparing(Empleado::edad);

// Composición con thenComparing
Comparator<Empleado> compuesto = porNombre
    .thenComparing(porSalario.reversed())    // Desempate por salario descendente
    .thenComparing(porEdad);                  // Segundo desempate por edad

// reversed(): invierte el orden
Comparator<Empleado> porSalarioDesc = porSalario.reversed();

// nullsFirst / nullsLast: manejo de nulls
Comparator<Empleado> conNulls = Comparator
    .comparing(Empleado::nombre, Comparator.nullsLast(Comparator.naturalOrder()));

// Ejemplo empresarial: ordenamiento complejo de productos
Comparator<Producto> ordenCatalogo = Comparator
    .comparing(Producto::isDestacado, Comparator.reverseOrder()) // Destacados primero
    .thenComparing(Producto::categoria)                           // Luego por categoría
    .thenComparing(Producto::precio)                              // Luego por precio
    .thenComparing(Producto::nombre);                             // Finalmente por nombre

List<Producto> catalogo = productos.stream()
    .sorted(ordenCatalogo)
    .toList();
```

## Patrón Decorator con Composición Funcional

```java
/**
 * Patrón Decorator implementado con composición funcional.
 * Cada decorador es una Function que envuelve a otra.
 */
public class HttpPipeline {

    @FunctionalInterface
    interface Handler {
        String handle(String request);
    }

    // Decoradores como funciones de orden superior
    static UnaryOperator<Handler> conLogging(Logger logger) {
        return handler -> request -> {
            logger.info("Request: {}", request);
            String response = handler.handle(request);
            logger.info("Response: {}", response);
            return response;
        };
    }

    static UnaryOperator<Handler> conAutenticacion(AuthService auth) {
        return handler -> request -> {
            if (!auth.isAuthenticated(request)) {
                return "401 Unauthorized";
            }
            return handler.handle(request);
        };
    }

    static UnaryOperator<Handler> conCache(Map<String, String> cache) {
        return handler -> request -> {
            if (cache.containsKey(request)) {
                return cache.get(request);
            }
            String response = handler.handle(request);
            cache.put(request, response);
            return response;
        };
    }

    static UnaryOperator<Handler> conRateLimiting(int maxRequests) {
        AtomicInteger contador = new AtomicInteger(0);
        return handler -> request -> {
            if (contador.incrementAndGet() > maxRequests) {
                return "429 Too Many Requests";
            }
            return handler.handle(request);
        };
    }

    // Componer el pipeline
    public static void main(String[] args) {
        // Handler base
        Handler baseHandler = request -> "200 OK: " + request;

        // Componer decoradores
        Handler pipeline = Stream.<UnaryOperator<Handler>>of(
                conRateLimiting(100),
                conAutenticacion(new AuthService()),
                conCache(new ConcurrentHashMap<>()),
                conLogging(LoggerFactory.getLogger("HTTP"))
            )
            .reduce(UnaryOperator.identity(), (a, b) -> h -> b.apply(a.apply(h)))
            .apply(baseHandler);

        // Ejecutar
        String response = pipeline.handle("GET /api/users");
    }
}
```

## Ventajas de la Composición Funcional

1. **Modularidad**: cada función hace una sola cosa
2. **Reutilización**: las funciones simples se combinan de diferentes formas
3. **Testabilidad**: cada función se prueba independientemente
4. **Legibilidad**: el pipeline expresa claramente la secuencia de operaciones
5. **Flexibilidad**: agregar/quitar pasos es trivial

## Desventajas

1. **Debugging**: stack traces más complejos
2. **Rendimiento**: overhead de objetos funcionales (generalmente despreciable)
3. **Curva de aprendizaje**: pensar en composición requiere práctica
4. **Tipos complejos**: las firmas de tipos compuestos pueden ser difíciles de leer

## Errores Comunes

### 1. Confundir andThen con compose
```java
Function<Integer, Integer> f = x -> x * 2;
Function<Integer, Integer> g = x -> x + 10;

f.andThen(g).apply(5);  // (5*2)+10 = 20  (f primero, g después)
f.compose(g).apply(5);  // (5+10)*2 = 30  (g primero, f después)
```

### 2. Olvidar que negate() no modifica el predicado original
```java
Predicate<Integer> esPar = n -> n % 2 == 0;
Predicate<Integer> esImpar = esPar.negate(); // NUEVO predicado

esPar.test(4);     // true  (el original no cambió)
esImpar.test(4);   // false (el negado)
```

### 3. Precedencia de and/or sin paréntesis
```java
// Cuidado con la precedencia al combinar and y or
// Java evalúa en orden de encadenamiento, NO hay precedencia algebraica
Predicate<Integer> p1 = n -> n > 0;
Predicate<Integer> p2 = n -> n < 100;
Predicate<Integer> p3 = n -> n % 2 == 0;

// Esto es (p1 AND p2) OR p3, NO p1 AND (p2 OR p3)
Predicate<Integer> compuesto = p1.and(p2).or(p3);

// Si necesitas otra agrupación, usa variables intermedias
Predicate<Integer> p2Op3 = p2.or(p3);
Predicate<Integer> resultado = p1.and(p2Op3);
```

## Buenas Prácticas

- Prefiere **`andThen`** sobre `compose` para legibilidad (lectura = ejecución)
- **Nombra** los predicados/funciones intermedias para claridad
- Usa **Predicate.not()** (Java 11+) para negar method references
- **Limita** la cadena de composición a un máximo razonable (5-7 pasos)
- **Testea** cada función individual antes de componer
- Documenta el **orden de ejecución** en pipelines complejos

## Checklist

- [ ] Sé la diferencia entre andThen y compose
- [ ] Puedo componer Predicates con and, or y negate
- [ ] Sé encadenar Consumers con andThen
- [ ] Puedo construir pipelines de transformación con Function
- [ ] Entiendo la composición de Comparators (thenComparing, reversed)
- [ ] Puedo implementar patrones (Decorator, Pipeline) con composición funcional

## FAQ

**P: ¿Se puede componer un Supplier con un Consumer?**
R: No directamente, pero puedes hacerlo manualmente: `Runnable r = () -> consumer.accept(supplier.get());`

**P: ¿La composición tiene overhead de rendimiento?**
R: Mínimo. Cada composición crea un objeto Function adicional, pero el JIT compiler generalmente lo optimiza.

**P: ¿Puedo usar composición con BiFunction?**
R: `BiFunction` tiene `andThen(Function)`, pero no `compose`. La composición completa requiere adaptación manual.

**P: ¿Cuántas funciones puedo encadenar?**
R: No hay límite técnico, pero la legibilidad se degrada con más de 5-7 pasos. Considera agrupar en funciones intermedias con nombres descriptivos.

## Errores en Entrevistas

1. **"andThen y compose hacen lo mismo"** - Falso. El orden de ejecución es opuesto.
2. **"Predicate.and tiene mayor precedencia que or"** - Falso. Se evalúan en orden de encadenamiento.
3. **"Consumer no soporta composición"** - Falso. Tiene andThen().
4. **"La composición funcional modifica las funciones originales"** - Falso. Crea nuevas funciones; las originales no cambian.

## Links Oficiales

- [Function.andThen Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/function/Function.html#andThen(java.util.function.Function))
- [Function.compose Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/function/Function.html#compose(java.util.function.Function))
- [Predicate Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/function/Predicate.html)

## Ejercicios

1. **Básico**: Compón tres funciones: una que convierta String a int, una que duplique el int, y una que convierta el int a String. Aplícala a "21" para obtener "42".
2. **Intermedio**: Crea un sistema de filtros composables para un catálogo de productos. El usuario puede activar/desactivar filtros por: precio (rango), categoría, disponibilidad, valoración mínima. Compón los filtros activos con `and()`.
3. **Avanzado**: Implementa un middleware pipeline para un servidor HTTP simplificado usando composición funcional. Cada middleware es un `Function<Handler, Handler>` que envuelve al handler con funcionalidad adicional (logging, auth, CORS, rate limiting). Compón los middlewares en orden usando `andThen` o `reduce`.

---

> **Anterior**: [03 - Method References](./03-method-references.md) | **Volver al índice**: [README](./README.md)
