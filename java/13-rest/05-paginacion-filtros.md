# 05 - Paginación, Ordenamiento y Filtros Dinámicos

## Introducción

En APIs REST profesionales, nunca se deben devolver **todos** los registros de una tabla. La paginación, el ordenamiento y los filtros dinámicos son esenciales para el rendimiento y la usabilidad.

---

## ¿Por Qué Paginar?

```mermaid
graph LR
    subgraph "Sin Paginación"
        A[GET /productos] -->|100,000 registros| B[OutOfMemoryError o Timeout]
    end

    subgraph "Con Paginación"
        C["GET /productos?page=0&size=20"] -->|20 registros| D[Respuesta rápida]
    end
```

| Sin Paginación | Con Paginación |
|---------------|----------------|
| Carga toda la tabla en memoria | Carga solo la página solicitada |
| Lento en tablas grandes | Respuesta constante y predecible |
| Alto consumo de red | Payload pequeño |
| Mala experiencia de usuario | Navegación fluida |

---

## Pageable en Spring Data

Spring Data proporciona la interfaz `Pageable` que encapsula la información de paginación y ordenamiento.

### Configuración Básica

```java
// application.yml - Configuración de paginación por defecto
spring:
  data:
    web:
      pageable:
        default-page-size: 20      # Tamaño por defecto de página
        max-page-size: 100         # Máximo permitido
        one-indexed-parameters: false  # Las páginas empiezan en 0
        page-parameter: page       # Nombre del parámetro de página
        size-parameter: size       # Nombre del parámetro de tamaño
      sort:
        sort-parameter: sort       # Nombre del parámetro de orden
```

### Controller con Paginación

```java
@RestController
@RequestMapping("/api/v1/productos")
public class ProductoController {

    private final ProductoService productoService;

    public ProductoController(ProductoService productoService) {
        this.productoService = productoService;
    }

    /**
     * Lista productos con paginación automática.
     *
     * Ejemplos de URL:
     * GET /api/v1/productos                          → página 0, 20 elementos, sin orden
     * GET /api/v1/productos?page=2&size=10           → página 2, 10 elementos
     * GET /api/v1/productos?sort=nombre,asc          → ordenado por nombre ascendente
     * GET /api/v1/productos?sort=precio,desc&sort=nombre,asc → orden múltiple
     * GET /api/v1/productos?page=0&size=50&sort=precio,desc
     */
    @GetMapping
    public ResponseEntity<Page<ProductoResponseDTO>> listar(
            // Spring resuelve automáticamente Pageable desde los query params
            @PageableDefault(size = 20, sort = "nombre", direction = Sort.Direction.ASC)
            Pageable pageable) {
        Page<ProductoResponseDTO> page = productoService.listarPaginado(pageable);
        return ResponseEntity.ok(page);
    }
}
```

### Service con Paginación

```java
@Service
@Transactional(readOnly = true)
public class ProductoService {

    private final ProductoRepository productoRepository;
    private final ProductoMapper productoMapper;

    public ProductoService(ProductoRepository productoRepository,
                           ProductoMapper productoMapper) {
        this.productoRepository = productoRepository;
        this.productoMapper = productoMapper;
    }

    /**
     * Lista productos con paginación.
     * El Page resultante contiene metadatos de paginación automáticamente.
     */
    public Page<ProductoResponseDTO> listarPaginado(Pageable pageable) {
        // findAll(Pageable) ejecuta un SELECT con LIMIT y OFFSET
        // y un COUNT para el total de elementos
        Page<Producto> pageEntidades = productoRepository.findAll(pageable);

        // Transformar entidades a DTOs manteniendo la estructura Page
        return pageEntidades.map(productoMapper::toDTO);
    }
}
```

### Repository

