# 02 - Configuración de HttpSecurity

## Introducción

`HttpSecurity` es el objeto central para configurar la seguridad HTTP en Spring Security 6.x.
Permite definir reglas de autorización, autenticación, manejo de sesiones y protecciones.

---

## Estructura de Configuración

```mermaid
graph LR
    A[HttpSecurity] --> B[authorizeHttpRequests]
    A --> C[csrf]
    A --> D[cors]
    A --> E[sessionManagement]
    A --> F[httpBasic]
    A --> G[formLogin]
    A --> H[oauth2ResourceServer]
    A --> I[exceptionHandling]
    A --> J[logout]

    style A fill:#fff3e0
    style B fill:#e8f5e9
    style H fill:#e1f5fe
```

---

## requestMatchers - Definir Reglas por Ruta

La nueva API `requestMatchers()` reemplaza a `antMatchers()`, `mvcMatchers()` y `regexMatchers()`.

### Sintaxis Básica

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http.authorizeHttpRequests(auth -> auth
        // Rutas públicas: cualquiera puede acceder
        .requestMatchers("/api/public/**").permitAll()

        // Rutas por método HTTP específico
        .requestMatchers(HttpMethod.GET, "/api/productos/**").permitAll()
        .requestMatchers(HttpMethod.POST, "/api/productos/**").hasRole("ADMIN")

        // Rutas que requieren un rol concreto
        .requestMatchers("/api/admin/**").hasRole("ADMIN")

        // Rutas que requieren una autoridad (permiso granular)
        .requestMatchers("/api/reportes/**").hasAuthority("GENERAR_REPORTES")

        // Rutas que requieren cualquiera de varios roles
        .requestMatchers("/api/gestion/**").hasAnyRole("ADMIN", "MANAGER")

        // Rutas que requieren cualquiera de varias autoridades
        .requestMatchers("/api/datos/**").hasAnyAuthority("LEER_DATOS", "ADMIN_TOTAL")

        // Todas las demás requieren autenticación
        .anyRequest().authenticated()
    );
    return http.build();
}
```

### Tabla de Métodos de Autorización

| Método                      | Descripción                                           |
|-----------------------------|-------------------------------------------------------|
| `permitAll()`               | Acceso sin autenticación                              |
| `denyAll()`                 | Deniega todo acceso                                   |
| `authenticated()`           | Requiere usuario autenticado                          |
| `hasRole("X")`              | Requiere `ROLE_X` en authorities                      |
| `hasAnyRole("X","Y")`       | Requiere `ROLE_X` o `ROLE_Y`                          |
| `hasAuthority("X")`         | Requiere la authority exacta `X`                      |
| `hasAnyAuthority("X","Y")`  | Requiere `X` o `Y`                                    |
| `access(AuthorizationManager)` | Lógica de autorización personalizada              |

---

## Configuración Completa para API REST

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
public class ApiSecurityConfig {

    @Bean
    public SecurityFilterChain apiSecurityFilterChain(HttpSecurity http) throws Exception {
        http
            // 1. Deshabilitar CSRF (no necesario en API stateless)
            .csrf(csrf -> csrf.disable())

            // 2. Configurar política de sesiones como stateless
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            )

            // 3. Definir reglas de autorización
            .authorizeHttpRequests(auth -> auth
                // Endpoints de autenticación son públicos
                .requestMatchers("/api/auth/**").permitAll()
                // Swagger / OpenAPI es público
                .requestMatchers("/swagger-ui/**", "/v3/api-docs/**").permitAll()
                // Actuator health es público
                .requestMatchers("/actuator/health").permitAll()
                // Endpoints de solo lectura: usuarios autenticados
                .requestMatchers(HttpMethod.GET, "/api/**").authenticated()
                // Endpoints de escritura: solo administradores
                .requestMatchers(HttpMethod.POST, "/api/**").hasRole("ADMIN")
                .requestMatchers(HttpMethod.PUT, "/api/**").hasRole("ADMIN")
                .requestMatchers(HttpMethod.DELETE, "/api/**").hasRole("ADMIN")
                // Todo lo demás: denegado
                .anyRequest().denyAll()
            )

            // 4. Manejo de excepciones personalizado
            .exceptionHandling(ex -> ex
                // Cuando no está autenticado (401)
                .authenticationEntryPoint((request, response, authException) -> {
                    response.setStatus(401);
                    response.setContentType("application/json");
                    response.getWriter().write("""
                        {"error": "No autenticado", "status": 401}
                        """);
                })
                // Cuando no tiene permisos (403)
                .accessDeniedHandler((request, response, accessDeniedException) -> {
                    response.setStatus(403);
                    response.setContentType("application/json");
                    response.getWriter().write("""
                        {"error": "Acceso denegado", "status": 403}
                        """);
                })
            );

        return http.build();
    }
}
```

---

## Configuración para Aplicación Web (con Formulario)

