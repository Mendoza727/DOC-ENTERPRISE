# 01 - Fundamentos REST

## ¿Qué es REST?

**REST** (Representational State Transfer) es un estilo arquitectónico definido por Roy Fielding en su tesis doctoral (2000). No es un protocolo ni un estándar, sino un conjunto de **restricciones** que, cuando se aplican, producen sistemas distribuidos escalables, simples y desacoplados.

---

## Restricciones de REST

```mermaid
graph TD
    A[REST] --> B[Cliente-Servidor]
    A --> C[Sin Estado - Stateless]
    A --> D[Caché]
    A --> E[Interfaz Uniforme]
    A --> F[Sistema en Capas]
    A --> G[Código bajo demanda - opcional]

    E --> E1[Identificación de recursos]
    E --> E2[Manipulación a través de representaciones]
    E --> E3[Mensajes autodescriptivos]
    E --> E4[HATEOAS]
```

| Restricción | Descripción |
|------------|-------------|
| **Cliente-Servidor** | Separación de responsabilidades: el cliente maneja la UI, el servidor la lógica y datos |
| **Sin Estado (Stateless)** | Cada petición contiene toda la información necesaria; el servidor no almacena estado de sesión |
| **Caché** | Las respuestas deben indicar si pueden ser cacheadas para mejorar rendimiento |
| **Interfaz Uniforme** | Uso consistente de URIs, verbos HTTP, representaciones y HATEOAS |
| **Sistema en Capas** | El cliente no sabe si habla directamente con el servidor o con un intermediario |
| **Código bajo demanda** | (Opcional) El servidor puede enviar código ejecutable al cliente |

---

## Protocolo HTTP

REST se implementa generalmente sobre **HTTP/HTTPS**. Entender HTTP es fundamental.

### Estructura de una Petición HTTP

```
GET /api/v1/productos/42 HTTP/1.1
Host: api.mitienda.com
Accept: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

| Componente | Ejemplo | Descripción |
|-----------|---------|-------------|
| **Método (verbo)** | `GET` | Acción a realizar |
| **URI** | `/api/v1/productos/42` | Identificador del recurso |
| **Versión HTTP** | `HTTP/1.1` | Versión del protocolo |
| **Headers** | `Accept: application/json` | Metadatos de la petición |
| **Body** | `{ "nombre": "..." }` | Datos enviados (POST, PUT, PATCH) |

### Estructura de una Respuesta HTTP

```
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: max-age=3600

{
    "id": 42,
    "nombre": "Laptop Gaming",
    "precio": 1299.99
}
```

---

## Verbos HTTP

### Tabla Completa de Verbos

| Verbo | Propósito | Body Request | Body Response | Idempotente | Seguro |
|-------|----------|-------------|---------------|-------------|--------|
| `GET` | Obtener recurso(s) | No | Sí | Sí | Sí |
| `POST` | Crear recurso | Sí | Sí | **No** | No |
| `PUT` | Reemplazar recurso completo | Sí | Opcional | Sí | No |
| `PATCH` | Actualizar parcialmente | Sí | Sí | **No*** | No |
| `DELETE` | Eliminar recurso | No | Opcional | Sí | No |
| `HEAD` | Como GET sin body | No | No | Sí | Sí |
| `OPTIONS` | Obtener métodos permitidos | No | Sí | Sí | Sí |

> *PATCH puede ser idempotente dependiendo de la implementación.

### Ejemplos con Spring Boot

```java
// GET - Obtener todos los productos
// Seguro e idempotente: múltiples llamadas devuelven el mismo resultado
@GetMapping("/api/v1/productos")
public ResponseEntity<List<ProductoDTO>> listarProductos() {
    List<ProductoDTO> productos = productoService.listarTodos();
    return ResponseEntity.ok(productos);
}

// GET - Obtener un producto por ID
// URI identifica un recurso específico
@GetMapping("/api/v1/productos/{id}")
public ResponseEntity<ProductoDTO> obtenerProducto(@PathVariable Long id) {
    ProductoDTO producto = productoService.buscarPorId(id);
    return ResponseEntity.ok(producto);
}

