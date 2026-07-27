# 04 - Estrategias de Fetch y el Problema N+1

## ¿Que es el Problema N+1?

El **problema N+1** ocurre cuando una consulta principal (1) dispara N consultas adicionales
para cargar relaciones. Es el problema de rendimiento mas comun con JPA/Hibernate.

---

## Visualizacion del Problema

```mermaid
sequenceDiagram
    participant S as Service
    participant H as Hibernate
    participant DB as Base de Datos

    Note over S,DB: Cargar 100 productos con su categoria

    S->>H: findAll() - Productos
    H->>DB: SELECT * FROM productos (1 consulta)
    DB-->>H: 100 productos

    loop Por cada producto (N = 100)
        H->>DB: SELECT * FROM categorias WHERE id = ? (N consultas)
        DB-->>H: 1 categoria
    end

    Note over S,DB: Total: 1 + 100 = 101 consultas
```

```java
// Codigo que causa N+1
@Service
public class ProductoService {

    @Transactional(readOnly = true)
    public List<ProductoDTO> listarTodos() {
        List<Producto> productos = productoRepository.findAll(); // 1 consulta

        return productos.stream()
                .map(p -> new ProductoDTO(
                        p.getId(),
                        p.getNombre(),
                        p.getCategoria().getNombre()  // N consultas adicionales!
                ))
                .toList();
    }
}
```

---

## LAZY vs EAGER: Defaults y Comportamiento

| Anotacion | FetchType Default | Recomendado |
|-----------|------------------|-------------|
| `@ManyToOne` | **EAGER** | Cambiar a LAZY |
| `@OneToOne` | **EAGER** | Cambiar a LAZY |
| `@OneToMany` | LAZY | Mantener LAZY |
| `@ManyToMany` | LAZY | Mantener LAZY |

```java
// SIEMPRE declarar LAZY explicitamente en @ManyToOne y @OneToOne
@ManyToOne(fetch = FetchType.LAZY)    // Evita carga automatica
@JoinColumn(name = "categoria_id")
private Categoria categoria;

@OneToOne(fetch = FetchType.LAZY)     // Evita carga automatica
@JoinColumn(name = "perfil_id")
private Perfil perfil;
```

**Importante:** LAZY no resuelve N+1 por si solo. Solo pospone el problema hasta que
accedes al campo. Si iteras y accedes a la relacion, sigue siendo N+1.

---

## Solucion 1: JOIN FETCH en JPQL

La solucion mas directa y eficiente. Una sola consulta con JOIN carga todo.

```java
public interface ProductoRepository extends JpaRepository<Producto, Long> {

    // JOIN FETCH: carga productos Y categorias en UNA sola consulta
    @Query("""
        SELECT p FROM Producto p
        JOIN FETCH p.categoria
        WHERE p.activo = true
        """)
    List<Producto> findAllConCategoria();

    // JOIN FETCH con filtro
    @Query("""
        SELECT p FROM Producto p
        JOIN FETCH p.categoria c
        WHERE c.nombre = :categoriaNombre
        ORDER BY p.precio DESC
        """)
    List<Producto> findByCategoriaConFetch(@Param("categoriaNombre") String categoriaNombre);

    // JOIN FETCH multiple: cargar varias relaciones
    @Query("""
        SELECT DISTINCT p FROM Producto p
        JOIN FETCH p.categoria
        LEFT JOIN FETCH p.imagenes
        WHERE p.id = :id
        """)
    Optional<Producto> findByIdConRelaciones(@Param("id") Long id);

    // JOIN FETCH con paginacion (requiere countQuery separado)
    @Query(value = """
        SELECT p FROM Producto p
        JOIN FETCH p.categoria
        WHERE p.activo = true
        """,
        countQuery = """
        SELECT COUNT(p) FROM Producto p
        WHERE p.activo = true
        """)
    Page<Producto> findAllConCategoriaPage(Pageable pageable);
}
```

```mermaid
sequenceDiagram
    participant S as Service
    participant H as Hibernate
    participant DB as Base de Datos

    Note over S,DB: Con JOIN FETCH

    S->>H: findAllConCategoria()
    H->>DB: SELECT p.*, c.* FROM productos p JOIN categorias c ON p.categoria_id = c.id
    DB-->>H: 100 filas con producto + categoria

    Note over S,DB: Total: 1 consulta (en lugar de 101)
```

