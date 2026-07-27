# 10 - MongoDB y Redis

## Bases de Datos NoSQL en Spring Boot

Spring Data proporciona módulos para trabajar con bases de datos NoSQL de forma similar a JPA,
usando repositorios e interfaces conocidas.

```mermaid
graph LR
    A[Spring Data] --> B[Spring Data MongoDB]
    A --> C[Spring Data Redis]
    A --> D[Spring Data JPA]

    B --> E[(MongoDB)]
    C --> F[(Redis)]
    D --> G[(PostgreSQL)]

    style A fill:#fff3e0
    style E fill:#e8f5e9
    style F fill:#e1f5fe
    style G fill:#fce4ec
```

---

## MongoDB

### ¿Cuándo Usar MongoDB?

| Caso de Uso                    | MongoDB | SQL Relacional |
|-------------------------------|---------|----------------|
| Datos con estructura flexible | Ideal   | Difícil        |
| Documentos JSON anidados      | Ideal   | Complejo       |
| Escalabilidad horizontal      | Ideal   | Limitada       |
| Transacciones complejas       | Limitado | Ideal         |
| Relaciones complejas          | Limitado | Ideal         |
| Catálogos, perfiles, logs     | Ideal   | Posible        |

### Dependencia

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-mongodb</artifactId>
</dependency>
```

### Configuración

```yaml
spring:
  data:
    mongodb:
      # URI de conexión completa
      uri: mongodb://localhost:27017/mi_aplicacion
      # O configuración separada:
      # host: localhost
      # port: 27017
      # database: mi_aplicacion
      # username: ${MONGO_USER}
      # password: ${MONGO_PASS}
      # authentication-database: admin
```

### Documento (Entidad MongoDB)

```java
// ProductoDocument.java
// Documento MongoDB equivalente a @Entity en JPA

import org.springframework.data.annotation.Id;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.mongodb.core.mapping.Document;
import org.springframework.data.mongodb.core.mapping.Field;
import org.springframework.data.mongodb.core.index.Indexed;
import org.springframework.data.mongodb.core.index.CompoundIndex;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.List;
import java.util.Map;

@Document(collection = "productos")  // Nombre de la colección en MongoDB
@CompoundIndex(def = "{'categoria': 1, 'precio': -1}")  // Índice compuesto
public class ProductoDocument {

    @Id  // MongoDB genera un ObjectId automáticamente si no se asigna
    private String id;

    @Indexed  // Crear índice en este campo
    private String nombre;

    private String descripcion;

    private BigDecimal precio;

    private Integer stock;

    @Indexed(unique = true)  // Índice único
    private String sku;

    private String categoria;

    private Boolean activo = true;

    // MongoDB permite almacenar documentos anidados directamente
    private Direccion direccionAlmacen;

    // Listas embebidas (sin necesidad de tabla intermedia)
    private List<String> etiquetas;

    // Mapas dinámicos (estructura flexible)
    @Field("atributos")  // Nombre del campo en MongoDB
    private Map<String, Object> atributosExtra;

    // Subdocumentos como lista
    private List<Variante> variantes;

    @CreatedDate
    private LocalDateTime createdAt;

    @LastModifiedDate
    private LocalDateTime updatedAt;

    // Getters y setters...
}

// Subdocumento embebido (no necesita @Document)
public class Variante {
    private String color;
    private String talla;
    private BigDecimal precioAdicional;
    private Integer stock;

    // Getters y setters...
}

// Subdocumento de dirección
public class Direccion {
    private String calle;
    private String ciudad;
    private String codigoPostal;
    private String pais;
    private double[] coordenadas;  // [longitud, latitud] para consultas geoespaciales
}
```

### Repositorio MongoDB

```java
// ProductoMongoRepository.java
// Repositorio con Query Methods similares a JPA

import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.mongodb.repository.MongoRepository;
import org.springframework.data.mongodb.repository.Query;

public interface ProductoMongoRepository extends MongoRepository<ProductoDocument, String> {

    // Query Methods (idéntico a JPA)
    List<ProductoDocument> findByCategoria(String categoria);

