# SQL y JPA Cheatsheet

## SQL Basico

### CRUD

```sql
-- SELECT (Consultar)
SELECT id, nombre, precio FROM productos;
SELECT * FROM productos WHERE activo = true;
SELECT DISTINCT categoria FROM productos;
SELECT COUNT(*) FROM productos WHERE precio > 1000;

-- INSERT
INSERT INTO productos (nombre, precio, categoria)
VALUES ('Java 21 Book', 49.99, 'LIBROS');

-- INSERT multiple
INSERT INTO productos (nombre, precio) VALUES
    ('Item 1', 10.00),
    ('Item 2', 20.00),
    ('Item 3', 30.00);

-- UPDATE
UPDATE productos SET precio = 59.99 WHERE id = 1;
UPDATE productos SET activo = false WHERE stock = 0;

-- DELETE
DELETE FROM productos WHERE id = 1;
DELETE FROM productos WHERE activo = false AND fecha_creacion < '2023-01-01';
```

### WHERE - Condiciones

```sql
-- Comparacion
WHERE precio > 100
WHERE precio BETWEEN 50 AND 200
WHERE nombre = 'Java'
WHERE nombre != 'Python'
WHERE nombre IS NULL
WHERE nombre IS NOT NULL

-- Texto
WHERE nombre LIKE 'Java%'         -- Empieza con Java
WHERE nombre LIKE '%Boot'         -- Termina con Boot
WHERE nombre LIKE '%Spring%'      -- Contiene Spring
WHERE nombre ILIKE '%java%'       -- Case insensitive (PostgreSQL)

-- Listas
WHERE categoria IN ('LIBROS', 'CURSOS', 'VIDEOS')
WHERE id NOT IN (1, 2, 3)

-- Logicos
WHERE precio > 100 AND activo = true
WHERE categoria = 'LIBROS' OR categoria = 'CURSOS'
WHERE NOT activo
```

### ORDER BY, LIMIT, OFFSET

```sql
SELECT * FROM productos
ORDER BY precio DESC, nombre ASC
LIMIT 10
OFFSET 20;  -- Paginacion: pagina 3, 10 por pagina

-- PostgreSQL
SELECT * FROM productos ORDER BY precio LIMIT 10 OFFSET 20;

-- MySQL
SELECT * FROM productos ORDER BY precio LIMIT 20, 10;
```

### Funciones de Agregacion

```sql
SELECT
    COUNT(*) AS total,
    AVG(precio) AS precio_promedio,
    SUM(precio) AS suma_total,
    MIN(precio) AS precio_minimo,
    MAX(precio) AS precio_maximo
FROM productos
WHERE activo = true;

-- GROUP BY
SELECT categoria, COUNT(*), AVG(precio)
FROM productos
GROUP BY categoria
HAVING COUNT(*) > 5             -- Filtro despues de agrupar
ORDER BY COUNT(*) DESC;
```

### JOINs

```mermaid
graph LR
    subgraph "Tipos de JOIN"
        A[INNER JOIN] --> B[Solo coincidentes]
        C[LEFT JOIN] --> D[Todos de izquierda + coincidentes]
        E[RIGHT JOIN] --> F[Todos de derecha + coincidentes]
        G[FULL JOIN] --> H[Todos de ambos]
    end
```

```sql
-- INNER JOIN: Solo registros con coincidencia en ambas tablas
SELECT p.nombre, c.nombre AS categoria
FROM productos p
INNER JOIN categorias c ON p.categoria_id = c.id;

-- LEFT JOIN: Todos los productos, incluso sin categoria
SELECT p.nombre, c.nombre AS categoria
FROM productos p
LEFT JOIN categorias c ON p.categoria_id = c.id;

-- Multiple JOINs
SELECT
    ped.id AS pedido_id,
    cli.nombre AS cliente,
    prod.nombre AS producto,
    lp.cantidad,
    lp.precio_unitario
FROM pedidos ped
JOIN clientes cli ON ped.cliente_id = cli.id
JOIN lineas_pedido lp ON lp.pedido_id = ped.id
JOIN productos prod ON lp.producto_id = prod.id
WHERE ped.estado = 'CONFIRMADO'
ORDER BY ped.fecha_creacion DESC;
```

### Subqueries

