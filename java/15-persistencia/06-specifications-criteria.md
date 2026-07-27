# 06 - Specifications y CriteriaBuilder

## ¿Por Que Consultas Dinamicas?

Cuando los filtros de busqueda son opcionales y combinables, escribir un `@Query` para cada
combinacion resulta impracticable. Las **Specifications** permiten construir consultas
dinamicamente de forma type-safe.

---

## Arquitectura de Consultas Dinamicas

```mermaid
graph LR
    A[Controller] -->|Filtros opcionales| B[Service]
    B -->|Specification| C[Repository]
    C -->|CriteriaBuilder| D[Hibernate]
    D -->|SQL dinamico| E[(BD)]

    style B fill:#e8f5e9
    style C fill:#fff3e0
```

---

## Configurar JpaSpecificationExecutor

```java
// ProductoRepository.java
// El repositorio debe extender JpaSpecificationExecutor

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.JpaSpecificationExecutor;

public interface ProductoRepository
        extends JpaRepository<Producto, Long>,
                JpaSpecificationExecutor<Producto> {   // Habilita Specifications
    // Los metodos de JpaSpecificationExecutor:
    // - findAll(Specification<T> spec)
    // - findAll(Specification<T> spec, Pageable pageable)
    // - findAll(Specification<T> spec, Sort sort)
    // - findOne(Specification<T> spec)
    // - count(Specification<T> spec)
    // - exists(Specification<T> spec)
}
```

---

## Crear Specifications

```java
// ProductoSpecification.java
// Clase con metodos estaticos que crean Specifications reutilizables

import org.springframework.data.jpa.domain.Specification;
import jakarta.persistence.criteria.*;

public final class ProductoSpecification {

    private ProductoSpecification() {} // No instanciable

    /**
     * Filtra productos por nombre (busqueda parcial, case-insensitive).
     */
    public static Specification<Producto> nombreContiene(String nombre) {
        return (root, query, cb) -> {
            if (nombre == null || nombre.isBlank()) {
                return cb.conjunction(); // Sin filtro (WHERE 1=1)
            }
            // LOWER(nombre) LIKE LOWER('%nombre%')
            return cb.like(
                    cb.lower(root.get("nombre")),
                    "%" + nombre.toLowerCase() + "%"
            );
        };
    }

    /**
     * Filtra productos cuyo precio este entre un rango.
     */
    public static Specification<Producto> precioEntre(BigDecimal min, BigDecimal max) {
        return (root, query, cb) -> {
            if (min == null && max == null) return cb.conjunction();
            if (min != null && max != null) {
                return cb.between(root.get("precio"), min, max);
            }
            if (min != null) {
                return cb.greaterThanOrEqualTo(root.get("precio"), min);
            }
            return cb.lessThanOrEqualTo(root.get("precio"), max);
        };
    }

    /**
     * Filtra productos por categoria (JOIN con tabla categorias).
     */
    public static Specification<Producto> categoriaEs(String categoriaNombre) {
        return (root, query, cb) -> {
            if (categoriaNombre == null) return cb.conjunction();
            // JOIN con la relacion "categoria"
            Join<Producto, Categoria> categoriaJoin = root.join("categoria", JoinType.INNER);
            return cb.equal(categoriaJoin.get("nombre"), categoriaNombre);
        };
    }

    /**
     * Filtra productos activos.
     */
    public static Specification<Producto> activo() {
        return (root, query, cb) -> cb.isTrue(root.get("activo"));
    }

    /**
     * Filtra productos con stock disponible.
     */
    public static Specification<Producto> conStock() {
        return (root, query, cb) -> cb.greaterThan(root.get("stock"), 0);
    }

    /**
     * Filtra productos creados despues de una fecha.
     */
    public static Specification<Producto> creadoDespuesDe(LocalDateTime fecha) {
        return (root, query, cb) -> {
            if (fecha == null) return cb.conjunction();
            return cb.greaterThanOrEqualTo(root.get("fechaCreacion"), fecha);
        };
    }

    /**
     * Filtra productos por multiples categorias (IN).
     */
    public static Specification<Producto> categoriaEn(List<Long> categoriaIds) {
        return (root, query, cb) -> {
            if (categoriaIds == null || categoriaIds.isEmpty()) return cb.conjunction();
            return root.get("categoria").get("id").in(categoriaIds);
        };
    }
}
```

