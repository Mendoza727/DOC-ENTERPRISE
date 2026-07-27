# 07 - Optional en Java

## ¿Qué es Optional?

`Optional<T>` es un contenedor que puede o no contener un valor no nulo. Fue introducido en Java 8 como una forma de expresar **explícitamente** en el tipo de retorno que un valor puede estar ausente, evitando así los infames `NullPointerException`.

```java
// Sin Optional: el null está oculto, el llamador puede olvidar verificar
public Producto buscarPorId(Long id) {
    // Puede retornar null si no existe
    return almacen.get(id); // ¿Es null un producto válido o un "no encontrado"?
}

// Con Optional: la ausencia es explícita en la firma
public Optional<Producto> buscarPorId(Long id) {
    return Optional.ofNullable(almacen.get(id));
}

// El llamador SABE que debe manejar la ausencia
Optional<Producto> producto = servicio.buscarPorId(42L);
producto.ifPresentOrElse(
    p -> System.out.println("Encontrado: " + p.nombre()),
    () -> System.out.println("Producto no encontrado")
);
```

### Diagrama conceptual

```mermaid
flowchart TD
    A[Optional] --> B{¿Tiene valor?}
    B -->|Sí| C["Optional.of(valor)<br/>Contiene valor no null"]
    B -->|No| D["Optional.empty()<br/>Vacío, sin valor"]

    E["Optional.ofNullable(x)"] --> F{¿x es null?}
    F -->|Sí| D
    F -->|No| C
```

## Creación de Optionals

### Optional.of()

Crea un Optional con un valor **que NO puede ser null**. Lanza `NullPointerException` si el valor es null.

```java
// Uso correcto: cuando SABES que el valor no es null
Optional<String> opt = Optional.of("Hola");

// INCORRECTO: lanza NullPointerException
// Optional<String> opt = Optional.of(null); // NullPointerException!
```

### Optional.ofNullable()

Crea un Optional que puede contener un valor o estar vacío. Es la forma más **segura** de crear un Optional.

```java
// Si el valor es null, retorna Optional.empty()
// Si no es null, retorna Optional con el valor
String valor = obtenerValorQuePuedeSerNull();
Optional<String> opt = Optional.ofNullable(valor);

// Ejemplo empresarial: resultado de búsqueda en BD
public Optional<Usuario> buscarPorEmail(String email) {
    Usuario usuario = entityManager.find(Usuario.class, email);
    return Optional.ofNullable(usuario); // Seguro si usuario es null
}
```

### Optional.empty()

Crea un Optional vacío explícitamente.

```java
// Optional vacío
Optional<String> vacio = Optional.empty();

// Uso en validaciones
public Optional<Descuento> calcularDescuento(Pedido pedido) {
    if (pedido.total().compareTo(BigDecimal.valueOf(100)) < 0) {
        return Optional.empty(); // Sin descuento
    }
    return Optional.of(new Descuento(10, "10% por compra mayor a $100"));
}
```

### Tabla de creación

| Método | Valor null | Valor no null | Cuándo usar |
|--------|-----------|---------------|-------------|
| `Optional.of(val)` | NullPointerException | Optional con valor | Cuando SABES que no es null |
| `Optional.ofNullable(val)` | Optional.empty() | Optional con valor | Cuando el valor PUEDE ser null |
| `Optional.empty()` | N/A | N/A | Cuando explícitamente no hay valor |

## Métodos de Consulta

```java
Optional<String> opt = Optional.of("Hola");
Optional<String> vacio = Optional.empty();

// isPresent(): ¿tiene valor?
opt.isPresent();   // true
vacio.isPresent(); // false

// isEmpty(): ¿está vacío? (Java 11+)
opt.isEmpty();     // false
vacio.isEmpty();   // true

// get(): obtener el valor (EVITAR - puede lanzar NoSuchElementException)
String valor = opt.get();    // "Hola"
// String nada = vacio.get(); // NoSuchElementException!
```

## Métodos de Consumo

### ifPresent() e ifPresentOrElse()

```java
// ifPresent: ejecuta acción solo si hay valor
Optional<Usuario> usuario = servicio.buscarPorId(id);
usuario.ifPresent(u -> enviarEmail(u.email(), "Bienvenido"));

// ifPresentOrElse (Java 9+): ejecuta una acción si hay valor, otra si no
usuario.ifPresentOrElse(
    u -> System.out.println("Usuario: " + u.nombre()),
    () -> System.out.println("Usuario no encontrado")
);
```

