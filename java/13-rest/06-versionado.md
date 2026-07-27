# 06 - Versionado de APIs REST

## ¿Por Qué Versionar?

Las APIs evolucionan. Nuevos campos, cambios en la estructura de respuestas, eliminación de endpoints. Sin versionado, cualquier cambio que rompa la compatibilidad afecta a **todos** los clientes existentes.

```mermaid
graph TD
    A[API v1 - Original] --> B[App Móvil v1]
    A --> C[Web Frontend v1]

    D[API v2 - Nuevos campos] --> E[App Móvil v2]
    D --> F[Web Frontend v2]

    A --> G[Clientes legacy siguen funcionando]
    D --> H[Nuevos clientes usan v2]
```

---

## Estrategias de Versionado

### Comparativa

| Estrategia | Ejemplo | Ventajas | Desventajas |
|-----------|---------|----------|-------------|
| **URI Path** | `/api/v1/productos` | Simple, visible, cacheable | Duplica rutas |
| **Query Param** | `/api/productos?version=1` | Fácil de implementar | Fácil de olvidar, no cacheable |
| **Header Custom** | `X-API-Version: 1` | Limpia la URI | No visible en navegador |
| **Media Type** | `Accept: application/vnd.api.v1+json` | Más "RESTful" | Compleja de implementar |

---

## 1. Versionado por URI (Recomendado)

Es la estrategia **más utilizada** en la industria por su simplicidad y visibilidad.

```java
// Versión 1 del controller de productos
@RestController
@RequestMapping("/api/v1/productos")
public class ProductoControllerV1 {

    private final ProductoService productoService;

    public ProductoControllerV1(ProductoService productoService) {
        this.productoService = productoService;
    }

    // V1: Respuesta simple
    @GetMapping("/{id}")
    public ResponseEntity<ProductoV1DTO> obtener(@PathVariable Long id) {
        ProductoV1DTO producto = productoService.buscarPorIdV1(id);
        return ResponseEntity.ok(producto);
    }

    // V1 DTO - Estructura original
    public record ProductoV1DTO(
        Long id,
        String nombre,
        double precio,        // double en v1
        String categoria      // String plano en v1
    ) {}
}

// Versión 2 del controller de productos
@RestController
@RequestMapping("/api/v2/productos")
public class ProductoControllerV2 {

    private final ProductoService productoService;

    public ProductoControllerV2(ProductoService productoService) {
        this.productoService = productoService;
    }

    // V2: Respuesta enriquecida con cambios breaking
    @GetMapping("/{id}")
    public ResponseEntity<ProductoV2DTO> obtener(@PathVariable Long id) {
        ProductoV2DTO producto = productoService.buscarPorIdV2(id);
        return ResponseEntity.ok(producto);
    }

    // V2 DTO - Estructura mejorada
    public record ProductoV2DTO(
        Long id,
        String nombre,
        PrecioDTO precio,         // Objeto complejo en v2
        CategoriaDTO categoria,   // Objeto complejo en v2
        List<String> etiquetas,   // Campo nuevo en v2
        LocalDateTime creadoEn    // Campo nuevo en v2
    ) {}

    public record PrecioDTO(
        BigDecimal valor,
        String moneda,
        BigDecimal impuesto
    ) {}

    public record CategoriaDTO(
        Long id,
        String nombre,
        String slug
    ) {}
}
```

### Servicio Compartido entre Versiones

```java
@Service
public class ProductoService {

    private final ProductoRepository productoRepository;

    public ProductoService(ProductoRepository productoRepository) {
        this.productoRepository = productoRepository;
    }

    // La misma lógica interna, diferentes DTOs de salida
    public ProductoV1DTO buscarPorIdV1(Long id) {
        Producto p = buscarEntidad(id);
        return new ProductoV1DTO(
            p.getId(),
            p.getNombre(),
            p.getPrecio().doubleValue(),
            p.getCategoria().getNombre()
        );
    }

    public ProductoV2DTO buscarPorIdV2(Long id) {
        Producto p = buscarEntidad(id);
        return new ProductoV2DTO(
            p.getId(),
            p.getNombre(),
            new PrecioDTO(p.getPrecio(), "USD", p.getImpuesto()),
            new CategoriaDTO(
                p.getCategoria().getId(),
                p.getCategoria().getNombre(),
                p.getCategoria().getSlug()
            ),
            p.getEtiquetas(),
            p.getCreadoEn()
        );
    }

    private Producto buscarEntidad(Long id) {
        return productoRepository.findById(id)
            .orElseThrow(() -> new RecursoNoEncontradoException(
                "Producto " + id + " no encontrado"));
    }
}
```

---

## 2. Versionado por Header Custom

