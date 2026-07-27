# 01 - JPA e Hibernate

## ¿Que es JPA?

**Java Persistence API (JPA)** es la especificacion estandar de Java para el mapeo
objeto-relacional (ORM). Define como mapear objetos Java a tablas de bases de datos relacionales.

**Hibernate** es la implementacion mas popular de JPA y viene incluida por defecto en Spring Boot.

---

## Arquitectura JPA/Hibernate

```mermaid
graph TD
    A[Codigo Java] --> B[JPA API]
    B --> C[Hibernate - Implementacion]
    C --> D[JDBC]
    D --> E[(Base de Datos)]

    subgraph "Especificacion JPA"
        B
        F["@Entity, @Id, @Column"]
        G["EntityManager"]
        H["JPQL"]
    end

    subgraph "Implementacion Hibernate"
        C
        I["SessionFactory"]
        J["Dirty Checking"]
        K["Cache L1/L2"]
    end

    style B fill:#e1f5fe
    style C fill:#e8f5e9
```

---

## Entidad Basica

```java
// Producto.java
// Una entidad JPA representa una tabla en la base de datos

import jakarta.persistence.*;
import lombok.*;
import java.math.BigDecimal;
import java.time.LocalDateTime;

@Entity                              // Marca la clase como entidad JPA (tabla en BD)
@Table(name = "productos")           // Nombre de la tabla (opcional si coincide con la clase)
@Getter @Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Producto {

    @Id                              // Clave primaria
    @GeneratedValue(strategy = GenerationType.IDENTITY)  // Auto-increment en BD
    private Long id;

    @Column(name = "nombre", nullable = false, length = 200)
    private String nombre;

    @Column(name = "descripcion", columnDefinition = "TEXT")
    private String descripcion;

    @Column(name = "precio", nullable = false, precision = 10, scale = 2)
    private BigDecimal precio;

    @Column(name = "stock", nullable = false)
    private Integer stock;

    @Column(name = "sku", unique = true, length = 50)
    private String sku;

    @Column(name = "activo", nullable = false)
    private Boolean activo = true;

    @Column(name = "fecha_creacion", updatable = false)
    private LocalDateTime fechaCreacion;

    @Column(name = "fecha_actualizacion")
    private LocalDateTime fechaActualizacion;

    // Callbacks del ciclo de vida
    @PrePersist
    protected void onCreate() {
        this.fechaCreacion = LocalDateTime.now();
        this.fechaActualizacion = LocalDateTime.now();
    }

    @PreUpdate
    protected void onUpdate() {
        this.fechaActualizacion = LocalDateTime.now();
    }
}
```

---

## Anotaciones Principales de JPA

| Anotacion | Descripcion | Ejemplo |
|-----------|-------------|---------|
| `@Entity` | Marca la clase como entidad JPA | `@Entity` |
| `@Table` | Configura nombre de tabla, indices, constraints | `@Table(name = "productos")` |
| `@Id` | Clave primaria | `@Id` |
| `@GeneratedValue` | Estrategia de generacion del ID | `@GeneratedValue(strategy = IDENTITY)` |
| `@Column` | Configura la columna: nombre, nullable, longitud | `@Column(nullable = false)` |
| `@Enumerated` | Mapea un enum a la BD | `@Enumerated(EnumType.STRING)` |
| `@Temporal` | Tipo de dato temporal (legacy, usar java.time) | `@Temporal(TemporalType.DATE)` |
| `@Transient` | Campo no persistido en BD | `@Transient` |
| `@Lob` | Datos grandes (BLOB/CLOB) | `@Lob` |
| `@Embedded` | Objeto embebido en la misma tabla | `@Embedded` |
| `@Embeddable` | Clase que puede ser embebida | `@Embeddable` |

---

## Estrategias de Generacion de ID

```mermaid
graph TD
    A["@GeneratedValue"] --> B["IDENTITY"]
    A --> C["SEQUENCE"]
    A --> D["TABLE"]
    A --> E["UUID"]
    A --> F["AUTO"]

    B --> B1["Auto-increment de la BD<br/>MySQL, PostgreSQL"]
    C --> C1["Secuencia de la BD<br/>PostgreSQL, Oracle - MAS EFICIENTE"]
    D --> D1["Tabla auxiliar<br/>Portable pero lento"]
    E --> E1["UUID generado por Hibernate<br/>Java 21+"]
    F --> F1["Hibernate elige segun la BD"]

    style C fill:#e8f5e9
    style B fill:#e1f5fe
```

