# 01 - Principios SOLID

## Que es SOLID?

SOLID es un acronimo de cinco principios de diseno orientado a objetos formulados por
Robert C. Martin (Uncle Bob). Estos principios guian la creacion de software mantenible,
flexible y escalable.

## Los 5 Principios

```mermaid
graph TD
    S[S - Single Responsibility] --> O[O - Open/Closed]
    O --> L[L - Liskov Substitution]
    L --> I[I - Interface Segregation]
    I --> D[D - Dependency Inversion]

    style S fill:#f44336,color:#fff
    style O fill:#FF9800,color:#fff
    style L fill:#4CAF50,color:#fff
    style I fill:#2196F3,color:#fff
    style D fill:#9C27B0,color:#fff
```

---

## S - Single Responsibility Principle (SRP)

> "Una clase debe tener una sola razon para cambiar."

### Ejemplo Incorrecto

```java
// MALO: Esta clase tiene MULTIPLES responsabilidades
// 1. Maneja datos del empleado
// 2. Calcula salario
// 3. Genera reportes
// 4. Guarda en base de datos
public class Empleado {
    private String nombre;
    private double salarioBase;

    // Responsabilidad 1: Calcular salario (logica de negocio)
    public double calcularSalario() {
        return salarioBase + calcularBonos() - calcularDeducciones();
    }

    // Responsabilidad 2: Generar reporte (presentacion)
    public String generarReporteHTML() {
        return "<html><body>" + nombre + ": " + calcularSalario() + "</body></html>";
    }

    // Responsabilidad 3: Guardar en BD (persistencia)
    public void guardarEnBaseDeDatos() {
        // SQL directo en la entidad - terrible
        Connection conn = DriverManager.getConnection("...");
        // ...
    }
}
```

### Ejemplo Correcto

```java
// BIEN: Cada clase tiene UNA sola responsabilidad

// Responsabilidad: Representar datos del empleado
public record Empleado(
    Long id,
    String nombre,
    String departamento,
    BigDecimal salarioBase
) {}

// Responsabilidad: Calcular salarios
public class CalculadoraSalario {
    public BigDecimal calcularSalarioNeto(Empleado empleado) {
        BigDecimal bruto = empleado.salarioBase();
        BigDecimal bonos = calcularBonos(empleado);
        BigDecimal deducciones = calcularDeducciones(bruto);
        return bruto.add(bonos).subtract(deducciones);
    }

    private BigDecimal calcularBonos(Empleado empleado) {
        // Logica de bonos
        return empleado.salarioBase().multiply(new BigDecimal("0.10"));
    }

    private BigDecimal calcularDeducciones(BigDecimal bruto) {
        // Logica de deducciones
        return bruto.multiply(new BigDecimal("0.08"));
    }
}

// Responsabilidad: Generar reportes
public class ReporteEmpleadoService {
    private final CalculadoraSalario calculadora;

    public ReporteEmpleadoService(CalculadoraSalario calculadora) {
        this.calculadora = calculadora;
    }

    public String generarReporte(Empleado empleado, FormatoReporte formato) {
        BigDecimal salario = calculadora.calcularSalarioNeto(empleado);
        return switch (formato) {
            case HTML -> "<html><body>" + empleado.nombre() + ": " + salario + "</body></html>";
            case CSV -> empleado.nombre() + "," + salario;
            case JSON -> """
                {"nombre": "%s", "salario": %s}
                """.formatted(empleado.nombre(), salario);
        };
    }
}

// Responsabilidad: Persistencia
@Repository
public interface EmpleadoRepository extends JpaRepository<EmpleadoEntity, Long> {
}
```

---

## O - Open/Closed Principle (OCP)

> "Las entidades de software deben estar abiertas para extension, pero cerradas para modificacion."

### Ejemplo Incorrecto

```java
// MALO: Cada nuevo tipo de descuento requiere MODIFICAR esta clase
public class CalculadoraDescuento {

    public BigDecimal calcularDescuento(Pedido pedido, String tipoDescuento) {
        // Cada nuevo tipo = modificar este metodo (viola OCP)
        return switch (tipoDescuento) {
            case "PORCENTAJE" -> pedido.getTotal().multiply(new BigDecimal("0.10"));
            case "MONTO_FIJO" -> new BigDecimal("5000");
            case "CLIENTE_VIP" -> pedido.getTotal().multiply(new BigDecimal("0.20"));
            // Para agregar un nuevo tipo hay que modificar esta clase
            default -> BigDecimal.ZERO;
        };
    }
}
```

### Ejemplo Correcto