// POST - Crear un nuevo producto
// NO es idempotente: cada llamada crea un recurso nuevo
@PostMapping("/api/v1/productos")
public ResponseEntity<ProductoDTO> crearProducto(
        @Valid @RequestBody ProductoRequestDTO request) {
    ProductoDTO creado = productoService.crear(request);
    URI location = URI.create("/api/v1/productos/" + creado.id());
    return ResponseEntity.created(location).body(creado);
}

// PUT - Reemplazar un producto completo
// Idempotente: múltiples llamadas con el mismo body producen el mismo resultado
@PutMapping("/api/v1/productos/{id}")
public ResponseEntity<ProductoDTO> actualizarProducto(
        @PathVariable Long id,
        @Valid @RequestBody ProductoRequestDTO request) {
    ProductoDTO actualizado = productoService.actualizar(id, request);
    return ResponseEntity.ok(actualizado);
}

// PATCH - Actualizar parcialmente un producto
// Solo se envían los campos que cambian
@PatchMapping("/api/v1/productos/{id}")
public ResponseEntity<ProductoDTO> actualizarParcial(
        @PathVariable Long id,
        @RequestBody Map<String, Object> campos) {
    ProductoDTO actualizado = productoService.actualizarParcial(id, campos);
    return ResponseEntity.ok(actualizado);
}

// DELETE - Eliminar un producto
// Idempotente: eliminar algo que ya no existe no causa error
@DeleteMapping("/api/v1/productos/{id}")
public ResponseEntity<Void> eliminarProducto(@PathVariable Long id) {
    productoService.eliminar(id);
    return ResponseEntity.noContent().build();
}
```

---

## Idempotencia

Un método es **idempotente** si realizar la misma operación múltiples veces produce el **mismo resultado** en el servidor.

```mermaid
graph LR
    subgraph "Idempotente (GET, PUT, DELETE)"
        A1[Request 1] -->|Resultado X| S1[Servidor]
        A2[Request 2] -->|Resultado X| S1
        A3[Request N] -->|Resultado X| S1
    end

    subgraph "NO Idempotente (POST)"
        B1[Request 1] -->|Crea recurso A| S2[Servidor]
        B2[Request 2] -->|Crea recurso B| S2
        B3[Request N] -->|Crea recurso N| S2
    end
```

### ¿Por qué importa la idempotencia?

1. **Reintentos seguros**: Si una petición PUT falla por timeout, puedes reenviarla sin riesgo
2. **Caché**: Los métodos idempotentes y seguros (GET) se pueden cachear
3. **Diseño robusto**: Ayuda a manejar errores de red y duplicados

### Ejemplo Práctico de Idempotencia

```java
// PUT es idempotente: esta operación siempre deja el recurso en el mismo estado
// sin importar cuántas veces se ejecute
@PutMapping("/api/v1/productos/{id}/precio")
public ResponseEntity<ProductoDTO> fijarPrecio(
        @PathVariable Long id,
        @RequestBody PrecioDTO precio) {
    // Siempre establece el precio al valor dado
    // No importa si se llama 1 o 100 veces
    ProductoDTO actualizado = productoService.fijarPrecio(id, precio.valor());
    return ResponseEntity.ok(actualizado);
}

// POST NO es idempotente: cada llamada crea un pedido nuevo
@PostMapping("/api/v1/pedidos")
public ResponseEntity<PedidoDTO> crearPedido(
        @Valid @RequestBody PedidoRequestDTO request) {
    // Cada invocación genera un pedido distinto
    PedidoDTO pedido = pedidoService.crear(request);
    return ResponseEntity.status(HttpStatus.CREATED).body(pedido);
}

