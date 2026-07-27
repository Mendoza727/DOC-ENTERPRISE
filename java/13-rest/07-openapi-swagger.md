# 07 - Documentación con OpenAPI y Swagger UI

## Introducción

**OpenAPI** (antes Swagger Specification) es el estándar para describir APIs REST de forma legible por máquinas y humanos. **Springdoc OpenAPI** es la librería que genera automáticamente la documentación OpenAPI 3.x para aplicaciones Spring Boot 3.x.

---

## Dependencia Maven

```xml
<!-- Springdoc OpenAPI para Spring Boot 3.x -->
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.5.0</version>
</dependency>
```

Una vez agregada, la documentación está disponible automáticamente:

| URL | Contenido |
|-----|-----------|
| `/swagger-ui.html` | Interfaz gráfica interactiva |
| `/v3/api-docs` | Especificación OpenAPI en JSON |
| `/v3/api-docs.yaml` | Especificación OpenAPI en YAML |

---

## Configuración

### application.yml

```yaml
springdoc:
  api-docs:
    enabled: true                    # Habilitar/deshabilitar la documentación
    path: /v3/api-docs              # Ruta del JSON OpenAPI
  swagger-ui:
    enabled: true                    # Habilitar/deshabilitar Swagger UI
    path: /swagger-ui.html          # Ruta de la UI
    try-it-out-enabled: true        # Permitir probar endpoints desde la UI
    filter: true                     # Habilitar filtro de búsqueda
    tags-sorter: alpha              # Ordenar tags alfabéticamente
    operations-sorter: method       # Ordenar operaciones por método HTTP
  show-actuator: false              # No mostrar endpoints de actuator
  packages-to-scan: com.ejemplo.controller  # Paquetes a escanear
  default-produces-media-type: application/json
  default-consumes-media-type: application/json
```

### Configuración Programática

```java
@Configuration
public class OpenApiConfig {

    /**
     * Configuración global de la documentación OpenAPI.
     * Define metadatos, servidores, y seguridad global.
     */
    @Bean
    public OpenAPI customOpenAPI() {
        return new OpenAPI()
            .info(new Info()
                .title("API de Tienda Online")
                .description("""
                    API REST para gestión de productos, pedidos y clientes.

                    ## Autenticación
                    Esta API usa **JWT Bearer tokens** para autenticación.
                    Obtén un token en el endpoint `/api/v1/auth/login`.

                    ## Rate Limiting
                    - 100 peticiones por minuto para usuarios autenticados
                    - 20 peticiones por minuto para usuarios anónimos
                    """)
                .version("1.0.0")
                .contact(new Contact()
                    .name("Equipo de Desarrollo")
                    .email("api@mitienda.com")
                    .url("https://mitienda.com"))
                .license(new License()
                    .name("MIT License")
                    .url("https://opensource.org/licenses/MIT")))
            .externalDocs(new ExternalDocumentation()
                .description("Wiki del proyecto")
                .url("https://wiki.mitienda.com"))
            // Servidores
            .addServersItem(new Server()
                .url("http://localhost:8080")
                .description("Desarrollo local"))
            .addServersItem(new Server()
                .url("https://api.staging.mitienda.com")
                .description("Staging"))
            .addServersItem(new Server()
                .url("https://api.mitienda.com")
                .description("Producción"))
            // Esquema de seguridad JWT
            .addSecurityItem(new SecurityRequirement()
                .addList("Bearer Authentication"))
            .components(new Components()
                .addSecuritySchemes("Bearer Authentication",
                    new SecurityScheme()
                        .type(SecurityScheme.Type.HTTP)
                        .scheme("bearer")
                        .bearerFormat("JWT")
                        .description("Ingrese el token JWT")));
    }

    /**
     * Agrupar endpoints por versión.
     */
    @Bean
    public GroupedOpenApi publicApiV1() {
        return GroupedOpenApi.builder()
            .group("v1")
            .pathsToMatch("/api/v1/**")
            .build();
    }

    @Bean
    public GroupedOpenApi publicApiV2() {
        return GroupedOpenApi.builder()
            .group("v2")
            .pathsToMatch("/api/v2/**")
            .build();
    }
}
```

---

## Anotaciones de Documentación

