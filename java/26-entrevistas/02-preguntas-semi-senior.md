# 02 - Preguntas de Entrevista: Semi-Senior (2-4 anios)

## Streams y Lambdas

### 1. Que es una expresion lambda?

**Respuesta**: Una funcion anonima que puede pasarse como argumento. Implementa una interfaz funcional (interfaz con un solo metodo abstracto).

```java
// Antes de Java 8: clase anonima
Comparator<String> comp = new Comparator<String>() {
    @Override
    public int compare(String a, String b) {
        return a.length() - b.length();
    }
};

// Con lambda (Java 8+)
Comparator<String> comp = (a, b) -> a.length() - b.length();

// Con method reference
Comparator<String> comp = Comparator.comparingInt(String::length);
```

### 2. Que es un Stream y en que se diferencia de una coleccion?

**Respuesta**: Un Stream es una secuencia de elementos que soporta operaciones de procesamiento en pipeline. A diferencia de colecciones:

| Aspecto | Collection | Stream |
|---------|-----------|--------|
| Almacena datos | Si | No (pipeline) |
| Modifica fuente | Si | No (inmutable) |
| Reutilizable | Si | No (uso unico) |
| Evaluacion | Eager | Lazy |
| Infinito | No | Si (Stream.iterate) |

```java
List<String> nombres = List.of("Ana", "Carlos", "Diana", "Carlos");

// Stream: pipeline de operaciones
List<String> resultado = nombres.stream()    // Crear stream
    .filter(n -> n.length() > 3)             // Operacion intermedia (lazy)
    .map(String::toUpperCase)                 // Operacion intermedia (lazy)
    .distinct()                               // Operacion intermedia (lazy)
    .sorted()                                 // Operacion intermedia (lazy)
    .toList();                                // Operacion terminal (ejecuta)
// ["CARLOS", "DIANA"]
```

### 3. Cual es la diferencia entre `map()` y `flatMap()`?

```java
// map: transforma cada elemento 1 a 1
List<String> nombres = List.of("Ana", "Carlos");
List<Integer> longitudes = nombres.stream()
    .map(String::length)   // String -> Integer
    .toList();             // [3, 6]

// flatMap: transforma y aplana (1 a N)
List<List<String>> listas = List.of(
    List.of("A", "B"),
    List.of("C", "D")
);
List<String> plana = listas.stream()
    .flatMap(Collection::stream)  // List<String> -> Stream<String>
    .toList();                     // ["A", "B", "C", "D"]
```

### 4. Que es un Collector? Menciona los mas usados.

```java
// Collectors principales
List<String> lista = stream.collect(Collectors.toList());
Set<String> set = stream.collect(Collectors.toSet());
String texto = stream.collect(Collectors.joining(", "));

// Agrupamiento
Map<String, List<Empleado>> porDepto = empleados.stream()
    .collect(Collectors.groupingBy(Empleado::getDepartamento));

// Agrupamiento con conteo
Map<String, Long> conteo = empleados.stream()
    .collect(Collectors.groupingBy(Empleado::getDepartamento, Collectors.counting()));

// Particion (verdadero/falso)
Map<Boolean, List<Empleado>> particion = empleados.stream()
    .collect(Collectors.partitioningBy(e -> e.getSalario() > 50000));

// Estadisticas
DoubleSummaryStatistics stats = empleados.stream()
    .collect(Collectors.summarizingDouble(Empleado::getSalario));
stats.getAverage();  // Promedio
stats.getMax();      // Maximo
stats.getCount();    // Conteo
```

### 5. Cuando usar parallel streams?

**Respuesta**: Solo cuando:
1. La coleccion es **grande** (10,000+ elementos)
2. La operacion es **CPU-intensiva** (no I/O)
3. No hay efectos secundarios ni estado compartido
4. La fuente soporta splitting eficiente (ArrayList si, LinkedList no)

```java
// BIEN: coleccion grande, operacion CPU-intensiva
List<BigInteger> primos = numeros.parallelStream()  // 100,000+ elementos
    .filter(n -> n.isProbablePrime(100))              // Operacion costosa
    .toList();

// MALO: coleccion pequena, operacion I/O
List<User> users = ids.parallelStream()    // 10 elementos
    .map(id -> userService.findById(id))    // Llamada a BD - NO usar parallel
    .toList();
```

## Concurrencia

### 6. Cual es la diferencia entre Thread y Runnable?

```java
// Thread: heredar de Thread (limita herencia)
class MiThread extends Thread {
    @Override
    public void run() { System.out.println("Hilo corriendo"); }
}
new MiThread().start();

// Runnable: implementar interfaz (mas flexible)
Runnable tarea = () -> System.out.println("Tarea corriendo");
new Thread(tarea).start();

// ExecutorService (recomendado - pool de threads)
ExecutorService executor = Executors.newFixedThreadPool(4);
executor.submit(() -> System.out.println("Ejecutando"));
executor.shutdown();
```