```java
/**
 * Un solo controller que despacha según el header X-API-Version.
 */
@RestController
@RequestMapping("/api/productos")
public class ProductoController {

    private final ProductoService productoService;

    public ProductoController(ProductoService productoService) {
        this.productoService = productoService;
    }

    // Matchea cuando el header X-API-Version es "1"
    @GetMapping(value = "/{id}", headers = "X-API-Version=1")
    public ResponseEntity<ProductoV1DTO> obtenerV1(@PathVariable Long id) {
        return ResponseEntity.ok(productoService.buscarPorIdV1(id));
    }

    // Matchea cuando el header X-API-Version es "2"
    @GetMapping(value = "/{id}", headers = "X-API-Version=2")
    public ResponseEntity<ProductoV2DTO> obtenerV2(@PathVariable Long id) {
        return ResponseEntity.ok(productoService.buscarPorIdV2(id));
    }
}
```

### Ejemplo de Petición con Header

```bash
# Versión 1
curl -H "X-API-Version: 1" https://api.ejemplo.com/api/productos/42

# Versión 2
curl -H "X-API-Version: 2" https://api.ejemplo.com/api/productos/42
```

---

## 3. Versionado por Media Type (Content Negotiation)

El enfoque más "RESTful" según los puristas. Usa el header `Accept` con media types personalizados.

```java
@RestController
@RequestMapping("/api/productos")
public class ProductoController {

    private final ProductoService productoService;

    public ProductoController(ProductoService productoService) {
        this.productoService = productoService;
    }

    // V1: Accept: application/vnd.mitienda.v1+json
    @GetMapping(
        value = "/{id}",
        produces = "application/vnd.mitienda.v1+json"
    )
    public ResponseEntity<ProductoV1DTO> obtenerV1(@PathVariable Long id) {
        return ResponseEntity.ok(productoService.buscarPorIdV1(id));
    }

    // V2: Accept: application/vnd.mitienda.v2+json
    @GetMapping(
        value = "/{id}",
        produces = "application/vnd.mitienda.v2+json"
    )
    public ResponseEntity<ProductoV2DTO> obtenerV2(@PathVariable Long id) {
        return ResponseEntity.ok(productoService.buscarPorIdV2(id));
    }
}
```

```bash
# V1 por media type
curl -H "Accept: application/vnd.mitienda.v1+json" \
     https://api.ejemplo.com/api/productos/42

# V2 por media type
curl -H "Accept: application/vnd.mitienda.v2+json" \
     https://api.ejemplo.com/api/productos/42
```

---

## 4. Versionado por Query Parameter

```java
@RestController
@RequestMapping("/api/productos")
public class ProductoController {

    private final ProductoService productoService;

    public ProductoController(ProductoService productoService) {
        this.productoService = productoService;
    }

    // GET /api/productos/42?version=1
    // GET /api/productos/42?version=2
    @GetMapping("/{id}")
    public ResponseEntity<?> obtener(
            @PathVariable Long id,
            @RequestParam(defaultValue = "2") int version) {
        return switch (version) {
            case 1 -> ResponseEntity.ok(productoService.buscarPorIdV1(id));
            case 2 -> ResponseEntity.ok(productoService.buscarPorIdV2(id));
            default -> ResponseEntity.badRequest()
                .body(Map.of("error", "Versión no soportada: " + version));
        };
    }
}
```

---

## Estrategia Avanzada: Interceptor de Versión

```java
/**
 * Interceptor que resuelve la versión de la API desde múltiples fuentes.
 * Prioridad: Header > Query Param > URI > Default
 */
@Component
public class ApiVersionInterceptor implements HandlerInterceptor {

    private static final String VERSION_ATTRIBUTE = "apiVersion";

    @Override
    public boolean preHandle(HttpServletRequest request,
                            HttpServletResponse response,
                            Object handler) {
        String version = resolverVersion(request);
        request.setAttribute(VERSION_ATTRIBUTE, version);
        return true;
    }

    private String resolverVersion(HttpServletRequest request) {
        // 1. Header personalizado
        String headerVersion = request.getHeader("X-API-Version");
        if (headerVersion != null) return headerVersion;

        // 2. Query parameter
        String paramVersion = request.getParameter("version");
        if (paramVersion != null) return paramVersion;

        // 3. Extraer de la URI (/api/v2/...)
        String uri = request.getRequestURI();
        java.util.regex.Matcher matcher =
            java.util.regex.Pattern.compile("/api/v(\\d+)/").matcher(uri);
        if (matcher.find()) return matcher.group(1);

        // 4. Versión por defecto
        return "2";
    }
}

// Registrar el interceptor
@Configuration
public class WebConfig implements WebMvcConfigurer {

    private final ApiVersionInterceptor apiVersionInterceptor;

    public WebConfig(ApiVersionInterceptor apiVersionInterceptor) {
        this.apiVersionInterceptor = apiVersionInterceptor;
    }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(apiVersionInterceptor)
            .addPathPatterns("/api/**");
    }
}
```