### @Tag - Agrupar Endpoints

```java
@RestController
@RequestMapping("/api/v1/productos")
@Tag(
    name = "Productos",
    description = "Operaciones CRUD para gestión de productos del catálogo"
)
public class ProductoController {
    // ...
}
```

### @Operation - Documentar un Endpoint

```java
@Operation(
    summary = "Obtener producto por ID",
    description = """
        Retorna los detalles completos de un producto dado su identificador único.
        Incluye información de categoría, precio con impuestos y disponibilidad.
        """,
    operationId = "obtenerProductoPorId"
)
@ApiResponses(value = {
    @ApiResponse(
        responseCode = "200",
        description = "Producto encontrado exitosamente",
        content = @Content(
            mediaType = "application/json",
            schema = @Schema(implementation = ProductoResponseDTO.class),
            examples = @ExampleObject(value = """
                {
                    "id": 42,
                    "nombre": "Laptop Gaming Pro",
                    "precio": 1299.99,
                    "descripcion": "Laptop de alto rendimiento",
                    "categoria": "Electrónica",
                    "stock": 15,
                    "activo": true
                }
                """)
        )
    ),
    @ApiResponse(
        responseCode = "404",
        description = "Producto no encontrado",
        content = @Content(
            mediaType = "application/json",
            schema = @Schema(implementation = ApiError.class),
            examples = @ExampleObject(value = """
                {
                    "status": 404,
                    "mensaje": "Producto con ID 999 no encontrado",
                    "path": "/api/v1/productos/999",
                    "timestamp": "2026-07-25T10:30:00"
                }
                """)
        )
    ),
    @ApiResponse(
        responseCode = "401",
        description = "No autenticado",
        content = @Content
    )
})
@GetMapping("/{id}")
public ResponseEntity<ProductoResponseDTO> obtener(
        @Parameter(
            description = "ID único del producto",
            required = true,
            example = "42"
        )
        @PathVariable Long id) {
    return ResponseEntity.ok(productoService.buscarPorId(id));
}
```

### @Parameter - Documentar Parámetros

```java
@Operation(summary = "Buscar productos con filtros")
@GetMapping("/buscar")
public ResponseEntity<Page<ProductoResponseDTO>> buscar(

    @Parameter(description = "Término de búsqueda en el nombre", example = "laptop")
    @RequestParam(required = false) String nombre,

    @Parameter(description = "Precio mínimo", example = "100.00")
    @RequestParam(required = false) BigDecimal precioMin,

    @Parameter(description = "Precio máximo", example = "2000.00")
    @RequestParam(required = false) BigDecimal precioMax,

    @Parameter(description = "ID de la categoría", example = "3")
    @RequestParam(required = false) Long categoriaId,

    @Parameter(description = "Solo productos activos", example = "true")
    @RequestParam(required = false) Boolean activo,

    @Parameter(hidden = true) // Ocultar Pageable de la documentación
    @PageableDefault(size = 20) Pageable pageable) {

    // ...
    return ResponseEntity.ok(resultados);
}
```

### @Schema - Documentar DTOs

```java
@Schema(
    description = "Datos requeridos para crear o actualizar un producto",
    requiredProperties = {"nombre", "precio", "categoriaId"}
)
public record ProductoRequestDTO(

    @Schema(
        description = "Nombre del producto",
        example = "Laptop Gaming Pro",
        minLength = 2,
        maxLength = 100
    )
    @NotBlank
    String nombre,

    @Schema(
        description = "Precio del producto en USD",
        example = "1299.99",
        minimum = "0.01"
    )
    @NotNull @Positive
    BigDecimal precio,

    @Schema(
        description = "Descripción detallada del producto",
        example = "Laptop de alto rendimiento para gaming con RTX 4080",
        maxLength = 500
    )
    String descripcion,

    @Schema(
        description = "ID de la categoría a la que pertenece",
        example = "3"
    )
    @NotNull
    Long categoriaId,

    @Schema(
        description = "Código SKU único del producto",
        example = "ELEC-001",
        pattern = "^[A-Z]{2,5}-\\d{3,6}$"
    )
    @NotBlank
    String sku,

    @Schema(
        description = "Cantidad en stock",
        example = "50",
        minimum = "0",
        defaultValue = "0"
    )
    Integer stock

) {}

// DTO de respuesta documentado
@Schema(description = "Datos completos de un producto")
public record ProductoResponseDTO(

    @Schema(description = "ID único del producto", example = "42")
    Long id,

    @Schema(description = "Nombre del producto", example = "Laptop Gaming Pro")
    String nombre,

    @Schema(description = "Precio en USD", example = "1299.99")
    BigDecimal precio,

    @Schema(description = "Descripción", example = "Laptop de alto rendimiento")
    String descripcion,

    @Schema(description = "Nombre de la categoría", example = "Electrónica")
    String categoriaNombre,

    @Schema(description = "Cantidad disponible en stock", example = "15")
    Integer stock,

    @Schema(description = "Estado del producto", example = "true")
    Boolean activo,

    @Schema(description = "Fecha de creación", example = "2026-07-25T10:30:00")
    LocalDateTime creadoEn

) {}
```

