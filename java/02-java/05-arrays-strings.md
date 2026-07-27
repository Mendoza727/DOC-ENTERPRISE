# Arrays y Strings en Java

## Arrays

### Declaración y Creación

```java
// Declaración
int[] numeros = new int[5]; // array de 5 enteros (inicializados a 0)
String[] nombres = {"Ana", "Carlos", "Beatriz"}; // inicialización directa
var precios = new double[]{19.99, 29.99, 39.99}; // con var

// Array multidimensional
int[][] matriz = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};

// Acceso
numeros[0] = 10;
int valor = numeros[0];
int filas = matriz.length;        // 3
int columnas = matriz[0].length;  // 3
```

### Operaciones Comunes

```java
import java.util.Arrays;

int[] nums = {5, 3, 8, 1, 9, 2};

// Ordenar
Arrays.sort(nums); // [1, 2, 3, 5, 8, 9] - modifica el original

// Buscar (array debe estar ordenado)
int indice = Arrays.binarySearch(nums, 5); // 3

// Copiar
int[] copia = Arrays.copyOf(nums, nums.length);
int[] parcial = Arrays.copyOfRange(nums, 1, 4); // [2, 3, 5]

// Llenar
int[] zeros = new int[10];
Arrays.fill(zeros, -1); // todos son -1

// Comparar
boolean iguales = Arrays.equals(nums, copia); // true

// Convertir a String
String texto = Arrays.toString(nums); // "[1, 2, 3, 5, 8, 9]"

// Convertir a List
List<Integer> lista = Arrays.asList(1, 2, 3); // ⚠️ tamaño fijo
List<Integer> mutable = new ArrayList<>(Arrays.asList(1, 2, 3));

// Stream desde array
int suma = Arrays.stream(nums).sum();
```

---

## String

### Inmutabilidad

```java
// String es INMUTABLE - cada operación crea un nuevo objeto
String original = "Hola";
String modificado = original.concat(" Mundo"); // nuevo objeto
System.out.println(original);    // "Hola" (no cambió)
System.out.println(modificado);  // "Hola Mundo"
```

### String Pool

```mermaid
graph TD
    subgraph "String Pool (Heap)"
        S1["'Hola'"]
        S2["'Mundo'"]
    end
    subgraph "Stack"
        A["a"] -->|referencia| S1
        B["b"] -->|referencia| S1
        C["c"] -->|nueva instancia| S3["'Hola' (fuera del pool)"]
    end
```

```java
String a = "Hola";       // usa el String pool
String b = "Hola";       // reutiliza del pool
String c = new String("Hola"); // crea nuevo objeto (fuera del pool)

a == b;      // true (misma referencia del pool)
a == c;      // false (diferente objeto)
a.equals(c); // true (mismo contenido)

// Internar un String (forzar al pool)
String d = c.intern();
a == d; // true
```

### Métodos de String Importantes

```java
String s = "  Hola Mundo Java  ";

// Longitud y acceso
s.length();              // 20
s.charAt(6);             // 'M'
s.indexOf("Mundo");      // 6
s.lastIndexOf('a');       // 18
s.contains("Mundo");     // true

// Extracción
s.substring(6, 11);      // "Mundo"
s.strip();               // "Hola Mundo Java" (Java 11, maneja Unicode)
s.trim();                // "Hola Mundo Java" (solo ASCII whitespace)
s.stripLeading();        // "Hola Mundo Java  "
s.stripTrailing();       // "  Hola Mundo Java"

// Transformación
s.toUpperCase();         // "  HOLA MUNDO JAVA  "
s.toLowerCase();         // "  hola mundo java  "
s.replace("Mundo", "World"); // "  Hola World Java  "
s.replaceAll("\\s+", "-");   // "-Hola-Mundo-Java-" (regex)

// Verificación
s.startsWith("  H");    // true
s.endsWith("  ");        // true
s.isEmpty();             // false
"".isEmpty();            // true
"   ".isBlank();         // true (Java 11)

// División
"a,b,c".split(",");     // ["a", "b", "c"]
String.join("-", "a", "b", "c"); // "a-b-c"

// Repetición (Java 11)
"ab".repeat(3);          // "ababab"

// Formatted (Java 15)
"Hola, %s. Tienes %d años.".formatted("Ana", 25);

// chars() stream
"hello".chars()
    .mapToObj(c -> (char) c)
    .forEach(System.out::println);
```

### Text Blocks (Java 15+)

