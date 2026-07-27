# Operadores en Java

## Explicación Teórica

Los operadores son símbolos que realizan operaciones sobre operandos. Java soporta operadores aritméticos, relacionales, lógicos, de asignación, bit a bit, ternario e instanceof.

---

## Tabla de Operadores

### Aritméticos

| Operador | Descripción | Ejemplo | Resultado |
|----------|------------|---------|-----------|
| `+` | Suma | `5 + 3` | `8` |
| `-` | Resta | `5 - 3` | `2` |
| `*` | Multiplicación | `5 * 3` | `15` |
| `/` | División | `7 / 2` | `3` (entera) |
| `%` | Módulo (resto) | `7 % 2` | `1` |
| `++` | Incremento | `i++` / `++i` | pre/post incremento |
| `--` | Decremento | `i--` / `--i` | pre/post decremento |

```java
// ⚠️ División entera vs decimal
int resultado = 7 / 2;        // 3 (trunca)
double resultado2 = 7.0 / 2;  // 3.5
double resultado3 = (double) 7 / 2; // 3.5

// Pre vs Post incremento
int a = 5;
int b = a++;  // b = 5, a = 6 (post: usa y luego incrementa)
int c = ++a;  // c = 7, a = 7 (pre: incrementa y luego usa)
```

### Relacionales (Comparación)

| Operador | Descripción | Ejemplo |
|----------|------------|---------|
| `==` | Igual a | `a == b` |
| `!=` | Diferente de | `a != b` |
| `>` | Mayor que | `a > b` |
| `<` | Menor que | `a < b` |
| `>=` | Mayor o igual | `a >= b` |
| `<=` | Menor o igual | `a <= b` |

```java
// ⚠️ == con objetos compara REFERENCIAS, no contenido
String s1 = new String("hola");
String s2 = new String("hola");
System.out.println(s1 == s2);      // false (diferentes objetos)
System.out.println(s1.equals(s2)); // true (mismo contenido)

// Con String literals (String pool)
String s3 = "hola";
String s4 = "hola";
System.out.println(s3 == s4); // true (misma referencia del pool)
```

### Lógicos

| Operador | Descripción | Evaluación |
|----------|------------|------------|
| `&&` | AND lógico | Short-circuit: si el primero es false, no evalúa el segundo |
| `\|\|` | OR lógico | Short-circuit: si el primero es true, no evalúa el segundo |
| `!` | NOT lógico | Invierte el valor |
| `&` | AND (sin short-circuit) | Siempre evalúa ambos |
| `\|` | OR (sin short-circuit) | Siempre evalúa ambos |

```java
// Short-circuit evaluation
String texto = null;
if (texto != null && texto.length() > 0) { // seguro: no evalúa length() si es null
    System.out.println(texto);
}

// Sin short-circuit (peligroso con null)
// if (texto != null & texto.length() > 0) // NullPointerException si texto es null
```

### Operador Ternario

```java
// condición ? valorSiTrue : valorSiFalse
int edad = 20;
String categoria = edad >= 18 ? "adulto" : "menor";

// Se puede anidar (pero evitar por legibilidad)
String nivel = edad < 13 ? "niño" : edad < 18 ? "adolescente" : "adulto";
```

### instanceof y Pattern Matching (Java 16+)

```java
// Antes de Java 16
if (obj instanceof String) {
    String s = (String) obj; // cast manual
    System.out.println(s.length());
}

// Java 16+ Pattern Matching
if (obj instanceof String s) { // variable de pattern
    System.out.println(s.length()); // s ya está casteado
}

// Con negación
if (!(obj instanceof String s)) {
    return; // s NO está disponible aquí
}
// s SÍ está disponible aquí

// Java 21 - Pattern Matching en switch
Object valor = 42;
String resultado = switch (valor) {
    case Integer i when i > 0 -> "Positivo: " + i;
    case Integer i -> "No positivo: " + i;
    case String s -> "Texto: " + s;
    case null -> "Nulo";
    default -> "Otro: " + valor;
};
```

### Operadores de Asignación Compuesta

| Operador | Equivalente |
|----------|------------|
| `+=` | `a = a + b` |
| `-=` | `a = a - b` |
| `*=` | `a = a * b` |
| `/=` | `a = a / b` |
| `%=` | `a = a % b` |
| `&=` | `a = a & b` |
| `\|=` | `a = a \| b` |
| `^=` | `a = a ^ b` |
| `<<=` | `a = a << b` |
| `>>=` | `a = a >> b` |

### Operadores Bit a Bit

```java
int a = 5;  // 0101 en binario
int b = 3;  // 0011 en binario

a & b;   // 0001 = 1  (AND)
a | b;   // 0111 = 7  (OR)
a ^ b;   // 0110 = 6  (XOR)
~a;      // 1010 = -6 (NOT / complemento)
a << 1;  // 1010 = 10 (shift left, multiplica por 2)
a >> 1;  // 0010 = 2  (shift right, divide por 2)
a >>> 1; // 0010 = 2  (unsigned shift right)
```

---

## Precedencia de Operadores (Mayor a Menor)

| Prioridad | Operadores |
|-----------|-----------|
| 1 | `()` `[]` `.` |
| 2 | `++` `--` `!` `~` (unarios) |
| 3 | `*` `/` `%` |
| 4 | `+` `-` |
| 5 | `<<` `>>` `>>>` |
| 6 | `<` `<=` `>` `>=` `instanceof` |
| 7 | `==` `!=` |
| 8 | `&` |
| 9 | `^` |
| 10 | `\|` |
| 11 | `&&` |
| 12 | `\|\|` |
| 13 | `? :` (ternario) |
| 14 | `=` `+=` `-=` etc. |

> **Buena práctica**: Usar paréntesis para hacer explícita la precedencia en vez de memorizarla.

---

## Errores Comunes

1. **Usar `==` para comparar objetos** → Usar `equals()`
2. **División entera inesperada** → `7/2` es `3`, no `3.5`
3. **No entender short-circuit** → `&&` y `||` no evalúan el segundo operando si no es necesario
4. **Confundir `&` con `&&`** → `&` siempre evalúa ambos lados
5. **Confundir pre/post incremento** → `i++` devuelve el valor antes de incrementar

---

## Buenas Prácticas

- ✅ Usar `equals()` para comparar objetos
- ✅ Usar paréntesis para clarificar precedencia
- ✅ Usar `&&` y `||` (short-circuit) en vez de `&` y `|` para lógica
- ✅ Usar pattern matching instanceof (Java 16+) para evitar casts manuales
- ❌ No anidar operadores ternarios en exceso
- ❌ No depender del orden de evaluación de side effects

---

## Checklist Final

- [ ] Conozco todos los tipos de operadores
- [ ] Entiendo la diferencia entre `==` y `equals()`
- [ ] Entiendo short-circuit evaluation
- [ ] Sé la diferencia entre pre y post incremento
- [ ] Conozco pattern matching con instanceof (Java 16+)

---

## Links Oficiales

- [Operators](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/operators.html)
- [Pattern Matching for instanceof - JEP 394](https://openjdk.org/jeps/394)

---

## Errores Típicos en Entrevistas

1. **No saber qué devuelve `i++` vs `++i`** → Post devuelve el valor original
2. **No saber qué es short-circuit** → Optimización que evita evaluar el segundo operando
3. **No conocer pattern matching instanceof** → Feature clave de Java 16+
4. **Confundir `==` con `equals()`** → Pregunta clásica con String

---

[← Anterior: Variables](./01-variables-tipos.md) | [Siguiente: Control de Flujo →](./03-control-flujo.md)
