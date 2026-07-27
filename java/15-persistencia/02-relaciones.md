# 02 - Relaciones entre Entidades

## Tipos de Relaciones en JPA

```mermaid
graph LR
    A["@OneToOne"] --> A1["1 Usuario - 1 Perfil"]
    B["@OneToMany"] --> B1["1 Categoria - N Productos"]
    C["@ManyToOne"] --> C1["N Productos - 1 Categoria"]
    D["@ManyToMany"] --> D1["N Estudiantes - N Cursos"]

    style A fill:#e1f5fe
    style B fill:#e8f5e9
    style C fill:#fff3e0
    style D fill:#fce4ec
```

| Relacion | Lado Propietario | Tabla Intermedia | Ejemplo |
|----------|-----------------|------------------|---------|
| `@OneToOne` | Cualquiera (FK) | No | Usuario - Perfil |
| `@OneToMany / @ManyToOne` | @ManyToOne (FK) | No | Categoria - Producto |
| `@ManyToMany` | Cualquiera | Si (join table) | Estudiante - Curso |

---

## @ManyToOne y @OneToMany (La Mas Comun)

```java
// Categoria.java (lado "One")
@Entity
@Table(name = "categorias")
@Getter @Setter
@NoArgsConstructor
public class Categoria {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 100)
    private String nombre;

    // Lado inverso: mappedBy indica que Producto es el propietario
    // La FK esta en la tabla "productos", columna "categoria_id"
    @OneToMany(mappedBy = "categoria", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Producto> productos = new ArrayList<>();

    // Metodos helper para mantener ambos lados sincronizados
    public void agregarProducto(Producto producto) {
        productos.add(producto);
        producto.setCategoria(this);
    }

    public void eliminarProducto(Producto producto) {
        productos.remove(producto);
        producto.setCategoria(null);
    }
}

// Producto.java (lado "Many" - propietario de la relacion)
@Entity
@Table(name = "productos")
@Getter @Setter
@NoArgsConstructor
public class Producto {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String nombre;

    private BigDecimal precio;

    // Lado propietario: contiene la FK (categoria_id)
    // LAZY es el fetch recomendado para @ManyToOne
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "categoria_id", nullable = false)
    private Categoria categoria;
}
```

```mermaid
erDiagram
    CATEGORIAS ||--o{ PRODUCTOS : "tiene"
    CATEGORIAS {
        bigint id PK
        varchar nombre UK
    }
    PRODUCTOS {
        bigint id PK
        varchar nombre
        decimal precio
        bigint categoria_id FK
    }
```

---

## @OneToOne

```java
// Usuario.java
@Entity
@Table(name = "usuarios")
@Getter @Setter
@NoArgsConstructor
public class Usuario {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String email;

    // OneToOne con cascade: al guardar Usuario, se guarda Perfil automaticamente
    @OneToOne(mappedBy = "usuario", cascade = CascadeType.ALL,
             fetch = FetchType.LAZY, orphanRemoval = true)
    private Perfil perfil;

    // Metodo helper
    public void setPerfil(Perfil perfil) {
        this.perfil = perfil;
        if (perfil != null) {
            perfil.setUsuario(this);
        }
    }
}

// Perfil.java (lado propietario - tiene la FK)
@Entity
@Table(name = "perfiles")
@Getter @Setter
@NoArgsConstructor
public class Perfil {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nombre;
    private String apellido;
    private String telefono;
    private String avatarUrl;

    @OneToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "usuario_id", unique = true, nullable = false)
    private Usuario usuario;
}
```

---

## @ManyToMany

```java
// Estudiante.java
@Entity
@Table(name = "estudiantes")
@Getter @Setter
@NoArgsConstructor
public class Estudiante {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String nombre;

    // ManyToMany con tabla intermedia
    @ManyToMany(cascade = {CascadeType.PERSIST, CascadeType.MERGE})
    @JoinTable(
        name = "estudiantes_cursos",             // Nombre de la tabla intermedia
        joinColumns = @JoinColumn(name = "estudiante_id"),        // FK a esta entidad
        inverseJoinColumns = @JoinColumn(name = "curso_id")       // FK a la otra entidad
    )
    private Set<Curso> cursos = new HashSet<>();

    // Metodos helper
    public void inscribirEnCurso(Curso curso) {
        cursos.add(curso);
        curso.getEstudiantes().add(this);
    }

    public void desinscribirDeCurso(Curso curso) {
        cursos.remove(curso);
        curso.getEstudiantes().remove(this);
    }

    // equals y hashCode basados en el ID de negocio
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Estudiante that)) return false;
        return id != null && id.equals(that.getId());
    }

    @Override
    public int hashCode() {
        return getClass().hashCode();  // Constante: funciona con proxies de Hibernate
    }
}

// Curso.java (lado inverso)
@Entity
@Table(name = "cursos")
@Getter @Setter
@NoArgsConstructor
public class Curso {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String titulo;

    // Lado inverso del ManyToMany
    @ManyToMany(mappedBy = "cursos")
    private Set<Estudiante> estudiantes = new HashSet<>();
}
```

