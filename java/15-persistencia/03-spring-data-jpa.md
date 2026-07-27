# 03 - Spring Data JPA

## ¿Que es Spring Data JPA?

**Spring Data JPA** es una capa de abstraccion sobre JPA/Hibernate que elimina el codigo
boilerplate necesario para operaciones CRUD. Genera implementaciones de repositorio
automaticamente a partir de interfaces.

---

## Arquitectura de Spring Data JPA

```mermaid
graph TD
    A[Tu Repositorio] -->|extends| B[JpaRepository]
    B -->|extends| C[ListCrudRepository]
    B -->|extends| D[ListPagingAndSortingRepository]
    C -->|extends| E[CrudRepository]
    D -->|extends| F[PagingAndSortingRepository]
    E -->|extends| G[Repository]
    F -->|extends| G

    H[Spring Data] -->|Genera implementacion| A
    H -->|En runtime| I[SimpleJpaRepository]

    style A fill:#e8f5e9
    style B fill:#e1f5fe
    style H fill:#fff3e0
```

---

## Jerarquia de Repositorios

| Interfaz | Metodos Principales | Cuando Usarla |
|----------|-------------------|---------------|
| `Repository<T, ID>` | Ninguno (marcador) | Personalizar completamente |
| `CrudRepository<T, ID>` | save, findById, findAll, delete, count, existsById | CRUD basico |
| `ListCrudRepository<T, ID>` | Igual pero devuelve List en vez de Iterable | CRUD con List |
| `PagingAndSortingRepository<T, ID>` | findAll(Pageable), findAll(Sort) | Con paginacion |
| `JpaRepository<T, ID>` | flush, saveAllAndFlush, deleteInBatch, getReferenceById | **Recomendado** |

---

## Repositorio Basico

```java
// ProductoRepository.java
// Solo definir la interfaz: Spring genera la implementacion

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository  // Opcional: JpaRepository ya es detectado como bean
public interface ProductoRepository extends JpaRepository<Producto, Long> {
    // JpaRepository ya proporciona:
    // - save(entity) / saveAll(entities)
    // - findById(id) / findAll() / findAllById(ids)
    // - existsById(id) / count()
    // - deleteById(id) / delete(entity) / deleteAll()
    // - flush() / saveAndFlush(entity)
    // - getReferenceById(id)
}
```

```java
// Uso en el servicio
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class ProductoService {

    private final ProductoRepository productoRepository;

    public List<ProductoDTO> listarTodos() {
        return productoRepository.findAll().stream()
                .map(this::toDTO)
                .toList();
    }

    public ProductoDTO obtenerPorId(Long id) {
        Producto producto = productoRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Producto", id));
        return toDTO(producto);
    }

    @Transactional
    public ProductoDTO crear(CrearProductoRequest request) {
        Producto producto = Producto.builder()
                .nombre(request.nombre())
                .precio(request.precio())
                .stock(request.stock())
                .activo(true)
                .build();
        Producto guardado = productoRepository.save(producto);
        return toDTO(guardado);
    }

    @Transactional
    public void eliminar(Long id) {
        if (!productoRepository.existsById(id)) {
            throw new ResourceNotFoundException("Producto", id);
        }
        productoRepository.deleteById(id);
    }

    private ProductoDTO toDTO(Producto p) {
        return new ProductoDTO(p.getId(), p.getNombre(), p.getPrecio(), p.getStock());
    }
}
```

---

## Query Methods (Derivados del Nombre)

Spring Data JPA genera consultas SQL automaticamente a partir del nombre del metodo.

```java
public interface ProductoRepository extends JpaRepository<Producto, Long> {

    // SELECT * FROM productos WHERE nombre = ?
    Optional<Producto> findByNombre(String nombre);

    // SELECT * FROM productos WHERE activo = true
    List<Producto> findByActivoTrue();

    // SELECT * FROM productos WHERE precio BETWEEN ? AND ?
    List<Producto> findByPrecioBetween(BigDecimal min, BigDecimal max);

    // SELECT * FROM productos WHERE nombre LIKE '%?%' (case-insensitive)
    List<Producto> findByNombreContainingIgnoreCase(String nombre);

    // SELECT * FROM productos WHERE categoria_id = ? AND activo = true
    List<Producto> findByCategoriaIdAndActivoTrue(Long categoriaId);

    // SELECT * FROM productos WHERE precio > ? ORDER BY precio ASC
    List<Producto> findByPrecioGreaterThanOrderByPrecioAsc(BigDecimal precio);

    // SELECT * FROM productos WHERE nombre LIKE '?%'
    List<Producto> findByNombreStartingWith(String prefijo);

    // SELECT * FROM productos WHERE stock > 0 (con paginacion)
    Page<Producto> findByStockGreaterThan(Integer stock, Pageable pageable);

    // SELECT COUNT(*) FROM productos WHERE activo = true
    long countByActivoTrue();

    // SELECT CASE WHEN COUNT(*) > 0 THEN true ELSE false END
    boolean existsBySkuIgnoreCase(String sku);

    // DELETE FROM productos WHERE activo = false
    @Transactional
    void deleteByActivoFalse();

    // Top/First: limitar resultados
    List<Producto> findTop5ByOrderByPrecioDesc();
    Optional<Producto> findFirstByOrderByFechaCreacionDesc();
}
```

