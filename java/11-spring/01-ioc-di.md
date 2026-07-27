# 01 — Inversión de Control (IoC) y Dependency Injection (DI)

> **Spring Framework 6.x · Java 21**
> Fundamento absoluto del ecosistema Spring: entender cómo el contenedor gestiona objetos y sus dependencias.

---

## Tabla de Contenidos

1. [¿Qué es IoC?](#1-qué-es-ioc)
2. [¿Qué es Dependency Injection?](#2-qué-es-dependency-injection)
3. [Tipos de Inyección](#3-tipos-de-inyección)
4. [@Autowired en profundidad](#4-autowired-en-profundidad)
5. [@Qualifier](#5-qualifier)
6. [@Primary](#6-primary)
7. [Inyección con interfaces](#7-inyección-con-interfaces)
8. [Inyección de colecciones](#8-inyección-de-colecciones)
9. [Errores comunes en entrevistas](#9-errores-comunes-en-entrevistas)
10. [Ejercicios](#10-ejercicios)
11. [FAQ](#11-faq)

---

## 1. ¿Qué es IoC?

**Inversión de Control (Inversion of Control)** es un principio de diseño en el que el control de la creación y gestión de objetos se delega a un contenedor o framework, en lugar de que el código de la aplicación lo haga directamente.

### Sin IoC (acoplamiento directo)

```java
// El servicio crea su propia dependencia — ACOPLADO
public class PedidoService {

    // El servicio decide QUÉ implementación usar y CUÁNDO crearla
    private final PedidoRepository repository = new PedidoRepositoryJpa();

    public Pedido buscarPorId(Long id) {
        return repository.findById(id)
                .orElseThrow(() -> new PedidoNoEncontradoException(id));
    }
}
```

### Con IoC (desacoplamiento)

```java
// El contenedor Spring inyecta la dependencia — DESACOPLADO
@Service
public class PedidoService {

    // El servicio NO sabe qué implementación recibirá
    private final PedidoRepository repository;

    // Spring inyecta la implementación correcta
    public PedidoService(PedidoRepository repository) {
        this.repository = repository;
    }

    public Pedido buscarPorId(Long id) {
        return repository.findById(id)
                .orElseThrow(() -> new PedidoNoEncontradoException(id));
    }
}
```

### Diagrama: Sin IoC vs Con IoC

```mermaid
graph LR
    subgraph "Sin IoC"
        A1[PedidoService] -->|crea| B1[PedidoRepositoryJpa]
        A1 -->|conoce| B1
    end

    subgraph "Con IoC"
        C[Spring Container] -->|inyecta| A2[PedidoService]
        C -->|gestiona| B2[PedidoRepository]
        A2 -.->|usa interfaz| B2
    end
```

### Beneficios de IoC

| Beneficio | Descripción |
|-----------|-------------|
| **Desacoplamiento** | Las clases no conocen las implementaciones concretas |
| **Testabilidad** | Se pueden inyectar mocks fácilmente en tests |
| **Flexibilidad** | Cambiar implementaciones sin modificar código cliente |
| **Mantenibilidad** | Código más limpio y con responsabilidades claras |
| **Reutilización** | Los componentes son independientes y reutilizables |

---

## 2. ¿Qué es Dependency Injection?

**DI** es la técnica concreta mediante la cual se implementa IoC. El contenedor Spring **inyecta** las dependencias que un bean necesita, en lugar de que el bean las busque o las cree.

```mermaid
graph TB
    subgraph "Contenedor Spring (IoC Container)"
        direction TB
        BF[BeanFactory] --> AC[ApplicationContext]
        AC --> |"registra"| B1["@Service PedidoService"]
        AC --> |"registra"| B2["@Repository PedidoRepository"]
        AC --> |"registra"| B3["@Component EmailSender"]
    end

    AC -->|"inyecta B2 en B1"| B1
    AC -->|"inyecta B3 en B1"| B1

    style AC fill:#4CAF50,color:#fff
```

### Principio SOLID: Dependency Inversion

DI implementa la **D** de SOLID (Dependency Inversion Principle):

- Los módulos de alto nivel **no dependen** de módulos de bajo nivel.
- Ambos dependen de **abstracciones** (interfaces).

```java
// INTERFAZ — la abstracción
public interface NotificacionService {
    void enviar(String destinatario, String mensaje);
}

// IMPLEMENTACIÓN 1 — módulo de bajo nivel
@Service("emailNotificacion")
public class EmailNotificacionService implements NotificacionService {

    private final JavaMailSender mailSender;

    public EmailNotificacionService(JavaMailSender mailSender) {
        this.mailSender = mailSender;
    }

    @Override
    public void enviar(String destinatario, String mensaje) {
        // Lógica de envío de email corporativo
        SimpleMailMessage mail = new SimpleMailMessage();
        mail.setTo(destinatario);
        mail.setSubject("Notificación del Sistema");
        mail.setText(mensaje);
        mailSender.send(mail);
    }
}

// IMPLEMENTACIÓN 2 — módulo de bajo nivel
@Service("smsNotificacion")
public class SmsNotificacionService implements NotificacionService {

    private final SmsGateway gateway;

    public SmsNotificacionService(SmsGateway gateway) {
        this.gateway = gateway;
    }

    @Override
    public void enviar(String destinatario, String mensaje) {
        // Lógica de envío de SMS
        gateway.sendSms(destinatario, mensaje);
    }
}
```

---

## 3. Tipos de Inyección

Spring soporta tres formas de inyectar dependencias. Cada una tiene ventajas y desventajas.

### 3.1 Inyección por Constructor (RECOMENDADA)

```java
@Service
public class FacturacionService {

    // Campos finales — inmutabilidad garantizada
    private final ClienteRepository clienteRepository;
    private final ProductoRepository productoRepository;
    private final ImpuestoCalculador impuestoCalculador;

    // Spring inyecta todas las dependencias por constructor
    // Desde Spring 4.3, @Autowired es OPCIONAL si solo hay un constructor
    public FacturacionService(
            ClienteRepository clienteRepository,
            ProductoRepository productoRepository,
            ImpuestoCalculador impuestoCalculador) {
        this.clienteRepository = clienteRepository;
        this.productoRepository = productoRepository;
        this.impuestoCalculador = impuestoCalculador;
    }

    public Factura generarFactura(Long clienteId, List<Long> productoIds) {
        Cliente cliente = clienteRepository.findById(clienteId)
                .orElseThrow(() -> new ClienteNoEncontradoException(clienteId));

        List<Producto> productos = productoRepository.findAllById(productoIds);

        BigDecimal subtotal = productos.stream()
                .map(Producto::getPrecio)
                .reduce(BigDecimal.ZERO, BigDecimal::add);

        BigDecimal impuesto = impuestoCalculador.calcular(subtotal, cliente.getRegionFiscal());

        return Factura.builder()
                .cliente(cliente)
                .productos(productos)
                .subtotal(subtotal)
                .impuesto(impuesto)
                .total(subtotal.add(impuesto))
                .fecha(LocalDateTime.now())
                .build();
    }
}
```

### 3.2 Inyección por Setter

```java
@Service
public class ReporteService {

    // Campos NO son final — se pueden cambiar después
    private ReporteRepository reporteRepository;
    private ExportadorPdf exportadorPdf;

    // Inyección por setter — dependencia OPCIONAL o reconfigurable
    @Autowired
    public void setReporteRepository(ReporteRepository reporteRepository) {
        this.reporteRepository = reporteRepository;
    }

    @Autowired(required = false) // Dependencia opcional
    public void setExportadorPdf(ExportadorPdf exportadorPdf) {
        this.exportadorPdf = exportadorPdf;
    }

    public byte[] exportar(Long reporteId) {
        Reporte reporte = reporteRepository.findById(reporteId)
                .orElseThrow(() -> new ReporteNoEncontradoException(reporteId));

        if (exportadorPdf != null) {
            return exportadorPdf.exportar(reporte);
        }

        // Fallback si no hay exportador PDF disponible
        return reporte.getContenido().getBytes(StandardCharsets.UTF_8);
    }
}
```

### 3.3 Inyección por Campo (Field Injection) — NO RECOMENDADA

```java
@Service
public class AuditoriaService {

    // Inyección directa en campo — usa reflexión
    @Autowired
    private AuditoriaRepository auditoriaRepository;

    @Autowired
    private UsuarioService usuarioService;

    // NO se pueden hacer los campos 'final'
    // NO se puede construir el objeto sin Spring (difícil de testear)

    public void registrarAccion(String accion) {
        Usuario usuario = usuarioService.obtenerUsuarioActual();
        Auditoria registro = new Auditoria(usuario, accion, Instant.now());
        auditoriaRepository.save(registro);
    }
}
```

### Comparativa de Tipos de Inyección

| Característica | Constructor | Setter | Campo |
|---------------|-------------|--------|-------|
| **Inmutabilidad** | Sí (`final`) | No | No |
| **Dependencias obligatorias** | Sí (fallo al arrancar) | No | No |
| **Testabilidad sin Spring** | Excelente | Buena | Mala |
| **Detección de acoplamiento excesivo** | Sí (constructor largo) | No | No |
| **Inyección circular** | Error al arrancar | Funciona | Funciona |
| **Recomendación Spring** | **Preferida** | Opcional | Evitar |

---

## 4. @Autowired en Profundidad

`@Autowired` le indica a Spring que debe resolver e inyectar la dependencia automáticamente.

### Reglas de resolución

```mermaid
graph TD
    A["@Autowired en un campo/constructor/setter"] --> B{"¿Hay exactamente 1 bean del tipo?"}
    B -->|Sí| C["Inyecta ese bean"]
    B -->|No| D{"¿Hay @Qualifier?"}
    D -->|Sí| E["Inyecta el bean con ese nombre"]
    D -->|No| F{"¿Hay @Primary?"}
    F -->|Sí| G["Inyecta el @Primary"]
    F -->|No| H{"¿Coincide el nombre del parámetro con un bean?"}
    H -->|Sí| I["Inyecta por coincidencia de nombre"]
    H -->|No| J["NoUniqueBeanDefinitionException"]

    style C fill:#4CAF50,color:#fff
    style E fill:#4CAF50,color:#fff
    style G fill:#4CAF50,color:#fff
    style I fill:#4CAF50,color:#fff
    style J fill:#F44336,color:#fff
```

### @Autowired con `required = false`

```java
@Service
public class CatalogoService {

    private final ProductoRepository productoRepository;
    private CacheManager cacheManager; // Puede ser null

    // Constructor obligatorio
    public CatalogoService(ProductoRepository productoRepository) {
        this.productoRepository = productoRepository;
    }

    // Dependencia opcional — no falla si no existe el bean
    @Autowired(required = false)
    public void setCacheManager(CacheManager cacheManager) {
        this.cacheManager = cacheManager;
    }

    // Alternativa moderna con Optional
    @Autowired
    public void configurarCache(Optional<CacheManager> cacheManager) {
        this.cacheManager = cacheManager.orElse(null);
    }
}
```

---

## 5. @Qualifier

Cuando hay **múltiples beans del mismo tipo**, `@Qualifier` selecciona cuál inyectar por nombre.

```java
// Dos implementaciones de la misma interfaz
public interface PasarelaPago {
    ResultadoPago procesar(OrdenPago orden);
}

@Service("stripe")
public class StripePasarelaPago implements PasarelaPago {
    @Override
    public ResultadoPago procesar(OrdenPago orden) {
        // Integración con API de Stripe
        return new ResultadoPago("STRIPE-" + UUID.randomUUID(), EstadoPago.APROBADO);
    }
}

@Service("paypal")
public class PaypalPasarelaPago implements PasarelaPago {
    @Override
    public ResultadoPago procesar(OrdenPago orden) {
        // Integración con API de PayPal
        return new ResultadoPago("PP-" + UUID.randomUUID(), EstadoPago.APROBADO);
    }
}

// Uso con @Qualifier para elegir implementación específica
@Service
public class PagoService {

    private final PasarelaPago pasarelaPrincipal;
    private final PasarelaPago pasarelaSecundaria;

    public PagoService(
            @Qualifier("stripe") PasarelaPago pasarelaPrincipal,
            @Qualifier("paypal") PasarelaPago pasarelaSecundaria) {
        this.pasarelaPrincipal = pasarelaPrincipal;
        this.pasarelaSecundaria = pasarelaSecundaria;
    }

    public ResultadoPago procesarPago(OrdenPago orden) {
        try {
            return pasarelaPrincipal.procesar(orden);
        } catch (PasarelaException e) {
            // Fallback a la pasarela secundaria
            return pasarelaSecundaria.procesar(orden);
        }
    }
}
```

### @Qualifier personalizado

```java
// Crear un qualifier personalizado — más legible y type-safe
@Target({ElementType.FIELD, ElementType.PARAMETER, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@Qualifier
public @interface PasarelaPrincipal {
}

@Target({ElementType.FIELD, ElementType.PARAMETER, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@Qualifier
public @interface PasarelaSecundaria {
}

// Marcar las implementaciones
@Service
@PasarelaPrincipal
public class StripePasarelaPago implements PasarelaPago { /* ... */ }

@Service
@PasarelaSecundaria
public class PaypalPasarelaPago implements PasarelaPago { /* ... */ }

// Inyectar con el qualifier personalizado
@Service
public class PagoService {

    public PagoService(
            @PasarelaPrincipal PasarelaPago principal,
            @PasarelaSecundaria PasarelaPago secundaria) {
        // Más legible que @Qualifier("stripe")
    }
}
```

---

## 6. @Primary

`@Primary` marca un bean como el **candidato predeterminado** cuando hay ambigüedad.

```java
public interface AlmacenamientoService {
    String guardar(byte[] datos, String nombre);
    byte[] recuperar(String clave);
}

// Bean PRIMARIO — se inyectará por defecto
@Service
@Primary
public class S3AlmacenamientoService implements AlmacenamientoService {

    private final AmazonS3 s3Client;

    public S3AlmacenamientoService(AmazonS3 s3Client) {
        this.s3Client = s3Client;
    }

    @Override
    public String guardar(byte[] datos, String nombre) {
        // Almacenamiento en Amazon S3 — producción
        s3Client.putObject("mi-bucket", nombre, new ByteArrayInputStream(datos), new ObjectMetadata());
        return "s3://mi-bucket/" + nombre;
    }

    @Override
    public byte[] recuperar(String clave) {
        S3Object object = s3Client.getObject("mi-bucket", clave);
        return object.getObjectContent().readAllBytes();
    }
}

// Bean secundario — solo se usa si se pide explícitamente con @Qualifier
@Service("localStorage")
public class LocalAlmacenamientoService implements AlmacenamientoService {

    @Override
    public String guardar(byte[] datos, String nombre) {
        // Almacenamiento local — solo para desarrollo
        Path path = Path.of("/tmp/storage", nombre);
        Files.write(path, datos);
        return path.toString();
    }

    @Override
    public byte[] recuperar(String clave) {
        return Files.readAllBytes(Path.of(clave));
    }
}

// Este servicio recibe S3 automáticamente (es @Primary)
@Service
public class DocumentoService {

    private final AlmacenamientoService almacenamiento; // Recibe S3

    public DocumentoService(AlmacenamientoService almacenamiento) {
        this.almacenamiento = almacenamiento;
    }
}

// Este servicio pide explícitamente localStorage
@Service
public class CacheLocalService {

    private final AlmacenamientoService almacenamiento;

    public CacheLocalService(@Qualifier("localStorage") AlmacenamientoService almacenamiento) {
        this.almacenamiento = almacenamiento;
    }
}
```

### @Primary vs @Qualifier

| Aspecto | @Primary | @Qualifier |
|---------|----------|-----------|
| **Alcance** | Global — afecta a toda la app | Puntual — en el punto de inyección |
| **Cuántos** | Solo 1 por tipo | Ilimitados |
| **Prioridad** | @Qualifier gana sobre @Primary | Siempre específico |
| **Uso** | Bean predeterminado | Selección explícita |

---

## 7. Inyección con Interfaces

La buena práctica en Spring es **siempre programar contra interfaces**.

```java
// Interfaz del repositorio
public interface InventarioRepository {
    Optional<Inventario> findByProductoId(Long productoId);
    void actualizarStock(Long productoId, int cantidad);
    List<Inventario> findBajoStock(int umbral);
}

// Implementación JPA
@Repository
public class JpaInventarioRepository implements InventarioRepository {

    private final EntityManager entityManager;

    public JpaInventarioRepository(EntityManager entityManager) {
        this.entityManager = entityManager;
    }

    @Override
    public Optional<Inventario> findByProductoId(Long productoId) {
        return entityManager
                .createQuery("SELECT i FROM Inventario i WHERE i.productoId = :id", Inventario.class)
                .setParameter("id", productoId)
                .getResultStream()
                .findFirst();
    }

    @Override
    public void actualizarStock(Long productoId, int cantidad) {
        entityManager
                .createQuery("UPDATE Inventario i SET i.cantidad = :cant WHERE i.productoId = :id")
                .setParameter("cant", cantidad)
                .setParameter("id", productoId)
                .executeUpdate();
    }

    @Override
    public List<Inventario> findBajoStock(int umbral) {
        return entityManager
                .createQuery("SELECT i FROM Inventario i WHERE i.cantidad < :umbral", Inventario.class)
                .setParameter("umbral", umbral)
                .getResultList();
    }
}

// El servicio depende de la INTERFAZ, no de la implementación
@Service
public class InventarioService {

    private final InventarioRepository inventarioRepository;

    // Spring inyecta JpaInventarioRepository (la única implementación)
    public InventarioService(InventarioRepository inventarioRepository) {
        this.inventarioRepository = inventarioRepository;
    }

    public void verificarDisponibilidad(Long productoId, int cantidadSolicitada) {
        Inventario inventario = inventarioRepository.findByProductoId(productoId)
                .orElseThrow(() -> new ProductoNoEncontradoException(productoId));

        if (inventario.getCantidad() < cantidadSolicitada) {
            throw new StockInsuficienteException(productoId, cantidadSolicitada, inventario.getCantidad());
        }
    }
}
```

---

## 8. Inyección de Colecciones

Spring puede inyectar **todas las implementaciones** de una interfaz en una lista o mapa.

```java
// Interfaz para validadores de pedido
public interface PedidoValidador {
    void validar(Pedido pedido);
    int getOrden(); // Prioridad de ejecución
}

@Component
public class StockValidador implements PedidoValidador {
    @Override
    public void validar(Pedido pedido) {
        // Verifica que haya stock suficiente para todos los productos
        pedido.getItems().forEach(item -> {
            if (!inventarioService.hayStock(item.getProductoId(), item.getCantidad())) {
                throw new StockInsuficienteException(item.getProductoId());
            }
        });
    }

    @Override
    public int getOrden() { return 1; }
}

@Component
public class CreditoValidador implements PedidoValidador {
    @Override
    public void validar(Pedido pedido) {
        // Verifica que el cliente tenga crédito suficiente
        Cliente cliente = clienteService.buscar(pedido.getClienteId());
        if (cliente.getCreditoDisponible().compareTo(pedido.getTotal()) < 0) {
            throw new CreditoInsuficienteException(cliente.getId());
        }
    }

    @Override
    public int getOrden() { return 2; }
}

@Component
public class FraudeValidador implements PedidoValidador {
    @Override
    public void validar(Pedido pedido) {
        // Verifica patrones de fraude
        if (pedido.getTotal().compareTo(new BigDecimal("10000")) > 0) {
            // Marcar para revisión manual
        }
    }

    @Override
    public int getOrden() { return 3; }
}

// Spring inyecta TODOS los PedidoValidador en una lista
@Service
public class PedidoService {

    private final List<PedidoValidador> validadores;

    // Spring inyecta [StockValidador, CreditoValidador, FraudeValidador]
    public PedidoService(List<PedidoValidador> validadores) {
        this.validadores = validadores;
    }

    public Pedido crearPedido(Pedido pedido) {
        // Ejecutar todos los validadores en orden
        validadores.stream()
                .sorted(Comparator.comparingInt(PedidoValidador::getOrden))
                .forEach(v -> v.validar(pedido));

        return pedidoRepository.save(pedido);
    }
}
```

### Inyección como Map

```java
@Service
public class ExportadorService {

    // Spring inyecta un Map<nombreBean, instancia>
    private final Map<String, Exportador> exportadores;

    public ExportadorService(Map<String, Exportador> exportadores) {
        this.exportadores = exportadores;
    }

    public byte[] exportar(String formato, List<Dato> datos) {
        Exportador exportador = exportadores.get(formato + "Exportador");
        if (exportador == null) {
            throw new FormatoNoSoportadoException(formato);
        }
        return exportador.exportar(datos);
    }
}
```

---

## 9. Errores Comunes en Entrevistas

| Error | Realidad |
|-------|---------|
| "IoC y DI son lo mismo" | IoC es el **principio**; DI es la **técnica** para implementarlo |
| "Field injection es válida en producción" | Spring la desaconseja — usar inyección por constructor |
| "@Autowired siempre es necesario" | Desde Spring 4.3, es **opcional** si hay un solo constructor |
| "@Primary y @Qualifier se excluyen" | @Qualifier tiene **prioridad** sobre @Primary; pueden coexistir |
| "Spring solo soporta inyección por tipo" | También resuelve por **nombre** cuando hay ambigüedad |
| "La inyección circular siempre falla" | Solo falla con inyección por constructor (lo cual es bueno) |

---

## 10. Ejercicios

### Ejercicio 1: Sistema de Notificaciones

Implementar un sistema con:
- Interfaz `NotificacionService` con método `enviar(String destinatario, String mensaje)`
- Implementaciones: `EmailNotificacion`, `SmsNotificacion`, `PushNotificacion`
- Un `OrquestradorNotificaciones` que reciba todas las implementaciones como `List`
- Usar `@Primary` para marcar `EmailNotificacion` como predeterminada

### Ejercicio 2: Pasarela de Pagos

Implementar:
- Interfaz `ProcesadorPago`
- Implementaciones: `TarjetaProcesador`, `TransferenciaProcesador`
- Usar `@Qualifier` personalizado (`@PagoTarjeta`, `@PagoTransferencia`)
- Un `PagoService` que use ambos procesadores

### Ejercicio 3: Refactorizar Field Injection

Dado este código, refactorizar a inyección por constructor:

```java
@Service
public class UsuarioService {
    @Autowired
    private UsuarioRepository repository;
    @Autowired
    private PasswordEncoder encoder;
    @Autowired
    private EmailService emailService;
}
```

---

## 11. FAQ

**P: ¿Puedo inyectar clases concretas en lugar de interfaces?**
R: Técnicamente sí, pero viola el principio de inversión de dependencias. Spring puede crear proxies sobre clases concretas, pero es menos flexible.

**P: ¿Qué pasa si tengo dependencias circulares?**
R: Con inyección por constructor, Spring lanza `BeanCurrentlyInCreationException`. Esto es **intencional** — las dependencias circulares son un defecto de diseño que debe corregirse.

**P: ¿Cuántas dependencias debería tener un bean?**
R: Si un constructor tiene más de 5-7 parámetros, es señal de que la clase tiene demasiadas responsabilidades. Refactorizar aplicando SRP.

**P: ¿Se puede inyectar un bean en una clase que no es bean?**
R: No directamente. Solo los objetos gestionados por Spring pueden recibir inyección. Se puede usar `ApplicationContext.getBean()` como alternativa, aunque no es recomendable.

---

## Checklist de Aprendizaje

- [ ] Entender la diferencia entre IoC (principio) y DI (técnica)
- [ ] Saber usar inyección por constructor (preferida)
- [ ] Conocer cuándo usar inyección por setter (dependencias opcionales)
- [ ] Saber por qué evitar inyección por campo
- [ ] Usar `@Qualifier` para resolver ambigüedades
- [ ] Usar `@Primary` para definir beans predeterminados
- [ ] Inyectar colecciones de beans (`List`, `Map`)
- [ ] Crear qualifiers personalizados
- [ ] Programar contra interfaces

---

> **Anterior:** [README](./README.md) · **Siguiente:** [02 - Beans y Componentes](./02-beans-componentes.md)