```mermaid
erDiagram
    ESTUDIANTES ||--o{ ESTUDIANTES_CURSOS : "inscrito"
    CURSOS ||--o{ ESTUDIANTES_CURSOS : "tiene"
    ESTUDIANTES {
        bigint id PK
        varchar nombre
    }
    CURSOS {
        bigint id PK
        varchar titulo
    }
    ESTUDIANTES_CURSOS {
        bigint estudiante_id FK
        bigint curso_id FK
    }
```

---

## ManyToMany con Atributos Extra

Cuando la tabla intermedia necesita columnas adicionales (fecha de inscripcion, calificacion),
no se puede usar `@ManyToMany` directo. Se modela con una **entidad intermedia**.

```java
// Inscripcion.java (entidad intermedia con atributos)
@Entity
@Table(name = "inscripciones")
@Getter @Setter
@NoArgsConstructor
public class Inscripcion {

    @EmbeddedId
    private InscripcionId id = new InscripcionId();

    @ManyToOne(fetch = FetchType.LAZY)
    @MapsId("estudianteId")     // Parte de la clave compuesta
    @JoinColumn(name = "estudiante_id")
    private Estudiante estudiante;

    @ManyToOne(fetch = FetchType.LAZY)
    @MapsId("cursoId")          // Parte de la clave compuesta
    @JoinColumn(name = "curso_id")
    private Curso curso;

    // Atributos extra de la relacion
    @Column(name = "fecha_inscripcion", nullable = false)
    private LocalDate fechaInscripcion;

    @Column(name = "calificacion")
    private Double calificacion;

    @Enumerated(EnumType.STRING)
    private EstadoInscripcion estado;
}

// Clave compuesta
@Embeddable
@Getter @Setter
@NoArgsConstructor
@AllArgsConstructor
@EqualsAndHashCode
public class InscripcionId implements Serializable {
    private Long estudianteId;
    private Long cursoId;
}

// Enum de estado
public enum EstadoInscripcion {
    ACTIVA, COMPLETADA, CANCELADA
}
```

---

## Cascade Types

```mermaid
graph TD
    A[CascadeType] --> B["PERSIST<br/>Guardar hijos al guardar padre"]
    A --> C["MERGE<br/>Actualizar hijos al actualizar padre"]
    A --> D["REMOVE<br/>Eliminar hijos al eliminar padre"]
    A --> E["REFRESH<br/>Refrescar hijos al refrescar padre"]
    A --> F["DETACH<br/>Desacoplar hijos al desacoplar padre"]
    A --> G["ALL<br/>Todos los anteriores"]

    style G fill:#fce4ec
    style B fill:#e8f5e9
    style C fill:#e8f5e9
```

| Cascade | Descripcion | Cuando Usarlo |
|---------|-------------|---------------|
| `PERSIST` | Al guardar el padre, guarda los hijos nuevos | Relaciones padre-hijo |
| `MERGE` | Al actualizar el padre, actualiza los hijos | Relaciones padre-hijo |
| `REMOVE` | Al eliminar el padre, elimina los hijos | Solo si los hijos no tienen sentido sin padre |
| `ALL` | Todos los cascades | Relaciones fuertemente acopladas (Pedido - LineasPedido) |
| **orphanRemoval** | Elimina hijos huerfanos (sin padre) | Siempre con OneToMany que son "owned" |

```java
// Ejemplo: Pedido con lineas (cascade ALL + orphanRemoval)
@Entity
public class Pedido {

    @OneToMany(mappedBy = "pedido",
               cascade = CascadeType.ALL,    // Todas las operaciones se propagan
               orphanRemoval = true)          // Eliminar lineas desvinculadas
    private List<LineaPedido> lineas = new ArrayList<>();

    public void agregarLinea(LineaPedido linea) {
        lineas.add(linea);
        linea.setPedido(this);
    }

    public void eliminarLinea(LineaPedido linea) {
        lineas.remove(linea);       // orphanRemoval = true: DELETE en BD
        linea.setPedido(null);
    }
}
```

---

## FetchType: LAZY vs EAGER

```java
// FetchType controla CUANDO se cargan las relaciones

@ManyToOne(fetch = FetchType.LAZY)    // Carga bajo demanda (al acceder)
private Categoria categoria;

@OneToMany(fetch = FetchType.EAGER)   // Carga inmediatamente con el padre
private List<Producto> productos;
```

| FetchType | Comportamiento | Default en | Recomendacion |
|-----------|---------------|------------|---------------|
| `LAZY` | Carga al acceder al campo | `@OneToMany`, `@ManyToMany` | Siempre para colecciones |
| `EAGER` | Carga con la consulta principal | `@ManyToOne`, `@OneToOne` | Evitar; usar LAZY + JOIN FETCH |

```mermaid
graph TD
    A{FetchType} -->|LAZY| B["SELECT * FROM productos WHERE id = 1"]
    B -->|Al acceder a categoria| C["SELECT * FROM categorias WHERE id = 5"]

    A -->|EAGER| D["SELECT p.*, c.* FROM productos p<br/>JOIN categorias c<br/>ON p.categoria_id = c.id<br/>WHERE p.id = 1"]

    style B fill:#e8f5e9
    style D fill:#fce4ec
```

