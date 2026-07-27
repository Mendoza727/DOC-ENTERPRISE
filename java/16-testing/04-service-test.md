# 04 - Testing de Servicios Spring Boot

## Tabla de Contenidos

- [Introducción](#introducción)
- [Estructura de un Servicio Testeable](#estructura-de-un-servicio-testeable)
- [Mocking de Repositorios](#mocking-de-repositorios)
- [Tests de Métodos CRUD](#tests-de-métodos-crud)
- [Tests de Lógica de Negocio](#tests-de-lógica-de-negocio)
- [Tests de Excepciones](#tests-de-excepciones)
- [Tests con Múltiples Dependencias](#tests-con-múltiples-dependencias)
- [Patrones Comunes en Service Tests](#patrones-comunes-en-service-tests)
- [Ejercicios](#ejercicios)
- [FAQ y Errores en Entrevistas](#faq-y-errores-en-entrevistas)

---

## Introducción

El testing de servicios es la columna vertebral de los tests unitarios en una aplicación Spring Boot. Los servicios contienen la lógica de negocio y son la capa más importante de probar. En esta sección, aprenderás a testear servicios usando Mockito para simular las dependencias (repositorios, otros servicios, clientes HTTP, etc.).

```mermaid
graph TB
    subgraph "Capa bajo test"
        SERVICE["UsuarioService<br/>(clase bajo test)"]
    end

    subgraph "Dependencias mockeadas"
        REPO["UsuarioRepository<br/>(@Mock)"]
        EMAIL["EmailService<br/>(@Mock)"]
        MAPPER["UsuarioMapper<br/>(@Mock)"]
    end

    SERVICE --> REPO
    SERVICE --> EMAIL
    SERVICE --> MAPPER

    style SERVICE fill:#27ae60,color:#fff
    style REPO fill:#f39c12,color:#fff
    style EMAIL fill:#f39c12,color:#fff
    style MAPPER fill:#f39c12,color:#fff
```

---

## Estructura de un Servicio Testeable

### El Servicio a Testear

```java
// Servicio con inyección por constructor (más testeable que @Autowired en campo)
@Service
public class UsuarioServiceImpl implements UsuarioService {

    private final UsuarioRepository usuarioRepository;
    private final EmailService emailService;
    private final UsuarioMapper usuarioMapper;
    private final PasswordEncoder passwordEncoder;

    // Inyección por constructor: facilita el testing
    // No necesita @Autowired en Spring 4.3+ con un solo constructor
    public UsuarioServiceImpl(
            UsuarioRepository usuarioRepository,
            EmailService emailService,
            UsuarioMapper usuarioMapper,
            PasswordEncoder passwordEncoder) {
        this.usuarioRepository = usuarioRepository;
        this.emailService = emailService;
        this.usuarioMapper = usuarioMapper;
        this.passwordEncoder = passwordEncoder;
    }

    @Override
    @Transactional
    public UsuarioResponseDTO crear(UsuarioCreateDTO dto) {
        // Verificar que el email no exista
        if (usuarioRepository.existsByEmail(dto.getEmail())) {
            throw new EmailDuplicadoException("El email ya está registrado: " + dto.getEmail());
        }

        // Mapear DTO a entidad
        Usuario usuario = usuarioMapper.toEntity(dto);
        usuario.setPassword(passwordEncoder.encode(dto.getPassword()));
        usuario.setFechaCreacion(LocalDateTime.now());
        usuario.setActivo(true);

        // Guardar en base de datos
        Usuario guardado = usuarioRepository.save(usuario);

        // Enviar email de bienvenida
        emailService.enviarBienvenida(guardado.getEmail(), guardado.getNombre());

        // Retornar DTO de respuesta
        return usuarioMapper.toResponseDTO(guardado);
    }

    @Override
    public UsuarioResponseDTO buscarPorId(Long id) {
        Usuario usuario = usuarioRepository.findById(id)
            .orElseThrow(() -> new UsuarioNotFoundException("Usuario no encontrado: " + id));
        return usuarioMapper.toResponseDTO(usuario);
    }

    @Override
    public Page<UsuarioResponseDTO> listarTodos(Pageable pageable) {
        return usuarioRepository.findAll(pageable)
            .map(usuarioMapper::toResponseDTO);
    }

    @Override
    @Transactional
    public UsuarioResponseDTO actualizar(Long id, UsuarioUpdateDTO dto) {
        Usuario usuario = usuarioRepository.findById(id)
            .orElseThrow(() -> new UsuarioNotFoundException("Usuario no encontrado: " + id));

        usuarioMapper.updateEntity(dto, usuario);
        Usuario actualizado = usuarioRepository.save(usuario);
        return usuarioMapper.toResponseDTO(actualizado);
    }

    @Override
    @Transactional
    public void eliminar(Long id) {
        if (!usuarioRepository.existsById(id)) {
            throw new UsuarioNotFoundException("Usuario no encontrado: " + id);
        }
        usuarioRepository.deleteById(id);
    }
}
```

---

## Mocking de Repositorios

### Clase de Test Completa

```java
@ExtendWith(MockitoExtension.class)
class UsuarioServiceImplTest {

    // Mocks de todas las dependencias del servicio
    @Mock
    private UsuarioRepository usuarioRepository;

    @Mock
    private EmailService emailService;

    @Mock
    private UsuarioMapper usuarioMapper;

    @Mock
    private PasswordEncoder passwordEncoder;

    // La clase bajo test con los mocks inyectados
    @InjectMocks
    private UsuarioServiceImpl usuarioService;

    // Captores para verificar argumentos
    @Captor
    private ArgumentCaptor<Usuario> usuarioCaptor;

    // Datos de prueba reutilizables
    private Usuario usuarioBase;
    private UsuarioCreateDTO createDTO;
    private UsuarioResponseDTO responseDTO;

    @BeforeEach
    void setUp() {
        // Preparar datos comunes para los tests
        usuarioBase = Usuario.builder()
            .id(1L)
            .nombre("Juan García")
            .email("juan@email.com")
            .password("encodedPassword123")
            .activo(true)
            .fechaCreacion(LocalDateTime.of(2024, 1, 15, 10, 30))
            .build();

        createDTO = new UsuarioCreateDTO();
        createDTO.setNombre("Juan García");
        createDTO.setEmail("juan@email.com");
        createDTO.setPassword("password123");

        responseDTO = new UsuarioResponseDTO();
        responseDTO.setId(1L);
        responseDTO.setNombre("Juan García");
        responseDTO.setEmail("juan@email.com");
    }
}
```

---

## Tests de Métodos CRUD

### Test de Creación

```java
@Nested
@DisplayName("Tests del método crear()")
class CrearTests {

    @Test
    @DisplayName("Debe crear un usuario correctamente cuando los datos son válidos")
    void debeCrearUsuarioCorrectamente() {
        // Arrange: configurar todos los mocks necesarios
        when(usuarioRepository.existsByEmail("juan@email.com")).thenReturn(false);
        when(usuarioMapper.toEntity(createDTO)).thenReturn(usuarioBase);
        when(passwordEncoder.encode("password123")).thenReturn("encodedPassword123");
        when(usuarioRepository.save(any(Usuario.class))).thenReturn(usuarioBase);
        when(usuarioMapper.toResponseDTO(usuarioBase)).thenReturn(responseDTO);

        // Act: ejecutar el método bajo test
        UsuarioResponseDTO resultado = usuarioService.crear(createDTO);

        // Assert: verificar el resultado
        assertNotNull(resultado);
        assertEquals(1L, resultado.getId());
        assertEquals("Juan García", resultado.getNombre());
        assertEquals("juan@email.com", resultado.getEmail());

        // Verificar interacciones con los mocks
        verify(usuarioRepository).existsByEmail("juan@email.com");
        verify(passwordEncoder).encode("password123");
        verify(usuarioRepository).save(any(Usuario.class));
        verify(emailService).enviarBienvenida("juan@email.com", "Juan García");
        verify(usuarioMapper).toResponseDTO(usuarioBase);
    }

    @Test
    @DisplayName("Debe lanzar excepción cuando el email ya existe")
    void debeLanzarExcepcionCuandoEmailDuplicado() {
        // Arrange: el email ya existe en la base de datos
        when(usuarioRepository.existsByEmail("juan@email.com")).thenReturn(true);

        // Act & Assert
        EmailDuplicadoException exception = assertThrows(
            EmailDuplicadoException.class,
            () -> usuarioService.crear(createDTO)
        );

        assertEquals("El email ya está registrado: juan@email.com", exception.getMessage());

        // Verificar que NO se intentó guardar ni enviar email
        verify(usuarioRepository, never()).save(any());
        verify(emailService, never()).enviarBienvenida(anyString(), anyString());
    }

    @Test
    @DisplayName("Debe encriptar el password antes de guardar")
    void debeEncriptarPasswordAntesDeGuardar() {
        // Arrange
        when(usuarioRepository.existsByEmail(anyString())).thenReturn(false);
        when(usuarioMapper.toEntity(any())).thenReturn(new Usuario());
        when(passwordEncoder.encode("password123")).thenReturn("$2a$10$encrypted");
        when(usuarioRepository.save(any(Usuario.class))).thenReturn(usuarioBase);
        when(usuarioMapper.toResponseDTO(any())).thenReturn(responseDTO);

        // Act
        usuarioService.crear(createDTO);

        // Assert: capturar el usuario que se guardó
        verify(usuarioRepository).save(usuarioCaptor.capture());
        Usuario usuarioGuardado = usuarioCaptor.getValue();

        // Verificar que el password fue encriptado
        assertEquals("$2a$10$encrypted", usuarioGuardado.getPassword());
        // Verificar que la fecha de creación fue establecida
        assertNotNull(usuarioGuardado.getFechaCreacion());
        // Verificar que el usuario está activo
        assertTrue(usuarioGuardado.isActivo());
    }
}
```

### Test de Búsqueda por ID

```java
@Nested
@DisplayName("Tests del método buscarPorId()")
class BuscarPorIdTests {

    @Test
    @DisplayName("Debe retornar el usuario cuando existe")
    void debeRetornarUsuarioCuandoExiste() {
        // Arrange
        when(usuarioRepository.findById(1L)).thenReturn(Optional.of(usuarioBase));
        when(usuarioMapper.toResponseDTO(usuarioBase)).thenReturn(responseDTO);

        // Act
        UsuarioResponseDTO resultado = usuarioService.buscarPorId(1L);

        // Assert
        assertNotNull(resultado);
        assertEquals("Juan García", resultado.getNombre());
        verify(usuarioRepository).findById(1L);
    }

    @Test
    @DisplayName("Debe lanzar UsuarioNotFoundException cuando no existe")
    void debeLanzarExcepcionCuandoNoExiste() {
        // Arrange
        when(usuarioRepository.findById(999L)).thenReturn(Optional.empty());

        // Act & Assert
        UsuarioNotFoundException exception = assertThrows(
            UsuarioNotFoundException.class,
            () -> usuarioService.buscarPorId(999L)
        );

        assertEquals("Usuario no encontrado: 999", exception.getMessage());
        verify(usuarioRepository).findById(999L);
        verifyNoInteractions(usuarioMapper); // No se debe mapear si no existe
    }
}
```

### Test de Listado con Paginación

```java
@Nested
@DisplayName("Tests del método listarTodos()")
class ListarTodosTests {

    @Test
    @DisplayName("Debe retornar una página de usuarios")
    void debeRetornarPaginaDeUsuarios() {
        // Arrange: crear una página simulada con 2 usuarios
        Usuario usuario1 = Usuario.builder().id(1L).nombre("Ana").email("ana@email.com").build();
        Usuario usuario2 = Usuario.builder().id(2L).nombre("Pedro").email("pedro@email.com").build();

        Page<Usuario> paginaUsuarios = new PageImpl<>(
            List.of(usuario1, usuario2),
            PageRequest.of(0, 10),
            2 // total de elementos
        );

        when(usuarioRepository.findAll(any(Pageable.class))).thenReturn(paginaUsuarios);

        // Configurar el mapper para cada usuario
        UsuarioResponseDTO dto1 = new UsuarioResponseDTO(1L, "Ana", "ana@email.com");
        UsuarioResponseDTO dto2 = new UsuarioResponseDTO(2L, "Pedro", "pedro@email.com");
        when(usuarioMapper.toResponseDTO(usuario1)).thenReturn(dto1);
        when(usuarioMapper.toResponseDTO(usuario2)).thenReturn(dto2);

        // Act
        Page<UsuarioResponseDTO> resultado = usuarioService.listarTodos(PageRequest.of(0, 10));

        // Assert
        assertNotNull(resultado);
        assertEquals(2, resultado.getTotalElements());
        assertEquals(1, resultado.getTotalPages());
        assertEquals(2, resultado.getContent().size());
        assertEquals("Ana", resultado.getContent().get(0).getNombre());
        assertEquals("Pedro", resultado.getContent().get(1).getNombre());
    }

    @Test
    @DisplayName("Debe retornar página vacía cuando no hay usuarios")
    void debeRetornarPaginaVacia() {
        // Arrange
        Page<Usuario> paginaVacia = new PageImpl<>(
            List.of(), PageRequest.of(0, 10), 0
        );
        when(usuarioRepository.findAll(any(Pageable.class))).thenReturn(paginaVacia);

        // Act
        Page<UsuarioResponseDTO> resultado = usuarioService.listarTodos(PageRequest.of(0, 10));

        // Assert
        assertNotNull(resultado);
        assertEquals(0, resultado.getTotalElements());
        assertTrue(resultado.getContent().isEmpty());
    }
}
```

### Test de Actualización

```java
@Nested
@DisplayName("Tests del método actualizar()")
class ActualizarTests {

    @Test
    @DisplayName("Debe actualizar un usuario existente")
    void debeActualizarUsuarioExistente() {
        // Arrange
        UsuarioUpdateDTO updateDTO = new UsuarioUpdateDTO();
        updateDTO.setNombre("Juan Actualizado");

        Usuario usuarioActualizado = Usuario.builder()
            .id(1L)
            .nombre("Juan Actualizado")
            .email("juan@email.com")
            .build();

        UsuarioResponseDTO responseDTOActualizado = new UsuarioResponseDTO(
            1L, "Juan Actualizado", "juan@email.com"
        );

        when(usuarioRepository.findById(1L)).thenReturn(Optional.of(usuarioBase));
        doNothing().when(usuarioMapper).updateEntity(updateDTO, usuarioBase);
        when(usuarioRepository.save(usuarioBase)).thenReturn(usuarioActualizado);
        when(usuarioMapper.toResponseDTO(usuarioActualizado)).thenReturn(responseDTOActualizado);

        // Act
        UsuarioResponseDTO resultado = usuarioService.actualizar(1L, updateDTO);

        // Assert
        assertNotNull(resultado);
        assertEquals("Juan Actualizado", resultado.getNombre());

        // Verificar flujo completo
        InOrder inOrder = inOrder(usuarioRepository, usuarioMapper);
        inOrder.verify(usuarioRepository).findById(1L);
        inOrder.verify(usuarioMapper).updateEntity(updateDTO, usuarioBase);
        inOrder.verify(usuarioRepository).save(usuarioBase);
        inOrder.verify(usuarioMapper).toResponseDTO(usuarioActualizado);
    }

    @Test
    @DisplayName("Debe lanzar excepción al actualizar usuario inexistente")
    void debeLanzarExcepcionAlActualizarInexistente() {
        // Arrange
        when(usuarioRepository.findById(999L)).thenReturn(Optional.empty());

        // Act & Assert
        assertThrows(UsuarioNotFoundException.class,
            () -> usuarioService.actualizar(999L, new UsuarioUpdateDTO()));

        verify(usuarioRepository, never()).save(any());
    }
}
```

### Test de Eliminación

```java
@Nested
@DisplayName("Tests del método eliminar()")
class EliminarTests {

    @Test
    @DisplayName("Debe eliminar un usuario existente")
    void debeEliminarUsuarioExistente() {
        // Arrange
        when(usuarioRepository.existsById(1L)).thenReturn(true);
        doNothing().when(usuarioRepository).deleteById(1L);

        // Act
        assertDoesNotThrow(() -> usuarioService.eliminar(1L));

        // Assert
        verify(usuarioRepository).existsById(1L);
        verify(usuarioRepository).deleteById(1L);
    }

    @Test
    @DisplayName("Debe lanzar excepción al eliminar usuario inexistente")
    void debeLanzarExcepcionAlEliminarInexistente() {
        // Arrange
        when(usuarioRepository.existsById(999L)).thenReturn(false);

        // Act & Assert
        assertThrows(UsuarioNotFoundException.class,
            () -> usuarioService.eliminar(999L));

        verify(usuarioRepository, never()).deleteById(anyLong());
    }
}
```

---

## Tests de Lógica de Negocio

```java
@ExtendWith(MockitoExtension.class)
class PedidoServiceTest {

    @Mock
    private PedidoRepository pedidoRepository;

    @Mock
    private ProductoRepository productoRepository;

    @Mock
    private InventarioService inventarioService;

    @InjectMocks
    private PedidoServiceImpl pedidoService;

    @Test
    @DisplayName("Debe calcular el total del pedido con descuento por volumen")
    void debeCalcularTotalConDescuentoPorVolumen() {
        // Arrange: pedido con más de 10 unidades = 10% descuento
        Producto producto = new Producto(1L, "Camiseta", 20.0);
        PedidoItemDTO item = new PedidoItemDTO(1L, 15); // 15 unidades

        when(productoRepository.findById(1L)).thenReturn(Optional.of(producto));
        when(inventarioService.verificarDisponibilidad(1L, 15)).thenReturn(true);
        when(pedidoRepository.save(any(Pedido.class))).thenAnswer(inv -> {
            Pedido p = inv.getArgument(0);
            p.setId(1L);
            return p;
        });

        // Act
        PedidoResponseDTO resultado = pedidoService.crear(
            new PedidoCreateDTO(List.of(item))
        );

        // Assert: 15 * 20.0 = 300, con 10% descuento = 270
        assertEquals(270.0, resultado.getTotal(), 0.01);
    }

    @Test
    @DisplayName("Debe rechazar pedido si no hay stock suficiente")
    void debeRechazarPedidoSinStock() {
        // Arrange
        when(productoRepository.findById(1L))
            .thenReturn(Optional.of(new Producto(1L, "Laptop", 1000.0)));
        when(inventarioService.verificarDisponibilidad(1L, 100))
            .thenReturn(false); // no hay 100 unidades

        PedidoItemDTO item = new PedidoItemDTO(1L, 100);

        // Act & Assert
        StockInsuficienteException exception = assertThrows(
            StockInsuficienteException.class,
            () -> pedidoService.crear(new PedidoCreateDTO(List.of(item)))
        );

        assertTrue(exception.getMessage().contains("stock insuficiente"));
        verify(pedidoRepository, never()).save(any());
    }
}
```

---

## Tests de Excepciones

```java
@Nested
@DisplayName("Tests de manejo de excepciones")
class ExcepcionesTests {

    @Test
    @DisplayName("Debe propagar excepción del repositorio")
    void debePropagaExcepcionDelRepositorio() {
        // Arrange: el repositorio lanza una excepción de BD
        when(usuarioRepository.save(any(Usuario.class)))
            .thenThrow(new DataIntegrityViolationException("Constraint violation"));

        when(usuarioRepository.existsByEmail(anyString())).thenReturn(false);
        when(usuarioMapper.toEntity(any())).thenReturn(new Usuario());
        when(passwordEncoder.encode(anyString())).thenReturn("encoded");

        // Act & Assert
        assertThrows(DataIntegrityViolationException.class,
            () -> usuarioService.crear(createDTO));
    }

    @Test
    @DisplayName("Debe manejar timeout del servicio de email")
    void debeManejarTimeoutDeEmail() {
        // Arrange
        when(usuarioRepository.existsByEmail(anyString())).thenReturn(false);
        when(usuarioMapper.toEntity(any())).thenReturn(usuarioBase);
        when(passwordEncoder.encode(anyString())).thenReturn("encoded");
        when(usuarioRepository.save(any())).thenReturn(usuarioBase);

        // El email service lanza timeout, pero el usuario ya está guardado
        doThrow(new EmailSendException("Timeout"))
            .when(emailService).enviarBienvenida(anyString(), anyString());

        when(usuarioMapper.toResponseDTO(any())).thenReturn(responseDTO);

        // Dependiendo de la implementación, puede o no propagar la excepción
        // Si el servicio maneja la excepción internamente:
        // UsuarioResponseDTO resultado = usuarioService.crear(createDTO);
        // assertNotNull(resultado); // El usuario se creó a pesar del fallo de email

        // Si el servicio propaga la excepción:
        assertThrows(EmailSendException.class, () -> usuarioService.crear(createDTO));
    }
}
```

---

## Tests con Múltiples Dependencias

```java
@ExtendWith(MockitoExtension.class)
class TransferenciaServiceTest {

    @Mock
    private CuentaRepository cuentaRepository;

    @Mock
    private TransferenciaRepository transferenciaRepository;

    @Mock
    private NotificacionService notificacionService;

    @Mock
    private AuditoriaService auditoriaService;

    @Mock
    private LimiteService limiteService;

    @InjectMocks
    private TransferenciaServiceImpl transferenciaService;

    @Test
    @DisplayName("Debe realizar transferencia exitosa entre dos cuentas")
    void debeRealizarTransferenciaExitosa() {
        // Arrange
        Cuenta origen = new Cuenta(1L, "ES1234", new BigDecimal("1000.00"));
        Cuenta destino = new Cuenta(2L, "ES5678", new BigDecimal("500.00"));
        BigDecimal monto = new BigDecimal("200.00");

        when(cuentaRepository.findByNumero("ES1234")).thenReturn(Optional.of(origen));
        when(cuentaRepository.findByNumero("ES5678")).thenReturn(Optional.of(destino));
        when(limiteService.verificarLimiteDiario(1L, monto)).thenReturn(true);
        when(transferenciaRepository.save(any())).thenAnswer(inv -> {
            Transferencia t = inv.getArgument(0);
            t.setId(1L);
            return t;
        });

        // Act
        TransferenciaDTO dto = new TransferenciaDTO("ES1234", "ES5678", monto);
        TransferenciaResponseDTO resultado = transferenciaService.transferir(dto);

        // Assert
        assertNotNull(resultado);

        // Verificar que los saldos se actualizaron correctamente
        verify(cuentaRepository, times(2)).save(any(Cuenta.class));

        // Verificar que se notificó a ambas partes
        verify(notificacionService).notificar(eq(1L), contains("débito"));
        verify(notificacionService).notificar(eq(2L), contains("crédito"));

        // Verificar que se registró en auditoría
        verify(auditoriaService).registrar(eq("TRANSFERENCIA"), anyString());
    }

    @Test
    @DisplayName("Debe rechazar transferencia si excede límite diario")
    void debeRechazarSiExcedeLimiteDiario() {
        // Arrange
        Cuenta origen = new Cuenta(1L, "ES1234", new BigDecimal("10000.00"));
        BigDecimal monto = new BigDecimal("5001.00"); // excede límite

        when(cuentaRepository.findByNumero("ES1234")).thenReturn(Optional.of(origen));
        when(cuentaRepository.findByNumero("ES5678")).thenReturn(Optional.of(new Cuenta()));
        when(limiteService.verificarLimiteDiario(1L, monto)).thenReturn(false);

        // Act & Assert
        assertThrows(LimiteExcedidoException.class,
            () -> transferenciaService.transferir(
                new TransferenciaDTO("ES1234", "ES5678", monto)));

        // No se debe guardar nada
        verify(transferenciaRepository, never()).save(any());
        verify(notificacionService, never()).notificar(anyLong(), anyString());
    }
}
```

---

## Patrones Comunes en Service Tests

```mermaid
graph TB
    subgraph "Patrones de Test de Servicio"
        P1["Patrón Builder<br/>Crear objetos de prueba"]
        P2["Patrón Object Mother<br/>Fábrica de datos de test"]
        P3["Patrón @Nested<br/>Agrupar por método"]
        P4["Patrón @BeforeEach<br/>Setup común"]
        P5["Patrón ArgumentCaptor<br/>Verificar argumentos"]
    end
```

### Object Mother Pattern

```java
// Clase que centraliza la creación de objetos de prueba
public class UsuarioTestFactory {

    public static Usuario crearUsuarioValido() {
        return Usuario.builder()
            .id(1L)
            .nombre("Juan García")
            .email("juan@email.com")
            .password("encodedPassword")
            .activo(true)
            .fechaCreacion(LocalDateTime.now())
            .build();
    }

    public static Usuario crearUsuarioInactivo() {
        Usuario usuario = crearUsuarioValido();
        usuario.setActivo(false);
        return usuario;
    }

    public static UsuarioCreateDTO crearCreateDTO() {
        UsuarioCreateDTO dto = new UsuarioCreateDTO();
        dto.setNombre("Juan García");
        dto.setEmail("juan@email.com");
        dto.setPassword("password123");
        return dto;
    }

    public static List<Usuario> crearListaUsuarios(int cantidad) {
        return IntStream.rangeClosed(1, cantidad)
            .mapToObj(i -> Usuario.builder()
                .id((long) i)
                .nombre("Usuario " + i)
                .email("usuario" + i + "@email.com")
                .build())
            .collect(Collectors.toList());
    }
}

// Uso en tests:
@Test
void debeCrearUsuario() {
    Usuario usuario = UsuarioTestFactory.crearUsuarioValido();
    when(repository.save(any())).thenReturn(usuario);
    // ...
}
```

---

## Ejercicios

### Ejercicio 1: CRUD Completo
Crea un `ProductoService` con métodos CRUD (crear, buscarPorId, listar, actualizar, eliminar). Escribe tests unitarios completos para cada método, incluyendo caminos felices y de error.

### Ejercicio 2: Lógica de Negocio
Implementa y testea un `DescuentoService` con la siguiente lógica:
- Clientes REGULAR: sin descuento
- Clientes PREMIUM: 10% de descuento
- Clientes VIP: 15% de descuento
- Compras mayores a 500: 5% adicional
- Los descuentos no son acumulables más allá del 25%

### Ejercicio 3: Múltiples Dependencias
Crea un `ReservaService` que dependa de `HotelRepository`, `ClienteRepository`, `PagoService` y `EmailService`. Testea el flujo completo de reserva con todos los mocks configurados.

### Ejercicio 4: ArgumentCaptor Avanzado
Escribe tests que usen `ArgumentCaptor` para verificar que un `AuditoriaService.registrar()` recibe exactamente los datos correctos cuando se crea, actualiza y elimina un recurso.

### Ejercicio 5: Object Mother
Crea una clase `TestDataFactory` para un dominio de e-commerce (Producto, Pedido, Cliente, Dirección) y úsala en al menos 5 tests diferentes.

---

## FAQ y Errores en Entrevistas

### Preguntas Frecuentes

**P: ¿Debo testear los getters y setters?**
R: Generalmente no. Los getters/setters triviales no contienen lógica de negocio. Solo testéalos si tienen lógica adicional (validación, transformación, etc.).

**P: ¿Cuántos tests por método debería tener?**
R: Al menos un test por camino de ejecución: el camino feliz (happy path) y cada camino de error (excepción, null, etc.). Un método con 3 branches debería tener al menos 3 tests.

**P: ¿Debo mockear el mapper?**
R: Depende. Si el mapper tiene lógica compleja, mockearlo simplifica el test del servicio. Si es simple (MapStruct), puedes usar la implementación real.

**P: ¿Cómo testeo métodos privados?**
R: No los testees directamente. Los métodos privados se prueban indirectamente a través de los métodos públicos que los usan. Si un método privado es tan complejo que necesita tests propios, probablemente debería extraerse a otra clase.

**P: ¿@Mock o @MockBean para tests de servicio?**
R: Para tests unitarios de servicio usa siempre `@Mock` (Mockito puro, rápido). `@MockBean` levanta el contexto de Spring y es mucho más lento. Resérvalo para tests de integración.

### Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Usar `@SpringBootTest` para tests unitarios de servicio | Usar `@ExtendWith(MockitoExtension.class)` sin contexto de Spring |
| No verificar que los mocks fueron llamados | Siempre usar `verify()` para confirmar interacciones |
| Crear tests que dependen del orden de ejecución | Cada test debe ser independiente |
| Olvidar testear caminos de error y excepciones | El happy path y los error paths son igual de importantes |
| No usar datos de prueba descriptivos | "test1", "asdf" no comunican la intención del test |
| Testear la implementación en lugar del comportamiento | Verificar resultados y efectos, no cómo se implementa internamente |

### Checklist de Testing de Servicios

- [ ] Cada método del servicio tiene tests para el happy path
- [ ] Cada excepción posible tiene un test dedicado
- [ ] Los mocks están correctamente configurados con when/thenReturn
- [ ] Se usan verify() para confirmar las interacciones esperadas
- [ ] Se verifica que NO se llamaron métodos inesperados
- [ ] Los tests son independientes y no comparten estado
- [ ] Se usa @BeforeEach para datos comunes
- [ ] Los nombres de test son descriptivos y siguen una convención
- [ ] Se usa ArgumentCaptor cuando se necesita inspeccionar argumentos
- [ ] La cobertura del servicio es superior al 80%

---

> **Siguiente:** [05 - Testing de Controladores](./05-controller-test.md) - Aprende a testear controladores REST con MockMvc.
