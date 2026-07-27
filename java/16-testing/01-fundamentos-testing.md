# 01 - Fundamentos del Testing en Java

## Tabla de Contenidos

- [Introducción](#introducción)
- [Por qué es importante el testing](#por-qué-es-importante-el-testing)
- [Pirámide de Testing](#pirámide-de-testing)
- [Tipos de Tests](#tipos-de-tests)
- [TDD: Test-Driven Development](#tdd-test-driven-development)
- [Patrón AAA (Arrange-Act-Assert)](#patrón-aaa-arrange-act-assert)
- [Patrón Given-When-Then](#patrón-given-when-then)
- [Principios FIRST](#principios-first)
- [Estructura de un Proyecto con Tests](#estructura-de-un-proyecto-con-tests)
- [Ejercicios](#ejercicios)
- [FAQ y Errores en Entrevistas](#faq-y-errores-en-entrevistas)

---

## Introducción

El testing de software es el proceso de evaluar y verificar que una aplicación funciona según lo esperado. En el ecosistema Java y Spring Boot, el testing no es opcional: es una parte integral del ciclo de desarrollo profesional.

Un proyecto sin tests es un proyecto que genera deuda técnica con cada línea de código que se escribe. El testing automatizado permite detectar errores antes de que lleguen a producción, documentar el comportamiento esperado del sistema y facilitar la refactorización del código con confianza.

---

## Por qué es importante el testing

| Beneficio | Descripción |
|-----------|-------------|
| **Detección temprana de bugs** | Los errores se encuentran en desarrollo, no en producción |
| **Documentación viva** | Los tests describen cómo debe comportarse el sistema |
| **Refactorización segura** | Cambiar código sin miedo a romper funcionalidad |
| **Diseño de código** | Escribir tests fuerza un diseño más limpio y desacoplado |
| **Confianza en deploys** | Cada despliegue está respaldado por una suite de tests |
| **Reducción de costos** | Un bug en producción cuesta 10x-100x más que en desarrollo |
| **Colaboración en equipo** | Los tests sirven como contrato entre desarrolladores |

---

## Pirámide de Testing

La pirámide de testing es un concepto propuesto por Mike Cohn que describe la distribución ideal de los diferentes tipos de tests.

```mermaid
graph TB
    subgraph "Pirámide de Testing"
        direction TB
        E2E["Tests E2E / UI<br/>~5-10% del total<br/>Lentos, frágiles, costosos"]
        INT["Tests de Integración<br/>~20-30% del total<br/>Velocidad media"]
        UNIT["Tests Unitarios<br/>~60-70% del total<br/>Rápidos, aislados, baratos"]
    end

    subgraph "Características"
        SPEED["Velocidad: Unitarios > Integración > E2E"]
        COST["Costo: E2E > Integración > Unitarios"]
        CONF["Confianza: E2E > Integración > Unitarios"]
    end

    style E2E fill:#e74c3c,color:#fff
    style INT fill:#f39c12,color:#fff
    style UNIT fill:#27ae60,color:#fff
```

### Distribución Recomendada

| Tipo | Porcentaje | Velocidad | Mantenimiento | Confianza |
|------|-----------|-----------|---------------|-----------|
| **Unitarios** | 60-70% | Muy rápidos (ms) | Bajo | Media |
| **Integración** | 20-30% | Moderados (s) | Medio | Alta |
| **E2E** | 5-10% | Lentos (min) | Alto | Muy alta |

### Anti-patrón: El Cono de Helado

El anti-patrón más común es invertir la pirámide, teniendo muchos tests E2E y pocos unitarios. Esto resulta en:

- Suites de tests extremadamente lentas
- Tests frágiles que fallan por cambios en la UI
- Alto costo de mantenimiento
- Feedback lento para los desarrolladores

```mermaid
graph TB
    subgraph "Anti-patrón: Cono de Helado"
        direction TB
        U2["Pocos Tests Unitarios"]
        I2["Pocos Tests de Integración"]
        E2["MUCHOS Tests E2E / Manuales"]
    end

    style U2 fill:#27ae60,color:#fff
    style I2 fill:#f39c12,color:#fff
    style E2 fill:#e74c3c,color:#fff
```

---

## Tipos de Tests

### Tests Unitarios

Prueban una unidad de código aislada (método, clase). Se ejecutan sin dependencias externas.

```java
// Test unitario: prueba la lógica de cálculo de descuento
// No necesita base de datos, ni servidor, ni red
public class CalculadoraDescuentoTest {

    private CalculadoraDescuento calculadora;

    @BeforeEach
    void setUp() {
        // Arrange: preparar el objeto bajo test
        calculadora = new CalculadoraDescuento();
    }

    @Test
    void debeAplicarDescuentoDel10PorCientoParaComprasMayoresA100() {
        // Act: ejecutar la operación
        double resultado = calculadora.calcularPrecioFinal(200.0, TipoCliente.REGULAR);

        // Assert: verificar el resultado esperado
        assertEquals(180.0, resultado, 0.01);
    }
}
```

### Tests de Integración

Verifican que múltiples componentes funcionan correctamente juntos.

```java
// Test de integración: prueba que el servicio interactúa correctamente
// con el repositorio real y la base de datos
@SpringBootTest
@Transactional
public class UsuarioServiceIntegrationTest {

    @Autowired
    private UsuarioService usuarioService;

    @Autowired
    private UsuarioRepository usuarioRepository;

    @Test
    void debeGuardarYRecuperarUsuario() {
        // Arrange
        UsuarioDTO dto = new UsuarioDTO("Juan", "juan@email.com");

        // Act
        Usuario guardado = usuarioService.crear(dto);
        Optional<Usuario> recuperado = usuarioRepository.findById(guardado.getId());

        // Assert
        assertTrue(recuperado.isPresent());
        assertEquals("Juan", recuperado.get().getNombre());
    }
}
```

### Tests End-to-End (E2E)

Prueban el flujo completo de la aplicación, desde la interfaz hasta la base de datos.

```java
// Test E2E: prueba el endpoint completo con servidor real
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
public class UsuarioE2ETest {

    @Autowired
    private TestRestTemplate restTemplate;

    @Test
    void debeCrearUsuarioMedianteAPI() {
        // Arrange: preparar la petición HTTP
        UsuarioDTO dto = new UsuarioDTO("María", "maria@email.com");

        // Act: enviar petición real al servidor
        ResponseEntity<Usuario> response = restTemplate.postForEntity(
            "/api/usuarios", dto, Usuario.class
        );

        // Assert: verificar la respuesta completa
        assertEquals(HttpStatus.CREATED, response.getStatusCode());
        assertNotNull(response.getBody().getId());
    }
}
```

---

## TDD: Test-Driven Development

TDD (Desarrollo Guiado por Tests) es una metodología donde se escriben los tests **antes** del código de producción.

### El Ciclo Red-Green-Refactor

```mermaid
graph LR
    RED["RED<br/>Escribir un test<br/>que falle"] --> GREEN["GREEN<br/>Escribir el código<br/>mínimo para pasar"]
    GREEN --> REFACTOR["REFACTOR<br/>Mejorar el código<br/>sin romper tests"]
    REFACTOR --> RED

    style RED fill:#e74c3c,color:#fff
    style GREEN fill:#27ae60,color:#fff
    style REFACTOR fill:#3498db,color:#fff
```

### Ejemplo Práctico de TDD

#### Paso 1 - RED: Escribir el test que falla

```java
// Paso 1: El test falla porque CalculadoraImpuestos no existe aún
public class CalculadoraImpuestosTest {

    @Test
    void debeCalcularIVADel21PorCiento() {
        // Arrange
        CalculadoraImpuestos calculadora = new CalculadoraImpuestos();

        // Act
        double resultado = calculadora.calcularConIVA(100.0);

        // Assert: esperamos 121.0 (100 + 21% de IVA)
        assertEquals(121.0, resultado, 0.01);
    }

    @Test
    void debeRetornarCeroCuandoElPrecioEsCero() {
        CalculadoraImpuestos calculadora = new CalculadoraImpuestos();
        assertEquals(0.0, calculadora.calcularConIVA(0.0), 0.01);
    }

    @Test
    void debeLanzarExcepcionConPrecioNegativo() {
        CalculadoraImpuestos calculadora = new CalculadoraImpuestos();
        assertThrows(IllegalArgumentException.class,
            () -> calculadora.calcularConIVA(-50.0));
    }
}
```

#### Paso 2 - GREEN: Implementar el código mínimo

```java
// Paso 2: Implementación mínima para que los tests pasen
public class CalculadoraImpuestos {

    // Tasa de IVA estándar en España
    private static final double IVA_ESTANDAR = 0.21;

    /**
     * Calcula el precio final aplicando el IVA estándar.
     *
     * @param precioBase el precio sin impuestos
     * @return el precio con IVA incluido
     * @throws IllegalArgumentException si el precio es negativo
     */
    public double calcularConIVA(double precioBase) {
        if (precioBase < 0) {
            throw new IllegalArgumentException("El precio no puede ser negativo");
        }
        return precioBase * (1 + IVA_ESTANDAR);
    }
}
```

#### Paso 3 - REFACTOR: Mejorar el diseño

```java
// Paso 3: Refactorización - extraemos constantes y mejoramos el diseño
public class CalculadoraImpuestos {

    // Diferentes tipos de IVA en España
    public enum TipoIVA {
        GENERAL(0.21),      // 21% - tipo general
        REDUCIDO(0.10),     // 10% - alimentos, transporte
        SUPERREDUCIDO(0.04); // 4% - pan, leche, libros

        private final double tasa;

        TipoIVA(double tasa) {
            this.tasa = tasa;
        }

        public double getTasa() {
            return tasa;
        }
    }

    /**
     * Calcula el precio con IVA general (21%).
     */
    public double calcularConIVA(double precioBase) {
        return calcularConIVA(precioBase, TipoIVA.GENERAL);
    }

    /**
     * Calcula el precio con el tipo de IVA especificado.
     */
    public double calcularConIVA(double precioBase, TipoIVA tipoIVA) {
        validarPrecio(precioBase);
        return precioBase * (1 + tipoIVA.getTasa());
    }

    private void validarPrecio(double precio) {
        if (precio < 0) {
            throw new IllegalArgumentException("El precio no puede ser negativo: " + precio);
        }
    }
}
```

### Las Tres Reglas del TDD (Robert C. Martin)

1. **No escribas código de producción** hasta que hayas escrito un test unitario que falle.
2. **No escribas más de un test unitario** que sea suficiente para fallar (no compilar cuenta como fallar).
3. **No escribas más código de producción** del necesario para pasar el test que falla actualmente.

---

## Patrón AAA (Arrange-Act-Assert)

El patrón AAA es la estructura estándar para organizar tests unitarios. Cada test se divide en tres secciones claramente diferenciadas.

```java
@Test
void debeCalcularElTotalDelCarritoConDescuento() {
    // ========== ARRANGE (Preparar) ==========
    // Preparar todos los datos y dependencias necesarias
    Producto laptop = new Producto("Laptop", 1000.0);
    Producto mouse = new Producto("Mouse", 25.0);
    Carrito carrito = new Carrito();
    carrito.agregar(laptop, 1);
    carrito.agregar(mouse, 2);
    double descuento = 0.10; // 10% de descuento

    // ========== ACT (Actuar) ==========
    // Ejecutar la operación que queremos probar
    double total = carrito.calcularTotal(descuento);

    // ========== ASSERT (Verificar) ==========
    // Verificar que el resultado es el esperado
    // Total sin descuento: 1000 + (25 * 2) = 1050
    // Con 10% descuento: 1050 * 0.90 = 945
    assertEquals(945.0, total, 0.01);
}
```

### Reglas del Patrón AAA

| Sección | Responsabilidad | Recomendación |
|---------|----------------|---------------|
| **Arrange** | Crear objetos, preparar datos, configurar mocks | Puede ocupar varias líneas. Usar @BeforeEach para setup común |
| **Act** | Ejecutar la operación bajo test | Idealmente **una sola línea** |
| **Assert** | Verificar resultados | Puede tener múltiples asserts relacionados |

### Errores Comunes con AAA

```java
// MAL: Mezclar Act y Assert
@Test
void ejemploMalo() {
    Calculadora calc = new Calculadora();
    // Act y Assert mezclados - difícil de leer
    assertEquals(4, calc.sumar(2, 2));
    assertEquals(0, calc.sumar(-1, 1));
    assertEquals(10, calc.sumar(5, 5));
}

// BIEN: Un test por comportamiento con AAA claro
@Test
void debeSumarDosNumerosPositivos() {
    // Arrange
    Calculadora calc = new Calculadora();

    // Act
    int resultado = calc.sumar(2, 2);

    // Assert
    assertEquals(4, resultado);
}

@Test
void debeSumarNumerosConSignosDiferentes() {
    // Arrange
    Calculadora calc = new Calculadora();

    // Act
    int resultado = calc.sumar(-1, 1);

    // Assert
    assertEquals(0, resultado);
}
```

---

## Patrón Given-When-Then

El patrón Given-When-Then es la alternativa BDD (Behavior-Driven Development) al AAA. Se enfoca en el comportamiento desde la perspectiva del negocio.

```java
@Test
void clienteVIPDebeRecibirDescuentoAdicionalEnComprasGrandes() {
    // Given: Un cliente VIP con un carrito de compras superior a 500 euros
    Cliente cliente = new Cliente("Ana", TipoCliente.VIP);
    Carrito carrito = new Carrito();
    carrito.agregar(new Producto("Televisor", 800.0), 1);

    // When: Se calcula el precio final con los descuentos aplicables
    double precioFinal = servicioDescuentos.calcularPrecioFinal(cliente, carrito);

    // Then: El cliente VIP recibe un 15% de descuento por ser VIP
    // y un 5% adicional por compra mayor a 500 euros = 20% total
    assertEquals(640.0, precioFinal, 0.01);
}
```

### Comparación AAA vs Given-When-Then

| AAA | Given-When-Then | Uso Principal |
|-----|----------------|---------------|
| Arrange | Given | Misma función, diferente semántica |
| Act | When | Given-When-Then es más expresivo para negocio |
| Assert | Then | AAA es más técnico y directo |

---

## Principios FIRST

Los tests de calidad siguen los principios FIRST:

```mermaid
graph TB
    FIRST["Principios FIRST"]
    F["F - Fast<br/>Los tests deben ejecutarse rápido"]
    I["I - Independent<br/>Los tests no dependen entre sí"]
    R["R - Repeatable<br/>Mismo resultado cada vez"]
    S["S - Self-validating<br/>Pasan o fallan sin intervención humana"]
    T["T - Timely<br/>Se escriben a tiempo (idealmente antes del código)"]

    FIRST --> F
    FIRST --> I
    FIRST --> R
    FIRST --> S
    FIRST --> T

    style FIRST fill:#3498db,color:#fff
    style F fill:#2ecc71,color:#fff
    style I fill:#2ecc71,color:#fff
    style R fill:#2ecc71,color:#fff
    style S fill:#2ecc71,color:#fff
    style T fill:#2ecc71,color:#fff
```

| Principio | Descripción | Anti-patrón |
|-----------|-------------|-------------|
| **Fast** | Ejecutar en milisegundos | Tests que acceden a BD real en unitarios |
| **Independent** | Sin dependencias entre tests | Test B depende de que test A se ejecute primero |
| **Repeatable** | Mismo resultado siempre | Tests que dependen de la hora actual o de datos externos |
| **Self-validating** | Resultado binario: pasa/falla | Tests que requieren revisar logs manualmente |
| **Timely** | Escritos oportunamente | Tests escritos meses después del código |

---

## Estructura de un Proyecto con Tests

```
mi-proyecto-spring-boot/
├── src/
│   ├── main/
│   │   └── java/
│   │       └── com/ejemplo/
│   │           ├── controller/
│   │           │   └── UsuarioController.java
│   │           ├── service/
│   │           │   ├── UsuarioService.java
│   │           │   └── impl/
│   │           │       └── UsuarioServiceImpl.java
│   │           ├── repository/
│   │           │   └── UsuarioRepository.java
│   │           ├── model/
│   │           │   └── Usuario.java
│   │           └── dto/
│   │               └── UsuarioDTO.java
│   └── test/
│       ├── java/
│       │   └── com/ejemplo/
│       │       ├── controller/
│       │       │   └── UsuarioControllerTest.java    <-- @WebMvcTest
│       │       ├── service/
│       │       │   └── UsuarioServiceTest.java       <-- Unitario con Mockito
│       │       ├── repository/
│       │       │   └── UsuarioRepositoryTest.java    <-- @DataJpaTest
│       │       └── integration/
│       │           └── UsuarioIntegrationTest.java   <-- @SpringBootTest
│       └── resources/
│           ├── application-test.yml                  <-- Config para tests
│           └── data/
│               └── usuarios-test.sql                 <-- Datos de prueba
├── pom.xml
└── README.md
```

### Convenciones de Nombres para Tests

| Convención | Ejemplo | Cuándo usar |
|-----------|---------|-------------|
| `should_ExpectedBehavior_When_Condition` | `should_ThrowException_When_NullInput` | Proyectos internacionales |
| `debeComportamiento_CuandoCondicion` | `debeLanzarExcepcion_CuandoInputNull` | Proyectos en español |
| `metodoUnderTest_escenario_resultadoEsperado` | `calcularTotal_conDescuento_retornaMontoReducido` | Muy descriptivo |
| `givenX_whenY_thenZ` | `givenClienteVIP_whenCompra_thenDescuento` | Estilo BDD |

---

## Ejercicios

### Ejercicio 1: Identificar tipos de test
Clasifica cada escenario como test unitario, de integración o E2E:
- a) Verificar que un método de utilidad convierte correctamente una fecha.
- b) Verificar que un servicio guarda un registro en la base de datos real.
- c) Verificar que un usuario puede registrarse a través de la interfaz web.
- d) Verificar que un repositorio ejecuta correctamente una query personalizada.

### Ejercicio 2: Aplicar TDD
Implementa con TDD una clase `ValidadorEmail` que tenga un método `esValido(String email)` que retorne `true` o `false`. Escribe los tests primero para estos casos:
- Email válido: "usuario@dominio.com"
- Email sin arroba: "usuariodominio.com"
- Email sin dominio: "usuario@"
- Email nulo: null
- Email vacío: ""

### Ejercicio 3: Patrón AAA
Reescribe el siguiente test aplicando correctamente el patrón AAA:
```java
@Test
void test1() {
    assertEquals("HOLA", new StringUtils().toUpperCase("hola"));
}
```

### Ejercicio 4: Principios FIRST
Identifica qué principio FIRST viola cada uno de estos tests y explica cómo corregirlo:
- Un test que consulta una API externa de clima para verificar la temperatura.
- Un test que solo pasa si se ejecuta después de otro test que inserta datos.
- Un test que imprime el resultado por consola y el desarrollador verifica visualmente.

---

## FAQ y Errores en Entrevistas

### Preguntas Frecuentes

**P: ¿Cuál es la diferencia entre un test unitario y uno de integración?**
R: Un test unitario prueba una unidad de código aislada, usando mocks para las dependencias. Un test de integración verifica la interacción entre múltiples componentes reales (por ejemplo, servicio + repositorio + base de datos).

**P: ¿TDD es obligatorio?**
R: No es obligatorio, pero es una práctica recomendada. Muchos equipos profesionales lo usan. En entrevistas, saber explicar el ciclo Red-Green-Refactor es importante.

**P: ¿Cuántos asserts debería tener un test?**
R: Idealmente, un test verifica un solo comportamiento. Puede tener múltiples asserts si todos validan aspectos del mismo resultado. Evita tests que verifican múltiples comportamientos no relacionados.

**P: ¿Los tests se cuentan como deuda técnica?**
R: Los tests mal escritos sí son deuda técnica. Tests bien escritos la reducen. Un test que nadie entiende o que falla intermitentemente es peor que no tener test.

### Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Decir que los tests unitarios usan base de datos real | Los unitarios usan mocks; los de integración usan BD real |
| Confundir TDD con "escribir tests" | TDD es una metodología completa: Red-Green-Refactor |
| Decir que 100% de cobertura garantiza calidad | La cobertura es una métrica, no una garantía de calidad |
| No conocer la pirámide de testing | Concepto fundamental que demuestra experiencia |
| Pensar que los tests E2E reemplazan a los unitarios | Cada nivel de la pirámide tiene su propósito |
| Mezclar AAA en los tests | Las secciones deben estar claramente separadas |

### Checklist de Fundamentos

- [ ] Entiendo la pirámide de testing y la distribución ideal
- [ ] Puedo explicar TDD y su ciclo Red-Green-Refactor
- [ ] Aplico el patrón AAA en todos mis tests
- [ ] Conozco los principios FIRST
- [ ] Sé diferenciar tests unitarios, de integración y E2E
- [ ] Puedo nombrar tests de forma descriptiva
- [ ] Entiendo la estructura de un proyecto con tests en Spring Boot

---

> **Siguiente:** [02 - JUnit 5](./02-junit5.md) - Aprende la herramienta fundamental para testing en Java.
