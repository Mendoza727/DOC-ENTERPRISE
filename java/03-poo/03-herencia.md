# 03 - Herencia en Java

## Tabla de contenidos

- [Introduccion](#introduccion)
- [Que es la herencia](#que-es-la-herencia)
- [La palabra clave extends](#la-palabra-clave-extends)
- [La palabra clave super](#la-palabra-clave-super)
- [Sobreescritura de metodos Override](#sobreescritura-de-metodos-override)
- [La clase Object](#la-clase-object)
- [Jerarquia de clases](#jerarquia-de-clases)
- [Herencia y constructores](#herencia-y-constructores)
- [La palabra clave final en herencia](#la-palabra-clave-final-en-herencia)
- [Composicion vs Herencia](#composicion-vs-herencia)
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

La herencia es uno de los pilares fundamentales de la POO. Permite crear nuevas clases basandose en clases existentes, reutilizando codigo y estableciendo relaciones jerarquicas del tipo **"es un"** (is-a). En Java, la herencia es **simple** (una clase solo puede heredar de una), a diferencia de lenguajes como C++ que permiten herencia multiple de clases.

---

## Que es la herencia

La herencia establece una relacion entre una clase **padre** (superclase, clase base) y una clase **hija** (subclase, clase derivada):

- La subclase **hereda** todos los campos y metodos no privados de la superclase.
- La subclase puede **agregar** nuevos campos y metodos.
- La subclase puede **sobreescribir** metodos heredados para cambiar su comportamiento.

```mermaid
classDiagram
    class Vehiculo {
        -String marca
        -String modelo
        -int anio
        +acelerar() void
        +frenar() void
        +getInfo() String
    }
    class Coche {
        -int numPuertas
        +abrirMaletero() void
    }
    class Moto {
        -boolean tieneSidecar
        +hacerCaballito() void
    }

    Vehiculo <|-- Coche : extends
    Vehiculo <|-- Moto : extends
```

---

## La palabra clave extends

Para que una clase herede de otra, se usa la palabra clave `extends`:

```java
// Superclase (clase padre)
public class Vehiculo {
    private String marca;
    private String modelo;
    private int anio;
    protected int velocidadActual; // Accesible en subclases

    public Vehiculo(String marca, String modelo, int anio) {
        this.marca = marca;
        this.modelo = modelo;
        this.anio = anio;
        this.velocidadActual = 0;
    }

    public void acelerar(int incremento) {
        this.velocidadActual += incremento;
        System.out.println("Acelerando a " + velocidadActual + " km/h");
    }

    public void frenar() {
        this.velocidadActual = Math.max(0, velocidadActual - 10);
        System.out.println("Frenando... Velocidad: " + velocidadActual + " km/h");
    }

    public String getInfo() {
        return "%s %s (%d)".formatted(marca, modelo, anio);
    }

    // Getters
    public String getMarca() { return marca; }
    public String getModelo() { return modelo; }
    public int getAnio() { return anio; }
    public int getVelocidadActual() { return velocidadActual; }
}
```

```java
// Subclase (clase hija)
public class Coche extends Vehiculo {
    private int numPuertas;
    private boolean maleteroAbierto;

    public Coche(String marca, String modelo, int anio, int numPuertas) {
        super(marca, modelo, anio); // Llamada al constructor del padre
        this.numPuertas = numPuertas;
        this.maleteroAbierto = false;
    }

    // Metodo propio de Coche
    public void abrirMaletero() {
        this.maleteroAbierto = true;
        System.out.println("Maletero abierto");
    }

    public int getNumPuertas() { return numPuertas; }
}
```

```java
// Uso
public class Main {
    public static void main(String[] args) {
        Coche miCoche = new Coche("Toyota", "Corolla", 2024, 4);

        // Metodos heredados de Vehiculo
        miCoche.acelerar(60);
        miCoche.frenar();
        System.out.println(miCoche.getInfo()); // Toyota Corolla (2024)

        // Metodos propios de Coche
        miCoche.abrirMaletero();
        System.out.println("Puertas: " + miCoche.getNumPuertas());
    }
}
```

### Que se hereda y que no

| Elemento | Se hereda? | Notas |
|----------|:----------:|-------|
| Campos `public` | SI | Acceso directo |
| Campos `protected` | SI | Acceso directo |
| Campos `default` | SI* | Solo si estan en el mismo paquete |
| Campos `private` | NO | Existen en el objeto pero no son accesibles |
| Metodos `public` | SI | Se pueden sobreescribir |
| Metodos `protected` | SI | Se pueden sobreescribir |
| Metodos `private` | NO | No visibles para la subclase |
| Constructores | NO | Se invocan con `super()` |
| Bloques estaticos | NO | Se ejecutan al cargar cada clase |

---

## La palabra clave super

`super` tiene dos usos principales:

### 1. Llamar al constructor de la superclase

```java
public class Empleado {
    private String nombre;
    private double salarioBase;

    public Empleado(String nombre, double salarioBase) {
        this.nombre = nombre;
        this.salarioBase = salarioBase;
    }

    public double calcularSalario() {
        return salarioBase;
    }

    public String getNombre() { return nombre; }
    public double getSalarioBase() { return salarioBase; }
}

public class Gerente extends Empleado {
    private double bonoGerencial;

    public Gerente(String nombre, double salarioBase, double bonoGerencial) {
        super(nombre, salarioBase); // DEBE ser la primera linea
        this.bonoGerencial = bonoGerencial;
    }

    @Override
    public double calcularSalario() {
        return super.calcularSalario() + bonoGerencial; // Llama al metodo del padre
    }
}
```

### 2. Acceder a miembros de la superclase

```java
public class Animal {
    protected String sonido = "...";

    public void hacerSonido() {
        System.out.println("El animal hace: " + sonido);
    }
}

public class Perro extends Animal {
    protected String sonido = "Guau"; // Oculta el campo del padre (shadowing)

    @Override
    public void hacerSonido() {
        System.out.println("Sonido del padre: " + super.sonido);  // "..."
        System.out.println("Sonido del hijo: " + this.sonido);    // "Guau"
    }
}
```

### Reglas de super()

1. `super()` debe ser la **primera instruccion** del constructor.
2. Si no llamas a `super()` explicitamente, Java inserta `super()` (sin argumentos) automaticamente.
3. Si la superclase no tiene constructor sin argumentos, **debes** llamar a `super(...)` con los argumentos apropiados.
4. No puedes usar `this()` y `super()` en el mismo constructor.

```mermaid
flowchart TD
    A["new Gerente('Ana', 5000, 1000)"] --> B["Constructor Gerente"]
    B -->|"super('Ana', 5000)"| C["Constructor Empleado"]
    C -->|"super() implicito"| D["Constructor Object"]
    D --> E["Se inicializa Object"]
    E --> F["Se inicializa Empleado"]
    F --> G["Se inicializa Gerente"]
    G --> H["Objeto listo"]
```

---

## Sobreescritura de metodos Override

La sobreescritura permite que una subclase proporcione su propia implementacion de un metodo heredado.

### Reglas de la sobreescritura

1. **Misma firma**: mismo nombre, mismos parametros (tipo y orden).
2. **Tipo de retorno**: debe ser el mismo o un subtipo (covarianza).
3. **Modificador de acceso**: igual o menos restrictivo (no puedes hacer `private` un metodo que era `public`).
4. **Excepciones checked**: la sobreescritura no puede lanzar excepciones checked mas amplias que el metodo original.
5. **No se pueden sobreescribir** metodos `final`, `static` o `private`.

```java
public class Figura {
    public double calcularArea() {
        return 0.0;
    }

    public String describir() {
        return "Soy una figura";
    }
}

public class Circulo extends Figura {
    private double radio;

    public Circulo(double radio) {
        this.radio = radio;
    }

    @Override // Anotacion recomendada: el compilador verifica que realmente sobreescribes
    public double calcularArea() {
        return Math.PI * radio * radio;
    }

    @Override
    public String describir() {
        return "Soy un circulo con radio " + radio;
    }
}

public class Rectangulo extends Figura {
    private double ancho;
    private double alto;

    public Rectangulo(double ancho, double alto) {
        this.ancho = ancho;
        this.alto = alto;
    }

    @Override
    public double calcularArea() {
        return ancho * alto;
    }

    @Override
    public String describir() {
        return "Soy un rectangulo de %sx%s".formatted(ancho, alto);
    }
}
```

### La anotacion @Override

Siempre usa `@Override` cuando sobreescribas un metodo. El compilador te avisara si:
- Escribiste mal el nombre del metodo.
- Los parametros no coinciden.
- El metodo no existe en la superclase.

```java
public class ErrorSinOverride extends Figura {
    // Sin @Override, este ERROR pasa desapercibido:
    // se escribe "calculararea" en minuscula, creando un metodo NUEVO
    public double calculararea() { // No sobreescribe nada, es un metodo nuevo
        return 42.0;
    }
}

public class CorrectoConOverride extends Figura {
    @Override
    public double calculararea() { // ERROR DE COMPILACION: no existe en Figura
        return 42.0;
    }
}
```

---

## La clase Object

Toda clase en Java hereda implicitamente de `java.lang.Object`. Es la raiz de la jerarquia de clases.

### Metodos principales de Object

| Metodo | Descripcion | Debes sobreescribir? |
|--------|-------------|:--------------------:|
| `toString()` | Representacion en texto del objeto | SI (casi siempre) |
| `equals(Object)` | Comparacion logica de igualdad | SI (si se usa en colecciones) |
| `hashCode()` | Codigo hash para tablas hash | SI (siempre junto con equals) |
| `getClass()` | Retorna la clase del objeto en runtime | NO (es final) |
| `clone()` | Crea una copia del objeto | Rara vez |
| `finalize()` | Llamado antes del GC | NO (deprecated desde Java 9) |
| `wait()`, `notify()`, `notifyAll()` | Sincronizacion de hilos | NO (usar java.util.concurrent) |

### Sobreescribir toString()

```java
public class Producto {
    private String nombre;
    private double precio;

    @Override
    public String toString() {
        return "Producto{nombre='%s', precio=%.2f}".formatted(nombre, precio);
    }
}

// Sin sobreescribir: Producto@7852e922 (poco util)
// Con sobreescribir: Producto{nombre='Laptop', precio=999.99}
```

### Sobreescribir equals() y hashCode()

```java
public class Cliente {
    private String id;
    private String nombre;

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;                       // Misma referencia
        if (o == null || getClass() != o.getClass()) return false; // Tipo diferente
        Cliente cliente = (Cliente) o;
        return Objects.equals(id, cliente.id);            // Igualdad por ID
    }

    @Override
    public int hashCode() {
        return Objects.hash(id); // Consistente con equals
    }
}
```

### Contrato equals-hashCode

1. Si `a.equals(b)` es `true`, entonces `a.hashCode() == b.hashCode()` **debe** ser `true`.
2. Si `a.hashCode() == b.hashCode()`, `a.equals(b)` **puede** ser `false` (colisiones son permitidas).
3. Si sobreescribes `equals()`, **debes** sobreescribir `hashCode()`.

---

## Jerarquia de clases

### Ejemplo de jerarquia de empleados

```mermaid
classDiagram
    class Object
    class Persona {
        -String nombre
        -String documento
        +getNombreCompleto() String
    }
    class Empleado {
        -String departamento
        -double salarioBase
        +calcularSalario() double
    }
    class Gerente {
        -double bono
        -List~Empleado~ subordinados
        +calcularSalario() double
        +agregarSubordinado(Empleado)
    }
    class Desarrollador {
        -String lenguajePrincipal
        -int horasExtra
        +calcularSalario() double
    }
    class Practicante {
        -int mesesContrato
        +calcularSalario() double
    }

    Object <|-- Persona
    Persona <|-- Empleado
    Empleado <|-- Gerente
    Empleado <|-- Desarrollador
    Empleado <|-- Practicante
```

```java
public class Persona {
    private String nombre;
    private String documento;

    public Persona(String nombre, String documento) {
        this.nombre = nombre;
        this.documento = documento;
    }

    public String getNombreCompleto() {
        return nombre;
    }

    public String getDocumento() { return documento; }
}

public class Empleado extends Persona {
    private String departamento;
    private double salarioBase;

    public Empleado(String nombre, String documento, String departamento, double salarioBase) {
        super(nombre, documento);
        this.departamento = departamento;
        this.salarioBase = salarioBase;
    }

    public double calcularSalario() {
        return salarioBase;
    }

    public String getDepartamento() { return departamento; }
    public double getSalarioBase() { return salarioBase; }
}

public class Gerente extends Empleado {
    private double bono;
    private final List<Empleado> subordinados = new ArrayList<>();

    public Gerente(String nombre, String documento, String departamento,
                   double salarioBase, double bono) {
        super(nombre, documento, departamento, salarioBase);
        this.bono = bono;
    }

    @Override
    public double calcularSalario() {
        return super.calcularSalario() + bono;
    }

    public void agregarSubordinado(Empleado empleado) {
        subordinados.add(empleado);
    }

    public List<Empleado> getSubordinados() {
        return Collections.unmodifiableList(subordinados);
    }
}

public class Desarrollador extends Empleado {
    private String lenguajePrincipal;
    private int horasExtra;
    private static final double PAGO_HORA_EXTRA = 50.0;

    public Desarrollador(String nombre, String documento, String departamento,
                          double salarioBase, String lenguajePrincipal) {
        super(nombre, documento, departamento, salarioBase);
        this.lenguajePrincipal = lenguajePrincipal;
        this.horasExtra = 0;
    }

    public void registrarHorasExtra(int horas) {
        if (horas < 0) throw new IllegalArgumentException("Horas no pueden ser negativas");
        this.horasExtra += horas;
    }

    @Override
    public double calcularSalario() {
        return super.calcularSalario() + (horasExtra * PAGO_HORA_EXTRA);
    }
}
```

---

## Herencia y constructores

### Cadena de constructores

Cuando creas una instancia de una subclase, la cadena de constructores se ejecuta desde `Object` hacia abajo:

```java
public class A {
    public A() {
        System.out.println("Constructor de A");
    }
}

public class B extends A {
    public B() {
        // super() se inserta automaticamente aqui
        System.out.println("Constructor de B");
    }
}

public class C extends B {
    public C() {
        // super() se inserta automaticamente aqui
        System.out.println("Constructor de C");
    }
}

// new C() imprime:
// Constructor de A
// Constructor de B
// Constructor de C
```

### Error clasico: la superclase no tiene constructor sin argumentos

```java
public class Animal {
    private String especie;

    // Solo tiene este constructor, no hay constructor sin argumentos
    public Animal(String especie) {
        this.especie = especie;
    }
}

public class Gato extends Animal {
    // ERROR DE COMPILACION: no hay constructor sin argumentos en Animal
    // Java intenta insertar super() pero no existe Animal()
    public Gato() {
        // super(); // Error: no existe Animal()
    }

    // SOLUCION: llamar al constructor disponible
    public Gato() {
        super("Felino"); // Correcto
    }
}
```

---

## La palabra clave final en herencia

### Clase final: no se puede heredar

```java
public final class StringHelper {
    // Nadie puede hacer: class MiHelper extends StringHelper
    public static String capitalizar(String texto) {
        if (texto == null || texto.isEmpty()) return texto;
        return texto.substring(0, 1).toUpperCase() + texto.substring(1);
    }
}
```

### Metodo final: no se puede sobreescribir

```java
public class Transaccion {
    // Este metodo no puede ser sobreescrito por las subclases
    public final void ejecutar() {
        validar();
        procesar();
        registrar();
    }

    protected void validar() { /* logica por defecto */ }
    protected void procesar() { /* logica por defecto */ }
    protected void registrar() { /* logica por defecto */ }
}

public class TransferenciaInterna extends Transaccion {
    // @Override public void ejecutar() {} // ERROR: no se puede sobreescribir

    @Override
    protected void validar() { /* logica especifica */ } // OK
}
```

---

## Composicion vs Herencia

"Prefer composition over inheritance" es un principio clave de diseno. La herencia crea acoplamiento fuerte; la composicion es mas flexible.

### Cuando usar herencia

- Relacion genuina **"es un"**: un Gato **es un** Animal.
- La subclase es una **especializacion** real de la superclase.
- Quieres aprovechar el **polimorfismo**.

### Cuando usar composicion

- Relacion **"tiene un"**: un Coche **tiene un** Motor.
- Solo necesitas **reutilizar funcionalidad**, no establecer un tipo.
- La relacion puede cambiar en runtime.

```java
// MAL: Herencia para reutilizar codigo
public class Pila extends ArrayList<String> {
    // Problema: Pila hereda add(), remove(), get(index)... que no tienen sentido
    public void push(String item) { add(item); }
    public String pop() { return remove(size() - 1); }
}

// BIEN: Composicion
public class Pila {
    private final List<String> elementos = new ArrayList<>();

    public void push(String item) {
        elementos.add(item);
    }

    public String pop() {
        if (elementos.isEmpty()) throw new EmptyStackException();
        return elementos.remove(elementos.size() - 1);
    }

    public boolean estaVacia() {
        return elementos.isEmpty();
    }

    public int tamano() {
        return elementos.size();
    }
}
```

### Tabla comparativa

| Aspecto | Herencia | Composicion |
|---------|----------|-------------|
| Relacion | "es un" | "tiene un" |
| Acoplamiento | Fuerte (compile-time) | Debil (runtime) |
| Flexibilidad | Fija | Puede cambiar en runtime |
| Reutilizacion | Automatica (hereda todo) | Selectiva (delegacion) |
| Encapsulamiento | Se rompe parcialmente | Se mantiene |
| Testing | Mas dificil | Mas facil (mocks) |

---

## Ejemplos empresariales con Spring Boot

### Entidad base con herencia JPA

```java
// Clase base para todas las entidades (Mapped Superclass)
@MappedSuperclass
public abstract class EntidadBase {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "fecha_creacion", updatable = false)
    private LocalDateTime fechaCreacion;

    @Column(name = "fecha_actualizacion")
    private LocalDateTime fechaActualizacion;

    @Column(name = "creado_por")
    private String creadoPor;

    @PrePersist
    protected void prePersist() {
        this.fechaCreacion = LocalDateTime.now();
        this.fechaActualizacion = LocalDateTime.now();
    }

    @PreUpdate
    protected void preUpdate() {
        this.fechaActualizacion = LocalDateTime.now();
    }

    // Getters
    public Long getId() { return id; }
    public LocalDateTime getFechaCreacion() { return fechaCreacion; }
    public LocalDateTime getFechaActualizacion() { return fechaActualizacion; }
}

// Entidad concreta que hereda de EntidadBase
@Entity
@Table(name = "productos")
public class Producto extends EntidadBase {

    @Column(nullable = false)
    private String nombre;

    @Column(nullable = false)
    private BigDecimal precio;

    protected Producto() {}

    public Producto(String nombre, BigDecimal precio) {
        this.nombre = nombre;
        this.precio = precio;
    }

    // Getters y setters
    public String getNombre() { return nombre; }
    public BigDecimal getPrecio() { return precio; }
}
```

### Herencia JPA con estrategias

```java
// Estrategia SINGLE_TABLE: todas las subclases en una tabla
@Entity
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)
@DiscriminatorColumn(name = "tipo_pago", discriminatorType = DiscriminatorType.STRING)
public abstract class Pago extends EntidadBase {

    @Column(nullable = false)
    private BigDecimal monto;

    @Column(nullable = false)
    private LocalDateTime fecha;

    protected Pago() {}

    public Pago(BigDecimal monto) {
        this.monto = monto;
        this.fecha = LocalDateTime.now();
    }

    public abstract String obtenerDescripcion();

    public BigDecimal getMonto() { return monto; }
    public LocalDateTime getFecha() { return fecha; }
}

@Entity
@DiscriminatorValue("TARJETA")
public class PagoTarjeta extends Pago {
    private String ultimosDigitos;
    private String tipoTarjeta; // VISA, MASTERCARD

    protected PagoTarjeta() {}

    public PagoTarjeta(BigDecimal monto, String ultimosDigitos, String tipoTarjeta) {
        super(monto);
        this.ultimosDigitos = ultimosDigitos;
        this.tipoTarjeta = tipoTarjeta;
    }

    @Override
    public String obtenerDescripcion() {
        return "Pago con tarjeta %s ****%s".formatted(tipoTarjeta, ultimosDigitos);
    }
}

@Entity
@DiscriminatorValue("TRANSFERENCIA")
public class PagoTransferencia extends Pago {
    private String bancoOrigen;
    private String referencia;

    protected PagoTransferencia() {}

    public PagoTransferencia(BigDecimal monto, String bancoOrigen, String referencia) {
        super(monto);
        this.bancoOrigen = bancoOrigen;
        this.referencia = referencia;
    }

    @Override
    public String obtenerDescripcion() {
        return "Transferencia desde %s (Ref: %s)".formatted(bancoOrigen, referencia);
    }
}
```

### Servicio base con Template Method

```java
// Servicio base generico usando herencia y Template Method
public abstract class CrudServiceBase<T extends EntidadBase, ID> {

    protected abstract JpaRepository<T, ID> getRepository();

    public T buscarPorId(ID id) {
        return getRepository().findById(id)
            .orElseThrow(() -> new EntityNotFoundException("Entidad no encontrada: " + id));
    }

    public List<T> listarTodos() {
        return getRepository().findAll();
    }

    public T guardar(T entidad) {
        validarAntesDeGuardar(entidad); // Hook para subclases
        return getRepository().save(entidad);
    }

    public void eliminar(ID id) {
        T entidad = buscarPorId(id);
        validarAntesDeEliminar(entidad);
        getRepository().delete(entidad);
    }

    // Hooks que las subclases pueden sobreescribir
    protected void validarAntesDeGuardar(T entidad) { }
    protected void validarAntesDeEliminar(T entidad) { }
}

@Service
public class ProductoService extends CrudServiceBase<Producto, Long> {

    private final ProductoRepository productoRepository;

    public ProductoService(ProductoRepository productoRepository) {
        this.productoRepository = productoRepository;
    }

    @Override
    protected JpaRepository<Producto, Long> getRepository() {
        return productoRepository;
    }

    @Override
    protected void validarAntesDeGuardar(Producto producto) {
        if (producto.getPrecio().compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("El precio debe ser mayor a 0");
        }
    }
}
```

---

## Comparaciones y tablas

### extends vs implements

| Aspecto | `extends` (herencia) | `implements` (interfaz) |
|---------|---------------------|------------------------|
| Tipo | Clase hereda de clase | Clase implementa interfaz |
| Cantidad | Solo una superclase | Multiples interfaces |
| Hereda | Campos + metodos + constructores (via super) | Constantes + metodos default/static |
| Relacion | "es un" (fuerte) | "puede hacer" (contractual) |

### Estrategias de herencia JPA

| Estrategia | Tabla(s) | Rendimiento consulta | Integridad | Uso tipico |
|------------|----------|:--------------------:|:----------:|------------|
| `SINGLE_TABLE` | Una | Excelente | Columnas nullable | Pocas subclases, consultas frecuentes |
| `JOINED` | Una por clase | Bueno (JOINs) | Alta | Muchos campos distintos |
| `TABLE_PER_CLASS` | Una por subclase | Malo (UNION) | Alta | Subclases independientes |

---

## Errores comunes

### 1. No llamar a super() cuando es necesario

```java
public class Padre {
    private String nombre;
    public Padre(String nombre) { this.nombre = nombre; }
}

public class Hijo extends Padre {
    // ERROR: Padre no tiene constructor sin argumentos
    public Hijo() {
        // Java intenta insertar super() -> error
    }

    // CORRECTO:
    public Hijo() {
        super("nombre por defecto");
    }
}
```

### 2. Olvidar @Override

```java
public class MiLista extends ArrayList<String> {
    // Sin @Override, este metodo no sobreescribe nada (parametro incorrecto)
    public boolean equals(MiLista otra) { // Deberia ser Object, no MiLista
        return super.equals(otra);
    }
}
```

### 3. Llamar a metodos sobreescribibles desde el constructor

```java
public class Padre {
    public Padre() {
        inicializar(); // Peligro: si la subclase sobreescribe inicializar()
    }

    public void inicializar() {
        System.out.println("Padre inicializado");
    }
}

public class Hijo extends Padre {
    private String dato;

    public Hijo(String dato) {
        super(); // Llama a Padre() -> llama a inicializar() de Hijo
        this.dato = dato; // dato todavia no se ha asignado cuando se llamo inicializar()
    }

    @Override
    public void inicializar() {
        // dato es null aqui porque el constructor de Hijo aun no completo
        System.out.println("Dato: " + dato.toUpperCase()); // NullPointerException
    }
}
```

### 4. Herencia profunda (mas de 3 niveles)

Jerarquias muy profundas son dificiles de mantener. Si tienes mas de 3-4 niveles, probablemente necesitas composicion.

### 5. Herencia solo para reutilizar codigo

```java
// MAL: un Boton no "es una" Lista
public class Boton extends ArrayList<String> {
    // Solo para reutilizar los metodos de ArrayList... incorrecto
}
```

---

## Buenas practicas

1. **Usar `@Override` siempre** que sobreescribas un metodo.
2. **Preferir composicion sobre herencia** cuando solo necesitas reutilizar codigo.
3. **Disenar para la herencia o prohibirla**: documenta como se debe extender tu clase, o hazla `final`.
4. **No llamar metodos sobreescribibles desde constructores**.
5. **Limitar la profundidad de la jerarquia** a 3 niveles maximo.
6. **Sobreescribir `toString()`, `equals()` y `hashCode()`** en clases de dominio.
7. **Usar `protected` en lugar de `public`** para metodos de hook destinados a subclases.
8. **Documentar con Javadoc** los metodos que estan pensados para ser sobreescritos.
9. **Considerar `sealed classes`** (Java 17+) para controlar quien puede extender tu clase.
10. **Usar abstract para clases que no deben instanciarse directamente**.

---

## Preguntas frecuentes en entrevistas

### 1. "Java soporta herencia multiple?"

No para clases (`extends` solo una). Si para interfaces (`implements` multiples). Esto evita el problema del "diamante" de C++. Desde Java 8, los default methods en interfaces introducen una forma limitada de herencia multiple de comportamiento.

### 2. "Que diferencia hay entre sobreescritura (override) y sobrecarga (overload)?"

| Aspecto | Sobreescritura | Sobrecarga |
|---------|---------------|------------|
| Donde | Entre superclase y subclase | Dentro de la misma clase |
| Firma | Misma firma | Diferente firma |
| Binding | Dinamico (runtime) | Estatico (compile-time) |
| Anotacion | `@Override` | Ninguna |

### 3. "Se pueden sobreescribir campos?"

No. Los campos se **ocultan** (shadowing), no se sobreescriben. El campo que se accede depende del tipo de la referencia, no del objeto.

### 4. "Que pasa con la herencia y los metodos privados?"

Los metodos privados NO se heredan. Si la subclase define un metodo con el mismo nombre, es un metodo completamente nuevo, no una sobreescritura.

### 5. "Que es el principio de sustitucion de Liskov (LSP)?"

Una subclase debe poder usarse en cualquier lugar donde se espere la superclase sin alterar el comportamiento correcto del programa. Si `Cuadrado extends Rectangulo` pero cambiar el ancho tambien cambia el alto, se viola LSP.

---

## Ejercicios propuestos

### Nivel basico

1. **Jerarquia de figuras**: Crea `Figura` con un metodo `calcularArea()`. Crea subclases `Circulo`, `Rectangulo` y `Triangulo` que sobreescriban el metodo. Sobreescribe `toString()` en cada una.

2. **Cadena de constructores**: Crea la jerarquia `SerVivo -> Animal -> Mamifero -> Perro`. Cada clase imprime un mensaje en su constructor. Verifica el orden de ejecucion al crear un `Perro`.

### Nivel intermedio

3. **Sistema de empleados**: Implementa la jerarquia `Empleado -> Gerente`, `Empleado -> Desarrollador`, `Empleado -> Vendedor` (con comisiones). Cada tipo calcula su salario de forma diferente. Crea una lista de empleados y calcula la nomina total.

4. **Equals y hashCode**: Implementa `equals()` y `hashCode()` en una clase `Estudiante` (por numero de matricula). Verifica que funciona correctamente con `HashSet` y `HashMap`.

### Nivel avanzado

5. **Template Method**: Implementa un `ReporteGenerator` abstracto con el metodo template `generar()` que llame a `obtenerDatos()`, `formatear()` y `exportar()`. Crea subclases `ReportePDF`, `ReporteCSV` y `ReporteExcel`.

6. **Composicion vs Herencia**: Refactoriza una jerarquia de `Vehiculo -> VehiculoElectrico -> VehiculoHibridoElectrico` usando composicion con interfaces `Motor`, `MotorElectrico`, `MotorCombustion`.

---

## Checklist final

- [ ] Entiendo la relacion "es un" y cuando aplicar herencia
- [ ] Se usar `extends` y `super` correctamente
- [ ] Siempre uso `@Override` al sobreescribir metodos
- [ ] Conozco las reglas de la sobreescritura (acceso, tipo retorno, excepciones)
- [ ] Sobreescribo `toString()`, `equals()` y `hashCode()` cuando es necesario
- [ ] Entiendo el contrato equals-hashCode
- [ ] Conozco el orden de ejecucion de constructores en jerarquias
- [ ] Se cuando usar herencia vs composicion
- [ ] Puedo explicar por que Java no soporta herencia multiple de clases
- [ ] Conozco las estrategias de herencia en JPA

---

## Enlaces oficiales

- [Inheritance - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/java/IandI/subclasses.html)
- [Overriding and Hiding Methods](https://docs.oracle.com/javase/tutorial/java/IandI/override.html)
- [The Object Class](https://docs.oracle.com/javase/tutorial/java/IandI/objectclass.html)
- [Java Language Specification - Inheritance](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.4.8)
- [Effective Java, Item 18: Favor composition over inheritance](https://www.oreilly.com/library/view/effective-java/9780134686097/)
- [Effective Java, Item 10: Obey the general contract when overriding equals](https://www.oreilly.com/library/view/effective-java/9780134686097/)
