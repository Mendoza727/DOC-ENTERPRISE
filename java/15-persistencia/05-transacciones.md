# 05 - Transacciones

## ¿Que es una Transaccion?

Una **transaccion** es una unidad de trabajo que se ejecuta de forma atomica: o todas las
operaciones se completan con exito, o ninguna se aplica. Sigue los principios **ACID**.

---

## Propiedades ACID

```mermaid
graph LR
    A[ACID] --> B[Atomicidad]
    A --> C[Consistencia]
    A --> D[Isolation]
    A --> E[Durabilidad]

    B --> B1["Todo o nada"]
    C --> C1["Estado valido<br/>antes y despues"]
    D --> D1["Aislamiento entre<br/>transacciones concurrentes"]
    E --> E1["Datos persistentes<br/>tras commit"]

    style A fill:#fff3e0
```

| Propiedad | Descripcion |
|-----------|-------------|
| **Atomicidad** | Si falla cualquier operacion, se revierte todo |
| **Consistencia** | La BD pasa de un estado valido a otro estado valido |
| **Isolation** | Las transacciones concurrentes no interfieren entre si |
| **Durabilidad** | Una vez confirmada, la transaccion sobrevive a fallos |

---

## @Transactional en Spring

```java
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class PedidoService {

    private final PedidoRepository pedidoRepository;
    private final ProductoRepository productoRepository;
    private final PagoService pagoService;

    /**
     * Crea un pedido: actualiza stock, registra pago y guarda el pedido.
     * Si cualquier operacion falla, se revierte todo.
     */
    @Transactional  // Inicia una transaccion; commit al terminar, rollback si hay excepcion
    public Pedido crearPedido(PedidoRequest request) {
        // 1. Verificar y reducir stock
        for (LineaRequest linea : request.lineas()) {
            Producto producto = productoRepository.findById(linea.productoId())
                    .orElseThrow(() -> new EntityNotFoundException("Producto no encontrado"));

            if (producto.getStock() < linea.cantidad()) {
                throw new StockInsuficienteException(
                    "Stock insuficiente para: " + producto.getNombre());
            }

            producto.setStock(producto.getStock() - linea.cantidad());
            // No necesita save(): dirty checking dentro de @Transactional
        }

        // 2. Procesar pago
        pagoService.procesarPago(request.metodoPago(), request.total());

        // 3. Guardar pedido
        Pedido pedido = new Pedido();
        pedido.setCliente(request.clienteId());
        pedido.setTotal(request.total());
        pedido.setEstado(EstadoPedido.CONFIRMADO);

        return pedidoRepository.save(pedido);
        // Si todo es exitoso: COMMIT automatico
        // Si hay excepcion (RuntimeException): ROLLBACK automatico
    }
}
```

---

## Flujo de una Transaccion

```mermaid
sequenceDiagram
    participant S as Servicio
    participant TM as TransactionManager
    participant H as Hibernate
    participant DB as Base de Datos

    S->>TM: @Transactional - begin
    TM->>DB: BEGIN TRANSACTION

    S->>H: operacion 1 (reducir stock)
    H->>DB: UPDATE productos SET stock = stock - 5

    S->>H: operacion 2 (guardar pedido)
    H->>DB: INSERT INTO pedidos VALUES(...)

    alt Todo OK
        TM->>DB: COMMIT
        DB-->>TM: OK
    else Excepcion
        TM->>DB: ROLLBACK
        DB-->>TM: OK (todo revertido)
    end
```

---

## Atributos de @Transactional

| Atributo | Tipo | Descripcion | Default |
|----------|------|-------------|---------|
| `readOnly` | boolean | Optimiza para solo lectura | `false` |
| `propagation` | Propagation | Como se comporta con transacciones existentes | `REQUIRED` |
| `isolation` | Isolation | Nivel de aislamiento | `DEFAULT` (de BD) |
| `timeout` | int (segundos) | Tiempo maximo de la transaccion | -1 (sin limite) |
| `rollbackFor` | Class[] | Excepciones que causan rollback | RuntimeException |
| `noRollbackFor` | Class[] | Excepciones que NO causan rollback | (ninguna) |

```java
// Ejemplo con multiples atributos
@Transactional(
    readOnly = false,
    propagation = Propagation.REQUIRED,
    isolation = Isolation.READ_COMMITTED,
    timeout = 30,                                      // 30 segundos maximo
    rollbackFor = {MiExcepcion.class},                // Rollback para excepciones checked
    noRollbackFor = {AdvertenciaException.class}       // No rollback para esta excepcion
)
public void operacionCompleja() { /* ... */ }
```