---

## Solucion 2: @EntityGraph

Permite definir que relaciones cargar sin modificar la consulta JPQL.

```java
public interface ProductoRepository extends JpaRepository<Producto, Long> {

    // EntityGraph inline: especifica que relaciones cargar como EAGER
    @EntityGraph(attributePaths = {"categoria"})
    List<Producto> findByActivoTrue();

    // EntityGraph con multiples relaciones
    @EntityGraph(attributePaths = {"categoria", "imagenes", "proveedor"})
    Optional<Producto> findById(Long id);

    // EntityGraph con relaciones anidadas
    @EntityGraph(attributePaths = {"categoria", "categoria.departamento"})
    List<Producto> findByPrecioGreaterThan(BigDecimal precio);

    // EntityGraph nombrado (definido en la entidad)
    @EntityGraph(value = "Producto.completo", type = EntityGraph.EntityGraphType.LOAD)
    List<Producto> findAll();
}

// EntityGraph nombrado en la entidad
@Entity
@NamedEntityGraph(
    name = "Producto.completo",
    attributeNodes = {
        @NamedAttributeNode("categoria"),
        @NamedAttributeNode(value = "imagenes", subgraph = "imagenes-subgraph")
    },
    subgraphs = {
        @NamedSubgraph(
            name = "imagenes-subgraph",
            attributeNodes = @NamedAttributeNode("archivo")
        )
    }
)
public class Producto {
    // ...
}
```

### EntityGraph Types

| Tipo | Comportamiento |
|------|---------------|
| `LOAD` | Los atributos especificados se cargan EAGER, el resto usa su configuracion por defecto |
| `FETCH` | Los atributos especificados se cargan EAGER, el resto se cargan LAZY |

---

## Solucion 3: @BatchSize

Reduce N+1 agrupando las consultas de relaciones en lotes.

```java
// En la entidad: configura el tamano del batch
@Entity
public class Producto {

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "categoria_id")
    private Categoria categoria;

    // @BatchSize en la coleccion
    @OneToMany(mappedBy = "producto")
    @BatchSize(size = 25)    // Carga hasta 25 relaciones por consulta
    private List<Imagen> imagenes;
}

// Tambien se puede poner en la clase referenciada
@Entity
@BatchSize(size = 25)    // Aplica a todas las relaciones que apunten a Categoria
public class Categoria {
    // ...
}
```

```mermaid
sequenceDiagram
    participant S as Service
    participant H as Hibernate
    participant DB as Base de Datos

    Note over S,DB: Con @BatchSize(size = 25) y 100 productos

    S->>H: findAll() - Productos
    H->>DB: SELECT * FROM productos (1 consulta)
    DB-->>H: 100 productos

    H->>DB: SELECT * FROM categorias WHERE id IN (?,?,?,...,?) (25 ids)
    H->>DB: SELECT * FROM categorias WHERE id IN (?,?,?,...,?) (25 ids)
    H->>DB: SELECT * FROM categorias WHERE id IN (?,?,?,...,?) (25 ids)
    H->>DB: SELECT * FROM categorias WHERE id IN (?,?,?,...,?) (25 ids)

    Note over S,DB: Total: 1 + 4 = 5 consultas (en lugar de 101)
```

### Configuracion Global de BatchSize

```yaml
# application.yml
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 16    # Aplica a TODAS las relaciones LAZY
```

---

## Solucion 4: Subselect Fetch

```java
@Entity
public class Categoria {

    @OneToMany(mappedBy = "categoria")
    @Fetch(FetchMode.SUBSELECT)    // Carga TODOS los hijos con un subselect
    private List<Producto> productos;
}
```

```sql
-- Hibernate genera:
SELECT * FROM productos
WHERE categoria_id IN (
    SELECT id FROM categorias WHERE ...  -- Subquery de la consulta original
)
-- Solo 2 consultas total sin importar cuantas categorias haya
```

---

## Comparativa de Soluciones

