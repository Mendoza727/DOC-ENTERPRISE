# 07 - Reflection y Annotations

## Explicacion Teorica

**Reflection** es la capacidad de un programa Java para examinar y modificar su propia estructura y comportamiento en tiempo de ejecucion. Permite inspeccionar clases, metodos, campos y constructores, e incluso invocarlos dinamicamente.

**Annotations** son metadatos que se agregan al codigo fuente. No afectan directamente la ejecucion pero pueden ser procesadas en tiempo de compilacion o ejecucion para generar codigo, configurar frameworks o validar.

```mermaid
graph TD
    subgraph "Annotations en Spring Boot"
        A[@Component] --> B[Spring escanea classpath]
        B --> C[Reflection: Class.forName]
        C --> D[Inspecciona constructores]
        D --> E[Resuelve dependencias @Autowired]
        E --> F[Crea instancia via Constructor.newInstance]
        F --> G[Registra como Bean en ApplicationContext]
    end

    style A fill:#6DB33F,color:#fff
    style G fill:#6DB33F,color:#fff
```

## Cuando Utilizarlo

- Frameworks que necesitan configuracion declarativa (Spring, Hibernate, JUnit)
- Serialization/deserialization (Jackson, Gson)
- ORM que mapea objetos a tablas
- Testing frameworks (JUnit, Mockito)
- Generacion de codigo y procesamiento en compilacion

## Cuando NO Utilizarlo

- Logica de negocio comun (preferir interfaces/polimorfismo)
- Cuando el rendimiento es critico (reflection es lento)
- Para acceder a campos privados fuera de testing
- Para romper encapsulamiento sin justificacion

## Reflection API

```java
// Obtener Class object
Class<?> clazz = String.class;
Class<?> clazz2 = "hello".getClass();
Class<?> clazz3 = Class.forName("java.lang.String");

// Inspeccionar campos
Field[] fields = clazz.getDeclaredFields();
for (Field field : fields) {
    System.out.printf("Campo: %s, Tipo: %s, Modificadores: %s%n",
        field.getName(), field.getType().getSimpleName(),
        Modifier.toString(field.getModifiers()));
}

// Inspeccionar metodos
Method[] methods = clazz.getDeclaredMethods();
for (Method method : methods) {
    System.out.printf("Metodo: %s, Retorno: %s, Params: %d%n",
        method.getName(), method.getReturnType().getSimpleName(),
        method.getParameterCount());
}

// Invocar metodo dinamicamente
Method toUpperCase = String.class.getMethod("toUpperCase");
String resultado = (String) toUpperCase.invoke("hola"); // "HOLA"

// Acceder a campo privado
class Persona {
    private String nombre = "Juan";
}

Persona persona = new Persona();
Field nombreField = Persona.class.getDeclaredField("nombre");
nombreField.setAccessible(true); // Bypass del private
String nombre = (String) nombreField.get(persona); // "Juan"
nombreField.set(persona, "Carlos");

// Crear instancia dinamicamente
Constructor<?> constructor = Persona.class.getDeclaredConstructor();
Persona nuevaPersona = (Persona) constructor.newInstance();
```

## Annotations Built-in

```java
// @Override - Verifica que realmente sobreescribe un metodo del padre
@Override
public String toString() {
    return "Mi representacion";
}

// @Deprecated - Marca como obsoleto
@Deprecated(since = "2.0", forRemoval = true)
public void metodoViejo() { }

// @SuppressWarnings - Suprime warnings del compilador
@SuppressWarnings("unchecked")
List<String> lista = (List<String>) rawList;

// @FunctionalInterface - Verifica que la interfaz tiene un solo metodo abstracto
@FunctionalInterface
public interface Processor<T, R> {
    R process(T input);
}

// @SafeVarargs - Suprime warnings de varargs con generics
@SafeVarargs
public final <T> List<T> asList(T... elements) {
    return List.of(elements);
}
```

## Annotations Personalizadas

```java
// Definir una annotation personalizada
@Target(ElementType.METHOD)                    // Donde se puede usar
@Retention(RetentionPolicy.RUNTIME)           // Cuando esta disponible
@Documented                                    // Incluir en Javadoc
public @interface Auditable {
    String action() default "";
    boolean logParams() default false;
}

// Usar la annotation
@Service
public class OrderService {

    @Auditable(action = "CREATE_ORDER", logParams = true)
    public Order createOrder(OrderRequest request) {
        // ... logica
        return order;
    }
}

// Procesar con AOP en Spring
@Aspect
@Component
public class AuditAspect {

    private static final Logger log = LoggerFactory.getLogger(AuditAspect.class);

    @Around("@annotation(auditable)")
    public Object audit(ProceedingJoinPoint joinPoint, Auditable auditable) throws Throwable {
        String action = auditable.action();
        String method = joinPoint.getSignature().getName();

        log.info("AUDIT: action={}, method={}", action, method);

        if (auditable.logParams()) {
            log.info("AUDIT: params={}", Arrays.toString(joinPoint.getArgs()));
        }

        long start = System.currentTimeMillis();
        Object result = joinPoint.proceed();
        long duration = System.currentTimeMillis() - start;

        log.info("AUDIT: action={}, duration={}ms", action, duration);
        return result;
    }
}
```

