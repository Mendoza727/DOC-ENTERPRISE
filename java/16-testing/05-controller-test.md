# 05 - Testing de Controladores con @WebMvcTest y MockMvc

## Tabla de Contenidos

- [Introducción](#introducción)
- [@WebMvcTest](#webmvctest)
- [MockMvc Básico](#mockmvc-básico)
- [Testeando GET Endpoints](#testeando-get-endpoints)
- [Testeando POST Endpoints](#testeando-post-endpoints)
- [Testeando PUT y DELETE](#testeando-put-y-delete)
- [Validaciones de Request](#validaciones-de-request)
- [jsonPath Assertions](#jsonpath-assertions)
- [Tests de Seguridad en Controladores](#tests-de-seguridad-en-controladores)
- [Exception Handler Testing](#exception-handler-testing)
- [Ejercicios](#ejercicios)
- [FAQ y Errores en Entrevistas](#faq-y-errores-en-entrevistas)

---

## Introducción

El testing de controladores verifica que la capa web funciona correctamente: que los endpoints aceptan las peticiones esperadas, validan los datos de entrada, invocan los servicios correctos y retornan las respuestas adecuadas con los status HTTP apropiados.

```mermaid
graph LR
    subgraph "Test de Controlador (@WebMvcTest)"
        MOCKMVC["MockMvc<br/>(simula HTTP)"] --> CONTROLLER["Controller<br/>(real)"]
        CONTROLLER --> SERVICE["Service<br/>(@MockBean)"]
    end

    subgraph "NO se levantan"
        REPO["Repository"]
        DB["Base de Datos"]
        OTHER["Otros Services"]
    end

    style MOCKMVC fill:#3498db,color:#fff
    style CONTROLLER fill:#27ae60,color:#fff
    style SERVICE fill:#f39c12,color:#fff
    style REPO fill:#e74c3c,color:#fff
    style DB fill:#e74c3c,color:#fff
```

---

## @WebMvcTest

`@WebMvcTest` es una anotación de Spring Boot que carga solo la capa web: controladores, filtros, advisors, converters. No levanta servicios, repositorios ni la base de datos.

```java
// @WebMvcTest solo carga el controlador especificado y la infraestructura web
// Es mucho más rápido que @SpringBootTest
@WebMvcTest(UsuarioController.class)
class UsuarioControllerTest {

    // MockMvc permite simular peticiones HTTP sin un servidor real
    @Autowired
    private MockMvc mockMvc;

    // @MockBean crea un mock del servicio y lo registra en el contexto de Spring
    // A diferencia de @Mock (Mockito puro), @MockBean se integra con Spring
    @MockBean
    private UsuarioService usuarioService;

    // ObjectMapper para serializar/deserializar JSON
    @Autowired
    private ObjectMapper objectMapper;
}
```

### @WebMvcTest vs @SpringBootTest

| Característica | @WebMvcTest | @SpringBootTest |
|---------------|-------------|-----------------|
| **Contexto** | Solo capa web | Contexto completo |
| **Velocidad** | Rápido (~1-2s) | Lento (~5-15s) |
| **Componentes** | Controllers, Filters, Advisors | Todo |
| **Servicios** | @MockBean | Reales o @MockBean |
| **BD** | No levanta | Sí (con config) |
| **Uso** | Tests de controlador aislados | Tests de integración |

---

## MockMvc Básico

### El Controlador a Testear

```java
@RestController
@RequestMapping("/api/usuarios")
@Validated
public class UsuarioController {

    private final UsuarioService usuarioService;

    public UsuarioController(UsuarioService usuarioService) {
        this.usuarioService = usuarioService;
    }

    @GetMapping
    public ResponseEntity<Page<UsuarioResponseDTO>> listarTodos(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "10") int size) {
        Page<UsuarioResponseDTO> usuarios = usuarioService.listarTodos(
            PageRequest.of(page, size)
        );
        return ResponseEntity.ok(usuarios);
    }

    @GetMapping("/{id}")
    public ResponseEntity<UsuarioResponseDTO> buscarPorId(@PathVariable Long id) {
        UsuarioResponseDTO usuario = usuarioService.buscarPorId(id);
        return ResponseEntity.ok(usuario);
    }

    @PostMapping
    public ResponseEntity<UsuarioResponseDTO> crear(
            @Valid @RequestBody UsuarioCreateDTO dto) {
        UsuarioResponseDTO creado = usuarioService.crear(dto);
        URI location = URI.create("/api/usuarios/" + creado.getId());
        return ResponseEntity.created(location).body(creado);
    }

    @PutMapping("/{id}")
    public ResponseEntity<UsuarioResponseDTO> actualizar(
            @PathVariable Long id,
            @Valid @RequestBody UsuarioUpdateDTO dto) {
        UsuarioResponseDTO actualizado = usuarioService.actualizar(id, dto);
        return ResponseEntity.ok(actualizado);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> eliminar(@PathVariable Long id) {
        usuarioService.eliminar(id);
        return ResponseEntity.noContent().build();
    }
}
```

---

## Testeando GET Endpoints

```java
@WebMvcTest(UsuarioController.class)
class UsuarioControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private UsuarioService usuarioService;

    @Autowired
    private ObjectMapper objectMapper;

    @Nested
    @DisplayName("GET /api/usuarios/{id}")
    class BuscarPorIdTests {

        @Test
        @DisplayName("Debe retornar 200 OK con el usuario cuando existe")
        void debeRetornar200ConUsuario() throws Exception {
            // Arrange
            UsuarioResponseDTO dto = new UsuarioResponseDTO(1L, "Juan", "juan@email.com");
            when(usuarioService.buscarPorId(1L)).thenReturn(dto);

            // Act & Assert
            mockMvc.perform(
                    get("/api/usuarios/{id}", 1L)  // Simular petición GET
                        .contentType(MediaType.APPLICATION_JSON))
                .andExpect(status().isOk())                           // HTTP 200
                .andExpect(content().contentType(MediaType.APPLICATION_JSON))
                .andExpect(jsonPath("$.id").value(1))                 // Verificar JSON
                .andExpect(jsonPath("$.nombre").value("Juan"))
                .andExpect(jsonPath("$.email").value("juan@email.com"))
                .andDo(print()); // Imprime la petición y respuesta (útil para debug)
        }

        @Test
        @DisplayName("Debe retornar 404 cuando el usuario no existe")
        void debeRetornar404CuandoNoExiste() throws Exception {
            // Arrange: el servicio lanza NotFoundException
            when(usuarioService.buscarPorId(999L))
                .thenThrow(new UsuarioNotFoundException("Usuario no encontrado: 999"));

            // Act & Assert
            mockMvc.perform(
                    get("/api/usuarios/{id}", 999L)
                        .contentType(MediaType.APPLICATION_JSON))
                .andExpect(status().isNotFound())  // HTTP 404
                .andExpect(jsonPath("$.mensaje").value("Usuario no encontrado: 999"));
        }
    }

    @Nested
    @DisplayName("GET /api/usuarios")
    class ListarTodosTests {

        @Test
        @DisplayName("Debe retornar 200 con lista paginada de usuarios")
        void debeRetornar200ConListaPaginada() throws Exception {
            // Arrange: crear página simulada
            List<UsuarioResponseDTO> usuarios = List.of(
                new UsuarioResponseDTO(1L, "Ana", "ana@email.com"),
                new UsuarioResponseDTO(2L, "Pedro", "pedro@email.com")
            );
            Page<UsuarioResponseDTO> pagina = new PageImpl<>(
                usuarios, PageRequest.of(0, 10), 2
            );

            when(usuarioService.listarTodos(any(Pageable.class))).thenReturn(pagina);

            // Act & Assert
            mockMvc.perform(
                    get("/api/usuarios")
                        .param("page", "0")    // Query parameters
                        .param("size", "10")
                        .contentType(MediaType.APPLICATION_JSON))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.content").isArray())           // Es un array
                .andExpect(jsonPath("$.content.length()").value(2))   // Tiene 2 elementos
                .andExpect(jsonPath("$.content[0].nombre").value("Ana"))
                .andExpect(jsonPath("$.content[1].nombre").value("Pedro"))
                .andExpect(jsonPath("$.totalElements").value(2))
                .andExpect(jsonPath("$.totalPages").value(1))
                .andExpect(jsonPath("$.number").value(0));  // Página actual
        }

        @Test
        @DisplayName("Debe retornar lista vacía cuando no hay usuarios")
        void debeRetornarListaVacia() throws Exception {
            // Arrange
            Page<UsuarioResponseDTO> paginaVacia = new PageImpl<>(
                List.of(), PageRequest.of(0, 10), 0
            );
            when(usuarioService.listarTodos(any(Pageable.class))).thenReturn(paginaVacia);

            // Act & Assert
            mockMvc.perform(get("/api/usuarios"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.content").isEmpty())
                .andExpect(jsonPath("$.totalElements").value(0));
        }
    }
}
```

---

## Testeando POST Endpoints

```java
@Nested
@DisplayName("POST /api/usuarios")
class CrearTests {

    @Test
    @DisplayName("Debe retornar 201 Created al crear usuario válido")
    void debeRetornar201AlCrearUsuario() throws Exception {
        // Arrange
        UsuarioCreateDTO createDTO = new UsuarioCreateDTO();
        createDTO.setNombre("María López");
        createDTO.setEmail("maria@email.com");
        createDTO.setPassword("Password123!");

        UsuarioResponseDTO responseDTO = new UsuarioResponseDTO(
            1L, "María López", "maria@email.com"
        );

        when(usuarioService.crear(any(UsuarioCreateDTO.class))).thenReturn(responseDTO);

        // Act & Assert
        mockMvc.perform(
                post("/api/usuarios")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(createDTO)))  // Body JSON
            .andExpect(status().isCreated())                               // HTTP 201
            .andExpect(header().string("Location", "/api/usuarios/1"))     // Header Location
            .andExpect(jsonPath("$.id").value(1))
            .andExpect(jsonPath("$.nombre").value("María López"))
            .andExpect(jsonPath("$.email").value("maria@email.com"));

        // Verificar que el servicio fue llamado con los datos correctos
        verify(usuarioService).crear(any(UsuarioCreateDTO.class));
    }

    @Test
    @DisplayName("Debe retornar 400 Bad Request cuando el nombre está vacío")
    void debeRetornar400CuandoNombreVacio() throws Exception {
        // Arrange: DTO inválido - nombre vacío
        UsuarioCreateDTO dtoInvalido = new UsuarioCreateDTO();
        dtoInvalido.setNombre("");  // nombre vacío (inválido)
        dtoInvalido.setEmail("test@email.com");
        dtoInvalido.setPassword("Password123!");

        // Act & Assert
        mockMvc.perform(
                post("/api/usuarios")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(dtoInvalido)))
            .andExpect(status().isBadRequest())  // HTTP 400
            .andExpect(jsonPath("$.errores").isArray())
            .andExpect(jsonPath("$.errores[0].campo").value("nombre"))
            .andExpect(jsonPath("$.errores[0].mensaje").exists());

        // Verificar que el servicio NUNCA fue llamado
        verify(usuarioService, never()).crear(any());
    }

    @Test
    @DisplayName("Debe retornar 400 cuando el email no tiene formato válido")
    void debeRetornar400ConEmailInvalido() throws Exception {
        UsuarioCreateDTO dtoInvalido = new UsuarioCreateDTO();
        dtoInvalido.setNombre("Test");
        dtoInvalido.setEmail("no-es-email");  // email inválido
        dtoInvalido.setPassword("Password123!");

        mockMvc.perform(
                post("/api/usuarios")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(dtoInvalido)))
            .andExpect(status().isBadRequest());
    }

    @Test
    @DisplayName("Debe retornar 409 Conflict cuando el email ya existe")
    void debeRetornar409CuandoEmailDuplicado() throws Exception {
        UsuarioCreateDTO dto = new UsuarioCreateDTO();
        dto.setNombre("Test");
        dto.setEmail("existente@email.com");
        dto.setPassword("Password123!");

        when(usuarioService.crear(any(UsuarioCreateDTO.class)))
            .thenThrow(new EmailDuplicadoException("El email ya está registrado"));

        mockMvc.perform(
                post("/api/usuarios")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(dto)))
            .andExpect(status().isConflict())  // HTTP 409
            .andExpect(jsonPath("$.mensaje").value("El email ya está registrado"));
    }
}
```

---

## Testeando PUT y DELETE

```java
@Nested
@DisplayName("PUT /api/usuarios/{id}")
class ActualizarTests {

    @Test
    @DisplayName("Debe retornar 200 al actualizar usuario existente")
    void debeRetornar200AlActualizar() throws Exception {
        // Arrange
        UsuarioUpdateDTO updateDTO = new UsuarioUpdateDTO();
        updateDTO.setNombre("Juan Actualizado");

        UsuarioResponseDTO responseDTO = new UsuarioResponseDTO(
            1L, "Juan Actualizado", "juan@email.com"
        );

        when(usuarioService.actualizar(eq(1L), any(UsuarioUpdateDTO.class)))
            .thenReturn(responseDTO);

        // Act & Assert
        mockMvc.perform(
                put("/api/usuarios/{id}", 1L)
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(updateDTO)))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.nombre").value("Juan Actualizado"));
    }

    @Test
    @DisplayName("Debe retornar 404 al actualizar usuario inexistente")
    void debeRetornar404AlActualizarInexistente() throws Exception {
        UsuarioUpdateDTO updateDTO = new UsuarioUpdateDTO();
        updateDTO.setNombre("Test");

        when(usuarioService.actualizar(eq(999L), any()))
            .thenThrow(new UsuarioNotFoundException("Usuario no encontrado: 999"));

        mockMvc.perform(
                put("/api/usuarios/{id}", 999L)
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(updateDTO)))
            .andExpect(status().isNotFound());
    }
}

@Nested
@DisplayName("DELETE /api/usuarios/{id}")
class EliminarTests {

    @Test
    @DisplayName("Debe retornar 204 No Content al eliminar usuario existente")
    void debeRetornar204AlEliminar() throws Exception {
        // Arrange: el servicio no lanza excepción (elimina correctamente)
        doNothing().when(usuarioService).eliminar(1L);

        // Act & Assert
        mockMvc.perform(
                delete("/api/usuarios/{id}", 1L))
            .andExpect(status().isNoContent())  // HTTP 204
            .andExpect(content().string(""));   // Sin body

        verify(usuarioService).eliminar(1L);
    }

    @Test
    @DisplayName("Debe retornar 404 al eliminar usuario inexistente")
    void debeRetornar404AlEliminarInexistente() throws Exception {
        doThrow(new UsuarioNotFoundException("Usuario no encontrado: 999"))
            .when(usuarioService).eliminar(999L);

        mockMvc.perform(
                delete("/api/usuarios/{id}", 999L))
            .andExpect(status().isNotFound());
    }
}
```

---

## Validaciones de Request

```java
// DTO con validaciones de Bean Validation
public class UsuarioCreateDTO {

    @NotBlank(message = "El nombre es obligatorio")
    @Size(min = 2, max = 100, message = "El nombre debe tener entre 2 y 100 caracteres")
    private String nombre;

    @NotBlank(message = "El email es obligatorio")
    @Email(message = "El email debe tener un formato válido")
    private String email;

    @NotBlank(message = "La contraseña es obligatoria")
    @Size(min = 8, message = "La contraseña debe tener al menos 8 caracteres")
    @Pattern(regexp = ".*[A-Z].*", message = "Debe contener al menos una mayúscula")
    @Pattern(regexp = ".*[0-9].*", message = "Debe contener al menos un número")
    private String password;

    // getters y setters
}
```

```java
@Nested
@DisplayName("Tests de validación de request body")
class ValidacionTests {

    @Test
    @DisplayName("Debe rechazar request sin body")
    void debeRechazarRequestSinBody() throws Exception {
        mockMvc.perform(
                post("/api/usuarios")
                    .contentType(MediaType.APPLICATION_JSON))
            .andExpect(status().isBadRequest());
    }

    @Test
    @DisplayName("Debe rechazar todos los campos vacíos")
    void debeRechazarCamposVacios() throws Exception {
        String jsonVacio = "{}";

        mockMvc.perform(
                post("/api/usuarios")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(jsonVacio))
            .andExpect(status().isBadRequest())
            .andExpect(jsonPath("$.errores").isArray())
            .andExpect(jsonPath("$.errores.length()").value(greaterThanOrEqualTo(3)));
    }

    @ParameterizedTest(name = "Password inválido: ''{0}'' - {1}")
    @CsvSource({
        "'short', Menos de 8 caracteres",
        "'nouppercase1', Sin mayúscula",
        "'NoNumbers', Sin número"
    })
    void debeRechazarPasswordsInvalidos(String password, String motivo) throws Exception {
        UsuarioCreateDTO dto = new UsuarioCreateDTO();
        dto.setNombre("Test");
        dto.setEmail("test@email.com");
        dto.setPassword(password);

        mockMvc.perform(
                post("/api/usuarios")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(dto)))
            .andExpect(status().isBadRequest());
    }
}
```

---

## jsonPath Assertions

jsonPath usa la sintaxis JSONPath para navegar y verificar la respuesta JSON.

```java
@Test
@DisplayName("Demostración de jsonPath assertions")
void demoJsonPath() throws Exception {
    // Suponiendo una respuesta JSON como:
    // {
    //   "id": 1,
    //   "nombre": "Juan",
    //   "email": "juan@email.com",
    //   "roles": ["ADMIN", "USER"],
    //   "direccion": {
    //     "ciudad": "Madrid",
    //     "pais": "España"
    //   },
    //   "activo": true,
    //   "edad": 30
    // }

    mockMvc.perform(get("/api/usuarios/1"))
        // === Verificar valores simples ===
        .andExpect(jsonPath("$.id").value(1))
        .andExpect(jsonPath("$.nombre").value("Juan"))

        // === Verificar existencia ===
        .andExpect(jsonPath("$.email").exists())
        .andExpect(jsonPath("$.passwordHash").doesNotExist()) // No debe exponerse

        // === Verificar tipos ===
        .andExpect(jsonPath("$.id").isNumber())
        .andExpect(jsonPath("$.nombre").isString())
        .andExpect(jsonPath("$.activo").isBoolean())
        .andExpect(jsonPath("$.roles").isArray())
        .andExpect(jsonPath("$.direccion").isMap())

        // === Verificar arrays ===
        .andExpect(jsonPath("$.roles.length()").value(2))
        .andExpect(jsonPath("$.roles[0]").value("ADMIN"))
        .andExpect(jsonPath("$.roles", hasSize(2)))
        .andExpect(jsonPath("$.roles", hasItem("USER")))
        .andExpect(jsonPath("$.roles", containsInAnyOrder("USER", "ADMIN")))

        // === Verificar objetos anidados ===
        .andExpect(jsonPath("$.direccion.ciudad").value("Madrid"))
        .andExpect(jsonPath("$.direccion.pais").value("España"))

        // === Hamcrest Matchers ===
        .andExpect(jsonPath("$.nombre", is("Juan")))
        .andExpect(jsonPath("$.nombre", startsWith("Ju")))
        .andExpect(jsonPath("$.nombre", containsString("uan")))
        .andExpect(jsonPath("$.edad", greaterThan(18)))
        .andExpect(jsonPath("$.edad", lessThanOrEqualTo(150)))
        .andExpect(jsonPath("$.nombre", not(emptyString())))
        .andExpect(jsonPath("$.id", notNullValue()));
}
```

### Tabla de jsonPath Expressions

| Expresión | Descripción | Ejemplo |
|-----------|-------------|---------|
| `$.campo` | Campo raíz | `$.nombre` |
| `$.objeto.campo` | Campo anidado | `$.direccion.ciudad` |
| `$.array[0]` | Primer elemento | `$.roles[0]` |
| `$.array.length()` | Tamaño del array | `$.roles.length()` |
| `$.array[*].campo` | Campo de todos los elementos | `$.usuarios[*].nombre` |
| `$[?(@.campo > valor)]` | Filtro | `$[?(@.edad > 18)]` |

---

## Exception Handler Testing

```java
// ControllerAdvice que maneja las excepciones
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(UsuarioNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ErrorResponse handleNotFound(UsuarioNotFoundException ex) {
        return new ErrorResponse(
            HttpStatus.NOT_FOUND.value(),
            ex.getMessage(),
            LocalDateTime.now()
        );
    }

    @ExceptionHandler(EmailDuplicadoException.class)
    @ResponseStatus(HttpStatus.CONFLICT)
    public ErrorResponse handleDuplicado(EmailDuplicadoException ex) {
        return new ErrorResponse(
            HttpStatus.CONFLICT.value(),
            ex.getMessage(),
            LocalDateTime.now()
        );
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ValidationErrorResponse handleValidation(MethodArgumentNotValidException ex) {
        List<FieldError> errores = ex.getBindingResult().getFieldErrors()
            .stream()
            .map(fe -> new FieldError(fe.getField(), fe.getDefaultMessage()))
            .collect(Collectors.toList());
        return new ValidationErrorResponse(HttpStatus.BAD_REQUEST.value(), errores);
    }
}
```

```java
// Tests del manejo de excepciones
@Test
@DisplayName("Debe retornar estructura de error correcta para 404")
void debeRetornarEstructuraDeErrorPara404() throws Exception {
    when(usuarioService.buscarPorId(999L))
        .thenThrow(new UsuarioNotFoundException("Usuario no encontrado: 999"));

    mockMvc.perform(get("/api/usuarios/999"))
        .andExpect(status().isNotFound())
        .andExpect(jsonPath("$.status").value(404))
        .andExpect(jsonPath("$.mensaje").value("Usuario no encontrado: 999"))
        .andExpect(jsonPath("$.timestamp").exists());
}

@Test
@DisplayName("Debe retornar errores de validación con estructura correcta")
void debeRetornarErroresDeValidacion() throws Exception {
    String jsonInvalido = """
        {
            "nombre": "",
            "email": "no-valido",
            "password": "123"
        }
        """;

    mockMvc.perform(
            post("/api/usuarios")
                .contentType(MediaType.APPLICATION_JSON)
                .content(jsonInvalido))
        .andExpect(status().isBadRequest())
        .andExpect(jsonPath("$.status").value(400))
        .andExpect(jsonPath("$.errores").isArray())
        .andExpect(jsonPath("$.errores[?(@.campo == 'nombre')]").exists())
        .andExpect(jsonPath("$.errores[?(@.campo == 'email')]").exists());
}
```

---

## Tests de Seguridad en Controladores

```java
// Si el controlador tiene seguridad con Spring Security
@WebMvcTest(UsuarioController.class)
// Importar la configuración de seguridad si es necesario
@Import(SecurityConfig.class)
class UsuarioControllerSecurityTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private UsuarioService usuarioService;

    @Test
    @DisplayName("Debe retornar 401 sin autenticación")
    void debeRetornar401SinAuth() throws Exception {
        mockMvc.perform(get("/api/usuarios"))
            .andExpect(status().isUnauthorized());
    }

    @Test
    @DisplayName("Debe permitir acceso con rol ADMIN")
    @WithMockUser(roles = "ADMIN")
    void debePermitirAccesoConRolAdmin() throws Exception {
        when(usuarioService.listarTodos(any())).thenReturn(Page.empty());

        mockMvc.perform(get("/api/usuarios"))
            .andExpect(status().isOk());
    }

    @Test
    @DisplayName("Debe denegar acceso con rol USER para endpoints admin")
    @WithMockUser(roles = "USER")
    void debeDenegarAccesoConRolUser() throws Exception {
        mockMvc.perform(delete("/api/usuarios/1"))
            .andExpect(status().isForbidden());
    }

    @Test
    @DisplayName("Debe permitir acceso con JWT válido")
    void debePermitirAccesoConJWT() throws Exception {
        mockMvc.perform(
                get("/api/usuarios/1")
                    .header("Authorization", "Bearer token-valido-de-test"))
            .andExpect(status().isOk());
    }
}
```

---

## Diagrama de Flujo de un Test de Controlador

```mermaid
sequenceDiagram
    participant Test as Test Method
    participant MockMvc as MockMvc
    participant Filter as Filtros Spring
    participant Controller as Controller
    participant Service as Service (Mock)

    Test->>MockMvc: perform(get("/api/usuarios/1"))
    MockMvc->>Filter: Procesar request
    Filter->>Controller: Despachar al handler
    Controller->>Service: buscarPorId(1L)
    Service-->>Controller: UsuarioResponseDTO
    Controller-->>Filter: ResponseEntity<DTO>
    Filter-->>MockMvc: HTTP Response
    MockMvc-->>Test: ResultActions
    Test->>Test: andExpect(status().isOk())
    Test->>Test: andExpect(jsonPath("$.nombre"))
```

---

## Ejercicios

### Ejercicio 1: CRUD Completo
Crea un `ProductoController` con endpoints CRUD completos y escribe tests `@WebMvcTest` para cada uno. Incluye validaciones en el DTO y verifica que los errores de validación retornan 400.

### Ejercicio 2: jsonPath Avanzado
Escribe tests que verifiquen una respuesta JSON compleja con objetos anidados, arrays, filtros y Hamcrest matchers. Usa al menos 10 jsonPath expressions diferentes.

### Ejercicio 3: Paginación y Filtros
Testea un endpoint `GET /api/productos?categoria=ELECTRONICA&precioMin=100&precioMax=500&page=0&size=20` que acepta query parameters de filtrado y paginación.

### Ejercicio 4: File Upload
Testea un endpoint `POST /api/usuarios/1/avatar` que acepta multipart/form-data con un archivo de imagen. Usa `MockMultipartFile`.

### Ejercicio 5: Exception Handler
Crea un `@RestControllerAdvice` que maneje al menos 5 tipos de excepción diferentes y escribe tests para verificar que cada una retorna el status y estructura de error correctos.

---

## FAQ y Errores en Entrevistas

### Preguntas Frecuentes

**P: ¿Cuál es la diferencia entre @MockBean y @Mock?**
R: `@Mock` es de Mockito puro y crea un mock sin contexto de Spring. `@MockBean` es de Spring Boot, crea un mock y lo registra como bean en el ApplicationContext de Spring. En `@WebMvcTest` debes usar `@MockBean` porque el controller se inyecta del contexto de Spring.

**P: ¿Puedo usar @WebMvcTest sin especificar el controlador?**
R: Sí, pero cargará TODOS los controladores. Es más lento y puede requerir más @MockBean. Siempre especifica: `@WebMvcTest(UsuarioController.class)`.

**P: ¿Cómo testeo endpoints que aceptan multipart/form-data?**
R: Usa `MockMvcRequestBuilders.multipart()` y `MockMultipartFile`.

**P: ¿MockMvc envía peticiones HTTP reales?**
R: No. MockMvc simula las peticiones en memoria sin levantar un servidor HTTP real. Es mucho más rápido que usar un servidor real.

### Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Usar `@SpringBootTest` para tests de controller | Usar `@WebMvcTest` que es más rápido y enfocado |
| Olvidar `.contentType(MediaType.APPLICATION_JSON)` en POST | MockMvc necesita saber el Content-Type |
| No serializar el body con ObjectMapper | Pasar el DTO como JSON string, no como objeto Java |
| No verificar headers de respuesta | Location, Content-Type, etc. son parte del contrato HTTP |
| No testear validaciones de Bean Validation | La capa web es responsable de validar el input |
| Usar `@Mock` en lugar de `@MockBean` con `@WebMvcTest` | `@WebMvcTest` requiere `@MockBean` para el contexto de Spring |

### Checklist de Testing de Controladores

- [ ] Cada endpoint tiene test para el camino feliz (200, 201, 204)
- [ ] Los errores retornan el status HTTP correcto (400, 404, 409, 500)
- [ ] Las validaciones de Bean Validation están testeadas
- [ ] Los headers de respuesta se verifican (Location, Content-Type)
- [ ] Se usa jsonPath para verificar la estructura del JSON
- [ ] Los @MockBean están correctamente configurados
- [ ] Se verifica que el servicio fue llamado con los argumentos correctos
- [ ] Se testean los query parameters y path variables
- [ ] El Exception Handler tiene tests dedicados
- [ ] Se testea la seguridad si el endpoint la requiere

---

> **Siguiente:** [06 - Testing de Repositorios](./06-repository-test.md) - Aprende a testear la capa de datos con @DataJpaTest.