```java
// IDENTITY: auto-increment (simple, pero no permite batch inserts eficientes)
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;

// SEQUENCE: secuencia de BD (recomendado para PostgreSQL)
@Id
@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "producto_seq")
@SequenceGenerator(name = "producto_seq", sequenceName = "productos_id_seq", allocationSize = 50)
private Long id;

// UUID: identificador unico universal (Java 21+ con Hibernate 6.5+)
@Id
@GeneratedValue(strategy = GenerationType.UUID)
private UUID id;
```

| Estrategia | Batch Insert | Rendimiento | Portabilidad | Recomendacion |
|------------|-------------|-------------|--------------|---------------|
| IDENTITY | No eficiente | Bueno | Alta | MySQL, casos simples |
| SEQUENCE | Si (allocationSize) | Mejor | Media | PostgreSQL, Oracle |
| TABLE | Si | Peor | Alta | Evitar si es posible |
| UUID | Si | Bueno | Alta | APIs publicas, microservicios |

---

## Tipos de Datos Java a SQL

| Java | SQL (PostgreSQL) | Anotacion Adicional |
|------|------------------|---------------------|
| `String` | `VARCHAR(255)` | `@Column(length = 500)` |
| `Integer` / `int` | `INTEGER` | |
| `Long` / `long` | `BIGINT` | |
| `BigDecimal` | `NUMERIC(p,s)` | `@Column(precision=10, scale=2)` |
| `Boolean` / `boolean` | `BOOLEAN` | |
| `LocalDate` | `DATE` | |
| `LocalDateTime` | `TIMESTAMP` | |
| `LocalTime` | `TIME` | |
| `Instant` | `TIMESTAMP WITH TZ` | |
| `byte[]` | `BYTEA` | `@Lob` |
| `String` (largo) | `TEXT` | `@Column(columnDefinition="TEXT")` |
| `Enum` | `VARCHAR` | `@Enumerated(EnumType.STRING)` |
| `UUID` | `UUID` | |

---

## Enums en JPA

```java
// EstadoPedido.java
public enum EstadoPedido {
    PENDIENTE,
    CONFIRMADO,
    ENVIADO,
    ENTREGADO,
    CANCELADO
}

// En la entidad
@Entity
public class Pedido {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // STRING: guarda el nombre del enum ("CONFIRMADO")
    // Mas legible y resistente a cambios de orden
    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20)
    private EstadoPedido estado;

    // ORDINAL: guarda el indice numerico (0, 1, 2...)
    // NO RECOMENDADO: se rompe si se reordenan los valores
    // @Enumerated(EnumType.ORDINAL)
    // private EstadoPedido estado;
}
```

---

## Objetos Embebidos (@Embeddable)

```java
// Direccion.java
// Clase embebida: sus campos se almacenan en la tabla del padre

@Embeddable
@Getter @Setter
@NoArgsConstructor
@AllArgsConstructor
public class Direccion {

    @Column(name = "direccion_calle", length = 200)
    private String calle;

    @Column(name = "direccion_ciudad", length = 100)
    private String ciudad;

    @Column(name = "direccion_codigo_postal", length = 10)
    private String codigoPostal;

    @Column(name = "direccion_pais", length = 50)
    private String pais;
}

// Cliente.java
@Entity
@Table(name = "clientes")
public class Cliente {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nombre;

    @Embedded  // Los campos de Direccion se guardan en la tabla "clientes"
    private Direccion direccion;

    // Resultado en BD: columnas direccion_calle, direccion_ciudad, etc.
    // en la tabla "clientes" (sin tabla separada)
}
```

---

## Ciclo de Vida de una Entidad (Entity States)

```mermaid
stateDiagram-v2
    [*] --> New: new Producto()
    New --> Managed: persist() / save()
    Managed --> Managed: find() / merge()
    Managed --> Detached: clear() / close() / detach()
    Managed --> Removed: remove() / delete()
    Detached --> Managed: merge()
    Removed --> [*]: flush - DELETE

    note right of Managed
        Hibernate rastrea cambios
        (dirty checking)
    end note
```