---

## Componer Specifications

```java
// ProductoService.java
// Combinar Specifications con and() y or()

@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class ProductoService {

    private final ProductoRepository productoRepository;

    /**
     * Busca productos combinando filtros opcionales dinamicamente.
     * Solo se aplican los filtros que no son null.
     */
    public Page<Producto> buscar(ProductoFiltro filtro, Pageable pageable) {
        // Construir Specification combinando filtros con AND
        Specification<Producto> spec = Specification
                .where(ProductoSpecification.nombreContiene(filtro.nombre()))
                .and(ProductoSpecification.precioEntre(filtro.precioMin(), filtro.precioMax()))
                .and(ProductoSpecification.categoriaEs(filtro.categoria()))
                .and(ProductoSpecification.activo())
                .and(ProductoSpecification.conStock());

        return productoRepository.findAll(spec, pageable);
    }

    /**
     * Ejemplo con OR: buscar por nombre O descripcion.
     */
    public List<Producto> buscarPorTexto(String texto) {
        Specification<Producto> spec = Specification
                .where(ProductoSpecification.nombreContiene(texto))
                .or(descripcionContiene(texto));

        return productoRepository.findAll(spec);
    }

    // Specification inline
    private Specification<Producto> descripcionContiene(String texto) {
        return (root, query, cb) -> {
            if (texto == null) return cb.conjunction();
            return cb.like(cb.lower(root.get("descripcion")),
                    "%" + texto.toLowerCase() + "%");
        };
    }
}

// DTO de filtros (record Java 21)
record ProductoFiltro(
    String nombre,
    BigDecimal precioMin,
    BigDecimal precioMax,
    String categoria,
    Boolean soloConStock
) {}
```

---

## CriteriaBuilder - API de JPA

El `CriteriaBuilder` es la API estandar de JPA para construir consultas programaticamente.

### Operaciones del CriteriaBuilder

| Metodo | SQL Equivalente | Ejemplo |
|--------|----------------|---------|
| `cb.equal(x, y)` | `x = y` | `cb.equal(root.get("estado"), "ACTIVO")` |
| `cb.notEqual(x, y)` | `x <> y` | `cb.notEqual(root.get("tipo"), "BORRADOR")` |
| `cb.like(x, pat)` | `x LIKE pat` | `cb.like(root.get("nombre"), "%java%")` |
| `cb.between(x,a,b)` | `x BETWEEN a AND b` | `cb.between(root.get("precio"), 10, 100)` |
| `cb.greaterThan()` | `x > y` | `cb.greaterThan(root.get("stock"), 0)` |
| `cb.lessThanOrEqualTo()` | `x <= y` | `cb.lessThanOrEqualTo(root.get("precio"), max)` |
| `cb.isNull(x)` | `x IS NULL` | `cb.isNull(root.get("fechaBaja"))` |
| `cb.isNotNull(x)` | `x IS NOT NULL` | `cb.isNotNull(root.get("email"))` |
| `cb.isTrue(x)` | `x = true` | `cb.isTrue(root.get("activo"))` |
| `cb.in(x)` | `x IN (...)` | `root.get("id").in(ids)` |
| `cb.and(p1, p2)` | `p1 AND p2` | `cb.and(pred1, pred2)` |
| `cb.or(p1, p2)` | `p1 OR p2` | `cb.or(pred1, pred2)` |
| `cb.not(p)` | `NOT p` | `cb.not(pred)` |
| `cb.conjunction()` | `1 = 1` (true) | Predicado vacio |
| `cb.disjunction()` | `1 = 0` (false) | Predicado imposible |