## Métodos de Transformación

### map()

Transforma el valor dentro del Optional. Si el Optional está vacío, retorna `Optional.empty()` sin ejecutar la función.

```java
// Transformar el contenido
Optional<String> nombre = Optional.of("  Ana García  ")
    .map(String::trim)
    .map(String::toUpperCase);
// Optional["ANA GARCÍA"]

// Si está vacío, map no hace nada
Optional<String> vacio = Optional.<String>empty()
    .map(String::toUpperCase);
// Optional.empty()

// Ejemplo empresarial: obtener el email del usuario
String email = servicio.buscarPorId(id)      // Optional<Usuario>
    .map(Usuario::email)                      // Optional<String>
    .map(String::toLowerCase)                 // Optional<String>
    .orElse("no-reply@empresa.com");          // String
```

### flatMap()

Similar a `map()`, pero la función ya retorna un `Optional`. Evita el `Optional<Optional<T>>` anidado.

```java
// Problema con map cuando la función retorna Optional:
Optional<Optional<String>> anidado = servicio.buscarPorId(id)
    .map(usuario -> usuario.getTelefono()); // getTelefono() retorna Optional<String>
// Resultado: Optional<Optional<String>> - ¡anidado!

// Solución con flatMap:
Optional<String> telefono = servicio.buscarPorId(id)
    .flatMap(Usuario::getTelefono); // Aplana el Optional anidado
// Resultado: Optional<String> - plano

// Encadenar múltiples flatMaps
Optional<String> ciudad = servicio.buscarPorId(id)        // Optional<Usuario>
    .flatMap(Usuario::getDireccion)                        // Optional<Direccion>
    .flatMap(Direccion::getCiudad)                          // Optional<String>
    .map(String::toUpperCase);                              // Optional<String>
```

### Diagrama: map vs flatMap

```mermaid
flowchart TD
    subgraph map_problem ["map() con función que retorna Optional"]
        A1["Optional&lt;Usuario&gt;"] -->|".map(u -> u.getTelefono())"| B1["Optional&lt;Optional&lt;String&gt;&gt;<br/>Anidado!"]
    end

    subgraph flatMap_solution ["flatMap() aplana"]
        A2["Optional&lt;Usuario&gt;"] -->|".flatMap(Usuario::getTelefono)"| B2["Optional&lt;String&gt;<br/>Plano"]
    end
```

## Métodos de Valor por Defecto

### orElse()

Retorna el valor si está presente, o un valor por defecto si está vacío.

```java
// Valor por defecto simple
String nombre = Optional.<String>empty()
    .orElse("Desconocido");
// "Desconocido"

// CUIDADO: orElse SIEMPRE evalúa el argumento, incluso si hay valor
String nombre = Optional.of("Ana")
    .orElse(generarNombrePorDefecto()); // generarNombrePorDefecto() SE EJECUTA
// "Ana" (pero generarNombrePorDefecto fue invocado innecesariamente)
```

### orElseGet()

Retorna el valor si está presente, o ejecuta un `Supplier` para obtener el valor por defecto. El supplier solo se ejecuta si el Optional está vacío.

```java
// El Supplier solo se ejecuta si el Optional está vacío
String nombre = Optional.of("Ana")
    .orElseGet(() -> generarNombrePorDefecto()); // NO se ejecuta
// "Ana"

String nombre = Optional.<String>empty()
    .orElseGet(() -> generarNombrePorDefecto()); // SÍ se ejecuta
// resultado de generarNombrePorDefecto()
```

### orElseThrow()

Lanza una excepción si el Optional está vacío.

```java
// Con excepción por defecto (NoSuchElementException)
String nombre = Optional.<String>empty()
    .orElseThrow(); // NoSuchElementException

// Con excepción personalizada
Producto producto = servicio.buscarPorId(id)
    .orElseThrow(() -> new ProductoNoEncontradoException(
        "Producto con ID " + id + " no existe"
    ));

// Ejemplo empresarial: validación en servicio
public Pedido procesarPedido(Long pedidoId) {
    Pedido pedido = repositorio.buscarPorId(pedidoId)
        .orElseThrow(() -> new RecursoNoEncontradoException("Pedido", pedidoId));

    Cliente cliente = pedido.getCliente()
        .orElseThrow(() -> new EstadoInvalidoException(
            "Pedido " + pedidoId + " no tiene cliente asociado"
        ));

    return pedido;
}
```

