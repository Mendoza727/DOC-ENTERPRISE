# 03 - Optimizacion de Codigo

## Explicacion Teorica

La **optimizacion de codigo** en Java consiste en aplicar tecnicas y patrones que mejoran el rendimiento de la aplicacion sin sacrificar la legibilidad o mantenibilidad del codigo. Incluye la seleccion adecuada de estructuras de datos, manejo eficiente de Strings, inicializacion lazy, estrategias de caching y evitar operaciones innecesarias.

El principio fundamental es: **medir primero, optimizar despues**. La optimizacion prematura es la raiz de muchos problemas de mantenibilidad. Solo se debe optimizar codigo que el profiler ha identificado como cuello de botella.

## Flujo de Optimizacion

```mermaid
graph TD
    A[Codigo Funcional] --> B[Medir Rendimiento]
    B --> C{Es Aceptable?}
    C -->|Si| D[No Optimizar]
    C -->|No| E[Identificar Hot Spots]
    E --> F[Aplicar Optimizacion]
    F --> G[Medir de Nuevo]
    G --> H{Mejoro?}
    H -->|Si| I[Code Review + Tests]
    H -->|No| J[Revertir Cambio]
    J --> E
    I --> K[Deploy]

    style A fill:#2196F3,color:#fff
    style E fill:#FF9800,color:#fff
    style F fill:#4CAF50,color:#fff
    style J fill:#f44336,color:#fff
```

## Cuando Usar / Cuando NO Usar Optimizacion

### Cuando Optimizar

- El profiler identifica un metodo como hot spot
- Los tiempos de respuesta exceden el SLA
- El consumo de memoria es excesivo
- Operaciones repetidas millones de veces
- Codigo en rutas criticas de alto trafico

### Cuando NO Optimizar

- Sin datos de profiling que lo justifiquen
- Codigo que se ejecuta pocas veces
- A costa de legibilidad significativa
- En etapas tempranas del desarrollo
- Cuando el problema real esta en I/O o base de datos

## Optimizacion de Strings

### Comparativa de Concatenacion

| Metodo | Uso Recomendado | Rendimiento | Hilo-seguro |
|--------|----------------|-------------|-------------|
| `+` operador | Pocas concatenaciones | Bueno (compilador optimiza) | N/A |
| `StringBuilder` | Loops, muchas concatenaciones | Excelente | No |
| `StringBuffer` | Contextos multi-thread | Bueno | Si |
| `String.format()` | Formateo legible | Bajo | N/A |
| `String.join()` | Unir colecciones | Bueno | N/A |
| Template Strings (21+) | Interpolacion | Bueno | N/A |

```java
// MAL: Concatenacion en loop con +
public String concatenarMal(List<String> items) {
    String resultado = "";
    for (String item : items) {
        resultado += item + ", ";  // Crea nuevo String en cada iteracion
    }
    return resultado;
}

// BIEN: Usar StringBuilder
public String concatenarBien(List<String> items) {
    StringBuilder sb = new StringBuilder(items.size() * 20);  // Capacidad estimada
    for (int i = 0; i < items.size(); i++) {
        if (i > 0) sb.append(", ");
        sb.append(items.get(i));
    }
    return sb.toString();
}

// MEJOR: Usar String.join o Collectors
public String concatenarMejor(List<String> items) {
    return String.join(", ", items);
}

// ALTERNATIVA: Stream con Collectors.joining
public String concatenarStream(List<String> items) {
    return items.stream()
        .collect(Collectors.joining(", "));
}
```

## Seleccion de Colecciones

### Tabla de Complejidad

| Coleccion | get/contains | add | remove | Ordenada | Notas |
|-----------|-------------|-----|--------|----------|-------|
| `ArrayList` | O(1)/O(n) | O(1)* | O(n) | Por insercion | Mejor para lecturas |
| `LinkedList` | O(n) | O(1) | O(1)** | Por insercion | Mejor para inserciones |
| `HashSet` | O(1) | O(1) | O(1) | No | Sin duplicados |
| `TreeSet` | O(log n) | O(log n) | O(log n) | Natural | Ordenado |
| `HashMap` | O(1) | O(1) | O(1) | No | Key-value |
| `TreeMap` | O(log n) | O(log n) | O(log n) | Por key | Key-value ordenado |
| `ConcurrentHashMap` | O(1) | O(1) | O(1) | No | Thread-safe |
| `ArrayDeque` | O(1) | O(1) | O(1) | FIFO/LIFO | Mejor que Stack/LinkedList |

