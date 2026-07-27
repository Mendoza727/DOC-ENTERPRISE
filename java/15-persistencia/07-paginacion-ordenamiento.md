# 07 - Paginación y Ordenamiento

## ¿Por Qué Paginar?

Cargar miles de registros de la base de datos en una sola petición es ineficiente y puede causar
problemas de rendimiento y memoria. La **paginación** divide los resultados en páginas manejables.

---

## Componentes de Paginación en Spring Data

```mermaid
graph LR
    A[Pageable] --> B[PageRequest]
    A --> C[Sort]
    B --> D[Repository.findAll]
    D --> E[Page / Slice]
    E --> F[Contenido + Metadata]

    style A fill:#e1f5fe
    style E fill:#e8f5e9
```

| Componente   | Descripción                                              |
|-------------|----------------------------------------------------------|
| `Pageable`  | Interfaz que define página, tamaño y ordenamiento        |
| `PageRequest` | Implementación de Pageable                             |
| `Sort`      | Define el criterio de ordenamiento                       |
| `Page<T>`   | Resultado paginado con contenido + metadata              |
| `Slice<T>`  | Resultado con contenido + indicador de "hay más"         |

---

## Pageable y PageRequest

```java
// Crear un Pageable programáticamente
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Sort;
import org.springframework.data.domain.Pageable;

// Página 0 (primera), 20 elementos
Pageable pageable1 = PageRequest.of(0, 20);

// Página 2, 10 elementos, ordenados por precio ASC
Pageable pageable2 = PageRequest.of(2, 10, Sort.by("precio").ascending());

// Ordenamiento compuesto: por categoría ASC, luego por precio DESC
Pageable pageable3 = PageRequest.of(0, 20,
        Sort.by(Sort.Direction.ASC, "categoria.nombre")
             .and(Sort.by(Sort.Direction.DESC, "precio"))
);

// Usando Sort.Order para más control
Pageable pageable4 = PageRequest.of(0, 20, Sort.by(
        Sort.Order.asc("nombre").ignoreCase(),
        Sort.Order.desc("precio")
));
```

---

## Usar Pageable en el Repositorio

```java
public interface ProductoRepository extends JpaRepository<Producto, Long> {

    // findAll con paginación (heredado de JpaRepository)
    // Page<Producto> findAll(Pageable pageable); // ya existe

    // Query Methods con paginación
    Page<Producto> findByActivoTrue(Pageable pageable);

    // Buscar por categoría con paginación
    Page<Producto> findByCategoriaId(Long categoriaId, Pageable pageable);

    // JPQL con paginación
    @Query("""
        SELECT p FROM Producto p
        WHERE p.precio BETWEEN :min AND :max
          AND p.activo = true
        """)
    Page<Producto> buscarPorRangoPrecio(
            @Param("min") BigDecimal min,
            @Param("max") BigDecimal max,
            Pageable pageable);

    // SQL nativo con paginación (requiere countQuery)
    @Query(
        value = "SELECT * FROM productos WHERE activo = true",
        countQuery = "SELECT COUNT(*) FROM productos WHERE activo = true",
        nativeQuery = true
    )
    Page<Producto> buscarActivosNativo(Pageable pageable);

    // Slice en lugar de Page (sin COUNT, más eficiente)
    Slice<Producto> findByNombreContainingIgnoreCase(String nombre, Pageable pageable);
}
```

---

## Page vs Slice

```mermaid
graph TD
    A["Page&lt;T&gt;"] --> A1["Contenido (List&lt;T&gt;)"]
    A --> A2["Número de página actual"]
    A --> A3["Tamaño de página"]
    A --> A4["Total de elementos"]
    A --> A5["Total de páginas"]
    A --> A6["Ejecuta COUNT adicional"]

    B["Slice&lt;T&gt;"] --> B1["Contenido (List&lt;T&gt;)"]
    B --> B2["Número de página actual"]
    B --> B3["Tamaño de página"]
    B --> B4["¿Hay siguiente página?"]
    B --> B5["NO ejecuta COUNT"]

    style A fill:#e1f5fe
    style B fill:#e8f5e9
```

