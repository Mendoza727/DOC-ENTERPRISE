# 13 - APIs REST con Spring Boot

## Descripción del Módulo

Este módulo cubre el diseño, implementación y buenas prácticas para construir **APIs RESTful** profesionales con **Spring Boot 3.x** y **Java 21**. Desde los fundamentos del protocolo HTTP hasta temas avanzados como HATEOAS, versionado y documentación con OpenAPI.

---

## Contenido

| # | Archivo | Tema Principal |
|---|---------|---------------|
| 01 | [Fundamentos REST](./01-fundamentos-rest.md) | REST, HTTP, verbos, idempotencia |
| 02 | [Controllers](./02-controllers.md) | @RestController, mappings, ResponseEntity |
| 03 | [Status Codes](./03-status-codes.md) | Códigos HTTP y cuándo usar cada uno |
| 04 | [Validaciones](./04-validaciones.md) | @Valid, Bean Validation en controllers |
| 05 | [Paginación y Filtros](./05-paginacion-filtros.md) | Pageable, Page, Sort, Specification |
| 06 | [Versionado](./06-versionado.md) | URI, header, media type |
| 07 | [OpenAPI / Swagger](./07-openapi-swagger.md) | Springdoc OpenAPI, swagger-ui |
| 08 | [HATEOAS](./08-hateoas.md) | EntityModel, Richardson Maturity Model |
| 09 | [Buenas Prácticas](./09-buenas-practicas.md) | Naming, CORS, rate limiting |

---

## Requisitos Previos

- Java 21 instalado y configurado
- Spring Boot 3.x
- Conocimientos básicos de Spring Framework (Módulos anteriores)
- Maven o Gradle configurado
- Postman, Insomnia o cURL para pruebas

---

## Dependencias Maven Principales

```xml
<!-- spring-boot-starter-web: incluye Spring MVC, Jackson, Tomcat embebido -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<!-- Validación con Jakarta Bean Validation -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>

<!-- Documentación OpenAPI / Swagger UI -->
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.5.0</version>
</dependency>

<!-- HATEOAS -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-hateoas</artifactId>
</dependency>
```

---

## Arquitectura General

```mermaid
graph LR
    A[Cliente HTTP] -->|Request| B[DispatcherServlet]
    B --> C[Controller REST]
    C --> D[Service Layer]
    D --> E[Repository Layer]
    E --> F[(Base de Datos)]
    C -->|Response JSON| A
```

---

## Flujo de una Petición REST

```mermaid
sequenceDiagram
    participant C as Cliente
    participant F as Filtros
    participant D as DispatcherServlet
    participant R as RestController
    participant S as Service
    participant DB as Database

    C->>F: HTTP Request
    F->>D: Filtros aplicados
    D->>R: Mapeo de ruta
    R->>S: Lógica de negocio
    S->>DB: Acceso a datos
    DB-->>S: Resultado
    S-->>R: DTO de respuesta
    R-->>C: HTTP Response (JSON)
```

---

## Checklist de Aprendizaje

- [ ] Comprender los principios REST y la arquitectura cliente-servidor
- [ ] Crear controllers con las anotaciones de Spring MVC
- [ ] Manejar correctamente los códigos de estado HTTP
- [ ] Implementar validaciones con Bean Validation
- [ ] Agregar paginación, ordenamiento y filtros dinámicos
- [ ] Versionar APIs de forma profesional
- [ ] Documentar APIs con OpenAPI y Swagger UI
- [ ] Implementar HATEOAS para APIs de nivel 3
- [ ] Aplicar buenas prácticas de diseño y seguridad

---

## Proyecto de Ejemplo

A lo largo de este módulo construiremos una API REST completa para una **tienda en línea** con las siguientes entidades:

```
Producto → Categoría (ManyToOne)
Pedido → LineaPedido (OneToMany)
Cliente → Pedido (OneToMany)
```

---

## Convenciones Utilizadas

| Convención | Ejemplo |
|-----------|---------|
| URIs en plural y minúsculas | `/api/v1/productos` |
| kebab-case para URIs compuestas | `/api/v1/lineas-pedido` |
| camelCase para campos JSON | `{ "nombreProducto": "..." }` |
| DTOs para entrada y salida | `ProductoRequestDTO`, `ProductoResponseDTO` |

---

## Enlaces Útiles

- [Spring Boot Reference - Web](https://docs.spring.io/spring-boot/reference/web/index.html)
- [Spring MVC Documentation](https://docs.spring.io/spring-framework/reference/web/webmvc.html)
- [RFC 7231 - HTTP Semantics](https://www.rfc-editor.org/rfc/rfc7231)
- [Richardson Maturity Model](https://martinfowler.com/articles/richardsonMaturityModel.html)
- [JSON:API Specification](https://jsonapi.org/)

---

> **Nota:** Todo el código de este módulo es compatible con Spring Boot 3.x y Java 21. Se utilizan records de Java donde sea apropiado para DTOs inmutables.
