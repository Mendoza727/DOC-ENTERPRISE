# 14 - Seguridad en Spring Boot

## Descripción

Este módulo cubre todos los aspectos de **seguridad** en aplicaciones Spring Boot 3.x con Java 21.
Desde la configuración básica de Spring Security hasta implementaciones avanzadas con JWT, OAuth2
y gestión de sesiones.

---

## Contenido del Módulo

| #  | Archivo                          | Tema Principal                              |
|----|----------------------------------|---------------------------------------------|
| 01 | `01-spring-security-intro.md`    | Arquitectura de Spring Security             |
| 02 | `02-configuracion.md`            | HttpSecurity, requestMatchers               |
| 03 | `03-jwt.md`                      | JWT, JwtAuthenticationFilter, refresh token |
| 04 | `04-oauth2.md`                   | OAuth2, Resource Server                     |
| 05 | `05-roles-authorities.md`        | @PreAuthorize, method security              |
| 06 | `06-password-encoding.md`        | BCrypt, Argon2                              |
| 07 | `07-csrf-cors.md`                | CSRF y CORS                                 |
| 08 | `08-seguridad-avanzada.md`       | Sessions, UserDetailsService                |

---

## Arquitectura General

```mermaid
graph TB
    A[Cliente HTTP] --> B[SecurityFilterChain]
    B --> C[AuthenticationFilter]
    C --> D[AuthenticationManager]
    D --> E[AuthenticationProvider]
    E --> F[UserDetailsService]
    F --> G[Base de Datos]
    B --> H[AuthorizationFilter]
    H --> I[Controlador]

    style A fill:#e1f5fe
    style B fill:#fff3e0
    style I fill:#e8f5e9
```

---

## Dependencias Requeridas

```xml
<!-- pom.xml -->
<dependencies>
    <!-- Spring Security -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>

    <!-- OAuth2 Resource Server (JWT) -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
    </dependency>

    <!-- OAuth2 Client -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-oauth2-client</artifactId>
    </dependency>

    <!-- JJWT (alternativa para JWT manual) -->
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-api</artifactId>
        <version>0.12.6</version>
    </dependency>
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-impl</artifactId>
        <version>0.12.6</version>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-jackson</artifactId>
        <version>0.12.6</version>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

---

## Requisitos Previos

- **Java 21** (LTS)
- **Spring Boot 3.x** (3.2+)
- Conocimiento de HTTP, REST y filtros de servlets
- Módulos anteriores: 01 a 13

---

## Flujo de Autenticación Típico

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Spring Security
    participant A as AuthManager
    participant U as UserDetailsService
    participant DB as Base de Datos

    C->>S: POST /api/auth/login (credentials)
    S->>A: authenticate(UsernamePasswordToken)
    A->>U: loadUserByUsername(username)
    U->>DB: SELECT * FROM users WHERE username = ?
    DB-->>U: User entity
    U-->>A: UserDetails
    A-->>S: Authentication (authenticated)
    S-->>C: 200 OK + JWT Token
```

---

## Convenciones del Módulo

1. Todo el código usa **Spring Boot 3.2+** con la API de `SecurityFilterChain` (no `WebSecurityConfigurerAdapter`)
2. Se utiliza la **nueva API de `requestMatchers`** en lugar de `antMatchers` (deprecado)
3. Los ejemplos incluyen comentarios en español
4. Se cubren tanto aplicaciones **stateless (API REST)** como **stateful (web con sesiones)**

---

## Referencias

- [Spring Security Reference](https://docs.spring.io/spring-security/reference/)
- [Spring Boot Security Auto-configuration](https://docs.spring.io/spring-boot/docs/current/reference/html/web.html#web.security)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [JWT.io](https://jwt.io/)

---

> **Nota:** Spring Security 6.x (incluido en Spring Boot 3.x) introduce cambios significativos
> respecto a versiones anteriores. Todo el código de este módulo sigue la API actual y vigente.
