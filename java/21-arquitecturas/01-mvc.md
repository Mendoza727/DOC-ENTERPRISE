# 01 - Patron MVC (Model-View-Controller)

## Que es MVC?

MVC es un patron de diseno arquitectonico que separa una aplicacion en tres componentes principales:
**Modelo**, **Vista** y **Controlador**. Es la base de Spring MVC y uno de los patrones mas utilizados
en aplicaciones web Java.

## Diagrama del Patron

```mermaid
graph LR
    U[Usuario] -->|Request| C[Controller]
    C -->|Actualiza| M[Model]
    M -->|Datos| C
    C -->|Envia| V[View]
    V -->|Response| U

    style C fill:#2196F3,color:#fff
    style M fill:#4CAF50,color:#fff
    style V fill:#FF9800,color:#fff
```

## Componentes

| Componente | Responsabilidad | Ejemplo en Spring |
|------------|----------------|-------------------|
| **Model** | Datos y logica de negocio | Entidades JPA, DTOs, Services |
| **View** | Presentacion al usuario | Thymeleaf, JSON (REST) |
| **Controller** | Intermediario, maneja requests | `@Controller`, `@RestController` |

## Implementacion en Spring Boot 3.x

### 1. Modelo (Entidad JPA)

```java
// Entidad que representa el modelo de datos
// Usa Jakarta Persistence (no javax en Spring Boot 3.x)
import jakarta.persistence.*;

@Entity
@Table(name = "productos")
public class Producto {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 100)
    private String nombre;

    @Column(nullable = false)
    private Double precio;

    @Column(length = 500)
    private String descripcion;

    // Constructor vacio requerido por JPA
    public Producto() {}

    // Constructor con parametros
    public Producto(String nombre, Double precio, String descripcion) {
        this.nombre = nombre;
        this.precio = precio;
        this.descripcion = descripcion;
    }

    // Getters y Setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getNombre() { return nombre; }
    public void setNombre(String nombre) { this.nombre = nombre; }
    public Double getPrecio() { return precio; }
    public void setPrecio(Double precio) { this.precio = precio; }
    public String getDescripcion() { return descripcion; }
    public void setDescripcion(String descripcion) { this.descripcion = descripcion; }
}
```

### 2. Repositorio (Acceso a datos)

```java
// Spring Data JPA genera la implementacion automaticamente
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;
import java.util.List;

@Repository
public interface ProductoRepository extends JpaRepository<Producto, Long> {

    // Spring Data genera el query automaticamente por el nombre del metodo
    List<Producto> findByNombreContainingIgnoreCase(String nombre);

    // Query personalizado con JPQL
    @Query("SELECT p FROM Producto p WHERE p.precio BETWEEN :min AND :max")
    List<Producto> findByRangoPrecio(@Param("min") Double min, @Param("max") Double max);
}
```

### 3. Servicio (Logica de negocio)

```java
// Servicio que encapsula la logica de negocio
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.util.List;

@Service
@Transactional // Manejo automatico de transacciones
public class ProductoService {

    private final ProductoRepository repository;

    // Inyeccion de dependencias por constructor (recomendado)
    public ProductoService(ProductoRepository repository) {
        this.repository = repository;
    }

    public List<Producto> listarTodos() {
        return repository.findAll();
    }

    public Producto buscarPorId(Long id) {
        return repository.findById(id)
            .orElseThrow(() -> new ProductoNotFoundException("Producto no encontrado: " + id));
    }

    public Producto crear(Producto producto) {
        // Validaciones de negocio
        if (producto.getPrecio() < 0) {
            throw new IllegalArgumentException("El precio no puede ser negativo");
        }
        return repository.save(producto);
    }

    public Producto actualizar(Long id, Producto datos) {
        Producto existente = buscarPorId(id);
        existente.setNombre(datos.getNombre());
        existente.setPrecio(datos.getPrecio());
        existente.setDescripcion(datos.getDescripcion());
        return repository.save(existente);
    }

    public void eliminar(Long id) {
        buscarPorId(id); // Verifica que exista
        repository.deleteById(id);
    }
}
```

### 4. Controlador (REST)

```java
// Controlador REST que maneja las peticiones HTTP
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import java.util.List;

@RestController // Combina @Controller + @ResponseBody
@RequestMapping("/api/productos") // Ruta base
public class ProductoController {

    private final ProductoService service;

    public ProductoController(ProductoService service) {
        this.service = service;
    }

    // GET /api/productos
    @GetMapping
    public ResponseEntity<List<Producto>> listarTodos() {
        return ResponseEntity.ok(service.listarTodos());
    }

    // GET /api/productos/{id}
    @GetMapping("/{id}")
    public ResponseEntity<Producto> buscarPorId(@PathVariable Long id) {
        return ResponseEntity.ok(service.buscarPorId(id));
    }

    // POST /api/productos
    @PostMapping
    public ResponseEntity<Producto> crear(@RequestBody @Valid Producto producto) {
        Producto creado = service.crear(producto);
        return ResponseEntity.status(HttpStatus.CREATED).body(creado);
    }

    // PUT /api/productos/{id}
    @PutMapping("/{id}")
    public ResponseEntity<Producto> actualizar(
            @PathVariable Long id,
            @RequestBody @Valid Producto producto) {
        return ResponseEntity.ok(service.actualizar(id, producto));
    }

    // DELETE /api/productos/{id}
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> eliminar(@PathVariable Long id) {
        service.eliminar(id);
        return ResponseEntity.noContent().build();
    }
}
```

## Flujo de una Peticion

```mermaid
sequenceDiagram
    participant C as Cliente
    participant F as DispatcherServlet
    participant CT as Controller
    participant S as Service
    participant R as Repository
    participant DB as Database

    C->>F: HTTP Request
    F->>CT: Despacha al controller
    CT->>S: Llama al servicio
    S->>R: Accede al repositorio
    R->>DB: Query SQL
    DB-->>R: Resultado
    R-->>S: Entidad/Lista
    S-->>CT: Datos procesados
    CT-->>F: ResponseEntity
    F-->>C: HTTP Response (JSON)
```

## Ventajas y Desventajas

| Ventajas | Desventajas |
|----------|-------------|
| Separacion clara de responsabilidades | Puede crecer desordenadamente |
| Facil de entender y ensenar | Controllers tienden a engordar |
| Soporte nativo en Spring | No escala bien para dominios complejos |
| Gran cantidad de documentacion | Acoplamiento entre capas |

## Errores Comunes

1. **Poner logica de negocio en el Controller** - Siempre delegar al Service
2. **No usar DTOs** - Exponer entidades JPA directamente es un riesgo de seguridad
3. **Controllers con demasiadas responsabilidades** - Mantener un controller por recurso
4. **No manejar excepciones** - Usar `@ControllerAdvice` para manejo global

## Ejercicios Propuestos

1. Crear un CRUD completo para una entidad `Cliente` con validaciones
2. Implementar paginacion y ordenamiento con `Pageable`
3. Agregar manejo global de errores con `@ControllerAdvice`
4. Implementar DTOs con `record` de Java 21

## Links

- [Spring MVC Documentation](https://docs.spring.io/spring-framework/reference/web/webmvc.html)
- [Building REST services with Spring](https://spring.io/guides/tutorials/rest/)
