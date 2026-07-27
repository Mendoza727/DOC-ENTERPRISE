# 10 - Clases Internas en Java

## Tabla de contenidos

- [Introduccion](#introduccion)
- [Tipos de clases internas](#tipos-de-clases-internas)
- [Inner class (clase interna no estatica)](#inner-class-clase-interna-no-estatica)
- [Static nested class (clase anidada estatica)](#static-nested-class-clase-anidada-estatica)
- [Local class (clase local)](#local-class-clase-local)
- [Anonymous class (clase anonima)](#anonymous-class-clase-anonima)
- [Lambdas vs clases anonimas](#lambdas-vs-clases-anonimas)
- [Cuando usar cada tipo](#cuando-usar-cada-tipo)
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

Java permite definir clases dentro de otras clases. Estas **clases internas** (nested classes) son utiles para agrupar logicamente clases que solo se usan en un contexto, aumentar el encapsulamiento y mejorar la legibilidad del codigo. Existen cuatro tipos, cada uno con sus propias reglas y casos de uso.

---

## Tipos de clases internas

```mermaid
flowchart TD
    A[Clases anidadas en Java]
    A --> B[Static nested class]
    A --> C["Non-static (Inner class)"]
    C --> D[Member inner class]
    C --> E[Local class]
    C --> F[Anonymous class]
```

| Tipo | Donde se declara | Acceso a miembros de la clase externa | Necesita instancia de la externa? |
|------|-----------------|:-------------------------------------:|:---------------------------------:|
| Inner class (miembro) | Como miembro de la clase | SI (incluyendo private) | SI |
| Static nested class | Como miembro estatico | Solo miembros static | NO |
| Local class | Dentro de un metodo | SI + variables locales effectively final | SI (si el metodo no es static) |
| Anonymous class | Dentro de una expresion | SI + variables locales effectively final | SI (si el contexto no es static) |

---

## Inner class (clase interna no estatica)

Una inner class es una clase definida como miembro de otra clase, sin el modificador `static`. Cada instancia de la inner class esta **asociada a una instancia** de la clase externa.

### Declaracion y uso

```java
public class ListaEnlazada<T> {

    private Nodo<T> cabeza;
    private int tamano;

    // Inner class: cada Nodo pertenece a una ListaEnlazada especifica
    private class Nodo<E> {
        E dato;
        Nodo<E> siguiente;

        Nodo(E dato) {
            this.dato = dato;
            this.siguiente = null;
        }
    }

    public void agregar(T elemento) {
        Nodo<T> nuevo = new Nodo<>(elemento); // Acceso directo al inner class
        nuevo.siguiente = cabeza;
        cabeza = nuevo;
        tamano++;
    }

    public int getTamano() {
        return tamano;
    }

    // Inner class publica: Iterator
    public class Iterador implements Iterator<T> {
        private Nodo<T> actual = cabeza; // Accede al campo de la clase externa

        @Override
        public boolean hasNext() {
            return actual != null;
        }

        @Override
        public T next() {
            if (!hasNext()) throw new NoSuchElementException();
            T dato = actual.dato;
            actual = actual.siguiente;
            return dato;
        }
    }

    public Iterador iterador() {
        return new Iterador();
    }
}

// Uso
ListaEnlazada<String> lista = new ListaEnlazada<>();
lista.agregar("C");
lista.agregar("B");
lista.agregar("A");

// Crear la inner class desde fuera (poco comun pero posible)
ListaEnlazada<String>.Iterador iter = lista.new Iterador();
// o mas comunmente:
ListaEnlazada<String>.Iterador iter2 = lista.iterador();
```

### Acceso a la clase externa

La inner class tiene acceso completo a todos los miembros de la clase externa, incluyendo `private`:

```java
public class Banco {
    private String nombre;
    private List<Cuenta> cuentas = new ArrayList<>();

    public Banco(String nombre) {
        this.nombre = nombre;
    }

    // Inner class con acceso total a Banco
    public class Cuenta {
        private String titular;
        private double saldo;

        public Cuenta(String titular, double saldoInicial) {
            this.titular = titular;
            this.saldo = saldoInicial;
            // Accede al campo private de la clase externa
            Banco.this.cuentas.add(this);
        }

        public String getInfoCompleta() {
            // Accede a 'nombre' de la clase externa
            return "Banco: %s - Titular: %s - Saldo: %.2f"
                .formatted(Banco.this.nombre, titular, saldo);
        }

        public void transferir(Cuenta destino, double monto) {
            if (this.saldo < monto) {
                throw new IllegalStateException("Saldo insuficiente");
            }
            this.saldo -= monto;
            destino.saldo += monto; // Accede al campo private de otra instancia
        }
    }

    public Cuenta crearCuenta(String titular, double saldo) {
        return new Cuenta(titular, saldo);
    }

    public int getTotalCuentas() {
        return cuentas.size();
    }
}
```

### Referencia a la instancia externa: Outer.this

```java
public class Externa {
    private String valor = "externo";

    class Interna {
        private String valor = "interno";

        public void mostrar() {
            System.out.println(valor);              // "interno" (la mas cercana)
            System.out.println(this.valor);          // "interno"
            System.out.println(Externa.this.valor);  // "externo" (instancia externa)
        }
    }
}
```

---

## Static nested class (clase anidada estatica)

Una clase anidada estatica es conceptualmente una clase top-level que esta **agrupada dentro de otra** por organizacion. No tiene referencia a una instancia de la clase externa.

### Declaracion y uso

```java
public class Pedido {
    private Long id;
    private List<LineaPedido> lineas;
    private Estado estado;

    // Static nested class: no necesita instancia de Pedido
    public static class LineaPedido {
        private String productoId;
        private int cantidad;
        private BigDecimal precioUnitario;

        public LineaPedido(String productoId, int cantidad, BigDecimal precioUnitario) {
            this.productoId = productoId;
            this.cantidad = cantidad;
            this.precioUnitario = precioUnitario;
        }

        public BigDecimal getSubtotal() {
            return precioUnitario.multiply(BigDecimal.valueOf(cantidad));
        }

        // Getters
        public String getProductoId() { return productoId; }
        public int getCantidad() { return cantidad; }
        public BigDecimal getPrecioUnitario() { return precioUnitario; }
    }

    // Static nested enum
    public enum Estado {
        PENDIENTE, CONFIRMADO, ENVIADO, ENTREGADO, CANCELADO
    }

    // Constructor
    public Pedido(Long id) {
        this.id = id;
        this.lineas = new ArrayList<>();
        this.estado = Estado.PENDIENTE;
    }

    public void agregarLinea(String productoId, int cantidad, BigDecimal precio) {
        lineas.add(new LineaPedido(productoId, cantidad, precio));
    }

    public BigDecimal getTotal() {
        return lineas.stream()
            .map(LineaPedido::getSubtotal)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
    }
}

// Uso: no necesita instancia de Pedido
Pedido.LineaPedido linea = new Pedido.LineaPedido("PROD-1", 2, new BigDecimal("29.99"));
Pedido.Estado estado = Pedido.Estado.PENDIENTE;
```

### Patron Builder (caso de uso clasico)

El Builder como static nested class es el caso de uso mas comun:

```java
public class HttpRequest {
    private final String url;
    private final String method;
    private final Map<String, String> headers;
    private final String body;
    private final int timeout;
    private final boolean followRedirects;

    // Constructor privado: solo el Builder puede crear instancias
    private HttpRequest(Builder builder) {
        this.url = builder.url;
        this.method = builder.method;
        this.headers = Map.copyOf(builder.headers);
        this.body = builder.body;
        this.timeout = builder.timeout;
        this.followRedirects = builder.followRedirects;
    }

    // Getters
    public String getUrl() { return url; }
    public String getMethod() { return method; }
    public Map<String, String> getHeaders() { return headers; }
    public String getBody() { return body; }
    public int getTimeout() { return timeout; }
    public boolean isFollowRedirects() { return followRedirects; }

    // Static nested class: Builder
    public static class Builder {
        // Requeridos
        private final String url;
        private String method = "GET";

        // Opcionales con defaults
        private Map<String, String> headers = new HashMap<>();
        private String body = null;
        private int timeout = 30_000;
        private boolean followRedirects = true;

        public Builder(String url) {
            if (url == null || url.isBlank()) {
                throw new IllegalArgumentException("URL requerida");
            }
            this.url = url;
        }

        public Builder method(String method) {
            this.method = method;
            return this;
        }

        public Builder header(String key, String value) {
            this.headers.put(key, value);
            return this;
        }

        public Builder body(String body) {
            this.body = body;
            return this;
        }

        public Builder timeout(int timeoutMs) {
            if (timeoutMs <= 0) throw new IllegalArgumentException("Timeout debe ser positivo");
            this.timeout = timeoutMs;
            return this;
        }

        public Builder followRedirects(boolean follow) {
            this.followRedirects = follow;
            return this;
        }

        public HttpRequest build() {
            return new HttpRequest(this);
        }
    }

    @Override
    public String toString() {
        return "%s %s (timeout: %dms)".formatted(method, url, timeout);
    }
}

// Uso fluido
HttpRequest request = new HttpRequest.Builder("https://api.ejemplo.com/users")
    .method("POST")
    .header("Content-Type", "application/json")
    .header("Authorization", "Bearer token123")
    .body("{\"nombre\": \"Ana\"}")
    .timeout(5000)
    .build();
```

---

## Local class (clase local)

Una clase local se declara dentro de un **metodo** o un bloque. Solo es visible dentro de ese metodo y puede acceder a las variables locales que sean `effectively final`.

### Declaracion y uso

```java
public class Procesador {

    public List<String> procesarDatos(List<Integer> numeros, String prefijo) {

        // Clase local: solo visible dentro de este metodo
        class Formateador {
            private final String prefijo;

            Formateador(String prefijo) {
                this.prefijo = prefijo;
            }

            String formatear(int numero) {
                // Puede acceder a variables locales effectively final
                return "%s-%04d".formatted(prefijo, numero);
            }

            boolean esValido(int numero) {
                return numero > 0 && numero < 10000;
            }
        }

        Formateador fmt = new Formateador(prefijo);

        return numeros.stream()
            .filter(fmt::esValido)
            .map(fmt::formatear)
            .toList();
    }
}
```

### Effectively final

Una variable local es "effectively final" si su valor no cambia despues de la inicializacion, aunque no se declare con `final`:

```java
public void ejemplo() {
    String nombre = "Java"; // Effectively final: nunca se reasigna
    int version = 21;       // Effectively final

    class Local {
        void mostrar() {
            System.out.println(nombre + " " + version); // OK
        }
    }

    // nombre = "Python"; // Si descomentas esto, nombre ya NO es effectively final
    //                     // y la clase Local no compilara
}
```

### Records locales (Java 16+)

Los records locales son una forma moderna y concisa de las clases locales:

```java
public Map<String, Double> calcularEstadisticas(List<Double> valores) {
    // Record local: agrupa datos temporales con nombre
    record Estadistica(double min, double max, double promedio, int total) { }

    Estadistica est = new Estadistica(
        valores.stream().mapToDouble(Double::doubleValue).min().orElse(0),
        valores.stream().mapToDouble(Double::doubleValue).max().orElse(0),
        valores.stream().mapToDouble(Double::doubleValue).average().orElse(0),
        valores.size()
    );

    return Map.of(
        "min", est.min(),
        "max", est.max(),
        "promedio", est.promedio(),
        "total", (double) est.total()
    );
}
```

---

## Anonymous class (clase anonima)

Una clase anonima es una clase sin nombre que se declara e instancia en una sola expresion. Se usa para crear implementaciones rapidas de interfaces o subclases puntuales.

### Implementar una interfaz

```java
// Interfaz
public interface Comparador<T> {
    int comparar(T a, T b);
}

// Clase anonima que implementa la interfaz
Comparador<String> porLongitud = new Comparador<String>() {
    @Override
    public int comparar(String a, String b) {
        return Integer.compare(a.length(), b.length());
    }
};

// Con la interfaz estandar de Java:
Comparator<String> comparator = new Comparator<String>() {
    @Override
    public int compare(String a, String b) {
        return a.length() - b.length();
    }
};
```

### Extender una clase

```java
// Clase abstracta
public abstract class Tarea {
    private final String nombre;

    public Tarea(String nombre) {
        this.nombre = nombre;
    }

    public abstract void ejecutar();

    public String getNombre() { return nombre; }
}

// Clase anonima que extiende la clase abstracta
Tarea tarea = new Tarea("Backup") {
    @Override
    public void ejecutar() {
        System.out.println("Ejecutando backup...");
        // logica de backup
    }
};

tarea.ejecutar();
```

### Listeners y callbacks (uso clasico pre-Java 8)

```java
// Ejemplo con Swing (pre-lambdas)
JButton boton = new JButton("Enviar");
boton.addActionListener(new ActionListener() {
    @Override
    public void actionPerformed(ActionEvent e) {
        System.out.println("Boton presionado");
    }
});

// Con lambda (Java 8+): mucho mas conciso
boton.addActionListener(e -> System.out.println("Boton presionado"));
```

### Clase anonima con estado

```java
public interface Contador {
    void incrementar();
    int getValor();
}

// Clase anonima con su propio estado
Contador contador = new Contador() {
    private int valor = 0; // Campo propio de la clase anonima

    @Override
    public void incrementar() {
        valor++;
    }

    @Override
    public int getValor() {
        return valor;
    }
};

contador.incrementar();
contador.incrementar();
System.out.println(contador.getValor()); // 2
```

---

## Lambdas vs clases anonimas

Desde Java 8, las lambdas reemplazan a las clases anonimas en la mayoria de los casos (cuando la interfaz es funcional).

### Tabla comparativa

| Aspecto | Lambda | Clase anonima |
|---------|:------:|:-------------:|
| Interfaz funcional requerida | SI (1 metodo abstracto) | NO (cualquier interfaz/clase) |
| Sintaxis | Concisa | Verbose |
| Puede tener estado propio | NO | SI (campos) |
| Puede extender clases | NO | SI |
| `this` se refiere a | Clase contenedora | La instancia anonima |
| Multiples metodos | NO | SI |
| Generacion de clase | No crea archivo .class | Crea archivo .class (Outer$1.class) |
| Rendimiento | Mejor (invokedynamic) | Ligero overhead |

### Ejemplo comparativo

```java
// Interfaz funcional
@FunctionalInterface
interface Procesador {
    String procesar(String input);
}

// Clase anonima
Procesador p1 = new Procesador() {
    @Override
    public String procesar(String input) {
        return input.toUpperCase();
    }
};

// Lambda (equivalente y preferido)
Procesador p2 = input -> input.toUpperCase();

// Method reference (aun mas conciso)
Procesador p3 = String::toUpperCase;
```

### Cuando la clase anonima sigue siendo necesaria

```java
// 1. Cuando necesitas implementar una interfaz con MULTIPLES metodos
Iterator<String> iter = new Iterator<String>() {
    private int indice = 0;
    private final String[] datos = {"a", "b", "c"};

    @Override
    public boolean hasNext() { return indice < datos.length; }

    @Override
    public String next() { return datos[indice++]; }
};

// 2. Cuando necesitas extender una CLASE (no interfaz)
Thread hilo = new Thread() {
    @Override
    public void run() {
        System.out.println("Ejecutando en hilo: " + getName());
    }
};

// 3. Cuando 'this' debe referirse a la instancia anonima
Runnable r = new Runnable() {
    @Override
    public void run() {
        System.out.println("Clase: " + this.getClass().getName()); // Outer$1
    }
};
```

### Diferencia critica de `this`

```java
public class EjemploThis {
    private String nombre = "Externa";

    public void demostrar() {
        // En clase anonima: this = instancia anonima
        Runnable anonima = new Runnable() {
            private String nombre = "Anonima";

            @Override
            public void run() {
                System.out.println(this.nombre); // "Anonima"
                System.out.println(EjemploThis.this.nombre); // "Externa"
            }
        };

        // En lambda: this = instancia de la clase contenedora
        Runnable lambda = () -> {
            System.out.println(this.nombre); // "Externa"
            // No hay un 'this' separado para la lambda
        };
    }
}
```

---

## Cuando usar cada tipo

```mermaid
flowchart TD
    A{Necesita nombre<br/>y ser reutilizable?}
    A -->|Si| B{Necesita acceso<br/>a instancia externa?}
    A -->|No| C{Es interfaz funcional?}

    B -->|Si| D[Inner class]
    B -->|No| E[Static nested class]

    C -->|Si| F[Lambda expression]
    C -->|No| G{Necesita estado propio<br/>o multiples metodos?}

    G -->|Si| H[Anonymous class]
    G -->|No| I{Solo dentro<br/>de un metodo?}

    I -->|Si| J[Local class / Local record]
    I -->|No| F
```

| Tipo | Caso de uso principal | Ejemplo |
|------|----------------------|---------|
| Inner class | Necesita acceso al estado de la clase externa | `Iterator`, `Node` en colecciones |
| Static nested class | Agrupacion logica sin dependencia de instancia | `Builder`, `Entry` en `Map` |
| Local class | Logica compleja encapsulada dentro de un metodo | Formateadores, validadores locales |
| Anonymous class | Implementacion puntual de interfaz no funcional | Listeners (pre-Java 8), adapters |
| Lambda | Implementacion concisa de interfaz funcional | Callbacks, predicados, funciones |
| Local record | Datos temporales con nombre dentro de un metodo | Resultados intermedios en streams |

---

## Ejemplos empresariales con Spring Boot

### Builder pattern (static nested class)

```java
@Entity
@Table(name = "consultas_api")
public class ConsultaApi {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String endpoint;
    private String metodoHttp;
    private String parametros;
    private int timeout;
    private boolean autenticada;
    private LocalDateTime fechaCreacion;

    protected ConsultaApi() {} // JPA

    private ConsultaApi(Builder builder) {
        this.endpoint = builder.endpoint;
        this.metodoHttp = builder.metodoHttp;
        this.parametros = builder.parametros;
        this.timeout = builder.timeout;
        this.autenticada = builder.autenticada;
        this.fechaCreacion = LocalDateTime.now();
    }

    // Static nested Builder
    public static class Builder {
        private final String endpoint;
        private String metodoHttp = "GET";
        private String parametros = "";
        private int timeout = 30000;
        private boolean autenticada = false;

        public Builder(String endpoint) {
            this.endpoint = Objects.requireNonNull(endpoint);
        }

        public Builder metodo(String metodo) {
            this.metodoHttp = metodo;
            return this;
        }

        public Builder parametros(String parametros) {
            this.parametros = parametros;
            return this;
        }

        public Builder timeout(int timeout) {
            this.timeout = timeout;
            return this;
        }

        public Builder autenticada() {
            this.autenticada = true;
            return this;
        }

        public ConsultaApi build() {
            return new ConsultaApi(this);
        }
    }

    // Getters...
    public String getEndpoint() { return endpoint; }
    public String getMetodoHttp() { return metodoHttp; }
}

// Uso
ConsultaApi consulta = new ConsultaApi.Builder("/api/v1/usuarios")
    .metodo("POST")
    .parametros("{\"nombre\": \"Ana\"}")
    .timeout(5000)
    .autenticada()
    .build();
```

### Specification pattern con clases anonimas / lambdas

```java
@Service
public class ProductoService {

    private final ProductoRepository repository;

    public ProductoService(ProductoRepository repository) {
        this.repository = repository;
    }

    public List<Producto> buscarConFiltros(
            String nombre, BigDecimal precioMin, BigDecimal precioMax, String categoria) {

        // Specification con clases anonimas (Spring Data JPA)
        Specification<Producto> spec = Specification.where(null);

        if (nombre != null && !nombre.isBlank()) {
            spec = spec.and((root, query, cb) ->
                cb.like(cb.lower(root.get("nombre")), "%" + nombre.toLowerCase() + "%"));
        }

        if (precioMin != null) {
            spec = spec.and((root, query, cb) ->
                cb.greaterThanOrEqualTo(root.get("precio"), precioMin));
        }

        if (precioMax != null) {
            spec = spec.and((root, query, cb) ->
                cb.lessThanOrEqualTo(root.get("precio"), precioMax));
        }

        if (categoria != null) {
            spec = spec.and((root, query, cb) ->
                cb.equal(root.get("categoria"), categoria));
        }

        return repository.findAll(spec);
    }
}
```

### Inner class como Comparator en servicio

```java
@Service
public class ReporteService {

    public List<EmpleadoDTO> generarReporteOrdenado(
            List<EmpleadoDTO> empleados, String criterio) {

        // Inner class comparators (alternativa a lambdas para logica compleja)
        Comparator<EmpleadoDTO> comparador = switch (criterio) {
            case "nombre" -> Comparator.comparing(EmpleadoDTO::nombre);
            case "salario" -> Comparator.comparing(EmpleadoDTO::salario).reversed();
            case "antiguedad" -> Comparator.comparing(EmpleadoDTO::fechaIngreso);
            default -> throw new IllegalArgumentException("Criterio invalido: " + criterio);
        };

        return empleados.stream()
            .sorted(comparador)
            .toList();
    }

    // Record local para resultados intermedios
    public Map<String, Object> calcularEstadisticas(List<EmpleadoDTO> empleados) {
        record DepartamentoStats(
            String departamento,
            long cantidad,
            BigDecimal salarioPromedio,
            BigDecimal salarioMax
        ) { }

        List<DepartamentoStats> stats = empleados.stream()
            .collect(Collectors.groupingBy(EmpleadoDTO::departamento))
            .entrySet().stream()
            .map(entry -> {
                List<EmpleadoDTO> emps = entry.getValue();
                return new DepartamentoStats(
                    entry.getKey(),
                    emps.size(),
                    emps.stream()
                        .map(EmpleadoDTO::salario)
                        .reduce(BigDecimal.ZERO, BigDecimal::add)
                        .divide(BigDecimal.valueOf(emps.size()), RoundingMode.HALF_UP),
                    emps.stream()
                        .map(EmpleadoDTO::salario)
                        .max(BigDecimal::compareTo)
                        .orElse(BigDecimal.ZERO)
                );
            })
            .toList();

        return Map.of("departamentos", stats);
    }
}
```

### Configuracion con static nested classes

```java
@ConfigurationProperties(prefix = "app")
public class AppProperties {
    private String nombre;
    private String version;
    private final Security security = new Security();
    private final Database database = new Database();
    private final Cache cache = new Cache();

    // Static nested classes para agrupar configuracion
    public static class Security {
        private String jwtSecret;
        private long jwtExpiration = 86400000;
        private List<String> corsOrigins = List.of("http://localhost:3000");

        // Getters y Setters
        public String getJwtSecret() { return jwtSecret; }
        public void setJwtSecret(String jwtSecret) { this.jwtSecret = jwtSecret; }
        public long getJwtExpiration() { return jwtExpiration; }
        public void setJwtExpiration(long exp) { this.jwtExpiration = exp; }
        public List<String> getCorsOrigins() { return corsOrigins; }
        public void setCorsOrigins(List<String> origins) { this.corsOrigins = origins; }
    }

    public static class Database {
        private int poolSize = 10;
        private int maxIdleTime = 300;
        private boolean showSql = false;

        public int getPoolSize() { return poolSize; }
        public void setPoolSize(int poolSize) { this.poolSize = poolSize; }
        public int getMaxIdleTime() { return maxIdleTime; }
        public void setMaxIdleTime(int time) { this.maxIdleTime = time; }
        public boolean isShowSql() { return showSql; }
        public void setShowSql(boolean show) { this.showSql = show; }
    }

    public static class Cache {
        private boolean habilitado = true;
        private int ttlSegundos = 3600;

        public boolean isHabilitado() { return habilitado; }
        public void setHabilitado(boolean hab) { this.habilitado = hab; }
        public int getTtlSegundos() { return ttlSegundos; }
        public void setTtlSegundos(int ttl) { this.ttlSegundos = ttl; }
    }

    // Getters
    public String getNombre() { return nombre; }
    public void setNombre(String nombre) { this.nombre = nombre; }
    public Security getSecurity() { return security; }
    public Database getDatabase() { return database; }
    public Cache getCache() { return cache; }
}

// Uso en application.yml:
// app:
//   nombre: MiApp
//   security:
//     jwt-secret: mi-clave-secreta
//     jwt-expiration: 3600000
//   database:
//     pool-size: 20
//     show-sql: true
//   cache:
//     habilitado: true
//     ttl-segundos: 1800
```

---

## Comparaciones y tablas

### Resumen completo de tipos

| Caracteristica | Inner class | Static nested | Local class | Anonymous class | Lambda |
|----------------|:-----------:|:-------------:|:-----------:|:---------------:|:------:|
| Tiene nombre | SI | SI | SI | NO | NO |
| Reutilizable | SI | SI | NO | NO | SI (via variable) |
| Puede ser `static` | NO | SI | NO | NO | N/A |
| Accede a miembros external | SI | Solo static | SI | SI | SI |
| Accede a variables locales | N/A | N/A | Effectively final | Effectively final | Effectively final |
| Puede tener constructores | SI | SI | SI | NO (implicito) | NO |
| Puede tener campos | SI | SI | SI | SI | NO |
| Puede implementar interfaces | SI | SI | SI | SI (1) | SI (1) |
| Puede extender clases | SI | SI | SI | SI (1) | NO |
| Genera archivo .class | Si (Outer$Inner) | Si (Outer$Static) | Si (Outer$1Local) | Si (Outer$1) | No |

### Cuando usar que en proyectos reales

| Escenario | Tipo recomendado |
|-----------|-----------------|
| Builder pattern | Static nested class |
| Iterator personalizado | Inner class |
| Resultado temporal en stream | Local record |
| Implementar interfaz funcional | Lambda |
| Implementar interfaz con multiples metodos | Anonymous class o inner class |
| Configuracion anidada (Spring) | Static nested class |
| Nodos de estructura de datos | Inner class (private) |
| Comparadores simples | Lambda |
| Entry / Key en colecciones | Static nested class |

---

## Errores comunes

### 1. Memory leak con inner classes

```java
// MAL: la inner class mantiene una referencia a la clase externa
// Si la inner class vive mas tiempo, la externa no puede ser recolectada por el GC
public class Actividad {
    private byte[] datosGrandes = new byte[10_000_000]; // 10 MB

    // Inner class: mantiene referencia implicita a Actividad
    class Handler {
        void manejar() {
            // Aunque no use datosGrandes, mantiene la referencia
        }
    }

    public Handler crearHandler() {
        return new Handler(); // El Handler impide que Actividad sea recolectada
    }
}

// SOLUCION: usar static nested class si no necesitas la referencia externa
public class Actividad {
    private byte[] datosGrandes = new byte[10_000_000];

    static class Handler { // No mantiene referencia a Actividad
        void manejar() { }
    }
}
```

### 2. Modificar variable no effectively final

```java
public void ejemplo() {
    int contador = 0;

    Runnable r = () -> {
        // contador++; // ERROR: contador no es effectively final
    };

    // SOLUCION 1: usar AtomicInteger
    AtomicInteger contadorAtomic = new AtomicInteger(0);
    Runnable r2 = () -> contadorAtomic.incrementAndGet(); // OK

    // SOLUCION 2: usar array de un elemento
    int[] contadorArray = {0};
    Runnable r3 = () -> contadorArray[0]++; // OK (la referencia al array no cambia)
}
```

### 3. Crear inner class desde contexto estatico

```java
public class Externa {
    class Interna {
        void metodo() { }
    }

    public static void main(String[] args) {
        // Interna i = new Interna(); // ERROR: no hay instancia de Externa

        // CORRECTO: necesitas una instancia de Externa primero
        Externa ext = new Externa();
        Interna i = ext.new Interna();
    }
}
```

### 4. Confusion entre inner class y static nested class

```java
// Si la clase anidada NO necesita acceso a miembros de instancia de la externa,
// declararla como inner class es un error de diseno

// MAL: es inner class sin necesidad
public class Servicio {
    class Configuracion { // Deberia ser static
        private int timeout = 5000;
    }
}

// BIEN: si no necesita la referencia externa, hazla static
public class Servicio {
    static class Configuracion {
        private int timeout = 5000;
    }
}
```

### 5. Serializar inner classes

```java
// Las inner classes (no static) no deben ser Serializable
// porque contienen una referencia implicita a la clase externa
public class Externa implements Serializable {
    class Interna implements Serializable {
        // Advertencia: la serializacion incluira la instancia de Externa
        // Esto puede causar problemas inesperados
    }
}
// Solucion: usar static nested class para serializar
```

---

## Buenas practicas

1. **Preferir static nested class** sobre inner class a menos que necesites acceso a la instancia externa.
2. **Preferir lambdas** sobre clases anonimas para interfaces funcionales.
3. **Usar local records** (Java 16+) para datos temporales dentro de metodos.
4. **Declarar inner classes como `private`** si solo las usa la clase contenedora.
5. **Cuidado con memory leaks**: las inner classes mantienen una referencia a la instancia externa.
6. **No serializar inner classes**: usa static nested classes si necesitas serializacion.
7. **Builder como static nested class**: es el patron mas comun y recomendado.
8. **Limitar la complejidad**: si la clase interna crece mucho, extraela como clase top-level.
9. **Usar nombres descriptivos**: `Map.Entry`, `Pedido.LineaPedido`, `HttpRequest.Builder`.
10. **Documentar con Javadoc** las clases anidadas publicas como parte de la API.

---

## Preguntas frecuentes en entrevistas

### 1. "Cual es la diferencia entre inner class y static nested class?"

La **inner class** tiene una referencia implicita a la instancia de la clase externa y puede acceder a todos sus miembros. La **static nested class** no tiene esa referencia, se comporta como una clase top-level que esta agrupada dentro de otra por organizacion.

### 2. "Puede una inner class tener miembros static?"

Desde Java 16, si (pueden tener campos `static`, metodos `static` y static nested classes). Antes de Java 16, no estaba permitido (excepto constantes `static final`).

### 3. "Que es una effectively final variable?"

Es una variable local cuyo valor no cambia despues de la inicializacion. No necesita la palabra clave `final`, pero el compilador la trata como si fuera final. Es necesaria para que las clases locales, anonimas y lambdas la capturen.

### 4. "Cuantos archivos .class genera una clase con inner classes?"

Uno por cada clase: `Externa.class`, `Externa$Interna.class`, `Externa$1.class` (anonima), `Externa$1Local.class` (local). Las lambdas NO generan archivos .class adicionales (usan `invokedynamic`).

### 5. "Cuando usar una clase anonima en lugar de una lambda?"

Cuando necesitas: implementar una interfaz con multiples metodos abstractos, extender una clase concreta, tener campos propios, o cuando `this` debe referirse a la instancia creada (no a la clase contenedora).

### 6. "Que referencia tiene `this` en una lambda vs una clase anonima?"

En una **lambda**, `this` se refiere a la instancia de la clase contenedora. En una **clase anonima**, `this` se refiere a la instancia de la propia clase anonima. Para acceder a la clase externa desde una anonima, se usa `ClaseExterna.this`.

---

## Ejercicios propuestos

### Nivel basico

1. **Inner class Iterator**: Crea una clase `MiLista<T>` con un arreglo interno y una inner class `MiIterador` que implemente `Iterator<T>`. La inner class debe acceder al arreglo de la clase externa.

2. **Static nested Builder**: Crea una clase `Email` con campos: de, para, cc, asunto, cuerpo, prioridad, adjuntos. Implementa un Builder como static nested class con fluent API.

### Nivel intermedio

3. **Records locales en procesamiento**: Crea un servicio que procese una lista de ventas y use records locales para calcular estadisticas intermedias: ventas por region, vendedor del mes, producto mas vendido.

4. **Comparadores con diferentes estrategias**: Crea una clase `OrdenadorProductos` que tenga varias static nested classes implementando `Comparator<Producto>`: por nombre, por precio, por stock, por fecha. Compara con el enfoque funcional usando lambdas.

### Nivel avanzado

5. **Mini framework de eventos**: Crea un `EventBus` con inner classes para `Subscription`, static nested class para `Event`, y usa clases anonimas/lambdas como handlers. Implementa publicacion, suscripcion y desuscripcion.

6. **Pipeline de procesamiento**: Implementa un pipeline con static nested classes `Stage<I,O>` y un `PipelineBuilder`. Cada stage transforma datos de tipo I a tipo O. El pipeline completo debe ser type-safe.

---

## Checklist final

- [ ] Conozco los cuatro tipos de clases internas en Java
- [ ] Entiendo la diferencia entre inner class y static nested class
- [ ] Se cuando usar cada tipo de clase interna
- [ ] Comprendo el concepto de effectively final para variables locales
- [ ] Se implementar el patron Builder con static nested class
- [ ] Conozco la diferencia de `this` entre lambdas y clases anonimas
- [ ] Prefiero lambdas sobre clases anonimas para interfaces funcionales
- [ ] Se los riesgos de memory leak con inner classes
- [ ] Puedo usar records locales para datos temporales
- [ ] Entiendo que archivos .class se generan para cada tipo de clase interna

---

## Enlaces oficiales

- [Nested Classes - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/java/javaOO/nested.html)
- [Inner Class Example - Oracle](https://docs.oracle.com/javase/tutorial/java/javaOO/innerclasses.html)
- [Anonymous Classes - Oracle](https://docs.oracle.com/javase/tutorial/java/javaOO/anonymousclasses.html)
- [Local Classes - Oracle](https://docs.oracle.com/javase/tutorial/java/javaOO/localclasses.html)
- [Lambda Expressions - Oracle](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)
- [Java Language Specification - Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html)
- [Effective Java, Item 24: Favor static member classes over nonstatic](https://www.oreilly.com/library/view/effective-java/9780134686097/)