| Característica    | `Page<T>`                           | `Slice<T>`                    |
|-------------------|-------------------------------------|-------------------------------|
| Consulta COUNT    | Sí (una consulta extra)             | No                            |
| Total de elementos | Sí (`getTotalElements()`)          | No                            |
| Total de páginas  | Sí (`getTotalPages()`)              | No                            |
| Tiene siguiente   | Sí (`hasNext()`)                    | Sí (`hasNext()`)              |
| Rendimiento       | Menor (por el COUNT)                | Mayor                         |
| Caso de uso       | Paginación con números de página    | Scroll infinito / "Cargar más" |

---

## Controlador con Paginación

```java
@RestController
@RequestMapping("/api/productos")
@RequiredArgsConstructor
public class ProductoController {

    private final ProductoService productoService;

    /**
     * Endpoint paginado.
     * GET /api/productos?page=0&size=20&sort=precio,desc&sort=nombre,asc
     *
     * @PageableDefault define valores por defecto si no se envían parámetros.
     */
    @GetMapping
    public ResponseEntity<Page<ProductoDTO>> listar(
            @PageableDefault(size = 20, sort = "nombre", direction = Sort.Direction.ASC)
            Pageable pageable) {

        Page<ProductoDTO> resultado = productoService.listarPaginado(pageable);
        return ResponseEntity.ok(resultado);
    }

    /**
     * Endpoint con filtros y paginación.
     * GET /api/productos/buscar?nombre=java&precioMin=10&page=0&size=10
     */
    @GetMapping("/buscar")
    public ResponseEntity<Page<ProductoDTO>> buscar(
            @RequestParam(required = false) String nombre,
            @RequestParam(required = false) BigDecimal precioMin,
            @RequestParam(required = false) BigDecimal precioMax,
            @PageableDefault(size = 20) Pageable pageable) {

        Page<ProductoDTO> resultado = productoService.buscar(nombre, precioMin, precioMax, pageable);
        return ResponseEntity.ok(resultado);
    }

    /**
     * Endpoint con Slice para scroll infinito.
     */
    @GetMapping("/scroll")
    public ResponseEntity<Slice<ProductoDTO>> scroll(
            @RequestParam(required = false) String busqueda,
            @PageableDefault(size = 10) Pageable pageable) {

        Slice<ProductoDTO> resultado = productoService.scroll(busqueda, pageable);
        return ResponseEntity.ok(resultado);
    }
}
```

---

## Servicio con Paginación

```java
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class ProductoService {

    private final ProductoRepository productoRepository;

    /**
     * Lista productos paginados y los convierte a DTO.
     */
    public Page<ProductoDTO> listarPaginado(Pageable pageable) {
        // Page.map() transforma cada elemento manteniendo la metadata de paginación
        return productoRepository.findByActivoTrue(pageable)
                .map(this::toDTO);
    }

    /**
     * Busca con filtros dinámicos y paginación.
     */
    public Page<ProductoDTO> buscar(String nombre, BigDecimal precioMin,
                                      BigDecimal precioMax, Pageable pageable) {
        Specification<Producto> spec = Specification
                .where(ProductoSpecification.nombreContiene(nombre))
                .and(ProductoSpecification.precioEntre(precioMin, precioMax))
                .and(ProductoSpecification.activo());

        return productoRepository.findAll(spec, pageable)
                .map(this::toDTO);
    }

    /**
     * Scroll infinito con Slice (sin COUNT).
     */
    public Slice<ProductoDTO> scroll(String busqueda, Pageable pageable) {
        Slice<Producto> slice;
        if (busqueda != null && !busqueda.isBlank()) {
            slice = productoRepository.findByNombreContainingIgnoreCase(busqueda, pageable);
        } else {
            // Convertir Page a Slice manualmente
            Page<Producto> page = productoRepository.findByActivoTrue(pageable);
            slice = page; // Page extiende Slice
        }
        return slice.map(this::toDTO);
    }

    private ProductoDTO toDTO(Producto producto) {
        return new ProductoDTO(
                producto.getId(),
                producto.getNombre(),
                producto.getPrecio(),
                producto.getStock()
        );
    }
}
```

---

## Estructura del JSON de Respuesta (Page)

```json
{
    "content": [
        {"id": 1, "nombre": "Producto A", "precio": 29.99, "stock": 100},
        {"id": 2, "nombre": "Producto B", "precio": 49.99, "stock": 50}
    ],
    "pageable": {
        "pageNumber": 0,
        "pageSize": 20,
        "sort": {
            "sorted": true,
            "orders": [{"property": "nombre", "direction": "ASC"}]
        }
    },
    "totalElements": 150,
    "totalPages": 8,
    "size": 20,
    "number": 0,
    "first": true,
    "last": false,
    "numberOfElements": 20,
    "empty": false
}
```