| Solucion | Consultas | Complejidad | Paginacion | Recomendacion |
|----------|-----------|-------------|------------|---------------|
| JOIN FETCH | 1 | Baja | Requiere countQuery | **Preferida** para relaciones @ManyToOne |
| @EntityGraph | 1 | Baja | Si | **Preferida** cuando no necesitas @Query |
| @BatchSize | 1 + N/batch | Muy baja | Si | Buena para colecciones grandes |
| Subselect | 2 | Baja | Si | Buena para @OneToMany |
| DTO Projection | 1 | Media | Si | **Ideal** para endpoints de lectura |

---

## Solucion 5: Proyecciones DTO (La Mas Eficiente)

```java
// Traer solo los datos necesarios, sin entidades completas
// Esta es la solucion MAS eficiente porque no carga entidades en el persistence context

// DTO
public record ProductoConCategoriaDTO(
    Long id,
    String nombre,
    BigDecimal precio,
    String categoriaNombre
) {}

// Repository con constructor expression
@Query("""
    SELECT new com.miapp.dto.ProductoConCategoriaDTO(
        p.id, p.nombre, p.precio, c.nombre
    )
    FROM Producto p
    JOIN p.categoria c
    WHERE p.activo = true
    """)
List<ProductoConCategoriaDTO> findAllProductoConCategoria();

// O usar interface projection
public interface ProductoConCategoriaView {
    Long getId();
    String getNombre();
    BigDecimal getPrecio();

    CategoriaView getCategoria();
    interface CategoriaView {
        String getNombre();
    }
}

List<ProductoConCategoriaView> findByActivoTrue();
```

---

## Detectar el Problema N+1

### 1. Habilitar logging de SQL

```yaml
# application.yml (solo en desarrollo)
spring:
  jpa:
    show-sql: true
    properties:
      hibernate:
        format_sql: true
        # Muestra los parametros de las consultas
        # (requiere dependencia p6spy o log4jdbc)

# Logging detallado de Hibernate
logging:
  level:
    org.hibernate.SQL: DEBUG
    org.hibernate.orm.jdbc.bind: TRACE
```

### 2. Usar Hibernate Statistics

```java
@Configuration
public class HibernateStatsConfig {

    @Bean
    public StatisticsService statisticsService(EntityManagerFactory emf) {
        SessionFactory sessionFactory = emf.unwrap(SessionFactory.class);
        sessionFactory.getStatistics().setStatisticsEnabled(true);
        return new StatisticsService(sessionFactory);
    }
}

@Service
@RequiredArgsConstructor
@Slf4j
public class StatisticsService {

    private final SessionFactory sessionFactory;

    public void logStats() {
        Statistics stats = sessionFactory.getStatistics();
        log.info("Queries ejecutadas: {}", stats.getQueryExecutionCount());
        log.info("Entidades cargadas: {}", stats.getEntityLoadCount());
        log.info("Colecciones cargadas: {}", stats.getCollectionLoadCount());
        stats.clear();
    }
}
```

### 3. Tests que detectan N+1

```java
@DataJpaTest
class ProductoRepositoryN1Test {

    @Autowired
    private ProductoRepository productoRepository;

    @PersistenceContext
    private EntityManager entityManager;

    @Test
    void findAll_noDeberiaGenerarN1() {
        // Arrange: crear datos de prueba
        // ...

        // Act
        SessionFactory sf = entityManager.getEntityManagerFactory()
                .unwrap(SessionFactory.class);
        Statistics stats = sf.getStatistics();
        stats.setStatisticsEnabled(true);
        stats.clear();

        List<Producto> productos = productoRepository.findAllConCategoria();
        // Forzar acceso a la relacion
        productos.forEach(p -> p.getCategoria().getNombre());

        // Assert: solo debe haber 1 consulta
        long queryCount = stats.getQueryExecutionCount();
        assertThat(queryCount).isLessThanOrEqualTo(2);  // 1 query + posible count
    }
}
```

---

## Patron Comun: Servicio con Fetch Optimizado

