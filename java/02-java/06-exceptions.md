# 06 - Excepciones en Java

## Explicacion Teorica

Las excepciones en Java son eventos que interrumpen el flujo normal de ejecucion de un programa. Java utiliza un modelo de manejo de excepciones basado en objetos que permite separar el codigo de manejo de errores del codigo de logica de negocio.

```mermaid
graph TD
    subgraph "Jerarquia de Excepciones"
        T[Throwable]
        T --> Er[Error]
        T --> Ex[Exception]
        Er --> OOM[OutOfMemoryError]
        Er --> SOF[StackOverflowError]
        Ex --> RE[RuntimeException]
        Ex --> CE[Checked Exceptions]
        RE --> NPE[NullPointerException]
        RE --> IAE[IllegalArgumentException]
        RE --> ISE[IllegalStateException]
        RE --> CCE[ClassCastException]
        RE --> IOB[IndexOutOfBoundsException]
        CE --> IOE[IOException]
        CE --> SQLE[SQLException]
        CE --> FNFE[FileNotFoundException]
    end

    style Er fill:#f44336,color:#fff
    style RE fill:#FF9800,color:#fff
    style CE fill:#2196F3,color:#fff
```

## Checked vs Unchecked

| Aspecto | Checked | Unchecked |
|---------|---------|-----------|
| Hereda de | Exception | RuntimeException |
| Compilador obliga a manejar | Si | No |
| Uso tipico | Errores recuperables | Errores de programacion |
| Ejemplo | IOException, SQLException | NullPointerException, IllegalArgumentException |
| En Spring Boot | Poco comunes | Preferidas |

## Cuando Utilizarlo

- Cuando una operacion puede fallar por causas externas (I/O, red, BD)
- Para validar precondiciones en metodos publicos
- Para senalar estados invalidos en logica de negocio
- Para comunicar errores entre capas de la aplicacion

## Cuando NO Utilizarlo

- Para control de flujo normal (usar Optional, condicionales)
- Para validaciones que pueden hacerse con `if`
- Excepciones checked para errores de programacion
- Lanzar `Exception` o `Throwable` genericos

## Sintaxis Basica

```java
// try-catch-finally clasico
try {
    String contenido = Files.readString(Path.of("archivo.txt"));
    procesarContenido(contenido);
} catch (FileNotFoundException e) {
    log.warn("Archivo no encontrado: {}", e.getMessage());
} catch (IOException e) {
    log.error("Error de I/O", e);
} finally {
    // Siempre se ejecuta (con o sin excepcion)
    limpiarRecursos();
}

// Multi-catch (Java 7+)
try {
    metodoRiesgoso();
} catch (IOException | SQLException e) {
    log.error("Error externo: {}", e.getMessage());
}

// try-with-resources (Java 7+) - PREFERIDO
try (var reader = new BufferedReader(new FileReader("data.csv"));
     var writer = new BufferedWriter(new FileWriter("output.csv"))) {
    String linea;
    while ((linea = reader.readLine()) != null) {
        writer.write(transformar(linea));
        writer.newLine();
    }
} // Se cierran automaticamente (implementan AutoCloseable)
```

## Excepciones Personalizadas

```java
// Excepcion base del dominio
public abstract class DomainException extends RuntimeException {
    private final String code;

    protected DomainException(String code, String message) {
        super(message);
        this.code = code;
    }

    public String getCode() { return code; }
}

// Excepcion especifica de negocio
public class EntityNotFoundException extends DomainException {
    public EntityNotFoundException(String entity, Object id) {
        super("NOT_FOUND", String.format("%s con id '%s' no encontrado", entity, id));
    }
}

public class BusinessRuleException extends DomainException {
    public BusinessRuleException(String message) {
        super("BUSINESS_RULE_VIOLATION", message);
    }
}

public class InsufficientBalanceException extends DomainException {
    public InsufficientBalanceException(BigDecimal available, BigDecimal requested) {
        super("INSUFFICIENT_BALANCE",
            String.format("Balance insuficiente. Disponible: %s, Solicitado: %s",
                available, requested));
    }
}
```

## Manejo Global en Spring Boot

```java
// Global Exception Handler - PATRON RECOMENDADO
@RestControllerAdvice
public class GlobalExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    // Entidad no encontrada -> 404
    @ExceptionHandler(EntityNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ErrorResponse handleNotFound(EntityNotFoundException ex) {
        return new ErrorResponse(ex.getCode(), ex.getMessage());
    }

    // Violacion de regla de negocio -> 422
    @ExceptionHandler(BusinessRuleException.class)
    @ResponseStatus(HttpStatus.UNPROCESSABLE_ENTITY)
    public ErrorResponse handleBusinessRule(BusinessRuleException ex) {
        return new ErrorResponse(ex.getCode(), ex.getMessage());
    }

    // Validacion de @Valid -> 400
    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ErrorResponse handleValidation(MethodArgumentNotValidException ex) {
        Map<String, String> errors = ex.getBindingResult()
            .getFieldErrors()
            .stream()
            .collect(Collectors.toMap(
                FieldError::getField,
                fe -> fe.getDefaultMessage() != null ? fe.getDefaultMessage() : "Invalid",
                (a, b) -> a
            ));
        return new ErrorResponse("VALIDATION_ERROR", "Error de validacion", errors);
    }

    // Error inesperado -> 500
    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public ErrorResponse handleGeneral(Exception ex) {
        log.error("Error inesperado", ex);
        return new ErrorResponse("INTERNAL_ERROR", "Error interno del servidor");
    }
}

// DTO de respuesta de error estandar
public record ErrorResponse(
    String code,
    String message,
    Map<String, String> details,
    Instant timestamp
) {
    public ErrorResponse(String code, String message) {
        this(code, message, Map.of(), Instant.now());
    }

    public ErrorResponse(String code, String message, Map<String, String> details) {
        this(code, message, details, Instant.now());
    }
}
```

