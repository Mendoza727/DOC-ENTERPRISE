# 01 - Clases y Objetos en Java

## Tabla de contenidos

- [Introduccion](#introduccion)
- [Que es una clase](#que-es-una-clase)
- [Que es un objeto](#que-es-un-objeto)
- [Anatomia de una clase](#anatomia-de-una-clase)
- [Constructores](#constructores)
- [La palabra clave this](#la-palabra-clave-this)
- [Miembros static](#miembros-static)
- [Bloques de inicializacion](#bloques-de-inicializacion)
- [Orden de inicializacion](#orden-de-inicializacion)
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

La Programacion Orientada a Objetos (POO) es el paradigma central de Java. Todo en Java gira en torno a clases y objetos. Una **clase** es el plano o plantilla que define la estructura y el comportamiento, mientras que un **objeto** es una instancia concreta de esa clase que vive en memoria.

Comprender clases y objetos es absolutamente fundamental: cada linea de codigo Java que escribas estara dentro de una clase, y cada dato que manipules sera un objeto (o un tipo primitivo que puede ser envuelto en uno).

---

## Que es una clase

Una clase es una **plantilla** que define:

- **Atributos** (campos/fields): representan el estado o datos del objeto.
- **Metodos**: representan el comportamiento o las acciones que puede realizar.
- **Constructores**: bloques especiales que inicializan el objeto.
- **Bloques de inicializacion**: codigo que se ejecuta al crear instancias o al cargar la clase.

```java
// Definicion basica de una clase
public class Producto {
    // Atributos (estado)
    private String nombre;
    private double precio;
    private int stock;

    // Constructor
    public Producto(String nombre, double precio, int stock) {
        this.nombre = nombre;
        this.precio = precio;
        this.stock = stock;
    }

    // Metodo (comportamiento)
    public double calcularTotal(int cantidad) {
        return precio * cantidad;
    }

    // Getters
    public String getNombre() {
        return nombre;
    }

    public double getPrecio() {
        return precio;
    }

    public int getStock() {
        return stock;
    }
}
```

### Reglas para nombrar clases

- Usar **PascalCase**: `MiClase`, `ProductoDigital`, `CuentaBancaria`.
- El nombre del archivo `.java` debe coincidir **exactamente** con el nombre de la clase publica.
- Solo puede haber **una clase publica** por archivo `.java`.
- Los nombres deben ser **sustantivos** descriptivos.

---

## Que es un objeto

Un objeto es una **instancia** de una clase. Se crea en memoria heap usando la palabra clave `new`.

```java
public class Main {
    public static void main(String[] args) {
        // Creacion de objetos (instanciacion)
        Producto laptop = new Producto("Laptop Dell", 1299.99, 50);
        Producto mouse = new Producto("Mouse Logitech", 29.99, 200);

        // Uso de los objetos
        System.out.println(laptop.getNombre());           // Laptop Dell
        System.out.println(mouse.calcularTotal(3));       // 89.97

        // Cada objeto tiene su propio estado
        System.out.println(laptop.getPrecio());            // 1299.99
        System.out.println(mouse.getPrecio());             // 29.99
    }
}
```

### Diagrama: Clase vs Objetos

```mermaid
classDiagram
    class Producto {
        -String nombre
        -double precio
        -int stock
        +Producto(String, double, int)
        +calcularTotal(int) double
        +getNombre() String
        +getPrecio() double
        +getStock() int
    }

    Producto <|-- laptop : instancia
    Producto <|-- mouse : instancia
```

### Ciclo de vida de un objeto

```mermaid
flowchart LR
    A[Declaracion de variable] --> B[Creacion con new]
    B --> C[Uso del objeto]
    C --> D[Sin referencias]
    D --> E[Garbage Collector lo elimina]
```

1. **Declaracion**: `Producto p;` - se reserva espacio en el stack para la referencia.
2. **Instanciacion**: `p = new Producto(...)` - se crea el objeto en el heap.
3. **Uso**: se invocan metodos y se accede a atributos.
4. **Elegibilidad para GC**: cuando no hay mas referencias al objeto.
5. **Recoleccion**: el Garbage Collector libera la memoria (no determinista).

---

## Anatomia de una clase

Una clase completa puede contener los siguientes elementos, en el orden convencional recomendado:

```java
package com.empresa.modelo;          // 1. Declaracion del paquete

import java.util.List;                // 2. Imports
import java.time.LocalDateTime;

public class Empleado {               // 3. Declaracion de la clase

    // 4. Constantes (static final)
    public static final int MAX_NOMBRE_LENGTH = 100;

    // 5. Campos estaticos
    private static int contadorInstancias = 0;

    // 6. Campos de instancia
    private String nombre;
    private String email;
    private double salario;
    private LocalDateTime fechaCreacion;

    // 7. Bloques de inicializacion estaticos
    static {
        System.out.println("Clase Empleado cargada en memoria");
    }

    // 8. Bloques de inicializacion de instancia
    {
        this.fechaCreacion = LocalDateTime.now();
        contadorInstancias++;
    }

    // 9. Constructores
    public Empleado(String nombre, String email, double salario) {
        this.nombre = nombre;
        this.email = email;
        this.salario = salario;
    }

    public Empleado(String nombre, String email) {
        this(nombre, email, 0.0); // Encadenamiento de constructores
    }

    // 10. Metodos publicos
    public String obtenerInformacion() {
        return String.format("Empleado: %s (%s) - Salario: %.2f",
            nombre, email, salario);
    }

    // 11. Metodos privados (auxiliares)
    private boolean validarEmail(String email) {
        return email != null && email.contains("@");
    }

    // 12. Metodos estaticos
    public static int getContadorInstancias() {
        return contadorInstancias;
    }

    // 13. Getters y Setters
    public String getNombre() { return nombre; }
    public void setNombre(String nombre) { this.nombre = nombre; }
    public String getEmail() { return email; }
    public double getSalario() { return salario; }

    // 14. toString, equals, hashCode
    @Override
    public String toString() {
        return "Empleado{nombre='%s', email='%s'}".formatted(nombre, email);
    }
}
```

---

## Constructores

Un constructor es un bloque especial que se ejecuta al crear un objeto con `new`. Su funcion es **inicializar** el estado del objeto.

### Reglas de los constructores

1. El nombre del constructor **debe ser identico** al nombre de la clase.
2. **No tiene tipo de retorno** (ni siquiera `void`).
3. Si no defines ningun constructor, Java proporciona un **constructor por defecto** sin parametros.
4. Si defines al menos un constructor, el constructor por defecto **desaparece**.
5. Pueden tener cualquier modificador de acceso.

### Constructor por defecto

```java
public class Configuracion {
    private String idioma;
    private String zona;

    // Java genera implicitamente:
    // public Configuracion() { }
    // Los campos se inicializan con valores por defecto:
    // idioma = null, zona = null
}
```

### Constructor parametrizado

```java
public class CuentaBancaria {
    private String titular;
    private String numeroCuenta;
    private double saldo;

    // Constructor completo
    public CuentaBancaria(String titular, String numeroCuenta, double saldoInicial) {
        if (titular == null || titular.isBlank()) {
            throw new IllegalArgumentException("El titular no puede estar vacio");
        }
        if (saldoInicial < 0) {
            throw new IllegalArgumentException("El saldo inicial no puede ser negativo");
        }
        this.titular = titular;
        this.numeroCuenta = numeroCuenta;
        this.saldo = saldoInicial;
    }
}
```

### Sobrecarga de constructores (constructor overloading)

```java
public class Direccion {
    private String calle;
    private String ciudad;
    private String pais;
    private String codigoPostal;

    // Constructor completo
    public Direccion(String calle, String ciudad, String pais, String codigoPostal) {
        this.calle = calle;
        this.ciudad = ciudad;
        this.pais = pais;
        this.codigoPostal = codigoPostal;
    }

    // Constructor con pais por defecto
    public Direccion(String calle, String ciudad, String codigoPostal) {
        this(calle, ciudad, "Espana", codigoPostal); // Encadenamiento con this()
    }

    // Constructor minimo
    public Direccion(String ciudad) {
        this("Sin especificar", ciudad, "Espana", "00000");
    }
}
```

### Encadenamiento de constructores

- `this(...)` llama a otro constructor de la **misma clase**.
- `super(...)` llama a un constructor de la **clase padre** (lo veremos en herencia).
- La llamada a `this()` o `super()` debe ser la **primera instruccion** del constructor.
- No se pueden llamar ambos en el mismo constructor.

```mermaid
flowchart TD
    A["new Direccion('Madrid')"] --> B["Direccion(String ciudad)"]
    B -->|"this(...)"| C["Direccion(String, String, String)"]
    C -->|"this(...)"| D["Direccion(String, String, String, String)"]
    D --> E[Objeto creado]
```

### Constructor privado

Se usa para:
- **Clases de utilidad** (solo metodos estaticos).
- **Patron Singleton**.
- **Fabricas estaticas** (factory methods).

```java
public class Utilidades {
    // Constructor privado: no se puede instanciar desde fuera
    private Utilidades() {
        throw new UnsupportedOperationException("Clase de utilidad, no instanciable");
    }

    public static String formatearMoneda(double cantidad) {
        return String.format("$%.2f", cantidad);
    }
}
```

### Constructor copia

```java
public class Punto {
    private double x;
    private double y;

    public Punto(double x, double y) {
        this.x = x;
        this.y = y;
    }

    // Constructor copia: crea un nuevo objeto con los mismos valores
    public Punto(Punto otro) {
        this(otro.x, otro.y);
    }
}
```

---

## La palabra clave this

`this` es una referencia al **objeto actual** (la instancia sobre la que se esta trabajando). Tiene varios usos:

### 1. Diferenciar atributos de parametros

```java
public class Persona {
    private String nombre;

    public Persona(String nombre) {
        // Sin this, "nombre" se refiere al parametro (variable mas cercana)
        this.nombre = nombre; // this.nombre = atributo, nombre = parametro
    }
}
```

### 2. Llamar a otro constructor

```java
public class Rectangulo {
    private double ancho;
    private double alto;

    public Rectangulo(double ancho, double alto) {
        this.ancho = ancho;
        this.alto = alto;
    }

    // Cuadrado: ancho == alto
    public Rectangulo(double lado) {
        this(lado, lado); // Llama al constructor de dos parametros
    }
}
```

### 3. Pasar la instancia actual como argumento

```java
public class Nodo {
    private int valor;
    private Nodo siguiente;

    public Nodo(int valor) {
        this.valor = valor;
    }

    public void enlazarConSiguiente(Nodo siguiente) {
        this.siguiente = siguiente;
        siguiente.anterior = this; // Pasa la instancia actual
    }
}
```

### 4. Retornar la instancia actual (fluent API / builder)

```java
public class QueryBuilder {
    private String tabla;
    private String condicion;
    private String orden;

    public QueryBuilder from(String tabla) {
        this.tabla = tabla;
        return this; // Permite encadenamiento
    }

    public QueryBuilder where(String condicion) {
        this.condicion = condicion;
        return this;
    }

    public QueryBuilder orderBy(String orden) {
        this.orden = orden;
        return this;
    }

    public String build() {
        return "SELECT * FROM %s WHERE %s ORDER BY %s"
            .formatted(tabla, condicion, orden);
    }
}

// Uso con fluent API:
// String sql = new QueryBuilder()
//     .from("productos")
//     .where("precio > 100")
//     .orderBy("nombre ASC")
//     .build();
```

---

## Miembros static

Los miembros `static` pertenecen a la **clase**, no a las instancias individuales. Se comparten entre todos los objetos de esa clase.

### Campos estaticos

```java
public class Conexion {
    // Campo estatico: compartido por todas las instancias
    private static int totalConexiones = 0;

    // Campo de instancia: cada objeto tiene el suyo
    private String host;

    public Conexion(String host) {
        this.host = host;
        totalConexiones++; // Se incrementa por cada instancia creada
    }

    // Metodo estatico: se invoca sobre la clase, no sobre una instancia
    public static int getTotalConexiones() {
        return totalConexiones;
    }
}

// Uso:
// Conexion c1 = new Conexion("localhost");
// Conexion c2 = new Conexion("192.168.1.1");
// System.out.println(Conexion.getTotalConexiones()); // 2
```

### Reglas de static

| Puede acceder a... | Desde metodo estatico | Desde metodo de instancia |
|---|---|---|
| Campos estaticos | SI | SI |
| Campos de instancia | NO | SI |
| Metodos estaticos | SI | SI |
| Metodos de instancia | NO | SI |
| `this` | NO | SI |

### Constantes (static final)

```java
public class Constantes {
    public static final double PI = 3.14159265358979;
    public static final int MAX_INTENTOS = 3;
    public static final String VERSION = "1.0.0";

    // Para colecciones inmutables:
    public static final List<String> ROLES_VALIDOS = List.of("ADMIN", "USER", "GUEST");

    private Constantes() {} // No instanciable
}
```

### Metodos estaticos: cuando usarlos

- **Metodos de utilidad** que no dependen del estado de un objeto: `Math.sqrt()`, `Integer.parseInt()`.
- **Fabricas estaticas**: `List.of()`, `Optional.of()`, `LocalDate.now()`.
- **Metodos auxiliares** que operan solo sobre sus parametros.

```java
public class Validador {
    private Validador() {}

    public static boolean esEmailValido(String email) {
        return email != null
            && email.contains("@")
            && email.contains(".")
            && email.length() >= 5;
    }

    public static boolean esPositivo(double numero) {
        return numero > 0;
    }
}
```

### Patron de fabrica estatica (Static Factory Method)

```java
public class Moneda {
    private final String codigo;
    private final String nombre;
    private final String simbolo;

    // Constructor privado
    private Moneda(String codigo, String nombre, String simbolo) {
        this.codigo = codigo;
        this.nombre = nombre;
        this.simbolo = simbolo;
    }

    // Fabricas estaticas con nombres descriptivos
    public static Moneda euro() {
        return new Moneda("EUR", "Euro", "EUR");
    }

    public static Moneda dolar() {
        return new Moneda("USD", "Dolar estadounidense", "$");
    }

    public static Moneda of(String codigo, String nombre, String simbolo) {
        return new Moneda(codigo, nombre, simbolo);
    }
}

// Uso mas legible que un constructor:
// Moneda m = Moneda.euro();
```

---

## Bloques de inicializacion

### Bloque de inicializacion de instancia

Se ejecuta **cada vez** que se crea un objeto, **antes** del cuerpo del constructor.

```java
public class Auditoria {
    private String id;
    private LocalDateTime fechaCreacion;

    // Bloque de inicializacion de instancia
    {
        this.id = UUID.randomUUID().toString();
        this.fechaCreacion = LocalDateTime.now();
        System.out.println("Bloque de instancia ejecutado");
    }

    public Auditoria() {
        System.out.println("Constructor sin parametros ejecutado");
    }

    public Auditoria(String id) {
        this.id = id; // Sobreescribe el valor del bloque
        System.out.println("Constructor con parametro ejecutado");
    }
}
```

### Bloque de inicializacion estatico

Se ejecuta **una sola vez** cuando la clase se carga en memoria por primera vez.

```java
public class ConfiguracionDB {
    private static final Map<String, String> PROPIEDADES;

    // Bloque estatico: ideal para inicializaciones complejas de campos estaticos
    static {
        PROPIEDADES = new HashMap<>();
        PROPIEDADES.put("url", "jdbc:mysql://localhost:3306/mi_bd");
        PROPIEDADES.put("usuario", "root");
        PROPIEDADES.put("driver", "com.mysql.cj.jdbc.Driver");
        System.out.println("Configuracion de BD cargada");
    }

    public static String obtenerPropiedad(String clave) {
        return PROPIEDADES.get(clave);
    }
}
```

---

## Orden de inicializacion

Este es un tema clasico de entrevistas. El orden es:

### Para una clase sin herencia:

1. Campos estaticos y bloques estaticos (en orden de aparicion) - **una sola vez**.
2. Campos de instancia y bloques de instancia (en orden de aparicion) - **cada vez que se crea un objeto**.
3. Constructor - **cada vez que se crea un objeto**.

### Para una clase con herencia:

1. Campos estaticos y bloques estaticos de la **clase padre**.
2. Campos estaticos y bloques estaticos de la **clase hija**.
3. Campos de instancia y bloques de instancia de la **clase padre**.
4. Constructor de la **clase padre**.
5. Campos de instancia y bloques de instancia de la **clase hija**.
6. Constructor de la **clase hija**.

```java
public class OrdenDemo {
    private static String campoEstatico = inicializar("Campo estatico");
    private String campoInstancia = inicializar("Campo de instancia");

    static {
        System.out.println("Bloque estatico");
    }

    {
        System.out.println("Bloque de instancia");
    }

    public OrdenDemo() {
        System.out.println("Constructor");
    }

    private static String inicializar(String mensaje) {
        System.out.println(mensaje);
        return mensaje;
    }

    public static void main(String[] args) {
        System.out.println("--- Primer objeto ---");
        new OrdenDemo();
        System.out.println("--- Segundo objeto ---");
        new OrdenDemo();
    }
}
// Salida:
// Campo estatico
// Bloque estatico
// --- Primer objeto ---
// Campo de instancia
// Bloque de instancia
// Constructor
// --- Segundo objeto ---
// Campo de instancia
// Bloque de instancia
// Constructor
```

```mermaid
sequenceDiagram
    participant JVM
    participant Clase
    participant Objeto

    JVM->>Clase: Carga la clase
    Clase->>Clase: Campos static (en orden)
    Clase->>Clase: Bloques static (en orden)

    JVM->>Objeto: new MiClase()
    Objeto->>Objeto: Campos de instancia (en orden)
    Objeto->>Objeto: Bloques de instancia (en orden)
    Objeto->>Objeto: Constructor
```

---

## Ejemplos empresariales con Spring Boot

### Entidad JPA

```java
@Entity
@Table(name = "productos")
public class Producto {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 200)
    private String nombre;

    @Column(nullable = false)
    private BigDecimal precio;

    @Column(nullable = false)
    private Integer stock;

    @Column(name = "fecha_creacion", updatable = false)
    private LocalDateTime fechaCreacion;

    @Column(name = "fecha_actualizacion")
    private LocalDateTime fechaActualizacion;

    // JPA requiere un constructor sin argumentos (puede ser protected)
    protected Producto() {}

    // Constructor para uso en la aplicacion
    public Producto(String nombre, BigDecimal precio, Integer stock) {
        this.nombre = nombre;
        this.precio = precio;
        this.stock = stock;
    }

    // Metodos de ciclo de vida de JPA (similar a bloques de inicializacion)
    @PrePersist
    protected void onCreate() {
        this.fechaCreacion = LocalDateTime.now();
        this.fechaActualizacion = LocalDateTime.now();
    }

    @PreUpdate
    protected void onUpdate() {
        this.fechaActualizacion = LocalDateTime.now();
    }

    // Getters, setters, toString, equals, hashCode...
}
```

### Servicio con inyeccion de dependencias

```java
@Service
public class ProductoService {

    // Spring crea e inyecta la instancia del repositorio
    private final ProductoRepository repository;

    // Constructor unico: Spring lo usa para inyeccion automatica
    public ProductoService(ProductoRepository repository) {
        this.repository = repository;
    }

    public Producto crear(String nombre, BigDecimal precio, Integer stock) {
        // Se crea un nuevo objeto y se delega la persistencia
        Producto producto = new Producto(nombre, precio, stock);
        return repository.save(producto);
    }

    public List<Producto> listarTodos() {
        return repository.findAll();
    }
}
```

### Configuracion con campos estaticos

```java
@Configuration
public class AppConfig {

    // Constantes de la aplicacion
    public static final String API_VERSION = "v1";
    public static final int DEFAULT_PAGE_SIZE = 20;

    @Value("${app.nombre:MiAplicacion}")
    private String nombreApp;

    @Bean
    public ModelMapper modelMapper() {
        return new ModelMapper();
    }
}
```

---

## Comparaciones y tablas

### Clase vs Objeto

| Aspecto | Clase | Objeto |
|---------|-------|--------|
| Definicion | Plantilla / plano | Instancia concreta |
| Memoria | Se carga una vez en el metaspace | Se crea en el heap con `new` |
| Cantidad | Una definicion por tipo | Multiples instancias posibles |
| Contiene | Definicion de atributos y metodos | Valores concretos de los atributos |
| Analogia | Plano de una casa | Una casa construida |

### Constructor vs Metodo

| Aspecto | Constructor | Metodo |
|---------|-------------|--------|
| Nombre | Mismo que la clase | Cualquier nombre valido |
| Tipo de retorno | Ninguno | Obligatorio (o `void`) |
| Proposito | Inicializar el objeto | Definir comportamiento |
| Invocacion | Con `new` | Con `.nombreMetodo()` |
| Herencia | No se hereda | Se hereda (si no es privado) |

### static vs instancia

| Aspecto | static | Instancia |
|---------|--------|-----------|
| Pertenece a | La clase | Cada objeto |
| Acceso | `Clase.miembro` | `objeto.miembro` |
| Memoria | Una copia en metaspace | Una copia por objeto en heap |
| Puede usar `this` | No | Si |
| Ejemplo tipico | `Math.PI`, `Integer.parseInt()` | `lista.size()`, `str.length()` |

---

## Errores comunes

### 1. Olvidar que el constructor por defecto desaparece

```java
public class Usuario {
    private String nombre;

    // Al definir este constructor, ya no existe Usuario()
    public Usuario(String nombre) {
        this.nombre = nombre;
    }
}

// Error: no se puede hacer new Usuario() porque no existe ese constructor
// Usuario u = new Usuario(); // ERROR DE COMPILACION
```

### 2. No inicializar campos antes de usarlos

```java
public class Ejemplo {
    private String texto;

    public int longitudTexto() {
        return texto.length(); // NullPointerException si texto es null
    }
}
```

### 3. Usar == en lugar de equals para comparar objetos

```java
String a = new String("hola");
String b = new String("hola");
System.out.println(a == b);      // false (compara referencias)
System.out.println(a.equals(b)); // true (compara contenido)
```

### 4. Acceder a miembros de instancia desde contexto estatico

```java
public class ErrorComun {
    private String nombre = "Java";

    public static void main(String[] args) {
        // System.out.println(nombre); // ERROR: no se puede acceder a campo de instancia
        ErrorComun obj = new ErrorComun();
        System.out.println(obj.nombre); // CORRECTO
    }
}
```

### 5. No validar en el constructor

```java
// MAL: acepta cualquier valor
public class Temperatura {
    private double celsius;

    public Temperatura(double celsius) {
        this.celsius = celsius; // Acepta -500, que no tiene sentido fisico
    }
}

// BIEN: validar invariantes
public class Temperatura {
    private double celsius;

    public Temperatura(double celsius) {
        if (celsius < -273.15) {
            throw new IllegalArgumentException(
                "La temperatura no puede ser menor que el cero absoluto (-273.15 C)");
        }
        this.celsius = celsius;
    }
}
```

---

## Buenas practicas

1. **Validar siempre en el constructor**: lanzar excepciones si los parametros son invalidos.
2. **Hacer los campos `private`** y exponer solo lo necesario con getters.
3. **Preferir campos `final`** cuando el valor no cambie despues de la construccion (inmutabilidad).
4. **Usar fabricas estaticas** en lugar de constructores cuando mejore la legibilidad.
5. **Sobreescribir `toString()`** para facilitar la depuracion.
6. **Sobreescribir `equals()` y `hashCode()` juntos** si se usan en colecciones.
7. **Un archivo por clase publica**: mantener la organizacion del proyecto.
8. **Preferir composicion sobre herencia** para reutilizar codigo.
9. **Usar `var`** (Java 10+) cuando el tipo sea obvio por el contexto: `var lista = new ArrayList<String>()`.
10. **Limitar el uso de `static`**: demasiados miembros estaticos dificultan el testing.

---

## Preguntas frecuentes en entrevistas

### 1. "Que pasa si defines un metodo con el mismo nombre que la clase y un tipo de retorno?"

Es un metodo normal, **no un constructor**. Los constructores nunca tienen tipo de retorno.

```java
public class Trampa {
    public void Trampa() { // Esto es un METODO, no un constructor
        System.out.println("Soy un metodo");
    }
}
```

### 2. "Puede un constructor ser `final`, `abstract` o `static`?"

No. Los constructores no se heredan, por lo que `final` y `abstract` no aplican. Y `static` no tiene sentido porque los constructores siempre operan sobre una instancia.

### 3. "Cuantos constructores puede tener una clase?"

Tantos como se desee, siempre que tengan **diferentes firmas** (diferente numero o tipos de parametros). Esto se llama sobrecarga.

### 4. "Que es el constructor por defecto?"

Es el constructor sin parametros que Java genera automaticamente si no defines ningun constructor. Su cuerpo solo contiene `super()`.

### 5. "Que diferencia hay entre `this` y `this()`?"

- `this` es una referencia al objeto actual.
- `this()` es una llamada a otro constructor de la misma clase.

### 6. "Un metodo estatico puede ser sobreescrito?"

No. Los metodos estaticos se resuelven en tiempo de compilacion (enlace estatico). Si una subclase define un metodo estatico con la misma firma, se dice que lo **oculta** (hiding), no que lo sobreescribe.

---

## Ejercicios propuestos

### Nivel basico

1. **Clase Libro**: Crea una clase `Libro` con atributos `titulo`, `autor`, `isbn`, `precio` y `paginas`. Agrega un constructor completo, uno que solo reciba titulo y autor, y getters para todos los campos. Sobreescribe `toString()`.

2. **Clase Calculadora**: Crea una clase con metodos estaticos `sumar`, `restar`, `multiplicar` y `dividir` que operen con `double`. El metodo dividir debe lanzar una excepcion si el divisor es cero.

### Nivel intermedio

3. **Clase Contador**: Crea una clase que cuente cuantas instancias se han creado usando un campo `static`. Agrega un metodo estatico que devuelva el conteo.

4. **Builder Pattern**: Crea una clase `Pizza` con muchos atributos opcionales (tamano, masa, queso, pepperoni, champinones, etc.) y una clase interna `Builder` que use fluent API con `this` para construirla.

5. **Orden de inicializacion**: Crea una jerarquia `Animal -> Perro` con bloques estaticos, bloques de instancia y constructores. Predice el orden de salida antes de ejecutar.

### Nivel avanzado

6. **Singleton thread-safe**: Implementa el patron Singleton usando un constructor privado y un campo `static` con inicializacion lazy thread-safe (usa el patron "Bill Pugh" con clase interna estatica).

7. **Fabrica de vehiculos**: Crea una clase `Vehiculo` con constructor privado y fabricas estaticas `coche()`, `moto()`, `camion()` que devuelvan instancias preconfiguradas.

---

## Checklist final

- [ ] Se que la diferencia entre clase y objeto
- [ ] Puedo crear constructores con sobrecarga y encadenarlos con `this()`
- [ ] Entiendo el papel de `this` en sus diferentes contextos
- [ ] Se cuando usar `static` y cuando no
- [ ] Comprendo los bloques de inicializacion y su orden de ejecucion
- [ ] Puedo explicar el orden de inicializacion con herencia
- [ ] Conozco el patron de fabrica estatica y cuando es preferible a un constructor
- [ ] Valido los parametros del constructor lanzando excepciones apropiadas
- [ ] Sobreescribo `toString()` en mis clases

---

## Enlaces oficiales

- [Classes and Objects - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/java/javaOO/index.html)
- [Constructors - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/java/javaOO/constructors.html)
- [Understanding Class Members (static) - Oracle](https://docs.oracle.com/javase/tutorial/java/javaOO/classvars.html)
- [Java Language Specification - Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html)
- [Effective Java, Item 1: Static Factory Methods](https://www.oreilly.com/library/view/effective-java/9780134686097/)