## Meta-Annotations

```java
// @Target - Donde se puede usar la annotation
@Target({
    ElementType.TYPE,           // Clase, interfaz, enum, record
    ElementType.METHOD,         // Metodos
    ElementType.FIELD,          // Campos
    ElementType.PARAMETER,      // Parametros de metodo
    ElementType.CONSTRUCTOR,    // Constructores
    ElementType.LOCAL_VARIABLE, // Variables locales
    ElementType.ANNOTATION_TYPE // Otras annotations (meta-annotation)
})

// @Retention - Cuando esta disponible
@Retention(RetentionPolicy.SOURCE)   // Solo en codigo fuente (como @Override)
@Retention(RetentionPolicy.CLASS)    // En .class pero no en runtime (default)
@Retention(RetentionPolicy.RUNTIME)  // Disponible via reflection en runtime

// @Inherited - Las subclases heredan la annotation
@Inherited
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
public @interface Cacheable { }

// @Repeatable - Se puede usar multiples veces
@Repeatable(Schedules.class)
public @interface Schedule {
    String cron();
}

@Schedule(cron = "0 0 8 * * MON")
@Schedule(cron = "0 0 20 * * FRI")
public void report() { }
```

## Ejemplo Empresarial - Validador Custom con Reflection

```java
// Annotation de validacion personalizada
@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = NoProfanityValidator.class)
public @interface NoProfanity {
    String message() default "El campo contiene palabras no permitidas";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

// Validador
public class NoProfanityValidator implements ConstraintValidator<NoProfanity, String> {

    private static final Set<String> BANNED_WORDS = Set.of("spam", "offensive");

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        if (value == null) return true;
        String lower = value.toLowerCase();
        return BANNED_WORDS.stream().noneMatch(lower::contains);
    }
}

// Uso en DTO
public record CreatePostRequest(
    @NotBlank
    @Size(min = 5, max = 200)
    @NoProfanity
    String title,

    @NotBlank
    @NoProfanity
    String content
) {}
```

## Ejemplo - Object Mapper Simple con Reflection

```java
// Mapper generico usando reflection
public class SimpleMapper {

    public static <T> T map(Object source, Class<T> targetClass) {
        try {
            T target = targetClass.getDeclaredConstructor().newInstance();

            for (Field sourceField : source.getClass().getDeclaredFields()) {
                sourceField.setAccessible(true);
                try {
                    Field targetField = targetClass.getDeclaredField(sourceField.getName());
                    targetField.setAccessible(true);
                    if (targetField.getType().isAssignableFrom(sourceField.getType())) {
                        targetField.set(target, sourceField.get(source));
                    }
                } catch (NoSuchFieldException ignored) {
                    // Campo no existe en el target, skip
                }
            }
            return target;
        } catch (ReflectiveOperationException e) {
            throw new MappingException("Error mapeando " + source.getClass() + " a " + targetClass, e);
        }
    }
}
```

## Performance de Reflection

| Operacion | Tiempo relativo | Notas |
|-----------|----------------|-------|
| Invocacion directa | 1x | Baseline |
| Method.invoke() | 5-50x | Depende del JIT |
| Field.get/set() | 3-20x | Con setAccessible(true) |
| Constructor.newInstance() | 2-10x | Vs new directamente |
| Class.forName() | 100-1000x | I/O del classloader |

**Optimizacion:** Spring cachea la metadata de reflection al inicio. Por eso el startup es lento pero el runtime no se ve afectado.

## Ventajas

- Permite crear frameworks genericos y extensibles
- Configuracion declarativa con annotations
- Reduce boilerplate significativamente
- Habilita inyeccion de dependencias automatica

## Desventajas

- Rompe encapsulamiento
- Performance inferior a invocacion directa
- Errores en runtime en vez de compilacion
- Complica el analisis estatico y refactoring

## Checklist

- [ ] Usar annotations en vez de XML para configuracion
- [ ] Preferir constructor injection (no requiere reflection en runtime)
- [ ] Crear validadores custom con @Constraint para reglas de negocio
- [ ] No usar reflection directamente cuando un patron OOP resuelve el problema
- [ ] Cachear objetos Method/Field si se usan repetidamente
- [ ] Usar setAccessible(true) solo en frameworks/testing

## Links Oficiales

- [Java Reflection Tutorial](https://docs.oracle.com/javase/tutorial/reflect/)
- [Annotations Guide](https://docs.oracle.com/javase/tutorial/java/annotations/)
- [Bean Validation](https://beanvalidation.org/2.0/spec/)

## Errores Tipicos en Entrevistas

1. **No saber que Spring usa reflection internamente** - Es la base de DI, AOP y component scanning
2. **Confundir RetentionPolicy.SOURCE vs RUNTIME** - SOURCE desaparece despues de compilar, RUNTIME es accesible via reflection
3. **No mencionar el impacto en performance** - Reflection es significativamente mas lento
4. **No saber crear annotations personalizadas** - Es comun en entrevistas Senior+
5. **Olvidar que records y sealed classes tambien soportan reflection** - Java 21 los incluye completamente
