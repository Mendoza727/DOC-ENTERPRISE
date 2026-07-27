# Variables y Tipos de Datos en Java

## Explicación Teórica

Java es un lenguaje **fuertemente tipado**: toda variable debe declarar su tipo. Los tipos se dividen en **primitivos** (almacenan valores directamente) y **de referencia** (almacenan direcciones de memoria a objetos).

```mermaid
graph TD
    A[Tipos de Datos en Java] --> B[Primitivos]
    A --> C[Referencia]
    B --> B1[Enteros: byte, short, int, long]
    B --> B2[Decimales: float, double]
    B --> B3[Carácter: char]
    B --> B4[Lógico: boolean]
    C --> C1[Clases: String, Integer, etc.]
    C --> C2[Arrays]
    C --> C3[Interfaces]
    C --> C4[Enums, Records]
```

---

## Tipos Primitivos

| Tipo | Tamaño | Rango | Default | Wrapper |
|------|--------|-------|---------|---------|
| `byte` | 8 bits | -128 a 127 | 0 | `Byte` |
| `short` | 16 bits | -32,768 a 32,767 | 0 | `Short` |
| `int` | 32 bits | -2,147,483,648 a 2,147,483,647 | 0 | `Integer` |
| `long` | 64 bits | -9.2×10¹⁸ a 9.2×10¹⁸ | 0L | `Long` |
| `float` | 32 bits | ±3.4×10³⁸ (7 dígitos) | 0.0f | `Float` |
| `double` | 64 bits | ±1.7×10³⁰⁸ (15 dígitos) | 0.0d | `Double` |
| `char` | 16 bits | 0 a 65,535 (Unicode) | '\u0000' | `Character` |
| `boolean` | JVM-dep | true/false | false | `Boolean` |

### Declaración de Variables

```java
// Declaración explícita
int edad = 30;
double salario = 75_000.50; // separadores numéricos (Java 7+)
long poblacion = 7_900_000_000L; // sufijo L para long
float pi = 3.14f; // sufijo f para float
char inicial = 'J';
boolean activo = true;
byte nivelBateria = 100;

// var - inferencia de tipos (Java 10+)
var nombre = "Juan"; // String inferido
var lista = List.of(1, 2, 3); // List<Integer> inferido
var precio = 29.99; // double inferido

// Constantes
final double IVA = 0.21;
final String MONEDA = "USD";
static final int MAX_INTENTOS = 3; // constante de clase
```

### Cuándo Usar `var`

```java
// ✅ Usar var cuando el tipo es obvio
var clientes = new ArrayList<Cliente>();
var resultado = servicio.buscarPorId(1L);
var stream = lista.stream().filter(x -> x > 0);

// ❌ NO usar var cuando el tipo no es claro
var datos = obtenerDatos(); // ¿Qué tipo retorna?
var x = 0; // ¿int? ¿debería ser long?

// ❌ var NO se puede usar con:
// var sinValor; // Error: requiere inicialización
// var nulo = null; // Error: no puede inferir tipo de null
// var como parámetro de método: void metodo(var x) // Error
// var como campo de clase: var campo = 5; // Error (solo variables locales)
```

---

## Wrapper Classes y Autoboxing

```java
// Autoboxing: primitivo → wrapper (automático)
Integer edadWrapper = 30; // int → Integer
Double salarioWrapper = 75_000.50; // double → Double

// Unboxing: wrapper → primitivo (automático)
int edadPrimitivo = edadWrapper; // Integer → int

// ⚠️ Cuidado con null en unboxing
Integer valor = null;
// int resultado = valor; // NullPointerException!

// Comparación de wrappers
Integer a = 127;
Integer b = 127;
System.out.println(a == b);      // true (Integer cache: -128 a 127)
System.out.println(a.equals(b)); // true

Integer c = 128;
Integer d = 128;
System.out.println(c == d);      // false! (fuera del cache)
System.out.println(c.equals(d)); // true

// ✅ SIEMPRE usar equals() para comparar wrappers
```

### Integer Cache

```mermaid
graph LR
    A["Integer.valueOf(127)"] --> B["Cache: devuelve mismo objeto"]
    C["Integer.valueOf(128)"] --> D["Nuevo objeto cada vez"]
    E["a == b (127)"] --> F["true ✅"]
    G["c == d (128)"] --> H["false ❌"]
```

---

## Casting (Conversión de Tipos)

```java
// Widening (implícito) - sin pérdida de datos
byte b = 42;
int i = b;       // byte → int
long l = i;      // int → long
double d = l;    // long → double

// Narrowing (explícito) - posible pérdida de datos
double precio = 99.99;
int precioEntero = (int) precio; // 99 (trunca decimales)
byte pequeño = (byte) 300;      // 44 (overflow!)

// Conversión String ↔ número
String texto = "42";
int numero = Integer.parseInt(texto);
double decimal = Double.parseDouble("3.14");
String deVuelta = String.valueOf(numero);
String tambien = Integer.toString(numero);
String concatenando = "" + numero; // funciona pero no recomendado
```

