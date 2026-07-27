# 07 - Tests de Integración con @SpringBootTest

## Tabla de Contenidos

- [Introducción](#introducción)
- [@SpringBootTest](#springboottest)
- [TestRestTemplate](#testresttemplate)
- [WebTestClient](#webtestclient)
- [Configuración de Tests de Integración](#configuración-de-tests-de-integración)
- [Tests de Flujo Completo](#tests-de-flujo-completo)
- [Perfiles de Test](#perfiles-de-test)
- [@MockBean en Integración](#mockbean-en-integración)
- [Tests de Seguridad Integrados](#tests-de-seguridad-integrados)
- [Tests con Base de Datos Real](#tests-con-base-de-datos-real)
- [Ejercicios](#ejercicios)
- [FAQ y Errores en Entrevistas](#faq-y-errores-en-entrevistas)

---

## Introducción

Los tests de integración verifican que todos los componentes de la aplicación funcionan correctamente juntos: controladores, servicios, repositorios y la base de datos. `@SpringBootTest` levanta el contexto completo de Spring Boot, proporcionando el entorno más cercano a producción.

```mermaid
graph TB
    subgraph "@SpringBootTest - Contexto Completo"
        CLIENT["TestRestTemplate<br/>(cliente HTTP)"]
        FILTER["Filtros"]
        CTRL["Controller"]
        SVC["Service"]
        REPO["Repository"]
        DB["Base de Datos<br/>(H2 o real)"]
    end

    CLIENT --> FILTER
    FILTER --> CTRL
    CTRL --> SVC
    SVC --> REPO
    REPO --> DB

    style CLIENT fill:#3498db,color:#fff
    style CTRL fill:#27ae60,color:#fff
    style SVC fill:#27ae60,color:#fff
    style REPO fill:#27ae60,color:#fff
    style DB fill:#f39c12,color:#fff
```

---

## @SpringBootTest

### Modos de WebEnvironment

```java
// RANDOM_PORT: Levanta un servidor real en un puerto aleatorio
// Es el más usado para tests de integración
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class IntegrationTestConServidorReal {

    @LocalServerPort
    private int port; // Puerto asignado automáticamente

    @Autowired
    private TestRestTemplate restTemplate;

    @Test
    void debeAccederAlEndpoint() {
        // TestRestTemplate ya apunta al servidor en el puerto correcto
        ResponseEntity<String> response = restTemplate.getForEntity(
            "/api/health", String.class
        );
        assertEquals(HttpStatus.OK, response.getStatusCode());
    }
}
```

| WebEnvironment | Descripción | Servidor | Uso |
|---------------|-------------|----------|-----|
| `RANDOM_PORT` | Puerto aleatorio | Servidor real | Tests de integración completos |
| `DEFINED_PORT` | Puerto de application.yml | Servidor real | Cuando necesitas un puerto fijo |
| `MOCK` (default) | Sin servidor real | Entorno simulado | Usa MockMvc |
| `NONE` | Sin entorno web | Sin servidor | Tests de servicios con contexto |

---

## TestRestTemplate

`TestRestTemplate` es un cliente HTTP proporcionado por Spring Boot para tests de integración. Envía peticiones HTTP reales al servidor.

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ActiveProfiles("test")
class UsuarioIntegrationTest {

    @Autowired
    private TestRestTemplate restTemplate;

    @Autowired
    private UsuarioRepository usuarioRepository;

    @BeforeEach
    void setUp() {
        // Limpiar la base de datos antes de cada test
        usuarioRepository.deleteAll();
    }

    // === GET: Obtener un recurso ===
    @Test
    @DisplayName("Debe obtener un usuario por ID a través de la API completa")
    void debeObtenerUsuarioPorId() {
        // Arrange: insertar un usuario directamente en la BD
        Usuario usuario = new Usuario();
        usuario.setNombre("Ana García");
        usuario.setEmail("ana@email.com");
        usuario.setPassword("encodedPass");
        usuario.setActivo(true);
        usuario.setFechaCreacion(LocalDateTime.now());
        Usuario guardado = usuarioRepository.save(usuario);

        // Act: hacer petición GET al endpoint real
        ResponseEntity<UsuarioResponseDTO> response = restTemplate.getForEntity(
            "/api/usuarios/{id}",
            UsuarioResponseDTO.class,
            guardado.getId()
        );

        // Assert: verificar respuesta completa
        assertEquals(HttpStatus.OK, response.getStatusCode());
        assertNotNull(response.getBody());
        assertEquals("Ana García", response.getBody().getNombre());
        assertEquals("ana@email.com", response.getBody().getEmail());
    }

    // === POST: Crear un recurso ===
    @Test
    @DisplayName("Debe crear un usuario a través de la API completa")
    void debeCrearUsuario() {
        // Arrange
        UsuarioCreateDTO createDTO = new UsuarioCreateDTO();
        createDTO.setNombre("Pedro López");
        createDTO.setEmail("pedro@email.com");
        createDTO.setPassword("Password123!");

        // Act: enviar petición POST
        ResponseEntity<UsuarioResponseDTO> response = restTemplate.postForEntity(
            "/api/usuarios",
            createDTO,
            UsuarioResponseDTO.class
        );

        // Assert: verificar respuesta HTTP
        assertEquals(HttpStatus.CREATED, response.getStatusCode());
        assertNotNull(response.getBody());
        assertNotNull(response.getBody().getId());
        assertEquals("Pedro López", response.getBody().getNombre());

        // Assert: verificar que se guardó en la BD
        assertTrue(usuarioRepository.existsByEmail("pedro@email.com"));
        assertEquals(1, usuarioRepository.count());

        // Assert: verificar header Location
        assertNotNull(response.getHeaders().getLocation());
    }

    // === PUT: Actualizar un recurso ===
    @Test
    @DisplayName("Debe actualizar un usuario existente")
    void debeActualizarUsuario() {
        // Arrange: crear usuario
        Usuario usuario = usuarioRepository.save(
            crearUsuario("Original", "original@email.com")
        );

        UsuarioUpdateDTO updateDTO = new UsuarioUpdateDTO();
        updateDTO.setNombre("Actualizado");

        // Act: enviar petición PUT
        restTemplate.put(
            "/api/usuarios/{id}",
            updateDTO,
            usuario.getId()
        );

        // Assert: verificar que se actualizó en la BD
        Usuario actualizado = usuarioRepository.findById(usuario.getId()).orElseThrow();
        assertEquals("Actualizado", actualizado.getNombre());
    }

    // === DELETE: Eliminar un recurso ===
    @Test
    @DisplayName("Debe eliminar un usuario existente")
    void debeEliminarUsuario() {
        // Arrange
        Usuario usuario = usuarioRepository.save(
            crearUsuario("Para Eliminar", "eliminar@email.com")
        );

        // Act
        restTemplate.delete("/api/usuarios/{id}", usuario.getId());

        // Assert
        assertFalse(usuarioRepository.existsById(usuario.getId()));
        assertEquals(0, usuarioRepository.count());
    }

    // === Exchange: Método genérico para control total ===
    @Test
    @DisplayName("Debe manejar errores correctamente con exchange")
    void debeManejarErrores() {
        // Act: buscar un usuario que no existe
        ResponseEntity<ErrorResponse> response = restTemplate.exchange(
            "/api/usuarios/{id}",
            HttpMethod.GET,
            null,
            ErrorResponse.class,
            999L
        );

        // Assert
        assertEquals(HttpStatus.NOT_FOUND, response.getStatusCode());
        assertNotNull(response.getBody());
        assertTrue(response.getBody().getMensaje().contains("no encontrado"));
    }

    // === GET de lista con ParameterizedTypeReference ===
    @Test
    @DisplayName("Debe listar todos los usuarios con paginación")
    void debeListarUsuariosConPaginacion() {
        // Arrange: crear varios usuarios
        for (int i = 1; i <= 15; i++) {
            usuarioRepository.save(
                crearUsuario("Usuario " + i, "user" + i + "@email.com")
            );
        }

        // Act: solicitar primera página de 10 elementos
        ResponseEntity<String> response = restTemplate.getForEntity(
            "/api/usuarios?page=0&size=10",
            String.class
        );

        // Assert
        assertEquals(HttpStatus.OK, response.getStatusCode());
        // Parsear respuesta para verificar paginación
        assertNotNull(response.getBody());
        assertTrue(response.getBody().contains("\"totalElements\":15"));
        assertTrue(response.getBody().contains("\"totalPages\":2"));
    }

    // Método helper
    private Usuario crearUsuario(String nombre, String email) {
        Usuario u = new Usuario();
        u.setNombre(nombre);
        u.setEmail(email);
        u.setPassword("encodedPassword");
        u.setActivo(true);
        u.setFechaCreacion(LocalDateTime.now());
        return u;
    }
}
```

---

## WebTestClient

`WebTestClient` es la alternativa reactiva a `TestRestTemplate`, pero también funciona con MVC. Ofrece una API fluida más expresiva.

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ActiveProfiles("test")
class UsuarioWebTestClientTest {

    @Autowired
    private WebTestClient webTestClient;

    @Autowired
    private UsuarioRepository usuarioRepository;

    @BeforeEach
    void setUp() {
        usuarioRepository.deleteAll();
    }

    @Test
    @DisplayName("Debe obtener usuario con WebTestClient")
    void debeObtenerUsuario() {
        // Arrange
        Usuario usuario = usuarioRepository.save(
            crearUsuario("María", "maria@email.com")
        );

        // Act & Assert: API fluida
        webTestClient.get()
            .uri("/api/usuarios/{id}", usuario.getId())
            .accept(MediaType.APPLICATION_JSON)
            .exchange()
            .expectStatus().isOk()
            .expectHeader().contentType(MediaType.APPLICATION_JSON)
            .expectBody()
            .jsonPath("$.nombre").isEqualTo("María")
            .jsonPath("$.email").isEqualTo("maria@email.com")
            .jsonPath("$.id").isNotEmpty();
    }

    @Test
    @DisplayName("Debe crear usuario con WebTestClient")
    void debeCrearUsuario() {
        UsuarioCreateDTO dto = new UsuarioCreateDTO();
        dto.setNombre("Carlos");
        dto.setEmail("carlos@email.com");
        dto.setPassword("Password123!");

        webTestClient.post()
            .uri("/api/usuarios")
            .contentType(MediaType.APPLICATION_JSON)
            .bodyValue(dto)
            .exchange()
            .expectStatus().isCreated()
            .expectHeader().exists("Location")
            .expectBody()
            .jsonPath("$.id").isNotEmpty()
            .jsonPath("$.nombre").isEqualTo("Carlos");
    }

    @Test
    @DisplayName("Debe retornar 404 para usuario inexistente")
    void debeRetornar404() {
        webTestClient.get()
            .uri("/api/usuarios/{id}", 999)
            .exchange()
            .expectStatus().isNotFound()
            .expectBody()
            .jsonPath("$.mensaje").isNotEmpty();
    }

    @Test
    @DisplayName("Debe retornar 400 para datos inválidos")
    void debeRetornar400() {
        UsuarioCreateDTO dtoInvalido = new UsuarioCreateDTO();
        dtoInvalido.setNombre(""); // vacío

        webTestClient.post()
            .uri("/api/usuarios")
            .contentType(MediaType.APPLICATION_JSON)
            .bodyValue(dtoInvalido)
            .exchange()
            .expectStatus().isBadRequest();
    }

    private Usuario crearUsuario(String nombre, String email) {
        Usuario u = new Usuario();
        u.setNombre(nombre);
        u.setEmail(email);
        u.setPassword("encoded");
        u.setActivo(true);
        u.setFechaCreacion(LocalDateTime.now());
        return u;
    }
}
```

---

## Configuración de Tests de Integración

### application-test.yml

```yaml
# src/test/resources/application-test.yml
spring:
  datasource:
    url: jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1;MODE=PostgreSQL
    driver-class-name: org.h2.Driver
  jpa:
    hibernate:
      ddl-auto: create-drop
    show-sql: true
  # Deshabilitar servicios externos en tests
  mail:
    host: localhost
    port: 25

# Deshabilitar componentes no necesarios en tests
management:
  health:
    mail:
      enabled: false

logging:
  level:
    org.springframework.test: INFO
    org.hibernate.SQL: DEBUG
```

---

## Tests de Flujo Completo

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ActiveProfiles("test")
@TestMethodOrder(MethodOrderer.OrderAnnotation.class)
class FlujoCompletoIntegrationTest {

    @Autowired
    private TestRestTemplate restTemplate;

    @Autowired
    private UsuarioRepository usuarioRepository;

    @BeforeEach
    void setUp() {
        usuarioRepository.deleteAll();
    }

    @Test
    @DisplayName("Flujo completo: crear, leer, actualizar, eliminar usuario")
    void flujoCRUDCompleto() {
        // ========== 1. CREAR ==========
        UsuarioCreateDTO createDTO = new UsuarioCreateDTO();
        createDTO.setNombre("Juan García");
        createDTO.setEmail("juan@email.com");
        createDTO.setPassword("Password123!");

        ResponseEntity<UsuarioResponseDTO> createResponse = restTemplate.postForEntity(
            "/api/usuarios", createDTO, UsuarioResponseDTO.class
        );

        assertEquals(HttpStatus.CREATED, createResponse.getStatusCode());
        Long userId = createResponse.getBody().getId();
        assertNotNull(userId);

        // ========== 2. LEER ==========
        ResponseEntity<UsuarioResponseDTO> getResponse = restTemplate.getForEntity(
            "/api/usuarios/{id}", UsuarioResponseDTO.class, userId
        );

        assertEquals(HttpStatus.OK, getResponse.getStatusCode());
        assertEquals("Juan García", getResponse.getBody().getNombre());

        // ========== 3. ACTUALIZAR ==========
        UsuarioUpdateDTO updateDTO = new UsuarioUpdateDTO();
        updateDTO.setNombre("Juan García Actualizado");

        restTemplate.put("/api/usuarios/{id}", updateDTO, userId);

        // Verificar actualización
        ResponseEntity<UsuarioResponseDTO> getUpdated = restTemplate.getForEntity(
            "/api/usuarios/{id}", UsuarioResponseDTO.class, userId
        );
        assertEquals("Juan García Actualizado", getUpdated.getBody().getNombre());

        // ========== 4. ELIMINAR ==========
        restTemplate.delete("/api/usuarios/{id}", userId);

        // Verificar eliminación
        ResponseEntity<ErrorResponse> getDeleted = restTemplate.getForEntity(
            "/api/usuarios/{id}", ErrorResponse.class, userId
        );
        assertEquals(HttpStatus.NOT_FOUND, getDeleted.getStatusCode());

        // Verificar en BD
        assertEquals(0, usuarioRepository.count());
    }

    @Test
    @DisplayName("Flujo de registro con validaciones y email duplicado")
    void flujoRegistroConValidaciones() {
        // 1. Crear usuario exitosamente
        UsuarioCreateDTO dto1 = new UsuarioCreateDTO();
        dto1.setNombre("Ana");
        dto1.setEmail("ana@email.com");
        dto1.setPassword("Password123!");

        ResponseEntity<UsuarioResponseDTO> response1 = restTemplate.postForEntity(
            "/api/usuarios", dto1, UsuarioResponseDTO.class
        );
        assertEquals(HttpStatus.CREATED, response1.getStatusCode());

        // 2. Intentar crear con el mismo email (debe fallar con 409)
        UsuarioCreateDTO dto2 = new UsuarioCreateDTO();
        dto2.setNombre("Otra Ana");
        dto2.setEmail("ana@email.com"); // mismo email
        dto2.setPassword("Password123!");

        ResponseEntity<ErrorResponse> response2 = restTemplate.postForEntity(
            "/api/usuarios", dto2, ErrorResponse.class
        );
        assertEquals(HttpStatus.CONFLICT, response2.getStatusCode());

        // 3. Verificar que solo hay un usuario en la BD
        assertEquals(1, usuarioRepository.count());
    }
}
```

---

## Perfiles de Test

```java
// Activar perfil específico para tests
@SpringBootTest
@ActiveProfiles("test")
class TestConPerfil {
    // Usa application-test.yml
}

// Múltiples perfiles
@SpringBootTest
@ActiveProfiles({"test", "integration"})
class TestConMultiplesPerfiles {
    // Usa application-test.yml + application-integration.yml
}

// Propiedades inline para tests
@SpringBootTest(properties = {
    "spring.datasource.url=jdbc:h2:mem:customdb",
    "app.feature.email-enabled=false",
    "app.config.max-retries=1"
})
class TestConPropiedadesCustom {
    // Propiedades específicas para este test
}
```

---

## @MockBean en Integración

```java
// A veces necesitas mockear solo un componente en un test de integración
// Ejemplo: mockear el servicio de email externo
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ActiveProfiles("test")
class IntegrationTestConMockBean {

    @Autowired
    private TestRestTemplate restTemplate;

    // Mockear el servicio de email para no enviar emails reales
    @MockBean
    private EmailService emailService;

    @Autowired
    private UsuarioRepository usuarioRepository;

    @BeforeEach
    void setUp() {
        usuarioRepository.deleteAll();
        // Configurar el mock del email service
        doNothing().when(emailService).enviarBienvenida(anyString(), anyString());
    }

    @Test
    @DisplayName("Debe crear usuario sin enviar email real")
    void debeCrearSinEmailReal() {
        UsuarioCreateDTO dto = new UsuarioCreateDTO();
        dto.setNombre("Test");
        dto.setEmail("test@email.com");
        dto.setPassword("Password123!");

        ResponseEntity<UsuarioResponseDTO> response = restTemplate.postForEntity(
            "/api/usuarios", dto, UsuarioResponseDTO.class
        );

        assertEquals(HttpStatus.CREATED, response.getStatusCode());

        // Verificar que el servicio de email fue llamado (pero no envió email real)
        verify(emailService).enviarBienvenida("test@email.com", "Test");
    }
}
```

---

## Tests de Seguridad Integrados

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ActiveProfiles("test")
class SecurityIntegrationTest {

    @Autowired
    private TestRestTemplate restTemplate;

    @Test
    @DisplayName("Debe rechazar petición sin autenticación")
    void debeRechazarSinAuth() {
        ResponseEntity<String> response = restTemplate.getForEntity(
            "/api/usuarios", String.class
        );
        assertEquals(HttpStatus.UNAUTHORIZED, response.getStatusCode());
    }

    @Test
    @DisplayName("Debe aceptar petición con credenciales válidas")
    void debeAceptarConCredenciales() {
        // TestRestTemplate con autenticación básica
        ResponseEntity<String> response = restTemplate
            .withBasicAuth("admin", "password")
            .getForEntity("/api/usuarios", String.class);

        assertEquals(HttpStatus.OK, response.getStatusCode());
    }

    @Test
    @DisplayName("Debe aceptar petición con JWT válido")
    void debeAceptarConJWT() {
        HttpHeaders headers = new HttpHeaders();
        headers.setBearerAuth("token-jwt-valido");

        HttpEntity<Void> entity = new HttpEntity<>(headers);

        ResponseEntity<String> response = restTemplate.exchange(
            "/api/usuarios", HttpMethod.GET, entity, String.class
        );

        assertEquals(HttpStatus.OK, response.getStatusCode());
    }
}
```

---

## Diagrama de Flujo: Test de Integración

```mermaid
sequenceDiagram
    participant Test as Test Method
    participant Rest as TestRestTemplate
    participant Server as Servidor Tomcat
    participant Filter as Filtros
    participant Ctrl as Controller
    participant Svc as Service
    participant Repo as Repository
    participant DB as Base de Datos

    Test->>Rest: postForEntity("/api/usuarios", dto)
    Rest->>Server: HTTP POST (real)
    Server->>Filter: Procesar request
    Filter->>Ctrl: @PostMapping
    Ctrl->>Svc: crear(dto)
    Svc->>Repo: save(entity)
    Repo->>DB: INSERT
    DB-->>Repo: entity con ID
    Repo-->>Svc: entity
    Svc-->>Ctrl: responseDTO
    Ctrl-->>Server: ResponseEntity (201)
    Server-->>Rest: HTTP Response
    Rest-->>Test: ResponseEntity<DTO>
    Test->>Test: assertEquals(201, status)
```

---

## Ejercicios

### Ejercicio 1: CRUD Completo
Escribe un test de integración con `@SpringBootTest` y `TestRestTemplate` que pruebe el flujo CRUD completo de un recurso (Producto, Pedido, etc.). Verifica tanto las respuestas HTTP como el estado de la BD.

### Ejercicio 2: Validaciones End-to-End
Testea que las validaciones funcionan end-to-end: envía datos inválidos y verifica que se retorna 400 con los mensajes de error correctos.

### Ejercicio 3: Concurrencia
Escribe un test que simule dos usuarios creando el mismo recurso simultáneamente y verifica que el constraint de unicidad funciona correctamente.

### Ejercicio 4: WebTestClient
Reescribe los tests del Ejercicio 1 usando `WebTestClient` en lugar de `TestRestTemplate`.

### Ejercicio 5: Perfiles y Configuración
Crea perfiles "test" e "integration" con configuraciones diferentes y escribe tests que verifiquen que cada perfil carga la configuración correcta.

---

## FAQ y Errores en Entrevistas

### Preguntas Frecuentes

**P: ¿Cuál es la diferencia entre @WebMvcTest y @SpringBootTest?**
R: `@WebMvcTest` solo carga la capa web (controllers, filters) y usa MockMvc sin servidor real. `@SpringBootTest` carga el contexto completo y puede levantar un servidor real. Usa `@WebMvcTest` para tests de controlador aislados y `@SpringBootTest` para tests de integración completos.

**P: ¿TestRestTemplate o WebTestClient?**
R: `TestRestTemplate` es para aplicaciones MVC clásicas (bloqueantes). `WebTestClient` funciona tanto para MVC como para WebFlux (reactivo) y tiene una API más fluida. En proyectos nuevos, `WebTestClient` es preferible.

**P: ¿Los tests de integración son lentos?**
R: Sí, más que los unitarios. El contexto de Spring tarda en inicializarse. Estrategias para mitigar: reutilizar contexto (Spring lo cachea), usar `@DirtiesContext` solo cuando sea necesario, agrupar tests que usan el mismo contexto.

**P: ¿Debo limpiar la BD entre tests?**
R: Sí, para garantizar que los tests sean independientes. Usa `@BeforeEach` con `deleteAll()`, `@Transactional` (rollback automático), o `@DirtiesContext` (recrea el contexto).

### Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| No entender `WebEnvironment.RANDOM_PORT` vs `MOCK` | RANDOM_PORT levanta servidor real; MOCK no |
| Olvidar `@ActiveProfiles("test")` | Sin perfil de test, puede usar config de producción |
| No limpiar datos entre tests | Los tests no son independientes y pueden fallar aleatoriamente |
| Usar `@DirtiesContext` en todos los tests | Muy lento; solo cuando realmente se modifica el contexto |
| No verificar el estado de la BD además de la respuesta HTTP | La respuesta puede ser correcta pero la BD inconsistente |
| Confundir `@MockBean` con `@Mock` en integración | `@MockBean` reemplaza el bean en el contexto de Spring |

### Checklist de Tests de Integración

- [ ] Se usa `@SpringBootTest(webEnvironment = RANDOM_PORT)`
- [ ] Se limpia la BD entre tests (@BeforeEach, @Transactional)
- [ ] Se verifica tanto la respuesta HTTP como el estado de la BD
- [ ] Se testean los flujos completos (happy path + error paths)
- [ ] Se usa `@ActiveProfiles("test")` con configuración apropiada
- [ ] Los servicios externos se mockean con `@MockBean`
- [ ] Se verifican los headers HTTP (Location, Content-Type)
- [ ] Se testea la seguridad si aplica
- [ ] Los tests son independientes entre sí
- [ ] El tiempo total de ejecución es razonable (< 2 min)

---

> **Siguiente:** [08 - TestContainers](./08-testcontainers.md) - Aprende a usar contenedores Docker en tus tests.