```java
@Configuration
@EnableWebSecurity
public class WebSecurityConfig {

    @Bean
    public SecurityFilterChain webSecurityFilterChain(HttpSecurity http) throws Exception {
        http
            // Reglas de autorización
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/login", "/registro").permitAll()
                .requestMatchers("/css/**", "/js/**", "/images/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )

            // Configurar formulario de login personalizado
            .formLogin(form -> form
                .loginPage("/login")                       // Página de login propia
                .loginProcessingUrl("/realizar-login")     // URL que procesa el POST
                .defaultSuccessUrl("/dashboard", true)     // Redirigir tras login exitoso
                .failureUrl("/login?error=true")           // Redirigir tras fallo
                .usernameParameter("correo")               // Nombre del campo username
                .passwordParameter("clave")                // Nombre del campo password
            )

            // Configurar logout
            .logout(logout -> logout
                .logoutUrl("/cerrar-sesion")                // URL para cerrar sesión
                .logoutSuccessUrl("/login?logout=true")    // Redirigir tras logout
                .invalidateHttpSession(true)               // Invalidar la sesión
                .deleteCookies("JSESSIONID")               // Eliminar cookies
            )

            // Recordar usuario (Remember Me)
            .rememberMe(remember -> remember
                .key("clave-secreta-remember-me")          // Clave para el token
                .tokenValiditySeconds(604800)              // 7 días de validez
                .rememberMeParameter("recuerdame")         // Nombre del checkbox
            );

        return http.build();
    }
}
```

---

## Configuración de Sesiones

```java
// Políticas de creación de sesión disponibles
http.sessionManagement(session -> session
    // ALWAYS:    Siempre crea sesión
    // IF_REQUIRED: Crea sesión solo si es necesaria (por defecto)
    // NEVER:     No crea sesión, pero usa una existente
    // STATELESS: Nunca crea ni usa sesión (ideal para API REST)
    .sessionCreationPolicy(SessionCreationPolicy.STATELESS)

    // Limitar sesiones concurrentes por usuario
    .maximumSessions(1)
    // Si se excede el máximo, impedir nuevo login (en vez de cerrar el anterior)
    .maxSessionsPreventsLogin(true)
);
```

| Política         | Crea Sesión | Usa Sesión Existente | Caso de Uso       |
|------------------|-------------|----------------------|-------------------|
| `ALWAYS`         | Siempre     | Sí                   | Web tradicional   |
| `IF_REQUIRED`    | Si necesita | Sí                   | Por defecto       |
| `NEVER`          | No          | Sí                   | Delegada a otro   |
| `STATELESS`      | No          | No                   | API REST con JWT  |

---

## RequestMatcher Personalizado

```java
// Crear un matcher personalizado basado en cabeceras u otra lógica
import org.springframework.security.web.util.matcher.RequestMatcher;

public class ApiKeyRequestMatcher implements RequestMatcher {

    private final String headerName;

    public ApiKeyRequestMatcher(String headerName) {
        this.headerName = headerName;
    }

    @Override
    public boolean matches(HttpServletRequest request) {
        // Solo aplica si la petición trae la cabecera de API Key
        return request.getHeader(headerName) != null;
    }
}

// Uso en la configuración
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .securityMatcher(new ApiKeyRequestMatcher("X-API-KEY"))
        .authorizeHttpRequests(auth -> auth
            .anyRequest().authenticated()
        );
    return http.build();
}
```

---

## Configuración con Expresiones SpEL (access)

```java
// Usar AuthorizationManager personalizado para lógica compleja
http.authorizeHttpRequests(auth -> auth
    .requestMatchers("/api/usuarios/{id}")
        .access((authentication, context) -> {
            // Obtener el ID de la URL
            String userId = context.getVariables().get("id");
            // Obtener el usuario autenticado
            String currentUser = authentication.get().getName();
            // Solo permitir si es el mismo usuario o es ADMIN
            boolean esPropio = currentUser.equals(userId);
            boolean esAdmin = authentication.get().getAuthorities().stream()
                .anyMatch(a -> a.getAuthority().equals("ROLE_ADMIN"));
            return new AuthorizationDecision(esPropio || esAdmin);
        })
);
```

---

## Cabeceras de Seguridad HTTP

```java
// Configurar cabeceras de seguridad HTTP
http.headers(headers -> headers
    // X-Frame-Options: DENY (previene clickjacking)
    .frameOptions(frame -> frame.deny())
    // Content-Security-Policy
    .contentSecurityPolicy(csp -> csp
        .policyDirectives("default-src 'self'; script-src 'self'")
    )
    // HTTP Strict Transport Security (HSTS)
    .httpStrictTransportSecurity(hsts -> hsts
        .includeSubDomains(true)
        .maxAgeInSeconds(31536000) // 1 año
    )
);
```

---

## Resumen de Configuración

```mermaid
graph TD
    A[HttpSecurity] --> B{¿Tipo de App?}
    B -->|API REST| C[STATELESS + JWT]
    B -->|Web| D[Formulario + Sesiones]

    C --> C1[csrf.disable]
    C --> C2[sessionManagement STATELESS]
    C --> C3[exceptionHandling JSON]

    D --> D1[formLogin]
    D --> D2[logout]
    D --> D3[rememberMe]

    style A fill:#fff3e0
    style C fill:#e1f5fe
    style D fill:#e8f5e9
```

---

> **Siguiente:** [03 - JWT](./03-jwt.md)