---

## Configuración Global de Paginación

```yaml
# application.yml
spring:
  data:
    web:
      pageable:
        default-page-size: 20       # Tamaño por defecto
        max-page-size: 100          # Tamaño máximo permitido
        one-indexed-parameters: false  # page=0 es la primera (false) o page=1 (true)
        page-parameter: page        # Nombre del parámetro de página
        size-parameter: size        # Nombre del parámetro de tamaño
      sort:
        sort-parameter: sort        # Nombre del parámetro de ordenamiento
```

---

## Sort - Ordenamiento

```java
// Crear Sort de diferentes maneras
Sort sort1 = Sort.by("nombre");                              // ASC por defecto
Sort sort2 = Sort.by(Sort.Direction.DESC, "precio");         // DESC
Sort sort3 = Sort.by("nombre").ascending()                   // Compuesto
                 .and(Sort.by("precio").descending());

// Sort con properties tipadas (type-safe parcial)
Sort sort4 = Sort.by(Sort.Order.asc("nombre").ignoreCase()); // Case insensitive
Sort sort5 = Sort.by(Sort.Order.desc("precio").nullsLast()); // NULLs al final

// Sort no ordenado
Sort unsorted = Sort.unsorted();

// Uso en el repositorio
List<Producto> productos = productoRepository.findAll(sort2);
```

### Sort desde URL

```
GET /api/productos?sort=precio,desc
GET /api/productos?sort=nombre,asc&sort=precio,desc
GET /api/productos?sort=categoria.nombre,asc
```

---

## Respuesta Personalizada (sin metadata de Spring)

```java
// PageResponse.java
// Respuesta de paginación personalizada para el frontend

public record PageResponse<T>(
    List<T> items,
    int page,
    int size,
    long totalItems,
    int totalPages,
    boolean hasNext,
    boolean hasPrevious
) {
    /**
     * Crear desde un Page de Spring Data.
     */
    public static <T> PageResponse<T> from(Page<T> page) {
        return new PageResponse<>(
                page.getContent(),
                page.getNumber(),
                page.getSize(),
                page.getTotalElements(),
                page.getTotalPages(),
                page.hasNext(),
                page.hasPrevious()
        );
    }
}

// Uso en el controlador
@GetMapping
public ResponseEntity<PageResponse<ProductoDTO>> listar(Pageable pageable) {
    Page<ProductoDTO> page = productoService.listarPaginado(pageable);
    return ResponseEntity.ok(PageResponse.from(page));
}
```

---

## Paginación con Cabeceras HTTP (estilo API)

```java
@GetMapping
public ResponseEntity<List<ProductoDTO>> listar(Pageable pageable) {
    Page<ProductoDTO> page = productoService.listarPaginado(pageable);

    // Devolver metadata en cabeceras HTTP (como GitHub API)
    HttpHeaders headers = new HttpHeaders();
    headers.add("X-Total-Count", String.valueOf(page.getTotalElements()));
    headers.add("X-Total-Pages", String.valueOf(page.getTotalPages()));
    headers.add("X-Page-Number", String.valueOf(page.getNumber()));
    headers.add("X-Page-Size", String.valueOf(page.getSize()));

    return ResponseEntity.ok()
            .headers(headers)
            .body(page.getContent()); // Solo el contenido en el body
}
```

---

## Resumen

| Concepto              | Clase/Interfaz        | Descripción                           |
|-----------------------|-----------------------|---------------------------------------|
| Definir paginación    | `Pageable`            | Página, tamaño, orden                 |
| Crear paginación      | `PageRequest.of()`    | Implementación de Pageable            |
| Resultado completo    | `Page<T>`             | Contenido + totalElements + totalPages |
| Resultado ligero      | `Slice<T>`            | Contenido + hasNext (sin COUNT)       |
| Ordenamiento          | `Sort`                | Criterios de orden                    |
| Valores por defecto   | `@PageableDefault`    | Anotación en parámetros del controller |

---

> **Siguiente:** [08 - Conexión a Bases de Datos](./08-conexion-bases-datos.md)