```java
// BIEN: Abierto para extension (nuevas estrategias), cerrado para modificacion

// Interfaz sealed para limitar las implementaciones conocidas
public sealed interface EstrategiaDescuento permits
        DescuentoPorcentaje, DescuentoMontoFijo, DescuentoVIP, DescuentoTemporada {

    BigDecimal calcular(Pedido pedido);
}

// Cada estrategia es una clase independiente
public record DescuentoPorcentaje(BigDecimal porcentaje) implements EstrategiaDescuento {
    @Override
    public BigDecimal calcular(Pedido pedido) {
        return pedido.getTotal().multiply(porcentaje);
    }
}

public record DescuentoMontoFijo(BigDecimal monto) implements EstrategiaDescuento {
    @Override
    public BigDecimal calcular(Pedido pedido) {
        // No puede ser mayor al total
        return monto.min(pedido.getTotal());
    }
}

// Para agregar un nuevo descuento: crear NUEVA clase, sin modificar las existentes
public record DescuentoTemporada(
    BigDecimal porcentaje,
    LocalDate inicio,
    LocalDate fin
) implements EstrategiaDescuento {
    @Override
    public BigDecimal calcular(Pedido pedido) {
        LocalDate hoy = LocalDate.now();
        if (hoy.isAfter(inicio) && hoy.isBefore(fin)) {
            return pedido.getTotal().multiply(porcentaje);
        }
        return BigDecimal.ZERO;
    }
}

// La calculadora NO cambia al agregar nuevos descuentos
public class CalculadoraDescuento {
    public BigDecimal calcular(Pedido pedido, EstrategiaDescuento estrategia) {
        return estrategia.calcular(pedido);
    }
}
```

---

## L - Liskov Substitution Principle (LSP)

> "Los objetos de una clase derivada deben poder sustituir a los de la clase base sin alterar
> el comportamiento correcto del programa."

### Ejemplo Incorrecto

```java
// MALO: Cuadrado hereda de Rectangulo pero VIOLA el contrato
public class Rectangulo {
    protected int ancho;
    protected int alto;

    public void setAncho(int ancho) { this.ancho = ancho; }
    public void setAlto(int alto) { this.alto = alto; }
    public int area() { return ancho * alto; }
}

public class Cuadrado extends Rectangulo {
    // Viola LSP: cambiar ancho tambien cambia alto
    @Override
    public void setAncho(int ancho) {
        this.ancho = ancho;
        this.alto = ancho; // Efecto secundario inesperado
    }

    @Override
    public void setAlto(int alto) {
        this.alto = alto;
        this.ancho = alto; // Efecto secundario inesperado
    }
}

// Este codigo falla con Cuadrado pero funciona con Rectangulo
void testArea(Rectangulo r) {
    r.setAncho(5);
    r.setAlto(4);
    assert r.area() == 20; // FALLA con Cuadrado (retorna 16)
}
```

### Ejemplo Correcto

```java
// BIEN: Usar interfaces y composicion en lugar de herencia rota

// Interfaz comun que ambos pueden cumplir correctamente
public sealed interface Forma permits Rectangulo, Cuadrado, Circulo {
    double area();
    double perimetro();
}

public record Rectangulo(double ancho, double alto) implements Forma {
    public Rectangulo {
        if (ancho <= 0 || alto <= 0) throw new IllegalArgumentException("Dimensiones deben ser positivas");
    }

    @Override
    public double area() { return ancho * alto; }

    @Override
    public double perimetro() { return 2 * (ancho + alto); }
}

public record Cuadrado(double lado) implements Forma {
    public Cuadrado {
        if (lado <= 0) throw new IllegalArgumentException("El lado debe ser positivo");
    }

    @Override
    public double area() { return lado * lado; }

    @Override
    public double perimetro() { return 4 * lado; }
}

// Cualquier Forma puede usarse sin problemas - LSP cumplido
void imprimirInfo(Forma forma) {
    System.out.println("Area: " + forma.area());
    System.out.println("Perimetro: " + forma.perimetro());
}
```

---

## I - Interface Segregation Principle (ISP)

> "Los clientes no deben estar forzados a depender de interfaces que no utilizan."

### Ejemplo Incorrecto

```java
// MALO: Interfaz "gorda" que obliga a implementar metodos innecesarios
public interface Trabajador {
    void trabajar();
    void comer();
    void dormir();
    void reportar();
    void programar();
    void disenar();
    void testear();
}

// Un robot no come ni duerme pero esta obligado a implementar todo
public class Robot implements Trabajador {
    @Override public void trabajar() { /* implementado */ }
    @Override public void comer() { /* No aplica! */ throw new UnsupportedOperationException(); }
    @Override public void dormir() { /* No aplica! */ throw new UnsupportedOperationException(); }
    @Override public void reportar() { /* implementado */ }
    @Override public void programar() { /* implementado */ }
    @Override public void disenar() { /* No aplica! */ throw new UnsupportedOperationException(); }
    @Override public void testear() { /* implementado */ }
}
```

### Ejemplo Correcto