---

## Política de Deprecación

```mermaid
gantt
    title Ciclo de Vida de Versiones API
    dateFormat  YYYY-MM
    section v1
    Activa           :done, v1a, 2024-01, 2025-06
    Deprecada        :active, v1d, 2025-06, 2026-06
    Retirada         :v1r, 2026-06, 2026-07
    section v2
    Activa           :active, v2a, 2025-01, 2027-01
    section v3
    Planificada      :v3p, 2026-06, 2027-06
```

```java
/**
 * Filtro que agrega headers de deprecación a versiones antiguas.
 */
@Component
public class DeprecationFilter extends OncePerRequestFilter {

    // Versiones deprecadas con fecha de retiro
    private static final Map<String, String> DEPRECATED_VERSIONS = Map.of(
        "1", "2026-12-31"
    );

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                     HttpServletResponse response,
                                     FilterChain filterChain)
            throws ServletException, IOException {

        String version = extractVersion(request.getRequestURI());

        if (version != null && DEPRECATED_VERSIONS.containsKey(version)) {
            String retireDate = DEPRECATED_VERSIONS.get(version);
            // Headers estándar de deprecación (RFC 8594)
            response.setHeader("Deprecation", "true");
            response.setHeader("Sunset", retireDate);
            response.setHeader("Link",
                "</api/v2/docs>; rel=\"successor-version\"");
            // Warning header
            response.setHeader("Warning",
                "299 - \"API v" + version + " está deprecada. " +
                "Será retirada el " + retireDate + ". " +
                "Migre a v2.\"");
        }

        filterChain.doFilter(request, response);
    }

    private String extractVersion(String uri) {
        java.util.regex.Matcher m =
            java.util.regex.Pattern.compile("/api/v(\\d+)/").matcher(uri);
        return m.find() ? m.group(1) : null;
    }
}
```

---

## ¿Cuándo Crear una Nueva Versión?

| Cambio | ¿Nueva versión? | Justificación |
|--------|-----------------|---------------|
| Agregar campo opcional a la respuesta | No | Compatible hacia atrás |
| Agregar nuevo endpoint | No | No rompe nada existente |
| Eliminar un campo de la respuesta | **Sí** | Los clientes esperan ese campo |
| Cambiar tipo de un campo (string→object) | **Sí** | Rompe la deserialización |
| Renombrar un campo | **Sí** | Los clientes usan el nombre anterior |
| Cambiar la estructura de error | **Sí** | Los clientes parsean los errores |
| Agregar campo obligatorio al request | **Sí** | Las peticiones existentes fallan |
| Cambiar código de status | **Sí** | Los clientes verifican el status |

---

## FAQ - Preguntas Frecuentes

**¿Cuál estrategia de versionado es mejor?**
**URI Path** es la más práctica y utilizada (GitHub, Google, Twitter, etc.). Es visible, cacheable y fácil de documentar. Media Type es más "pura" en teoría REST, pero más compleja en la práctica.

**¿Cuántas versiones mantener simultáneamente?**
Idealmente **2 o 3**. La versión actual, la anterior (deprecada), y opcionalmente una legacy. Mantener muchas versiones es costoso.

**¿Los cambios no-breaking necesitan nueva versión?**
No. Agregar campos opcionales, nuevos endpoints o headers adicionales son cambios compatibles hacia atrás y no requieren nueva versión.

---

## Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| No versionar desde el inicio | Incluir `/v1/` desde el primer release |
| Crear versión nueva por cualquier cambio | Solo para cambios breaking |
| No comunicar la deprecación | Usar headers Sunset y Deprecation |
| Duplicar toda la lógica entre versiones | Compartir servicios, variar solo DTOs y controllers |
| No establecer política de retiro | Definir fechas claras de sunset |

---

## Ejercicios Prácticos

### Ejercicio 1
Implementa un API con versionado por URI (`/api/v1/` y `/api/v2/`) donde v2 cambie la estructura de respuesta de un endpoint existente.

### Ejercicio 2
Crea un filtro de deprecación que agregue headers `Sunset` y `Deprecation` a las peticiones que usen v1.

### Ejercicio 3
Implementa versionado por Media Type y prueba con cURL usando diferentes headers Accept.

---

## Enlaces y Referencias

- [RFC 8594 - The Sunset HTTP Header Field](https://www.rfc-editor.org/rfc/rfc8594)
- [Microsoft API Versioning Guidelines](https://github.com/microsoft/api-guidelines/blob/vNext/azure/Guidelines.md#api-versioning)
- [Stripe API Versioning](https://stripe.com/docs/api/versioning)
- [Baeldung - REST API Versioning](https://www.baeldung.com/rest-versioning)