### 7. Que es synchronized y para que sirve?

**Respuesta**: Garantiza que solo un thread acceda a un bloque de codigo o metodo al mismo tiempo, previniendo race conditions.

```java
public class Contador {
    private int valor = 0;

    // Metodo synchronized: un thread a la vez
    public synchronized void incrementar() {
        valor++;  // Sin synchronized esto causaria race condition
    }

    // Bloque synchronized (mas granular)
    public void operacion() {
        // Codigo no critico...
        synchronized (this) {
            valor++;  // Solo esta parte es critica
        }
        // Mas codigo no critico...
    }
}
```

### 8. Que es un deadlock y como se evita?

**Respuesta**: Un deadlock ocurre cuando dos o mas threads esperan indefinidamente porque cada uno tiene un recurso que el otro necesita.

```java
// DEADLOCK
// Thread 1: lock A -> espera B
// Thread 2: lock B -> espera A

// Prevencion: siempre adquirir locks en el mismo ORDEN
// Thread 1: lock A -> lock B
// Thread 2: lock A -> lock B (mismo orden)
```

### 9. Que es volatile?

**Respuesta**: Garantiza que el valor de una variable se lee siempre de la memoria principal, no de la cache del thread. No garantiza atomicidad.

```java
// Sin volatile: cada thread puede tener una copia en cache
private volatile boolean activo = true;

// Thread 1: activo = false;  -> Se escribe a memoria principal
// Thread 2: if (activo) ...  -> Se lee de memoria principal (no cache)
```

### 10. Que es CompletableFuture?

```java
// Operaciones asincronas con composicion
CompletableFuture<String> futuro = CompletableFuture
    .supplyAsync(() -> obtenerDatos())           // Ejecutar async
    .thenApply(datos -> transformar(datos))       // Transformar resultado
    .thenCompose(r -> otroAsync(r))              // Encadenar otro async
    .exceptionally(e -> "Error: " + e.getMessage()); // Manejar error

// Combinar multiples futuros
CompletableFuture<Void> todos = CompletableFuture.allOf(futuro1, futuro2, futuro3);
todos.join();  // Esperar todos
```

## Patrones de Diseno

### 11. Que es el patron Singleton?

```java
// Singleton thread-safe con enum (recomendado por Joshua Bloch)
public enum ConfigSingleton {
    INSTANCE;

    private String valor;
    public String getValor() { return valor; }
    public void setValor(String valor) { this.valor = valor; }
}

// Uso: ConfigSingleton.INSTANCE.getValor()
```

### 12. Que es el patron Strategy?

```java
// Definir familia de algoritmos intercambiables
public interface OrdenStrategy {
    List<Producto> ordenar(List<Producto> productos);
}

// Implementaciones
public class OrdenPorPrecio implements OrdenStrategy {
    public List<Producto> ordenar(List<Producto> productos) {
        return productos.stream().sorted(Comparator.comparing(Producto::getPrecio)).toList();
    }
}

public class OrdenPorNombre implements OrdenStrategy {
    public List<Producto> ordenar(List<Producto> productos) {
        return productos.stream().sorted(Comparator.comparing(Producto::getNombre)).toList();
    }
}

// Uso
ProductoService service = new ProductoService(new OrdenPorPrecio());
```

### 13. Que es el patron Builder?

```java
// Record + Builder para objetos complejos
public record Pedido(Long clienteId, List<Linea> lineas, String notas, boolean urgente) {
    public static Builder builder(Long clienteId) { return new Builder(clienteId); }

    public static class Builder {
        private final Long clienteId;
        private List<Linea> lineas = new ArrayList<>();
        private String notas;
        private boolean urgente;

        private Builder(Long clienteId) { this.clienteId = clienteId; }

        public Builder linea(Linea linea) { lineas.add(linea); return this; }
        public Builder notas(String notas) { this.notas = notas; return this; }
        public Builder urgente(boolean urgente) { this.urgente = urgente; return this; }
        public Pedido build() { return new Pedido(clienteId, lineas, notas, urgente); }
    }
}

var pedido = Pedido.builder(42L)
    .linea(new Linea("Producto A", 2))
    .notas("Entregar en la manana")
    .urgente(true)
    .build();
```

### 14. Que es el patron Observer?

**Respuesta**: Define dependencia uno-a-muchos. Cuando el sujeto cambia, todos los observadores son notificados.