*Amortizado. **Con referencia al nodo.

```java
// MAL: Usar LinkedList como lista general
List<String> lista = new LinkedList<>();  // Acceso aleatorio O(n)

// BIEN: Usar ArrayList para la mayoria de casos
List<String> lista = new ArrayList<>();  // Acceso aleatorio O(1)

// MAL: Usar ArrayList cuando se necesitan muchas inserciones al inicio
List<String> cola = new ArrayList<>();
cola.add(0, "elemento");  // O(n) - mueve todos los elementos

// BIEN: Usar ArrayDeque como cola
Deque<String> cola = new ArrayDeque<>();
cola.addFirst("elemento");  // O(1)

// Inicializar con capacidad conocida
List<Producto> productos = new ArrayList<>(1000);
Map<Long, Producto> cache = new HashMap<>(1000, 0.75f);
```

### Diagrama de Decision de Colecciones

```mermaid
graph TD
    START[Necesito una coleccion] --> Q1{Pares key-value?}
    Q1 -->|Si| Q2{Necesita orden?}
    Q1 -->|No| Q3{Permite duplicados?}

    Q2 -->|Si| TREEMAP[TreeMap]
    Q2 -->|No| Q4{Thread-safe?}
    Q4 -->|Si| CHM[ConcurrentHashMap]
    Q4 -->|No| HM[HashMap]

    Q3 -->|No| Q5{Necesita orden?}
    Q3 -->|Si| Q6{Acceso por indice?}

    Q5 -->|Si| TS[TreeSet]
    Q5 -->|No| HS[HashSet]

    Q6 -->|Si| AL[ArrayList]
    Q6 -->|No| Q7{Cola/Pila?}
    Q7 -->|Si| AD[ArrayDeque]
    Q7 -->|No| AL

    style START fill:#2196F3,color:#fff
    style AL fill:#4CAF50,color:#fff
    style HM fill:#4CAF50,color:#fff
    style HS fill:#4CAF50,color:#fff
```

## Lazy Initialization

La inicializacion lazy retrasa la creacion de un objeto hasta que realmente se necesita, ahorrando memoria y tiempo de arranque.

```java
// EAGER: Se crea siempre aunque no se use
public class ConfigEager {
    private final ExpensiveResource recurso = new ExpensiveResource();

    public ExpensiveResource getRecurso() {
        return recurso;
    }
}

// LAZY: Se crea solo cuando se necesita (no thread-safe)
public class ConfigLazy {
    private ExpensiveResource recurso;

    public ExpensiveResource getRecurso() {
        if (recurso == null) {
            recurso = new ExpensiveResource();
        }
        return recurso;
    }
}

// LAZY THREAD-SAFE: Double-checked locking
public class ConfigLazyThreadSafe {
    private volatile ExpensiveResource recurso;

    public ExpensiveResource getRecurso() {
        if (recurso == null) {
            synchronized (this) {
                if (recurso == null) {
                    recurso = new ExpensiveResource();
                }
            }
        }
        return recurso;
    }
}

// MEJOR: Holder pattern (thread-safe por JLS)
public class ConfigHolder {
    private static class Holder {
        static final ExpensiveResource INSTANCIA = new ExpensiveResource();
    }

    public static ExpensiveResource getRecurso() {
        return Holder.INSTANCIA;
    }
}

// SPRING: @Lazy en beans
@Configuration
public class AppConfig {

    @Bean
    @Lazy
    public ExpensiveService expensiveService() {
        return new ExpensiveService();  // Solo se crea al primer uso
    }
}
```

## Estrategias de Caching

### Comparativa de Estrategias

| Estrategia | Descripcion | Pros | Contras |
|-----------|-------------|------|---------|
| **Cache-Aside** | App consulta cache, si miss va a DB | Simple, control total | Posible inconsistencia |
| **Read-Through** | Cache consulta DB automaticamente | Transparente | Acoplamiento cache-DB |
| **Write-Through** | Escribe en cache y DB simultaneo | Consistencia | Mayor latencia de escritura |
| **Write-Behind** | Escribe en cache, DB asincrono | Menor latencia | Riesgo de perdida de datos |
| **TTL** | Expiracion por tiempo | Simple | Datos obsoletos temporalmente |