### Palabras Clave para Query Methods

| Palabra Clave | Ejemplo | SQL Generado |
|---------------|---------|--------------|
| `And` | `findByNombreAndPrecio` | `WHERE nombre = ? AND precio = ?` |
| `Or` | `findByNombreOrDescripcion` | `WHERE nombre = ? OR descripcion = ?` |
| `Between` | `findByPrecioBetween` | `WHERE precio BETWEEN ? AND ?` |
| `LessThan` | `findByPrecioLessThan` | `WHERE precio < ?` |
| `GreaterThanEqual` | `findByStockGreaterThanEqual` | `WHERE stock >= ?` |
| `Like` | `findByNombreLike` | `WHERE nombre LIKE ?` |
| `Containing` | `findByNombreContaining` | `WHERE nombre LIKE %?%` |
| `StartingWith` | `findByNombreStartingWith` | `WHERE nombre LIKE ?%` |
| `EndingWith` | `findByNombreEndingWith` | `WHERE nombre LIKE %?` |
| `IgnoreCase` | `findByNombreIgnoreCase` | `WHERE LOWER(nombre) = LOWER(?)` |
| `In` | `findByIdIn` | `WHERE id IN (?, ?, ?)` |
| `NotNull` | `findByEmailNotNull` | `WHERE email IS NOT NULL` |
| `IsNull` | `findByFechaBajaIsNull` | `WHERE fecha_baja IS NULL` |
| `True/False` | `findByActivoTrue` | `WHERE activo = true` |
| `OrderBy` | `findByOrderByNombreAsc` | `ORDER BY nombre ASC` |
| `Not` | `findByEstadoNot` | `WHERE estado <> ?` |
| `Top/First` | `findTop10By` | `LIMIT 10` |

---

## @Query - Consultas Personalizadas

```java
public interface ProductoRepository extends JpaRepository<Producto, Long> {

    // JPQL: consulta sobre entidades Java (no tablas SQL)
    @Query("SELECT p FROM Producto p WHERE p.precio > :precio AND p.activo = true")
    List<Producto> buscarCaros(@Param("precio") BigDecimal precio);

    // JPQL con JOIN
    @Query("""
        SELECT p FROM Producto p
        JOIN FETCH p.categoria c
        WHERE c.nombre = :categoriaNombre
          AND p.activo = true
        ORDER BY p.precio DESC
        """)
    List<Producto> buscarPorCategoria(@Param("categoriaNombre") String categoriaNombre);

    // JPQL con paginacion (requiere countQuery separado con JOIN)
    @Query(value = """
        SELECT p FROM Producto p
        JOIN p.categoria c
        WHERE c.id = :categoriaId
        """,
        countQuery = """
        SELECT COUNT(p) FROM Producto p
        WHERE p.categoria.id = :categoriaId
        """)
    Page<Producto> buscarPorCategoriaConPaginacion(
            @Param("categoriaId") Long categoriaId, Pageable pageable);

    // SQL nativo: cuando JPQL no alcanza
    @Query(value = """
        SELECT p.* FROM productos p
        WHERE p.nombre ILIKE '%' || :termino || '%'
          AND p.activo = true
        ORDER BY p.precio
        """, nativeQuery = true)
    List<Producto> busquedaFullText(@Param("termino") String termino);

    // Actualizar con @Modifying
    @Modifying
    @Transactional
    @Query("UPDATE Producto p SET p.activo = false WHERE p.id = :id")
    int desactivar(@Param("id") Long id);

    // Eliminar con @Modifying
    @Modifying
    @Transactional
    @Query("DELETE FROM Producto p WHERE p.activo = false AND p.fechaCreacion < :fecha")
    int eliminarInactivosAntesDe(@Param("fecha") LocalDateTime fecha);

    // Proyeccion escalar
    @Query("SELECT AVG(p.precio) FROM Producto p WHERE p.activo = true")
    BigDecimal precioPromedio();

    // Proyeccion a DTO con constructor expression
    @Query("""
        SELECT new com.miapp.dto.ProductoResumen(p.id, p.nombre, p.precio, c.nombre)
        FROM Producto p
        JOIN p.categoria c
        WHERE p.activo = true
        """)
    List<ProductoResumen> obtenerResumenes();
}
```