---

## CriteriaBuilder Directo (sin Specification)

```java
// Usando EntityManager + CriteriaBuilder directamente

@Repository
@RequiredArgsConstructor
public class ProductoCustomRepository {

    private final EntityManager entityManager;

    /**
     * Consulta dinamica con CriteriaBuilder directo.
     */
    public List<Producto> buscarDinamico(String nombre, BigDecimal precioMax,
                                          Long categoriaId) {
        CriteriaBuilder cb = entityManager.getCriteriaBuilder();
        CriteriaQuery<Producto> query = cb.createQuery(Producto.class);
        Root<Producto> root = query.from(Producto.class);

        // Lista de predicados dinamicos
        List<Predicate> predicados = new ArrayList<>();

        // Agregar predicados segun los filtros presentes
        if (nombre != null && !nombre.isBlank()) {
            predicados.add(cb.like(
                    cb.lower(root.get("nombre")),
                    "%" + nombre.toLowerCase() + "%"
            ));
        }

        if (precioMax != null) {
            predicados.add(cb.lessThanOrEqualTo(root.get("precio"), precioMax));
        }

        if (categoriaId != null) {
            Join<Producto, Categoria> catJoin = root.join("categoria");
            predicados.add(cb.equal(catJoin.get("id"), categoriaId));
        }

        // Siempre filtrar activos
        predicados.add(cb.isTrue(root.get("activo")));

        // Aplicar todos los predicados con AND
        query.select(root)
                .where(cb.and(predicados.toArray(new Predicate[0])))
                .orderBy(cb.asc(root.get("nombre")));

        return entityManager.createQuery(query).getResultList();
    }

    /**
     * Consulta con agregaciones usando CriteriaBuilder.
     */
    public List<Object[]> estadisticasPorCategoria() {
        CriteriaBuilder cb = entityManager.getCriteriaBuilder();
        CriteriaQuery<Object[]> query = cb.createQuery(Object[].class);
        Root<Producto> root = query.from(Producto.class);
        Join<Producto, Categoria> catJoin = root.join("categoria");

        query.multiselect(
                catJoin.get("nombre"),           // Nombre de la categoria
                cb.count(root),                  // Cantidad de productos
                cb.avg(root.get("precio")),      // Precio promedio
                cb.sum(root.get("stock"))        // Stock total
        )
        .where(cb.isTrue(root.get("activo")))
        .groupBy(catJoin.get("nombre"))
        .having(cb.greaterThan(cb.count(root), 0L))
        .orderBy(cb.desc(cb.count(root)));

        return entityManager.createQuery(query).getResultList();
    }
}
```

---

## Controlador con Filtros Dinamicos

```java
@RestController
@RequestMapping("/api/productos")
@RequiredArgsConstructor
public class ProductoController {

    private final ProductoService productoService;

    /**
     * GET /api/productos?nombre=java&precioMin=10&precioMax=50&categoria=Libros&page=0&size=20
     * Todos los parametros son opcionales.
     */
    @GetMapping
    public ResponseEntity<Page<ProductoDTO>> buscar(
            @RequestParam(required = false) String nombre,
            @RequestParam(required = false) BigDecimal precioMin,
            @RequestParam(required = false) BigDecimal precioMax,
            @RequestParam(required = false) String categoria,
            @PageableDefault(size = 20, sort = "nombre") Pageable pageable) {

        ProductoFiltro filtro = new ProductoFiltro(nombre, precioMin, precioMax, categoria, true);
        Page<ProductoDTO> resultado = productoService.buscar(filtro, pageable)
                .map(ProductoMapper::toDTO);

        return ResponseEntity.ok(resultado);
    }
}
```

---

## Specification con Metamodel (Type-Safe)