### or() (Java 9+)

Retorna el Optional original si tiene valor, o ejecuta un Supplier que retorna otro Optional.

```java
// Intentar múltiples fuentes
Optional<Usuario> usuario = buscarEnCache(id)       // Optional<Usuario>
    .or(() -> buscarEnBaseDatos(id))                 // Si no está en cache, buscar en BD
    .or(() -> buscarEnServicioExterno(id));           // Si no está en BD, servicio externo

// Ejemplo empresarial: fallback de configuración
String valor = buscarEnProperties("db.url")
    .or(() -> buscarEnVariablesEntorno("DB_URL"))
    .or(() -> buscarEnArchivoConfig("database.url"))
    .orElse("jdbc:h2:mem:default");
```

### Tabla comparativa de métodos de valor por defecto

| Método | Retorna | Evaluación del default | Cuándo usar |
|--------|---------|----------------------|-------------|
| `orElse(T)` | `T` | Siempre (eager) | Valor por defecto simple/barato |
| `orElseGet(Supplier<T>)` | `T` | Solo si vacío (lazy) | Default costoso de calcular |
| `orElseThrow()` | `T` | N/A (lanza excepción) | Cuando la ausencia es un error |
| `orElseThrow(Supplier)` | `T` | Solo si vacío | Error personalizado |
| `or(Supplier<Optional>)` | `Optional<T>` | Solo si vacío | Cadena de fallbacks |

## stream() (Java 9+)

Convierte el Optional en un Stream de 0 o 1 elemento. Útil para integrar Optional con Stream API.

```java
// Optional con valor -> Stream de 1 elemento
Stream<String> s = Optional.of("hola").stream(); // Stream con "hola"

// Optional vacío -> Stream vacío
Stream<String> s = Optional.<String>empty().stream(); // Stream vacío

// Uso real: filtrar Optionals vacíos de una lista
List<Optional<String>> optionals = List.of(
    Optional.of("Ana"),
    Optional.empty(),
    Optional.of("Carlos"),
    Optional.empty(),
    Optional.of("Elena")
);

// Antes de Java 9
List<String> nombres = optionals.stream()
    .filter(Optional::isPresent)
    .map(Optional::get)
    .toList(); // [Ana, Carlos, Elena]

// Con Java 9+ stream()
List<String> nombres = optionals.stream()
    .flatMap(Optional::stream) // Convierte cada Optional en Stream de 0 o 1
    .toList(); // [Ana, Carlos, Elena]
```

## Ejemplo Empresarial Completo: Servicio de Usuarios

```java
/**
 * Servicio que demuestra el uso correcto de Optional en una
 * aplicación empresarial Java 21.
 */
public class UsuarioService {

    record Usuario(Long id, String nombre, String email,
                   Optional<String> telefono, Optional<Direccion> direccion) {}

    record Direccion(String calle, String ciudad, Optional<String> codigoPostal) {}

    record PerfilPublico(String nombre, String email, String ubicacion) {}

    private final UsuarioRepository repository;

    public UsuarioService(UsuarioRepository repository) {
        this.repository = repository;
    }

    /**
     * Busca un usuario y lo transforma a perfil público.
     * Demuestra encadenamiento de map/flatMap/orElse.
     */
    public PerfilPublico obtenerPerfilPublico(Long id) {
        return repository.findById(id)
            .map(usuario -> new PerfilPublico(
                usuario.nombre(),
                ofuscarEmail(usuario.email()),
                usuario.direccion()
                    .map(Direccion::ciudad)
                    .orElse("No especificada")
            ))
            .orElseThrow(() -> new UsuarioNoEncontradoException(id));
    }

    /**
     * Obtiene el código postal del usuario, con múltiples niveles de Optional.
     */
    public String obtenerCodigoPostal(Long id) {
        return repository.findById(id)           // Optional<Usuario>
            .flatMap(Usuario::direccion)           // Optional<Direccion>
            .flatMap(Direccion::codigoPostal)      // Optional<String>
            .orElse("N/A");
    }

    /**
     * Busca un usuario en múltiples fuentes con fallback.
     */
    public Optional<Usuario> buscarUsuario(String email) {
        return buscarEnCache(email)
            .or(() -> buscarEnBD(email))
            .or(() -> buscarEnLDAP(email));
    }

    /**
     * Envía notificación solo si el usuario tiene teléfono.
     */
    public void notificarPorSMS(Long id, String mensaje) {
        repository.findById(id)
            .flatMap(Usuario::telefono)
            .ifPresentOrElse(
                tel -> smsService.enviar(tel, mensaje),
                () -> log.warn("Usuario {} no tiene teléfono registrado", id)
            );
    }

    /**
     * Obtiene emails de todos los usuarios que tienen dirección.
     * Usa Optional.stream() para filtrar elegantemente.
     */
    public List<String> emailsConDireccion() {
        return repository.findAll().stream()
            .filter(u -> u.direccion().isPresent())
            .map(Usuario::email)
            .toList();
    }

    /**
     * Construir resumen de contacto con Optional.
     */
    public String resumenContacto(Long id) {
        return repository.findById(id)
            .map(u -> {
                StringBuilder sb = new StringBuilder();
                sb.append("Nombre: ").append(u.nombre());
                sb.append(", Email: ").append(u.email());
                u.telefono().ifPresent(t -> sb.append(", Tel: ").append(t));
                u.direccion().ifPresent(d -> {
                    sb.append(", Ciudad: ").append(d.ciudad());
                    d.codigoPostal().ifPresent(cp -> sb.append(" (").append(cp).append(")"));
                });
                return sb.toString();
            })
            .orElse("Usuario no encontrado");
    }

    private String ofuscarEmail(String email) {
        int at = email.indexOf('@');
        return email.charAt(0) + "***" + email.substring(at);
    }
}
```