| Estado | Descripcion | Tiene ID | En Persistence Context |
|--------|-------------|----------|----------------------|
| **New (Transient)** | Recien creado, no persistido | No (o si, pero no gestionado) | No |
| **Managed** | Gestionado por Hibernate, cambios rastreados | Si | Si |
| **Detached** | Fue gestionado, ya no lo es | Si | No |
| **Removed** | Marcado para eliminacion | Si | Si (hasta flush) |

```java
// Ejemplo del ciclo de vida
@Service
@RequiredArgsConstructor
public class ProductoService {

    private final ProductoRepository repository;

    @Transactional
    public void ejemploCicloVida() {
        // NEW: objeto Java sin relacion con la BD
        Producto p = new Producto();
        p.setNombre("Laptop");
        p.setPrecio(new BigDecimal("999.99"));

        // MANAGED: Hibernate lo rastrea, INSERT pendiente
        Producto guardado = repository.save(p);

        // DIRTY CHECKING: Hibernate detecta el cambio automaticamente
        // No necesita save() adicional dentro de @Transactional
        guardado.setPrecio(new BigDecimal("899.99"));
        // Al final de la transaccion: UPDATE automatico

        // REMOVED: DELETE pendiente
        repository.delete(guardado);
    }
}
```

---

## Callbacks del Ciclo de Vida

```java
@Entity
public class Auditoria {

    // Se ejecutan automaticamente en cada fase del ciclo de vida

    @PrePersist    // Antes de INSERT
    protected void antesDeCrear() {
        this.fechaCreacion = LocalDateTime.now();
        this.version = 1;
    }

    @PostPersist   // Despues de INSERT
    protected void despuesDeCrear() {
        log.info("Entidad creada con ID: {}", this.id);
    }

    @PreUpdate     // Antes de UPDATE
    protected void antesDeActualizar() {
        this.fechaActualizacion = LocalDateTime.now();
    }

    @PostUpdate    // Despues de UPDATE
    protected void despuesDeActualizar() {
        log.info("Entidad actualizada: {}", this.id);
    }

    @PreRemove     // Antes de DELETE
    protected void antesDeEliminar() {
        log.warn("Eliminando entidad: {}", this.id);
    }

    @PostLoad      // Despues de cargar desde BD
    protected void despuesDeCargar() {
        // Calcular campos derivados
        this.nombreCompleto = this.nombre + " " + this.apellido;
    }
}
```

---

## EntityManager (Uso Directo)

```java
// Normalmente se usa Spring Data JPA, pero EntityManager
// esta disponible para consultas avanzadas

@Repository
@RequiredArgsConstructor
public class ProductoCustomRepository {

    private final EntityManager entityManager;

    // Consulta JPQL (Java Persistence Query Language)
    public List<Producto> buscarPorNombre(String nombre) {
        return entityManager.createQuery(
                "SELECT p FROM Producto p WHERE p.nombre LIKE :nombre", Producto.class)
                .setParameter("nombre", "%" + nombre + "%")
                .getResultList();
    }

    // Consulta SQL nativa
    public List<Producto> buscarBaratosNativo(BigDecimal precioMax) {
        return entityManager.createNativeQuery(
                "SELECT * FROM productos WHERE precio <= :precio", Producto.class)
                .setParameter("precio", precioMax)
                .getResultList();
    }

    // Persistir manualmente
    @Transactional
    public Producto guardar(Producto producto) {
        if (producto.getId() == null) {
            entityManager.persist(producto);    // INSERT
            return producto;
        } else {
            return entityManager.merge(producto); // UPDATE
        }
    }

    // Flush: fuerza la escritura en BD sin esperar al commit
    @Transactional
    public void guardarYFlush(Producto producto) {
        entityManager.persist(producto);
        entityManager.flush();  // INSERT se ejecuta ahora, no al final de la TX
    }
}
```

---

## Configuracion de ddl-auto

| Valor | Descripcion | Entorno |
|-------|-------------|---------|
| `none` | No hace nada con el esquema | Produccion (con Flyway) |
| `validate` | Valida que las entidades coinciden con las tablas | Produccion |
| `update` | Actualiza el esquema (agrega columnas, no elimina) | Desarrollo |
| `create` | Crea las tablas al iniciar (borra datos) | Testing |
| `create-drop` | Crea al iniciar, elimina al cerrar | Testing |