// Patrón para hacer POST idempotente: usar una clave de idempotencia
@PostMapping("/api/v1/pagos")
public ResponseEntity<PagoDTO> procesarPago(
        @RequestHeader("Idempotency-Key") String idempotencyKey,
        @Valid @RequestBody PagoRequestDTO request) {
    // Si ya se procesó con esta clave, retorna el resultado anterior
    Optional<PagoDTO> existente = pagoService.buscarPorClave(idempotencyKey);
    if (existente.isPresent()) {
        return ResponseEntity.ok(existente.get());
    }
    PagoDTO pago = pagoService.procesar(idempotencyKey, request);
    return ResponseEntity.status(HttpStatus.CREATED).body(pago);
}
```

---

## Recursos y URIs

Un **recurso** es cualquier concepto que pueda ser identificado, nombrado y direccionado. Los recursos se identifican mediante **URIs** (Uniform Resource Identifiers).

### Convenciones de Nomenclatura

| Regla | Correcto | Incorrecto |
|-------|----------|------------|
| Sustantivos en plural | `/productos` | `/producto`, `/getProductos` |
| Minúsculas | `/productos` | `/Productos` |
| Guiones para separar | `/lineas-pedido` | `/lineasPedido`, `/lineas_pedido` |
| Sin verbos en la URI | `/productos` | `/obtenerProductos` |
| Jerarquía con `/` | `/clientes/5/pedidos` | `/pedidosDelCliente5` |
| Sin extensiones | `/productos/42` | `/productos/42.json` |
| Sin slash final | `/productos` | `/productos/` |

### Tipos de Recursos

```java
// Recurso de colección: representa un conjunto de recursos
// GET /api/v1/productos → lista todos
// POST /api/v1/productos → crea uno nuevo

// Recurso individual: representa una instancia específica
// GET /api/v1/productos/42 → obtiene el producto 42
// PUT /api/v1/productos/42 → actualiza el producto 42
// DELETE /api/v1/productos/42 → elimina el producto 42

// Sub-recurso: recurso relacionado jerárquicamente
// GET /api/v1/clientes/7/pedidos → pedidos del cliente 7
// GET /api/v1/clientes/7/pedidos/15 → pedido 15 del cliente 7

// Recurso de acción (cuando no encaja en CRUD):
// POST /api/v1/pedidos/15/cancelar → acción sobre el pedido
// POST /api/v1/productos/42/publicar → acción sobre el producto
```

---

## Representaciones y Content Negotiation

El mismo recurso puede tener múltiples representaciones (JSON, XML, etc.). El cliente y el servidor negocian el formato mediante headers.

```java
// El cliente solicita JSON
// Accept: application/json

// El cliente solicita XML
// Accept: application/xml

// Spring Boot soporta content negotiation automáticamente
@GetMapping(
    value = "/api/v1/productos/{id}",
    produces = {MediaType.APPLICATION_JSON_VALUE, MediaType.APPLICATION_XML_VALUE}
)
public ResponseEntity<ProductoDTO> obtenerProducto(@PathVariable Long id) {
    // Spring serializa automáticamente según el header Accept
    return ResponseEntity.ok(productoService.buscarPorId(id));
}
```

### Configuración de Content Negotiation

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void configureContentNegotiation(ContentNegotiationConfigurer configurer) {
        configurer
            // Usar header Accept (por defecto)
            .favorParameter(false)
            // Formato por defecto: JSON
            .defaultContentType(MediaType.APPLICATION_JSON)
            // Tipos soportados
            .mediaType("json", MediaType.APPLICATION_JSON)
            .mediaType("xml", MediaType.APPLICATION_XML);
    }
}
```

---

## REST vs Otros Estilos

| Característica | REST | SOAP | GraphQL | gRPC |
|---------------|------|------|---------|------|
| Protocolo | HTTP | HTTP, SMTP, etc. | HTTP | HTTP/2 |
| Formato | JSON, XML | XML (WSDL) | JSON | Protocol Buffers |
| Tipado | Débil | Fuerte (XSD) | Fuerte (Schema) | Fuerte (Proto) |
| Caché | HTTP nativo | Complejo | Complejo | No nativo |
| Curva de aprendizaje | Baja | Alta | Media | Media |
| Over/Under-fetching | Posible | N/A | Resuelto | N/A |
| Streaming | No nativo | No | Subscriptions | Sí |

---

## Statelessness en la Práctica

