# 07 - CSRF y CORS

## CSRF - Cross-Site Request Forgery

### ¿Qué es CSRF?

**CSRF** (Cross-Site Request Forgery) es un ataque donde un sitio malicioso hace que el navegador del usuario envíe una petición no deseada a un sitio en el que ya está autenticado.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant B as Banco (banco.com)
    participant M as Sitio Malicioso

    U->>B: 1. Login en banco.com (cookie de sesión)
    U->>M: 2. Visita sitio malicioso
    M->>B: 3. POST /transferir?destino=hacker&monto=10000
    Note over M,B: El navegador envía automáticamente<br/>la cookie de sesión del banco
    B-->>M: 4. Transferencia exitosa (el banco piensa que es el usuario)
```

### CSRF Token en Spring Security

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            // Para APIs REST stateless con JWT: DESHABILITAR CSRF
            // No hay sesiones/cookies que proteger
            .csrf(csrf -> csrf.disable())

            .sessionManagement(session ->
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS));

        return http.build();
    }
}

// Para aplicaciones web con sesiones: CSRF habilitado (por defecto)
@Configuration
@EnableWebSecurity
public class WebSecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            // CSRF habilitado por defecto para apps con sesiones
            .csrf(csrf -> csrf
                // Ignorar CSRF para endpoints de API (si conviven web + API)
                .ignoringRequestMatchers("/api/**")
                // Cookie CSRF para SPAs
                .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
                .csrfTokenRequestHandler(new CsrfTokenRequestAttributeHandler())
            );

        return http.build();
    }
}
```

### ¿Cuándo Habilitar/Deshabilitar CSRF?

| Escenario | CSRF | Razón |
|-----------|------|-------|
| API REST + JWT (stateless) | **Deshabilitado** | No hay cookies de sesión que atacar |
| App web con sesiones | **Habilitado** | Las cookies de sesión son vulnerables |
| API + Cookie httpOnly para JWT | **Habilitado** | Las cookies se envían automáticamente |
| API interna (sin navegador) | **Deshabilitado** | No hay navegador que pueda ser engañado |

---

## CORS - Cross-Origin Resource Sharing

### ¿Qué es CORS?

**CORS** (Cross-Origin Resource Sharing) es un mecanismo de seguridad del navegador que bloquea peticiones HTTP a un dominio diferente al que sirvió la página web.

```mermaid
sequenceDiagram
    participant B as Navegador (localhost:3000)
    participant A as API (localhost:8080)

    Note over B,A: Petición Simple (GET)
    B->>A: GET /api/productos<br/>Origin: http://localhost:3000
    A-->>B: 200 OK<br/>Access-Control-Allow-Origin: http://localhost:3000

    Note over B,A: Petición con Preflight (POST con JSON)
    B->>A: OPTIONS /api/productos<br/>Origin: http://localhost:3000<br/>Access-Control-Request-Method: POST<br/>Access-Control-Request-Headers: Content-Type
    A-->>B: 204 No Content<br/>Access-Control-Allow-Origin: http://localhost:3000<br/>Access-Control-Allow-Methods: POST<br/>Access-Control-Allow-Headers: Content-Type
    B->>A: POST /api/productos<br/>Origin: http://localhost:3000<br/>Content-Type: application/json
    A-->>B: 201 Created
```

### ¿Qué es un "Origin"?

Un origin es la combinación de **protocolo + dominio + puerto**:

| URL | Origin |
|-----|--------|
| `http://localhost:3000/app` | `http://localhost:3000` |
| `https://mitienda.com/api` | `https://mitienda.com` |
| `http://localhost:8080/api` | `http://localhost:8080` |

> `http://localhost:3000` y `http://localhost:8080` son **orígenes diferentes** (puerto distinto).

### Peticiones Simples vs Preflight

| Tipo | Condiciones | Preflight |
|------|-----------|-----------|
| Simple | GET, HEAD, POST + Content-Type simple | No |
| Preflight | PUT, PATCH, DELETE, headers custom, JSON | Sí (OPTIONS) |

### Headers CORS

| Header | Descripción | Ejemplo |
|--------|-------------|---------|
| `Access-Control-Allow-Origin` | Orígenes permitidos | `http://localhost:3000` o `*` |
| `Access-Control-Allow-Methods` | Métodos HTTP permitidos | `GET, POST, PUT, DELETE` |
| `Access-Control-Allow-Headers` | Headers permitidos en la petición | `Authorization, Content-Type` |
| `Access-Control-Expose-Headers` | Headers visibles para el cliente | `X-Total-Count` |
| `Access-Control-Allow-Credentials` | Permitir cookies/credenciales | `true` |
| `Access-Control-Max-Age` | Cache del preflight (segundos) | `3600` |

---

## Configuración CORS en Spring Boot

### Opción 1: Configuración Global (WebMvcConfigurer)

```java
@Configuration
public class CorsConfig implements WebMvcConfigurer {

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
            .allowedOrigins(
                "http://localhost:3000",     // React dev
                "http://localhost:5173",     // Vite dev
                "https://mitienda.com"       // Producción
            )
            .allowedMethods("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS")
            .allowedHeaders(
                "Authorization", "Content-Type", "Accept",
                "X-Requested-With", "X-API-Version"
            )
            .exposedHeaders("Authorization", "X-Total-Count")
            .allowCredentials(true)
            .maxAge(3600);
    }
}
```

