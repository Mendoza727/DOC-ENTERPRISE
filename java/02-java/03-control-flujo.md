# Control de Flujo en Java

## Explicación Teórica

Las estructuras de control permiten alterar el flujo de ejecución del programa: tomar decisiones, repetir acciones y seleccionar entre opciones.

---

## Condicionales

### if / else if / else

```java
int nota = 85;

if (nota >= 90) {
    System.out.println("Sobresaliente");
} else if (nota >= 80) {
    System.out.println("Notable");
} else if (nota >= 70) {
    System.out.println("Bien");
} else if (nota >= 60) {
    System.out.println("Suficiente");
} else {
    System.out.println("Insuficiente");
}
```

### Switch Clásico

```java
int dia = 3;
String nombreDia;

switch (dia) {
    case 1:
        nombreDia = "Lunes";
        break; // ⚠️ sin break se ejecuta el siguiente case (fall-through)
    case 2:
        nombreDia = "Martes";
        break;
    case 3:
        nombreDia = "Miércoles";
        break;
    default:
        nombreDia = "Desconocido";
        break;
}
```

### Switch Enhanced (Java 14+) - Arrow Syntax

```java
// Switch como expresión (retorna valor) - NO necesita break
String nombreDia = switch (dia) {
    case 1 -> "Lunes";
    case 2 -> "Martes";
    case 3 -> "Miércoles";
    case 4 -> "Jueves";
    case 5 -> "Viernes";
    case 6, 7 -> "Fin de semana"; // múltiples valores
    default -> "Desconocido";
};

// Con bloques de código
String tipo = switch (dia) {
    case 1, 2, 3, 4, 5 -> {
        System.out.println("Procesando día laboral...");
        yield "Día laboral"; // yield retorna el valor en bloques
    }
    case 6, 7 -> "Fin de semana";
    default -> throw new IllegalArgumentException("Día inválido: " + dia);
};
```

### Pattern Matching en Switch (Java 21)

```java
// Pattern matching con tipos
Object obj = "Hola";
String resultado = switch (obj) {
    case Integer i -> "Entero: " + i;
    case String s when s.length() > 5 -> "Texto largo: " + s;
    case String s -> "Texto: " + s;
    case null -> "Nulo";
    default -> "Otro tipo";
};

// Pattern matching con sealed classes
sealed interface Forma permits Circulo, Rectangulo {}
record Circulo(double radio) implements Forma {}
record Rectangulo(double ancho, double alto) implements Forma {}

double area = switch (forma) {
    case Circulo c -> Math.PI * c.radio() * c.radio();
    case Rectangulo r -> r.ancho() * r.alto();
    // No necesita default porque es sealed y cubre todos los casos
};

// Record patterns (Java 21) - desestructuración
String info = switch (forma) {
    case Circulo(var radio) -> "Radio: " + radio;
    case Rectangulo(var ancho, var alto) -> "Dimensiones: %sx%s".formatted(ancho, alto);
};

// Guards con when
String clasificar(Forma forma) {
    return switch (forma) {
        case Circulo(var radio) when radio > 10 -> "Círculo grande";
        case Circulo c -> "Círculo pequeño";
        case Rectangulo(var a, var b) when a == b -> "Cuadrado";
        case Rectangulo r -> "Rectángulo";
    };
}
```

---

## Bucles

### for clásico

```java
for (int i = 0; i < 10; i++) {
    System.out.println(i);
}

// Múltiples variables
for (int i = 0, j = 10; i < j; i++, j--) {
    System.out.println(i + " - " + j);
}
```

### for-each (Enhanced for)

```java
List<String> nombres = List.of("Ana", "Carlos", "Beatriz");

for (String nombre : nombres) {
    System.out.println(nombre);
}

// Con arrays
int[] numeros = {1, 2, 3, 4, 5};
for (int numero : numeros) {
    System.out.println(numero);
}
```

### while

```java
int contador = 0;
while (contador < 5) {
    System.out.println(contador);
    contador++;
}
```

### do-while

```java
// Se ejecuta al menos una vez
int intentos = 0;
do {
    System.out.println("Intento " + intentos);
    intentos++;
} while (intentos < 3);
```

### break, continue y labels

