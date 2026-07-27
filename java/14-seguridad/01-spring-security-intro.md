# 01 - Introducción a Spring Security

## ¿Qué es Spring Security?

Spring Security es el **framework de seguridad** estándar del ecosistema Spring. Proporciona
autenticación, autorización y protección contra ataques comunes de forma declarativa y extensible.

---

## Arquitectura de Spring Security

```mermaid
graph TB
    subgraph "Servlet Container"
        A[DelegatingFilterProxy] --> B[FilterChainProxy]
        B --> C[SecurityFilterChain 1]
        B --> D[SecurityFilterChain 2]
        B --> E[SecurityFilterChain N]
    end

    subgraph "SecurityFilterChain"
        F[CsrfFilter] --> G[AuthenticationFilter]
        G --> H[AuthorizationFilter]
        H --> I[ExceptionTranslationFilter]
    end

    C --> F

    style A fill:#e1f5fe
    style B fill:#fff3e0
    style C fill:#e8f5e9
```

---

## Componentes Principales

| Componente                  | Responsabilidad                                              |
|-----------------------------|--------------------------------------------------------------|
| `SecurityFilterChain`       | Cadena de filtros que procesa cada petición HTTP              |
| `AuthenticationManager`     | Coordina el proceso de autenticación                         |
| `AuthenticationProvider`    | Ejecuta la lógica de autenticación concreta                  |
| `UserDetailsService`        | Carga los datos del usuario desde una fuente (BD, LDAP, etc) |
| `SecurityContext`           | Almacena la información de autenticación del usuario actual  |
| `GrantedAuthority`          | Representa un permiso o rol otorgado al usuario              |
| `PasswordEncoder`           | Codifica y verifica contraseñas                              |

---

## SecurityFilterChain - El Corazón de Spring Security

La `SecurityFilterChain` reemplaza a la antigua clase `WebSecurityConfigurerAdapter` (eliminada
en Spring Security 6.x). Se define como un **bean** de configuración.

### Configuración Mínima

```java
// SecurityConfig.java
// Configuración básica de Spring Security con SecurityFilterChain

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity // Habilita la configuración web de Spring Security
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        // Configuración de la cadena de filtros de seguridad
        http
            .authorizeHttpRequests(auth -> auth
                // Rutas públicas (no requieren autenticación)
                .requestMatchers("/api/public/**", "/health").permitAll()
                // Rutas de administración requieren rol ADMIN
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                // Cualquier otra petición requiere autenticación
                .anyRequest().authenticated()
            )
            // Habilitar autenticación básica HTTP
            .httpBasic(basic -> {});

        return http.build();
    }
}
```

---

## Orden de los Filtros

Spring Security aplica los filtros en un **orden predefinido**. Los más relevantes:

| Orden | Filtro                            | Función                                    |
|-------|-----------------------------------|--------------------------------------------|
| 1     | `DisableEncodeUrlFilter`          | Previene codificación de URL con session ID |
| 2     | `SecurityContextHolderFilter`     | Establece el SecurityContext                |
| 3     | `CsrfFilter`                     | Protección contra CSRF                     |
| 4     | `LogoutFilter`                    | Maneja peticiones de logout                |
| 5     | `UsernamePasswordAuthFilter`      | Autenticación por formulario               |
| 6     | `BasicAuthenticationFilter`       | Autenticación HTTP Basic                   |
| 7     | `BearerTokenAuthenticationFilter` | Autenticación con token Bearer (JWT)       |
| 8     | `AuthorizationFilter`            | Verifica permisos de acceso                |
| 9     | `ExceptionTranslationFilter`     | Traduce excepciones a respuestas HTTP      |

---

## Flujo de Autenticación