```java
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class ProductoService {

    private final ProductoRepository productoRepository;

    // MALO: causa N+1
    public List<ProductoDTO> listarTodosMalo() {
        return productoRepository.findAll().stream()       // 1 consulta
                .map(p -> new ProductoDTO(
                        p.getId(),
                        p.getNombre(),
                        p.getCategoria().getNombre()))      // N consultas!
                .toList();
    }

    // BUENO: JOIN FETCH elimina N+1
    public List<ProductoDTO> listarTodosBueno() {
        return productoRepository.findAllConCategoria().stream()  // 1 consulta
                .map(p -> new ProductoDTO(
                        p.getId(),
                        p.getNombre(),
                        p.getCategoria().getNombre()))      // Ya cargado, sin query
                .toList();
    }

    // MEJOR: proyeccion DTO directa
    public List<ProductoConCategoriaDTO> listarTodosMejor() {
        return productoRepository.findAllProductoConCategoria(); // 1 consulta, sin entidades
    }
}
```

---

## N+1 con Colecciones (@OneToMany)

```java
// Problema especifico con colecciones: MultipleBagFetchException
// No se pueden hacer dos JOIN FETCH de colecciones (List) simultaneas

// ESTO LANZA EXCEPCION:
@Query("""
    SELECT p FROM Producto p
    JOIN FETCH p.imagenes
    JOIN FETCH p.comentarios
    """)
List<Producto> findConImagenesYComentarios();
// MultipleBagFetchException!

// SOLUCION 1: Usar Set en lugar de List
@OneToMany(mappedBy = "producto")
private Set<Imagen> imagenes = new HashSet<>();

@OneToMany(mappedBy = "producto")
private Set<Comentario> comentarios = new HashSet<>();

// SOLUCION 2: Dos consultas separadas con @BatchSize
@OneToMany(mappedBy = "producto")
@BatchSize(size = 20)
private List<Imagen> imagenes = new ArrayList<>();

@OneToMany(mappedBy = "producto")
@BatchSize(size = 20)
private List<Comentario> comentarios = new ArrayList<>();

// SOLUCION 3: Dos @EntityGraph separados
@EntityGraph(attributePaths = "imagenes")
@Query("SELECT p FROM Producto p WHERE p.id = :id")
Optional<Producto> findByIdConImagenes(@Param("id") Long id);

@EntityGraph(attributePaths = "comentarios")
@Query("SELECT p FROM Producto p WHERE p.id = :id")
Optional<Producto> findByIdConComentarios(@Param("id") Long id);
```

---

## Errores Comunes en Entrevistas

| Error | Explicacion |
|-------|-------------|
| Creer que LAZY resuelve N+1 | LAZY solo pospone la carga; si iteras, sigue siendo N+1 |
| No usar JOIN FETCH con paginacion | Sin countQuery, Hibernate pagina en memoria (warning en logs) |
| JOIN FETCH de dos List (bags) | `MultipleBagFetchException`; usar Set o separar consultas |
| Ignorar el problema en desarrollo | Con pocos datos no se nota; en produccion es devastador |
| EAGER en todas las relaciones | Carga todo el grafo de objetos, peor rendimiento |
| No verificar con statistics/logs | El problema solo se detecta viendo las consultas SQL reales |

---

## Ejercicio Practico

1. Crea entidades `Autor`, `Libro` y `Genero` con relaciones ManyToOne y ManyToMany
2. Escribe un test que demuestre el problema N+1 al listar libros con sus autores
3. Resuelve usando JOIN FETCH y verifica con Hibernate Statistics
4. Implementa una proyeccion DTO que traiga libro + autor + generos en una sola consulta
5. Configura `default_batch_fetch_size: 16` y compara la cantidad de consultas

---

## FAQ

**¿JOIN FETCH funciona con paginacion?**
Si, pero necesitas un `countQuery` separado. Sin el, Hibernate carga todo en memoria
y pagina en Java (warning: "firstResult/maxResults specified with collection fetch").

**¿Puedo usar @EntityGraph y @Query juntos?**
Si. `@EntityGraph` aplica el grafo sobre la consulta definida en `@Query`.

**¿BatchSize global afecta el rendimiento?**
No negativamente. Un `default_batch_fetch_size` de 16 es una buena practica general.
Reduce N+1 a N/16+1 sin esfuerzo adicional.

---

> **Siguiente:** [05 - Transacciones](./05-transacciones.md)