```java
// INCORRECTO: almacenando estado en el servidor
@RestController
public class CarritoController {
    // Esto rompe la restricción stateless
    private Map<String, List<Producto>> carritos = new HashMap<>();

    @PostMapping("/carrito/agregar")
    public void agregar(HttpSession session, @RequestBody Producto p) {
        // Usar sesiones HTTP viola REST puro
        List<Producto> carrito = (List<Producto>) session.getAttribute("carrito");
        carrito.add(p);
    }
}

// CORRECTO: stateless con token JWT
@RestController
@RequestMapping("/api/v1/carritos")
public class CarritoController {

    private final CarritoService carritoService;

    // El carrito se persiste en BD, identificado por el usuario del token
    @PostMapping("/{carritoId}/items")
    public ResponseEntity<CarritoDTO> agregarItem(
            @PathVariable Long carritoId,
            @RequestBody @Valid ItemRequestDTO item,
            @AuthenticationPrincipal UserDetails user) {
        // El estado viene del token (user) y la BD (carritoId)
        CarritoDTO actualizado = carritoService.agregarItem(
            carritoId, item, user.getUsername()
        );
        return ResponseEntity.ok(actualizado);
    }
}
```

---

## FAQ - Preguntas Frecuentes

**¿REST y RESTful son lo mismo?**
No exactamente. REST es el estilo arquitectónico. RESTful describe una implementación que cumple las restricciones de REST. Muchas APIs que se llaman "REST" en realidad son solo "HTTP APIs" porque no cumplen todas las restricciones.

**¿PUT o PATCH para actualizar?**
Usa **PUT** cuando envías el recurso completo (todos los campos). Usa **PATCH** cuando solo envías los campos que cambian. PUT es idempotente por definición; PATCH puede serlo dependiendo de la implementación.

**¿Por qué POST no es idempotente?**
Porque cada invocación de POST puede crear un recurso nuevo. Si envías la misma petición POST dos veces, obtienes dos recursos distintos.

**¿Verbos en las URIs son aceptables?**
En REST puro, no. Los verbos HTTP (GET, POST, PUT, DELETE) expresan la acción. Sin embargo, para acciones que no son CRUD (como "cancelar" o "activar"), muchos equipos aceptan `/pedidos/15/cancelar` como un compromiso práctico.

---

## Errores Comunes en Entrevistas

| Error | Por qué está mal | Corrección |
|-------|------------------|------------|
| "REST es un protocolo" | REST es un estilo arquitectónico, no un protocolo | REST es un conjunto de restricciones arquitectónicas |
| "REST solo funciona con JSON" | REST es agnóstico al formato | REST puede usar JSON, XML, HTML, texto, etc. |
| "GET puede tener body" | Aunque técnicamente posible, está desaconsejado | Usa query parameters o POST para búsquedas complejas |
| "PUT crea o actualiza" | PUT puede crear si el cliente conoce la URI, pero normalmente se usa POST para crear | PUT reemplaza; POST crea |
| "PATCH envía solo un campo" | PATCH envía una serie de operaciones/cambios parciales | Puede enviar múltiples campos parciales |

---

## Ejercicios Prácticos

### Ejercicio 1: Diseño de URIs
Diseña las URIs para un sistema de biblioteca con libros, autores y préstamos. Indica qué verbo HTTP usar para cada operación.

### Ejercicio 2: Idempotencia
Implementa un endpoint POST que sea idempotente usando el patrón Idempotency-Key. Verifica que llamar dos veces con la misma clave produce el mismo resultado.

### Ejercicio 3: Content Negotiation
Configura un controller que devuelva JSON o XML según el header `Accept` del cliente. Prueba con cURL o Postman.

### Ejercicio 4: Análisis REST
Dado el siguiente conjunto de endpoints, identifica cuáles violan las restricciones REST y propón correcciones:
```
GET /getUsuarios
POST /usuarios/crear
GET /usuarios/eliminar/5
PUT /usuarios/actualizar
GET /buscarUsuariosPorNombre?name=Juan
```

---

## Enlaces y Referencias

- [Tesis de Roy Fielding (Capítulo 5)](https://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)
- [RFC 9110 - HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [REST API Tutorial](https://restfulapi.net/)
- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines)
- [Spring Web MVC Documentation](https://docs.spring.io/spring-framework/reference/web/webmvc.html)
