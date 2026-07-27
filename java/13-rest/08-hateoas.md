# 08 - HATEOAS y el Modelo de Madurez de Richardson

## ¿Qué es HATEOAS?

**HATEOAS** (Hypermedia As The Engine Of Application State) es una restricción de REST que indica que las respuestas de la API deben incluir **enlaces (links)** que guíen al cliente sobre las acciones disponibles, sin que necesite conocer las URLs de antemano.

---

## Modelo de Madurez de Richardson

Leonard Richardson definió un modelo de 4 niveles para evaluar la madurez de una API REST.

```mermaid
graph BT
    L0["Nivel 0: The Swamp of POX<br/>Un solo endpoint, un solo verbo"]
    L1["Nivel 1: Recursos<br/>Múltiples URIs, un verbo"]
    L2["Nivel 2: Verbos HTTP<br/>URIs + GET, POST, PUT, DELETE + Status codes"]
    L3["Nivel 3: Hypermedia Controls (HATEOAS)<br/>URIs + Verbos + Links"]

    L0 --> L1
    L1 --> L2
    L2 --> L3

    style L3 fill:#4CAF50,color:#fff
```

| Nivel | Nombre | Características | Ejemplo |
|-------|--------|----------------|---------|
| **0** | Swamp of POX | Un endpoint, POST para todo | `POST /api` con acción en el body |
| **1** | Recursos | URIs distintas por recurso | `POST /productos`, `POST /pedidos` |
| **2** | Verbos HTTP | Verbos + status codes correctos | `GET /productos`, `POST /productos`, `DELETE /productos/1` |
| **3** | HATEOAS | Nivel 2 + enlaces hipermedia | Respuestas con `_links` |

> La mayoría de APIs en producción están en **Nivel 2**. HATEOAS (Nivel 3) es el ideal REST pero tiene mayor complejidad.

---

## Dependencia

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-hateoas</artifactId>
</dependency>
```

---

## Conceptos Clave de Spring HATEOAS

```mermaid
classDiagram
    class RepresentationModel {
        +add(Link)
        +getLinks()
    }
    class EntityModel~T~ {
        +T content
        +of(T)
    }
    class CollectionModel~T~ {
        +Collection~T~ content
        +of(Collection)
    }
    class PagedModel~T~ {
        +PageMetadata metadata
    }
    class Link {
        +String href
        +String rel
    }

    RepresentationModel <|-- EntityModel
    RepresentationModel <|-- CollectionModel
    CollectionModel <|-- PagedModel
    RepresentationModel --> Link
```

| Clase | Uso |
|-------|-----|
| `EntityModel<T>` | Envuelve un solo recurso con links |
| `CollectionModel<T>` | Envuelve una colección de recursos con links |
| `PagedModel<T>` | Envuelve una página de recursos con links + metadata de paginación |
| `Link` | Representa un enlace hipermedia con `href` y `rel` |
| `WebMvcLinkBuilder` | Construye links de forma type-safe apuntando a métodos del controller |

---

## EntityModel - Recurso Individual

```java
@RestController
@RequestMapping("/api/v1/productos")
public class ProductoController {

    private final ProductoService productoService;
    private final ProductoModelAssembler assembler;

    public ProductoController(ProductoService productoService,
                              ProductoModelAssembler assembler) {
        this.productoService = productoService;
        this.assembler = assembler;
    }