---

## Projections (Proyecciones)

```java
// Interface-based Projection (recomendada)
// Solo trae las columnas necesarias desde la BD
public interface ProductoResumenView {
    Long getId();
    String getNombre();
    BigDecimal getPrecio();

    // Proyeccion anidada
    CategoriaView getCategoria();

    interface CategoriaView {
        String getNombre();
    }

    // SpEL expression para campos calculados
    @Value("#{target.nombre + ' - $' + target.precio}")
    String getDescripcionConPrecio();
}

// Uso en el repositorio
public interface ProductoRepository extends JpaRepository<Producto, Long> {

    // Spring genera: SELECT p.id, p.nombre, p.precio, c.nombre
    // en lugar de SELECT p.* (mas eficiente)
    List<ProductoResumenView> findByActivoTrue();

    // Con paginacion
    Page<ProductoResumenView> findByActivoTrue(Pageable pageable);

    // Con @Query
    @Query("SELECT p FROM Producto p WHERE p.precio > :min")
    List<ProductoResumenView> buscarCaros(@Param("min") BigDecimal min);
}

// Class-based Projection con record (Java 21)
public record ProductoResumenDTO(
    Long id,
    String nombre,
    BigDecimal precio
) {}

// Uso con constructor expression en @Query
@Query("""
    SELECT new com.miapp.dto.ProductoResumenDTO(p.id, p.nombre, p.precio)
    FROM Producto p WHERE p.activo = true
    """)
List<ProductoResumenDTO> obtenerResumenes();
```

---

## Dynamic Projections

```java
// Un solo metodo que devuelve diferentes proyecciones segun el tipo
public interface ProductoRepository extends JpaRepository<Producto, Long> {

    // El tipo generico T determina que proyeccion usar
    <T> List<T> findByActivoTrue(Class<T> tipo);

    <T> Optional<T> findById(Long id, Class<T> tipo);
}

// Uso
List<ProductoResumenView> resumenes = productoRepository.findByActivoTrue(ProductoResumenView.class);
List<ProductoDetalleView> detalles = productoRepository.findByActivoTrue(ProductoDetalleView.class);
List<Producto> completos = productoRepository.findByActivoTrue(Producto.class);
```

---

## Custom Repository (Implementacion Personalizada)

```java
// 1. Definir interfaz con metodos custom
public interface ProductoRepositoryCustom {
    List<Producto> busquedaAvanzada(String nombre, BigDecimal precioMin,
                                     BigDecimal precioMax, List<Long> categoriaIds);
}

// 2. Implementacion (sufijo "Impl" es obligatorio por convencion)
@Repository
@RequiredArgsConstructor
public class ProductoRepositoryImpl implements ProductoRepositoryCustom {

    private final EntityManager entityManager;

    @Override
    public List<Producto> busquedaAvanzada(String nombre, BigDecimal precioMin,
                                            BigDecimal precioMax, List<Long> categoriaIds) {
        CriteriaBuilder cb = entityManager.getCriteriaBuilder();
        CriteriaQuery<Producto> query = cb.createQuery(Producto.class);
        Root<Producto> root = query.from(Producto.class);

        List<Predicate> predicados = new ArrayList<>();

        if (nombre != null && !nombre.isBlank()) {
            predicados.add(cb.like(cb.lower(root.get("nombre")),
                    "%" + nombre.toLowerCase() + "%"));
        }

        if (precioMin != null) {
            predicados.add(cb.greaterThanOrEqualTo(root.get("precio"), precioMin));
        }

        if (precioMax != null) {
            predicados.add(cb.lessThanOrEqualTo(root.get("precio"), precioMax));
        }

        if (categoriaIds != null && !categoriaIds.isEmpty()) {
            predicados.add(root.get("categoria").get("id").in(categoriaIds));
        }

        predicados.add(cb.isTrue(root.get("activo")));

        query.where(cb.and(predicados.toArray(new Predicate[0])));
        query.orderBy(cb.asc(root.get("nombre")));

        return entityManager.createQuery(query).getResultList();
    }
}

// 3. El repositorio principal extiende ambas interfaces
public interface ProductoRepository
        extends JpaRepository<Producto, Long>,
                ProductoRepositoryCustom {    // Metodos custom disponibles
    // Query methods normales + metodos custom
}
```