```mermaid
sequenceDiagram
    participant R as Request
    participant FC as FilterChain
    participant AF as AuthFilter
    participant AM as AuthManager
    participant AP as AuthProvider
    participant UDS as UserDetailsService
    participant PE as PasswordEncoder
    participant SC as SecurityContext

    R->>FC: HTTP Request
    FC->>AF: doFilter()
    AF->>AM: authenticate(token)
    AM->>AP: authenticate(token)
    AP->>UDS: loadUserByUsername()
    UDS-->>AP: UserDetails
    AP->>PE: matches(rawPassword, encodedPassword)
    PE-->>AP: true/false
    AP-->>AM: Authentication (authenticated)
    AM-->>AF: Authentication
    AF->>SC: setAuthentication(auth)
    SC-->>FC: continuar cadena
```

---

## SecurityContext y SecurityContextHolder

El `SecurityContextHolder` almacena la información del usuario autenticado.

```java
// Acceder al usuario autenticado desde cualquier parte del código
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.Authentication;

public class SecurityUtils {

    /**
     * Obtiene el nombre del usuario autenticado actualmente.
     * @return nombre de usuario o "anonymous" si no hay sesión
     */
    public static String getCurrentUsername() {
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        if (auth != null && auth.isAuthenticated()) {
            return auth.getName();
        }
        return "anonymous";
    }

    /**
     * Verifica si el usuario actual tiene un rol específico.
     * @param role el rol a verificar (sin prefijo ROLE_)
     * @return true si el usuario tiene el rol
     */
    public static boolean hasRole(String role) {
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        return auth != null && auth.getAuthorities().stream()
                .anyMatch(a -> a.getAuthority().equals("ROLE_" + role));
    }
}
```

---

## Múltiples SecurityFilterChain

Es posible definir **varias cadenas de seguridad** con diferentes reglas, usando `@Order`.

```java
@Configuration
@EnableWebSecurity
public class MultiSecurityConfig {

    // Cadena para la API REST (prioridad alta)
    @Bean
    @Order(1)
    public SecurityFilterChain apiFilterChain(HttpSecurity http) throws Exception {
        http
            // Esta cadena solo aplica a rutas que comienzan con /api/
            .securityMatcher("/api/**")
            .authorizeHttpRequests(auth -> auth
                .anyRequest().authenticated()
            )
            // API usa autenticación stateless con JWT
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            )
            .csrf(csrf -> csrf.disable());

        return http.build();
    }

    // Cadena para la aplicación web (prioridad baja)
    @Bean
    @Order(2)
    public SecurityFilterChain webFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/login", "/css/**", "/js/**").permitAll()
                .anyRequest().authenticated()
            )
            // Web usa formulario de login con sesiones
            .formLogin(form -> form
                .loginPage("/login")
                .defaultSuccessUrl("/dashboard")
            );

        return http.build();
    }
}
```

---

## Spring Boot Auto-Configuración

Al agregar `spring-boot-starter-security`, Spring Boot configura automáticamente:

1. **Todos los endpoints protegidos** (requieren autenticación)
2. **Formulario de login** por defecto en `/login`
3. **Usuario por defecto**: `user` con contraseña generada en consola
4. **CSRF habilitado** para formularios
5. **Cabeceras de seguridad** (X-Frame-Options, X-Content-Type-Options, etc.)

### Personalizar usuario por defecto

```yaml
# application.yml
spring:
  security:
    user:
      name: admin
      password: secreto123
      roles: ADMIN
```

---

## Resumen

| Concepto                   | Descripción                                                  |
|----------------------------|--------------------------------------------------------------|
| `SecurityFilterChain`      | Define las reglas de seguridad como bean (reemplaza adapter)  |
| `SecurityContextHolder`    | Almacena el `Authentication` del usuario autenticado          |
| `@EnableWebSecurity`       | Activa la configuración web de seguridad                      |
| `requestMatchers()`        | Define patrones de URL para aplicar reglas                    |
| `@Order`                   | Controla la prioridad entre múltiples cadenas de seguridad    |
| Filtros                    | Se ejecutan en orden predefinido para cada petición           |

---

> **Siguiente:** [02 - Configuración de HttpSecurity](./02-configuracion.md)