```java
// Usar JPA Metamodel para evitar strings en los nombres de campos
// Requiere configurar hibernate-jpamodelgen en el pom.xml

// Clase generada automaticamente: Producto_.java
@StaticMetamodel(Producto.class)
public class Producto_ {
    public static volatile SingularAttribute<Producto, Long> id;
    public static volatile SingularAttribute<Producto, String> nombre;
    public static volatile SingularAttribute<Producto, BigDecimal> precio;
    public static volatile SingularAttribute<Producto, Boolean> activo;
    public static volatile SingularAttribute<Producto, Categoria> categoria;
}

// Specification type-safe
public static Specification<Producto> nombreContieneSafe(String nombre) {
    return (root, query, cb) -> {
        if (nombre == null) return cb.conjunction();
        return cb.like(
                cb.lower(root.get(Producto_.nombre)),   // Type-safe!
                "%" + nombre.toLowerCase() + "%"
        );
    };
}
```

```xml
<!-- pom.xml: generador de metamodel -->
<dependency>
    <groupId>org.hibernate.orm</groupId>
    <artifactId>hibernate-jpamodelgen</artifactId>
    <scope>provided</scope>
</dependency>
```

---

## Specification vs @Query vs CriteriaBuilder

| Caracteristica | `@Query` (JPQL) | Specification | CriteriaBuilder Directo |
|----------------|----------------|---------------|------------------------|
| Consulta fija | Ideal | No aplica | Excesivo |
| Consulta dinamica | Limitado | **Ideal** | Posible |
| Type-safety | No (strings) | Parcial | Parcial |
| Reutilizacion | Baja | **Alta** (composicion) | Media |
| Curva de aprendizaje | Baja | Media | Alta |
| Paginacion | Si | Si | Manual |
| Recomendado para | CRUD simple | Filtros dinamicos | Consultas muy complejas |

---

## Errores Comunes en Entrevistas

| Error | Explicacion |
|-------|-------------|
| No retornar `cb.conjunction()` para filtros nulos | Causa NullPointerException o WHERE null |
| Olvidar extender `JpaSpecificationExecutor` | El repositorio no tiene los metodos de Specification |
| No usar `cb.lower()` en busquedas de texto | La busqueda es case-sensitive por defecto |
| Crear JOINs duplicados | Cada Specification crea su propio JOIN; puede causar cartesian products |
| No componer con `.where().and()` | Usar `cb.and()` directo en lugar de la API fluida de Specification |
| Confundir `conjunction` con `disjunction` | conjunction = true (no filtra), disjunction = false (filtra todo) |

---

## Checklist

- [ ] Repositorio extiende `JpaSpecificationExecutor<T>`
- [ ] Specifications como metodos estaticos reutilizables
- [ ] Manejar null/blank retornando `cb.conjunction()`
- [ ] Composicion con `.where().and().or()`
- [ ] Paginacion integrada con `findAll(spec, pageable)`
- [ ] Considerar JPA Metamodel para type-safety
- [ ] Tests unitarios para cada Specification individual

---

## Ejercicio Practico

1. Crea un `LibroSpecification` con filtros: titulo, autor, genero, rango de precios, activo
2. Implementa un endpoint que acepte todos los filtros como query params opcionales
3. Agrega un filtro por fecha de publicacion (despues de / antes de)
4. Crea un filtro con OR: buscar en titulo O en descripcion
5. Escribe tests que verifiquen que las Specifications generan el SQL correcto

---

## FAQ

**¿Las Specifications son eficientes?**
Si. Generan el mismo SQL que un @Query bien escrito. La diferencia es que las construyen
dinamicamente en runtime.

**¿Puedo usar Specifications con proyecciones?**
No directamente con interface projections. Para eso se usa CriteriaBuilder con `query.multiselect()`
o constructor expressions en @Query.

**¿Specifications funcionan con SQL nativo?**
No. Las Specifications trabajan con JPQL/Criteria API. Para SQL nativo se usa `@Query(nativeQuery = true)`.

---

> **Siguiente:** [07 - Paginacion y Ordenamiento](./07-paginacion-ordenamiento.md)
