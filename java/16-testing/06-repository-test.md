# 06 - Testing de Repositorios con @DataJpaTest

## Tabla de Contenidos

- [Introducción](#introducción)
- [@DataJpaTest](#datajpatest)
- [TestEntityManager](#testentitymanager)
- [Tests de Métodos Derivados](#tests-de-métodos-derivados)
- [Tests de Queries Personalizadas](#tests-de-queries-personalizadas)
- [Tests con @Query JPQL y SQL Nativo](#tests-con-query-jpql-y-sql-nativo)
- [Tests de Paginación y Ordenamiento](#tests-de-paginación-y-ordenamiento)
- [Tests de Auditoría](#tests-de-auditoría)
- [Configuración de Base de Datos para Tests](#configuración-de-base-de-datos-para-tests)
- [Ejercicios](#ejercicios)
- [FAQ y Errores en Entrevistas](#faq-y-errores-en-entrevistas)

---

## Introducción

El testing de repositorios verifica que las operaciones de acceso a datos funcionan correctamente: queries personalizadas, métodos derivados del nombre, paginación, etc. Spring Boot proporciona `@DataJpaTest` para configurar un entorno de testing optimizado para la capa de persistencia.

```mermaid
graph TB
    subgraph "@DataJpaTest carga"
        REPO["Repository<br/>(real)"]
        EM["EntityManager<br/>(real)"]
        TEM["TestEntityManager<br/>(helper para tests)"]
        H2["H2 en memoria<br/>(BD embebida)"]
    end

    subgraph "NO se cargan"
        CTRL["Controllers"]
        SVC["Services"]
        SEC["Security"]
        WEB["Web layer"]
    end

    REPO --> EM
    EM --> H2
    TEM --> EM

    style REPO fill:#27ae60,color:#fff
    style H2 fill:#3498db,color:#fff
    style TEM fill:#f39c12,color:#fff
    style CTRL fill:#e74c3c,color:#fff
    style SVC fill:#e74c3c,color:#fff
```

---

## @DataJpaTest

`@DataJpaTest` configura automáticamente:
- Una base de datos embebida (H2, HSQLDB o Derby)
- Auto-configuración de JPA
- EntityManager y TestEntityManager
- Transacciones con rollback automático después de cada test

```java
// @DataJpaTest solo carga la capa de persistencia
// Es transaccional por defecto: hace rollback después de cada test
@DataJpaTest
class UsuarioRepositoryTest {

    // TestEntityManager: helper proporcionado por Spring Boot para tests
    // Permite persistir entidades directamente sin usar el repository
    @Autowired
    private TestEntityManager entityManager;

    // El repositorio bajo test (implementación real, no mock)
    @Autowired
    private UsuarioRepository usuarioRepository;

    // Datos de prueba preparados antes de cada test
    private Usuario usuarioBase;

    @BeforeEach
    void setUp() {
        // Usar TestEntityManager para insertar datos de prueba
        // directamente en la BD, independiente del repository bajo test
        usuarioBase = new Usuario();
        usuarioBase.setNombre("Juan García");
        usuarioBase.setEmail("juan@email.com");
        usuarioBase.setPassword("encodedPassword123");
        usuarioBase.setActivo(true);
        usuarioBase.setFechaCreacion(LocalDateTime.now());

        // persistFlushFind: persiste, flush, y busca por ID
        // Garantiza que la entidad está en la BD antes del test
        usuarioBase = entityManager.persistFlushFind(usuarioBase);
    }
}
```

### Diferencia con @SpringBootTest

| Característica | @DataJpaTest | @SpringBootTest |
|---------------|-------------|-----------------|
| **Contexto** | Solo capa JPA | Contexto completo |
| **Velocidad** | Rápido (~2-4s) | Lento (~5-15s) |
| **BD** | Embebida por defecto | La configurada |
| **Transacciones** | Rollback automático | Depende de config |
| **Componentes** | Repositories, Entities | Todo |
| **Uso** | Tests de repository | Tests de integración |

---

## TestEntityManager

`TestEntityManager` es un wrapper sobre `EntityManager` diseñado para tests. Proporciona métodos convenientes para preparar datos de prueba.

```java
@DataJpaTest
class TestEntityManagerEjemplosTest {

    @Autowired
    private TestEntityManager entityManager;

    @Test
    @DisplayName("Demostración de métodos de TestEntityManager")
    void metodosDeTestEntityManager() {
        // === persist: Guardar una entidad nueva ===
        Usuario usuario = new Usuario();
        usuario.setNombre("Ana");
        usuario.setEmail("ana@email.com");
        usuario.setActivo(true);

        // persist retorna la entidad gestionada (con ID asignado)
        Usuario persistido = entityManager.persist(usuario);
        assertNotNull(persistido.getId());

        // === flush: Forzar sincronización con la BD ===
        // Sin flush, las operaciones pueden estar solo en la caché de primer nivel
        entityManager.flush();

        // === find: Buscar por ID (directo en la BD) ===
        Usuario encontrado = entityManager.find(Usuario.class, persistido.getId());
        assertEquals("Ana", encontrado.getNombre());

        // === persistFlushFind: Combinación de persist + flush + find ===
        // Útil en @BeforeEach para preparar datos
        Usuario otro = new Usuario();
        otro.setNombre("Pedro");
        otro.setEmail("pedro@email.com");
        otro.setActivo(true);
        Usuario resultado = entityManager.persistFlushFind(otro);
        assertNotNull(resultado.getId());

        // === persistAndFlush: persist + flush sin find ===
        Usuario tercero = new Usuario();
        tercero.setNombre("María");
        tercero.setEmail("maria@email.com");
        tercero.setActivo(true);
        entityManager.persistAndFlush(tercero);

        // === detach: Desconectar entidad del contexto de persistencia ===
        entityManager.detach(resultado);

        // === merge: Reconectar entidad al contexto ===
        resultado.setNombre("Pedro Actualizado");
        entityManager.merge(resultado);

        // === remove: Eliminar entidad ===
        entityManager.remove(encontrado);
        entityManager.flush();
        assertNull(entityManager.find(Usuario.class, encontrado.getId()));

        // === clear: Limpiar caché de primer nivel ===
        // Útil para forzar que las queries vayan a la BD
        entityManager.clear();

        // === getEntityManager: Acceso al EntityManager estándar de JPA ===
        EntityManager em = entityManager.getEntityManager();
        List<Usuario> usuarios = em.createQuery(
            "SELECT u FROM Usuario u WHERE u.activo = true", Usuario.class
        ).getResultList();
    }
}
```

---

## Tests de Métodos Derivados

Los métodos derivados del nombre (query methods) se generan automáticamente por Spring Data.

```java
// El repositorio con métodos derivados
public interface UsuarioRepository extends JpaRepository<Usuario, Long> {

    Optional<Usuario> findByEmail(String email);

    List<Usuario> findByActivoTrue();

    List<Usuario> findByNombreContainingIgnoreCase(String nombre);

    boolean existsByEmail(String email);

    long countByActivoTrue();

    List<Usuario> findByFechaCreacionBetween(LocalDateTime desde, LocalDateTime hasta);

    List<Usuario> findByNombreAndActivo(String nombre, boolean activo);

    Optional<Usuario> findFirstByActivoTrueOrderByFechaCreacionDesc();
}
```

```java
@DataJpaTest
class UsuarioRepositoryDerivedMethodsTest {

    @Autowired
    private TestEntityManager entityManager;

    @Autowired
    private UsuarioRepository usuarioRepository;

    @BeforeEach
    void setUp() {
        // Insertar datos de prueba con TestEntityManager
        entityManager.persistAndFlush(crearUsuario("Ana López", "ana@email.com", true));
        entityManager.persistAndFlush(crearUsuario("Pedro García", "pedro@email.com", true));
        entityManager.persistAndFlush(crearUsuario("María Ruiz", "maria@email.com", false));
        entityManager.persistAndFlush(crearUsuario("Ana María", "anam@email.com", true));

        // Limpiar caché para forzar lecturas de BD
        entityManager.clear();
    }

    @Test
    @DisplayName("findByEmail debe retornar el usuario con ese email")
    void findByEmailDebeRetornarUsuario() {
        // Act
        Optional<Usuario> resultado = usuarioRepository.findByEmail("ana@email.com");

        // Assert
        assertTrue(resultado.isPresent());
        assertEquals("Ana López", resultado.get().getNombre());
    }

    @Test
    @DisplayName("findByEmail debe retornar vacío para email inexistente")
    void findByEmailDebeRetornarVacioParaEmailInexistente() {
        Optional<Usuario> resultado = usuarioRepository.findByEmail("noexiste@email.com");
        assertTrue(resultado.isEmpty());
    }

    @Test
    @DisplayName("findByActivoTrue debe retornar solo usuarios activos")
    void findByActivoTrueDebeRetornarSoloActivos() {
        List<Usuario> activos = usuarioRepository.findByActivoTrue();

        assertEquals(3, activos.size());
        assertTrue(activos.stream().allMatch(Usuario::isActivo));
    }

    @Test
    @DisplayName("findByNombreContainingIgnoreCase debe buscar parcialmente sin importar mayúsculas")
    void findByNombreContainingDebeSerCaseInsensitive() {
        List<Usuario> resultado = usuarioRepository.findByNombreContainingIgnoreCase("ana");

        assertEquals(2, resultado.size()); // "Ana López" y "Ana María"
        assertTrue(resultado.stream()
            .allMatch(u -> u.getNombre().toLowerCase().contains("ana")));
    }

    @Test
    @DisplayName("existsByEmail debe retornar true para email existente")
    void existsByEmailDebeRetornarTrue() {
        assertTrue(usuarioRepository.existsByEmail("pedro@email.com"));
        assertFalse(usuarioRepository.existsByEmail("noexiste@email.com"));
    }

    @Test
    @DisplayName("countByActivoTrue debe contar correctamente los usuarios activos")
    void countByActivoTrueDebeContarCorrectamente() {
        long cantidad = usuarioRepository.countByActivoTrue();
        assertEquals(3, cantidad);
    }

    @Test
    @DisplayName("findByFechaCreacionBetween debe filtrar por rango de fechas")
    void findByFechaCreacionBetweenDebeFilterarPorRango() {
        LocalDateTime desde = LocalDateTime.now().minusDays(1);
        LocalDateTime hasta = LocalDateTime.now().plusDays(1);

        List<Usuario> resultado = usuarioRepository.findByFechaCreacionBetween(desde, hasta);

        // Todos los usuarios fueron creados "ahora", así que todos deberían estar
        assertEquals(4, resultado.size());
    }

    // Método helper para crear usuarios de prueba
    private Usuario crearUsuario(String nombre, String email, boolean activo) {
        Usuario usuario = new Usuario();
        usuario.setNombre(nombre);
        usuario.setEmail(email);
        usuario.setPassword("encoded");
        usuario.setActivo(activo);
        usuario.setFechaCreacion(LocalDateTime.now());
        return usuario;
    }
}
```

---

## Tests de Queries Personalizadas

```java
// Repositorio con @Query personalizadas
public interface ProductoRepository extends JpaRepository<Producto, Long> {

    // JPQL personalizado
    @Query("SELECT p FROM Producto p WHERE p.precio BETWEEN :min AND :max AND p.activo = true")
    List<Producto> buscarPorRangoDePrecio(
        @Param("min") BigDecimal min,
        @Param("max") BigDecimal max
    );

    // Query nativa SQL
    @Query(value = """
        SELECT p.* FROM productos p
        WHERE p.categoria_id = :categoriaId
        AND p.stock > 0
        ORDER BY p.precio ASC
        """, nativeQuery = true)
    List<Producto> buscarPorCategoriaConStock(@Param("categoriaId") Long categoriaId);

    // JPQL con proyección
    @Query("SELECT new com.ejemplo.dto.ProductoResumenDTO(p.id, p.nombre, p.precio) " +
           "FROM Producto p WHERE p.categoria.id = :categoriaId")
    List<ProductoResumenDTO> obtenerResumenPorCategoria(@Param("categoriaId") Long categoriaId);

    // Update query
    @Modifying
    @Query("UPDATE Producto p SET p.precio = p.precio * :factor WHERE p.categoria.id = :categoriaId")
    int actualizarPreciosPorCategoria(
        @Param("categoriaId") Long categoriaId,
        @Param("factor") BigDecimal factor
    );
}
```

```java
@DataJpaTest
class ProductoRepositoryQueryTest {

    @Autowired
    private TestEntityManager entityManager;

    @Autowired
    private ProductoRepository productoRepository;

    private Categoria electronica;

    @BeforeEach
    void setUp() {
        // Crear categoría
        electronica = new Categoria();
        electronica.setNombre("Electrónica");
        electronica = entityManager.persistFlushFind(electronica);

        // Crear productos
        entityManager.persistAndFlush(crearProducto("Laptop", new BigDecimal("999.99"), 10, electronica));
        entityManager.persistAndFlush(crearProducto("Mouse", new BigDecimal("29.99"), 50, electronica));
        entityManager.persistAndFlush(crearProducto("Teclado", new BigDecimal("79.99"), 0, electronica));
        entityManager.persistAndFlush(crearProducto("Monitor", new BigDecimal("499.99"), 5, electronica));

        entityManager.clear();
    }

    @Test
    @DisplayName("buscarPorRangoDePrecio debe retornar productos en el rango")
    void buscarPorRangoDePrecio() {
        List<Producto> resultado = productoRepository.buscarPorRangoDePrecio(
            new BigDecimal("50.00"), new BigDecimal("500.00")
        );

        assertEquals(2, resultado.size()); // Teclado (79.99) y Monitor (499.99)
        assertTrue(resultado.stream()
            .allMatch(p -> p.getPrecio().compareTo(new BigDecimal("50")) >= 0
                       && p.getPrecio().compareTo(new BigDecimal("500")) <= 0));
    }

    @Test
    @DisplayName("buscarPorCategoriaConStock debe excluir productos sin stock")
    void buscarPorCategoriaConStock() {
        List<Producto> resultado = productoRepository.buscarPorCategoriaConStock(
            electronica.getId()
        );

        // El teclado tiene stock=0, no debería aparecer
        assertEquals(3, resultado.size());
        assertTrue(resultado.stream().noneMatch(p -> p.getNombre().equals("Teclado")));

        // Debe estar ordenado por precio ASC
        assertTrue(resultado.get(0).getPrecio().compareTo(resultado.get(1).getPrecio()) <= 0);
    }

    @Test
    @DisplayName("actualizarPreciosPorCategoria debe modificar los precios correctamente")
    void actualizarPreciosPorCategoria() {
        // Act: aplicar incremento del 10% (factor 1.10)
        int actualizados = productoRepository.actualizarPreciosPorCategoria(
            electronica.getId(), new BigDecimal("1.10")
        );

        // Assert
        assertEquals(4, actualizados);

        // Limpiar caché para leer de BD
        entityManager.clear();

        // Verificar el nuevo precio del Mouse (29.99 * 1.10 = 32.989)
        Producto mouse = productoRepository.findAll().stream()
            .filter(p -> p.getNombre().equals("Mouse"))
            .findFirst()
            .orElseThrow();

        assertEquals(0, mouse.getPrecio().compareTo(new BigDecimal("32.989")));
    }

    private Producto crearProducto(String nombre, BigDecimal precio, int stock, Categoria cat) {
        Producto producto = new Producto();
        producto.setNombre(nombre);
        producto.setPrecio(precio);
        producto.setStock(stock);
        producto.setCategoria(cat);
        producto.setActivo(true);
        return producto;
    }
}
```

---

## Tests de Paginación y Ordenamiento

```java
@DataJpaTest
class RepositoryPaginacionTest {

    @Autowired
    private TestEntityManager entityManager;

    @Autowired
    private UsuarioRepository usuarioRepository;

    @BeforeEach
    void setUp() {
        // Crear 25 usuarios para testear paginación
        for (int i = 1; i <= 25; i++) {
            Usuario u = new Usuario();
            u.setNombre("Usuario " + String.format("%02d", i));
            u.setEmail("usuario" + i + "@email.com");
            u.setPassword("encoded");
            u.setActivo(i % 3 != 0); // Cada tercer usuario inactivo
            u.setFechaCreacion(LocalDateTime.now().minusDays(25 - i));
            entityManager.persist(u);
        }
        entityManager.flush();
        entityManager.clear();
    }

    @Test
    @DisplayName("Debe paginar correctamente con 10 elementos por página")
    void debePaginarCorrectamente() {
        // Act
        Page<Usuario> primeraPagina = usuarioRepository.findAll(PageRequest.of(0, 10));
        Page<Usuario> segundaPagina = usuarioRepository.findAll(PageRequest.of(1, 10));
        Page<Usuario> terceraPagina = usuarioRepository.findAll(PageRequest.of(2, 10));

        // Assert
        assertEquals(10, primeraPagina.getContent().size());
        assertEquals(10, segundaPagina.getContent().size());
        assertEquals(5, terceraPagina.getContent().size()); // Solo quedan 5
        assertEquals(25, primeraPagina.getTotalElements());
        assertEquals(3, primeraPagina.getTotalPages());
        assertTrue(primeraPagina.isFirst());
        assertFalse(primeraPagina.isLast());
        assertTrue(terceraPagina.isLast());
    }

    @Test
    @DisplayName("Debe ordenar por nombre descendente")
    void debeOrdenarPorNombreDesc() {
        Page<Usuario> pagina = usuarioRepository.findAll(
            PageRequest.of(0, 5, Sort.by(Sort.Direction.DESC, "nombre"))
        );

        List<Usuario> usuarios = pagina.getContent();
        assertEquals("Usuario 25", usuarios.get(0).getNombre());
        assertEquals("Usuario 24", usuarios.get(1).getNombre());
    }

    @Test
    @DisplayName("Debe combinar filtrado con paginación")
    void debeCombinarFiltradoConPaginacion() {
        // Buscar solo usuarios activos (17 de 25, cada tercer usuario inactivo)
        Page<Usuario> activosPag1 = usuarioRepository.findByActivoTrue(
            PageRequest.of(0, 10)
        );

        assertFalse(activosPag1.isEmpty());
        assertTrue(activosPag1.getContent().stream().allMatch(Usuario::isActivo));
    }
}
```

---

## Tests de Auditoría

```java
// Entidad con auditoría JPA
@Entity
@EntityListeners(AuditingEntityListener.class)
public class Documento {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String titulo;

    @CreatedDate
    private LocalDateTime fechaCreacion;

    @LastModifiedDate
    private LocalDateTime fechaModificacion;

    @CreatedBy
    private String creadoPor;

    @LastModifiedBy
    private String modificadoPor;

    // getters, setters
}
```

```java
@DataJpaTest
@EnableJpaAuditing  // Necesario para activar auditoría en tests
class DocumentoRepositoryAuditoriaTest {

    @Autowired
    private TestEntityManager entityManager;

    @Autowired
    private DocumentoRepository documentoRepository;

    // Configuración del auditor para tests
    @TestConfiguration
    static class AuditorConfig {
        @Bean
        AuditorAware<String> auditorProvider() {
            return () -> Optional.of("test-user");
        }
    }

    @Test
    @DisplayName("Debe establecer fechas de auditoría al crear")
    void debeEstablecerFechasDeAuditoria() {
        // Arrange
        Documento doc = new Documento();
        doc.setTitulo("Documento de prueba");

        // Act
        Documento guardado = documentoRepository.saveAndFlush(doc);

        // Assert
        assertNotNull(guardado.getFechaCreacion());
        assertNotNull(guardado.getFechaModificacion());
        assertEquals("test-user", guardado.getCreadoPor());
    }

    @Test
    @DisplayName("Debe actualizar fecha de modificación al editar")
    void debeActualizarFechaDeModificacion() throws InterruptedException {
        // Arrange
        Documento doc = new Documento();
        doc.setTitulo("Original");
        Documento guardado = documentoRepository.saveAndFlush(doc);
        LocalDateTime fechaCreacionOriginal = guardado.getFechaCreacion();

        entityManager.clear();
        Thread.sleep(100); // Esperar para que la fecha sea diferente

        // Act
        Documento paraActualizar = documentoRepository.findById(guardado.getId()).orElseThrow();
        paraActualizar.setTitulo("Actualizado");
        documentoRepository.saveAndFlush(paraActualizar);

        entityManager.clear();

        // Assert
        Documento actualizado = documentoRepository.findById(guardado.getId()).orElseThrow();
        assertEquals("Actualizado", actualizado.getTitulo());
        assertEquals(fechaCreacionOriginal, actualizado.getFechaCreacion()); // No cambió
        assertTrue(actualizado.getFechaModificacion().isAfter(fechaCreacionOriginal)); // Sí cambió
    }
}
```

---

## Configuración de Base de Datos para Tests

### application-test.yml

```yaml
# src/test/resources/application-test.yml
spring:
  datasource:
    url: jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1
    driver-class-name: org.h2.Driver
    username: sa
    password:
  jpa:
    hibernate:
      ddl-auto: create-drop
    show-sql: true
    properties:
      hibernate:
        format_sql: true
        dialect: org.hibernate.dialect.H2Dialect
  h2:
    console:
      enabled: false
```

### Usar BD Real en Tests (alternativa)

```java
// Si necesitas testear con la misma BD que producción
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@ActiveProfiles("test")
class RepositoryConBDRealTest {
    // Usará la BD configurada en application-test.yml
    // Útil para testear queries nativas o features específicas de PostgreSQL
}
```

### Datos de Prueba con SQL

```java
// Cargar datos desde archivo SQL
@DataJpaTest
@Sql(scripts = "/datos-prueba.sql", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)
@Sql(scripts = "/limpiar-datos.sql", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)
class RepositoryConSQLTest {

    @Autowired
    private ProductoRepository productoRepository;

    @Test
    void debeCargarDatosDesdeSQLScript() {
        List<Producto> productos = productoRepository.findAll();
        assertFalse(productos.isEmpty());
    }
}
```

```sql
-- src/test/resources/datos-prueba.sql
INSERT INTO categorias (id, nombre) VALUES (1, 'Electrónica');
INSERT INTO categorias (id, nombre) VALUES (2, 'Ropa');

INSERT INTO productos (id, nombre, precio, stock, categoria_id, activo)
VALUES (1, 'Laptop', 999.99, 10, 1, true);
INSERT INTO productos (id, nombre, precio, stock, categoria_id, activo)
VALUES (2, 'Mouse', 29.99, 50, 1, true);
INSERT INTO productos (id, nombre, precio, stock, categoria_id, activo)
VALUES (3, 'Camiseta', 19.99, 100, 2, true);
```

---

## Diagrama Resumen

```mermaid
graph TB
    subgraph "Componentes de @DataJpaTest"
        DJT["@DataJpaTest"]
        TEM["TestEntityManager<br/>Preparar datos"]
        REPO["Repository<br/>Bajo test"]
        H2["H2 / BD Embebida"]
        TX["@Transactional<br/>Rollback automático"]
    end

    DJT --> TEM
    DJT --> REPO
    DJT --> H2
    DJT --> TX

    subgraph "Qué testear"
        QM["Query Methods<br/>findByEmail()"]
        CQ["Custom @Query<br/>JPQL / SQL nativo"]
        PAG["Paginación<br/>Page, Sort"]
        MOD["@Modifying<br/>UPDATE, DELETE"]
        AUD["Auditoría<br/>@CreatedDate, etc."]
    end

    REPO --> QM
    REPO --> CQ
    REPO --> PAG
    REPO --> MOD
    REPO --> AUD

    style DJT fill:#3498db,color:#fff
    style REPO fill:#27ae60,color:#fff
    style H2 fill:#f39c12,color:#fff
```

---

## Ejercicios

### Ejercicio 1: Métodos Derivados
Crea un `ProductoRepository` con al menos 8 métodos derivados del nombre (findBy, existsBy, countBy, deleteBy, etc.) y escribe tests para cada uno.

### Ejercicio 2: Queries JPQL
Escribe 3 queries JPQL personalizadas con `@Query` (filtrado, agregación, joins) y testéalas verificando los resultados con diferentes conjuntos de datos.

### Ejercicio 3: Query Nativa
Escribe una query SQL nativa que use funciones específicas de la BD (LIKE, COALESCE, CASE) y testéala con H2.

### Ejercicio 4: Paginación
Crea un dataset de 100 registros y testea la paginación: verifica página actual, total de páginas, primer y último elemento, y navegación.

### Ejercicio 5: Relaciones
Testea un repositorio que involucre relaciones `@OneToMany`, `@ManyToMany` con FETCH JOIN y verifica que no hay problemas de N+1.

---

## FAQ y Errores en Entrevistas

### Preguntas Frecuentes

**P: ¿@DataJpaTest usa H2 o la BD de producción?**
R: Por defecto usa una BD embebida (H2 si está en el classpath). Se puede cambiar con `@AutoConfigureTestDatabase(replace = Replace.NONE)` para usar la BD configurada.

**P: ¿Por qué usar TestEntityManager en lugar del repository bajo test para preparar datos?**
R: Porque si usas el repository para insertar datos y luego para leerlos, estás testeando tanto la escritura como la lectura en el mismo test. Con TestEntityManager, insertas datos de forma independiente al repository que estás probando.

**P: ¿Los tests de repository son unitarios o de integración?**
R: Son una forma liviana de test de integración. Prueban la interacción con la BD, pero con una BD embebida, no la real. Se ejecutan relativamente rápido.

**P: ¿Cómo testeo queries que usan funciones específicas de PostgreSQL?**
R: Usa TestContainers con PostgreSQL real (ver módulo 08) o configura H2 en modo de compatibilidad. La BD embebida puede no soportar todas las funciones nativas.

**P: ¿Necesito hacer flush() y clear() siempre?**
R: `flush()` es necesario para forzar la escritura a la BD. `clear()` limpia la caché de primer nivel, obligando a JPA a ir a la BD en la siguiente lectura. Úsalos cuando quieras asegurar que los datos están realmente en la BD.

### Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Confundir `@DataJpaTest` con `@SpringBootTest` | `@DataJpaTest` solo carga la capa JPA, no todo el contexto |
| No saber que `@DataJpaTest` hace rollback automático | Cada test es transaccional y hace rollback al final |
| Usar el repository bajo test para preparar datos | Usar `TestEntityManager` para insertar datos de prueba |
| No hacer `clear()` antes de verificar lecturas | Sin `clear()`, JPA puede retornar datos de la caché |
| No saber la diferencia entre H2 y la BD real | H2 no soporta todas las funciones nativas de PostgreSQL/MySQL |
| Olvidar `@EnableJpaAuditing` en tests de auditoría | Sin ella, `@CreatedDate` y `@LastModifiedDate` no se llenan |

### Checklist de Testing de Repositorios

- [ ] Cada query method tiene al menos un test
- [ ] Los tests usan TestEntityManager para preparar datos
- [ ] Se verifica el caso de "no encontrado" (Optional.empty, lista vacía)
- [ ] Las queries @Query personalizadas están testeadas
- [ ] Se testea la paginación y el ordenamiento
- [ ] Se hace flush/clear cuando es necesario
- [ ] Los datos de prueba son representativos y variados
- [ ] Se testean los constraints (unique, not null) verificando excepciones
- [ ] Las queries @Modifying verifican el número de filas afectadas
- [ ] La auditoría JPA tiene tests dedicados

---

> **Siguiente:** [07 - Tests de Integración](./07-integration-test.md) - Aprende a testear la aplicación completa con @SpringBootTest.