```java
// JpaRepository ya incluye findAll(Pageable) por herencia
public interface ProductoRepository extends JpaRepository<Producto, Long> {

    // Query methods con paginación
    Page<Producto> findByCategoriaNombre(String categoriaNombre, Pageable pageable);

    // JPQL con paginación
    @Query("SELECT p FROM Producto p WHERE p.precio BETWEEN :min AND :max")
    Page<Producto> findByPrecioEntre(
        @Param("min") BigDecimal min,
        @Param("max") BigDecimal max,
        Pageable pageable
    );

    // Slice (sin COUNT - más eficiente para scroll infinito)
    Slice<Producto> findByActivoTrue(Pageable pageable);
}
```

---

## Estructura de la Respuesta Page

```json
{
    "content": [
        { "id": 1, "nombre": "Laptop Gaming", "precio": 1299.99 },
        { "id": 2, "nombre": "Monitor 4K", "precio": 499.99 }
    ],
    "pageable": {
        "pageNumber": 0,
        "pageSize": 20,
        "sort": {
            "sorted": true,
            "orders": [
                { "property": "nombre", "direction": "ASC" }
            ]
        },
        "offset": 0,
        "paged": true
    },
    "totalElements": 150,
    "totalPages": 8,
    "last": false,
    "first": true,
    "numberOfElements": 20,
    "size": 20,
    "number": 0,
    "empty": false
}
```

### Descripción de Campos

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `content` | Array | Los elementos de la página actual |
| `totalElements` | long | Total de registros en la BD |
| `totalPages` | int | Total de páginas disponibles |
| `number` | int | Número de la página actual (base 0) |
| `size` | int | Tamaño de página solicitado |
| `numberOfElements` | int | Elementos en esta página (puede ser menor que size en la última) |
| `first` | boolean | ¿Es la primera página? |
| `last` | boolean | ¿Es la última página? |
| `empty` | boolean | ¿La página está vacía? |

---

## Page vs Slice

```mermaid
graph TD
    A[Paginación] --> B[Page]
    A --> C[Slice]

    B --> B1["Ejecuta COUNT"]
    B --> B2["Conoce totalElements"]
    B --> B3["Conoce totalPages"]
    B --> B4["Ideal para: tablas con paginación numérica"]

    C --> C1["NO ejecuta COUNT"]
    C --> C2["Solo sabe si hay siguiente"]
    C --> C3["Más eficiente"]
    C --> C4["Ideal para: scroll infinito"]
```

| Característica | `Page<T>` | `Slice<T>` |
|---------------|-----------|------------|
| Query COUNT | Sí (2 queries) | No (1 query) |
| `totalElements` | Disponible | No disponible |
| `totalPages` | Disponible | No disponible |
| `hasNext()` | Sí | Sí |
| Rendimiento | Más lento (COUNT) | Más rápido |
| Caso de uso | Paginación numérica | Scroll infinito, "Cargar más" |

```java
// Slice - Ideal para scroll infinito (móviles, feeds)
@GetMapping("/feed")
public ResponseEntity<Slice<ProductoDTO>> feed(
        @PageableDefault(size = 10) Pageable pageable) {
    Slice<ProductoDTO> slice = productoService.listarSlice(pageable);
    return ResponseEntity.ok(slice);
}
```

---

## Sort - Ordenamiento

```java
// Crear Sort programáticamente
Sort sortPorNombre = Sort.by("nombre"); // ASC por defecto
Sort sortPorPrecioDesc = Sort.by(Sort.Direction.DESC, "precio");
Sort sortMultiple = Sort.by(
    Sort.Order.asc("categoria"),
    Sort.Order.desc("precio"),
    Sort.Order.asc("nombre")
);

// Usar Sort sin paginación
@GetMapping("/todos-ordenados")
public ResponseEntity<List<ProductoDTO>> listarOrdenados(Sort sort) {
    // GET /api/v1/productos/todos-ordenados?sort=precio,desc
    List<ProductoDTO> productos = productoService.listarOrdenados(sort);
    return ResponseEntity.ok(productos);
}

// Sort con Pageable (combinados)
// GET /api/v1/productos?page=0&size=20&sort=precio,desc&sort=nombre,asc
@GetMapping
public ResponseEntity<Page<ProductoDTO>> listar(Pageable pageable) {
    // pageable ya contiene la información de Sort
    return ResponseEntity.ok(productoService.listarPaginado(pageable));
}
```

