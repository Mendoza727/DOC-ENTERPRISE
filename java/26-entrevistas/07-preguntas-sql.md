# 07 - Preguntas de SQL y Bases de Datos

## 1. Explica los tipos de JOINs con ejemplos

```sql
-- INNER JOIN: solo registros con match en ambas tablas
SELECT u.name, o.total
FROM users u
INNER JOIN orders o ON u.id = o.user_id;

-- LEFT JOIN: todos de la izquierda + match de la derecha (NULL si no hay)
SELECT u.name, COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.name;
-- Incluye usuarios SIN ordenes (order_count = 0)

-- RIGHT JOIN: todos de la derecha + match de la izquierda
-- (poco usado, se reescribe como LEFT JOIN invirtiendo tablas)

-- FULL OUTER JOIN: todos de ambas tablas
SELECT u.name, o.total
FROM users u
FULL OUTER JOIN orders o ON u.id = o.user_id;

-- CROSS JOIN: producto cartesiano (todas las combinaciones)
SELECT p.name, s.name
FROM products p
CROSS JOIN stores s; -- Cada producto con cada tienda
```

## 2. ¿Como optimizas una query lenta?

**Proceso:**
1. `EXPLAIN ANALYZE` para ver el query plan
2. Identificar sequential scans en tablas grandes
3. Crear indices apropiados
4. Revisar la cardinalidad y selectividad

```sql
-- Ver plan de ejecucion
EXPLAIN ANALYZE
SELECT * FROM orders WHERE user_id = 123 AND status = 'PENDING';

-- Si hace Seq Scan, crear indice
CREATE INDEX idx_orders_user_status ON orders(user_id, status);

-- Indice parcial (solo datos relevantes)
CREATE INDEX idx_orders_pending ON orders(user_id)
WHERE status = 'PENDING';

-- Covering index (evita ir a la tabla)
CREATE INDEX idx_orders_covering ON orders(user_id, status)
INCLUDE (total, created_at);
```

**Reglas de indices:**
- Columnas en WHERE, JOIN, ORDER BY
- Columnas con alta selectividad primero
- No indexar columnas con pocos valores distintos (boolean)
- Indice compuesto: orden importa (leftmost prefix)

## 3. Explica ACID y niveles de aislamiento

**ACID:**
- **Atomicity:** Todo o nada (commit o rollback completo)
- **Consistency:** BD va de un estado valido a otro
- **Isolation:** Transacciones concurrentes no se interfieren
- **Durability:** Datos commiteados sobreviven fallos

**Niveles de Aislamiento:**

| Nivel | Dirty Read | Non-Repeatable Read | Phantom Read | Performance |
|-------|-----------|--------------------:|-------------:|-------------|
| READ UNCOMMITTED | Si | Si | Si | Mejor |
| READ COMMITTED | No | Si | Si | Bueno |
| REPEATABLE READ | No | No | Si | Medio |
| SERIALIZABLE | No | No | No | Peor |

```java
// En Spring Boot
@Transactional(isolation = Isolation.READ_COMMITTED) // Default en PostgreSQL
public void transferMoney(Long fromId, Long toId, BigDecimal amount) {
    // ...
}

// Para evitar lost updates
@Transactional(isolation = Isolation.REPEATABLE_READ)
public void updateInventory(Long productId, int quantity) {
    // ...
}
```

**PostgreSQL default:** READ COMMITTED
**MySQL InnoDB default:** REPEATABLE READ

## 4. ¿Que es el problema N+1 y como lo solucionas?

```java
// PROBLEMA N+1:
// 1 query para obtener ordenes
// N queries para obtener el usuario de cada orden
List<Order> orders = orderRepository.findAll(); // SELECT * FROM orders
for (Order order : orders) {
    order.getUser().getName(); // SELECT * FROM users WHERE id = ? (N veces!)
}

// SOLUCION 1: JOIN FETCH (JPQL)
@Query("SELECT o FROM Order o JOIN FETCH o.user WHERE o.status = :status")
List<Order> findByStatusWithUser(@Param("status") OrderStatus status);

// SOLUCION 2: @EntityGraph
@EntityGraph(attributePaths = {"user", "items"})
List<Order> findByStatus(OrderStatus status);

// SOLUCION 3: @BatchSize (carga en lotes)
@Entity
public class Order {
    @ManyToOne(fetch = FetchType.LAZY)
    @BatchSize(size = 25) // Carga usuarios en lotes de 25
    private User user;
}

// SOLUCION 4: Projection (solo los campos necesarios)
public interface OrderSummary {
    Long getId();
    BigDecimal getTotal();
    String getUserName(); // Spring Data genera el JOIN automaticamente
}
List<OrderSummary> findByStatus(OrderStatus status);
```