## Cuándo Usar Optional

### Usar cuando:
- **Tipo de retorno** de métodos que pueden no tener resultado
- **Campos opcionales** en records/DTOs (con moderación)
- **Encadenar** operaciones sobre valores que pueden ser null
- Expresar **explícitamente** que un valor puede estar ausente

### No usar cuando:
- **Parámetros de métodos**: mejor usar overloading o valores por defecto
- **Campos de clases/entities**: usar null directamente (Optional no es Serializable)
- **Colecciones**: retornar colección vacía en vez de `Optional<List<T>>`
- **Tipos primitivos**: usar `OptionalInt`, `OptionalLong`, `OptionalDouble`
- **Como reemplazo universal de null**: Optional tiene overhead

```java
// MAL: Optional como parámetro
public void procesarPedido(Optional<Descuento> descuento) { ... }

// BIEN: overloading o parámetro nullable con documentación
public void procesarPedido() { procesarPedido(null); }
public void procesarPedido(@Nullable Descuento descuento) { ... }

// MAL: Optional de colección
public Optional<List<Producto>> buscarProductos(String categoria) { ... }

// BIEN: retornar lista vacía
public List<Producto> buscarProductos(String categoria) {
    // Retorna List.of() si no hay resultados
}

// MAL: Optional en campo de Entity JPA
@Entity
public class Producto {
    private Optional<String> descripcion; // NO - no es Serializable
}

// BIEN: null en campo, Optional en getter
@Entity
public class Producto {
    private String descripcion; // null si no tiene

    public Optional<String> getDescripcion() {
        return Optional.ofNullable(descripcion);
    }
}
```

## Errores Comunes

### 1. Usar get() sin verificar
```java
// MAL: NoSuchElementException si está vacío
String valor = optional.get();

// BIEN: usar orElse, orElseThrow, o ifPresent
String valor = optional.orElse("default");
String valor = optional.orElseThrow(() -> new MiException("No encontrado"));
```

### 2. Usar isPresent + get en vez de métodos funcionales
```java
// MAL: anti-patrón "Optional como if-else"
if (optional.isPresent()) {
    String valor = optional.get();
    procesar(valor);
} else {
    usarDefault();
}

// BIEN: estilo funcional
optional.ifPresentOrElse(
    valor -> procesar(valor),
    () -> usarDefault()
);

// O con map/orElse
String resultado = optional
    .map(v -> procesar(v))
    .orElseGet(() -> usarDefault());
```

### 3. Confundir orElse con orElseGet
```java
// orElse SIEMPRE evalúa el argumento (eager)
// orElseGet solo lo evalúa si es necesario (lazy)

// MAL: operación costosa en orElse (se ejecuta SIEMPRE)
String valor = optional.orElse(consultarBaseDatos());

// BIEN: operación costosa en orElseGet (solo si es necesario)
String valor = optional.orElseGet(() -> consultarBaseDatos());
```