---

## Specification - Filtros Dinámicos

Las `Specification` permiten construir queries dinámicas basadas en los filtros que el usuario envía.

### Habilitar Specifications en el Repository

```java
// Extender JpaSpecificationExecutor para habilitar Specifications
public interface ProductoRepository extends
        JpaRepository<Producto, Long>,
        JpaSpecificationExecutor<Producto> {
    // JpaSpecificationExecutor agrega:
    // - findAll(Specification<T>)
    // - findAll(Specification<T>, Pageable)
    // - findAll(Specification<T>, Sort)
    // - count(Specification<T>)
    // - exists(Specification<T>)
}
```

### Crear Specifications

```java
/**
 * Clase que contiene los filtros dinámicos para Producto.
 * Cada método estático retorna una Specification que representa
 * una condición de filtrado.
 */
public class ProductoSpecifications {

    // Filtro por nombre (LIKE case-insensitive)
    public static Specification<Producto> nombreContiene(String nombre) {
        return (root, query, cb) -> {
            if (nombre == null || nombre.isBlank()) {
                return cb.conjunction(); // Sin filtro (WHERE 1=1)
            }
            return cb.like(
                cb.lower(root.get("nombre")),
                "%" + nombre.toLowerCase() + "%"
            );
        };
    }

    // Filtro por precio mínimo
    public static Specification<Producto> precioMinimo(BigDecimal precioMin) {
        return (root, query, cb) -> {
            if (precioMin == null) {
                return cb.conjunction();
            }
            return cb.greaterThanOrEqualTo(root.get("precio"), precioMin);
        };
    }

    // Filtro por precio máximo
    public static Specification<Producto> precioMaximo(BigDecimal precioMax) {
        return (root, query, cb) -> {
            if (precioMax == null) {
                return cb.conjunction();
            }
            return cb.lessThanOrEqualTo(root.get("precio"), precioMax);
        };
    }

    // Filtro por categoría
    public static Specification<Producto> enCategoria(Long categoriaId) {
        return (root, query, cb) -> {
            if (categoriaId == null) {
                return cb.conjunction();
            }
            return cb.equal(root.get("categoria").get("id"), categoriaId);
        };
    }

    // Filtro por estado activo
    public static Specification<Producto> activo(Boolean activo) {
        return (root, query, cb) -> {
            if (activo == null) {
                return cb.conjunction();
            }
            return cb.equal(root.get("activo"), activo);
        };
    }

    // Filtro por stock disponible
    public static Specification<Producto> conStock() {
        return (root, query, cb) ->
            cb.greaterThan(root.get("stock"), 0);
    }

    // Filtro por fecha de creación
    public static Specification<Producto> creadoDespuesDe(LocalDateTime fecha) {
        return (root, query, cb) -> {
            if (fecha == null) {
                return cb.conjunction();
            }
            return cb.greaterThanOrEqualTo(root.get("creadoEn"), fecha);
        };
    }
}
```

### DTO de Filtros

```java
/**
 * Record que encapsula todos los posibles filtros de búsqueda.
 * Todos los campos son opcionales (pueden ser null).
 */
public record ProductoFiltroDTO(
    String nombre,
    BigDecimal precioMin,
    BigDecimal precioMax,
    Long categoriaId,
    Boolean activo,
    Boolean conStock,
    LocalDate creadoDespuesDe
) {}
```

### Service Combinando Specifications

