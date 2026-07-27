# 04 - Polimorfismo en Java

## Tabla de contenidos

- [Introduccion](#introduccion)
- [Tipos de polimorfismo](#tipos-de-polimorfismo)
- [Polimorfismo estatico - Sobrecarga](#polimorfismo-estatico---sobrecarga)
- [Polimorfismo dinamico - Sobreescritura](#polimorfismo-dinamico---sobreescritura)
- [Binding estatico vs dinamico](#binding-estatico-vs-dinamico)
- [Casting de objetos](#casting-de-objetos)
- [El operador instanceof](#el-operador-instanceof)
- [Pattern matching con instanceof (Java 16+)](#pattern-matching-con-instanceof-java-16)
- [Polimorfismo con interfaces](#polimorfismo-con-interfaces)
- [Ejemplos empresariales con Spring Boot](#ejemplos-empresariales-con-spring-boot)
- [Comparaciones y tablas](#comparaciones-y-tablas)
- [Errores comunes](#errores-comunes)
- [Buenas practicas](#buenas-practicas)
- [Preguntas frecuentes en entrevistas](#preguntas-frecuentes-en-entrevistas)
- [Ejercicios propuestos](#ejercicios-propuestos)
- [Checklist final](#checklist-final)
- [Enlaces oficiales](#enlaces-oficiales)

---

## Introduccion

Polimorfismo significa "muchas formas". En Java, es la capacidad de un objeto de tomar diferentes formas y de un mismo mensaje (llamada a metodo) de producir diferentes comportamientos dependiendo del tipo real del objeto. Es uno de los pilares mas poderosos de la POO porque permite escribir codigo generico y extensible.

```mermaid
flowchart TD
    A[Polimorfismo]
    A --> B[Estatico / Compile-time]
    A --> C[Dinamico / Runtime]
    B --> D[Sobrecarga de metodos]
    B --> E[Sobrecarga de constructores]
    C --> F[Sobreescritura de metodos]
    C --> G[Implementacion de interfaces]
```

---

## Tipos de polimorfismo

| Tipo | Tambien llamado | Cuando se resuelve | Mecanismo |
|------|----------------|:-----------------:|-----------|
| **Estatico** | Compile-time, early binding | Compilacion | Sobrecarga (overloading) |
| **Dinamico** | Runtime, late binding | Ejecucion | Sobreescritura (overriding) |

---

## Polimorfismo estatico - Sobrecarga

La **sobrecarga** (overloading) consiste en definir multiples metodos con el **mismo nombre** pero **diferente lista de parametros** (numero, tipo u orden de parametros).

### Reglas de la sobrecarga

1. El nombre del metodo debe ser **identico**.
2. La lista de parametros debe ser **diferente** (en tipo, cantidad u orden).
3. El tipo de retorno **no** determina la sobrecarga (puedes cambiarlo, pero no es suficiente para sobrecargar).
4. Las excepciones lanzadas no determinan la sobrecarga.
5. Puede variar el modificador de acceso.

```java
public class Calculadora {

    // Sobrecarga por diferente NUMERO de parametros
    public int sumar(int a, int b) {
        return a + b;
    }

    public int sumar(int a, int b, int c) {
        return a + b + c;
    }

    // Sobrecarga por diferente TIPO de parametros
    public double sumar(double a, double b) {
        return a + b;
    }

    public String sumar(String a, String b) {
        return a + b; // Concatenacion
    }

    // Sobrecarga por diferente ORDEN de parametros
    public String formatear(String texto, int numero) {
        return texto + ": " + numero;
    }

    public String formatear(int numero, String texto) {
        return numero + " - " + texto;
    }
}
```

```java
// Uso: el compilador elige el metodo correcto segun los argumentos
Calculadora calc = new Calculadora();
calc.sumar(2, 3);           // int sumar(int, int) -> 5
calc.sumar(2, 3, 4);        // int sumar(int, int, int) -> 9
calc.sumar(2.5, 3.5);       // double sumar(double, double) -> 6.0
calc.sumar("Hola", " Mundo"); // String sumar(String, String) -> "Hola Mundo"
```

### Promocion de tipos en sobrecarga

Cuando no hay una coincidencia exacta, Java intenta **promover** el tipo del argumento:

```java
public class Promocion {
    public void procesar(int valor) {
        System.out.println("int: " + valor);
    }

    public void procesar(long valor) {
        System.out.println("long: " + valor);
    }

    public void procesar(double valor) {
        System.out.println("double: " + valor);
    }
}

// Cadena de promocion: byte -> short -> int -> long -> float -> double
Promocion p = new Promocion();
p.procesar(5);       // int: 5 (coincidencia exacta)
p.procesar(5L);      // long: 5 (coincidencia exacta)
p.procesar((short) 5); // int: 5 (short promovido a int)
p.procesar(5.0f);    // double: 5.0 (float promovido a double)
```

### Sobrecarga con varargs

```java
public class Logger {
    // Metodo con numero variable de argumentos
    public void log(String mensaje) {
        System.out.println("[LOG] " + mensaje);
    }

    public void log(String formato, Object... args) {
        System.out.println("[LOG] " + String.format(formato, args));
    }
}

Logger logger = new Logger();
logger.log("Mensaje simple");
logger.log("Usuario %s creo %d registros", "Juan", 5);
```

**Importante**: varargs tiene la prioridad mas baja en la resolucion de sobrecarga. Si hay un metodo mas especifico, se elige ese.

---

## Polimorfismo dinamico - Sobreescritura

El polimorfismo dinamico ocurre cuando una **referencia de tipo padre** apunta a un **objeto de tipo hijo**, y se invoca un metodo sobreescrito. El metodo que se ejecuta depende del **tipo real del objeto**, no del tipo de la referencia.

```java
public class Figura {
    public double calcularArea() {
        return 0.0;
    }

    public String getTipo() {
        return "Figura generica";
    }
}

public class Circulo extends Figura {
    private double radio;

    public Circulo(double radio) {
        this.radio = radio;
    }

    @Override
    public double calcularArea() {
        return Math.PI * radio * radio;
    }

    @Override
    public String getTipo() {
        return "Circulo";
    }
}

public class Rectangulo extends Figura {
    private double ancho, alto;

    public Rectangulo(double ancho, double alto) {
        this.ancho = ancho;
        this.alto = alto;
    }

    @Override
    public double calcularArea() {
        return ancho * alto;
    }

    @Override
    public String getTipo() {
        return "Rectangulo";
    }
}

public class Triangulo extends Figura {
    private double base, altura;

    public Triangulo(double base, double altura) {
        this.base = base;
        this.altura = altura;
    }

    @Override
    public double calcularArea() {
        return (base * altura) / 2;
    }

    @Override
    public String getTipo() {
        return "Triangulo";
    }
}
```

### El poder del polimorfismo

```java
public class Main {
    public static void main(String[] args) {
        // Referencias de tipo Figura apuntando a objetos de diferentes subtipos
        List<Figura> figuras = List.of(
            new Circulo(5),
            new Rectangulo(4, 6),
            new Triangulo(3, 8),
            new Circulo(10)
        );

        // Polimorfismo en accion: el metodo correcto se elige en runtime
        for (Figura figura : figuras) {
            System.out.printf("%s -> Area: %.2f%n", figura.getTipo(), figura.calcularArea());
        }

        // Salida:
        // Circulo -> Area: 78.54
        // Rectangulo -> Area: 24.00
        // Triangulo -> Area: 12.00
        // Circulo -> Area: 314.16

        // Metodo generico que trabaja con cualquier Figura
        double areaTotal = calcularAreaTotal(figuras);
        System.out.printf("Area total: %.2f%n", areaTotal);
    }

    // Este metodo no necesita conocer los tipos concretos
    public static double calcularAreaTotal(List<Figura> figuras) {
        return figuras.stream()
            .mapToDouble(Figura::calcularArea) // Polimorfismo con method reference
            .sum();
    }
}
```

```mermaid
sequenceDiagram
    participant Main
    participant Referencia as Figura (referencia)
    participant Objeto as Circulo (objeto real)

    Main->>Referencia: figura.calcularArea()
    Note over Referencia: Tipo de referencia: Figura
    Referencia->>Objeto: JVM busca el metodo en el tipo REAL
    Note over Objeto: Tipo real: Circulo
    Objeto-->>Main: Math.PI * radio * radio
```

---

## Binding estatico vs dinamico

### Binding estatico (Early Binding)

Se resuelve en **tiempo de compilacion**. Aplica a:
- Sobrecarga de metodos.
- Metodos `static`.
- Metodos `final`.
- Metodos `private`.
- Acceso a campos.

```java
public class Padre {
    public static void metodoEstatico() {
        System.out.println("Padre.metodoEstatico");
    }

    public String campo = "campo del padre";
}

public class Hijo extends Padre {
    public static void metodoEstatico() { // Oculta (hiding), no sobreescribe
        System.out.println("Hijo.metodoEstatico");
    }

    public String campo = "campo del hijo"; // Oculta (shadowing)
}

Padre ref = new Hijo();
ref.metodoEstatico(); // "Padre.metodoEstatico" -> binding estatico (tipo de referencia)
System.out.println(ref.campo); // "campo del padre" -> binding estatico
```

### Binding dinamico (Late Binding)

Se resuelve en **tiempo de ejecucion**. Aplica a:
- Metodos de instancia sobreescritos.

```java
Padre ref = new Hijo();
ref.metodoInstancia(); // Ejecuta la version de Hijo -> binding dinamico
```

### Tabla comparativa

| Aspecto | Binding estatico | Binding dinamico |
|---------|:----------------:|:----------------:|
| Cuando se resuelve | Compilacion | Ejecucion |
| Basado en | Tipo de la referencia | Tipo real del objeto |
| Rendimiento | Mas rapido | Ligeramente mas lento (vtable) |
| Aplica a | static, final, private, campos, sobrecarga | Metodos de instancia sobreescritos |

---

## Casting de objetos

### Upcasting (implicito)

Convertir una referencia del tipo hijo al tipo padre. Es **siempre seguro** y se hace automaticamente.

```java
// Upcasting: Circulo -> Figura (implicito, seguro)
Circulo circulo = new Circulo(5);
Figura figura = circulo; // Upcasting automatico

// Ahora 'figura' solo puede acceder a los metodos de Figura
figura.calcularArea(); // OK: metodo de Figura (ejecuta version de Circulo)
// figura.getRadio();  // ERROR: getRadio() no existe en Figura
```

### Downcasting (explicito)

Convertir una referencia del tipo padre al tipo hijo. Es **potencialmente peligroso** y debe hacerse de forma explicita.

```java
Figura figura = new Circulo(5); // Upcasting

// Downcasting: necesario para acceder a metodos especificos de Circulo
if (figura instanceof Circulo) { // Siempre verificar antes
    Circulo circulo = (Circulo) figura; // Downcasting explicito
    System.out.println("Radio: " + circulo.getRadio()); // Ahora si
}
```

### Downcasting peligroso

```java
Figura figura = new Rectangulo(4, 6);

// PELIGRO: ClassCastException en runtime
Circulo circulo = (Circulo) figura; // EXCEPCION! Rectangulo no es Circulo
```

```mermaid
flowchart TD
    A[Referencia tipo Padre] -->|"Upcasting (seguro, implicito)"| B[Objeto tipo Hijo]
    B -->|"Downcasting (verificar con instanceof)"| A
    B -->|"Downcasting sin verificar"| C[ClassCastException]
```

---

## El operador instanceof

Verifica si un objeto es una instancia de un tipo determinado. Devuelve `true` o `false`.

```java
Figura figura = new Circulo(5);

System.out.println(figura instanceof Circulo);    // true
System.out.println(figura instanceof Figura);     // true (Circulo ES Figura)
System.out.println(figura instanceof Object);     // true (todo es Object)
System.out.println(figura instanceof Rectangulo); // false

// null instanceof siempre es false
System.out.println(null instanceof Figura);       // false
```

### Patron clasico (pre-Java 16)

```java
public void procesarFigura(Figura figura) {
    if (figura instanceof Circulo) {
        Circulo c = (Circulo) figura; // Cast manual
        System.out.println("Circulo con radio: " + c.getRadio());
    } else if (figura instanceof Rectangulo) {
        Rectangulo r = (Rectangulo) figura;
        System.out.println("Rectangulo: " + r.getAncho() + "x" + r.getAlto());
    }
}
```

---

## Pattern matching con instanceof (Java 16+)

Java 16 introdujo el pattern matching para `instanceof`, que combina la verificacion de tipo y el casting en una sola expresion.

```java
// Java 16+: pattern matching
public void procesarFigura(Figura figura) {
    if (figura instanceof Circulo c) { // Verifica Y castea en una linea
        System.out.println("Circulo con radio: " + c.getRadio());
    } else if (figura instanceof Rectangulo r) {
        System.out.println("Rectangulo: " + r.getAncho() + "x" + r.getAlto());
    } else if (figura instanceof Triangulo t) {
        System.out.println("Triangulo: base=" + t.getBase());
    }
}
```

### Pattern matching con condiciones (guarded patterns)

```java
public String clasificarFigura(Figura figura) {
    if (figura instanceof Circulo c && c.getRadio() > 100) {
        return "Circulo grande";
    } else if (figura instanceof Circulo c) {
        return "Circulo pequeno o mediano";
    } else if (figura instanceof Rectangulo r && r.getAncho() == r.getAlto()) {
        return "Cuadrado";
    } else if (figura instanceof Rectangulo r) {
        return "Rectangulo";
    }
    return "Figura desconocida";
}
```

### Scope de la variable del pattern

La variable del pattern esta en scope solo donde el compilador puede garantizar que es valida:

```java
// OK: despues del && la variable esta en scope
if (obj instanceof String s && s.length() > 5) {
    System.out.println(s.toUpperCase());
}

// ERROR: despues del || la variable NO esta garantizada
// if (obj instanceof String s || s.length() > 5) { } // Error de compilacion
```

### Switch con pattern matching (Java 21)

```java
// Java 21: switch con pattern matching (estable)
public String describir(Object obj) {
    return switch (obj) {
        case Integer i    -> "Entero: " + i;
        case String s     -> "Texto: " + s;
        case Double d     -> "Decimal: " + d;
        case int[] arr    -> "Array de enteros con " + arr.length + " elementos";
        case null         -> "Valor nulo";
        default           -> "Tipo desconocido: " + obj.getClass().getSimpleName();
    };
}
```

```java
// Con sealed classes (Java 21) - switch exhaustivo
public sealed interface Forma permits Circulo, Rectangulo, Triangulo {}

public double calcularArea(Forma forma) {
    return switch (forma) {
        case Circulo c    -> Math.PI * c.radio() * c.radio();
        case Rectangulo r -> r.ancho() * r.alto();
        case Triangulo t  -> (t.base() * t.altura()) / 2;
        // No necesita default: el switch es exhaustivo
    };
}
```

---

## Polimorfismo con interfaces

El polimorfismo con interfaces es aun mas poderoso porque permite que clases sin relacion de herencia compartan comportamiento:

```java
public interface Exportable {
    String exportar();
    String getFormato();
}

public class Factura implements Exportable {
    private String numero;
    private BigDecimal total;

    @Override
    public String exportar() {
        return "Factura #%s - Total: %s".formatted(numero, total);
    }

    @Override
    public String getFormato() {
        return "PDF";
    }
}

public class ReporteVentas implements Exportable {
    private int anio;
    private List<BigDecimal> ventasMensuales;

    @Override
    public String exportar() {
        return "Reporte de Ventas %d - Total: %s".formatted(anio,
            ventasMensuales.stream().reduce(BigDecimal.ZERO, BigDecimal::add));
    }

    @Override
    public String getFormato() {
        return "EXCEL";
    }
}

// Uso polimorfico con la interfaz
public class ExportService {
    public void exportarTodos(List<Exportable> items) {
        for (Exportable item : items) {
            System.out.println("[%s] %s".formatted(item.getFormato(), item.exportar()));
        }
    }
}
```

---

## Ejemplos empresariales con Spring Boot

### Estrategia de notificaciones (Strategy Pattern)

```java
// Interfaz comun para todas las estrategias de notificacion
public interface NotificacionService {
    void enviar(String destinatario, String mensaje);
    String getTipo();
}

@Service("email")
public class EmailNotificacionService implements NotificacionService {
    private final JavaMailSender mailSender;

    public EmailNotificacionService(JavaMailSender mailSender) {
        this.mailSender = mailSender;
    }

    @Override
    public void enviar(String destinatario, String mensaje) {
        SimpleMailMessage mail = new SimpleMailMessage();
        mail.setTo(destinatario);
        mail.setText(mensaje);
        mailSender.send(mail);
    }

    @Override
    public String getTipo() { return "EMAIL"; }
}

@Service("sms")
public class SmsNotificacionService implements NotificacionService {
    @Override
    public void enviar(String destinatario, String mensaje) {
        // Logica de envio SMS via API externa
        System.out.println("SMS enviado a " + destinatario);
    }

    @Override
    public String getTipo() { return "SMS"; }
}

@Service("push")
public class PushNotificacionService implements NotificacionService {
    @Override
    public void enviar(String destinatario, String mensaje) {
        // Logica de push notification
        System.out.println("Push enviado a " + destinatario);
    }

    @Override
    public String getTipo() { return "PUSH"; }
}
```

### Selector de estrategia con Spring (polimorfismo con DI)

```java
@Service
public class NotificacionManager {

    // Spring inyecta TODAS las implementaciones de NotificacionService
    private final Map<String, NotificacionService> servicios;

    public NotificacionManager(Map<String, NotificacionService> servicios) {
        this.servicios = servicios;
    }

    // Polimorfismo: el metodo correcto se elige segun el tipo
    public void notificar(String tipo, String destinatario, String mensaje) {
        NotificacionService servicio = servicios.get(tipo.toLowerCase());
        if (servicio == null) {
            throw new IllegalArgumentException("Tipo de notificacion no soportado: " + tipo);
        }
        servicio.enviar(destinatario, mensaje); // Polimorfismo dinamico
    }

    public List<String> getTiposDisponibles() {
        return servicios.values().stream()
            .map(NotificacionService::getTipo)
            .toList();
    }
}
```

### Procesador de pagos con polimorfismo

```java
public sealed interface MetodoPago permits TarjetaCredito, PayPal, Transferencia {
    BigDecimal procesar(BigDecimal monto);
    String getDescripcion();
}

public record TarjetaCredito(String numero, String titular) implements MetodoPago {
    @Override
    public BigDecimal procesar(BigDecimal monto) {
        BigDecimal comision = monto.multiply(new BigDecimal("0.029")); // 2.9% comision
        System.out.println("Procesando tarjeta " + numero.substring(numero.length() - 4));
        return monto.add(comision);
    }

    @Override
    public String getDescripcion() {
        return "Tarjeta ****" + numero.substring(numero.length() - 4);
    }
}

public record PayPal(String email) implements MetodoPago {
    @Override
    public BigDecimal procesar(BigDecimal monto) {
        BigDecimal comision = monto.multiply(new BigDecimal("0.035")); // 3.5%
        return monto.add(comision);
    }

    @Override
    public String getDescripcion() {
        return "PayPal: " + email;
    }
}

public record Transferencia(String banco, String cuenta) implements MetodoPago {
    @Override
    public BigDecimal procesar(BigDecimal monto) {
        return monto; // Sin comision
    }

    @Override
    public String getDescripcion() {
        return "Transferencia " + banco;
    }
}

// Uso con switch pattern matching (Java 21)
@Service
public class PagoService {
    public String procesarPago(MetodoPago metodo, BigDecimal monto) {
        BigDecimal total = metodo.procesar(monto);

        String resumen = switch (metodo) {
            case TarjetaCredito tc -> "Cobrado a tarjeta de " + tc.titular();
            case PayPal pp         -> "Cobrado via PayPal a " + pp.email();
            case Transferencia t   -> "Transferencia recibida de " + t.banco();
        };

        return "%s - Total: $%.2f".formatted(resumen, total);
    }
}
```

---

## Comparaciones y tablas

### Sobrecarga vs Sobreescritura

| Aspecto | Sobrecarga (Overloading) | Sobreescritura (Overriding) |
|---------|:------------------------:|:---------------------------:|
| Donde | Misma clase | Subclase |
| Nombre | Igual | Igual |
| Parametros | Diferentes | Identicos |
| Tipo retorno | Puede variar | Mismo o covariante |
| Acceso | Puede variar | Igual o mas abierto |
| Excepciones | Sin restriccion | Igual o mas estrecho (checked) |
| Binding | Estatico (compilacion) | Dinamico (ejecucion) |
| `@Override` | No | Si |
| `static` | Puede aplicarse | No aplica (hiding) |

### Upcasting vs Downcasting

| Aspecto | Upcasting | Downcasting |
|---------|-----------|-------------|
| Direccion | Hijo -> Padre | Padre -> Hijo |
| Seguridad | Siempre seguro | Puede fallar (ClassCastException) |
| Explicito | No (implicito) | Si (cast obligatorio) |
| Verificar con instanceof | No necesario | Siempre recomendado |
| Pierde acceso a | Metodos propios del hijo | Nada (gana acceso) |

---

## Errores comunes

### 1. Confundir sobrecarga con sobreescritura

```java
public class Padre {
    public void procesar(int valor) { }
}

public class Hijo extends Padre {
    // Esto es SOBRECARGA (diferente parametro), no SOBREESCRITURA
    public void procesar(long valor) { }

    // Esto SI es SOBREESCRITURA
    @Override
    public void procesar(int valor) { }
}
```

### 2. Downcasting sin verificar

```java
// MAL: puede lanzar ClassCastException
public void procesar(Object obj) {
    String texto = (String) obj; // Si obj no es String -> EXCEPCION
}

// BIEN: verificar primero
public void procesar(Object obj) {
    if (obj instanceof String texto) {
        System.out.println(texto.toUpperCase());
    }
}
```

### 3. Creer que los campos se resuelven polimorficamente

```java
public class Padre {
    public String nombre = "Padre";
}

public class Hijo extends Padre {
    public String nombre = "Hijo";
}

Padre ref = new Hijo();
System.out.println(ref.nombre); // "Padre" -> los campos usan binding ESTATICO
```

### 4. Sobrecargar cuando se queria sobreescribir

```java
public class Animal {
    public boolean equals(Object o) { /* ... */ }
}

public class Perro extends Animal {
    // ERROR SUTIL: esto es SOBRECARGA, no sobreescritura
    // Parametro es Perro, no Object
    public boolean equals(Perro otro) {
        return this.nombre.equals(otro.nombre);
    }
    // El equals(Object) original no se sobreescribe
}
```

### 5. No entender la resolucion de sobrecarga con null

```java
public class Ambiguo {
    public void metodo(String s) {
        System.out.println("String");
    }

    public void metodo(Integer i) {
        System.out.println("Integer");
    }

    // metodo(null); -> ERROR DE COMPILACION: ambiguo
    // Solucion: metodo((String) null);
}
```

---

## Buenas practicas

1. **Usar interfaces para polimorfismo**: preferir `List<Exportable>` sobre `List<Factura>`.
2. **Siempre verificar antes de downcasting**: usar `instanceof` o, mejor aun, pattern matching.
3. **Preferir pattern matching** (Java 16+) sobre el cast manual.
4. **No abusar de instanceof**: si necesitas muchos `instanceof`, probablemente falta polimorfismo real (usar metodos abstractos).
5. **Usar `@Override` siempre** al sobreescribir metodos.
6. **Disenar para extensibilidad**: usar el patron Strategy o Template Method en lugar de cadenas de `if-instanceof`.
7. **Programar contra interfaces, no implementaciones**: `List<String>` en vez de `ArrayList<String>`.
8. **Considerar sealed classes** (Java 17+) para jerarquias cerradas que usen switch.
9. **Evitar la sobrecarga ambigua**: no crear sobrecargas que puedan confundirse con autoboxing, varargs o herencia.
10. **Respetar el principio de sustitucion de Liskov**: la subclase debe poder usarse donde se espere la superclase.

---

## Preguntas frecuentes en entrevistas

### 1. "Que es el polimorfismo en Java? Da un ejemplo."

Es la capacidad de un objeto de comportarse de diferentes formas segun su tipo real. Ejemplo: una referencia `Figura f = new Circulo(5)` llama a `f.calcularArea()` y ejecuta el metodo de `Circulo`, no el de `Figura`.

### 2. "Como funciona el dispatch dinamico de metodos?"

Cuando se llama a un metodo de instancia no-final, la JVM busca la implementacion correcta en la **vtable** (virtual method table) del tipo real del objeto, no del tipo de la referencia. Esto ocurre en runtime.

### 3. "Los metodos static se pueden sobreescribir?"

No. Los metodos `static` se **ocultan** (method hiding), no se sobreescriben. Se resuelven por el tipo de la referencia, no del objeto.

### 4. "Que diferencia hay entre method hiding y method overriding?"

| Aspecto | Hiding | Overriding |
|---------|--------|-----------|
| Aplica a | Metodos static | Metodos de instancia |
| Resolucion | Tipo de referencia | Tipo real del objeto |
| `@Override` | No aplicable | Recomendado |
| Polimorfismo | No | Si |

### 5. "Puede un metodo sobreescrito tener un tipo de retorno diferente?"

Solo si es un **subtipo** del tipo de retorno original (covarianza). Ejemplo: si el padre retorna `Object`, el hijo puede retornar `String`.

```java
public class Padre {
    public Object crear() { return new Object(); }
}

public class Hijo extends Padre {
    @Override
    public String crear() { return "hola"; } // Covarianza: String es subtipo de Object
}
```

### 6. "Que es covariant return type?"

Es la capacidad de que un metodo sobreescrito devuelva un subtipo del tipo de retorno del metodo original. Fue introducido en Java 5.

### 7. "Que es el principio Open/Closed?"

"Abierto para extension, cerrado para modificacion". El polimorfismo permite agregar nuevos comportamientos (nuevas subclases) sin modificar el codigo existente.

---

## Ejercicios propuestos

### Nivel basico

1. **Calculadora con sobrecarga**: Crea una clase con metodos `multiplicar()` sobrecargados para `int`, `double`, `int[]` y `double[]`. Demuestra que el compilador elige el correcto.

2. **Figuras polimorficas**: Crea una jerarquia `Figura -> Circulo, Rectangulo, Triangulo, Pentagono`. Crea un `List<Figura>` y calcula el area total usando un loop. Agrega una nueva figura sin modificar el codigo del loop.

### Nivel intermedio

3. **Pattern matching**: Refactoriza un codigo que usa cadenas de `if-instanceof-cast` para usar pattern matching de Java 16+. Luego refactoriza a un `switch` con pattern matching (Java 21).

4. **Procesador de archivos**: Crea una interfaz `ProcesadorArchivo` con metodos `procesar(Path archivo)` y `soporta(String extension)`. Implementa `ProcesadorPDF`, `ProcesadorCSV`, `ProcesadorJSON`. Crea un servicio que reciba un archivo y elija el procesador correcto polimorficamente.

### Nivel avanzado

5. **Strategy con Spring**: Implementa un sistema de descuentos con estrategia polimorfica: `SinDescuento`, `DescuentoPorcentaje`, `DescuentoFijo`, `DescuentoPorVolumen`. Usa inyeccion de dependencias de Spring para seleccionar la estrategia.

6. **Visitor Pattern**: Implementa el patron Visitor para una jerarquia de nodos AST (Abstract Syntax Tree): `NumeroLiteral`, `OperacionBinaria`, `Variable`. Implementa visitantes para evaluar y para imprimir.

---

## Checklist final

- [ ] Distingo entre polimorfismo estatico (sobrecarga) y dinamico (sobreescritura)
- [ ] Conozco las reglas de la sobrecarga (parametros, promocion de tipos)
- [ ] Entiendo el binding estatico vs dinamico
- [ ] Se hacer upcasting y downcasting de forma segura
- [ ] Uso `instanceof` (o pattern matching) antes de hacer downcasting
- [ ] Conozco el pattern matching con `instanceof` (Java 16+) y `switch` (Java 21)
- [ ] Aplico polimorfismo con interfaces para codigo extensible
- [ ] Se que los campos y metodos estaticos no se resuelven polimorficamente
- [ ] Puedo implementar el patron Strategy usando polimorfismo
- [ ] Programo contra interfaces, no contra implementaciones

---

## Enlaces oficiales

- [Polymorphism - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/java/IandI/polymorphism.html)
- [Method Overloading - Oracle](https://docs.oracle.com/javase/tutorial/java/javaOO/methods.html)
- [Pattern Matching for instanceof - JEP 394](https://openjdk.org/jeps/394)
- [Pattern Matching for switch - JEP 441](https://openjdk.org/jeps/441)
- [Java Language Specification - Method Invocation](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.12)
- [Effective Java, Item 52: Use overloading judiciously](https://www.oreilly.com/library/view/effective-java/9780134686097/)