---

## Propagation - Propagacion de Transacciones

```mermaid
graph TD
    A["REQUIRED (default)"] --> A1["Usa la existente<br/>o crea nueva"]
    B["REQUIRES_NEW"] --> B1["Siempre crea nueva<br/>suspende la existente"]
    C["MANDATORY"] --> C1["Debe existir una<br/>o lanza excepcion"]
    D["SUPPORTS"] --> D1["Usa si existe<br/>sino ejecuta sin TX"]
    E["NOT_SUPPORTED"] --> E1["Suspende la existente<br/>ejecuta sin TX"]
    F["NEVER"] --> F1["No debe existir TX<br/>o lanza excepcion"]
    G["NESTED"] --> G1["Crea savepoint<br/>dentro de la existente"]
```

| Propagacion | TX Existente | Sin TX Existente | Caso de Uso |
|-------------|-------------|-----------------|-------------|
| `REQUIRED` | Usa la existente | Crea nueva | Por defecto, la mayoria |
| `REQUIRES_NEW` | Suspende, crea nueva | Crea nueva | Logs, auditoria |
| `MANDATORY` | Usa la existente | Lanza excepcion | Operaciones que deben estar en TX |
| `SUPPORTS` | Usa la existente | Ejecuta sin TX | Lecturas opcionales |
| `NOT_SUPPORTED` | Suspende la existente | Ejecuta sin TX | Operaciones no transaccionales |
| `NEVER` | Lanza excepcion | Ejecuta sin TX | Verificacion |
| `NESTED` | Crea savepoint | Crea nueva | Rollback parcial |

### Ejemplo: REQUIRES_NEW para Auditoria

```java
@Service
@RequiredArgsConstructor
public class PedidoService {

    private final AuditoriaService auditoriaService;

    @Transactional
    public Pedido crearPedido(PedidoRequest request) {
        try {
            // Logica de negocio...
            Pedido pedido = procesarPedido(request);

            // La auditoria se guarda SIEMPRE, incluso si el pedido falla despues
            auditoriaService.registrar("PEDIDO_CREADO", pedido.getId());

            return pedido;
        } catch (Exception e) {
            // Registrar el fallo (en su propia transaccion independiente)
            auditoriaService.registrar("PEDIDO_FALLIDO", null);
            throw e;
        }
    }
}

@Service
@RequiredArgsConstructor
public class AuditoriaService {

    private final AuditoriaRepository auditoriaRepository;

    // REQUIRES_NEW: crea su propia transaccion independiente
    // Si la transaccion del pedido falla (rollback), la auditoria se mantiene
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void registrar(String evento, Long referencia) {
        RegistroAuditoria registro = new RegistroAuditoria();
        registro.setEvento(evento);
        registro.setReferencia(referencia);
        registro.setTimestamp(LocalDateTime.now());
        auditoriaRepository.save(registro);
        // COMMIT independiente del pedido
    }
}
```

---

## Isolation - Niveles de Aislamiento

| Nivel | Dirty Read | Non-Repeatable Read | Phantom Read | Rendimiento |
|-------|-----------|-------------------|-------------|-------------|
| `READ_UNCOMMITTED` | Posible | Posible | Posible | Mejor |
| `READ_COMMITTED` | No | Posible | Posible | Bueno |
| `REPEATABLE_READ` | No | No | Posible | Medio |
| `SERIALIZABLE` | No | No | No | Peor |

### Problemas de Concurrencia

```mermaid
graph TD
    A["Dirty Read"] --> A1["Leer datos no confirmados<br/>de otra transaccion"]
    B["Non-Repeatable Read"] --> B1["Leer el mismo dato dos veces<br/>y obtener valores diferentes"]
    C["Phantom Read"] --> C1["Una consulta devuelve mas/menos<br/>filas la segunda vez"]
```

```java
// Ejemplo: Isolation para reportes financieros
@Transactional(isolation = Isolation.SERIALIZABLE)
public ReporteFinanciero generarReporte(LocalDate fecha) {
    // Las consultas dentro de esta transaccion ven una snapshot consistente
    BigDecimal totalVentas = pedidoRepository.sumarVentasPorFecha(fecha);
    long cantidadPedidos = pedidoRepository.contarPorFecha(fecha);
    // Los datos no cambian aunque otro proceso inserte pedidos concurrentemente
    return new ReporteFinanciero(totalVentas, cantidadPedidos);
}
```

---

## Rollback Behavior