```java
@Service
@Transactional(readOnly = true)
public class ProductoService {

    private final ProductoRepository productoRepository;

    public ProductoService(ProductoRepository productoRepository) {
        this.productoRepository = productoRepository;
    }

    /**
     * Busca productos combinando filtros dinámicos con paginación.
     * Solo se aplican los filtros que no son null.
     */
    public Page<ProductoResponseDTO> buscarConFiltros(
            ProductoFiltroDTO filtro, Pageable pageable) {

        // Combinar specifications con AND
        Specification<Producto> spec = Specification
            .where(ProductoSpecifications.nombreContiene(filtro.nombre()))
            .and(ProductoSpecifications.precioMinimo(filtro.precioMin()))
            .and(ProductoSpecifications.precioMaximo(filtro.precioMax()))
            .and(ProductoSpecifications.enCategoria(filtro.categoriaId()))
            .and(ProductoSpecifications.activo(filtro.activo()));

        // Agregar filtros condicionales
        if (Boolean.TRUE.equals(filtro.conStock())) {
            spec = spec.and(ProductoSpecifications.conStock());
        }

        if (filtro.creadoDespuesDe() != null) {
            spec = spec.and(ProductoSpecifications.creadoDespuesDe(
                filtro.creadoDespuesDe().atStartOfDay()
            ));
        }

        // Ejecutar la consulta con Specification + Pageable
        Page<Producto> page = productoRepository.findAll(spec, pageable);
        return page.map(this::toDTO);
    }
}
```

### Controller con Filtros + Paginación

```java
@RestController
@RequestMapping("/api/v1/productos")
public class ProductoController {

    private final ProductoService productoService;

    public ProductoController(ProductoService productoService) {
        this.productoService = productoService;
    }

    /**
     * Busca productos con filtros dinámicos y paginación.
     *
     * GET /api/v1/productos/buscar?nombre=laptop&precioMin=500&precioMax=2000
     *     &categoriaId=3&activo=true&page=0&size=20&sort=precio,desc
     *
     * Todos los parámetros son opcionales.
     */
    @GetMapping("/buscar")
    public ResponseEntity<Page<ProductoResponseDTO>> buscar(
            @RequestParam(required = false) String nombre,
            @RequestParam(required = false) BigDecimal precioMin,
            @RequestParam(required = false) BigDecimal precioMax,
            @RequestParam(required = false) Long categoriaId,
            @RequestParam(required = false) Boolean activo,
            @RequestParam(required = false) Boolean conStock,
            @RequestParam(required = false)
                @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate creadoDespuesDe,
            @PageableDefault(size = 20, sort = "nombre") Pageable pageable) {

        ProductoFiltroDTO filtro = new ProductoFiltroDTO(
            nombre, precioMin, precioMax, categoriaId, activo, conStock, creadoDespuesDe
        );

        Page<ProductoResponseDTO> resultados =
            productoService.buscarConFiltros(filtro, pageable);

        if (resultados.isEmpty()) {
            return ResponseEntity.noContent().build();
        }

        return ResponseEntity.ok(resultados);
    }
}
```

---

## Respuesta Personalizada de Paginación

```java
/**
 * Wrapper personalizado para respuestas paginadas.
 * Simplifica la estructura de Page de Spring Data.
 */
public record PaginatedResponse<T>(
    List<T> datos,
    PaginationMeta paginacion
) {
    public record PaginationMeta(
        int paginaActual,
        int tamanioPagina,
        long totalElementos,
        int totalPaginas,
        boolean primera,
        boolean ultima
    ) {}

    // Factory method para convertir desde Page
    public static <T> PaginatedResponse<T> fromPage(Page<T> page) {
        PaginationMeta meta = new PaginationMeta(
            page.getNumber(),
            page.getSize(),
            page.getTotalElements(),
            page.getTotalPages(),
            page.isFirst(),
            page.isLast()
        );
        return new PaginatedResponse<>(page.getContent(), meta);
    }
}

// Uso en el controller
@GetMapping
public ResponseEntity<PaginatedResponse<ProductoDTO>> listar(Pageable pageable) {
    Page<ProductoDTO> page = productoService.listarPaginado(pageable);
    return ResponseEntity.ok(PaginatedResponse.fromPage(page));
}
```

### JSON de Respuesta Personalizada

```json
{
    "datos": [
        { "id": 1, "nombre": "Laptop Gaming", "precio": 1299.99 },
        { "id": 2, "nombre": "Monitor 4K", "precio": 499.99 }
    ],
    "paginacion": {
        "paginaActual": 0,
        "tamanioPagina": 20,
        "totalElementos": 150,
        "totalPaginas": 8,
        "primera": true,
        "ultima": false
    }
}
```

---