```sql
-- Subquery en WHERE
SELECT * FROM productos
WHERE precio > (SELECT AVG(precio) FROM productos);

-- Subquery en FROM
SELECT categoria, promedio
FROM (
    SELECT categoria, AVG(precio) AS promedio
    FROM productos
    GROUP BY categoria
) subq
WHERE promedio > 100;

-- EXISTS
SELECT c.nombre FROM clientes c
WHERE EXISTS (
    SELECT 1 FROM pedidos p WHERE p.cliente_id = c.id
);

-- IN con subquery
SELECT * FROM productos
WHERE id IN (
    SELECT producto_id FROM lineas_pedido
    WHERE pedido_id = 42
);
```

### Window Functions

```sql
-- ROW_NUMBER: numero de fila
SELECT nombre, precio,
    ROW_NUMBER() OVER (ORDER BY precio DESC) AS ranking
FROM productos;

-- RANK con particion
SELECT nombre, categoria, precio,
    RANK() OVER (PARTITION BY categoria ORDER BY precio DESC) AS rank_en_categoria
FROM productos;

-- Running total
SELECT fecha, monto,
    SUM(monto) OVER (ORDER BY fecha) AS acumulado
FROM ventas;

-- Comparar con registro anterior
SELECT fecha, monto,
    LAG(monto) OVER (ORDER BY fecha) AS monto_anterior,
    monto - LAG(monto) OVER (ORDER BY fecha) AS diferencia
FROM ventas;
```

### DDL (Data Definition Language)

```sql
-- Crear tabla
CREATE TABLE productos (
    id BIGSERIAL PRIMARY KEY,          -- Auto-increment (PostgreSQL)
    nombre VARCHAR(100) NOT NULL,
    descripcion TEXT,
    precio DECIMAL(10,2) NOT NULL,
    stock INTEGER DEFAULT 0,
    activo BOOLEAN DEFAULT true,
    categoria_id BIGINT REFERENCES categorias(id),
    fecha_creacion TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    fecha_modificacion TIMESTAMP,
    CONSTRAINT chk_precio_positivo CHECK (precio > 0),
    CONSTRAINT chk_stock_positivo CHECK (stock >= 0)
);

-- Indices
CREATE INDEX idx_productos_nombre ON productos(nombre);
CREATE INDEX idx_productos_categoria ON productos(categoria_id);
CREATE UNIQUE INDEX idx_productos_codigo ON productos(codigo);
CREATE INDEX idx_productos_busqueda ON productos(nombre, categoria_id, activo);

-- Alterar tabla
ALTER TABLE productos ADD COLUMN sku VARCHAR(50);
ALTER TABLE productos DROP COLUMN descripcion;
ALTER TABLE productos ALTER COLUMN nombre TYPE VARCHAR(200);
ALTER TABLE productos ADD CONSTRAINT uk_sku UNIQUE (sku);
```

---

## JPA / JPQL

### Anotaciones de Entidad

```java
@Entity
@Table(name = "productos", indexes = {
    @Index(name = "idx_nombre", columnList = "nombre"),
    @Index(name = "idx_categoria_activo", columnList = "categoria_id, activo")
})
public class Producto {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 100)
    private String nombre;

    @Column(precision = 10, scale = 2)
    private BigDecimal precio;

    @Enumerated(EnumType.STRING)
    @Column(length = 20)
    private Categoria categoria;

    @ManyToOne(fetch = FetchType.LAZY)       // Muchos productos -> un proveedor
    @JoinColumn(name = "proveedor_id")
    private Proveedor proveedor;

    @OneToMany(mappedBy = "producto",        // Un producto -> muchas reviews
               cascade = CascadeType.ALL,
               orphanRemoval = true)
    private List<Review> reviews = new ArrayList<>();

    @ManyToMany                               // Muchos a muchos
    @JoinTable(name = "producto_etiqueta",
        joinColumns = @JoinColumn(name = "producto_id"),
        inverseJoinColumns = @JoinColumn(name = "etiqueta_id"))
    private Set<Etiqueta> etiquetas = new HashSet<>();

    @CreatedDate
    private LocalDateTime fechaCreacion;

    @Version
    private Long version;
}
```

### Relaciones JPA

| Anotacion | Relacion | Ejemplo |
|-----------|----------|---------|
| `@OneToOne` | 1:1 | Usuario -> Perfil |
| `@OneToMany` | 1:N | Pedido -> Lineas |
| `@ManyToOne` | N:1 | Producto -> Categoria |
| `@ManyToMany` | N:M | Producto <-> Etiqueta |

### Fetch Types

| Tipo | Default en | Comportamiento |
|------|-----------|---------------|
| `EAGER` | @ManyToOne, @OneToOne | Carga inmediata |
| `LAZY` | @OneToMany, @ManyToMany | Carga al acceder |