```java
@Service
public class TransaccionService {

    // Por defecto: rollback en RuntimeException (unchecked), NO en checked exceptions
    @Transactional
    public void operacionDefault() {
        // RuntimeException -> ROLLBACK
        // IOException (checked) -> COMMIT (!)
    }

    // Forzar rollback en excepciones checked
    @Transactional(rollbackFor = Exception.class)
    public void operacionRollbackTotal() throws IOException {
        // Cualquier excepcion -> ROLLBACK
    }

    // Especificar excepciones concretas
    @Transactional(rollbackFor = {PagoException.class, StockException.class})
    public void operacionSelectiva() {
        // PagoException -> ROLLBACK
        // StockException -> ROLLBACK
        // Otras RuntimeException -> ROLLBACK (por defecto)
    }

    // Excluir ciertas excepciones del rollback
    @Transactional(noRollbackFor = NotificacionException.class)
    public void operacionConNotificacion() {
        pedidoRepository.save(pedido);
        // Si la notificacion falla, el pedido igual se guarda
        notificacionService.enviar(pedido);  // NotificacionException -> COMMIT
    }
}
```

---

## readOnly = true (Optimizacion)

```java
@Service
@Transactional(readOnly = true)  // Todas las lecturas optimizadas por defecto
public class ProductoService {

    // Hereda readOnly = true de la clase
    public List<Producto> listarTodos() {
        return productoRepository.findAll();
    }

    public Producto obtenerPorId(Long id) {
        return productoRepository.findById(id).orElseThrow();
    }

    // Override: esta operacion SI necesita escritura
    @Transactional(readOnly = false)  // o simplemente @Transactional
    public Producto crear(Producto producto) {
        return productoRepository.save(producto);
    }
}
```

Beneficios de `readOnly = true`:
- Hibernate **no realiza dirty checking** (no busca cambios en las entidades)
- Algunos drivers JDBC optimizan las conexiones de solo lectura
- Puede enrutar a **replicas de lectura** si se configuran

---

## Errores Comunes con @Transactional

### 1. Llamada interna (self-invocation)

```java
@Service
public class ServicioProblematico {

    // ESTO NO FUNCIONA: la llamada interna no pasa por el proxy
    public void metodoPublico() {
        metodoTransaccional();  // NO hay transaccion
    }

    @Transactional
    public void metodoTransaccional() {
        // Se esperaba una transaccion, pero no existe
    }

    // SOLUCION 1: inyectar el propio bean
    @Autowired
    private ServicioProblematico self;

    public void metodoPublicoCorregido() {
        self.metodoTransaccional();  // Pasa por el proxy -> SI hay transaccion
    }
}

// SOLUCION 2 (preferida): separar en dos servicios
@Service
@RequiredArgsConstructor
public class ServicioOrquestador {
    private final ServicioTransaccional servicio;

    public void metodoPublico() {
        servicio.metodoTransaccional();  // Funciona correctamente
    }
}
```

### 2. @Transactional en metodos privados

```java
@Service
public class OtroServicio {

    // ESTO NO FUNCIONA: Spring AOP solo intercepta metodos publicos
    @Transactional
    private void metodoPrivado() {
        // La anotacion se ignora
    }

    // CORRECTO: debe ser publico
    @Transactional
    public void metodoPublico() {
        // Funciona correctamente
    }
}
```

### 3. Capturar excepciones sin relanzar

```java
@Service
public class ServicioConError {

    // PROBLEMA: la excepcion se captura y Spring no hace rollback
    @Transactional
    public void metodoConCatchProblematico() {
        try {
            productoRepository.save(producto);
            servicioExterno.llamar(); // Lanza excepcion
        } catch (Exception e) {
            log.error("Error", e);
            // NO relanza -> Spring hace COMMIT (datos parciales!)
        }
    }

    // SOLUCION: relanzar o marcar para rollback
    @Transactional
    public void metodoConCatchCorregido() {
        try {
            productoRepository.save(producto);
            servicioExterno.llamar();
        } catch (Exception e) {
            log.error("Error", e);
            throw e;  // Relanzar -> Spring hace ROLLBACK
        }
    }
}
```

---

## Optimistic Locking con @Version

```java
// Evita actualizaciones concurrentes sin bloquear la tabla

@Entity
public class Producto {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nombre;
    private BigDecimal precio;

    @Version    // Hibernate incrementa automaticamente en cada UPDATE
    private Integer version;
}

// Hibernate genera:
// UPDATE productos SET nombre = ?, precio = ?, version = version + 1
// WHERE id = ? AND version = ?
//
// Si otra transaccion ya modifico la fila (version diferente),
// el UPDATE afecta 0 filas y lanza OptimisticLockException
```

