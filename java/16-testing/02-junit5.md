# 02 - JUnit 5: El Framework de Testing para Java

## Tabla de Contenidos

- [Introducción a JUnit 5](#introducción-a-junit-5)
- [Arquitectura de JUnit 5](#arquitectura-de-junit-5)
- [Configuración](#configuración)
- [Anotación @Test](#anotación-test)
- [Assertions](#assertions)
- [Ciclo de Vida de los Tests](#ciclo-de-vida-de-los-tests)
- [Tests Parametrizados](#tests-parametrizados)
- [Tests Anidados](#tests-anidados)
- [Tests Condicionales](#tests-condicionales)
- [Timeouts y Orden](#timeouts-y-orden)
- [Extensiones](#extensiones)
- [Ejercicios](#ejercicios)
- [FAQ y Errores en Entrevistas](#faq-y-errores-en-entrevistas)

---

## Introducción a JUnit 5

JUnit 5 es la quinta generación del framework de testing más utilizado en Java. A diferencia de JUnit 4, JUnit 5 está compuesto por tres módulos principales que trabajan juntos.

## Arquitectura de JUnit 5

```mermaid
graph TB
    subgraph "JUnit 5 = JUnit Platform + JUnit Jupiter + JUnit Vintage"
        PLATFORM["JUnit Platform<br/>Motor de ejecución<br/>Launcher API, TestEngine"]
        JUPITER["JUnit Jupiter<br/>API de programación<br/>@Test, Assertions, Extensions"]
        VINTAGE["JUnit Vintage<br/>Compatibilidad<br/>Ejecuta tests de JUnit 3/4"]
    end

    PLATFORM --> JUPITER
    PLATFORM --> VINTAGE

    IDE["IDE<br/>IntelliJ, Eclipse, VS Code"]
    MAVEN["Maven / Gradle"]
    CLI["Console Launcher"]

    IDE --> PLATFORM
    MAVEN --> PLATFORM
    CLI --> PLATFORM

    style PLATFORM fill:#3498db,color:#fff
    style JUPITER fill:#27ae60,color:#fff
    style VINTAGE fill:#95a5a6,color:#fff
```

| Módulo | Artefacto Maven | Propósito |
|--------|----------------|-----------|
| **JUnit Platform** | `junit-platform-launcher` | Base para lanzar frameworks de testing |
| **JUnit Jupiter** | `junit-jupiter` | Nueva API de programación y extensiones |
| **JUnit Vintage** | `junit-vintage-engine` | Retrocompatibilidad con JUnit 3 y 4 |

---

## Configuración

### Maven

```xml
<!-- Spring Boot ya incluye JUnit 5 en spring-boot-starter-test -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>

<!-- Si no usas Spring Boot, agrega JUnit Jupiter directamente -->
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.10.2</version>
    <scope>test</scope>
</dependency>
```

### Gradle

```groovy
// Gradle con Spring Boot
testImplementation 'org.springframework.boot:spring-boot-starter-test'

// Gradle sin Spring Boot
testImplementation 'org.junit.jupiter:junit-jupiter:5.10.2'

// Habilitar JUnit Platform
test {
    useJUnitPlatform()
}
```

---

## Anotación @Test

La anotación `@Test` marca un método como un test. En JUnit 5, los métodos de test no necesitan ser `public`.

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.DisplayName;
import static org.junit.jupiter.api.Assertions.*;

// La clase de test no necesita ser pública en JUnit 5
class CalculadoraTest {

    // @Test marca este método como un caso de prueba
    @Test
    void debeSumarDosNumeros() {
        Calculadora calc = new Calculadora();
        int resultado = calc.sumar(3, 5);
        assertEquals(8, resultado);
    }

    // @DisplayName proporciona un nombre legible para el test
    @DisplayName("Debe dividir dos números correctamente")
    @Test
    void debeDividirDosNumeros() {
        Calculadora calc = new Calculadora();
        double resultado = calc.dividir(10.0, 3.0);
        assertEquals(3.33, resultado, 0.01); // delta para comparar doubles
    }

    // Verificar que se lanza una excepción
    @Test
    @DisplayName("Debe lanzar ArithmeticException al dividir por cero")
    void debeLanzarExcepcionAlDividirPorCero() {
        Calculadora calc = new Calculadora();
        assertThrows(ArithmeticException.class, () -> calc.dividir(10, 0));
    }

    // @Disabled deshabilita temporalmente un test
    @Test
    @Disabled("Pendiente de implementar la funcionalidad de raíz cuadrada")
    void debeCalcularRaizCuadrada() {
        // TODO: implementar
    }
}
```

### Diferencias con JUnit 4

| Característica | JUnit 4 | JUnit 5 |
|---------------|---------|---------|
| Anotación de test | `@Test` (org.junit) | `@Test` (org.junit.jupiter.api) |
| Visibilidad | Debe ser `public` | Puede ser package-private |
| Excepción esperada | `@Test(expected = ...)` | `assertThrows()` |
| Timeout | `@Test(timeout = ...)` | `@Timeout` o `assertTimeout()` |
| Ignorar test | `@Ignore` | `@Disabled` |
| Setup/Teardown | `@Before/@After` | `@BeforeEach/@AfterEach` |
| Setup/Teardown de clase | `@BeforeClass/@AfterClass` | `@BeforeAll/@AfterAll` |

---

## Assertions

JUnit 5 ofrece un conjunto completo de assertions en la clase `org.junit.jupiter.api.Assertions`.

### Assertions Básicas

```java
import static org.junit.jupiter.api.Assertions.*;

class AssertionsBasicasTest {

    @Test
    @DisplayName("Demostración de assertions básicas")
    void assertionsBasicas() {
        // assertEquals: compara dos valores
        assertEquals(4, 2 + 2, "2 + 2 debe ser 4");

        // assertNotEquals: verifica que dos valores son diferentes
        assertNotEquals(5, 2 + 2);

        // assertTrue / assertFalse: verifica condiciones booleanas
        assertTrue(10 > 5, "10 debe ser mayor que 5");
        assertFalse(3 > 7, "3 no debe ser mayor que 7");

        // assertNull / assertNotNull: verifica nulidad
        String nulo = null;
        String noNulo = "Hola";
        assertNull(nulo, "Debe ser null");
        assertNotNull(noNulo, "No debe ser null");

        // assertSame / assertNotSame: verifica identidad de referencia
        String a = "test";
        String b = a;
        String c = new String("test");
        assertSame(a, b, "Deben ser la misma referencia");
        assertNotSame(a, c, "No deben ser la misma referencia");
    }
}
```

### Assertions para Colecciones y Arrays

```java
@Test
@DisplayName("Assertions para colecciones y arrays")
void assertionsColecciones() {
    // assertArrayEquals: compara arrays
    int[] esperado = {1, 2, 3};
    int[] actual = {1, 2, 3};
    assertArrayEquals(esperado, actual);

    // assertIterableEquals: compara iterables (listas, sets, etc.)
    List<String> listaEsperada = List.of("Java", "Spring", "JUnit");
    List<String> listaActual = List.of("Java", "Spring", "JUnit");
    assertIterableEquals(listaEsperada, listaActual);

    // assertLinesMatch: compara listas de strings con soporte para regex
    List<String> patronesEsperados = List.of("\\d+", "Java \\d+", ">> skip >>");
    // El >> skip >> salta líneas intermedias
}
```

### assertAll: Assertions Agrupadas

```java
@Test
@DisplayName("assertAll agrupa múltiples assertions")
void assertAllEjemplo() {
    Usuario usuario = new Usuario("Juan", "juan@email.com", 30);

    // assertAll ejecuta TODAS las assertions, incluso si alguna falla
    // Reporta todas las fallas juntas, no se detiene en la primera
    assertAll("Propiedades del usuario",
        () -> assertEquals("Juan", usuario.getNombre(), "Nombre incorrecto"),
        () -> assertEquals("juan@email.com", usuario.getEmail(), "Email incorrecto"),
        () -> assertTrue(usuario.getEdad() > 0, "Edad debe ser positiva"),
        () -> assertNotNull(usuario.getNombre(), "Nombre no debe ser null")
    );
}
```

### assertThrows: Verificar Excepciones

```java
@Test
@DisplayName("Verificar que se lanzan excepciones correctamente")
void assertThrowsEjemplo() {
    ValidadorEdad validador = new ValidadorEdad();

    // assertThrows retorna la excepción lanzada para inspeccionarla
    IllegalArgumentException exception = assertThrows(
        IllegalArgumentException.class,
        () -> validador.validar(-5),
        "Debe lanzar IllegalArgumentException para edades negativas"
    );

    // Verificar el mensaje de la excepción
    assertEquals("La edad no puede ser negativa: -5", exception.getMessage());

    // Verificar que NO se lanza excepción para valores válidos
    assertDoesNotThrow(() -> validador.validar(25));
}
```

### assertTimeout: Verificar Rendimiento

```java
@Test
@DisplayName("Verificar que una operación no excede el tiempo límite")
void assertTimeoutEjemplo() {
    // assertTimeout espera a que termine la ejecución
    assertTimeout(Duration.ofSeconds(2), () -> {
        // Esta operación debe completarse en menos de 2 segundos
        Thread.sleep(500);
        return "resultado";
    });

    // assertTimeoutPreemptively aborta la ejecución si excede el tiempo
    // CUIDADO: ejecuta en otro hilo, puede causar problemas con ThreadLocal
    String resultado = assertTimeoutPreemptively(Duration.ofSeconds(1), () -> {
        return "operación rápida";
    });
    assertEquals("operación rápida", resultado);
}
```

---

## Ciclo de Vida de los Tests

```mermaid
graph TB
    START["Inicio de la Clase de Test"] --> BA["@BeforeAll<br/>(static, una vez)"]
    BA --> BE1["@BeforeEach<br/>(antes de cada test)"]
    BE1 --> T1["@Test #1"]
    T1 --> AE1["@AfterEach<br/>(después de cada test)"]
    AE1 --> BE2["@BeforeEach"]
    BE2 --> T2["@Test #2"]
    T2 --> AE2["@AfterEach"]
    AE2 --> BE3["@BeforeEach"]
    BE3 --> T3["@Test #3"]
    T3 --> AE3["@AfterEach"]
    AE3 --> AA["@AfterAll<br/>(static, una vez)"]
    AA --> END["Fin"]

    style BA fill:#3498db,color:#fff
    style AA fill:#e74c3c,color:#fff
    style BE1 fill:#27ae60,color:#fff
    style BE2 fill:#27ae60,color:#fff
    style BE3 fill:#27ae60,color:#fff
    style AE1 fill:#f39c12,color:#fff
    style AE2 fill:#f39c12,color:#fff
    style AE3 fill:#f39c12,color:#fff
```

```java
import org.junit.jupiter.api.*;

// @TestInstance(Lifecycle.PER_CLASS) permite @BeforeAll/@AfterAll no estáticos
@TestInstance(TestInstance.Lifecycle.PER_METHOD) // PER_METHOD es el valor por defecto
class CicloDeVidaTest {

    // Se ejecuta UNA VEZ antes de todos los tests de la clase
    // Debe ser static (a menos que se use PER_CLASS)
    @BeforeAll
    static void inicializarRecursos() {
        System.out.println(">>> @BeforeAll: Inicializar recursos compartidos");
        // Ejemplo: crear conexión a BD de test, inicializar pool
    }

    // Se ejecuta ANTES de cada método de test
    @BeforeEach
    void setUp() {
        System.out.println("  >>> @BeforeEach: Preparar datos para el test");
        // Ejemplo: crear objetos frescos, resetear estado
    }

    @Test
    @DisplayName("Primer test")
    void test1() {
        System.out.println("    >>> Ejecutando test 1");
    }

    @Test
    @DisplayName("Segundo test")
    void test2() {
        System.out.println("    >>> Ejecutando test 2");
    }

    // Se ejecuta DESPUÉS de cada método de test
    @AfterEach
    void tearDown() {
        System.out.println("  >>> @AfterEach: Limpiar después del test");
        // Ejemplo: limpiar datos de test, cerrar recursos temporales
    }

    // Se ejecuta UNA VEZ después de todos los tests de la clase
    @AfterAll
    static void liberarRecursos() {
        System.out.println(">>> @AfterAll: Liberar recursos compartidos");
        // Ejemplo: cerrar conexión a BD, limpiar archivos temporales
    }
}

// Salida:
// >>> @BeforeAll: Inicializar recursos compartidos
//   >>> @BeforeEach: Preparar datos para el test
//     >>> Ejecutando test 1
//   >>> @AfterEach: Limpiar después del test
//   >>> @BeforeEach: Preparar datos para el test
//     >>> Ejecutando test 2
//   >>> @AfterEach: Limpiar después del test
// >>> @AfterAll: Liberar recursos compartidos
```

---

## Tests Parametrizados

Los tests parametrizados permiten ejecutar el mismo test con diferentes conjuntos de datos.

```java
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.*;

class TestsParametrizadosTest {

    // === @ValueSource: Valores individuales ===
    @ParameterizedTest(name = "El email ''{0}'' debe ser válido")
    @ValueSource(strings = {"user@mail.com", "admin@empresa.org", "test@test.co"})
    void debeValidarEmailsCorrecto(String email) {
        ValidadorEmail validador = new ValidadorEmail();
        assertTrue(validador.esValido(email));
    }

    @ParameterizedTest(name = "El número {0} debe ser positivo")
    @ValueSource(ints = {1, 5, 100, Integer.MAX_VALUE})
    void debeSerPositivo(int numero) {
        assertTrue(numero > 0);
    }

    // === @NullSource, @EmptySource, @NullAndEmptySource ===
    @ParameterizedTest
    @NullAndEmptySource  // Pasa null y "" como argumentos
    @ValueSource(strings = {"  ", "\t", "\n"})  // También strings de espacios
    void debeRechazarEmailsInvalidos(String email) {
        ValidadorEmail validador = new ValidadorEmail();
        assertFalse(validador.esValido(email));
    }

    // === @EnumSource: Valores de un enum ===
    @ParameterizedTest
    @EnumSource(Month.class)
    void debeAceptarTodosLosMeses(Month mes) {
        assertNotNull(mes);
    }

    @ParameterizedTest
    @EnumSource(value = Month.class, names = {"JANUARY", "FEBRUARY", "MARCH"})
    void soloMesesDelPrimerTrimestre(Month mes) {
        int valor = mes.getValue();
        assertTrue(valor >= 1 && valor <= 3);
    }

    // === @CsvSource: Múltiples parámetros en CSV ===
    @ParameterizedTest(name = "{0} + {1} = {2}")
    @CsvSource({
        "1,    1,   2",
        "5,    3,   8",
        "10,  -5,   5",
        "0,    0,   0",
        "-3,  -7, -10"
    })
    void debeSumarCorrectamente(int a, int b, int resultadoEsperado) {
        Calculadora calc = new Calculadora();
        assertEquals(resultadoEsperado, calc.sumar(a, b));
    }

    // === @CsvFileSource: Datos desde archivo CSV ===
    @ParameterizedTest
    @CsvFileSource(resources = "/datos-test.csv", numLinesToSkip = 1)
    void debeCalcularImpuesto(double precio, double impuestoEsperado) {
        CalculadoraImpuestos calc = new CalculadoraImpuestos();
        assertEquals(impuestoEsperado, calc.calcular(precio), 0.01);
    }

    // === @MethodSource: Fuente de datos desde un método ===
    @ParameterizedTest(name = "Convertir ''{0}'' a mayúsculas = ''{1}''")
    @MethodSource("proveerDatosDeConversion")
    void debeConvertirAMayusculas(String entrada, String esperado) {
        assertEquals(esperado, entrada.toUpperCase());
    }

    // Método que provee los argumentos (debe ser static)
    static Stream<Arguments> proveerDatosDeConversion() {
        return Stream.of(
            Arguments.of("hola", "HOLA"),
            Arguments.of("Java", "JAVA"),
            Arguments.of("spring boot", "SPRING BOOT"),
            Arguments.of("123abc", "123ABC")
        );
    }

    // === @MethodSource con objetos complejos ===
    @ParameterizedTest
    @MethodSource("proveerUsuarios")
    void debeValidarUsuario(String nombre, String email, boolean esperado) {
        ValidadorUsuario validador = new ValidadorUsuario();
        assertEquals(esperado, validador.esValido(nombre, email));
    }

    static Stream<Arguments> proveerUsuarios() {
        return Stream.of(
            Arguments.of("Juan", "juan@mail.com", true),
            Arguments.of("", "ana@mail.com", false),        // nombre vacío
            Arguments.of("Pedro", "", false),                 // email vacío
            Arguments.of(null, "test@mail.com", false),      // nombre null
            Arguments.of("María", "invalid-email", false)    // email sin @
        );
    }

    // === @ArgumentsSource: Proveedor personalizado ===
    @ParameterizedTest
    @ArgumentsSource(EdadesValidasProvider.class)
    void debeAceptarEdadesValidas(int edad) {
        assertTrue(edad >= 0 && edad <= 150);
    }
}

// Proveedor personalizado de argumentos
class EdadesValidasProvider implements ArgumentsProvider {
    @Override
    public Stream<? extends Arguments> provideArguments(ExtensionContext context) {
        return Stream.of(0, 1, 18, 65, 100, 150)
                     .map(Arguments::of);
    }
}
```

---

## Tests Anidados

Los tests anidados permiten organizar tests en una jerarquía lógica usando `@Nested`.

```java
@DisplayName("Tests de la clase Carrito de Compras")
class CarritoTest {

    private Carrito carrito;

    @BeforeEach
    void setUp() {
        carrito = new Carrito();
    }

    @Nested
    @DisplayName("Cuando el carrito está vacío")
    class CarritoVacio {

        @Test
        @DisplayName("Debe tener 0 productos")
        void debeTenerCeroProductos() {
            assertEquals(0, carrito.getCantidadProductos());
        }

        @Test
        @DisplayName("El total debe ser 0")
        void totalDebeSeCero() {
            assertEquals(0.0, carrito.getTotal(), 0.01);
        }

        @Test
        @DisplayName("Debe lanzar excepción al intentar pagar")
        void debeLanzarExcepcionAlPagar() {
            assertThrows(CarritoVacioException.class, () -> carrito.pagar());
        }
    }

    @Nested
    @DisplayName("Cuando el carrito tiene productos")
    class CarritoConProductos {

        @BeforeEach
        void agregarProductos() {
            // Cada @Nested hereda el @BeforeEach del padre
            carrito.agregar(new Producto("Laptop", 1000.0), 1);
            carrito.agregar(new Producto("Mouse", 25.0), 2);
        }

        @Test
        @DisplayName("Debe calcular el total correctamente")
        void debeCalcularTotal() {
            // 1000 + (25 * 2) = 1050
            assertEquals(1050.0, carrito.getTotal(), 0.01);
        }

        @Test
        @DisplayName("Debe tener la cantidad correcta de productos")
        void debeTenerCantidadCorrecta() {
            assertEquals(3, carrito.getCantidadProductos());
        }

        @Nested
        @DisplayName("Al eliminar un producto")
        class EliminarProducto {

            @Test
            @DisplayName("Debe reducir el total")
            void debeReducirTotal() {
                carrito.eliminar("Mouse");
                assertEquals(1000.0, carrito.getTotal(), 0.01);
            }
        }
    }
}
```

---

## Tests Condicionales

JUnit 5 permite ejecutar tests condicionalmente según el entorno.

```java
class TestsCondicionalesTest {

    // === Condiciones por Sistema Operativo ===
    @Test
    @EnabledOnOs(OS.LINUX)
    void soloEnLinux() {
        // Se ejecuta solo en Linux
    }

    @Test
    @DisabledOnOs(OS.WINDOWS)
    void noEnWindows() {
        // Se ejecuta en cualquier SO excepto Windows
    }

    // === Condiciones por versión de Java ===
    @Test
    @EnabledOnJre(JRE.JAVA_17)
    void soloEnJava17() {
        // Se ejecuta solo con Java 17
    }

    @Test
    @EnabledForJreRange(min = JRE.JAVA_11, max = JRE.JAVA_21)
    void entreJava11y21() {
        // Se ejecuta con Java 11 a 21
    }

    // === Condiciones por propiedades del sistema ===
    @Test
    @EnabledIfSystemProperty(named = "os.arch", matches = ".*64.*")
    void soloEn64Bits() {
        // Se ejecuta solo en arquitectura de 64 bits
    }

    // === Condiciones por variables de entorno ===
    @Test
    @EnabledIfEnvironmentVariable(named = "CI", matches = "true")
    void soloEnCI() {
        // Se ejecuta solo en servidor de integración continua
    }

    // === Condiciones personalizadas ===
    @Test
    @EnabledIf("esHorarioLaboral")
    void soloEnHorarioLaboral() {
        // Se ejecuta solo durante el horario laboral
    }

    boolean esHorarioLaboral() {
        int hora = LocalTime.now().getHour();
        return hora >= 9 && hora < 18;
    }
}
```

---

## Timeouts y Orden

### Timeouts

```java
class TimeoutTest {

    // Timeout a nivel de método
    @Test
    @Timeout(value = 500, unit = TimeUnit.MILLISECONDS)
    void debeCompletarEnMenosDe500ms() {
        // Si la operación tarda más de 500ms, el test falla
        procesarDatos();
    }

    // Timeout a nivel de clase (aplica a todos los tests)
    // @Timeout(5) // 5 segundos para cada test
}
```

### Orden de Ejecución

```java
// Por defecto, JUnit 5 no garantiza el orden de ejecución
// Se puede especificar con @TestMethodOrder
@TestMethodOrder(MethodOrderer.OrderAnnotation.class)
class OrdenDeTestsTest {

    @Test
    @Order(1)
    void primerTest() {
        // Se ejecuta primero
    }

    @Test
    @Order(2)
    void segundoTest() {
        // Se ejecuta segundo
    }

    @Test
    @Order(3)
    void tercerTest() {
        // Se ejecuta tercero
    }
}

// Otros ordenamientos disponibles:
// @TestMethodOrder(MethodOrderer.DisplayName.class) - Orden alfabético por @DisplayName
// @TestMethodOrder(MethodOrderer.MethodName.class) - Orden alfabético por nombre de método
// @TestMethodOrder(MethodOrderer.Random.class) - Orden aleatorio
```

---

## Extensiones

Las extensiones reemplazan los Runners y Rules de JUnit 4.

```java
// Crear una extensión personalizada para medir tiempo de ejecución
public class TimingExtension implements BeforeTestExecutionCallback, AfterTestExecutionCallback {

    private static final Logger logger = LoggerFactory.getLogger(TimingExtension.class);

    // Se ejecuta antes de cada test
    @Override
    public void beforeTestExecution(ExtensionContext context) {
        getStore(context).put("start", System.currentTimeMillis());
    }

    // Se ejecuta después de cada test
    @Override
    public void afterTestExecution(ExtensionContext context) {
        long start = getStore(context).get("start", long.class);
        long duracion = System.currentTimeMillis() - start;
        logger.info("Test '{}' ejecutado en {} ms",
            context.getDisplayName(), duracion);
    }

    private ExtensionContext.Store getStore(ExtensionContext context) {
        return context.getStore(ExtensionContext.Namespace.create(
            getClass(), context.getRequiredTestMethod()));
    }
}

// Usar la extensión
@ExtendWith(TimingExtension.class)
class MiTestConTiming {

    @Test
    void operacionRapida() {
        // Se mide automáticamente el tiempo de ejecución
    }
}

// Spring Boot usa extensiones internamente:
// @SpringBootTest incluye @ExtendWith(SpringExtension.class)
// @ExtendWith(MockitoExtension.class) para Mockito
```

---

## Tabla Resumen de Anotaciones

| Anotación | Propósito | Ejemplo |
|-----------|----------|---------|
| `@Test` | Marca un método de test | `@Test void miTest()` |
| `@DisplayName` | Nombre legible | `@DisplayName("Debe sumar")` |
| `@Disabled` | Deshabilita un test | `@Disabled("TODO")` |
| `@BeforeEach` | Antes de cada test | Setup de datos |
| `@AfterEach` | Después de cada test | Limpieza |
| `@BeforeAll` | Antes de todos (static) | Inicializar recursos |
| `@AfterAll` | Después de todos (static) | Liberar recursos |
| `@Nested` | Clase de test anidada | Agrupar por escenario |
| `@ParameterizedTest` | Test con parámetros | Múltiples inputs |
| `@ValueSource` | Proveedor de valores simples | `@ValueSource(ints = {1,2})` |
| `@CsvSource` | Proveedor CSV inline | `@CsvSource({"a,b","c,d"})` |
| `@MethodSource` | Proveedor desde método | `@MethodSource("datos")` |
| `@EnumSource` | Proveedor de enums | `@EnumSource(Status.class)` |
| `@Timeout` | Límite de tiempo | `@Timeout(5)` |
| `@Tag` | Etiquetar tests | `@Tag("slow")` |
| `@ExtendWith` | Registrar extensión | `@ExtendWith(MockitoExtension.class)` |
| `@RepeatedTest` | Repetir N veces | `@RepeatedTest(5)` |
| `@TestMethodOrder` | Ordenar ejecución | `@TestMethodOrder(OrderAnnotation.class)` |

---

## Ejercicios

### Ejercicio 1: Tests Básicos
Crea una clase `StringUtils` con los métodos `invertir(String)`, `contarVocales(String)` y `esPalindromo(String)`. Escribe tests unitarios con JUnit 5 para cada método cubriendo casos normales, bordes y erróneos.

### Ejercicio 2: Tests Parametrizados
Usa `@ParameterizedTest` con `@CsvSource` para probar una función `convertirTemperatura(double celsius)` que convierte Celsius a Fahrenheit. Incluye al menos 5 pares de valores.

### Ejercicio 3: Tests Anidados
Crea tests anidados con `@Nested` para una clase `CuentaBancaria` que tiene métodos `depositar()`, `retirar()` y `getBalance()`. Organiza los tests en escenarios: "Cuenta nueva", "Cuenta con fondos", "Cuenta con saldo insuficiente".

### Ejercicio 4: Ciclo de Vida
Escribe una clase de test que demuestre el ciclo de vida completo de JUnit 5. Usa `System.out.println` en cada método de ciclo de vida para verificar el orden de ejecución.

### Ejercicio 5: Tags y Filtros
Etiqueta tus tests con `@Tag("rapido")` y `@Tag("lento")`. Configura Maven para ejecutar solo los tests rápidos con el perfil `-Dgroups=rapido`.

---

## FAQ y Errores en Entrevistas

### Preguntas Frecuentes

**P: ¿Cuál es la diferencia principal entre JUnit 4 y JUnit 5?**
R: JUnit 5 es modular (Platform + Jupiter + Vintage), usa extensiones en lugar de Runners/Rules, los métodos de test no necesitan ser públicos, y ofrece tests parametrizados mucho más potentes con múltiples fuentes de datos.

**P: ¿Por qué @BeforeAll debe ser static?**
R: Porque JUnit 5 crea una nueva instancia de la clase para cada test (Lifecycle.PER_METHOD). Como @BeforeAll se ejecuta antes de crear cualquier instancia, debe ser estático. Se puede cambiar con `@TestInstance(Lifecycle.PER_CLASS)`.

**P: ¿Cuándo usar @ParameterizedTest vs múltiples @Test?**
R: Usa @ParameterizedTest cuando la lógica del test es la misma y solo cambian los datos de entrada y salida. Usa @Test separados cuando cada escenario tiene lógica diferente.

**P: ¿AssertJ o las assertions de JUnit 5?**
R: Ambas son válidas. AssertJ ofrece una API fluida más expresiva (`assertThat(valor).isEqualTo(esperado)`), mientras que JUnit 5 es suficiente para la mayoría de casos. Spring Boot incluye ambas.

### Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Usar imports de JUnit 4 en lugar de JUnit 5 | Verificar que los imports vengan de `org.junit.jupiter.api` |
| No saber que JUnit 5 es modular | Explicar Platform, Jupiter y Vintage |
| Pensar que el orden de tests está garantizado | Por defecto es indeterminado; usar `@TestMethodOrder` si se necesita |
| No conocer `@ParameterizedTest` | Es una de las mejoras más importantes de JUnit 5 |
| Confundir `@ExtendWith` con `@RunWith` | `@RunWith` es de JUnit 4, `@ExtendWith` es de JUnit 5 |
| No saber la diferencia entre `assertTimeout` y `assertTimeoutPreemptively` | El primero espera, el segundo aborta (otro hilo) |

### Checklist de JUnit 5

- [ ] Conozco las tres partes de JUnit 5 (Platform, Jupiter, Vintage)
- [ ] Uso `@Test` de `org.junit.jupiter.api`
- [ ] Sé usar `@DisplayName` para tests legibles
- [ ] Domino las assertions: assertEquals, assertThrows, assertAll, assertTimeout
- [ ] Entiendo el ciclo de vida: @BeforeAll, @BeforeEach, @AfterEach, @AfterAll
- [ ] Puedo crear tests parametrizados con diferentes fuentes de datos
- [ ] Sé organizar tests con @Nested
- [ ] Conozco las condiciones de ejecución (@EnabledOnOs, etc.)
- [ ] Entiendo el modelo de extensiones

---

> **Siguiente:** [03 - Mockito](./03-mockito.md) - Aprende a crear mocks y stubs para aislar dependencias.