```java
// En Spring Boot: @EventListener implementa Observer
@Component
public class PedidoListener {

    @EventListener
    public void onPedidoCreado(PedidoCreadoEvent evento) {
        // Se ejecuta automaticamente cuando se publica el evento
        emailService.enviarConfirmacion(evento.getClienteId());
    }
}

// Publicar evento
@Service
public class PedidoService {
    private final ApplicationEventPublisher publisher;

    public Pedido crear(PedidoDTO dto) {
        Pedido pedido = repository.save(new Pedido(dto));
        publisher.publishEvent(new PedidoCreadoEvent(pedido));
        return pedido;
    }
}
```

### 15. Que es el patron Factory?

```java
// Factory Method: delegar la creacion a subclases/metodos
public class NotificacionFactory {
    public static Notificacion crear(String tipo) {
        return switch (tipo) {
            case "EMAIL" -> new EmailNotificacion();
            case "SMS" -> new SmsNotificacion();
            case "PUSH" -> new PushNotificacion();
            default -> throw new IllegalArgumentException("Tipo no soportado: " + tipo);
        };
    }
}
```

## Testing

### 16. Que es JUnit 5 y cuales son sus anotaciones principales?

```java
@ExtendWith(MockitoExtension.class)
class PedidoServiceTest {

    @Mock
    private PedidoRepository repository;

    @InjectMocks
    private PedidoService service;

    @BeforeEach
    void setUp() { /* Se ejecuta antes de cada test */ }

    @AfterEach
    void tearDown() { /* Se ejecuta despues de cada test */ }

    @Test
    @DisplayName("Debe crear un pedido exitosamente")
    void debeCrearPedido() {
        // Given (Arrange)
        var dto = new CrearPedidoDTO(1L, List.of());
        when(repository.save(any())).thenReturn(new Pedido(1L));

        // When (Act)
        var resultado = service.crear(dto);

        // Then (Assert)
        assertNotNull(resultado);
        assertEquals(1L, resultado.getId());
        verify(repository, times(1)).save(any());
    }

    @ParameterizedTest
    @ValueSource(strings = {"", " ", "  "})
    void noDebeAceptarNombreVacio(String nombre) {
        assertThrows(ValidationException.class, () ->
            service.crear(new CrearPedidoDTO(nombre))
        );
    }
}
```

### 17. Que es Mockito y para que sirve?

**Respuesta**: Framework de mocking que crea objetos simulados para aislar la unidad bajo test.

```java
// mock: objeto falso que retorna defaults
PedidoRepository mockRepo = mock(PedidoRepository.class);

// when-thenReturn: definir comportamiento
when(mockRepo.findById(1L)).thenReturn(Optional.of(pedido));
when(mockRepo.findById(999L)).thenReturn(Optional.empty());

// verify: verificar que se llamo un metodo
verify(mockRepo).save(any(Pedido.class));
verify(mockRepo, times(2)).findById(anyLong());
verify(mockRepo, never()).deleteById(anyLong());
```

### 18. Cual es la diferencia entre @Mock y @Spy?

| Aspecto | @Mock | @Spy |
|---------|-------|------|
| Comportamiento | Todos los metodos son stub | Metodos reales por defecto |
| Uso | Aislar completamente | Parcialmente mock |
| Setup | when().thenReturn() | doReturn().when() |

### 19. Que es un test de integracion?

**Respuesta**: Test que verifica la interaccion entre multiples componentes (servicio + BD, controller + servicio).

```java
@SpringBootTest
@AutoConfigureMockMvc
class PedidoIntegrationTest {

    @Autowired
    private MockMvc mockMvc;

    @Test
    void debeCrearPedidoViaAPI() throws Exception {
        String json = """
            {"clienteId": 1, "productos": [{"id": 1, "cantidad": 2}]}
            """;

        mockMvc.perform(post("/api/pedidos")
                .contentType(MediaType.APPLICATION_JSON)
                .content(json))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.id").exists());
    }
}
```

### 20. Que es TDD?

**Respuesta**: Test-Driven Development. Ciclo: RED (test falla) -> GREEN (implementar minimo) -> REFACTOR (mejorar codigo). Escribir el test ANTES del codigo.

## Java Avanzado

### 21. Que son los Generics y para que sirve el type erasure?

**Respuesta**: Generics permiten clases/metodos parametrizados por tipo. Type erasure es el proceso donde el compilador remueve la informacion de tipos genericos en runtime.

```java
// En compilacion: List<String> y List<Integer> son diferentes
// En runtime: ambos son solo List (type erasure)

List<String> strings = new ArrayList<>();
List<Integer> ints = new ArrayList<>();
strings.getClass() == ints.getClass();  // true! Ambos son ArrayList

// No se puede hacer en runtime:
// if (obj instanceof List<String>) {}  // ERROR de compilacion
// new T();                              // ERROR
// T[] array = new T[10];               // ERROR
```

### 22. Que es la interfaz funcional?

**Respuesta**: Interfaz con exactamente un metodo abstracto. Se puede anotar con `@FunctionalInterface` y usar como target de lambdas.