    /**
     * GET /api/v1/productos/42
     * Retorna el producto envuelto en EntityModel con links HATEOAS.
     */
    @GetMapping("/{id}")
    public ResponseEntity<EntityModel<ProductoDTO>> obtener(@PathVariable Long id) {
        ProductoDTO producto = productoService.buscarPorId(id);

        // Construir EntityModel con links
        EntityModel<ProductoDTO> model = EntityModel.of(producto,
            // Link a sí mismo (self)
            linkTo(methodOn(ProductoController.class).obtener(id))
                .withSelfRel(),
            // Link a la colección
            linkTo(methodOn(ProductoController.class).listar(Pageable.unpaged()))
                .withRel("productos"),
            // Link a la categoría del producto
            linkTo(methodOn(CategoriaController.class)
                .obtener(producto.categoriaId()))
                .withRel("categoria"),
            // Link para actualizar
            linkTo(methodOn(ProductoController.class)
                .actualizar(id, null))
                .withRel("actualizar"),
            // Link para eliminar
            linkTo(methodOn(ProductoController.class)
                .eliminar(id))
                .withRel("eliminar")
        );

        return ResponseEntity.ok(model);
    }
}
```

### Respuesta JSON con HATEOAS

```json
{
    "id": 42,
    "nombre": "Laptop Gaming Pro",
    "precio": 1299.99,
    "descripcion": "Laptop de alto rendimiento",
    "categoriaId": 3,
    "categoriaNombre": "Electrónica",
    "_links": {
        "self": {
            "href": "http://localhost:8080/api/v1/productos/42"
        },
        "productos": {
            "href": "http://localhost:8080/api/v1/productos"
        },
        "categoria": {
            "href": "http://localhost:8080/api/v1/categorias/3"
        },
        "actualizar": {
            "href": "http://localhost:8080/api/v1/productos/42"
        },
        "eliminar": {
            "href": "http://localhost:8080/api/v1/productos/42"
        }
    }
}
```

---

## RepresentationModelAssembler

El `RepresentationModelAssembler` encapsula la lógica de crear los links HATEOAS, evitando duplicar código en cada método del controller.

```java
/**
 * Assembler que convierte ProductoDTO en EntityModel<ProductoDTO> con links.
 * Centraliza la lógica de generación de links HATEOAS.
 */
@Component
public class ProductoModelAssembler
        implements RepresentationModelAssembler<ProductoDTO, EntityModel<ProductoDTO>> {

    @Override
    public EntityModel<ProductoDTO> toModel(ProductoDTO producto) {
        EntityModel<ProductoDTO> model = EntityModel.of(producto);

        // Link a sí mismo
        model.add(linkTo(methodOn(ProductoController.class)
            .obtener(producto.id()))
            .withSelfRel());

        // Link a la colección
        model.add(linkTo(methodOn(ProductoController.class)
            .listar(Pageable.unpaged()))
            .withRel("productos"));

        // Link a la categoría
        if (producto.categoriaId() != null) {
            model.add(linkTo(methodOn(CategoriaController.class)
                .obtener(producto.categoriaId()))
                .withRel("categoria"));
        }

        // Links condicionales según el estado del recurso
        if (Boolean.TRUE.equals(producto.activo())) {
            model.add(linkTo(methodOn(ProductoController.class)
                .desactivar(producto.id()))
                .withRel("desactivar"));
        } else {
            model.add(linkTo(methodOn(ProductoController.class)
                .activar(producto.id()))
                .withRel("activar"));
        }

        if (producto.stock() != null && producto.stock() > 0) {
            model.add(linkTo(methodOn(PedidoController.class)
                .crear(null))
                .withRel("agregar-al-pedido"));
        }

        return model;
    }
}
```

### Controller Simplificado con Assembler

```java
@RestController
@RequestMapping("/api/v1/productos")
public class ProductoController {

    private final ProductoService productoService;
    private final ProductoModelAssembler assembler;
    private final PagedResourcesAssembler<ProductoDTO> pagedAssembler;

    public ProductoController(ProductoService productoService,
                              ProductoModelAssembler assembler,
                              PagedResourcesAssembler<ProductoDTO> pagedAssembler) {
        this.productoService = productoService;
        this.assembler = assembler;
        this.pagedAssembler = pagedAssembler;
    }

    // Recurso individual con links
    @GetMapping("/{id}")
    public ResponseEntity<EntityModel<ProductoDTO>> obtener(@PathVariable Long id) {
        ProductoDTO producto = productoService.buscarPorId(id);
        return ResponseEntity.ok(assembler.toModel(producto));
    }

    // Colección paginada con links de navegación
    @GetMapping
    public ResponseEntity<PagedModel<EntityModel<ProductoDTO>>> listar(
            @PageableDefault(size = 20) Pageable pageable) {
        Page<ProductoDTO> page = productoService.listarPaginado(pageable);

        // El PagedResourcesAssembler genera automáticamente:
        // - Links de paginación (first, prev, next, last)
        // - Metadata de paginación (page, size, totalElements, totalPages)
        // - Aplica el assembler a cada elemento
        PagedModel<EntityModel<ProductoDTO>> pagedModel =
            pagedAssembler.toModel(page, assembler);

        return ResponseEntity.ok(pagedModel);
    }