    List<ProductoDocument> findByNombreContainingIgnoreCase(String nombre);

    List<ProductoDocument> findByPrecioBetween(BigDecimal min, BigDecimal max);

    List<ProductoDocument> findByActivoTrueOrderByPrecioAsc();

    List<ProductoDocument> findByEtiquetasContaining(String etiqueta);

    Page<ProductoDocument> findByCategoria(String categoria, Pageable pageable);

    long countByCategoria(String categoria);

    boolean existsBySku(String sku);

    // Consultas con @Query usando sintaxis MongoDB (JSON query)
    @Query("{ 'precio': { $gte: ?0, $lte: ?1 }, 'activo': true }")
    List<ProductoDocument> buscarPorRangoPrecio(BigDecimal min, BigDecimal max);

    // Consulta con proyección (solo devolver ciertos campos)
    @Query(value = "{ 'categoria': ?0 }", fields = "{ 'nombre': 1, 'precio': 1 }")
    List<ProductoDocument> buscarResumenPorCategoria(String categoria);

    // Consulta en subdocumentos
    @Query("{ 'variantes.color': ?0 }")
    List<ProductoDocument> buscarPorColor(String color);

    // Consulta con regex
    @Query("{ 'nombre': { $regex: ?0, $options: 'i' } }")
    List<ProductoDocument> buscarPorPatron(String regex);
}
```

### MongoTemplate (Consultas Avanzadas)

```java
// ProductoMongoService.java
// Consultas avanzadas con MongoTemplate

import org.springframework.data.mongodb.core.MongoTemplate;
import org.springframework.data.mongodb.core.query.Criteria;
import org.springframework.data.mongodb.core.query.Query;
import org.springframework.data.mongodb.core.query.Update;
import org.springframework.data.mongodb.core.aggregation.*;

@Service
@RequiredArgsConstructor
public class ProductoMongoService {

    private final MongoTemplate mongoTemplate;

    /**
     * Búsqueda dinámica con criterios múltiples.
     */
    public List<ProductoDocument> buscarDinamico(String nombre, String categoria,
                                                   BigDecimal precioMax) {
        Query query = new Query();

        if (nombre != null) {
            query.addCriteria(Criteria.where("nombre")
                    .regex(nombre, "i"));  // Case insensitive
        }
        if (categoria != null) {
            query.addCriteria(Criteria.where("categoria").is(categoria));
        }
        if (precioMax != null) {
            query.addCriteria(Criteria.where("precio").lte(precioMax));
        }

        query.addCriteria(Criteria.where("activo").is(true));
        query.with(Sort.by(Sort.Direction.ASC, "nombre"));

        return mongoTemplate.find(query, ProductoDocument.class);
    }

    /**
     * Actualización parcial sin cargar todo el documento.
     */
    public void actualizarPrecio(String id, BigDecimal nuevoPrecio) {
        Query query = Query.query(Criteria.where("id").is(id));
        Update update = new Update()
                .set("precio", nuevoPrecio)
                .set("updatedAt", LocalDateTime.now());

        mongoTemplate.updateFirst(query, update, ProductoDocument.class);
    }

    /**
     * Agregación: estadísticas por categoría.
     */
    public List<EstadisticaCategoria> estadisticasPorCategoria() {
        Aggregation aggregation = Aggregation.newAggregation(
                // Filtrar solo activos
                Aggregation.match(Criteria.where("activo").is(true)),
                // Agrupar por categoría
                Aggregation.group("categoria")
                        .count().as("totalProductos")
                        .avg("precio").as("precioPromedio")
                        .sum("stock").as("stockTotal"),
                // Ordenar por total descendente
                Aggregation.sort(Sort.Direction.DESC, "totalProductos"),
                // Proyectar con nombres legibles
                Aggregation.project()
                        .and("_id").as("categoria")
                        .andInclude("totalProductos", "precioPromedio", "stockTotal")
        );

        AggregationResults<EstadisticaCategoria> results =
                mongoTemplate.aggregate(aggregation, "productos", EstadisticaCategoria.class);

        return results.getMappedResults();
    }
}

