# CompletableFuture en Java

## Explicación Teórica

`CompletableFuture<T>` es la implementación de Java para programación asíncrona basada en promesas. Introducido en Java 8 y mejorado en versiones posteriores, permite encadenar operaciones asíncronas de forma declarativa, similar a las Promises de JavaScript.

```mermaid
graph LR
    A["supplyAsync()"] --> B["thenApply()"]
    B --> C["thenCompose()"]
    C --> D["thenAccept()"]
    D --> E["Resultado"]

    F["supplyAsync()"] --> G["thenCombine()"]
    G --> E
```

---

## Creación de CompletableFuture

```java
// 1. Crear con valor conocido
CompletableFuture<String> completado = CompletableFuture.completedFuture("Hola");

// 2. Ejecutar sin retorno (Runnable)
CompletableFuture<Void> sinRetorno = CompletableFuture.runAsync(() -> {
    System.out.println("Ejecutando en: " + Thread.currentThread().getName());
});

// 3. Ejecutar con retorno (Supplier)
CompletableFuture<String> conRetorno = CompletableFuture.supplyAsync(() -> {
    return obtenerDatosDeAPI();
});

// 4. Con Executor personalizado
ExecutorService executor = Executors.newFixedThreadPool(4);
CompletableFuture<String> conExecutor = CompletableFuture.supplyAsync(
    () -> obtenerDatos(), executor
);
```

---

## Encadenamiento de Operaciones

### thenApply / thenAccept / thenRun

```java
CompletableFuture<String> resultado = CompletableFuture
    .supplyAsync(() -> "Juan")
    // thenApply: transforma el valor (como map)
    .thenApply(nombre -> "Hola, " + nombre)
    // thenApply encadenado
    .thenApply(String::toUpperCase);

System.out.println(resultado.get()); // HOLA, JUAN

// thenAccept: consume el valor sin retornar
CompletableFuture.supplyAsync(() -> obtenerUsuario())
    .thenAccept(usuario -> System.out.println("Usuario: " + usuario));

// thenRun: ejecuta acción sin acceso al valor
CompletableFuture.supplyAsync(() -> guardarEnBD())
    .thenRun(() -> System.out.println("Guardado completado"));
```

### thenCompose (flatMap)

```java
// Cuando una operación retorna otro CompletableFuture
// ❌ Sin thenCompose: CompletableFuture<CompletableFuture<String>>
// ✅ Con thenCompose: CompletableFuture<String>

CompletableFuture<String> resultado = obtenerUsuarioAsync(1L)
    .thenCompose(usuario -> obtenerEmailAsync(usuario.getId()))
    .thenCompose(email -> enviarNotificacionAsync(email));

// Equivalente a flatMap en Streams/Optional
```

### thenCombine (combinar dos futures)

```java
CompletableFuture<String> nombre = CompletableFuture.supplyAsync(() -> "Juan");
CompletableFuture<Integer> edad = CompletableFuture.supplyAsync(() -> 30);

CompletableFuture<String> combinado = nombre.thenCombine(edad,
    (n, e) -> n + " tiene " + e + " años"
);
System.out.println(combinado.get()); // Juan tiene 30 años
```

---

## Manejo de Errores

```java
CompletableFuture<String> resultado = CompletableFuture
    .supplyAsync(() -> {
        if (true) throw new RuntimeException("Error de red");
        return "datos";
    })
    // exceptionally: maneja errores (como catch)
    .exceptionally(ex -> {
        System.err.println("Error: " + ex.getMessage());
        return "valor por defecto";
    });

// handle: maneja tanto éxito como error
CompletableFuture<String> conHandle = CompletableFuture
    .supplyAsync(() -> obtenerDatos())
    .handle((resultado2, error) -> {
        if (error != null) {
            return "fallback";
        }
        return resultado2.toUpperCase();
    });

// whenComplete: ejecuta acción pero NO transforma el resultado
CompletableFuture<String> conWhenComplete = CompletableFuture
    .supplyAsync(() -> "datos")
    .whenComplete((res, err) -> {
        if (err != null) log.error("Falló", err);
        else log.info("Éxito: {}", res);
    });
```

---

## Combinación de Múltiples Futures

```java
// allOf: esperar a que TODOS terminen
CompletableFuture<String> f1 = CompletableFuture.supplyAsync(() -> obtenerUsuarios());
CompletableFuture<String> f2 = CompletableFuture.supplyAsync(() -> obtenerProductos());
CompletableFuture<String> f3 = CompletableFuture.supplyAsync(() -> obtenerPedidos());

CompletableFuture<Void> todos = CompletableFuture.allOf(f1, f2, f3);
todos.thenRun(() -> {
    String usuarios = f1.join();   // join() no lanza checked exception
    String productos = f2.join();
    String pedidos = f3.join();
});

// anyOf: obtener el PRIMERO que termine
CompletableFuture<Object> primero = CompletableFuture.anyOf(f1, f2, f3);
primero.thenAccept(resultado -> System.out.println("Primero: " + resultado));

// Patrón útil: recopilar resultados de allOf
List<CompletableFuture<String>> futures = ids.stream()
    .map(id -> CompletableFuture.supplyAsync(() -> obtenerPorId(id)))
    .toList();

CompletableFuture<List<String>> todosLosResultados = CompletableFuture
    .allOf(futures.toArray(new CompletableFuture[0]))
    .thenApply(v -> futures.stream()
        .map(CompletableFuture::join)
        .toList());
```

---

## Variantes Async

```java
// Las variantes *Async ejecutan en otro hilo del ForkJoinPool
CompletableFuture<String> resultado = CompletableFuture
    .supplyAsync(() -> "dato")
    .thenApplyAsync(s -> s.toUpperCase())       // otro hilo
    .thenAcceptAsync(System.out::println);       // otro hilo

// Con executor personalizado
.thenApplyAsync(s -> procesar(s), miExecutor);
```