---

## Controller Completamente Documentado

```java
@RestController
@RequestMapping("/api/v1/productos")
@Tag(name = "Productos", description = "API para gestión del catálogo de productos")
public class ProductoController {

    private final ProductoService productoService;

    public ProductoController(ProductoService productoService) {
        this.productoService = productoService;
    }

    @Operation(summary = "Listar productos", description = "Lista todos los productos con paginación")
    @ApiResponse(responseCode = "200", description = "Lista de productos paginada")
    @GetMapping
    public ResponseEntity<Page<ProductoResponseDTO>> listar(
            @PageableDefault(size = 20) Pageable pageable) {
        return ResponseEntity.ok(productoService.listarPaginado(pageable));
    }

    @Operation(summary = "Obtener producto por ID")
    @ApiResponses({
        @ApiResponse(responseCode = "200", description = "Producto encontrado"),
        @ApiResponse(responseCode = "404", description = "Producto no encontrado")
    })
    @GetMapping("/{id}")
    public ResponseEntity<ProductoResponseDTO> obtener(@PathVariable Long id) {
        return ResponseEntity.ok(productoService.buscarPorId(id));
    }

    @Operation(summary = "Crear producto", description = "Crea un nuevo producto en el catálogo")
    @ApiResponses({
        @ApiResponse(responseCode = "201", description = "Producto creado exitosamente"),
        @ApiResponse(responseCode = "400", description = "Datos de entrada inválidos"),
        @ApiResponse(responseCode = "409", description = "SKU duplicado")
    })
    @SecurityRequirement(name = "Bearer Authentication")
    @PostMapping
    public ResponseEntity<ProductoResponseDTO> crear(
            @Valid @RequestBody ProductoRequestDTO request) {
        ProductoResponseDTO creado = productoService.crear(request);
        URI location = ServletUriComponentsBuilder
            .fromCurrentRequest().path("/{id}")
            .buildAndExpand(creado.id()).toUri();
        return ResponseEntity.created(location).body(creado);
    }

    @Operation(summary = "Actualizar producto")
    @ApiResponses({
        @ApiResponse(responseCode = "200", description = "Producto actualizado"),
        @ApiResponse(responseCode = "400", description = "Datos inválidos"),
        @ApiResponse(responseCode = "404", description = "Producto no encontrado")
    })
    @SecurityRequirement(name = "Bearer Authentication")
    @PutMapping("/{id}")
    public ResponseEntity<ProductoResponseDTO> actualizar(
            @PathVariable Long id,
            @Valid @RequestBody ProductoRequestDTO request) {
        return ResponseEntity.ok(productoService.actualizar(id, request));
    }

    @Operation(summary = "Eliminar producto")
    @ApiResponses({
        @ApiResponse(responseCode = "204", description = "Producto eliminado"),
        @ApiResponse(responseCode = "404", description = "Producto no encontrado")
    })
    @SecurityRequirement(name = "Bearer Authentication")
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> eliminar(@PathVariable Long id) {
        productoService.eliminar(id);
        return ResponseEntity.noContent().build();
    }
}
```

---

## Seguridad en Swagger UI