```java
// Manejo del conflicto
@Service
public class ProductoService {

    @Transactional
    public Producto actualizar(Long id, ProductoRequest request) {
        try {
            Producto producto = productoRepository.findById(id).orElseThrow();
            producto.setNombre(request.nombre());
            producto.setPrecio(request.precio());
            return productoRepository.save(producto);
        } catch (OptimisticLockException e) {
            throw new ConflictException(
                "El producto fue modificado por otro usuario. Recargue e intente de nuevo.");
        }
    }
}
```

---

## Transacciones Programaticas

```java
// Cuando necesitas control fino sobre la transaccion (raro, pero posible)

@Service
@RequiredArgsConstructor
public class ServicioConTxProgramatica {

    private final TransactionTemplate transactionTemplate;
    private final ProductoRepository productoRepository;

    public Producto crearConControlFino(ProductoRequest request) {
        return transactionTemplate.execute(status -> {
            try {
                Producto producto = new Producto();
                producto.setNombre(request.nombre());
                producto.setPrecio(request.precio());
                Producto guardado = productoRepository.save(producto);

                if (guardado.getPrecio().compareTo(BigDecimal.ZERO) < 0) {
                    status.setRollbackOnly();  // Marcar para rollback sin excepcion
                    return null;
                }

                return guardado;
            } catch (Exception e) {
                status.setRollbackOnly();
                throw e;
            }
        });
    }
}
```

---

## Resumen

```mermaid
graph TD
    A["@Transactional"] --> B{Tipo}
    B -->|Lectura| C["readOnly = true<br/>Optimizado, sin dirty checking"]
    B -->|Escritura| D["readOnly = false<br/>COMMIT o ROLLBACK"]

    D --> E{Excepcion?}
    E -->|RuntimeException| F[ROLLBACK automatico]
    E -->|Checked Exception| G["COMMIT (salvo rollbackFor)"]
    E -->|Sin excepcion| H[COMMIT]

    style A fill:#fff3e0
    style F fill:#fce4ec
    style H fill:#e8f5e9
```

---

## Errores Comunes en Entrevistas

| Error | Explicacion |
|-------|-------------|
| No saber que checked exceptions no causan rollback | Solo `RuntimeException` provoca rollback por defecto |
| Ignorar self-invocation | Llamadas internas no pasan por el proxy de Spring |
| @Transactional en metodos privados | Spring AOP no intercepta metodos privados |
| No entender propagation REQUIRED vs REQUIRES_NEW | REQUIRED participa en la TX existente; REQUIRES_NEW siempre crea una nueva |
| Capturar excepciones sin relanzar | Spring no detecta el error y hace COMMIT con datos parciales |
| No usar readOnly en lecturas | Pierde optimizaciones de Hibernate |

---

## Checklist

- [ ] @Transactional en el servicio, no en el repositorio ni controller
- [ ] readOnly = true como default en la clase del servicio
- [ ] readOnly = false explicitamente en metodos de escritura
- [ ] rollbackFor = Exception.class si manejas checked exceptions
- [ ] REQUIRES_NEW para operaciones que deben persistir independientemente
- [ ] @Version en entidades con actualizaciones concurrentes
- [ ] Nunca capturar excepciones sin relanzar dentro de @Transactional

---

## Ejercicio Practico

1. Implementa un servicio de transferencia bancaria que debite una cuenta y acredite otra
2. Verifica que si la acreditacion falla, el debito se revierte (atomicidad)
3. Agrega un servicio de auditoria con REQUIRES_NEW que registre ambos intentos exitosos y fallidos
4. Implementa optimistic locking con @Version para evitar actualizaciones concurrentes de saldo
5. Escribe un test que demuestre el rollback ante una RuntimeException

---

## FAQ

**¿Debo poner @Transactional en el controller?**
No. Las transacciones deben estar en la capa de servicio. El controller solo delega.

**¿Que pasa si no pongo @Transactional y hago save()?**
Spring Data JPA ejecuta cada operacion en su propia mini-transaccion. Pero si una operacion
falla despues de otra, no se revierte la primera. No hay atomicidad.

**¿SERIALIZABLE es siempre la mejor opcion?**
No. Es la mas segura pero la mas lenta. Causa muchos bloqueos. READ_COMMITTED es suficiente
para la mayoria de aplicaciones.

---

> **Siguiente:** [06 - Specifications y Criteria](./06-specifications-criteria.md)