---

## save() vs saveAndFlush() vs saveAll()

| Metodo | Descripcion | Cuando Usarlo |
|--------|-------------|---------------|
| `save(entity)` | Persiste o actualiza; flush al final de la TX | La mayoria de casos |
| `saveAndFlush(entity)` | Persiste y ejecuta flush inmediatamente | Necesitas el ID generado ahora |
| `saveAll(entities)` | Guarda una coleccion de entidades | Inserciones masivas |
| `saveAllAndFlush(entities)` | Guarda coleccion + flush inmediato | Masivo con ID inmediato |

```java
// save: no ejecuta INSERT hasta el commit de la transaccion
Producto p = productoRepository.save(new Producto("Test", new BigDecimal("10")));
// p.getId() puede ser null si la estrategia es SEQUENCE con allocation

// saveAndFlush: ejecuta INSERT inmediatamente
Producto p2 = productoRepository.saveAndFlush(new Producto("Test2", new BigDecimal("20")));
// p2.getId() siempre tiene valor

// saveAll: mas eficiente para multiples entidades (batch)
List<Producto> productos = List.of(producto1, producto2, producto3);
List<Producto> guardados = productoRepository.saveAll(productos);
```

---

## getReferenceById vs findById

```java
// findById: ejecuta SELECT inmediatamente
// Devuelve Optional<Producto>
Optional<Producto> producto = productoRepository.findById(1L);

// getReferenceById: devuelve un proxy (lazy)
// NO ejecuta SELECT hasta que accedas a un campo
// Util para setear relaciones sin cargar la entidad completa
Producto ref = productoRepository.getReferenceById(1L);

// Caso de uso: asignar categoria sin cargar la categoria
Producto producto = new Producto();
producto.setNombre("Nuevo Producto");
producto.setCategoria(categoriaRepository.getReferenceById(5L)); // No hay SELECT a categorias
productoRepository.save(producto);
// Solo INSERT en productos con categoria_id = 5
```

---

## Errores Comunes en Entrevistas

| Error | Explicacion |
|-------|-------------|
| No usar `@Transactional(readOnly = true)` en lecturas | Pierde optimizaciones de Hibernate y pool de conexiones |
| Usar `findAll()` sin paginacion en tablas grandes | Puede cargar millones de registros en memoria |
| Olvidar `@Modifying` en @Query de UPDATE/DELETE | Spring espera un SELECT y lanza error |
| No entender la diferencia entre save() y persist() | save() usa merge() para entidades existentes (detached) |
| Llamar save() dentro de @Transactional sin necesidad | Dirty checking ya detecta cambios en entidades managed |
| Usar findById() cuando solo necesitas la FK | getReferenceById() evita la consulta SELECT |

---

## Checklist

- [ ] Repositorios extienden `JpaRepository<T, ID>`
- [ ] Query methods siguen la convencion de nombres
- [ ] @Query para consultas complejas que no se expresan con nombres
- [ ] Projections para traer solo los campos necesarios
- [ ] @Modifying + @Transactional en queries de UPDATE/DELETE
- [ ] Paginacion en endpoints que devuelven listas
- [ ] Custom repository para logica compleja con CriteriaBuilder

---

## Ejercicio Practico

1. Crea un `LibroRepository` con los siguientes query methods:
   - Buscar por titulo (parcial, case-insensitive)
   - Buscar por autor y genero
   - Buscar por rango de precio con paginacion
   - Contar libros por genero
2. Agrega una @Query con JPQL para buscar los 10 libros mas caros por categoria
3. Crea una proyeccion `LibroResumenView` con solo id, titulo y precio
4. Implementa un custom repository con busqueda dinamica usando CriteriaBuilder

---

## FAQ

**¿Spring Data JPA genera las consultas SQL en tiempo de compilacion?**
No. Las genera en runtime al arrancar la aplicacion. Si hay errores en los nombres de
los query methods, se detectan al iniciar (startup), no en compilacion.

**¿Puedo combinar query methods y @Query en el mismo repositorio?**
Si. Puedes tener query methods derivados del nombre junto con @Query personalizados
en la misma interfaz.

**¿Que pasa si el nombre del query method es incorrecto?**
Spring lanza una excepcion al arrancar la aplicacion indicando que no puede derivar
la consulta del nombre del metodo.

---

> **Siguiente:** [04 - Estrategias de Fetch y Problema N+1](./04-fetch-n1.md)