---

## String

```java
// String es inmutable - cada modificación crea un nuevo objeto
String nombre = "Java";
String version = "21";

// Concatenación
String completo = nombre + " " + version; // "Java 21"

// Text Blocks (Java 15+)
String json = """
        {
            "lenguaje": "Java",
            "version": 21,
            "tipo": "LTS"
        }
        """;

// Métodos comunes
String texto = "  Hola Mundo  ";
texto.trim();              // "Hola Mundo"
texto.strip();             // "Hola Mundo" (mejor que trim, maneja Unicode)
texto.length();            // 14
texto.charAt(2);           // 'H'
texto.substring(2, 6);    // "Hola"
texto.contains("Mundo");  // true
texto.startsWith("  H");  // true
texto.toUpperCase();       // "  HOLA MUNDO  "
texto.replace("Mundo", "Java"); // "  Hola Java  "
texto.split(" ");          // array de strings
texto.isBlank();           // false
texto.isEmpty();           // false
"".isEmpty();              // true
"   ".isBlank();           // true (Java 11+)

// String formatting
String formatted = "Hola, %s. Tienes %d años.".formatted("Ana", 25);
String formatted2 = String.format("Precio: $%.2f", 29.99);
```

---

## Ejemplo Empresarial

```java
// DTO usando Record con validación de tipos
public record CrearUsuarioRequest(
    @NotBlank String nombre,
    @Email String email,
    @Min(18) int edad,
    @NotNull TipoDocumento tipoDocumento,
    @NotBlank String numeroDocumento
) {
    // Constructor compacto con validación adicional
    public CrearUsuarioRequest {
        nombre = nombre.strip();
        email = email.toLowerCase().strip();
    }
}

// Enum para tipo de documento
public enum TipoDocumento {
    DNI, PASAPORTE, CEDULA;
}

// Servicio usando los tipos correctamente
@Service
public class UsuarioService {

    public UsuarioDTO crear(CrearUsuarioRequest request) {
        // var hace el código más legible cuando el tipo es obvio
        var usuario = new Usuario();
        usuario.setNombre(request.nombre());
        usuario.setEmail(request.email());
        usuario.setEdad(request.edad());

        var guardado = usuarioRepository.save(usuario);
        return mapper.toDTO(guardado);
    }
}
```

---

## Errores Comunes

1. **Comparar Strings con `==`** → Usar `equals()` siempre
2. **NullPointerException con unboxing** → `Integer valor = null; int x = valor;` lanza NPE
3. **Integer cache** → `==` solo funciona con wrappers entre -128 y 127
4. **Overflow silencioso** → `(byte) 300` da 44 sin error
5. **Pérdida de precisión** → `float` tiene solo 7 dígitos significativos
6. **Usar `float` para dinero** → Usar `BigDecimal` para cálculos financieros
7. **String mutabilidad** → String es inmutable, usar `StringBuilder` para concatenación en loops

---

## Buenas Prácticas

- ✅ Usar `BigDecimal` para dinero: `new BigDecimal("19.99")`
- ✅ Usar `var` cuando el tipo es obvio por el contexto
- ✅ Usar `equals()` para comparar objetos
- ✅ Usar `strip()` en vez de `trim()` (maneja Unicode)
- ✅ Usar text blocks para strings multilínea
- ✅ Usar separadores numéricos: `1_000_000`
- ❌ No usar `float` para dinero
- ❌ No usar `==` para comparar Strings o wrappers
- ❌ No usar `var` si reduce la legibilidad

---

## Checklist Final

- [ ] Conozco todos los tipos primitivos y sus rangos
- [ ] Entiendo autoboxing/unboxing y sus peligros (null → NPE)
- [ ] Sé la diferencia entre `==` y `equals()`
- [ ] Conozco el Integer cache (-128 a 127)
- [ ] Sé cuándo usar `var` y cuándo no
- [ ] Uso `BigDecimal` para dinero
- [ ] Conozco los métodos de String más importantes

---

## Links Oficiales

- [Primitive Data Types](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html)
- [String API (Java 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html)
- [Local Variable Type Inference (var)](https://openjdk.org/jeps/286)

---

## Preguntas Frecuentes

### ¿Por qué String es inmutable?
Seguridad (se usa en class loading, networking), thread safety, String pool para eficiencia de memoria, y permite cachear el hashCode.

### ¿Cuándo usar `float` vs `double`?
`double` siempre, salvo que tengas restricciones de memoria extremas. `float` tiene solo 7 dígitos de precisión.

---

## Errores Típicos en Entrevistas

1. **No saber que String es inmutable** → Pregunta clásica
2. **No conocer el String pool** → Las literales se internan automáticamente
3. **No saber el rango del Integer cache** → -128 a 127
4. **Confundir `==` con `equals()`** → `==` compara referencias, `equals()` contenido
5. **No saber que `var` solo es para variables locales** → No se puede usar en campos, parámetros o retornos

---

[← Volver al índice](./README.md) | [Siguiente: Operadores →](./02-operadores.md)