```java
// Cache con Caffeine (recomendado para cache local)
@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public CacheManager cacheManager() {
        CaffeineCacheManager manager = new CaffeineCacheManager();
        manager.setCaffeine(Caffeine.newBuilder()
            .maximumSize(10_000)
            .expireAfterWrite(Duration.ofMinutes(10))
            .expireAfterAccess(Duration.ofMinutes(5))
            .recordStats());
        return manager;
    }
}

@Service
public class ProductoService {

    @Cacheable(value = "productos", key = "#id")
    public Producto buscarPorId(Long id) {
        // Solo se ejecuta si no esta en cache
        return productoRepository.findById(id)
            .orElseThrow(() -> new NotFoundException("Producto no encontrado"));
    }

    @CachePut(value = "productos", key = "#producto.id")
    public Producto actualizar(Producto producto) {
        return productoRepository.save(producto);
    }

    @CacheEvict(value = "productos", key = "#id")
    public void eliminar(Long id) {
        productoRepository.deleteById(id);
    }

    @CacheEvict(value = "productos", allEntries = true)
    @Scheduled(fixedRate = 3600000)  // Cada hora
    public void limpiarCache() {
        // Limpia todo el cache periodicamente
    }
}
```

## Ejemplo Empresarial - Optimizaciones Comunes

```java
@Service
public class ReporteService {

    private final ProductoRepository productoRepository;

    // 1. Evitar autoboxing innecesario
    public long sumarMal(List<Long> numeros) {
        Long total = 0L;  // MAL: autoboxing en cada iteracion
        for (Long n : numeros) {
            total += n;
        }
        return total;
    }

    public long sumarBien(List<Long> numeros) {
        long total = 0L;  // BIEN: usar primitivo
        for (Long n : numeros) {
            total += n;
        }
        return total;
    }

    // 2. Evitar creacion innecesaria de objetos
    public List<String> formatearFechasMal(List<LocalDate> fechas) {
        return fechas.stream()
            .map(f -> {
                DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd/MM/yyyy");  // MAL
                return f.format(fmt);
            })
            .toList();
    }

    private static final DateTimeFormatter FORMATO_FECHA =
        DateTimeFormatter.ofPattern("dd/MM/yyyy");  // BIEN: constante reutilizable

    public List<String> formatearFechasBien(List<LocalDate> fechas) {
        return fechas.stream()
            .map(f -> f.format(FORMATO_FECHA))
            .toList();
    }

    // 3. Usar streams paralelos solo cuando vale la pena
    public double promedioMal(List<Integer> numeros) {
        return numeros.parallelStream()  // MAL: overhead para listas pequenas
            .mapToInt(Integer::intValue)
            .average()
            .orElse(0);
    }

    public double promedioBien(List<Integer> numeros) {
        if (numeros.size() < 10_000) {
            return numeros.stream()  // Secuencial para listas pequenas
                .mapToInt(Integer::intValue)
                .average()
                .orElse(0);
        }
        return numeros.parallelStream()  // Paralelo solo para listas grandes
            .mapToInt(Integer::intValue)
            .average()
            .orElse(0);
    }

    // 4. Batch processing en lugar de uno por uno
    public void guardarMal(List<Producto> productos) {
        for (Producto p : productos) {
            productoRepository.save(p);  // MAL: N queries
        }
    }

    public void guardarBien(List<Producto> productos) {
        productoRepository.saveAll(productos);  // BIEN: batch insert
    }

    // 5. Projections en lugar de entidades completas
    public List<String> obtenerNombresMal() {
        return productoRepository.findAll().stream()  // MAL: carga toda la entidad
            .map(Producto::getNombre)
            .toList();
    }
}
```

```java
// Repository con projections optimizadas
public interface ProductoRepository extends JpaRepository<Producto, Long> {

    @Query("SELECT p.nombre FROM Producto p")
    List<String> findAllNombres();  // BIEN: solo lo necesario

    // Projection interface
    interface ProductoResumen {
        String getNombre();
        BigDecimal getPrecio();
    }

    List<ProductoResumen> findAllBy();
}
```

## Ventajas y Desventajas