### Opción 2: Con Spring Security (CorsConfigurationSource)

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            // Habilitar CORS con la configuración del bean
            .cors(cors -> cors.configurationSource(corsConfigurationSource()))
            .csrf(csrf -> csrf.disable())
            .authorizeHttpRequests(auth -> auth
                .requestMatchers(HttpMethod.OPTIONS, "/**").permitAll()
                .anyRequest().authenticated()
            );
        return http.build();
    }

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration config = new CorsConfiguration();

        // Orígenes permitidos (NUNCA usar "*" con credentials=true)
        config.setAllowedOrigins(List.of(
            "http://localhost:3000",
            "http://localhost:5173",
            "https://mitienda.com"
        ));

        config.setAllowedMethods(List.of(
            "GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"
        ));

        config.setAllowedHeaders(List.of("*"));
        config.setExposedHeaders(List.of("Authorization", "X-Total-Count"));
        config.setAllowCredentials(true);
        config.setMaxAge(3600L);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/api/**", config);
        return source;
    }
}
```

### Opción 3: Por Controller (@CrossOrigin)

```java
@RestController
@RequestMapping("/api/v1/publico")
@CrossOrigin(
    origins = "*",
    methods = {RequestMethod.GET},
    maxAge = 3600
)
public class PublicoController {

    @GetMapping("/catalogo")
    public ResponseEntity<List<ProductoDTO>> catalogo() {
        return ResponseEntity.ok(productoService.listarPublicos());
    }

    // CrossOrigin por método
    @CrossOrigin(origins = "http://localhost:3000")
    @GetMapping("/ofertas")
    public ResponseEntity<List<ProductoDTO>> ofertas() {
        return ResponseEntity.ok(productoService.listarOfertas());
    }
}
```

### CORS con Perfiles (Dev vs Prod)

```java
@Configuration
public class CorsConfig {

    @Bean
    @Profile("dev")
    public CorsConfigurationSource corsDevConfig() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of("http://localhost:3000", "http://localhost:5173"));
        config.setAllowedMethods(List.of("*"));
        config.setAllowedHeaders(List.of("*"));
        config.setAllowCredentials(true);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", config);
        return source;
    }

    @Bean
    @Profile("prod")
    public CorsConfigurationSource corsProdConfig() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of("https://mitienda.com"));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE"));
        config.setAllowedHeaders(List.of("Authorization", "Content-Type"));
        config.setAllowCredentials(true);
        config.setMaxAge(86400L); // 24 horas

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/api/**", config);
        return source;
    }
}
```

---

## Errores Comunes de CORS

### Error Típico en el Navegador

```
Access to XMLHttpRequest at 'http://localhost:8080/api/productos'
from origin 'http://localhost:3000' has been blocked by CORS policy:
No 'Access-Control-Allow-Origin' header is present on the requested resource.
```

### Tabla de Diagnóstico

| Síntoma | Causa | Solución |
|---------|-------|---------|
| `No 'Access-Control-Allow-Origin'` | CORS no configurado | Agregar configuración CORS |
| `not included in Allow-Origin list` | Origen no en la lista | Agregar el origen a allowedOrigins |
| `The value of 'credentials' flag is true` | `*` con credentials | Usar orígenes específicos |
| Error en PUT/DELETE pero no en GET | Preflight falla | Configurar allowedMethods |
| Error con header custom | Header no permitido | Agregar a allowedHeaders |
| Error 403 en OPTIONS | Security bloquea preflight | Permitir OPTIONS: `.requestMatchers(HttpMethod.OPTIONS).permitAll()` |

---

## CSRF vs CORS

| Aspecto | CSRF | CORS |
|---------|------|------|
| **Qué protege** | Contra peticiones forjadas | Controla acceso cross-origin |
| **Quién lo implementa** | Servidor (token) | Servidor (headers) + Navegador |
| **Tipo de ataque** | Sitio malicioso usa tu sesión | Sitio no autorizado accede a tu API |
| **Solución** | Token CSRF sincronizado | Headers Access-Control-* |
| **APIs stateless** | No necesario | Necesario si hay frontend SPA |

---

## FAQ - Preguntas Frecuentes

**¿Debo deshabilitar CSRF para mi API REST?**
Si tu API es **stateless** (usa JWT en header Authorization, no cookies de sesión), **sí, deshabílitalo**. CSRF protege contra ataques que explotan cookies enviadas automáticamente por el navegador.

**¿`allowedOrigins("*")` es seguro?**
Para endpoints públicos sin autenticación, es aceptable. **Nunca** usar `*` con `allowCredentials(true)` (el navegador lo rechaza).

**¿CORS se aplica fuera del navegador?**
**No.** CORS es una política del navegador. Herramientas como cURL, Postman o llamadas servidor-servidor no aplican CORS.

---

## Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| "CORS es un problema del backend" | CORS es una política del navegador; el backend solo configura los headers |
| Deshabilitar CSRF en app con sesiones | CSRF debe estar habilitado cuando se usan cookies de sesión |
| Usar `*` con credentials=true | El navegador lo rechaza; usar orígenes específicos |
| No permitir OPTIONS en Security | El preflight OPTIONS debe estar permitido sin autenticación |
| Configurar CORS solo en WebMvcConfigurer | Con Spring Security, necesitas CorsConfigurationSource |

---

## Ejercicios Prácticos

### Ejercicio 1
Configura CORS para permitir acceso desde `http://localhost:3000` a tu API REST. Prueba con un frontend React real.

### Ejercicio 2
Configura CSRF con cookie para una aplicación que tiene tanto páginas web (con sesión) como API REST (con JWT).

### Ejercicio 3
Configura CORS diferente para desarrollo (permisivo) y producción (restrictivo) usando perfiles de Spring.

---

## Enlaces y Referencias

- [MDN - CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
- [OWASP - CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [Spring Security - CORS](https://docs.spring.io/spring-security/reference/servlet/integrations/cors.html)
- [Spring Security - CSRF](https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html)