```yaml
# application.yml por perfil
spring:
  jpa:
    hibernate:
      ddl-auto: validate    # PRODUCCION: nunca update/create

---
spring:
  config:
    activate:
      on-profile: dev
  jpa:
    hibernate:
      ddl-auto: update      # DESARROLLO: comodo pero no fiable

---
spring:
  config:
    activate:
      on-profile: test
  jpa:
    hibernate:
      ddl-auto: create-drop # TESTING: esquema limpio cada vez
```

---

## Entidad Base con Auditoria (Reutilizable)

```java
// BaseEntity.java
// Clase abstracta que otras entidades extienden para auditoria automatica

@MappedSuperclass   // No crea tabla propia, los campos se heredan
@Getter @Setter
@EntityListeners(AuditingEntityListener.class)  // Habilita auditoria de Spring
public abstract class BaseEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @CreatedDate
    @Column(name = "fecha_creacion", updatable = false)
    private LocalDateTime fechaCreacion;

    @LastModifiedDate
    @Column(name = "fecha_actualizacion")
    private LocalDateTime fechaActualizacion;

    @CreatedBy
    @Column(name = "creado_por", updatable = false, length = 100)
    private String creadoPor;

    @LastModifiedBy
    @Column(name = "modificado_por", length = 100)
    private String modificadoPor;

    @Version  // Optimistic Locking: evita actualizaciones concurrentes
    private Integer version;
}

// Uso: las entidades extienden BaseEntity
@Entity
@Table(name = "productos")
public class Producto extends BaseEntity {
    // id, fechaCreacion, version, etc. se heredan automaticamente
    private String nombre;
    private BigDecimal precio;
}
```

```java
// Configuracion para habilitar auditoria
@Configuration
@EnableJpaAuditing
public class JpaConfig {

    // Proveedor del usuario actual para @CreatedBy y @LastModifiedBy
    @Bean
    public AuditorAware<String> auditorProvider() {
        return () -> {
            Authentication auth = SecurityContextHolder.getContext().getAuthentication();
            if (auth == null || !auth.isAuthenticated()) {
                return Optional.of("sistema");
            }
            return Optional.of(auth.getName());
        };
    }
}
```

---

## Errores Comunes en Entrevistas

| Error | Explicacion |
|-------|-------------|
| Usar `@Enumerated(EnumType.ORDINAL)` | Se rompe al reordenar o agregar valores al enum |
| Olvidar `@Transactional` y esperar dirty checking | Sin transaccion, los cambios no se persisten automaticamente |
| Usar `GenerationType.AUTO` sin entender la BD | Puede elegir TABLE en lugar de SEQUENCE, afectando rendimiento |
| No definir `equals()` y `hashCode()` | Problemas con colecciones Set y detached entities |
| `ddl-auto: update` en produccion | Puede causar perdida de datos o cambios inesperados |
| Exponer entidades JPA directamente en el API | Acopla la BD al contrato del API; usar DTOs |

---

## Ejercicio Practico

1. Crea una entidad `Libro` con campos: id, titulo, autor, isbn (unico), precio, fechaPublicacion, activo
2. Usa `@Enumerated(EnumType.STRING)` para un campo `genero` (FICCION, NO_FICCION, TECNICO, etc.)
3. Crea un `@Embeddable` llamado `Editorial` con nombre y pais, y embedelo en `Libro`
4. Extiende `BaseEntity` para obtener auditoria automatica
5. Configura `ddl-auto: create-drop` en un perfil de test con H2

---

## FAQ

**¿Cuando usar `@MappedSuperclass` vs `@Inheritance`?**
`@MappedSuperclass` no crea tabla propia; los campos se copian a las tablas hijas. `@Inheritance`
crea una jerarquia real con estrategias de tabla (SINGLE_TABLE, JOINED, TABLE_PER_CLASS).

**¿Es obligatorio tener un constructor sin argumentos?**
Si. JPA requiere un constructor sin argumentos (puede ser `protected`). Lombok `@NoArgsConstructor`
lo genera automaticamente.

**¿Puedo usar `record` como entidad JPA?**
No. Los records de Java son inmutables y no tienen setters, lo cual es incompatible con
el proxy y dirty checking de Hibernate. Los records son ideales para DTOs, no para entidades.

---

> **Siguiente:** [02 - Relaciones entre Entidades](./02-relaciones.md)