| Ventajas | Desventajas |
|----------|-------------|
| Mejor tiempo de respuesta | Codigo mas complejo |
| Menor consumo de recursos | Mayor dificultad de mantenimiento |
| Mayor capacidad de usuarios concurrentes | Riesgo de optimizacion prematura |
| Reduccion de costos de infraestructura | Puede introducir bugs sutiles |
| Mejor experiencia de usuario | Requiere conocimiento profundo de Java internals |

## Errores Comunes

1. **Optimizar sin medir**: Cambiar codigo basado en suposiciones
2. **Usar parallelStream para todo**: El overhead supera el beneficio en colecciones pequenas
3. **Ignorar el N+1 en JPA**: El cuello de botella suele estar en la base de datos
4. **No pre-dimensionar colecciones**: `new ArrayList()` tiene capacidad 10 por defecto
5. **Crear objetos en loops internos**: Formatters, Patterns, etc. deben ser constantes
6. **Usar String concatenation en logs**: `log.debug("Valor: " + valor)` evalua siempre
7. **No cerrar recursos**: Streams, connections, etc. causan leaks

```java
// MAL: Concatenacion en log siempre se evalua
log.debug("Procesando pedido: " + pedido.toString());

// BIEN: Evaluacion lazy con parametros
log.debug("Procesando pedido: {}", pedido);

// MAL: No cerrar recurso
InputStream is = new FileInputStream("datos.txt");
// ... usar is sin try-with-resources

// BIEN: try-with-resources
try (InputStream is = new FileInputStream("datos.txt")) {
    // ... usar is
}
```

## Mejores Practicas

1. **Medir primero**: Usar JMH o profiler antes de optimizar
2. **Seleccionar la coleccion correcta**: ArrayList para lecturas, HashMap para busquedas
3. **Pre-dimensionar colecciones**: `new ArrayList<>(tamanioEsperado)`
4. **Reutilizar objetos costosos**: Formatters, Patterns, ObjectMapper
5. **Usar primitivos cuando sea posible**: Evitar autoboxing
6. **Batch processing**: Agrupar operaciones de I/O y base de datos
7. **Cache inteligente**: Usar Caffeine con TTL y tamano maximo
8. **Lazy initialization**: Para recursos costosos que no siempre se usan
9. **Projections en JPA**: No cargar datos que no se necesitan
10. **Logging parametrizado**: Usar `{}` en lugar de concatenacion

## Checklist de Optimizacion

- [ ] Profiling identifica el cuello de botella
- [ ] Las colecciones son las adecuadas para el caso de uso
- [ ] No hay concatenacion de Strings en loops
- [ ] Los objetos costosos se reutilizan (constantes o singletons)
- [ ] Las consultas JPA usan fetch joins o projections
- [ ] Las operaciones batch estan implementadas
- [ ] El cache tiene TTL y tamano maximo configurados
- [ ] Los logs usan parametros en lugar de concatenacion
- [ ] Los recursos se cierran con try-with-resources
- [ ] Se midio la mejora cuantitativamente

## Enlaces Oficiales

- [Java Performance - Oracle](https://docs.oracle.com/en/java/javase/21/performance/)
- [Caffeine Cache](https://github.com/ben-manes/caffeine)
- [Spring Cache Abstraction](https://docs.spring.io/spring-framework/reference/integration/cache.html)
- [Effective Java - Joshua Bloch](https://www.oreilly.com/library/view/effective-java/9780134686097/)

## Errores Comunes en Entrevistas

1. **No mencionar "medir primero"**: La respuesta siempre debe empezar por medir
2. **No saber la complejidad de las colecciones**: HashMap es O(1), TreeMap es O(log n)
3. **Confundir StringBuilder y StringBuffer**: StringBuilder no es thread-safe, StringBuffer si
4. **No conocer Caffeine**: Es la libreria de cache local mas popular en Java
5. **Decir que parallelStream siempre es mas rapido**: Solo beneficia con datasets grandes y operaciones CPU-bound
6. **Ignorar el impacto del autoboxing**: Puede ser significativo en loops con millones de iteraciones
7. **No saber que es lazy initialization**: Es un patron fundamental de optimizacion

---

[← Anterior: Clean Code](../22-clean-code/README.md) | [Siguiente: DevOps →](../24-devops/README.md)