| Método | Hilo de ejecución |
|--------|-------------------|
| `thenApply` | Mismo hilo que completó el future anterior |
| `thenApplyAsync` | ForkJoinPool.commonPool() u otro executor |
| `thenApplyAsync(fn, exec)` | Executor especificado |

---

## Ejemplo Empresarial

```java
@Service
@RequiredArgsConstructor
public class DashboardService {

    private final UsuarioClient usuarioClient;
    private final PedidoClient pedidoClient;
    private final NotificacionClient notificacionClient;
    private final Executor asyncExecutor;

    public CompletableFuture<DashboardDTO> obtenerDashboard(Long usuarioId) {
        CompletableFuture<UsuarioDTO> usuario = CompletableFuture
            .supplyAsync(() -> usuarioClient.obtenerPorId(usuarioId), asyncExecutor);

        CompletableFuture<List<PedidoDTO>> pedidos = CompletableFuture
            .supplyAsync(() -> pedidoClient.obtenerPorUsuario(usuarioId), asyncExecutor);

        CompletableFuture<Integer> notificaciones = CompletableFuture
            .supplyAsync(() -> notificacionClient.contarNoLeidas(usuarioId), asyncExecutor);

        return CompletableFuture.allOf(usuario, pedidos, notificaciones)
            .thenApply(v -> DashboardDTO.builder()
                .usuario(usuario.join())
                .pedidosRecientes(pedidos.join())
                .notificacionesPendientes(notificaciones.join())
                .build())
            .exceptionally(ex -> {
                log.error("Error cargando dashboard para usuario {}", usuarioId, ex);
                throw new ServiceException("No se pudo cargar el dashboard", ex);
            });
    }
}

// Controller
@RestController
@RequestMapping("/api/dashboard")
@RequiredArgsConstructor
public class DashboardController {

    private final DashboardService dashboardService;

    @GetMapping("/{usuarioId}")
    public CompletableFuture<ResponseEntity<DashboardDTO>> obtenerDashboard(
            @PathVariable Long usuarioId) {
        return dashboardService.obtenerDashboard(usuarioId)
            .thenApply(ResponseEntity::ok);
    }
}
```

---

## Timeouts (Java 9+)

```java
CompletableFuture<String> conTimeout = CompletableFuture
    .supplyAsync(() -> operacionLenta())
    .orTimeout(5, TimeUnit.SECONDS)          // lanza TimeoutException
    .exceptionally(ex -> "timeout fallback");

CompletableFuture<String> conDefault = CompletableFuture
    .supplyAsync(() -> operacionLenta())
    .completeOnTimeout("valor default", 3, TimeUnit.SECONDS); // retorna default
```

---

## CompletableFuture vs Virtual Threads (Java 21)

| Aspecto | CompletableFuture | Virtual Threads |
|---------|-------------------|-----------------|
| Complejidad | Alta (callbacks) | Baja (secuencial) |
| Legibilidad | Encadenamientos largos | Código lineal |
| Debugging | Difícil (stack traces) | Fácil |
| Uso ideal | Composición compleja | I/O blocking simple |

```java
// CompletableFuture (complejo)
CompletableFuture.supplyAsync(() -> obtenerUsuario(id))
    .thenCompose(u -> obtenerPedidos(u.getId()))
    .thenApply(this::mapear);

// Virtual Threads (simple, Java 21+)
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    var usuario = executor.submit(() -> obtenerUsuario(id));
    var pedidos = executor.submit(() -> obtenerPedidos(id));
    return mapear(usuario.get(), pedidos.get());
}
```

---

## Errores Comunes

1. **No manejar excepciones** → El future falla silenciosamente
2. **Usar `get()` sin timeout** → Bloqueo indefinido, usar `get(5, SECONDS)` o `join()`
3. **Bloquear el ForkJoinPool** → Operaciones pesadas en pool compartido
4. **No usar executor personalizado** → El commonPool tiene hilos limitados
5. **Encadenamiento excesivo** → Código difícil de leer, considerar Virtual Threads

---

## Buenas Prácticas

- Usar executor personalizado para operaciones de I/O
- Siempre manejar errores con `exceptionally` o `handle`
- Usar `join()` en vez de `get()` cuando no necesitas checked exceptions
- Usar timeouts para evitar bloqueos indefinidos
- Considerar Virtual Threads (Java 21+) para casos simples
- Usar `allOf` para paralelizar llamadas independientes

---

## Checklist Final

- [ ] Sé crear CompletableFuture (supplyAsync, runAsync)
- [ ] Conozco thenApply vs thenCompose vs thenCombine
- [ ] Manejo errores con exceptionally/handle
- [ ] Uso allOf/anyOf para múltiples futures
- [ ] Conozco las variantes Async y cuándo usarlas
- [ ] Aplico timeouts para operaciones de red

---

## Links Oficiales

- [CompletableFuture API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html)
- [Guide to CompletableFuture](https://www.baeldung.com/java-completablefuture)

---

## Errores Típicos en Entrevistas

1. **No saber la diferencia entre thenApply y thenCompose** → thenApply es map, thenCompose es flatMap
2. **No conocer allOf/anyOf** → Patrones esenciales de composición
3. **No saber manejar errores** → exceptionally, handle, whenComplete
4. **No saber cuándo usar CompletableFuture vs Virtual Threads** → Virtual Threads para I/O simple, CF para composición compleja

---

[← Anterior: Executor Service](./03-executor-service.md) | [Siguiente: Virtual Threads →](./05-virtual-threads.md)