```java
// Configurar JWT en la documentación
@Bean
public OpenAPI openAPI() {
    return new OpenAPI()
        .info(new Info().title("Mi API").version("1.0"))
        .addSecurityItem(new SecurityRequirement()
            .addList("Bearer Authentication"))
        .components(new Components()
            .addSecuritySchemes("Bearer Authentication",
                new SecurityScheme()
                    .type(SecurityScheme.Type.HTTP)
                    .scheme("bearer")
                    .bearerFormat("JWT")));
}

// Excluir endpoints de seguridad del requirement global
@Operation(summary = "Login", security = {}) // security vacío = sin auth
@PostMapping("/api/v1/auth/login")
public ResponseEntity<TokenDTO> login(@RequestBody LoginDTO loginDTO) {
    // ...
}
```

---

## Personalizar Swagger UI con Spring Security

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                // Permitir acceso a Swagger UI sin autenticación
                .requestMatchers(
                    "/swagger-ui/**",
                    "/swagger-ui.html",
                    "/v3/api-docs/**",
                    "/v3/api-docs.yaml"
                ).permitAll()
                .anyRequest().authenticated()
            );
        return http.build();
    }
}
```

---

## Ocultar Endpoints o Parámetros

```java
// Ocultar un endpoint completo de la documentación
@Operation(hidden = true)
@GetMapping("/interno/health")
public String health() {
    return "OK";
}

// Ocultar un controller completo
@Hidden
@RestController
@RequestMapping("/api/internal")
public class InternalController {
    // No aparece en Swagger UI
}

// Ocultar un parámetro
@GetMapping("/buscar")
public ResponseEntity<List<ProductoDTO>> buscar(
    @RequestParam String nombre,
    @Parameter(hidden = true) @RequestParam(required = false) String internalKey) {
    // internalKey no aparece en la documentación
    return ResponseEntity.ok(productoService.buscar(nombre));
}
```

---

## Deshabilitar en Producción

```yaml
# application-prod.yml
springdoc:
  api-docs:
    enabled: false
  swagger-ui:
    enabled: false
```

```java
// O condicionalmente por perfil
@Configuration
@Profile("!prod") // Solo activo en perfiles que no sean producción
public class OpenApiConfig {

    @Bean
    public OpenAPI customOpenAPI() {
        return new OpenAPI()
            .info(new Info().title("Mi API").version("1.0"));
    }
}
```

---

## FAQ - Preguntas Frecuentes

**¿Springdoc vs Springfox?**
**Springdoc** es la elección para Spring Boot 3.x. Springfox no tiene soporte para Spring Boot 3.x y Jakarta EE. Springdoc es activamente mantenido y soporta OpenAPI 3.

**¿Debo documentar todos los endpoints?**
Sí, todos los endpoints públicos deben estar documentados. Los internos pueden ocultarse con `@Hidden`.

**¿La documentación reemplaza pruebas manuales?**
No. Swagger UI es útil para explorar y probar rápidamente, pero las pruebas automatizadas (unit, integration) son imprescindibles.

---

## Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Usar Springfox con Spring Boot 3.x | Springfox no es compatible; usar Springdoc |
| Exponer Swagger UI en producción | Deshabilitar con `springdoc.swagger-ui.enabled=false` |
| No documentar códigos de error | Usar `@ApiResponse` para cada código posible |
| No incluir ejemplos | Los ejemplos ayudan enormemente a los consumidores |
| No proteger Swagger UI | En staging, proteger con autenticación básica |

---

## Ejercicios Prácticos

### Ejercicio 1
Configura Springdoc OpenAPI en un proyecto Spring Boot 3.x y documenta un CRUD completo con ejemplos de request/response.

### Ejercicio 2
Crea grupos de documentación separados para v1 y v2 de la API con `GroupedOpenApi`.

### Ejercicio 3
Configura seguridad JWT en la documentación y verifica que puedes autenticarte desde Swagger UI.

---

## Enlaces y Referencias

- [Springdoc OpenAPI Documentation](https://springdoc.org/)
- [OpenAPI Specification](https://spec.openapis.org/oas/v3.1.0)
- [Swagger UI](https://swagger.io/tools/swagger-ui/)
- [Baeldung - Springdoc OpenAPI](https://www.baeldung.com/spring-rest-openapi-documentation)