### JPQL vs Native Queries

```java
// JPQL (orientado a objetos)
@Query("SELECT p FROM Producto p WHERE p.precio > :precio AND p.activo = true")
List<Producto> findCaros(@Param("precio") BigDecimal precio);

// JPQL con JOIN FETCH (evitar N+1)
@Query("SELECT p FROM Producto p JOIN FETCH p.proveedor WHERE p.activo = true")
List<Producto> findActivosConProveedor();

// JPQL con paginacion
@Query("SELECT p FROM Producto p WHERE p.categoria = :cat")
Page<Producto> findByCategoria(@Param("cat") Categoria cat, Pageable pageable);

// Native query
@Query(value = """
    SELECT p.*, COUNT(r.id) as total_reviews
    FROM productos p
    LEFT JOIN reviews r ON r.producto_id = p.id
    GROUP BY p.id
    HAVING COUNT(r.id) > :min
    ORDER BY total_reviews DESC
    """, nativeQuery = true)
List<Producto> findConMasReviews(@Param("min") int min);

// Proyeccion con DTO
@Query("""
    SELECT new com.example.dto.ProductoResumen(
        p.id, p.nombre, p.precio, COUNT(r))
    FROM Producto p LEFT JOIN p.reviews r
    GROUP BY p.id, p.nombre, p.precio
    """)
List<ProductoResumen> findResumen();

// Modificacion
@Modifying
@Transactional
@Query("UPDATE Producto p SET p.precio = p.precio * :factor WHERE p.categoria = :cat")
int actualizarPreciosPorCategoria(@Param("cat") Categoria cat, @Param("factor") BigDecimal factor);
```

### Paginacion

```java
// En el repositorio
Page<Producto> findByActivo(boolean activo, Pageable pageable);

// En el servicio
Pageable pageable = PageRequest.of(
    0,                              // Pagina (0-based)
    20,                             // Tamano
    Sort.by("precio").descending()  // Ordenamiento
);

Page<Producto> pagina = repository.findByActivo(true, pageable);
pagina.getContent();          // Lista de elementos
pagina.getTotalElements();    // Total de registros
pagina.getTotalPages();       // Total de paginas
pagina.getNumber();           // Pagina actual
pagina.hasNext();             // Tiene siguiente?

// Ordenamiento multiple
Sort sort = Sort.by(
    Sort.Order.desc("precio"),
    Sort.Order.asc("nombre")
);
```

### Specification (Busqueda Dinamica)

```java
// Repositorio con Specifications
public interface ProductoRepository extends
        JpaRepository<Producto, Long>, JpaSpecificationExecutor<Producto> {}

// Specification builder
public class ProductoSpecifications {

    public static Specification<Producto> conNombre(String nombre) {
        return (root, query, cb) ->
            nombre == null ? null :
            cb.like(cb.lower(root.get("nombre")), "%" + nombre.toLowerCase() + "%");
    }

    public static Specification<Producto> conPrecioEntre(BigDecimal min, BigDecimal max) {
        return (root, query, cb) -> {
            if (min == null && max == null) return null;
            if (min == null) return cb.lessThanOrEqualTo(root.get("precio"), max);
            if (max == null) return cb.greaterThanOrEqualTo(root.get("precio"), min);
            return cb.between(root.get("precio"), min, max);
        };
    }

    public static Specification<Producto> activo() {
        return (root, query, cb) -> cb.isTrue(root.get("activo"));
    }
}

// Uso: busqueda dinamica combinando filtros
Specification<Producto> spec = Specification
    .where(ProductoSpecifications.conNombre("Java"))
    .and(ProductoSpecifications.conPrecioEntre(null, new BigDecimal("100")))
    .and(ProductoSpecifications.activo());

Page<Producto> resultados = repository.findAll(spec, pageable);
```

## Optimizacion de Queries

| Problema | Solucion |
|----------|---------|
| N+1 queries | `JOIN FETCH`, `@EntityGraph`, `@BatchSize` |
| Cargar toda la entidad | Proyecciones con DTO |
| Sin paginacion | `Pageable` en repositorio |
| Queries lentas | Agregar indices |
| Updates masivos | `@Modifying` + JPQL |
| Reads frecuentes | `@Transactional(readOnly = true)` |

---

> **Referencia**: [PostgreSQL Docs](https://www.postgresql.org/docs/) | [Spring Data JPA](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/)