## 5. ¿Lazy vs Eager loading en JPA?

| Aspecto | LAZY | EAGER |
|---------|------|-------|
| Carga | Bajo demanda (cuando se accede) | Inmediata con la entidad padre |
| Default @ManyToOne | No (EAGER) | Si |
| Default @OneToMany | Si (LAZY) | No |
| N+1 problem | Si, si no se maneja | No, pero carga datos innecesarios |
| **Recomendacion** | SIEMPRE usar LAZY | Solo cuando SIEMPRE necesitas la relacion |

```java
@Entity
public class Order {
    @ManyToOne(fetch = FetchType.LAZY) // Cambiar default de @ManyToOne
    private User user;

    @OneToMany(mappedBy = "order", fetch = FetchType.LAZY) // Ya es default
    private List<OrderItem> items;
}
```

## 6. ¿Como manejas paginacion eficiente?

```java
// Spring Data - Offset pagination (problematico con datasets grandes)
Page<Order> findByStatus(OrderStatus status, Pageable pageable);
// SELECT * FROM orders WHERE status = ? LIMIT 20 OFFSET 10000
// OFFSET 10000 = la BD lee y descarta 10000 filas (lento!)

// Keyset/Cursor pagination (eficiente)
@Query("""
    SELECT o FROM Order o
    WHERE o.status = :status
    AND o.id > :lastId
    ORDER BY o.id ASC
    """)
List<Order> findByStatusAfter(
    @Param("status") OrderStatus status,
    @Param("lastId") Long lastId,
    Pageable pageable
);
// Usa el indice directamente, O(1) sin importar la pagina
```

## 7. ¿Que son los indices y cuando NO usarlos?

**Crear indice cuando:**
- Columnas frecuentes en WHERE, JOIN ON, ORDER BY
- Tablas con muchos registros (> 10K)
- Queries de lectura frecuentes

**NO crear indice cuando:**
- Tablas pequenas (< 1000 rows)
- Columnas con baja cardinalidad (boolean, status con 3 valores)
- Tablas con muchos INSERTs/UPDATEs (indices ralentizan escrituras)
- Columnas que casi nunca se consultan

**Tipos de indices en PostgreSQL:**

| Tipo | Uso |
|------|-----|
| B-tree (default) | Comparaciones =, <, >, BETWEEN, ORDER BY |
| Hash | Solo igualdad = |
| GIN | Arrays, JSONB, full-text search |
| GiST | Geometria, rangos |
| BRIN | Datos naturalmente ordenados (timestamps) |

## 8. ¿Particionamiento vs Sharding?

| Aspecto | Particionamiento | Sharding |
|---------|-----------------|----------|
| Donde | Una sola BD | Multiples BDs/servidores |
| Transparencia | Transparente para la app | La app debe saber donde ir |
| Complejidad | Baja (BD lo maneja) | Alta (routing, joins cross-shard) |
| Escalabilidad | Vertical | Horizontal |

```sql
-- Particionamiento por rango en PostgreSQL
CREATE TABLE orders (
    id BIGSERIAL,
    created_at TIMESTAMP NOT NULL,
    total DECIMAL(10,2)
) PARTITION BY RANGE (created_at);

CREATE TABLE orders_2024 PARTITION OF orders
    FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');

CREATE TABLE orders_2025 PARTITION OF orders
    FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');
```

## 9. ¿Como detectas y corriges deadlocks?

```sql
-- PostgreSQL: ver queries activas y bloqueos
SELECT pid, state, query, wait_event_type
FROM pg_stat_activity
WHERE state != 'idle';

-- Ver bloqueos
SELECT blocked.pid AS blocked_pid,
       blocking.pid AS blocking_pid,
       blocked.query AS blocked_query
FROM pg_locks blocked
JOIN pg_locks blocking ON blocked.locktype = blocking.locktype
WHERE NOT blocked.granted AND blocking.granted;
```