```java
// Antes
String html = "<html>\n" +
              "    <body>\n" +
              "        <p>Hola</p>\n" +
              "    </body>\n" +
              "</html>";

// Con Text Blocks
String html = """
        <html>
            <body>
                <p>Hola</p>
            </body>
        </html>
        """;

// SQL
String sql = """
        SELECT u.nombre, u.email
        FROM usuarios u
        WHERE u.activo = true
        AND u.edad >= %d
        ORDER BY u.nombre
        """.formatted(18);

// JSON
String json = """
        {
            "nombre": "%s",
            "edad": %d
        }
        """.formatted("Juan", 30);
```

---

## StringBuilder vs StringBuffer

| Aspecto | String | StringBuilder | StringBuffer |
|---------|--------|--------------|-------------|
| Mutabilidad | Inmutable | Mutable | Mutable |
| Thread-safe | Sí (inmutable) | ❌ No | ✅ Sí (synchronized) |
| Performance | Lento en concatenación | Rápido | Más lento que StringBuilder |
| Uso | General | Concatenación en loops | Concatenación multithreaded |

```java
// ❌ Malo: crea muchos objetos String temporales
String resultado = "";
for (int i = 0; i < 10000; i++) {
    resultado += i + ","; // O(n²) - cada += crea un nuevo String
}

// ✅ Bueno: usa StringBuilder
var sb = new StringBuilder();
for (int i = 0; i < 10000; i++) {
    sb.append(i).append(",");
}
String resultado = sb.toString();

// StringBuilder API
var builder = new StringBuilder("Hola");
builder.append(" Mundo");       // "Hola Mundo"
builder.insert(5, " Buen");     // "Hola Buen Mundo"
builder.delete(5, 10);          // "Hola Mundo"
builder.reverse();              // "odnuM aloH"
builder.replace(0, 5, "Hello"); // "Hello aloH"
String resultado = builder.toString();
```

---

## Ejemplo Empresarial

```java
public class EmailTemplateBuilder {

    public static String construirEmail(String destinatario, List<Producto> productos) {
        var sb = new StringBuilder();
        sb.append("""
            <html>
            <body>
                <h1>Confirmación de Pedido</h1>
                <p>Estimado/a %s,</p>
                <p>Su pedido ha sido confirmado:</p>
                <table>
                    <tr><th>Producto</th><th>Precio</th></tr>
            """.formatted(destinatario));

        BigDecimal total = BigDecimal.ZERO;
        for (var producto : productos) {
            sb.append("        <tr><td>%s</td><td>$%s</td></tr>\n"
                .formatted(producto.nombre(), producto.precio()));
            total = total.add(producto.precio());
        }

        sb.append("""
                </table>
                <p><strong>Total: $%s</strong></p>
            </body>
            </html>
            """.formatted(total));

        return sb.toString();
    }
}
```

---

## Errores Comunes

1. **Concatenar Strings en un loop** → Usar StringBuilder
2. **Comparar Strings con `==`** → Usar `equals()`
3. **ArrayIndexOutOfBoundsException** → Acceder a índice fuera del rango
4. **No saber que arrays son de tamaño fijo** → Usar `ArrayList` para tamaño dinámico
5. **Usar `trim()` en vez de `strip()`** → `strip()` maneja caracteres Unicode de espacio

---

## Buenas Prácticas

- ✅ Usar `StringBuilder` para concatenación en loops
- ✅ Usar `strip()` en vez de `trim()` (Java 11+)
- ✅ Usar text blocks para strings multilínea (Java 15+)
- ✅ Usar `equals()` para comparar Strings
- ✅ Usar `List.of()` en vez de arrays cuando sea posible
- ✅ Usar `"".formatted()` en vez de `String.format()`
- ❌ No usar `StringBuffer` a menos que necesites thread safety
- ❌ No ignorar la inmutabilidad de String

---

## Checklist Final

- [ ] Sé crear y manipular arrays
- [ ] Entiendo la inmutabilidad de String y el String pool
- [ ] Conozco los métodos más importantes de String
- [ ] Sé cuándo usar StringBuilder vs String
- [ ] Uso text blocks para strings multilínea
- [ ] Conozco `Arrays` utility class

---

## Links Oficiales

- [String API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html)
- [StringBuilder API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/StringBuilder.html)
- [Arrays API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Arrays.html)
- [Text Blocks - JEP 378](https://openjdk.org/jeps/378)

---

## Errores Típicos en Entrevistas

1. **No saber por qué String es inmutable** → Seguridad, thread safety, String pool, hashCode caching
2. **No conocer el String pool** → Literales se internan automáticamente
3. **No saber la complejidad de concatenación en loop** → O(n²) sin StringBuilder
4. **Confundir StringBuilder con StringBuffer** → StringBuilder no es thread-safe pero es más rápido

---

[← Anterior: Funciones](./04-funciones-metodos.md) | [Volver al índice →](./README.md)