    // POST retorna el recurso creado con links
    @PostMapping
    public ResponseEntity<EntityModel<ProductoDTO>> crear(
            @Valid @RequestBody ProductoRequestDTO request) {
        ProductoDTO creado = productoService.crear(request);
        EntityModel<ProductoDTO> model = assembler.toModel(creado);

        return ResponseEntity
            .created(model.getRequiredLink(IanaLinkRelations.SELF).toUri())
            .body(model);
    }
}
```

---

## CollectionModel - Colecciones

```java
// Colección sin paginación
@GetMapping("/destacados")
public ResponseEntity<CollectionModel<EntityModel<ProductoDTO>>> listarDestacados() {
    List<ProductoDTO> productos = productoService.listarDestacados();

    // Convertir cada elemento usando el assembler
    List<EntityModel<ProductoDTO>> modelos = productos.stream()
        .map(assembler::toModel)
        .toList();

    // Envolver en CollectionModel con link a la colección
    CollectionModel<EntityModel<ProductoDTO>> collection =
        CollectionModel.of(modelos,
            linkTo(methodOn(ProductoController.class)
                .listarDestacados())
                .withSelfRel()
        );

    return ResponseEntity.ok(collection);
}
```

---

## PagedModel - Colecciones Paginadas

```json
{
    "_embedded": {
        "productoDTOList": [
            {
                "id": 1,
                "nombre": "Laptop Gaming",
                "precio": 1299.99,
                "_links": {
                    "self": { "href": "http://localhost:8080/api/v1/productos/1" },
                    "productos": { "href": "http://localhost:8080/api/v1/productos" },
                    "categoria": { "href": "http://localhost:8080/api/v1/categorias/3" }
                }
            },
            {
                "id": 2,
                "nombre": "Monitor 4K",
                "precio": 499.99,
                "_links": {
                    "self": { "href": "http://localhost:8080/api/v1/productos/2" },
                    "productos": { "href": "http://localhost:8080/api/v1/productos" },
                    "categoria": { "href": "http://localhost:8080/api/v1/categorias/3" }
                }
            }
        ]
    },
    "_links": {
        "first": { "href": "http://localhost:8080/api/v1/productos?page=0&size=20" },
        "self": { "href": "http://localhost:8080/api/v1/productos?page=0&size=20" },
        "next": { "href": "http://localhost:8080/api/v1/productos?page=1&size=20" },
        "last": { "href": "http://localhost:8080/api/v1/productos?page=7&size=20" }
    },
    "page": {
        "size": 20,
        "totalElements": 150,
        "totalPages": 8,
        "number": 0
    }
}
```

---

## Links Condicionales (Affordances)

```java
/**
 * Los links deben ser condicionales: solo mostrar acciones que el
 * usuario puede realizar según el estado del recurso y sus permisos.
 */
@Component
public class PedidoModelAssembler
        implements RepresentationModelAssembler<PedidoDTO, EntityModel<PedidoDTO>> {

    @Override
    public EntityModel<PedidoDTO> toModel(PedidoDTO pedido) {
        EntityModel<PedidoDTO> model = EntityModel.of(pedido);

        // Self link siempre presente
        model.add(linkTo(methodOn(PedidoController.class)
            .obtener(pedido.id())).withSelfRel());

        // Links condicionales según el estado del pedido
        switch (pedido.estado()) {
            case PENDIENTE -> {
                // Puede ser pagado o cancelado
                model.add(linkTo(methodOn(PedidoController.class)
                    .pagar(pedido.id(), null)).withRel("pagar"));
                model.add(linkTo(methodOn(PedidoController.class)
                    .cancelar(pedido.id())).withRel("cancelar"));
                model.add(linkTo(methodOn(PedidoController.class)
                    .actualizar(pedido.id(), null)).withRel("actualizar"));
            }
            case PAGADO -> {
                // Puede ser enviado o reembolsado
                model.add(linkTo(methodOn(PedidoController.class)
                    .enviar(pedido.id())).withRel("enviar"));
                model.add(linkTo(methodOn(PedidoController.class)
                    .reembolsar(pedido.id())).withRel("reembolsar"));
            }
            case ENVIADO -> {
                // Solo puede ser entregado
                model.add(linkTo(methodOn(PedidoController.class)
                    .confirmarEntrega(pedido.id())).withRel("confirmar-entrega"));
                // Link al tracking
                model.add(Link.of(
                    "https://tracking.ejemplo.com/" + pedido.trackingNumber(),
                    "tracking"));
            }
            case ENTREGADO -> {
                // Solo puede dejar una reseña
                model.add(linkTo(methodOn(ResenaController.class)
                    .crear(pedido.id(), null)).withRel("dejar-resena"));
            }
            case CANCELADO, REEMBOLSADO -> {
                // Sin acciones adicionales
            }
        }

        // Link al cliente siempre
        model.add(linkTo(methodOn(ClienteController.class)
            .obtener(pedido.clienteId())).withRel("cliente"));

        return model;
    }
}
```

---

## Máquina de Estados con HATEOAS

```mermaid
stateDiagram-v2
    [*] --> PENDIENTE: Crear pedido
    PENDIENTE --> PAGADO: pagar
    PENDIENTE --> CANCELADO: cancelar
    PAGADO --> ENVIADO: enviar
    PAGADO --> REEMBOLSADO: reembolsar
    ENVIADO --> ENTREGADO: confirmar-entrega
    ENTREGADO --> [*]
    CANCELADO --> [*]
    REEMBOLSADO --> [*]