record EstadisticaCategoria(
    String categoria,
    long totalProductos,
    double precioPromedio,
    long stockTotal
) {}
```

---

## Redis

### ¿Cuándo Usar Redis?

| Caso de Uso              | Redis     | Base Relacional |
|--------------------------|-----------|-----------------|
| Cache de datos           | **Ideal** | No aplica       |
| Sesiones de usuario      | **Ideal** | Posible         |
| Contadores en tiempo real | **Ideal** | Limitado       |
| Colas de mensajes        | Posible   | No aplica       |
| Almacenamiento primario  | Limitado  | **Ideal**       |

### Dependencia

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

### Configuración

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      password: ${REDIS_PASSWORD:}
      timeout: 5000
      lettuce:
        pool:
          max-active: 16          # Conexiones máximas
          max-idle: 8             # Conexiones inactivas máximas
          min-idle: 2             # Conexiones inactivas mínimas
```

### Cache con Redis (@Cacheable)

```java
// CacheConfig.java
// Configurar Redis como proveedor de cache

import org.springframework.cache.annotation.EnableCaching;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.cache.RedisCacheConfiguration;
import org.springframework.data.redis.cache.RedisCacheManager;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.serializer.*;

import java.time.Duration;

@Configuration
@EnableCaching  // Habilitar el sistema de cache de Spring
public class CacheConfig {

    @Bean
    public RedisCacheManager cacheManager(RedisConnectionFactory connectionFactory) {
        // Configuración por defecto
        RedisCacheConfiguration defaultConfig = RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(30))     // TTL: 30 minutos
                .disableCachingNullValues()             // No cachear nulls
                .serializeValuesWith(                   // Serializar como JSON
                        RedisSerializationContext.SerializationPair
                                .fromSerializer(new GenericJackson2JsonRedisSerializer())
                );

        // Configuraciones específicas por cache
        Map<String, RedisCacheConfiguration> cacheConfigs = Map.of(
                "productos", defaultConfig.entryTtl(Duration.ofMinutes(15)),
                "categorias", defaultConfig.entryTtl(Duration.ofHours(1)),
                "configuracion", defaultConfig.entryTtl(Duration.ofHours(24))
        );

        return RedisCacheManager.builder(connectionFactory)
                .cacheDefaults(defaultConfig)
                .withInitialCacheConfigurations(cacheConfigs)
                .build();
    }
}
```

### Uso de @Cacheable en el Servicio

```java
@Service
@RequiredArgsConstructor
public class ProductoService {

    private final ProductoRepository productoRepository;

    /**
     * @Cacheable: busca en cache primero; si no existe, ejecuta el método y cachea.
     * Cache key: "productos::42" (nombre del cache + id)
     */
    @Cacheable(value = "productos", key = "#id")
    public ProductoDTO obtenerPorId(Long id) {
        return productoRepository.findById(id)
                .map(this::toDTO)
                .orElseThrow(() -> new EntityNotFoundException("Producto no encontrado"));
    }

    /**
     * @Cacheable con key compuesta.
     */
    @Cacheable(value = "productos", key = "'busqueda:' + #nombre + ':' + #pagina")
    public Page<ProductoDTO> buscarPorNombre(String nombre, int pagina) {
        Pageable pageable = PageRequest.of(pagina, 20);
        return productoRepository.findByNombreContaining(nombre, pageable).map(this::toDTO);
    }

    /**
     * @CachePut: siempre ejecuta el método y actualiza el cache.
     */
    @CachePut(value = "productos", key = "#resultado.id()")
    @Transactional
    public ProductoDTO actualizar(Long id, ProductoRequest request) {
        Producto producto = productoRepository.findById(id).orElseThrow();
        producto.setNombre(request.nombre());
        producto.setPrecio(request.precio());
        return toDTO(producto);
    }

    /**
     * @CacheEvict: elimina la entrada del cache.
     */
    @CacheEvict(value = "productos", key = "#id")
    @Transactional
    public void eliminar(Long id) {
        productoRepository.deleteById(id);
    }

    /**
     * @CacheEvict: limpiar todo el cache de productos.
     */
    @CacheEvict(value = "productos", allEntries = true)
    @Transactional
    public void importarMasivo(List<Producto> productos) {
        productoRepository.saveAll(productos);
    }
}
```