## Specification Genérica Reutilizable

```java
/**
 * Clase genérica para construir Specifications de forma fluida.
 * Puede ser reutilizada con cualquier entidad.
 */
public class GenericSpecification<T> {

    public static <T> Specification<T> campoIgual(String campo, Object valor) {
        return (root, query, cb) -> {
            if (valor == null) return cb.conjunction();
            return cb.equal(root.get(campo), valor);
        };
    }

    public static <T> Specification<T> campoContiene(String campo, String valor) {
        return (root, query, cb) -> {
            if (valor == null || valor.isBlank()) return cb.conjunction();
            return cb.like(cb.lower(root.get(campo)), "%" + valor.toLowerCase() + "%");
        };
    }

    public static <T, Y extends Comparable<Y>> Specification<T> campoMayorIgual(
            String campo, Y valor) {
        return (root, query, cb) -> {
            if (valor == null) return cb.conjunction();
            return cb.greaterThanOrEqualTo(root.get(campo), valor);
        };
    }

    public static <T, Y extends Comparable<Y>> Specification<T> campoMenorIgual(
            String campo, Y valor) {
        return (root, query, cb) -> {
            if (valor == null) return cb.conjunction();
            return cb.lessThanOrEqualTo(root.get(campo), valor);
        };
    }

    public static <T, Y extends Comparable<Y>> Specification<T> campoEntre(
            String campo, Y min, Y max) {
        return (root, query, cb) -> {
            if (min == null && max == null) return cb.conjunction();
            if (min != null && max != null) return cb.between(root.get(campo), min, max);
            if (min != null) return cb.greaterThanOrEqualTo(root.get(campo), min);
            return cb.lessThanOrEqualTo(root.get(campo), max);
        };
    }

    public static <T> Specification<T> campoEnLista(String campo, List<?> valores) {
        return (root, query, cb) -> {
            if (valores == null || valores.isEmpty()) return cb.conjunction();
            return root.get(campo).in(valores);
        };
    }
}
```

---

## FAQ - Preguntas Frecuentes

**¿Page o Slice para mi API?**
Usa `Page` si necesitas mostrar "Página 3 de 15" o "Total: 150 resultados". Usa `Slice` si solo necesitas "Cargar más" o scroll infinito, ya que evita el COUNT y es más eficiente.

**¿Cómo limitar el tamaño máximo de página?**
Configura `spring.data.web.pageable.max-page-size=100` en application.yml. También puedes validar en el controller.

**¿Puedo combinar Specification con @Query?**
No directamente. `Specification` funciona con el método `findAll(Specification, Pageable)` de `JpaSpecificationExecutor`. Para queries JPQL complejas, usa `@Query` con parámetros condicionales.

---

## Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| No paginar endpoints de listado | Siempre paginar para evitar problemas de rendimiento |
| Permitir size=10000 | Establecer un máximo (ej: 100) |
| Usar Page cuando solo se necesita Slice | Slice evita el COUNT que puede ser costoso |
| No manejar resultados vacíos | Retornar 200 con contenido vacío o 204 No Content |
| Hacer el COUNT en una tabla enorme | Considerar Slice o cachear el count |

---

## Ejercicios Prácticos

### Ejercicio 1
Implementa un endpoint paginado para listar pedidos de un cliente con filtros por estado (PENDIENTE, ENVIADO, ENTREGADO), rango de fechas y monto total.

### Ejercicio 2
Crea una Specification genérica reutilizable que soporte operadores: equals, contains, greaterThan, lessThan, between, in.

### Ejercicio 3
Implementa una respuesta paginada personalizada que incluya enlaces de navegación (primera, anterior, siguiente, última página).

---

## Enlaces y Referencias

- [Spring Data - Paging and Sorting](https://docs.spring.io/spring-data/jpa/reference/repositories/query-methods-details.html#repositories.special-parameters)
- [Spring Data - Specifications](https://docs.spring.io/spring-data/jpa/reference/jpa/specifications.html)
- [Baeldung - REST Pagination](https://www.baeldung.com/rest-api-pagination-in-spring)