### 4. Crear Optional de null con of()
```java
// MAL: NullPointerException
Optional<String> opt = Optional.of(valorQuePuedeSerNull);

// BIEN: usar ofNullable
Optional<String> opt = Optional.ofNullable(valorQuePuedeSerNull);
```

### 5. Retornar null en vez de Optional.empty()
```java
// MAL: anula el propósito de Optional
public Optional<Producto> buscar(Long id) {
    if (noExiste) return null; // NUNCA retornar null de un Optional
}

// BIEN
public Optional<Producto> buscar(Long id) {
    if (noExiste) return Optional.empty();
}
```

## Buenas Prácticas

- Usa Optional **solo como tipo de retorno**, no como parámetro ni campo
- **Nunca retornes null** de un método que retorna Optional; retorna `Optional.empty()`
- Prefiere **`orElseGet`** sobre `orElse` para valores costosos de calcular
- Usa **`map`/`flatMap`** en vez de `isPresent()`+`get()`
- Para colecciones, retorna **colección vacía** en vez de `Optional<Collection>`
- Usa **`OptionalInt`/`OptionalLong`/`OptionalDouble`** para primitivos
- No envuelvas **todo** en Optional; úsalo donde realmente aporte valor semántico

## Checklist

- [ ] Sé la diferencia entre of(), ofNullable() y empty()
- [ ] Uso map() y flatMap() en vez de isPresent()+get()
- [ ] Conozco la diferencia entre orElse y orElseGet
- [ ] Sé cuándo usar orElseThrow para fallos obligatorios
- [ ] Entiendo cuándo usar y cuándo NO usar Optional
- [ ] Conozco or() y stream() de Java 9+
- [ ] No uso Optional como parámetro de método ni campo de entity

## FAQ

**P: ¿Optional añade overhead de rendimiento?**
R: Sí, crea un objeto adicional en el heap. Para código hot (ejecutado millones de veces), puede impactar. Para la mayoría del código de negocio, el impacto es despreciable.

**P: ¿Optional es Serializable?**
R: No. Por eso no se recomienda en campos de entities JPA ni en objetos serializables.

**P: ¿Puedo usar Optional con primitivos?**
R: Usa `OptionalInt`, `OptionalLong` y `OptionalDouble` para evitar autoboxing.

**P: ¿Optional reemplaza completamente a null?**
R: No. Optional es para tipos de retorno de métodos. Null sigue siendo válido para campos internos, parámetros y variables locales.

**P: ¿Cómo uso Optional con Jackson (JSON)?**
R: Jackson soporta Optional con el módulo `jackson-datatype-jdk8`. Registra `JavaTimeModule` y `Jdk8Module` en el ObjectMapper.

## Errores en Entrevistas

1. **"Optional elimina todos los NullPointerException"** - Falso. Solo los hace explícitos en tipos de retorno. `Optional.of(null)` lanza NPE.
2. **"Optional se debe usar en todos los campos"** - Falso. Solo como tipo de retorno. No es Serializable.
3. **"orElse y orElseGet son equivalentes"** - Falso. orElse evalúa siempre; orElseGet solo cuando es necesario.
4. **"Optional.get() es la forma correcta de obtener el valor"** - No recomendado. Usar orElse, orElseThrow o ifPresent.

## Links Oficiales

- [Optional Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Optional.html)
- [Using Optional - Oracle Guide](https://docs.oracle.com/en/java/javase/21/core/creating-optional-objects.html)
- [OptionalInt Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/OptionalInt.html)

## Ejercicios

1. **Básico**: Implementa un método `buscarPrimerClienteConEmail(List<Cliente>)` que retorne `Optional<Cliente>` con el primer cliente que tiene email no vacío.
2. **Intermedio**: Crea una cadena de búsqueda con `or()` que busque una configuración primero en un Map de overrides, luego en otro Map de defaults, y finalmente retorne un valor hardcoded.
3. **Avanzado**: Refactoriza un servicio que usa null checks (if/else con null) para usar Optional con map/flatMap/orElse. El servicio busca un usuario, obtiene su dirección, de la dirección obtiene el país, y del país obtiene la zona horaria. Cada paso puede fallar.

---

> **Anterior**: [06 - Streams Paralelos](./06-streams-paralelos.md) | **Volver al índice**: [README](./README.md)