### Tabla de Anotaciones de Cache

| Anotación       | Comportamiento                                      |
|-----------------|-----------------------------------------------------|
| `@Cacheable`    | Lee del cache; si no existe, ejecuta y cachea       |
| `@CachePut`     | Siempre ejecuta y actualiza el cache                |
| `@CacheEvict`   | Elimina entrada(s) del cache                        |
| `@Caching`      | Combina múltiples anotaciones de cache              |
| `@CacheConfig`  | Configuración a nivel de clase                      |

### RedisTemplate (Operaciones Directas)

```java
// RedisService.java
// Operaciones directas con Redis usando RedisTemplate

@Service
@RequiredArgsConstructor
public class RedisService {

    private final StringRedisTemplate redisTemplate;

    // Guardar un valor con TTL
    public void guardar(String key, String valor, Duration ttl) {
        redisTemplate.opsForValue().set(key, valor, ttl);
    }

    // Obtener un valor
    public String obtener(String key) {
        return redisTemplate.opsForValue().get(key);
    }

    // Eliminar una clave
    public void eliminar(String key) {
        redisTemplate.delete(key);
    }

    // Incrementar un contador atómico
    public Long incrementar(String key) {
        return redisTemplate.opsForValue().increment(key);
    }

    // Operaciones con Hash (como un Map distribuido)
    public void guardarEnHash(String hashKey, String field, String valor) {
        redisTemplate.opsForHash().put(hashKey, field, valor);
    }

    // Operaciones con Sets
    public void agregarAConjunto(String key, String... valores) {
        redisTemplate.opsForSet().add(key, valores);
    }

    // Verificar si una clave existe
    public boolean existe(String key) {
        return Boolean.TRUE.equals(redisTemplate.hasKey(key));
    }

    // Establecer TTL en una clave existente
    public void establecerTTL(String key, Duration ttl) {
        redisTemplate.expire(key, ttl);
    }
}
```

---

## Comparativa de Bases de Datos

```mermaid
graph TD
    A{¿Qué necesitas?}
    A -->|Relaciones complejas, ACID| B[PostgreSQL/MySQL + JPA]
    A -->|Documentos flexibles, JSON| C[MongoDB]
    A -->|Cache, sesiones, velocidad| D[Redis]
    A -->|Todo lo anterior| E[Combinar según caso]

    style A fill:#fff3e0
    style B fill:#e1f5fe
    style C fill:#e8f5e9
    style D fill:#fce4ec
```

| Aspecto                | PostgreSQL (JPA)   | MongoDB              | Redis               |
|------------------------|--------------------|----------------------|---------------------|
| Modelo de datos        | Relacional         | Documentos (JSON)    | Key-Value           |
| Esquema                | Estricto           | Flexible             | Sin esquema         |
| Transacciones ACID     | Completas          | Limitadas            | Parciales           |
| Rendimiento lectura    | Bueno              | Muy bueno            | Excelente (memoria) |
| Escalabilidad          | Vertical           | Horizontal           | Horizontal          |
| Persistencia           | Disco              | Disco                | Memoria (+ disco)   |
| Caso de uso principal  | Datos estructurados | Datos semi-estructurados | Cache, sesiones  |

---

## Arquitectura Combinada Típica

```mermaid
graph TB
    A[Cliente] --> B[API Spring Boot]
    B --> C{Tipo de Operación}
    C -->|Leer frecuente| D[Redis Cache]
    C -->|CRUD principal| E[PostgreSQL]
    C -->|Logs, analytics| F[MongoDB]

    D -->|Cache miss| E
    E -->|Guardar en cache| D

    style D fill:#fce4ec
    style E fill:#e1f5fe
    style F fill:#e8f5e9
```

---

> **Fin del módulo 15 - Persistencia.** Los temas avanzados de MongoDB y Redis se amplían
> en los módulos de Microservicios y Arquitectura.