```java
@FunctionalInterface
public interface Transformador<T, R> {
    R transformar(T input);  // Un solo metodo abstracto

    // Puede tener metodos default y static
    default <V> Transformador<T, V> yLuego(Transformador<R, V> otro) {
        return input -> otro.transformar(this.transformar(input));
    }
}

// Uso como lambda
Transformador<String, Integer> longitud = String::length;
Transformador<String, String> upper = String::toUpperCase;
```

### 23-50. Preguntas Adicionales

**23. Que es la diferencia entre fail-fast y fail-safe iterators?**
- Fail-fast (ArrayList): lanza `ConcurrentModificationException` si se modifica la coleccion durante iteracion.
- Fail-safe (ConcurrentHashMap): trabaja sobre una copia, no lanza excepcion.

**24. Que es un Record en Java?**
Clase inmutable auto-generada: constructor, getters, equals, hashCode, toString.

**25. Que son las Sealed Classes?**
Clases que restringen quien puede extenderlas con `permits`.

**26. Que es Optional y cuando NO usarlo?**
- Usar: como retorno de metodos que pueden no tener valor.
- NO usar: como parametro de metodo, como campo de clase, o con colecciones.

**27. Que es el patron DTO?**
Data Transfer Object: objeto que transporta datos entre capas sin logica de negocio.

**28. Que es @Transactional en Spring?**
Manejo declarativo de transacciones. Spring crea un proxy que maneja begin/commit/rollback.

**29. Que es la inyeccion de dependencias?**
Proveer las dependencias de un objeto desde fuera (constructor, setter, campo).

**30. Que son los perfiles de Spring?**
Mecanismo para activar configuraciones segun el ambiente (@Profile("dev")).

**31. Que es REST y cuales son los metodos HTTP principales?**
GET (leer), POST (crear), PUT (reemplazar), PATCH (actualizar parcial), DELETE (eliminar).

**32. Que codigos HTTP debes conocer?**
200 OK, 201 Created, 204 No Content, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 500 Internal Server Error.

**33. Que es CORS?**
Cross-Origin Resource Sharing: mecanismo para permitir requests desde otros dominios.

**34. Que es JPA y cual es la diferencia con Hibernate?**
JPA es la especificacion (interfaz), Hibernate es la implementacion.

**35. Que es Lazy Loading en JPA?**
Cargar datos asociados solo cuando se accede a ellos (no al cargar la entidad principal).

**36. Que es el problema N+1 en JPA?**
1 query para la lista principal + N queries para cargar cada relacion. Solucion: JOIN FETCH.

**37. Que es Bean Validation?**
Framework de validacion declarativa con anotaciones: @NotNull, @Size, @Email, etc.

**38. Que es MapStruct?**
Framework de mapeo de objetos que genera codigo en compilacion (mas rapido que reflexion).

**39. Que es Flyway/Liquibase?**
Herramientas de migracion de base de datos versionada.

**40. Que es un API RESTful?**
API que sigue los principios REST: stateless, URIs como recursos, metodos HTTP, representaciones.

**41. Que es Swagger/OpenAPI?**
Especificacion para documentar APIs REST. SpringDoc genera la documentacion automaticamente.

**42. Que es el patron Repository?**
Abstraccion que encapsula la logica de acceso a datos.

**43. Que es SOLID?**
5 principios de diseno: Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion.

**44. Que es DRY?**
Don't Repeat Yourself: cada pieza de conocimiento debe tener una unica representacion.

**45. Que es un code smell?**
Indicador de un problema de diseno: metodos largos, clases grandes, codigo duplicado.

**46. Que es CI/CD?**
Continuous Integration / Continuous Delivery: automatizar build, test y deploy.

**47. Que es Docker basicamente?**
Plataforma de contenedores que empaqueta aplicaciones con sus dependencias.

**48. Que es Git rebase vs merge?**
Merge crea un commit de merge. Rebase reescribe el historial aplicando commits encima.

**49. Que es un microservicio?**
Servicio pequeno, independiente, que se despliega y escala de forma autonoma.

**50. Que es un API Gateway?**
Punto de entrada unico que rutea requests a los microservicios apropiados.

## Errores Comunes en Entrevistas Semi-Senior

1. **No saber la diferencia entre map y flatMap**
2. **No conocer cuando usar parallel streams** (casi nunca)
3. **No poder explicar synchronized y volatile**
4. **No conocer al menos 3 patrones de diseno**
5. **No saber que es el problema N+1 en JPA**
6. **No poder escribir un test con Mockito**
7. **Confundir @Mock con @Spy**
8. **No conocer los codigos HTTP principales**

---

> Nivel Semi-Senior: Se espera que puedas explicar Y implementar estos conceptos.