**Prevencion:**
- Siempre acceder tablas en el mismo orden
- Usar timeouts: `SET lock_timeout = '5s'`
- Transacciones cortas
- En JPA: Optimistic Locking con `@Version`

```java
@Entity
public class Account {
    @Version // Optimistic locking - evita deadlocks
    private Long version;

    private BigDecimal balance;
}
// Si dos transacciones modifican el mismo registro,
// la segunda recibe OptimisticLockException y puede reintentar
```

## 10. ¿Diferencia entre TRUNCATE, DELETE y DROP?

| Comando | Que hace | Rollback | Triggers | Speed |
|---------|----------|----------|----------|-------|
| DELETE | Elimina filas (con WHERE) | Si | Si | Lento |
| TRUNCATE | Elimina TODAS las filas | Si (PostgreSQL) | No | Rapido |
| DROP | Elimina la tabla completa | No | No | Instantaneo |

## 11. Window Functions

```sql
-- ROW_NUMBER: ranking de ordenes por usuario
SELECT user_id, total,
    ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY total DESC) as rank
FROM orders;

-- Running total
SELECT order_date, total,
    SUM(total) OVER (ORDER BY order_date) as running_total
FROM orders;

-- Comparar con registro anterior
SELECT order_date, total,
    LAG(total) OVER (ORDER BY order_date) as previous_total,
    total - LAG(total) OVER (ORDER BY order_date) as difference
FROM orders;
```

## 12. ¿Como manejas migraciones de BD en produccion?

**Herramientas:** Flyway o Liquibase

```sql
-- V1__create_users.sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    name VARCHAR(100) NOT NULL
);

-- V2__add_phone_to_users.sql (backward compatible)
ALTER TABLE users ADD COLUMN phone VARCHAR(20);
-- NO hacer: ALTER TABLE users DROP COLUMN old_field; (rompe version anterior)

-- V3__create_index.sql (CONCURRENTLY para no bloquear)
CREATE INDEX CONCURRENTLY idx_users_email ON users(email);
```

**Reglas para zero-downtime migrations:**
1. Nunca renombrar columnas directamente (agregar nueva, migrar, eliminar vieja)
2. Nunca eliminar columnas que el codigo actual usa
3. Usar CREATE INDEX CONCURRENTLY
4. Expand-Contract: agregar primero, migrar datos, luego eliminar lo viejo

## 13. ¿Connection Pooling con HikariCP?

```yaml
# application.yml - Configuracion de HikariCP
spring:
  datasource:
    hikari:
      maximum-pool-size: 10     # Regla: (core_count * 2) + effective_spindle_count
      minimum-idle: 5
      connection-timeout: 20000  # 20s max espera por conexion
      idle-timeout: 300000       # 5min antes de cerrar conexion idle
      max-lifetime: 1800000      # 30min vida maxima (antes del timeout del DB)
      leak-detection-threshold: 60000 # Alertar si conexion no se devuelve en 60s
```

**Formula para pool size:** Menos es mas. Con 10 conexiones y queries de 10ms, soportas 1000 req/s.

## 14. ¿Cuando usar NoSQL vs SQL?

| Usar SQL | Usar NoSQL |
|----------|-----------|
| Datos relacionales | Datos no estructurados |
| Transacciones ACID criticas | Alta velocidad de escritura |
| Queries complejas con JOINs | Key-value simple |
| Schema estable | Schema flexible/evolutivo |
| Reportes/Analytics | Cache (Redis) |
| Integridad referencial | Time-series, documentos |

## 15. Explain MVCC (Multi-Version Concurrency Control)

PostgreSQL usa MVCC para permitir multiples transacciones concurrentes sin bloqueos en lectura:

- Cada fila tiene `xmin` (transaccion que la creo) y `xmax` (transaccion que la elimino/actualizo)
- Lecturas nunca bloquean escrituras y viceversa
- Cada transaccion ve un "snapshot" consistente de los datos
- Las filas viejas se limpian con VACUUM

**Implicacion practica:** En PostgreSQL, SELECT nunca se bloquea por un UPDATE en la misma fila.