```java
// break - sale del bucle
for (int i = 0; i < 100; i++) {
    if (i == 5) break; // sale cuando i es 5
    System.out.println(i); // 0, 1, 2, 3, 4
}

// continue - salta a la siguiente iteración
for (int i = 0; i < 10; i++) {
    if (i % 2 == 0) continue; // salta los pares
    System.out.println(i); // 1, 3, 5, 7, 9
}

// Labels - para bucles anidados
busqueda:
for (int i = 0; i < 5; i++) {
    for (int j = 0; j < 5; j++) {
        if (i * j > 6) {
            break busqueda; // sale de AMBOS bucles
        }
    }
}
```

---

## Comparación de Switch Clásico vs Enhanced

| Aspecto | Switch Clásico | Switch Enhanced (Java 14+) |
|---------|---------------|---------------------------|
| Sintaxis | `case X:` con `break` | `case X ->` |
| Fall-through | Sí (sin break) | No |
| Expresión | No (es statement) | Sí (retorna valor) |
| Retorno | N/A | `yield` en bloques |
| Pattern matching | No | Sí (Java 21) |
| null | No soportado | `case null ->` |
| Guards | No | `when` condition |

---

## Ejemplo Empresarial

```java
// Procesador de pedidos usando pattern matching (Java 21)
public sealed interface EstadoPedido permits Pendiente, Pagado, Enviado, Entregado, Cancelado {}
record Pendiente(LocalDateTime creado) implements EstadoPedido {}
record Pagado(LocalDateTime fechaPago, String transaccionId) implements EstadoPedido {}
record Enviado(String tracking, String transportista) implements EstadoPedido {}
record Entregado(LocalDateTime fechaEntrega) implements EstadoPedido {}
record Cancelado(String motivo, LocalDateTime fechaCancelacion) implements EstadoPedido {}

public class PedidoService {

    public String procesarEstado(EstadoPedido estado) {
        return switch (estado) {
            case Pendiente(var creado) when creado.isBefore(LocalDateTime.now().minusDays(7)) ->
                "Pedido pendiente hace más de 7 días - requiere atención";
            case Pendiente p -> "Pedido pendiente desde " + p.creado();
            case Pagado(var fecha, var txId) -> "Pagado el %s (Tx: %s)".formatted(fecha, txId);
            case Enviado(var tracking, var transport) -> "En camino via %s - %s".formatted(transport, tracking);
            case Entregado(var fecha) -> "Entregado el " + fecha;
            case Cancelado(var motivo, _) -> "Cancelado: " + motivo;
        };
    }
}
```

---

## Errores Comunes

1. **Olvidar `break` en switch clásico** → Causa fall-through no deseado
2. **Modificar colección en for-each** → `ConcurrentModificationException`
3. **Loop infinito** → Olvidar incrementar el contador o condición siempre true
4. **Off-by-one** → `i <= n` vs `i < n`
5. **No usar switch expression** → El switch clásico es más propenso a errores

---

## Buenas Prácticas

- ✅ Usar switch expression (arrow syntax) en vez de switch clásico
- ✅ Usar for-each cuando no necesitas el índice
- ✅ Preferir Streams sobre loops imperativos para transformaciones
- ✅ Usar pattern matching en switch con sealed classes
- ✅ Usar `yield` solo cuando el bloque del case es complejo
- ❌ No usar labels a menos que sea absolutamente necesario
- ❌ No anidar más de 2-3 niveles de condicionales (extraer a métodos)

---

## Checklist Final

- [ ] Conozco if/else, switch clásico y switch enhanced
- [ ] Entiendo pattern matching en switch (Java 21)
- [ ] Conozco for, for-each, while, do-while
- [ ] Sé usar break, continue y labels
- [ ] Uso switch expression en vez de switch clásico

---

## Links Oficiales

- [Pattern Matching for switch - JEP 441](https://openjdk.org/jeps/441)
- [Record Patterns - JEP 440](https://openjdk.org/jeps/440)
- [Switch Expressions - JEP 361](https://openjdk.org/jeps/361)

---

## Errores Típicos en Entrevistas

1. **No conocer switch expression** → Feature clave de Java 14+
2. **No saber qué es fall-through** → Sin break, el switch ejecuta todos los cases siguientes
3. **No conocer pattern matching en switch** → Feature de Java 21
4. **No saber la diferencia entre while y do-while** → do-while ejecuta al menos una vez

---

[← Anterior: Operadores](./02-operadores.md) | [Siguiente: Funciones y Métodos →](./04-funciones-metodos.md)