```java
// BIEN: Interfaces pequenas y especificas

// Interfaces segregadas por responsabilidad
public interface Trabajable {
    void trabajar();
    void reportar();
}

public interface NecesidadesHumanas {
    void comer();
    void dormir();
}

public interface Programable {
    void programar();
    void testear();
}

public interface Disenable {
    void disenar();
}

// Cada clase implementa SOLO lo que necesita
public class Desarrollador implements Trabajable, NecesidadesHumanas, Programable {
    @Override public void trabajar() { programar(); }
    @Override public void reportar() { /* daily standup */ }
    @Override public void comer() { /* almuerzo */ }
    @Override public void dormir() { /* descansar */ }
    @Override public void programar() { /* codigo */ }
    @Override public void testear() { /* tests */ }
}

public class Robot implements Trabajable, Programable {
    @Override public void trabajar() { programar(); }
    @Override public void reportar() { /* logs */ }
    @Override public void programar() { /* AI coding */ }
    @Override public void testear() { /* automated tests */ }
    // No necesita comer, dormir ni disenar
}
```

---

## D - Dependency Inversion Principle (DIP)

> "Los modulos de alto nivel no deben depender de modulos de bajo nivel.
> Ambos deben depender de abstracciones."

### Ejemplo Incorrecto

```java
// MALO: La clase de alto nivel depende directamente de la de bajo nivel
public class PedidoService {

    // Dependencia DIRECTA de la implementacion concreta
    private final MySQLPedidoRepository repository = new MySQLPedidoRepository();

    // Dependencia DIRECTA del servicio de email concreto
    private final GmailNotificador notificador = new GmailNotificador();

    public void crearPedido(Pedido pedido) {
        repository.guardar(pedido);     // Acoplado a MySQL
        notificador.enviar(pedido);     // Acoplado a Gmail
    }
}
```

### Ejemplo Correcto

```java
// BIEN: Depender de abstracciones, no de implementaciones

// Abstraccion (interfaz)
public interface PedidoRepository {
    Pedido guardar(Pedido pedido);
    Optional<Pedido> buscarPorId(Long id);
}

public interface Notificador {
    void enviar(String destinatario, String mensaje);
}

// Alto nivel depende de ABSTRACCIONES
@Service
public class PedidoService {

    private final PedidoRepository repository;  // Interfaz, no implementacion
    private final Notificador notificador;       // Interfaz, no implementacion

    // Spring inyecta la implementacion concreta via constructor
    public PedidoService(PedidoRepository repository, Notificador notificador) {
        this.repository = repository;
        this.notificador = notificador;
    }

    public Pedido crearPedido(Pedido pedido) {
        Pedido guardado = repository.guardar(pedido);
        notificador.enviar(pedido.getClienteEmail(), "Pedido creado: " + guardado.getId());
        return guardado;
    }
}

// Implementaciones concretas (bajo nivel) tambien dependen de la abstraccion
@Repository
public class PostgresPedidoRepository implements PedidoRepository {
    // Implementacion con PostgreSQL
    @Override
    public Pedido guardar(Pedido pedido) { /* JPA save */ return pedido; }

    @Override
    public Optional<Pedido> buscarPorId(Long id) { /* JPA findById */ return Optional.empty(); }
}

@Component
@Profile("produccion") // Solo se activa en produccion
public class SESNotificador implements Notificador {
    @Override
    public void enviar(String destinatario, String mensaje) {
        // Implementacion con Amazon SES
    }
}

@Component
@Profile("desarrollo") // Solo en desarrollo
public class ConsoleNotificador implements Notificador {
    @Override
    public void enviar(String destinatario, String mensaje) {
        System.out.println("NOTIFICACION a " + destinatario + ": " + mensaje);
    }
}
```

## Resumen Visual de SOLID

| Principio | Pregunta Clave | Senal de Violacion |
|-----------|---------------|-------------------|
| **S**RP | Tiene mas de una razon para cambiar? | Clase con muchos metodos no relacionados |
| **O**CP | Debo modificar codigo existente para agregar funcionalidad? | Switch/if largos que crecen |
| **L**SP | Puedo sustituir la subclase sin romper nada? | `UnsupportedOperationException` |
| **I**SP | Implemento metodos que no necesito? | Metodos vacios o que lanzan excepciones |
| **D**IP | Dependo de clases concretas? | `new ConcreteClass()` dentro de servicios |

## Errores Comunes

1. **Aplicar SOLID dogmaticamente** - No crear 100 clases para un CRUD simple
2. **SRP extremo** - Una clase con un solo metodo no siempre es correcto
3. **Abstracciones prematuras** - No crear interfaces para una sola implementacion (a menos que sea para testing)
4. **Confundir DIP con DI** - DIP es un principio, DI es una tecnica

## Ejercicios

1. Identificar violaciones SOLID en un proyecto existente
2. Refactorizar una clase "Dios" aplicando SRP
3. Implementar un sistema de notificaciones con OCP (email, SMS, push)
4. Crear tests que verifiquen LSP en una jerarquia de clases

## Links

- [SOLID Principles - Uncle Bob](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)
- [SOLID en Spring](https://www.baeldung.com/solid-principles)