## Ejemplo Empresarial - Servicio con Manejo de Excepciones

```java
@Service
@Transactional(readOnly = true)
public class TransferService {

    private final AccountRepository accountRepository;
    private final TransferRepository transferRepository;

    public TransferService(AccountRepository accountRepository,
                          TransferRepository transferRepository) {
        this.accountRepository = accountRepository;
        this.transferRepository = transferRepository;
    }

    @Transactional
    public TransferResponse transfer(TransferRequest request) {
        // Validar que las cuentas existen
        Account origin = accountRepository.findById(request.originId())
            .orElseThrow(() -> new EntityNotFoundException("Account", request.originId()));

        Account destination = accountRepository.findById(request.destinationId())
            .orElseThrow(() -> new EntityNotFoundException("Account", request.destinationId()));

        // Validar regla de negocio
        if (origin.getBalance().compareTo(request.amount()) < 0) {
            throw new InsufficientBalanceException(origin.getBalance(), request.amount());
        }

        if (origin.getId().equals(destination.getId())) {
            throw new BusinessRuleException("No se puede transferir a la misma cuenta");
        }

        // Ejecutar transferencia
        origin.debit(request.amount());
        destination.credit(request.amount());

        Transfer transfer = Transfer.create(origin, destination, request.amount());
        transferRepository.save(transfer);

        return TransferResponse.from(transfer);
    }
}
```

## Anti-patrones

```java
// MAL: Catch generico que oculta errores
try {
    // ... logica compleja
} catch (Exception e) {
    // Se pierde toda la informacion del error
}

// MAL: Usar excepciones para control de flujo
try {
    int value = Integer.parseInt(input);
} catch (NumberFormatException e) {
    value = defaultValue; // Mejor usar metodos de validacion
}

// MAL: Relanzar sin contexto
catch (SQLException e) {
    throw new RuntimeException(e); // Pierde el contexto de negocio
}

// MAL: Log + throw (duplica el registro)
catch (IOException e) {
    log.error("Error", e);
    throw e; // El handler global ya lo va a loggear
}

// MAL: Retornar null en vez de lanzar excepcion
public User findUser(Long id) {
    User user = repository.findById(id).orElse(null);
    return user; // El llamador debe recordar verificar null
}
```

## Buenas Practicas

```java
// BIEN: Excepciones especificas con contexto
throw new EntityNotFoundException("User", userId);

// BIEN: Usar Optional en vez de null
public Optional<User> findByEmail(String email) {
    return repository.findByEmail(email);
}

// BIEN: Fail fast - validar al inicio
public void processOrder(Order order) {
    Objects.requireNonNull(order, "Order no puede ser null");
    if (order.getItems().isEmpty()) {
        throw new BusinessRuleException("Order debe tener al menos un item");
    }
    // ... logica
}

// BIEN: try-with-resources para cualquier AutoCloseable
try (var connection = dataSource.getConnection();
     var statement = connection.prepareStatement(sql)) {
    // ...
}

// BIEN: Preservar la causa original
catch (SQLException e) {
    throw new DataAccessException("Error al guardar usuario: " + user.getId(), e);
}
```

## Comparacion: Estrategias de Manejo

| Estrategia | Uso | Ejemplo |
|------------|-----|---------|
| Lanzar excepcion | Error irrecuperable en el contexto actual | `throw new NotFoundException(...)` |
| Optional | Ausencia de valor es un caso valido | `findByEmail()` retorna `Optional<User>` |
| Either/Result | Multiples tipos de error esperados | Librerias funcionales (vavr) |
| Default value | Error tiene un fallback logico | Cache miss -> consultar BD |
| Retry | Error transitorio (red, timeout) | Spring Retry, Resilience4j |

## Checklist

- [ ] Usar excepciones unchecked (RuntimeException) para errores de negocio
- [ ] Crear jerarquia de excepciones del dominio
- [ ] Implementar @RestControllerAdvice para manejo global
- [ ] Usar try-with-resources para todos los recursos
- [ ] Incluir contexto relevante en el mensaje de excepcion
- [ ] No usar excepciones para control de flujo
- [ ] No hacer catch(Exception) sin justificacion
- [ ] No loggear Y relanzar la misma excepcion
- [ ] Preservar la causa original al re-wrappear
- [ ] Usar Optional para ausencia de valores esperada

## Links Oficiales

- [Java Exception Handling](https://docs.oracle.com/javase/tutorial/essential/exceptions/)
- [Spring @ControllerAdvice](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-advice.html)
- [RFC 7807 - Problem Details](https://www.rfc-editor.org/rfc/rfc7807)

## Ejercicios

1. Crear una jerarquia de excepciones para un sistema de e-commerce
2. Implementar un GlobalExceptionHandler que retorne respuestas RFC 7807
3. Refactorizar un servicio que usa null/codigos de error a excepciones
4. Implementar retry con exponential backoff para errores transitorios

## Errores Tipicos en Entrevistas

1. **No saber la diferencia entre Error y Exception** - Error es irrecuperable (OOM), Exception es manejable
2. **Decir que siempre hay que usar checked exceptions** - En aplicaciones modernas/Spring Boot se prefieren unchecked
3. **No mencionar try-with-resources** - Es la forma correcta desde Java 7
4. **No conocer @RestControllerAdvice** - Es el patron estandar en Spring Boot
5. **Confundir finally con finalize** - finally es del try-catch, finalize esta deprecated desde Java 9
