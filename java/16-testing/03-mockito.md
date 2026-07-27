# 03 - Mockito: Mocking Framework para Java

## Tabla de Contenidos

- [Introducción a Mockito](#introducción-a-mockito)
- [Conceptos Clave: Mock, Stub, Spy](#conceptos-clave-mock-stub-spy)
- [Configuración](#configuración)
- [@Mock y @InjectMocks](#mock-y-injectmocks)
- [when/thenReturn y when/thenThrow](#whenthenreturn-y-whenthenthrow)
- [Verificaciones con verify](#verificaciones-con-verify)
- [ArgumentCaptor](#argumentcaptor)
- [ArgumentMatchers](#argumentmatchers)
- [Spy: Mocks Parciales](#spy-mocks-parciales)
- [BDD Mockito](#bdd-mockito)
- [Ejercicios](#ejercicios)
- [FAQ y Errores en Entrevistas](#faq-y-errores-en-entrevistas)

---

## Introducción a Mockito

Mockito es el framework de mocking más popular para Java. Permite crear objetos simulados (mocks) que reemplazan las dependencias reales durante los tests unitarios, logrando así el aislamiento necesario para probar una sola unidad de código.

```mermaid
graph LR
    subgraph "Sin Mockito"
        S1["Service"] --> R1["Repository REAL"]
        R1 --> DB1["Base de Datos REAL"]
    end

    subgraph "Con Mockito"
        S2["Service<br/>(bajo test)"] --> R2["Repository MOCK<br/>(simulado por Mockito)"]
        R2 -.->|"No accede a"| DB2["Base de Datos"]
    end

    style R2 fill:#f39c12,color:#fff
    style S2 fill:#27ae60,color:#fff
    style DB2 fill:#e74c3c,color:#fff
```

### ¿Por qué usar Mockito?

| Ventaja | Descripción |
|---------|-------------|
| **Aislamiento** | Prueba una clase sin sus dependencias reales |
| **Velocidad** | No necesita BD, red, ni sistema de archivos |
| **Control** | Define exactamente qué retornan las dependencias |
| **Verificación** | Comprueba que se llamaron los métodos correctos |
| **Determinismo** | Los tests siempre producen el mismo resultado |

---

## Conceptos Clave: Mock, Stub, Spy

```mermaid
graph TB
    TD["Test Doubles<br/>(Objetos de prueba)"]

    MOCK["Mock<br/>Verifica interacciones<br/>¿Se llamó el método?"]
    STUB["Stub<br/>Retorna valores predefinidos<br/>when().thenReturn()"]
    SPY["Spy<br/>Objeto real con<br/>comportamiento parcialmente modificado"]
    DUMMY["Dummy<br/>Se pasa como parámetro<br/>pero no se usa"]
    FAKE["Fake<br/>Implementación simplificada<br/>Ej: BD en memoria"]

    TD --> MOCK
    TD --> STUB
    TD --> SPY
    TD --> DUMMY
    TD --> FAKE

    style MOCK fill:#3498db,color:#fff
    style STUB fill:#27ae60,color:#fff
    style SPY fill:#f39c12,color:#fff
```

| Concepto | Qué hace | Ejemplo en Mockito |
|----------|---------|-------------------|
| **Mock** | Objeto falso sin implementación real | `mock(Repository.class)` |
| **Stub** | Mock configurado para retornar valores | `when(mock.find()).thenReturn(valor)` |
| **Spy** | Objeto real que puede ser parcialmente modificado | `spy(objetoReal)` |
| **Dummy** | Objeto que se pasa pero no se usa | Parámetro que no afecta al test |
| **Fake** | Implementación simplificada | BD H2 en lugar de PostgreSQL |

---

## Configuración

```xml
<!-- Spring Boot Starter Test ya incluye Mockito -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>

<!-- Si necesitas Mockito por separado -->
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-core</artifactId>
    <version>5.11.0</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-junit-jupiter</artifactId>
    <version>5.11.0</version>
    <scope>test</scope>
</dependency>
```

---

## @Mock y @InjectMocks

### Crear Mocks Manualmente

```java
class UsuarioServiceTest {

    @Test
    void debeCrearUsuario() {
        // Crear mock manualmente con Mockito.mock()
        UsuarioRepository mockRepository = mock(UsuarioRepository.class);
        EmailService mockEmailService = mock(EmailService.class);

        // Crear el servicio bajo test inyectando los mocks
        UsuarioService service = new UsuarioService(mockRepository, mockEmailService);

        // Configurar comportamiento del mock
        when(mockRepository.save(any(Usuario.class)))
            .thenReturn(new Usuario(1L, "Juan", "juan@email.com"));

        // Actuar
        Usuario resultado = service.crear(new UsuarioDTO("Juan", "juan@email.com"));

        // Verificar
        assertEquals("Juan", resultado.getNombre());
    }
}
```

### Crear Mocks con Anotaciones (Recomendado)

```java
// @ExtendWith(MockitoExtension.class) habilita las anotaciones de Mockito
@ExtendWith(MockitoExtension.class)
class UsuarioServiceTest {

    // @Mock crea un objeto simulado del tipo especificado
    // Mockito intercepta todas las llamadas a este objeto
    @Mock
    private UsuarioRepository usuarioRepository;

    @Mock
    private EmailService emailService;

    // @InjectMocks crea una instancia real de la clase
    // e inyecta automáticamente los @Mock declarados
    @InjectMocks
    private UsuarioServiceImpl usuarioService;

    @Test
    void debeCrearUsuarioCorrectamente() {
        // Arrange: configurar el mock para que retorne un usuario al guardar
        Usuario usuarioGuardado = new Usuario(1L, "Juan", "juan@email.com");
        when(usuarioRepository.save(any(Usuario.class))).thenReturn(usuarioGuardado);

        // Act: llamar al método del servicio bajo test
        UsuarioDTO dto = new UsuarioDTO("Juan", "juan@email.com");
        Usuario resultado = usuarioService.crear(dto);

        // Assert: verificar el resultado
        assertNotNull(resultado);
        assertEquals(1L, resultado.getId());
        assertEquals("Juan", resultado.getNombre());
    }
}
```

### Cómo Funciona @InjectMocks

```mermaid
graph TB
    subgraph "@InjectMocks: Estrategia de Inyección"
        direction TB
        STEP1["1. Busca constructor con más parámetros"]
        STEP2["2. Si no hay constructor, busca setters"]
        STEP3["3. Si no hay setters, inyecta por campo (reflexión)"]
    end

    STEP1 --> STEP2
    STEP2 --> STEP3

    subgraph "Ejemplo"
        SERVICE["UsuarioServiceImpl<br/>(@InjectMocks)"]
        REPO["UsuarioRepository<br/>(@Mock)"]
        EMAIL["EmailService<br/>(@Mock)"]
    end

    REPO --> SERVICE
    EMAIL --> SERVICE

    style SERVICE fill:#27ae60,color:#fff
    style REPO fill:#f39c12,color:#fff
    style EMAIL fill:#f39c12,color:#fff
```

---

## when/thenReturn y when/thenThrow

### Stubbing: Definir Comportamiento

```java
@ExtendWith(MockitoExtension.class)
class StubbingTest {

    @Mock
    private UsuarioRepository repository;

    @InjectMocks
    private UsuarioServiceImpl service;

    // === when/thenReturn: Retornar un valor ===
    @Test
    void debeBuscarUsuarioPorId() {
        // Arrange: cuando se llame a findById(1L), retornar este usuario
        Usuario usuario = new Usuario(1L, "Ana", "ana@email.com");
        when(repository.findById(1L)).thenReturn(Optional.of(usuario));

        // Act
        Optional<Usuario> resultado = service.buscarPorId(1L);

        // Assert
        assertTrue(resultado.isPresent());
        assertEquals("Ana", resultado.get().getNombre());
    }

    // === Retornar diferentes valores en llamadas sucesivas ===
    @Test
    void debeRetornarDiferentesValoresEnLlamadasSucesivas() {
        // Primera llamada retorna "A", segunda "B", tercera y siguientes "C"
        when(repository.count())
            .thenReturn(0L)     // primera llamada
            .thenReturn(1L)     // segunda llamada
            .thenReturn(5L);    // tercera y siguientes

        assertEquals(0L, repository.count()); // primera
        assertEquals(1L, repository.count()); // segunda
        assertEquals(5L, repository.count()); // tercera
        assertEquals(5L, repository.count()); // cuarta (repite última)
    }

    // === when/thenThrow: Simular excepciones ===
    @Test
    void debeLanzarExcepcionCuandoNoExisteUsuario() {
        // Arrange: cuando se busque un ID inexistente, lanzar excepción
        when(repository.findById(999L))
            .thenThrow(new UsuarioNotFoundException("Usuario no encontrado: 999"));

        // Act & Assert
        UsuarioNotFoundException exception = assertThrows(
            UsuarioNotFoundException.class,
            () -> service.buscarPorId(999L)
        );
        assertEquals("Usuario no encontrado: 999", exception.getMessage());
    }

    // === thenAnswer: Respuesta dinámica basada en los argumentos ===
    @Test
    void debeRetornarRespuestaDinamica() {
        // thenAnswer permite inspeccionar los argumentos y generar respuesta
        when(repository.save(any(Usuario.class))).thenAnswer(invocation -> {
            // Obtener el argumento pasado al método save()
            Usuario usuarioArgumento = invocation.getArgument(0);
            // Simular que la BD le asigna un ID
            usuarioArgumento.setId(42L);
            return usuarioArgumento;
        });

        // Act
        Usuario nuevo = new Usuario(null, "Carlos", "carlos@email.com");
        Usuario guardado = repository.save(nuevo);

        // Assert: el mock le "asignó" el ID 42
        assertEquals(42L, guardado.getId());
        assertEquals("Carlos", guardado.getNombre());
    }

    // === doReturn/when: Alternativa para métodos void ===
    @Test
    void stubbingDeMetodosVoid() {
        // Para métodos void, no se puede usar when().thenReturn()
        // Se usa doNothing(), doThrow(), doAnswer()

        // doNothing: el método void no hace nada (comportamiento por defecto)
        doNothing().when(repository).deleteById(1L);

        // doThrow: el método void lanza una excepción
        doThrow(new RuntimeException("Error al eliminar"))
            .when(repository).deleteById(999L);

        // Verificar que lanza excepción
        assertThrows(RuntimeException.class, () -> repository.deleteById(999L));

        // Verificar que no lanza excepción
        assertDoesNotThrow(() -> repository.deleteById(1L));
    }
}
```

---

## Verificaciones con verify

`verify()` comprueba que se llamaron los métodos esperados con los argumentos correctos.

```java
@ExtendWith(MockitoExtension.class)
class VerificacionesTest {

    @Mock
    private UsuarioRepository repository;

    @Mock
    private EmailService emailService;

    @Mock
    private AuditoriaService auditoriaService;

    @InjectMocks
    private UsuarioServiceImpl service;

    @Test
    void debeGuardarUsuarioYEnviarEmailDeConfirmacion() {
        // Arrange
        UsuarioDTO dto = new UsuarioDTO("Laura", "laura@email.com");
        Usuario usuario = new Usuario(1L, "Laura", "laura@email.com");
        when(repository.save(any(Usuario.class))).thenReturn(usuario);

        // Act
        service.registrar(dto);

        // === verify: Verificar que se llamó al método ===
        // Verifica que save() fue llamado exactamente una vez
        verify(repository).save(any(Usuario.class));

        // Verifica que se envió un email de confirmación
        verify(emailService).enviarConfirmacion("laura@email.com");

        // Verifica que se registró en auditoría
        verify(auditoriaService).registrar(eq("USUARIO_CREADO"), anyString());
    }

    @Test
    void verificarNumeroDeInvocaciones() {
        // Arrange y Act
        when(repository.existsByEmail(anyString())).thenReturn(false);
        service.validarEmails(List.of("a@test.com", "b@test.com", "c@test.com"));

        // === times(n): Verifica cantidad exacta de llamadas ===
        verify(repository, times(3)).existsByEmail(anyString());

        // === never(): Verifica que NUNCA se llamó ===
        verify(repository, never()).deleteById(anyLong());

        // === atLeastOnce(): Al menos una vez ===
        verify(repository, atLeastOnce()).existsByEmail(anyString());

        // === atLeast(n): Al menos n veces ===
        verify(repository, atLeast(2)).existsByEmail(anyString());

        // === atMost(n): Como máximo n veces ===
        verify(repository, atMost(5)).existsByEmail(anyString());
    }

    @Test
    void verificarOrdenDeLlamadas() {
        // Arrange
        when(repository.save(any(Usuario.class)))
            .thenReturn(new Usuario(1L, "Ana", "ana@email.com"));

        // Act
        service.registrar(new UsuarioDTO("Ana", "ana@email.com"));

        // === InOrder: Verificar que los métodos se llamaron en orden ===
        InOrder inOrder = inOrder(repository, emailService, auditoriaService);

        // Primero se guarda
        inOrder.verify(repository).save(any(Usuario.class));
        // Luego se envía el email
        inOrder.verify(emailService).enviarConfirmacion(anyString());
        // Finalmente se audita
        inOrder.verify(auditoriaService).registrar(anyString(), anyString());
    }

    @Test
    void verificarQueNoHuboMasInteracciones() {
        // Arrange
        when(repository.findById(1L))
            .thenReturn(Optional.of(new Usuario(1L, "Test", "test@mail.com")));

        // Act
        service.buscarPorId(1L);

        // Verificar la llamada esperada
        verify(repository).findById(1L);

        // === verifyNoMoreInteractions: No hubo más llamadas al mock ===
        verifyNoMoreInteractions(repository);

        // === verifyNoInteractions: No se interactuó con el mock en absoluto ===
        verifyNoInteractions(emailService);
    }
}
```

---

## ArgumentCaptor

`ArgumentCaptor` permite capturar los argumentos pasados a un método mock para inspeccionarlos posteriormente.

```java
@ExtendWith(MockitoExtension.class)
class ArgumentCaptorTest {

    @Mock
    private UsuarioRepository repository;

    @Mock
    private EmailService emailService;

    @InjectMocks
    private UsuarioServiceImpl service;

    // Declarar el captor como campo
    @Captor
    private ArgumentCaptor<Usuario> usuarioCaptor;

    @Captor
    private ArgumentCaptor<String> emailCaptor;

    @Test
    void debeCapturarElUsuarioGuardado() {
        // Arrange
        when(repository.save(any(Usuario.class)))
            .thenReturn(new Usuario(1L, "María", "maria@email.com"));

        // Act
        service.registrar(new UsuarioDTO("María", "maria@email.com"));

        // Assert: capturar el argumento pasado a save()
        verify(repository).save(usuarioCaptor.capture());

        // Inspeccionar el objeto que se pasó al repositorio
        Usuario usuarioCapturado = usuarioCaptor.getValue();
        assertEquals("María", usuarioCapturado.getNombre());
        assertEquals("maria@email.com", usuarioCapturado.getEmail());
        assertNotNull(usuarioCapturado.getFechaCreacion(),
            "El servicio debe establecer la fecha de creación");
    }

    @Test
    void debeCapturarMultiplesArgumentos() {
        // Arrange
        when(repository.save(any(Usuario.class)))
            .thenAnswer(inv -> {
                Usuario u = inv.getArgument(0);
                u.setId((long) (Math.random() * 1000));
                return u;
            });

        // Act: registrar varios usuarios
        service.registrar(new UsuarioDTO("Ana", "ana@email.com"));
        service.registrar(new UsuarioDTO("Pedro", "pedro@email.com"));

        // Assert: capturar TODOS los argumentos de múltiples invocaciones
        verify(repository, times(2)).save(usuarioCaptor.capture());

        // getAllValues() retorna una lista con todos los argumentos capturados
        List<Usuario> usuariosCapturados = usuarioCaptor.getAllValues();
        assertEquals(2, usuariosCapturados.size());
        assertEquals("Ana", usuariosCapturados.get(0).getNombre());
        assertEquals("Pedro", usuariosCapturados.get(1).getNombre());
    }

    @Test
    void debeCapturarArgumentoDeEmail() {
        // Arrange
        when(repository.save(any(Usuario.class)))
            .thenReturn(new Usuario(1L, "Luis", "luis@email.com"));

        // Act
        service.registrar(new UsuarioDTO("Luis", "luis@email.com"));

        // Assert: capturar el email enviado
        verify(emailService).enviarConfirmacion(emailCaptor.capture());
        assertEquals("luis@email.com", emailCaptor.getValue());
    }

    @Test
    void captorConCreacionInline() {
        // También se puede crear el captor inline
        ArgumentCaptor<Usuario> captor = ArgumentCaptor.forClass(Usuario.class);

        when(repository.save(any(Usuario.class)))
            .thenReturn(new Usuario(1L, "Test", "test@email.com"));

        service.registrar(new UsuarioDTO("Test", "test@email.com"));

        verify(repository).save(captor.capture());
        assertEquals("Test", captor.getValue().getNombre());
    }
}
```

---

## ArgumentMatchers

Los `ArgumentMatchers` permiten definir condiciones flexibles para los argumentos en stubbing y verificaciones.

```java
@ExtendWith(MockitoExtension.class)
class ArgumentMatchersTest {

    @Mock
    private UsuarioRepository repository;

    @InjectMocks
    private UsuarioServiceImpl service;

    @Test
    void matchersBasicos() {
        // any(): cualquier valor (incluido null)
        when(repository.save(any(Usuario.class))).thenReturn(new Usuario());

        // anyLong(), anyString(), anyInt(), etc.: cualquier valor del tipo
        when(repository.findById(anyLong())).thenReturn(Optional.empty());

        // anyList(), anySet(), anyMap(): cualquier colección
        when(repository.findAllById(anyList())).thenReturn(List.of());

        // eq(): valor exacto (necesario cuando se mezcla con otros matchers)
        when(repository.findByNombreAndEmail(eq("Juan"), anyString()))
            .thenReturn(Optional.empty());
    }

    @Test
    void matchersDeString() {
        // contains(): contiene la subcadena
        when(repository.findByEmailContaining(contains("@gmail")))
            .thenReturn(List.of());

        // startsWith() / endsWith()
        when(repository.findByNombreStartingWith(startsWith("Dr.")))
            .thenReturn(List.of());

        // matches(): regex
        when(repository.findByEmailContaining(matches(".*@.*\\.com")))
            .thenReturn(List.of());
    }

    @Test
    void matchersPersonalizados() {
        // argThat(): matcher personalizado con lambda
        when(repository.save(argThat(usuario ->
            usuario.getNombre() != null &&
            usuario.getNombre().length() > 2 &&
            usuario.getEmail().contains("@")
        ))).thenReturn(new Usuario(1L, "Válido", "valido@email.com"));

        // Verificar con matcher personalizado
        service.registrar(new UsuarioDTO("Ana", "ana@email.com"));

        verify(repository).save(argThat(usuario ->
            usuario.getEmail().equals("ana@email.com")
        ));
    }

    @Test
    void reglaDeMezclaDeMatchers() {
        // REGLA IMPORTANTE: Si usas un matcher, TODOS los argumentos deben ser matchers

        // MAL: mezclar valor literal con matcher
        // when(repository.findByNombreAndEmail("Juan", anyString())) // ERROR!

        // BIEN: usar eq() para el valor literal
        when(repository.findByNombreAndEmail(eq("Juan"), anyString()))
            .thenReturn(Optional.empty());

        // BIEN: todos literales (sin matchers)
        when(repository.findByNombreAndEmail("Juan", "juan@email.com"))
            .thenReturn(Optional.empty());

        // BIEN: todos matchers
        when(repository.findByNombreAndEmail(anyString(), anyString()))
            .thenReturn(Optional.empty());
    }
}
```

---

## Spy: Mocks Parciales

Un `Spy` envuelve un objeto real: por defecto llama a los métodos reales, pero permite sobrescribir algunos.

```java
@ExtendWith(MockitoExtension.class)
class SpyTest {

    // @Spy crea un spy del objeto real
    @Spy
    private List<String> listaReal = new ArrayList<>();

    @Test
    void spyUsaMetodosReales() {
        // Los métodos reales se ejecutan
        listaReal.add("Java");
        listaReal.add("Spring");

        assertEquals(2, listaReal.size()); // Método real
        assertEquals("Java", listaReal.get(0)); // Método real

        // Verificar que se llamaron los métodos reales
        verify(listaReal, times(2)).add(anyString());
    }

    @Test
    void spyPermiteSobrescribirMetodos() {
        // Sobrescribir un método específico
        // IMPORTANTE: para spy usar doReturn().when() en lugar de when().thenReturn()
        doReturn(100).when(listaReal).size();

        listaReal.add("Java"); // Método real, realmente agrega
        assertEquals(100, listaReal.size()); // Método sobrescrito
    }

    @Test
    void spyConServicio() {
        // Spy útil cuando quieres probar un método que llama a otros
        // métodos de la misma clase
        NotificacionService spyService = spy(new NotificacionService());

        // Sobrescribir solo el método de envío externo
        doReturn(true).when(spyService).enviarSMS(anyString(), anyString());

        // El método notificar() es real, pero enviarSMS() es simulado
        boolean resultado = spyService.notificar("123456789", "Hola");

        assertTrue(resultado);
        verify(spyService).enviarSMS("123456789", "Hola");
    }
}
```

### Mock vs Spy

| Característica | Mock | Spy |
|---------------|------|-----|
| **Objeto base** | No tiene implementación real | Envuelve un objeto real |
| **Métodos no configurados** | Retornan valores por defecto (null, 0, false) | Ejecutan la implementación real |
| **Stubbing** | `when().thenReturn()` | `doReturn().when()` (recomendado) |
| **Uso principal** | Reemplazar dependencias externas | Sobrescribir parcialmente un objeto |
| **Cuándo usar** | La mayoría de los casos | Cuando necesitas la lógica real parcial |

---

## BDD Mockito

BDD (Behavior-Driven Development) Mockito ofrece una API con nomenclatura Given-When-Then.

```java
import static org.mockito.BDDMockito.*;

@ExtendWith(MockitoExtension.class)
class BDDMockitoTest {

    @Mock
    private UsuarioRepository repository;

    @InjectMocks
    private UsuarioServiceImpl service;

    @Test
    void debeRetornarUsuarioPorId() {
        // Given (en lugar de when/thenReturn)
        Usuario usuario = new Usuario(1L, "Ana", "ana@email.com");
        given(repository.findById(1L)).willReturn(Optional.of(usuario));

        // When
        Optional<Usuario> resultado = service.buscarPorId(1L);

        // Then (en lugar de verify)
        then(repository).should().findById(1L);
        then(repository).shouldHaveNoMoreInteractions();

        assertThat(resultado).isPresent();
        assertThat(resultado.get().getNombre()).isEqualTo("Ana");
    }

    @Test
    void debeLanzarExcepcionParaIdInexistente() {
        // Given
        given(repository.findById(999L)).willReturn(Optional.empty());

        // When & Then
        assertThrows(UsuarioNotFoundException.class,
            () -> service.buscarPorIdOrThrow(999L));

        then(repository).should().findById(999L);
    }
}
```

### Comparación: Mockito Estándar vs BDD

| Mockito Estándar | BDD Mockito | Fase |
|-----------------|-------------|------|
| `when(mock.method()).thenReturn(val)` | `given(mock.method()).willReturn(val)` | Arrange/Given |
| `when(mock.method()).thenThrow(ex)` | `given(mock.method()).willThrow(ex)` | Arrange/Given |
| `verify(mock).method()` | `then(mock).should().method()` | Assert/Then |
| `verify(mock, never()).method()` | `then(mock).should(never()).method()` | Assert/Then |
| `verifyNoInteractions(mock)` | `then(mock).shouldHaveNoInteractions()` | Assert/Then |

---

## Diagrama Resumen de Mockito

```mermaid
graph TB
    MOCKITO["Mockito Framework"]

    subgraph "Creación"
        MOCK_A["@Mock<br/>Objeto simulado"]
        INJECT["@InjectMocks<br/>Inyecta mocks"]
        SPY_A["@Spy<br/>Mock parcial"]
        CAPTOR_A["@Captor<br/>Captura argumentos"]
    end

    subgraph "Stubbing"
        WHEN["when().thenReturn()"]
        THROW["when().thenThrow()"]
        ANSWER["when().thenAnswer()"]
        DO["doReturn().when()"]
    end

    subgraph "Verificación"
        VERIFY["verify()"]
        TIMES["times(n)"]
        NEVER["never()"]
        ORDER["InOrder"]
        NO_MORE["verifyNoMoreInteractions()"]
    end

    subgraph "Matchers"
        ANY["any(), anyString()"]
        EQ["eq()"]
        ARG["argThat()"]
    end

    MOCKITO --> MOCK_A
    MOCKITO --> INJECT
    MOCKITO --> SPY_A
    MOCKITO --> CAPTOR_A
    MOCKITO --> WHEN
    MOCKITO --> VERIFY
    MOCKITO --> ANY

    style MOCKITO fill:#3498db,color:#fff
```

---

## Ejercicios

### Ejercicio 1: Servicio con Mock
Crea un `ProductoService` que dependa de `ProductoRepository`. Escribe tests usando `@Mock` y `@InjectMocks` para los métodos: `buscarPorId()`, `guardar()`, `eliminar()`, `buscarTodos()`.

### Ejercicio 2: Verificaciones
Escribe un test que verifique que al crear un pedido (`PedidoService.crear()`), se llama exactamente una vez a `inventarioService.reservar()`, al menos una vez a `notificacionService.notificar()`, y nunca a `devolucionService.procesar()`.

### Ejercicio 3: ArgumentCaptor
Usa `ArgumentCaptor` para capturar el objeto `Email` que el servicio pasa a `emailService.enviar()`. Verifica que el asunto, destinatario y cuerpo del email son correctos.

### Ejercicio 4: Tests Parametrizados con Mockito
Combina `@ParameterizedTest` con Mockito para probar que `descuentoService.calcular()` retorna el descuento correcto para diferentes tipos de cliente (REGULAR, PREMIUM, VIP).

### Ejercicio 5: Spy
Crea un test usando `@Spy` para una clase `CacheService` donde quieres probar el método `obtenerConCache()` sin hacer la llamada real a `buscarEnBD()`.

---

## FAQ y Errores en Entrevistas

### Preguntas Frecuentes

**P: ¿Cuál es la diferencia entre @Mock y @MockBean?**
R: `@Mock` es de Mockito y crea un mock simple sin contexto de Spring. `@MockBean` es de Spring Boot y reemplaza un bean real en el ApplicationContext de Spring. Usa `@Mock` para tests unitarios y `@MockBean` para tests de integración con Spring.

**P: ¿Puedo mockear métodos estáticos?**
R: Sí, desde Mockito 3.4+ con `mockStatic()`. Pero si necesitas mockear estáticos frecuentemente, probablemente tu diseño necesita mejoras.

**P: ¿Puedo mockear clases finales?**
R: Sí, desde Mockito 2+, si habilitas la extensión en `src/test/resources/mockito-extensions/org.mockito.plugins.MockMaker` con el contenido `mock-maker-inline`. En versiones recientes viene habilitado por defecto.

**P: ¿Por qué usar doReturn().when() en lugar de when().thenReturn() para spies?**
R: Con `when(spy.metodo()).thenReturn()`, el método real se ejecuta primero (puede causar efectos secundarios). Con `doReturn().when(spy).metodo()`, el método real nunca se ejecuta.

### Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| No usar `@ExtendWith(MockitoExtension.class)` | Necesario para que las anotaciones `@Mock`, `@InjectMocks` funcionen |
| Mezclar matchers con valores literales | Si usas un matcher, todos deben ser matchers: usar `eq()` |
| Usar `when().thenReturn()` con spy | Usar `doReturn().when()` para evitar ejecución real |
| No verificar interacciones | Los mocks deben verificarse, no solo configurarse |
| Mockear la clase bajo test | Se mockean las dependencias, no la clase que estamos probando |
| Olvidar que `@InjectMocks` crea instancia real | Es la clase bajo test, no un mock |

### Checklist de Mockito

- [ ] Entiendo la diferencia entre Mock, Stub y Spy
- [ ] Sé usar `@Mock` y `@InjectMocks` correctamente
- [ ] Domino `when().thenReturn()` y `when().thenThrow()`
- [ ] Sé verificar invocaciones con `verify()`
- [ ] Puedo usar `ArgumentCaptor` para inspeccionar argumentos
- [ ] Conozco los `ArgumentMatchers` principales
- [ ] Entiendo cuándo usar Spy vs Mock
- [ ] Conozco BDD Mockito (given/then)
- [ ] Sé la diferencia entre `@Mock` y `@MockBean`

---

> **Siguiente:** [04 - Testing de Servicios](./04-service-test.md) - Aplica Mockito en tests reales de servicios Spring.
