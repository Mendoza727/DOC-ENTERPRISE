# 05 - Abstraccion en Java

## Tabla de contenidos

- [Introduccion](#introduccion)
- [Que es la abstraccion](#que-es-la-abstraccion)
- [Clases abstractas](#clases-abstractas)
- [Metodos abstractos](#metodos-abstractos)
- [Template Method Pattern](#template-method-pattern)
- [Clases abstractas vs Interfaces](#clases-abstractas-vs-interfaces)
- [Cuando usar clases abstractas](#cuando-usar-clases-abstractas)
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

La abstraccion es el cuarto pilar de la POO. Consiste en **ocultar la complejidad** y exponer solo los aspectos esenciales de un objeto. Mientras que el encapsulamiento oculta los **datos internos**, la abstraccion oculta la **complejidad de la implementacion**. En Java, la abstraccion se logra mediante **clases abstractas** e **interfaces**.

---

## Que es la abstraccion

La abstraccion nos permite trabajar con conceptos de alto nivel sin preocuparnos por los detalles de bajo nivel. Es como usar un control remoto: presionas "Encender" sin saber como funciona internamente el televisor.

```mermaid
flowchart TB
    A[Abstraccion en Java]
    A --> B[Clases Abstractas]
    A --> C[Interfaces]
    B --> D["Pueden tener estado (campos)"]
    B --> E[Pueden tener metodos concretos]
    B --> F[Pueden tener metodos abstractos]
    C --> G["Solo constantes (campos)"]
    C --> H[Metodos default y static]
    C --> I[Metodos abstractos]
```

### Niveles de abstraccion

| Nivel | Mecanismo | Que oculta | Ejemplo |
|-------|-----------|------------|---------|
| Bajo | Encapsulamiento | Datos internos | `private double saldo` |
| Medio | Clases abstractas | Implementacion parcial | `abstract class Vehiculo` |
| Alto | Interfaces | Toda la implementacion | `interface Pagable` |

---

## Clases abstractas

Una clase abstracta es una clase que **no puede ser instanciada directamente**. Sirve como plantilla base para subclases que deben completar la implementacion.

### Caracteristicas

1. Se declara con la palabra clave `abstract`.
2. **No se puede instanciar** con `new`.
3. Puede tener **constructores** (los usan las subclases con `super()`).
4. Puede tener **campos de instancia** y **campos estaticos**.
5. Puede tener **metodos concretos** (con cuerpo) y **metodos abstractos** (sin cuerpo).
6. Una subclase debe **implementar todos los metodos abstractos** o ser declarada abstracta tambien.

```java
public abstract class Vehiculo {
    // Campos de instancia (como cualquier clase)
    private String marca;
    private String modelo;
    private int anio;
    protected int velocidad;

    // Constructor (usado por subclases)
    public Vehiculo(String marca, String modelo, int anio) {
        this.marca = marca;
        this.modelo = modelo;
        this.anio = anio;
        this.velocidad = 0;
    }

    // Metodo concreto: implementacion compartida
    public String getInfo() {
        return "%s %s (%d)".formatted(marca, modelo, anio);
    }

    // Metodo concreto con logica comun
    public void acelerar(int incremento) {
        if (incremento < 0) throw new IllegalArgumentException("Incremento debe ser positivo");
        this.velocidad = Math.min(velocidad + incremento, getVelocidadMaxima());
    }

    // Metodo abstracto: cada subclase define su propia velocidad maxima
    public abstract int getVelocidadMaxima();

    // Metodo abstracto: cada tipo de vehiculo tiene un sonido diferente
    public abstract String getSonidoMotor();

    // Metodo abstracto: calculo de consumo depende del tipo
    public abstract double calcularConsumo(double distanciaKm);

    // Getters
    public String getMarca() { return marca; }
    public String getModelo() { return modelo; }
    public int getVelocidad() { return velocidad; }
}
```

```java
public class Coche extends Vehiculo {
    private int numPuertas;
    private double litrosTanque;

    public Coche(String marca, String modelo, int anio, int numPuertas) {
        super(marca, modelo, anio);
        this.numPuertas = numPuertas;
        this.litrosTanque = 50.0;
    }

    @Override
    public int getVelocidadMaxima() {
        return 220;
    }

    @Override
    public String getSonidoMotor() {
        return "Vroom vroom";
    }

    @Override
    public double calcularConsumo(double distanciaKm) {
        return distanciaKm * 0.07; // 7 litros por 100 km
    }
}

public class Moto extends Vehiculo {
    private int cilindrada;

    public Moto(String marca, String modelo, int anio, int cilindrada) {
        super(marca, modelo, anio);
        this.cilindrada = cilindrada;
    }

    @Override
    public int getVelocidadMaxima() {
        return cilindrada > 600 ? 280 : 180;
    }

    @Override
    public String getSonidoMotor() {
        return cilindrada > 600 ? "ROAAAR" : "Brrr";
    }

    @Override
    public double calcularConsumo(double distanciaKm) {
        return distanciaKm * 0.04; // 4 litros por 100 km
    }
}
```

```java
// Uso
public class Main {
    public static void main(String[] args) {
        // Vehiculo v = new Vehiculo(...); // ERROR: no se puede instanciar una clase abstracta

        Vehiculo coche = new Coche("Toyota", "Corolla", 2024, 4);
        Vehiculo moto = new Moto("Yamaha", "R6", 2024, 600);

        List<Vehiculo> flota = List.of(coche, moto);

        for (Vehiculo v : flota) {
            System.out.println(v.getInfo());
            System.out.println("Velocidad max: " + v.getVelocidadMaxima());
            System.out.println("Motor: " + v.getSonidoMotor());
            System.out.println("Consumo 100km: " + v.calcularConsumo(100) + "L");
            System.out.println("---");
        }
    }
}
```

---

## Metodos abstractos

Un metodo abstracto es una declaracion de metodo **sin cuerpo**. Obliga a las subclases concretas a proporcionar la implementacion.

### Reglas

1. Se declara con `abstract` y termina en `;` (sin llaves).
2. Solo puede existir dentro de una **clase abstracta** o una **interfaz**.
3. No puede ser `final` (debe ser sobreescribible).
4. No puede ser `static` (pertenece a instancias).
5. No puede ser `private` (debe ser visible para las subclases).
6. Puede tener cualquier tipo de retorno y parametros.

```java
public abstract class Notificacion {
    private String destinatario;
    private String mensaje;
    private LocalDateTime fechaCreacion;

    public Notificacion(String destinatario, String mensaje) {
        this.destinatario = destinatario;
        this.mensaje = mensaje;
        this.fechaCreacion = LocalDateTime.now();
    }

    // Metodo abstracto: cada canal implementa su propia logica de envio
    public abstract void enviar();

    // Metodo abstracto: cada canal tiene su propio formato
    protected abstract String formatearMensaje();

    // Metodo concreto: logica comun a todas las notificaciones
    public final void procesarYEnviar() {
        validar();
        String mensajeFormateado = formatearMensaje();
        System.out.println("Enviando: " + mensajeFormateado);
        enviar();
        registrarEnvio();
    }

    private void validar() {
        if (destinatario == null || destinatario.isBlank()) {
            throw new IllegalStateException("Destinatario requerido");
        }
    }

    private void registrarEnvio() {
        System.out.println("Notificacion registrada a las " + fechaCreacion);
    }

    // Getters
    protected String getDestinatario() { return destinatario; }
    protected String getMensaje() { return mensaje; }
}

public class NotificacionEmail extends Notificacion {
    private String asunto;

    public NotificacionEmail(String email, String asunto, String mensaje) {
        super(email, mensaje);
        this.asunto = asunto;
    }

    @Override
    public void enviar() {
        System.out.println("Enviando email a " + getDestinatario());
        // Logica real de envio de email
    }

    @Override
    protected String formatearMensaje() {
        return "Asunto: %s\n\n%s".formatted(asunto, getMensaje());
    }
}

public class NotificacionSMS extends Notificacion {

    public NotificacionSMS(String telefono, String mensaje) {
        super(telefono, mensaje);
    }

    @Override
    public void enviar() {
        System.out.println("Enviando SMS a " + getDestinatario());
    }

    @Override
    protected String formatearMensaje() {
        String msg = getMensaje();
        return msg.length() > 160 ? msg.substring(0, 157) + "..." : msg;
    }
}
```

---

## Template Method Pattern

El patron **Template Method** es el uso mas clasico de clases abstractas. Define el esqueleto de un algoritmo en la superclase, delegando ciertos pasos a las subclases.

```mermaid
sequenceDiagram
    participant Cliente
    participant ClaseAbstracta
    participant SubclaseConcreta

    Cliente->>ClaseAbstracta: ejecutar()
    ClaseAbstracta->>ClaseAbstracta: paso1() [concreto]
    ClaseAbstracta->>SubclaseConcreta: paso2() [abstracto]
    SubclaseConcreta-->>ClaseAbstracta: implementacion especifica
    ClaseAbstracta->>ClaseAbstracta: paso3() [concreto]
    ClaseAbstracta->>SubclaseConcreta: paso4() [hook]
    SubclaseConcreta-->>ClaseAbstracta: implementacion opcional
    ClaseAbstracta-->>Cliente: resultado
```

```java
public abstract class GeneradorReporte {

    // Template Method: define el algoritmo (final para que no se sobreescriba)
    public final String generar() {
        String datos = obtenerDatos();
        String datosFormateados = formatearDatos(datos);
        String encabezado = crearEncabezado();
        String pie = crearPie();
        String reporte = encabezado + "\n" + datosFormateados + "\n" + pie;
        exportar(reporte);
        return reporte;
    }

    // Metodos abstractos: las subclases DEBEN implementarlos
    protected abstract String obtenerDatos();
    protected abstract String formatearDatos(String datos);
    protected abstract void exportar(String reporte);

    // Hooks: las subclases PUEDEN sobreescribirlos (opcional)
    protected String crearEncabezado() {
        return "=== REPORTE ===";
    }

    protected String crearPie() {
        return "=== FIN ===";
    }
}

public class ReporteCSV extends GeneradorReporte {

    @Override
    protected String obtenerDatos() {
        return "nombre,precio,stock\nLaptop,999,10\nMouse,29,100";
    }

    @Override
    protected String formatearDatos(String datos) {
        return datos; // CSV ya esta formateado
    }

    @Override
    protected void exportar(String reporte) {
        System.out.println("Guardando en archivo .csv");
    }

    @Override
    protected String crearEncabezado() {
        return "# Reporte CSV generado el " + LocalDate.now();
    }
}

public class ReporteHTML extends GeneradorReporte {

    @Override
    protected String obtenerDatos() {
        return "Laptop:999:10|Mouse:29:100";
    }

    @Override
    protected String formatearDatos(String datos) {
        StringBuilder html = new StringBuilder("<table>");
        for (String fila : datos.split("\\|")) {
            html.append("<tr>");
            for (String celda : fila.split(":")) {
                html.append("<td>").append(celda).append("</td>");
            }
            html.append("</tr>");
        }
        html.append("</table>");
        return html.toString();
    }

    @Override
    protected void exportar(String reporte) {
        System.out.println("Guardando en archivo .html");
    }
}
```

---

## Clases abstractas vs Interfaces

Esta es una de las preguntas mas frecuentes en entrevistas.

### Tabla comparativa detallada

| Aspecto | Clase abstracta | Interfaz |
|---------|----------------|----------|
| Instanciacion | No | No |
| Constructores | Si | No |
| Campos de instancia | Si | No (solo constantes `static final`) |
| Metodos abstractos | Si | Si (por defecto) |
| Metodos concretos | Si | Si (con `default`, desde Java 8) |
| Metodos estaticos | Si | Si (desde Java 8) |
| Metodos privados | Si | Si (desde Java 9) |
| Herencia multiple | No (`extends` una sola) | Si (`implements` multiples) |
| Modificadores de acceso | Todos | `public` (implicito en metodos) |
| Estado mutable | Si | No |
| Relacion | "es un" (fuerte) | "puede hacer" (contractual) |
| Velocidad evolucion | Rompe compatibilidad | `default` mantiene compatibilidad |

### Diagrama de decision

```mermaid
flowchart TD
    A{Necesitas estado mutable?}
    A -->|Si| B[Clase abstracta]
    A -->|No| C{Necesitas herencia multiple?}
    C -->|Si| D[Interfaz]
    C -->|No| E{Es una relacion es-un fuerte?}
    E -->|Si| B
    E -->|No| F{Es un contrato de comportamiento?}
    F -->|Si| D
    F -->|No| G{Necesitas constructores?}
    G -->|Si| B
    G -->|No| D
```

### Cuando usar cada uno

**Usa clase abstracta cuando:**
- Las subclases comparten **estado** (campos de instancia).
- Quieres proporcionar una **implementacion base** significativa.
- Existe una relacion fuerte **"es un"**.
- Necesitas **constructores** para inicializar estado compartido.
- Quieres usar el patron **Template Method**.

**Usa interfaz cuando:**
- Solo defines un **contrato** de comportamiento.
- Necesitas **herencia multiple** (una clase puede implementar varias).
- Las clases que implementan no tienen relacion jerarquica.
- Quieres lograr **bajo acoplamiento**.
- El contrato puede evolucionar con **default methods**.

---

## Cuando usar clases abstractas

### Ventajas

- Comparten **estado y comportamiento** entre subclases.
- Los constructores garantizan una **inicializacion correcta**.
- Pueden tener campos `protected` accesibles por las subclases.
- Ideal para el patron **Template Method**.
- Mas control sobre la jerarquia.

### Desventajas

- **Herencia simple**: una clase solo puede extender una clase abstracta.
- **Acoplamiento fuerte**: los cambios en la clase abstracta afectan a todas las subclases.
- **Rigidez**: la jerarquia es dificil de cambiar una vez establecida.

---

## Ejemplos empresariales con Spring Boot

### Repositorio abstracto con logica comun

```java
public abstract class AbstractAuditableRepository<T extends EntidadBase> {

    protected abstract JpaRepository<T, Long> getJpaRepository();
    protected abstract String getNombreEntidad();

    public T guardar(T entidad) {
        validarEntidad(entidad);
        T guardada = getJpaRepository().save(entidad);
        registrarAuditoria("GUARDAR", guardada.getId());
        return guardada;
    }

    public T buscarPorId(Long id) {
        return getJpaRepository().findById(id)
            .orElseThrow(() -> new EntityNotFoundException(
                "%s con ID %d no encontrado".formatted(getNombreEntidad(), id)
            ));
    }

    public void eliminar(Long id) {
        T entidad = buscarPorId(id);
        validarEliminacion(entidad);
        getJpaRepository().delete(entidad);
        registrarAuditoria("ELIMINAR", id);
    }

    // Metodo concreto comun
    private void registrarAuditoria(String accion, Long id) {
        System.out.println("[AUDIT] %s %s #%d - %s".formatted(
            accion, getNombreEntidad(), id, LocalDateTime.now()));
    }

    // Hook: las subclases pueden agregar validaciones especificas
    protected void validarEntidad(T entidad) { }
    protected void validarEliminacion(T entidad) { }
}

@Repository
public class ProductoRepositoryService extends AbstractAuditableRepository<Producto> {

    private final ProductoJpaRepository jpaRepository;

    public ProductoRepositoryService(ProductoJpaRepository jpaRepository) {
        this.jpaRepository = jpaRepository;
    }

    @Override
    protected JpaRepository<Producto, Long> getJpaRepository() {
        return jpaRepository;
    }

    @Override
    protected String getNombreEntidad() {
        return "Producto";
    }

    @Override
    protected void validarEntidad(Producto producto) {
        if (producto.getPrecio().compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("El precio debe ser mayor que 0");
        }
    }
}
```

### Handler abstracto para eventos

```java
public abstract class AbstractEventHandler<T> {

    private static final Logger log = LoggerFactory.getLogger(AbstractEventHandler.class);

    // Template method
    public final void handle(T evento) {
        log.info("Procesando evento: {}", evento.getClass().getSimpleName());
        try {
            validar(evento);
            procesar(evento);
            postProcesar(evento);
            log.info("Evento procesado exitosamente");
        } catch (Exception e) {
            log.error("Error procesando evento", e);
            manejarError(evento, e);
        }
    }

    protected abstract void validar(T evento);
    protected abstract void procesar(T evento);

    // Hooks opcionales
    protected void postProcesar(T evento) { }
    protected void manejarError(T evento, Exception e) {
        throw new EventProcessingException("Error procesando evento", e);
    }
}

@Component
public class PedidoCreadoHandler extends AbstractEventHandler<PedidoCreadoEvent> {

    private final InventarioService inventarioService;
    private final NotificacionService notificacionService;

    public PedidoCreadoHandler(InventarioService inventarioService,
                                NotificacionService notificacionService) {
        this.inventarioService = inventarioService;
        this.notificacionService = notificacionService;
    }

    @Override
    protected void validar(PedidoCreadoEvent evento) {
        if (evento.getProductos().isEmpty()) {
            throw new IllegalArgumentException("El pedido no tiene productos");
        }
    }

    @Override
    protected void procesar(PedidoCreadoEvent evento) {
        inventarioService.reservarStock(evento.getProductos());
    }

    @Override
    protected void postProcesar(PedidoCreadoEvent evento) {
        notificacionService.enviar(evento.getClienteEmail(),
            "Tu pedido #%s ha sido recibido".formatted(evento.getPedidoId()));
    }
}
```

### Mapper abstracto DTO <-> Entidad

```java
public abstract class AbstractMapper<E, D> {

    public abstract D toDto(E entidad);
    public abstract E toEntity(D dto);

    // Metodo concreto que usa los abstractos
    public List<D> toDtoList(List<E> entidades) {
        if (entidades == null) return List.of();
        return entidades.stream()
            .map(this::toDto)
            .toList();
    }

    public List<E> toEntityList(List<D> dtos) {
        if (dtos == null) return List.of();
        return dtos.stream()
            .map(this::toEntity)
            .toList();
    }
}

@Component
public class ProductoMapper extends AbstractMapper<Producto, ProductoDTO> {

    @Override
    public ProductoDTO toDto(Producto entidad) {
        return new ProductoDTO(
            entidad.getId(),
            entidad.getNombre(),
            entidad.getPrecio(),
            entidad.getStock()
        );
    }

    @Override
    public Producto toEntity(ProductoDTO dto) {
        return new Producto(
            dto.nombre(),
            dto.precio(),
            dto.stock()
        );
    }
}
```

---

## Comparaciones y tablas

### Clase concreta vs Abstracta vs Interfaz

| Caracteristica | Clase concreta | Clase abstracta | Interfaz |
|----------------|:--------------:|:---------------:|:--------:|
| Instanciable | SI | NO | NO |
| Campos instancia | SI | SI | NO |
| Constructores | SI | SI | NO |
| Metodos concretos | SI | SI | SI (default) |
| Metodos abstractos | NO | SI | SI |
| extends | 1 clase | 1 clase | N interfaces |
| implements | N interfaces | N interfaces | - |
| Estado mutable | SI | SI | NO |

### Patron Template Method vs Strategy

| Aspecto | Template Method | Strategy |
|---------|:--------------:|:--------:|
| Mecanismo | Herencia (clase abstracta) | Composicion (interfaz) |
| Variacion | Sobreescritura de pasos | Inyeccion de estrategia |
| Flexibilidad | Compile-time | Runtime |
| Acoplamiento | Alto | Bajo |
| Cuando usar | Algoritmo fijo con pasos variables | Algoritmo intercambiable |

---

## Errores comunes

### 1. Intentar instanciar una clase abstracta

```java
// ERROR DE COMPILACION
Vehiculo v = new Vehiculo("Toyota", "Corolla", 2024);

// CORRECTO: instanciar una subclase concreta
Vehiculo v = new Coche("Toyota", "Corolla", 2024, 4);
```

### 2. No implementar todos los metodos abstractos

```java
public abstract class Animal {
    public abstract void hacerSonido();
    public abstract void moverse();
}

// ERROR: Perro no implementa moverse()
public class Perro extends Animal {
    @Override
    public void hacerSonido() { System.out.println("Guau"); }
    // Falta moverse() -> error de compilacion
}

// SOLUCION 1: implementar todos los metodos
// SOLUCION 2: declarar Perro como abstract tambien
```

### 3. Hacer metodos abstractos private o static

```java
public abstract class Mal {
    // ERROR: abstract y private son incompatibles
    private abstract void metodo1();

    // ERROR: abstract y static son incompatibles
    static abstract void metodo2();

    // ERROR: abstract y final son incompatibles
    final abstract void metodo3();
}
```

### 4. Clase abstracta sin metodos abstractos (code smell)

```java
// Valido pero sospechoso: por que es abstracta si no tiene metodos abstractos?
public abstract class Configuracion {
    private String nombre;

    public String getNombre() { return nombre; }
    public void setNombre(String nombre) { this.nombre = nombre; }
}
// Esto generalmente indica un error de diseno.
// Si solo quieres prevenir instanciacion, usa constructor privado.
```

### 5. Jerarquias abstractas demasiado profundas

```java
// MAL: demasiados niveles
abstract class A { }
abstract class B extends A { }
abstract class C extends B { }
abstract class D extends C { }
class E extends D { } // 4 niveles de herencia -> dificil de mantener

// MEJOR: usar composicion e interfaces
```

---

## Buenas practicas

1. **Preferir interfaces sobre clases abstractas** cuando no necesitas estado compartido.
2. **Usar Template Method** cuando hay un algoritmo fijo con pasos variables.
3. **Marcar el template method como `final`** para evitar que las subclases lo sobreescriban.
4. **Proporcionar implementaciones por defecto** razonables en los hooks.
5. **Documentar los metodos abstractos** con Javadoc explicando que debe hacer la implementacion.
6. **Limitar la profundidad** de la jerarquia abstracta a 2-3 niveles.
7. **No crear clases abstractas "por si acaso"**: solo cuando hay una necesidad real de abstraccion.
8. **Considerar sealed classes** (Java 17+) para restringir quien puede extender tu clase abstracta.
9. **Combinar con interfaces**: una clase abstracta puede implementar interfaces.
10. **Nombrar clases abstractas con prefijo `Abstract`** cuando son bases tecnicas: `AbstractRepository`, `AbstractMapper`.

---

## Preguntas frecuentes en entrevistas

### 1. "Puede una clase abstracta tener constructor?"

Si. Los constructores de una clase abstracta son llamados por las subclases con `super()`. No se pueden usar directamente con `new`, pero son esenciales para inicializar el estado compartido.

### 2. "Puede una clase abstracta tener solo metodos concretos?"

Si, es sintacticamente valido. Esto se hace cuando quieres prevenir la instanciacion directa pero quieres que todas las subclases hereden una implementacion completa. Sin embargo, es un patron poco comun y puede indicar un problema de diseno.

### 3. "Puede una clase abstracta ser final?"

No. `abstract` requiere que la clase sea extendida; `final` lo prohibe. Son mutuamente excluyentes.

### 4. "Puede una clase abstracta implementar interfaces?"

Si. La clase abstracta puede implementar algunos metodos de la interfaz y dejar otros como abstractos para que los implementen las subclases.

```java
public interface Persistible {
    void guardar();
    void eliminar();
    String getId();
}

public abstract class EntidadBase implements Persistible {
    private String id;

    @Override
    public String getId() { return id; } // Implementado

    // guardar() y eliminar() quedan abstractos
    // Las subclases deben implementarlos
}
```

### 5. "Cuando elegir clase abstracta vs interfaz?"

**Clase abstracta**: cuando las subclases comparten estado (campos), necesitan constructores, o hay una relacion "es un" fuerte. Ejemplo: `AbstractList` en el JDK.

**Interfaz**: cuando defines un contrato de comportamiento sin estado, necesitas herencia multiple, o quieres bajo acoplamiento. Ejemplo: `Comparable`, `Serializable`.

### 6. "Que es un metodo hook?"

Un metodo concreto en la clase abstracta con una implementacion vacia o por defecto que las subclases **pueden** sobreescribir opcionalmente. A diferencia de un metodo abstracto que **deben** implementar.

---

## Ejercicios propuestos

### Nivel basico

1. **Figuras geometricas**: Crea una clase abstracta `Figura` con metodos abstractos `calcularArea()` y `calcularPerimetro()`. Implementa `Circulo`, `Rectangulo` y `Triangulo`. Crea un metodo que reciba una lista de figuras y muestre el area y perimetro de cada una.

2. **Animales**: Crea una clase abstracta `Animal` con campo `nombre`, metodo concreto `presentarse()` y metodos abstractos `hacerSonido()` y `moverse()`. Implementa al menos 3 subclases.

### Nivel intermedio

3. **Template Method - Exportador**: Crea un `AbstractExportador` con el template method `exportar(List<Map<String, Object>> datos)` que siga los pasos: validar, transformar, formatear, escribir. Implementa `ExportadorCSV`, `ExportadorJSON` y `ExportadorXML`.

4. **Sistema de impuestos**: Crea `AbstractCalculadorImpuestos` con metodo template `calcular(BigDecimal montoBase)` que aplique: base imponible, deducciones, tipo impositivo, recargos. Cada pais implementa los pasos de forma diferente.

### Nivel avanzado

5. **Framework de procesamiento**: Disena un mini framework con `AbstractPipeline<T>` que defina etapas: `validar(T) -> transformar(T) -> procesar(T) -> postProcesar(T)`. El pipeline debe soportar manejo de errores y logging automatico. Implementa un pipeline concreto para procesar pedidos.

6. **AbstractDAO con JDBC**: Implementa un `AbstractJdbcDao<T>` que use Template Method para operaciones CRUD basicas. Las subclases solo definen `mapRow()`, `getTableName()`, `getInsertSql()`, etc.

---

## Checklist final

- [ ] Entiendo que es la abstraccion y como se diferencia del encapsulamiento
- [ ] Se crear clases abstractas con metodos abstractos y concretos
- [ ] Comprendo que una clase abstracta no se puede instanciar
- [ ] Se cuando usar clase abstracta vs interfaz
- [ ] Puedo implementar el patron Template Method
- [ ] Conozco la diferencia entre metodos abstractos y hooks
- [ ] Se que una clase abstracta puede tener constructores
- [ ] Entiendo las reglas de los metodos abstractos (no private, no static, no final)
- [ ] Puedo combinar clases abstractas con interfaces
- [ ] Se aplicar la abstraccion en ejemplos empresariales (Spring Boot)

---

## Enlaces oficiales

- [Abstract Methods and Classes - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/java/IandI/abstract.html)
- [Java Language Specification - Abstract Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.1.1.1)
- [Template Method Pattern - Refactoring Guru](https://refactoring.guru/design-patterns/template-method)
- [Effective Java, Item 20: Prefer interfaces to abstract classes](https://www.oreilly.com/library/view/effective-java/9780134686097/)
