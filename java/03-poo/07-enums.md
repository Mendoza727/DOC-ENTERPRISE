# 07 - Enums en Java

## Tabla de contenidos

- [Introduccion](#introduccion)
- [Que es un enum](#que-es-un-enum)
- [Declaracion basica](#declaracion-basica)
- [Metodos integrados](#metodos-integrados)
- [Enums con campos y metodos](#enums-con-campos-y-metodos)
- [Constructores en enums](#constructores-en-enums)
- [Metodos abstractos en enums](#metodos-abstractos-en-enums)
- [Enums implementando interfaces](#enums-implementando-interfaces)
- [EnumSet y EnumMap](#enumset-y-enummap)
- [Enums en switch](#enums-en-switch)
- [Singleton con enum](#singleton-con-enum)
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

Los enums (enumeraciones) son un tipo especial de clase en Java que representa un **conjunto fijo de constantes**. Fueron introducidos en Java 5 como una alternativa segura a las constantes `static final int`. Los enums en Java son mucho mas poderosos que en otros lenguajes: pueden tener campos, metodos, constructores e implementar interfaces.

---

## Que es un enum

Un enum es una clase que tiene un numero **fijo y finito** de instancias, definidas en tiempo de compilacion. Cada instancia es un **singleton**.

### Antes de enums (Java 1-4)

```java
// Anti-patron: constantes enteras (int enum pattern)
public class EstadoPedido {
    public static final int PENDIENTE = 0;
    public static final int PROCESANDO = 1;
    public static final int ENVIADO = 2;
    public static final int ENTREGADO = 3;

    // Problemas:
    // - No hay type safety: se puede pasar cualquier int
    // - No hay namespace: puede haber colisiones
    // - No se puede iterar sobre los valores
    // - No tiene toString() significativo
}
```

### Con enums (Java 5+)

```java
public enum EstadoPedido {
    PENDIENTE,
    PROCESANDO,
    ENVIADO,
    ENTREGADO,
    CANCELADO
}
```

---

## Declaracion basica

```java
public enum DiaSemana {
    LUNES,
    MARTES,
    MIERCOLES,
    JUEVES,
    VIERNES,
    SABADO,
    DOMINGO
}

// Uso
DiaSemana hoy = DiaSemana.LUNES;
System.out.println(hoy);          // LUNES
System.out.println(hoy.name());   // LUNES
System.out.println(hoy.ordinal()); // 0

// Comparacion segura con == (los enums son singletons)
if (hoy == DiaSemana.LUNES) {
    System.out.println("Es lunes");
}
```

### Lo que Java genera internamente

```java
// Internamente, un enum es algo similar a:
public final class DiaSemana extends Enum<DiaSemana> {
    public static final DiaSemana LUNES = new DiaSemana("LUNES", 0);
    public static final DiaSemana MARTES = new DiaSemana("MARTES", 1);
    // ...

    private DiaSemana(String name, int ordinal) {
        super(name, ordinal);
    }
}
```

---

## Metodos integrados

Todos los enums heredan de `java.lang.Enum` y tienen estos metodos:

| Metodo | Descripcion | Ejemplo |
|--------|-------------|---------|
| `name()` | Nombre exacto de la constante | `LUNES` |
| `ordinal()` | Posicion (base 0) | `0` |
| `toString()` | Por defecto igual a `name()` | `LUNES` |
| `values()` | Array con todas las constantes | `DiaSemana.values()` |
| `valueOf(String)` | Convierte string a enum | `DiaSemana.valueOf("LUNES")` |
| `compareTo()` | Compara por ordinal | `LUNES.compareTo(MARTES)` |
| `equals()` | Igualdad (igual que `==`) | `hoy.equals(DiaSemana.LUNES)` |

```java
// Iterar sobre todos los valores
for (DiaSemana dia : DiaSemana.values()) {
    System.out.printf("%s (ordinal: %d)%n", dia.name(), dia.ordinal());
}

// Conversion String -> Enum
String input = "LUNES";
DiaSemana dia = DiaSemana.valueOf(input); // IllegalArgumentException si no existe

// Conversion segura
public static <T extends Enum<T>> Optional<T> safeValueOf(Class<T> enumClass, String value) {
    try {
        return Optional.of(Enum.valueOf(enumClass, value));
    } catch (IllegalArgumentException e) {
        return Optional.empty();
    }
}
```

---

## Enums con campos y metodos

Los enums pueden tener campos, constructores y metodos como cualquier clase:

```java
public enum Moneda {
    // Cada constante llama al constructor con los argumentos
    EUR("Euro", "EUR", 2),
    USD("Dolar estadounidense", "$", 2),
    GBP("Libra esterlina", "GBP", 2),
    JPY("Yen japones", "JPY", 0),
    BTC("Bitcoin", "BTC", 8);

    // Campos (preferiblemente final)
    private final String nombre;
    private final String simbolo;
    private final int decimales;

    // Constructor (siempre private, implicito o explicito)
    Moneda(String nombre, String simbolo, int decimales) {
        this.nombre = nombre;
        this.simbolo = simbolo;
        this.decimales = decimales;
    }

    // Metodos
    public String getNombre() { return nombre; }
    public String getSimbolo() { return simbolo; }
    public int getDecimales() { return decimales; }

    public String formatear(BigDecimal monto) {
        return "%s %s".formatted(simbolo,
            monto.setScale(decimales, RoundingMode.HALF_UP));
    }

    @Override
    public String toString() {
        return "%s (%s)".formatted(nombre, simbolo);
    }
}

// Uso
System.out.println(Moneda.EUR.formatear(new BigDecimal("1234.5678")));
// EUR 1234.57

System.out.println(Moneda.BTC.formatear(new BigDecimal("0.123456789")));
// BTC 0.12345679

System.out.println(Moneda.JPY.getDecimales()); // 0
```

### Enum con metodo de busqueda personalizado

```java
public enum HttpStatus {
    OK(200, "OK"),
    CREATED(201, "Created"),
    BAD_REQUEST(400, "Bad Request"),
    UNAUTHORIZED(401, "Unauthorized"),
    FORBIDDEN(403, "Forbidden"),
    NOT_FOUND(404, "Not Found"),
    INTERNAL_SERVER_ERROR(500, "Internal Server Error");

    private final int codigo;
    private final String razon;

    HttpStatus(int codigo, String razon) {
        this.codigo = codigo;
        this.razon = razon;
    }

    public int getCodigo() { return codigo; }
    public String getRazon() { return razon; }

    public boolean esExitoso() { return codigo >= 200 && codigo < 300; }
    public boolean esError() { return codigo >= 400; }
    public boolean esErrorCliente() { return codigo >= 400 && codigo < 500; }
    public boolean esErrorServidor() { return codigo >= 500; }

    // Busqueda por codigo
    public static HttpStatus fromCodigo(int codigo) {
        for (HttpStatus status : values()) {
            if (status.codigo == codigo) {
                return status;
            }
        }
        throw new IllegalArgumentException("Codigo HTTP desconocido: " + codigo);
    }

    // Cache para busqueda O(1) usando Map
    private static final Map<Integer, HttpStatus> POR_CODIGO =
        Arrays.stream(values())
            .collect(Collectors.toUnmodifiableMap(HttpStatus::getCodigo, Function.identity()));

    public static HttpStatus buscarPorCodigo(int codigo) {
        HttpStatus status = POR_CODIGO.get(codigo);
        if (status == null) {
            throw new IllegalArgumentException("Codigo HTTP desconocido: " + codigo);
        }
        return status;
    }
}
```

---

## Constructores en enums

### Reglas de los constructores

1. Los constructores de enum son **siempre `private`** (implicitamente si no lo escribes).
2. No se pueden llamar directamente con `new`.
3. Se invocan automaticamente cuando se declaran las constantes.
4. Pueden existir multiples constructores (sobrecarga).

```java
public enum Prioridad {
    CRITICA(1, "Critica", "#FF0000"),
    ALTA(2, "Alta", "#FF8800"),
    MEDIA(3, "Media", "#FFFF00"),
    BAJA(4, "Baja", "#00FF00"),
    NINGUNA(5); // Usa el constructor con un solo parametro

    private final int nivel;
    private final String etiqueta;
    private final String color;

    // Constructor completo
    Prioridad(int nivel, String etiqueta, String color) {
        this.nivel = nivel;
        this.etiqueta = etiqueta;
        this.color = color;
    }

    // Constructor simplificado (sobrecarga)
    Prioridad(int nivel) {
        this(nivel, "Sin prioridad", "#808080");
    }

    public int getNivel() { return nivel; }
    public String getEtiqueta() { return etiqueta; }
    public String getColor() { return color; }
}
```

---

## Metodos abstractos en enums

Cada constante puede proporcionar su propia implementacion de un metodo abstracto:

```java
public enum Operacion {
    SUMAR {
        @Override
        public double calcular(double a, double b) {
            return a + b;
        }
    },
    RESTAR {
        @Override
        public double calcular(double a, double b) {
            return a - b;
        }
    },
    MULTIPLICAR {
        @Override
        public double calcular(double a, double b) {
            return a * b;
        }
    },
    DIVIDIR {
        @Override
        public double calcular(double a, double b) {
            if (b == 0) throw new ArithmeticException("Division por cero");
            return a / b;
        }
    };

    // Metodo abstracto que cada constante implementa
    public abstract double calcular(double a, double b);
}

// Uso
double resultado = Operacion.SUMAR.calcular(10, 5); // 15.0
double otro = Operacion.DIVIDIR.calcular(10, 3);     // 3.333...

// Iterar todas las operaciones
for (Operacion op : Operacion.values()) {
    System.out.printf("%s(10, 5) = %.2f%n", op.name(), op.calcular(10, 5));
}
```

---

## Enums implementando interfaces

```java
@FunctionalInterface
public interface Describible {
    String getDescripcion();
}

public interface Activable {
    boolean isActivo();
    void activar();
    void desactivar();
}

public enum TipoDocumento implements Describible {
    DNI("Documento Nacional de Identidad"),
    PASAPORTE("Pasaporte"),
    NIE("Numero de Identidad de Extranjero"),
    CARNET_CONDUCIR("Carnet de Conducir");

    private final String descripcion;

    TipoDocumento(String descripcion) {
        this.descripcion = descripcion;
    }

    @Override
    public String getDescripcion() {
        return descripcion;
    }
}

// Uso polimorfico
List<Describible> items = List.of(TipoDocumento.DNI, TipoDocumento.PASAPORTE);
items.forEach(d -> System.out.println(d.getDescripcion()));
```

---

## EnumSet y EnumMap

Estas son implementaciones especializadas de `Set` y `Map` optimizadas para enums. Son significativamente mas eficientes que `HashSet` y `HashMap` para enums.

### EnumSet

```java
public enum Permiso {
    LEER, ESCRIBIR, EJECUTAR, CREAR, ELIMINAR, ADMINISTRAR
}

// EnumSet: implementacion basada en bit flags (muy eficiente)
EnumSet<Permiso> permisoUsuario = EnumSet.of(Permiso.LEER);
EnumSet<Permiso> permisoEditor = EnumSet.of(Permiso.LEER, Permiso.ESCRIBIR, Permiso.CREAR);
EnumSet<Permiso> permisoAdmin = EnumSet.allOf(Permiso.class);
EnumSet<Permiso> sinPermisos = EnumSet.noneOf(Permiso.class);
EnumSet<Permiso> soloLectura = EnumSet.range(Permiso.LEER, Permiso.LEER);
EnumSet<Permiso> complemento = EnumSet.complementOf(permisoUsuario);

// Operaciones
permisoEditor.add(Permiso.ELIMINAR);
permisoEditor.contains(Permiso.ESCRIBIR); // true
permisoEditor.containsAll(permisoUsuario); // true

// Verificar permisos
public boolean tienePermiso(EnumSet<Permiso> permisos, Permiso requerido) {
    return permisos.contains(requerido);
}
```

### EnumMap

```java
public enum DiaSemana {
    LUNES, MARTES, MIERCOLES, JUEVES, VIERNES, SABADO, DOMINGO
}

// EnumMap: implementacion basada en array (muy eficiente)
EnumMap<DiaSemana, String> horarios = new EnumMap<>(DiaSemana.class);
horarios.put(DiaSemana.LUNES, "09:00 - 18:00");
horarios.put(DiaSemana.MARTES, "09:00 - 18:00");
horarios.put(DiaSemana.SABADO, "10:00 - 14:00");
horarios.put(DiaSemana.DOMINGO, "Cerrado");

// Iterar (mantiene el orden de declaracion del enum)
horarios.forEach((dia, horario) ->
    System.out.printf("%s: %s%n", dia, horario));

// EnumMap con valores complejos
EnumMap<EstadoPedido, List<String>> transicionesValidas = new EnumMap<>(EstadoPedido.class);
transicionesValidas.put(EstadoPedido.PENDIENTE,
    List.of("PROCESANDO", "CANCELADO"));
transicionesValidas.put(EstadoPedido.PROCESANDO,
    List.of("ENVIADO", "CANCELADO"));
transicionesValidas.put(EstadoPedido.ENVIADO,
    List.of("ENTREGADO"));
```

### Comparacion de rendimiento

| Operacion | EnumSet/EnumMap | HashSet/HashMap |
|-----------|:--------------:|:---------------:|
| Memoria | Muy baja (bit flags / array) | Mayor (hash table) |
| `contains()` | O(1) bit operation | O(1) amortizado |
| `add()` | O(1) | O(1) amortizado |
| Iteracion | O(n) en orden de declaracion | O(n+capacidad) sin orden |
| Null keys | No permitido | Permitido (HashMap) |

---

## Enums en switch

```java
// Switch clasico
public String traducirDia(DiaSemana dia) {
    return switch (dia) {
        case LUNES     -> "Monday";
        case MARTES    -> "Tuesday";
        case MIERCOLES -> "Wednesday";
        case JUEVES    -> "Thursday";
        case VIERNES   -> "Friday";
        case SABADO    -> "Saturday";
        case DOMINGO   -> "Sunday";
    };
    // El switch es exhaustivo: cubre todos los valores del enum
    // No necesita default
}

// Agrupacion de cases
public String tipodia(DiaSemana dia) {
    return switch (dia) {
        case LUNES, MARTES, MIERCOLES, JUEVES, VIERNES -> "Laborable";
        case SABADO, DOMINGO -> "Fin de semana";
    };
}
```

---

## Singleton con enum

Joshua Bloch (Effective Java) recomienda usar enums para implementar singletons:

```java
public enum DatabaseConnection {
    INSTANCE;

    private Connection connection;

    // El constructor se ejecuta una sola vez
    DatabaseConnection() {
        // Inicializacion costosa
        System.out.println("Inicializando conexion a BD...");
        // this.connection = DriverManager.getConnection(...);
    }

    public Connection getConnection() {
        return connection;
    }

    public void ejecutarQuery(String sql) {
        System.out.println("Ejecutando: " + sql);
    }
}

// Uso
DatabaseConnection.INSTANCE.ejecutarQuery("SELECT * FROM usuarios");
```

### Ventajas del singleton con enum

| Ventaja | Descripcion |
|---------|-------------|
| Thread-safe | La JVM garantiza que se crea una sola vez |
| Serializable | Protegido contra deserializacion multiple |
| Reflexion | Protegido contra ataques por reflexion |
| Simplicidad | Codigo minimo |

---

## Ejemplos empresariales con Spring Boot

### Estado de pedido con maquina de estados

```java
public enum EstadoPedido {
    PENDIENTE {
        @Override
        public EnumSet<EstadoPedido> siguientesEstados() {
            return EnumSet.of(CONFIRMADO, CANCELADO);
        }
    },
    CONFIRMADO {
        @Override
        public EnumSet<EstadoPedido> siguientesEstados() {
            return EnumSet.of(EN_PREPARACION, CANCELADO);
        }
    },
    EN_PREPARACION {
        @Override
        public EnumSet<EstadoPedido> siguientesEstados() {
            return EnumSet.of(ENVIADO);
        }
    },
    ENVIADO {
        @Override
        public EnumSet<EstadoPedido> siguientesEstados() {
            return EnumSet.of(ENTREGADO, DEVUELTO);
        }
    },
    ENTREGADO {
        @Override
        public EnumSet<EstadoPedido> siguientesEstados() {
            return EnumSet.of(DEVUELTO);
        }
    },
    CANCELADO {
        @Override
        public EnumSet<EstadoPedido> siguientesEstados() {
            return EnumSet.noneOf(EstadoPedido.class); // Estado final
        }
    },
    DEVUELTO {
        @Override
        public EnumSet<EstadoPedido> siguientesEstados() {
            return EnumSet.noneOf(EstadoPedido.class); // Estado final
        }
    };

    public abstract EnumSet<EstadoPedido> siguientesEstados();

    public boolean puedeTransicionarA(EstadoPedido nuevo) {
        return siguientesEstados().contains(nuevo);
    }

    public void validarTransicion(EstadoPedido nuevo) {
        if (!puedeTransicionarA(nuevo)) {
            throw new IllegalStateException(
                "No se puede transicionar de %s a %s. Estados validos: %s"
                    .formatted(this, nuevo, siguientesEstados()));
        }
    }
}
```

### Enum con JPA y persistencia

```java
@Entity
@Table(name = "pedidos")
public class Pedido {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // Opcion 1: Guardar como String (recomendado)
    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private EstadoPedido estado;

    // Opcion 2: Guardar como ordinal (NO recomendado)
    // @Enumerated(EnumType.ORDINAL)
    // private EstadoPedido estado;

    public void cambiarEstado(EstadoPedido nuevoEstado) {
        estado.validarTransicion(nuevoEstado);
        this.estado = nuevoEstado;
    }
}
```

### Enum como configuracion

```java
public enum Ambiente {
    DESARROLLO("dev", "http://localhost:8080", false),
    TESTING("test", "http://test.empresa.com", false),
    STAGING("staging", "https://staging.empresa.com", true),
    PRODUCCION("prod", "https://api.empresa.com", true);

    private final String codigo;
    private final String baseUrl;
    private final boolean sslRequerido;

    Ambiente(String codigo, String baseUrl, boolean sslRequerido) {
        this.codigo = codigo;
        this.baseUrl = baseUrl;
        this.sslRequerido = sslRequerido;
    }

    public String getCodigo() { return codigo; }
    public String getBaseUrl() { return baseUrl; }
    public boolean isSslRequerido() { return sslRequerido; }

    public static Ambiente fromCodigo(String codigo) {
        return Arrays.stream(values())
            .filter(a -> a.codigo.equalsIgnoreCase(codigo))
            .findFirst()
            .orElseThrow(() -> new IllegalArgumentException(
                "Ambiente desconocido: " + codigo));
    }
}

@Configuration
public class AmbienteConfig {

    @Value("${app.ambiente:dev}")
    private String ambienteCodigo;

    @Bean
    public Ambiente ambiente() {
        return Ambiente.fromCodigo(ambienteCodigo);
    }
}
```

### Converter para Spring MVC

```java
// Converter para recibir enums en endpoints REST
@Component
public class EstadoPedidoConverter implements Converter<String, EstadoPedido> {
    @Override
    public EstadoPedido convert(String source) {
        try {
            return EstadoPedido.valueOf(source.toUpperCase());
        } catch (IllegalArgumentException e) {
            throw new BadRequestException(
                "Estado de pedido invalido: '%s'. Valores validos: %s"
                    .formatted(source, Arrays.toString(EstadoPedido.values())));
        }
    }
}

// Uso en controller
@GetMapping("/pedidos")
public List<PedidoDTO> listarPorEstado(@RequestParam EstadoPedido estado) {
    return pedidoService.buscarPorEstado(estado);
}
```

---

## Comparaciones y tablas

### Enum vs Constantes static final

| Aspecto | Enum | static final int/String |
|---------|:----:|:-----------------------:|
| Type safety | SI | NO |
| Namespace | SI (propio) | NO (colisiones posibles) |
| Iterable | SI (`values()`) | NO |
| Switch | SI (exhaustivo) | SI (no exhaustivo) |
| Campos/metodos | SI | NO |
| Serializable | SI (por defecto) | Depende |
| toString() | SI (nombre) | No (solo el valor) |
| Comparacion | `==` seguro | `==` (int), `equals` (String) |

### Enum vs Sealed classes/interfaces

| Aspecto | Enum | Sealed class/interface |
|---------|:----:|:---------------------:|
| Instancias | Fijas, singleton | Multiples posibles |
| Estado mutable | Posible pero no recomendado | SI |
| Herencia | No extensible | Extensible (permits) |
| Pattern matching | SI (switch) | SI (switch) |
| Records | NO | SI (record como subtipo) |
| Caso de uso | Valores fijos | Jerarquia cerrada |

---

## Errores comunes

### 1. Usar ordinal() para persistencia

```java
// MAL: si alguien reordena el enum o agrega valores, los datos se corrompen
@Enumerated(EnumType.ORDINAL) // NO usar
private EstadoPedido estado;

// BIEN: usar STRING
@Enumerated(EnumType.STRING)
private EstadoPedido estado;
```

### 2. No manejar valueOf() con valores invalidos

```java
// MAL: lanza IllegalArgumentException sin control
DiaSemana dia = DiaSemana.valueOf(inputUsuario); // Boom si es invalido

// BIEN: manejar el error
public static Optional<DiaSemana> parsear(String valor) {
    try {
        return Optional.of(DiaSemana.valueOf(valor.toUpperCase()));
    } catch (IllegalArgumentException | NullPointerException e) {
        return Optional.empty();
    }
}
```

### 3. Comparar enums con equals() en lugar de ==

```java
// Funciona, pero innecesario
if (estado.equals(EstadoPedido.PENDIENTE)) { }

// Mejor: == es mas rapido, null-safe por un lado, y suficiente para enums
if (estado == EstadoPedido.PENDIENTE) { }

// Ventaja de ==: no lanza NullPointerException si estado es null
EstadoPedido estado = null;
// estado.equals(EstadoPedido.PENDIENTE); // NullPointerException
// estado == EstadoPedido.PENDIENTE;       // false (seguro)
```

### 4. Estado mutable en enums

```java
// MAL: los enums son singletons, el estado mutable se comparte
public enum Config {
    INSTANCE;
    private int contador = 0; // Peligro en aplicaciones concurrentes!

    public void incrementar() { contador++; } // NO thread-safe
}
```

### 5. No cubrir todos los cases en switch

```java
// Si agregas un nuevo valor al enum y no actualizas el switch:
public String procesar(EstadoPedido estado) {
    return switch (estado) {
        case PENDIENTE -> "esperando";
        case ENVIADO -> "en camino";
        // FALTA: PROCESANDO, ENTREGADO, CANCELADO, DEVUELTO
        // -> Error de compilacion (gracias al switch exhaustivo)
    };
}
```

---

## Buenas practicas

1. **Usar `EnumType.STRING`** para persistencia JPA, nunca `ORDINAL`.
2. **Comparar con `==`** en lugar de `equals()`.
3. **Usar `EnumSet` y `EnumMap`** en lugar de `HashSet`/`HashMap` para enums.
4. **Agregar un metodo `fromXxx()`** para conversion segura desde String o codigo.
5. **Hacer los campos `final`** y el enum verdaderamente inmutable.
6. **Usar metodos abstractos** para comportamiento especifico por constante.
7. **Considerar enums para Strategy Pattern** cuando las estrategias son fijas.
8. **Usar `@JsonValue` y `@JsonCreator`** para serialization JSON con Jackson.
9. **Documentar el significado** de cada constante con Javadoc.
10. **Usar switches exhaustivos** (Java 21) para detectar constantes nuevas en compilacion.

---

## Preguntas frecuentes en entrevistas

### 1. "Se puede extender un enum?"

No. Los enums son implicitamente `final`. No se puede hacer `class MiEnum extends OtroEnum`. Sin embargo, los enums pueden **implementar interfaces**.

### 2. "Se puede instanciar un enum con new?"

No. El constructor es siempre `private`. Las instancias son creadas por la JVM al cargar la clase. `new DiaSemana()` produce un error de compilacion.

### 3. "Pueden los enums implementar interfaces?"

Si. Es una de las formas mas comunes de agregar polimorfismo a los enums.

### 4. "Cual es la diferencia entre name() y toString()?"

`name()` es `final` y siempre devuelve el nombre exacto de la constante. `toString()` puede ser sobreescrito para devolver un valor mas legible. Para persistencia y conversion, siempre usa `name()`.

### 5. "Por que se recomienda enum para Singleton?"

Porque la JVM garantiza: una unica instancia, thread-safety, proteccion contra serializacion y reflexion. Es la forma mas segura y sencilla de implementar un Singleton en Java.

### 6. "Que son los constant-specific method bodies?"

Son implementaciones de metodos diferentes para cada constante del enum (metodos abstractos en enums). Cada constante es efectivamente una clase anonima que sobreescribe el metodo.

---

## Ejercicios propuestos

### Nivel basico

1. **Enum Estaciones**: Crea un enum `Estacion` con PRIMAVERA, VERANO, OTONO, INVIERNO. Agrega campos `temperaturaPromedio` y `mesesDelAnio`. Agrega un metodo `esCalida()`.

2. **Enum TipoMoneda**: Crea un enum para monedas con codigo, nombre y simbolo. Agrega un metodo `convertirAUSD(BigDecimal)` con tasas fijas.

### Nivel intermedio

3. **Maquina de estados**: Implementa un enum `EstadoSemaforo` con ROJO, AMARILLO, VERDE. Cada estado sabe a que estado puede transicionar y cuantos segundos dura. Simula el ciclo del semaforo.

4. **Calculadora con enum**: Crea un enum `OperacionMatematica` con SUMAR, RESTAR, MULTIPLICAR, DIVIDIR, POTENCIA, RAIZ. Cada operacion implementa un metodo abstracto `ejecutar(double, double)`.

### Nivel avanzado

5. **Sistema de permisos con EnumSet**: Implementa un sistema de roles y permisos usando `EnumSet<Permiso>`. Crea un `RolManager` que verifique permisos, combine roles y haga operaciones de conjuntos (union, interseccion, complemento).

6. **Estado de pedido con JPA**: Implementa el enum `EstadoPedido` completo con maquina de estados, persistencia JPA (`@Enumerated(EnumType.STRING)`), serializacion JSON personalizada y endpoint REST para transicionar estados con validacion.

---

## Checklist final

- [ ] Se crear enums basicos y con campos/metodos
- [ ] Entiendo que los enums son singletons y se comparan con `==`
- [ ] Conozco `values()`, `valueOf()`, `name()`, `ordinal()`
- [ ] Se crear constructores en enums (siempre private)
- [ ] Puedo implementar metodos abstractos por constante
- [ ] Se usar `EnumSet` y `EnumMap` para rendimiento optimo
- [ ] Uso `EnumType.STRING` para persistencia JPA
- [ ] Conozco el patron Singleton con enum
- [ ] Se implementar interfaces en enums
- [ ] Manejo la conversion segura String -> Enum

---

## Enlaces oficiales

- [Enum Types - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/java/javaOO/enum.html)
- [java.lang.Enum - API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Enum.html)
- [EnumSet - API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/EnumSet.html)
- [EnumMap - API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/EnumMap.html)
- [Effective Java, Item 34: Use enums instead of int constants](https://www.oreilly.com/library/view/effective-java/9780134686097/)
- [Effective Java, Item 36: Use EnumSet instead of bit fields](https://www.oreilly.com/library/view/effective-java/9780134686097/)
- [Effective Java, Item 37: Use EnumMap instead of ordinal indexing](https://www.oreilly.com/library/view/effective-java/9780134686097/)
