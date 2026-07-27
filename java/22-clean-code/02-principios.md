# Principios DRY, KISS y YAGNI

## Tabla de Contenidos

- [DRY - Don't Repeat Yourself](#dry---dont-repeat-yourself)
- [KISS - Keep It Simple, Stupid](#kiss---keep-it-simple-stupid)
- [YAGNI - You Ain't Gonna Need It](#yagni---you-aint-gonna-need-it)
- [Otros Principios Importantes](#otros-principios-importantes)
- [Ley de Demeter](#ley-de-demeter)
- [Principio de Minima Sorpresa](#principio-de-minima-sorpresa)
- [Composicion sobre Herencia](#composicion-sobre-herencia)
- [Checklist de Principios](#checklist-de-principios)
- [Ejercicios](#ejercicios)

---

## DRY - Don't Repeat Yourself

> "Every piece of knowledge must have a single, unambiguous, authoritative representation within a system." - Andy Hunt & Dave Thomas, The Pragmatic Programmer

DRY no se trata solo de no duplicar codigo. Se trata de no duplicar **conocimiento**. Un cambio en una regla de negocio deberia requerir un cambio en un solo lugar.

### Violaciones Comunes de DRY

```java
// === MAL: Validacion duplicada en multiples lugares ===

@RestController
public class UsuarioController {

    @PostMapping("/usuarios")
    public ResponseEntity<?> crear(@RequestBody UsuarioRequest req) {
        // Validacion duplicada aqui
        if (req.email() == null || !req.email().contains("@")) {
            return ResponseEntity.badRequest().body("Email invalido");
        }
        if (req.nombre() == null || req.nombre().length() < 2) {
            return ResponseEntity.badRequest().body("Nombre muy corto");
        }
        // ...
    }

    @PutMapping("/usuarios/{id}")
    public ResponseEntity<?> actualizar(@PathVariable Long id, @RequestBody UsuarioRequest req) {
        // Misma validacion duplicada aqui
        if (req.email() == null || !req.email().contains("@")) {
            return ResponseEntity.badRequest().body("Email invalido");
        }
        if (req.nombre() == null || req.nombre().length() < 2) {
            return ResponseEntity.badRequest().body("Nombre muy corto");
        }
        // ...
    }
}

// === BIEN: Validacion centralizada con Bean Validation ===

public record UsuarioRequest(
    @NotBlank(message = "El nombre es obligatorio")
    @Size(min = 2, max = 100, message = "El nombre debe tener entre 2 y 100 caracteres")
    String nombre,

    @NotBlank(message = "El email es obligatorio")
    @Email(message = "Email invalido")
    String email
) {}

@RestController
public class UsuarioController {

    @PostMapping("/usuarios")
    public ResponseEntity<?> crear(@Valid @RequestBody UsuarioRequest req) {
        // La validacion se aplica automaticamente por @Valid
        return ResponseEntity.ok(service.crear(req));
    }

    @PutMapping("/usuarios/{id}")
    public ResponseEntity<?> actualizar(@PathVariable Long id,
                                         @Valid @RequestBody UsuarioRequest req) {
        return ResponseEntity.ok(service.actualizar(id, req));
    }
}
```

### Logica de Negocio Duplicada

```java
// === MAL: Calculo de precio duplicado ===
public class PedidoService {
    public BigDecimal calcularTotal(Pedido pedido) {
        BigDecimal subtotal = pedido.getItems().stream()
            .map(item -> item.getPrecio().multiply(BigDecimal.valueOf(item.getCantidad())))
            .reduce(BigDecimal.ZERO, BigDecimal::add);
        BigDecimal impuesto = subtotal.multiply(new BigDecimal("0.21"));
        return subtotal.add(impuesto);
    }
}

public class FacturaService {
    public BigDecimal calcularTotalFactura(Factura factura) {
        // Misma logica duplicada
        BigDecimal subtotal = factura.getLineas().stream()
            .map(linea -> linea.getPrecio().multiply(BigDecimal.valueOf(linea.getCantidad())))
            .reduce(BigDecimal.ZERO, BigDecimal::add);
        BigDecimal impuesto = subtotal.multiply(new BigDecimal("0.21"));
        return subtotal.add(impuesto);
    }
}

// === BIEN: Extraer logica comun ===
public class CalculadorPrecios {

    private static final BigDecimal TASA_IVA = new BigDecimal("0.21");

    public static BigDecimal calcularSubtotal(List<LineaItem> items) {
        return items.stream()
            .map(item -> item.precio().multiply(BigDecimal.valueOf(item.cantidad())))
            .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    public static BigDecimal calcularIVA(BigDecimal subtotal) {
        return subtotal.multiply(TASA_IVA).setScale(2, RoundingMode.HALF_UP);
    }

    public static BigDecimal calcularTotal(List<LineaItem> items) {
        BigDecimal subtotal = calcularSubtotal(items);
        return subtotal.add(calcularIVA(subtotal));
    }
}

// Interfaz comun para items con precio
public interface LineaItem {
    BigDecimal precio();
    int cantidad();
}
```

### Constantes Magicas Duplicadas

```java
// === MAL: Numeros magicos repetidos ===
public class UsuarioService {
    public void validarPassword(String password) {
        if (password.length() < 8) { throw new ValidationException("..."); }
    }
}

public class RegistroService {
    public void validar(String password) {
        if (password.length() < 8) { throw new ValidationException("..."); }
    }
}

// === BIEN: Constantes centralizadas ===
public final class Constraints {
    public static final int PASSWORD_MIN_LENGTH = 8;
    public static final int PASSWORD_MAX_LENGTH = 128;
    public static final int NOMBRE_MIN_LENGTH = 2;
    public static final int NOMBRE_MAX_LENGTH = 100;
    public static final int MAX_INTENTOS_LOGIN = 5;
    public static final Duration BLOQUEO_DURACION = Duration.ofMinutes(30);

    private Constraints() {} // No instanciable
}
```

### Cuando la Duplicacion es Aceptable

```java
// A veces lo que PARECE duplicacion no lo es:
// Dos piezas de codigo pueden ser identicas hoy pero evolucionar por separado

// Ejemplo: DTO de entrada y DTO de salida pueden tener los mismos campos
// pero cambian por razones distintas

// Request DTO: cambia cuando cambian los requisitos de la API de entrada
public record CrearProductoRequest(String nombre, BigDecimal precio) {}

// Response DTO: cambia cuando cambia la representacion de la API de salida
public record ProductoResponse(Long id, String nombre, BigDecimal precio) {}

// No forzar DRY creando un solo DTO para ambos propositos
// Eso acopla entrada y salida
```

---

## KISS - Keep It Simple, Stupid

> La solucion mas simple que funciona es casi siempre la mejor.

### Sobreingenieria

```java
// === MAL: Sobreingenieria para un problema simple ===

// Interfaz innecesaria (solo hay una implementacion)
public interface StringFormatter {
    String format(String input);
}

// Factory innecesaria
public class StringFormatterFactory {
    public static StringFormatter create(String type) {
        return switch (type) {
            case "upper" -> new UpperCaseFormatter();
            default -> throw new IllegalArgumentException();
        };
    }
}

// Implementacion
public class UpperCaseFormatter implements StringFormatter {
    @Override
    public String format(String input) {
        return input.toUpperCase();
    }
}

// === BIEN: Simple y directo ===
String resultado = texto.toUpperCase();

// Solo crear abstracciones cuando hay una necesidad REAL:
// - Multiples implementaciones
// - Necesidad de testear con mocks
// - Regla de 3: si se repite 3 veces, abstraer
```

### Condiciones Complejas

```java
// === MAL: Condicion incomprensible ===
if (user != null && user.getRole() != null &&
    (user.getRole().equals("ADMIN") || user.getRole().equals("SUPER_ADMIN")) &&
    user.isActive() && !user.isBlocked() &&
    user.getLastLogin() != null &&
    user.getLastLogin().isAfter(LocalDateTime.now().minusDays(90))) {
    // permitir acceso
}

// === BIEN: Extraer a metodos con nombres descriptivos ===
if (tienePermisoAdmin(user) && estaCuentaActiva(user) && haIniciadoSesionRecientemente(user)) {
    // permitir acceso
}

private boolean tienePermisoAdmin(User user) {
    return user != null && user.getRole() != null &&
        Set.of("ADMIN", "SUPER_ADMIN").contains(user.getRole());
}

private boolean estaCuentaActiva(User user) {
    return user.isActive() && !user.isBlocked();
}

private boolean haIniciadoSesionRecientemente(User user) {
    return user.getLastLogin() != null &&
        user.getLastLogin().isAfter(LocalDateTime.now().minusDays(90));
}
```

### Flujos Complejos

```java
// === MAL: Stream complejo e ilegible ===
var resultado = pedidos.stream()
    .filter(p -> p.getEstado() != EstadoPedido.CANCELADO)
    .flatMap(p -> p.getItems().stream())
    .filter(i -> i.getCategoria().equals("ELECTRONICA"))
    .collect(Collectors.groupingBy(
        i -> i.getProveedor(),
        Collectors.collectingAndThen(
            Collectors.toList(),
            items -> items.stream()
                .map(i -> i.getPrecio().multiply(BigDecimal.valueOf(i.getCantidad())))
                .reduce(BigDecimal.ZERO, BigDecimal::add)
        )
    ));

// === BIEN: Dividir en pasos claros ===
List<Pedido> pedidosActivos = pedidos.stream()
    .filter(p -> p.getEstado() != EstadoPedido.CANCELADO)
    .toList();

List<ItemPedido> itemsElectronica = pedidosActivos.stream()
    .flatMap(p -> p.getItems().stream())
    .filter(i -> i.getCategoria().equals("ELECTRONICA"))
    .toList();

Map<String, BigDecimal> totalPorProveedor = new HashMap<>();
for (ItemPedido item : itemsElectronica) {
    BigDecimal subtotal = item.getPrecio().multiply(BigDecimal.valueOf(item.getCantidad()));
    totalPorProveedor.merge(item.getProveedor(), subtotal, BigDecimal::add);
}
```

---

## YAGNI - You Ain't Gonna Need It

> No implementes algo hasta que realmente lo necesites. La funcionalidad especulativa es la fuente principal de complejidad innecesaria.

### Ejemplos

```java
// === MAL: Abstraccion prematura "por si acaso" ===

// "Alguna vez podriamos necesitar soportar otro tipo de base de datos"
public interface DatabaseAdapter {
    void save(Object entity);
    Object findById(String id);
}

public class PostgresAdapter implements DatabaseAdapter { /* ... */ }
public class MongoAdapter implements DatabaseAdapter { /* ... */ }      // Nunca se usa
public class CassandraAdapter implements DatabaseAdapter { /* ... */ }  // Nunca se usa

// === BIEN: Implementar solo lo que se necesita HOY ===
// Usa JPA directo. Si algun dia necesitas otro adaptador, lo creas entonces.
@Repository
public interface ProductoRepository extends JpaRepository<Producto, Long> { }


// === MAL: Parametros de configuracion "por si acaso" ===
public class EmailService {
    private final boolean enableRetry;        // Nunca se usa
    private final int maxRetries;             // Nunca se usa
    private final boolean enableTemplating;   // Nunca se usa
    private final String templateEngine;      // Nunca se usa
    private final boolean enableBcc;          // Nunca se usa
    private final int batchSize;              // Nunca se usa
    // 20 parametros mas que nadie configura...
}

// === BIEN: Solo lo necesario ===
public class EmailService {
    private final JavaMailSender mailSender;
    private final String fromAddress;

    public void enviar(String to, String subject, String body) {
        // Implementacion directa
    }
}
// Cuando REALMENTE necesites retry, lo agregas con @Retryable


// === MAL: Endpoints "por si acaso" ===
@RestController
@RequestMapping("/api/productos")
public class ProductoController {
    @GetMapping
    public List<Producto> listar() { /* necesario */ }

    @GetMapping("/{id}")
    public Producto obtener(@PathVariable Long id) { /* necesario */ }

    @PostMapping
    public Producto crear(@RequestBody Producto p) { /* necesario */ }

    @PutMapping("/{id}")
    public Producto actualizar(...) { /* no se usa aun, pero "por si acaso" */ }

    @PatchMapping("/{id}")
    public Producto actualizarParcial(...) { /* no se usa */ }

    @DeleteMapping("/{id}")
    public void eliminar(...) { /* no se usa */ }

    @GetMapping("/export/csv")
    public void exportarCSV(...) { /* nadie lo pidio */ }

    @GetMapping("/export/pdf")
    public void exportarPDF(...) { /* nadie lo pidio */ }

    @GetMapping("/statistics")
    public Map<String, Object> estadisticas() { /* nadie lo pidio */ }
}

// === BIEN: Solo los endpoints que el cliente necesita ahora ===
@RestController
@RequestMapping("/api/productos")
public class ProductoController {
    @GetMapping
    public Page<ProductoResponse> listar(Pageable pageable) { /* necesario */ }

    @GetMapping("/{id}")
    public ProductoResponse obtener(@PathVariable Long id) { /* necesario */ }

    @PostMapping
    public ProductoResponse crear(@Valid @RequestBody CrearProductoRequest req) { /* necesario */ }
}
```

---

## Otros Principios Importantes

## Ley de Demeter

> "Solo habla con tus amigos inmediatos." Un metodo solo deberia llamar metodos de:
> 1. Su propia clase
> 2. Objetos creados dentro del metodo
> 3. Objetos pasados como parametros
> 4. Atributos de la clase

```java
// === MAL: Train wreck (cadena de llamadas) ===
String ciudad = pedido.getCliente().getDireccion().getCiudad().getNombre();
// Si cualquier elemento es null, NullPointerException
// Ademas, el metodo conoce la estructura interna de 4 clases

// === BIEN: Delegar al objeto ===
String ciudad = pedido.getCiudadEntrega();

// En la clase Pedido:
public class Pedido {
    private Cliente cliente;
    private Direccion direccionEntrega;

    public String getCiudadEntrega() {
        return direccionEntrega != null ? direccionEntrega.getCiudadNombre() : "No especificada";
    }
}

// O usar Optional para manejar nulls
String ciudad = Optional.ofNullable(pedido)
    .map(Pedido::getDireccion)
    .map(Direccion::getCiudad)
    .map(Ciudad::getNombre)
    .orElse("Desconocida");
```

---

## Principio de Minima Sorpresa

> El codigo debe comportarse como el lector espera. Los nombres deben reflejar exactamente lo que hace el metodo.

```java
// === MAL: Metodo con efecto secundario inesperado ===
public class UsuarioService {

    // El nombre dice "verificar" pero tambien modifica estado
    public boolean verificarPassword(String email, String password) {
        Usuario usuario = repository.findByEmail(email).orElseThrow();

        if (encoder.matches(password, usuario.getPassword())) {
            // Efecto secundario: actualiza ultimo login (no esperado por el nombre)
            usuario.setUltimoLogin(LocalDateTime.now());
            repository.save(usuario);
            return true;
        }

        // Efecto secundario: incrementa intentos fallidos (no esperado)
        usuario.setIntentosFallidos(usuario.getIntentosFallidos() + 1);
        if (usuario.getIntentosFallidos() >= 5) {
            usuario.setBloqueado(true);  // Bloquea la cuenta!
        }
        repository.save(usuario);
        return false;
    }
}

// === BIEN: Nombres que reflejan el comportamiento real ===
public class AuthenticationService {

    // El nombre indica claramente que intenta autenticar (no solo verificar)
    public AuthResult autenticar(String email, String password) {
        Usuario usuario = repository.findByEmail(email)
            .orElseThrow(() -> new AuthenticationException("Credenciales invalidas"));

        if (usuario.isBloqueado()) {
            return AuthResult.bloqueado("Cuenta bloqueada por multiples intentos fallidos");
        }

        if (encoder.matches(password, usuario.getPassword())) {
            registrarLoginExitoso(usuario);
            return AuthResult.exitoso(usuario);
        }

        registrarLoginFallido(usuario);
        return AuthResult.fallido("Credenciales invalidas");
    }

    private void registrarLoginExitoso(Usuario usuario) {
        usuario.setUltimoLogin(LocalDateTime.now());
        usuario.setIntentosFallidos(0);
        repository.save(usuario);
    }

    private void registrarLoginFallido(Usuario usuario) {
        usuario.setIntentosFallidos(usuario.getIntentosFallidos() + 1);
        if (usuario.getIntentosFallidos() >= MAX_INTENTOS) {
            usuario.setBloqueado(true);
        }
        repository.save(usuario);
    }
}
```

---

## Composicion sobre Herencia

> Preferir la composicion de objetos sobre la herencia de clases. La herencia crea acoplamiento fuerte entre padre e hijo.

```java
// === MAL: Herencia profunda ===
public abstract class BaseEntity { /* id, createdAt, updatedAt */ }
public abstract class AuditableEntity extends BaseEntity { /* createdBy, updatedBy */ }
public abstract class SoftDeletableEntity extends AuditableEntity { /* deleted, deletedAt */ }
public abstract class VersionedEntity extends SoftDeletableEntity { /* version */ }
public class Producto extends VersionedEntity { /* nombre, precio */ }
// 5 niveles de herencia - dificil de mantener y entender

// === BIEN: Composicion con embeddables ===
@Entity
public class Producto {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nombre;
    private BigDecimal precio;

    @Embedded
    private Auditoria auditoria;  // Composicion

    @Column(name = "eliminado")
    private boolean eliminado = false;

    @Version
    private Long version;
}

@Embeddable
public class Auditoria {
    @Column(name = "creado_por")
    private String creadoPor;

    @Column(name = "fecha_creacion")
    private LocalDateTime fechaCreacion;

    @Column(name = "modificado_por")
    private String modificadoPor;

    @Column(name = "fecha_modificacion")
    private LocalDateTime fechaModificacion;
}

// === BIEN: Composicion con interfaces y delegacion ===
// En vez de heredar comportamiento, inyectar servicios

public interface Notifiable {
    void notificar(String mensaje);
}

public interface Auditable {
    void registrarAccion(String accion, String usuario);
}

@Service
public class PedidoService {
    private final Notifiable notificador;
    private final Auditable auditor;

    // Composicion: inyectar comportamientos
    public PedidoService(Notifiable notificador, Auditable auditor) {
        this.notificador = notificador;
        this.auditor = auditor;
    }

    public Pedido crear(CrearPedidoRequest req) {
        Pedido pedido = /* crear pedido */;
        auditor.registrarAccion("CREAR_PEDIDO", req.usuario());
        notificador.notificar("Nuevo pedido: " + pedido.getId());
        return pedido;
    }
}
```

---

## Checklist de Principios

- [ ] **DRY**: No hay logica de negocio duplicada en el proyecto
- [ ] **DRY**: Las constantes estan centralizadas, no hay numeros magicos
- [ ] **DRY**: Las validaciones estan en un solo lugar (Bean Validation)
- [ ] **KISS**: Los metodos tienen menos de 20 lineas
- [ ] **KISS**: Las condiciones son simples o estan extraidas a metodos descriptivos
- [ ] **KISS**: Los streams son legibles sin comentarios explicativos
- [ ] **KISS**: No hay abstracciones innecesarias (interfaces con una sola implementacion sin motivo)
- [ ] **YAGNI**: No hay codigo comentado "por si acaso"
- [ ] **YAGNI**: No hay endpoints, parametros o clases que nadie usa
- [ ] **YAGNI**: No hay abstracciones para problemas que no existen
- [ ] **Demeter**: No hay cadenas de getters (train wrecks)
- [ ] **Minima Sorpresa**: Los nombres reflejan exactamente lo que hace el metodo
- [ ] **Minima Sorpresa**: No hay efectos secundarios ocultos
- [ ] **Composicion**: La herencia no supera 2 niveles
- [ ] **Composicion**: Se prefiere inyectar comportamiento sobre heredarlo

---

## Ejercicios

### Ejercicio 1: Eliminar Duplicacion
Dado un servicio con logica duplicada en `PedidoService`, `FacturaService` y `DevolucionService` para calcular totales con impuestos, refactorizar para eliminar la duplicacion sin romper el principio de responsabilidad unica.

### Ejercicio 2: Simplificar Codigo Complejo
Tomar un metodo con 50+ lineas, multiples if/else anidados y streams complejos. Refactorizar aplicando KISS: extraer metodos, simplificar condiciones, dividir el stream.

### Ejercicio 3: Detectar YAGNI
Revisar un proyecto Spring Boot y detectar:
- Endpoints que nadie consume
- Interfaces con una sola implementacion sin razon
- Parametros de configuracion que nunca se cambian
- Clases o metodos sin referencias
Documentar cada caso y justificar si se debe eliminar o mantener.