```

> Los links HATEOAS reflejan las **transiciones válidas** del estado actual. El cliente no necesita conocer la máquina de estados; simplemente sigue los links disponibles.

---

## HAL vs HAL-FORMS

Spring HATEOAS soporta varios media types para hipermedia:

| Media Type | Descripción |
|-----------|-------------|
| `application/hal+json` | HAL (Hypertext Application Language) - por defecto |
| `application/hal-forms+json` | HAL-FORMS - agrega templates de formularios |
| `application/prs.hal-forms+json` | HAL-FORMS provisional |
| `application/collection+json` | Collection+JSON |

```yaml
# Configurar el media type por defecto
spring:
  hateoas:
    use-hal-as-default-json-media-type: true
```

---

## FAQ - Preguntas Frecuentes

**¿Todas las APIs deberían usar HATEOAS?**
No necesariamente. HATEOAS es ideal para APIs públicas donde los clientes no conocen la estructura de antemano. Para APIs internas donde el frontend y backend se despliegan juntos, el Nivel 2 de Richardson suele ser suficiente.

**¿HATEOAS aumenta el tamaño de la respuesta?**
Sí, los links agregan peso al JSON. En la mayoría de los casos es despreciable, pero en dispositivos móviles con conexiones lentas puede importar.

**¿El frontend realmente usa los links HATEOAS?**
En la práctica, pocos frontends aprovechan HATEOAS al 100%. Sin embargo, los links condicionales (acciones según estado) son muy útiles para habilitar/deshabilitar botones en la UI.

---

## Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Confundir HATEOAS con "agregar links" | HATEOAS es que el cliente navega la API solo con los links |
| Pensar que HATEOAS es obligatorio | Es el Nivel 3 de Richardson; la mayoría de APIs son Nivel 2 |
| No usar links condicionales | Los links deben reflejar acciones disponibles según el estado |
| No usar un Assembler | Centralizar la lógica de links en un componente reutilizable |
| No conocer el Richardson Maturity Model | Es una pregunta clásica de entrevista sobre REST |

---

## Ejercicios Prácticos

### Ejercicio 1
Implementa un CRUD completo con HATEOAS para una entidad `Libro` con links a self, colección, autor y editorial.

### Ejercicio 2
Crea un `ModelAssembler` para la entidad `Pedido` que genere links condicionales según el estado (PENDIENTE, PAGADO, ENVIADO, ENTREGADO, CANCELADO).

### Ejercicio 3
Implementa una colección paginada con `PagedModel` que incluya links de navegación first/prev/self/next/last.

---

## Enlaces y Referencias

- [Spring HATEOAS Documentation](https://docs.spring.io/spring-hateoas/docs/current/reference/html/)
- [Richardson Maturity Model - Martin Fowler](https://martinfowler.com/articles/richardsonMaturityModel.html)
- [HAL Specification](https://stateless.group/hal_specification.html)
- [Baeldung - Spring HATEOAS](https://www.baeldung.com/spring-hateoas-tutorial)