**Regla de oro:** Siempre usar `LAZY` y cargar explicitamente con `JOIN FETCH` o `@EntityGraph`
cuando se necesite la relacion.

---

## Relaciones Bidireccionales: mappedBy

```mermaid
graph LR
    subgraph "Lado Propietario (tiene FK)"
        A["Producto<br/>@ManyToOne<br/>@JoinColumn"]
    end
    subgraph "Lado Inverso"
        B["Categoria<br/>@OneToMany(mappedBy)"]
    end
    A -->|"FK: categoria_id"| B

    style A fill:#e8f5e9
    style B fill:#e1f5fe
```

| Aspecto | Lado Propietario | Lado Inverso |
|---------|-----------------|--------------|
| Anotacion | `@ManyToOne` / `@JoinColumn` | `@OneToMany(mappedBy = "...")` |
| FK en tabla | Si | No |
| Controla la relacion | Si | No |
| Necesario para persistir | Si | Opcional (conveniencia) |

**Importante:** Solo el lado propietario se persiste. Si solo modificas el lado inverso
(`categoria.getProductos().add(producto)`) sin setear `producto.setCategoria(categoria)`,
la FK no se actualiza.

---

## Indices y Constraints

```java
@Entity
@Table(
    name = "productos",
    indexes = {
        @Index(name = "idx_producto_nombre", columnList = "nombre"),
        @Index(name = "idx_producto_sku", columnList = "sku", unique = true),
        @Index(name = "idx_producto_categoria_precio",
               columnList = "categoria_id, precio")   // Indice compuesto
    },
    uniqueConstraints = {
        @UniqueConstraint(
            name = "uk_producto_sku",
            columnNames = {"sku"}
        )
    }
)
public class Producto {
    // ...
}
```

---

## Soft Delete con Relaciones

```java
// Implementar borrado logico que afecta a las relaciones

@Entity
@Table(name = "categorias")
@Where(clause = "activo = true")    // Hibernate filtra automaticamente
@SQLDelete(sql = "UPDATE categorias SET activo = false WHERE id = ?")
@Getter @Setter
public class Categoria {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nombre;

    @Column(nullable = false)
    private Boolean activo = true;

    // Solo carga productos activos
    @OneToMany(mappedBy = "categoria")
    @Where(clause = "activo = true")
    private List<Producto> productos = new ArrayList<>();
}
```

---

## Errores Comunes en Entrevistas

| Error | Problema | Solucion |
|-------|----------|----------|
| Usar EAGER en colecciones | Carga todos los hijos siempre, problema N+1 | Usar LAZY + JOIN FETCH |
| Olvidar `mappedBy` | JPA crea tabla intermedia innecesaria | Siempre definir lado propietario |
| No sincronizar ambos lados | La FK no se actualiza si solo modificas lado inverso | Metodos helper bidireccionales |
| `CascadeType.ALL` en @ManyToMany | Puede eliminar entidades compartidas | Usar PERSIST + MERGE solamente |
| No implementar equals/hashCode | Problemas con Set y detached entities | Basarse en ID de negocio |
| Cascade REMOVE en ManyToMany | Elimina cursos cuando se elimina un estudiante | Nunca usar REMOVE en ManyToMany |

---

## Checklist de Relaciones

- [ ] `@ManyToOne` siempre con `fetch = FetchType.LAZY`
- [ ] `@OneToMany` con `mappedBy` apuntando al campo del lado propietario
- [ ] Metodos helper bidireccionales para mantener consistencia
- [ ] `orphanRemoval = true` en relaciones padre-hijo exclusivas
- [ ] `equals()` y `hashCode()` implementados para entidades en Set
- [ ] Cascade configurado segun la semantica de la relacion
- [ ] Indices en columnas FK y campos de busqueda frecuente

---

## Ejercicio Practico

1. Modela un sistema de blog con: `Autor` (1) hacia `Articulo` (N) hacia `Comentario` (N)
2. Agrega una relacion ManyToMany entre `Articulo` y `Etiqueta`
3. Crea una entidad intermedia `ArticuloEtiqueta` con campo `fechaAsignacion`
4. Implementa soft delete en `Articulo` con `@SQLDelete` y `@Where`
5. Asegurate de que al eliminar un `Articulo`, sus `Comentarios` se eliminen (cascade)
   pero las `Etiquetas` no

---

## FAQ

**¿Cuando usar List vs Set en relaciones?**
Usa `Set` para `@ManyToMany` (evita duplicados y es mas eficiente). Usa `List` para `@OneToMany`
cuando el orden importa.

**¿Puedo tener relaciones unidireccionales?**
Si. Una relacion puede ser solo `@ManyToOne` sin `@OneToMany` en el otro lado. Es mas simple
pero no permite navegar desde el padre a los hijos.

**¿Que pasa si no pongo fetch = LAZY en @ManyToOne?**
Por defecto `@ManyToOne` es EAGER, lo que significa que siempre carga la categoria al cargar
un producto. Esto puede causar consultas innecesarias.

---

> **Siguiente:** [03 - Spring Data JPA](./03-spring-data-jpa.md)
