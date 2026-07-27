# 03 - Autenticación con JWT

## ¿Qué es JWT?

**JWT** (JSON Web Token) es un estándar abierto (RFC 7519) para transmitir información de forma segura entre partes como un objeto JSON firmado digitalmente. Es el mecanismo de autenticación más utilizado en APIs REST stateless.

---

## Estructura de un JWT

Un JWT consta de tres partes separadas por puntos (`.`):

```
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJqdWFuQG1haWwuY29tIiwicm9sZXMiOlsiUk9MRV9VU0VSIl0sImlhdCI6MTcxNjQ5NTYwMCwiZXhwIjoxNzE2NDk5MjAwfQ.abc123signature
│         HEADER        │                              PAYLOAD                                           │    SIGNATURE    │
```

```mermaid
graph LR
    A["Header<br/>(Algoritmo + Tipo)"] --> D[JWT Token]
    B["Payload<br/>(Claims / Datos)"] --> D
    C["Signature<br/>(Firma digital)"] --> D

    style A fill:#e3f2fd
    style B fill:#e8f5e9
    style C fill:#fce4ec
```

### Header

```json
{
    "alg": "HS256",   // Algoritmo de firma (HMAC SHA-256)
    "typ": "JWT"      // Tipo de token
}
```

### Payload (Claims)

```json
{
    "sub": "juan@mail.com",           // Subject - identificador del usuario
    "roles": ["ROLE_USER", "ROLE_ADMIN"], // Claims personalizados
    "nombre": "Juan García",          // Claims personalizados
    "iat": 1716495600,                // Issued At - momento de emisión
    "exp": 1716499200                 // Expiration - momento de expiración
}
```

### Claims Estándar (Registered Claims)

| Claim | Nombre Completo | Descripción |
|-------|----------------|-------------|
| `sub` | Subject | Identificador del sujeto (usuario) |
| `iss` | Issuer | Emisor del token |
| `aud` | Audience | Audiencia destinataria |
| `exp` | Expiration Time | Tiempo de expiración (Unix timestamp) |
| `iat` | Issued At | Momento de emisión |
| `nbf` | Not Before | No válido antes de esta fecha |
| `jti` | JWT ID | Identificador único del token |

### Signature

```
HMACSHA256(
    base64UrlEncode(header) + "." + base64UrlEncode(payload),
    secretKey
)
```

---

## Flujo de Autenticación JWT

```mermaid
sequenceDiagram
    participant C as Cliente
    participant A as Auth Controller
    participant S as Security Filter
    participant API as API Protegida

    Note over C,API: 1. Login - Obtener tokens
    C->>A: POST /api/v1/auth/login {email, password}
    A-->>C: 200 OK {accessToken, refreshToken}

    Note over C,API: 2. Peticiones autenticadas
    C->>S: GET /api/v1/productos (Authorization: Bearer accessToken)
    S->>S: Validar token (firma, expiración)
    S->>API: Petición autenticada
    API-->>C: 200 OK {datos}

    Note over C,API: 3. Token expirado - Refresh
    C->>A: POST /api/v1/auth/refresh {refreshToken}
    A-->>C: 200 OK {nuevo accessToken, nuevo refreshToken}
```

---

## Dependencias

```xml
<!-- JJWT - Librería para crear y validar JWT -->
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
```

---

## Implementación Completa

### 1. Configuración (application.yml)

```yaml
jwt:
  secret: "clave-secreta-muy-larga-de-al-menos-256-bits-para-HS256-en-produccion-usar-variable-de-entorno"
  access-token:
    expiration: 900000      # 15 minutos en milisegundos
  refresh-token:
    expiration: 604800000   # 7 días en milisegundos
```

### 2. JwtService - Crear y Validar Tokens

```java
/**
 * Servicio para generar, validar y extraer información de tokens JWT.
 * Usa JJWT (io.jsonwebtoken) como implementación.
 */
@Service
public class JwtService {

    @Value("${jwt.secret}")
    private String secretKey;

    @Value("${jwt.access-token.expiration}")
    private long accessTokenExpiration;

    @Value("${jwt.refresh-token.expiration}")
    private long refreshTokenExpiration;

    /**
     * Genera un access token con los datos del usuario.
     * Incluye roles como claims personalizados.
     */
    public String generarAccessToken(UserDetails userDetails) {
        Map<String, Object> extraClaims = new HashMap<>();

        // Agregar roles como claim personalizado
        List<String> roles = userDetails.getAuthorities().stream()
            .map(GrantedAuthority::getAuthority)
            .toList();
        extraClaims.put("roles", roles);

        return generarToken(extraClaims, userDetails.getUsername(), accessTokenExpiration);
    }

    /**
     * Genera un refresh token (sin claims adicionales, solo el subject).
     */
    public String generarRefreshToken(UserDetails userDetails) {
        return generarToken(Map.of(), userDetails.getUsername(), refreshTokenExpiration);
    }

    /**
     * Genera un token JWT con los claims dados.
     */
    private String generarToken(Map<String, Object> extraClaims,
                                 String subject,
                                 long expiration) {
        return Jwts.builder()
            .claims(extraClaims)                    // Claims personalizados
            .subject(subject)                        // Identificador del usuario
            .issuedAt(new Date())                   // Momento de emisión
            .expiration(new Date(System.currentTimeMillis() + expiration)) // Expiración
            .signWith(getSigningKey(), Jwts.SIG.HS256)  // Firmar con clave secreta
            .compact();                              // Construir el string JWT
    }

    /**
     * Valida que el token sea válido para el usuario dado.
     * Verifica: firma, expiración y que el subject coincida.
     */
    public boolean esTokenValido(String token, UserDetails userDetails) {
        try {
            final String username = extraerUsername(token);
            return username.equals(userDetails.getUsername()) && !estaExpirado(token);
        } catch (JwtException | IllegalArgumentException e) {
            return false;
        }
    }

    /**
     * Extrae el username (subject) del token.
     */
    public String extraerUsername(String token) {
        return extraerClaim(token, Claims::getSubject);
    }

    /**
     * Extrae la fecha de expiración del token.
     */
    public Date extraerExpiracion(String token) {
        return extraerClaim(token, Claims::getExpiration);
    }

    /**
     * Extrae los roles del token.
     */
    @SuppressWarnings("unchecked")
    public List<String> extraerRoles(String token) {
        Claims claims = extraerTodosLosClaims(token);
        return claims.get("roles", List.class);
    }

    /**
     * Extrae un claim específico usando un resolver function.
     */
    public <T> T extraerClaim(String token, Function<Claims, T> claimsResolver) {
        final Claims claims = extraerTodosLosClaims(token);
        return claimsResolver.apply(claims);
    }

    /**
     * Parsea y valida el token, retornando todos los claims.
     * Lanza JwtException si el token es inválido.
     */
    private Claims extraerTodosLosClaims(String token) {
        return Jwts.parser()
            .verifyWith(getSigningKey())    // Verificar firma
            .build()
            .parseSignedClaims(token)      // Parsear y validar
            .getPayload();                  // Obtener payload
    }

    private boolean estaExpirado(String token) {
        return extraerExpiracion(token).before(new Date());
    }

    /**
     * Convierte la clave secreta de String a SecretKey.
     * Para HS256 se necesitan al menos 256 bits (32 bytes).
     */
    private SecretKey getSigningKey() {
        byte[] keyBytes = Decoders.BASE64.decode(secretKey);
        return Keys.hmacShaKeyFor(keyBytes);
    }
}
```

### 3. JwtAuthenticationFilter

```java
/**
 * Filtro que intercepta cada petición HTTP para verificar el token JWT.
 * Se ejecuta antes de los filtros de autorización de Spring Security.
 *
 * Flujo:
 * 1. Extraer el token del header Authorization
 * 2. Validar el token
 * 3. Cargar el usuario y establecer la autenticación en el SecurityContext
 */
@Component
@Slf4j
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtService jwtService;
    private final UserDetailsService userDetailsService;

    public JwtAuthenticationFilter(JwtService jwtService,
                                    UserDetailsService userDetailsService) {
        this.jwtService = jwtService;
        this.userDetailsService = userDetailsService;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                     HttpServletResponse response,
                                     FilterChain filterChain)
            throws ServletException, IOException {

        // 1. Extraer el header Authorization
        final String authHeader = request.getHeader("Authorization");

        // Si no hay header o no empieza con "Bearer ", pasar al siguiente filtro
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }

        // 2. Extraer el token (remover "Bearer ")
        final String jwt = authHeader.substring(7);

        try {
            // 3. Extraer el username del token
            final String username = jwtService.extraerUsername(jwt);

            // 4. Si hay username y no hay autenticación previa en el contexto
            if (username != null &&
                SecurityContextHolder.getContext().getAuthentication() == null) {

                // 5. Cargar los detalles del usuario desde la BD
                UserDetails userDetails = userDetailsService.loadUserByUsername(username);

                // 6. Validar el token contra los datos del usuario
                if (jwtService.esTokenValido(jwt, userDetails)) {

                    // 7. Crear el objeto de autenticación
                    UsernamePasswordAuthenticationToken authToken =
                        new UsernamePasswordAuthenticationToken(
                            userDetails,
                            null,  // No necesitamos credentials después de autenticar
                            userDetails.getAuthorities()
                        );

                    // 8. Agregar detalles de la request
                    authToken.setDetails(
                        new WebAuthenticationDetailsSource().buildDetails(request)
                    );

                    // 9. Establecer la autenticación en el SecurityContext
                    SecurityContextHolder.getContext().setAuthentication(authToken);

                    log.debug("Usuario autenticado por JWT: {}", username);
                }
            }
        } catch (ExpiredJwtException e) {
            log.warn("Token JWT expirado: {}", e.getMessage());
        } catch (JwtException e) {
            log.warn("Token JWT inválido: {}", e.getMessage());
        }

        // 10. Continuar con la cadena de filtros
        filterChain.doFilter(request, response);
    }

    /**
     * No aplicar este filtro a las rutas de autenticación.
     */
    @Override
    protected boolean shouldNotFilter(HttpServletRequest request) {
        String path = request.getServletPath();
        return path.startsWith("/api/v1/auth/");
    }
}
```

### 4. AuthController

```java
/**
 * Controller de autenticación.
 * Endpoints públicos para login, registro y refresh de tokens.
 */
@RestController
@RequestMapping("/api/v1/auth")
@Tag(name = "Autenticación", description = "Login, registro y gestión de tokens")
public class AuthController {

    private final AuthService authService;

    public AuthController(AuthService authService) {
        this.authService = authService;
    }

    @PostMapping("/login")
    public ResponseEntity<AuthResponse> login(
            @Valid @RequestBody LoginRequest request) {
        AuthResponse response = authService.login(request);
        return ResponseEntity.ok(response);
    }

    @PostMapping("/registro")
    public ResponseEntity<AuthResponse> registro(
            @Valid @RequestBody RegistroRequest request) {
        AuthResponse response = authService.registro(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(response);
    }

    @PostMapping("/refresh")
    public ResponseEntity<AuthResponse> refresh(
            @Valid @RequestBody RefreshTokenRequest request) {
        AuthResponse response = authService.refreshToken(request);
        return ResponseEntity.ok(response);
    }

    // DTOs como records de Java 21
    public record LoginRequest(
        @NotBlank(message = "El email es obligatorio") @Email String email,
        @NotBlank(message = "La contraseña es obligatoria") String password
    ) {}

    public record RegistroRequest(
        @NotBlank String nombre,
        @NotBlank @Email String email,
        @NotBlank @Size(min = 8) String password
    ) {}

    public record RefreshTokenRequest(
        @NotBlank(message = "El refresh token es obligatorio") String refreshToken
    ) {}

    public record AuthResponse(
        String accessToken,
        String refreshToken,
        String tipo,         // "Bearer"
        long expiresIn,      // Segundos hasta la expiración
        String email,
        List<String> roles
    ) {}
}
```

### 5. AuthService

```java
@Service
@Slf4j
public class AuthService {

    private final AuthenticationManager authenticationManager;
    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;
    private final JwtService jwtService;

    public AuthService(AuthenticationManager authenticationManager,
                       UserRepository userRepository,
                       PasswordEncoder passwordEncoder,
                       JwtService jwtService) {
        this.authenticationManager = authenticationManager;
        this.userRepository = userRepository;
        this.passwordEncoder = passwordEncoder;
        this.jwtService = jwtService;
    }

    /**
     * Autentica al usuario y genera tokens.
     */
    public AuthResponse login(LoginRequest request) {
        // Autenticar con Spring Security
        Authentication authentication = authenticationManager.authenticate(
            new UsernamePasswordAuthenticationToken(
                request.email(), request.password()
            )
        );

        UserDetails userDetails = (UserDetails) authentication.getPrincipal();
        return generarAuthResponse(userDetails);
    }

    /**
     * Registra un nuevo usuario.
     */
    @Transactional
    public AuthResponse registro(RegistroRequest request) {
        if (userRepository.existsByEmail(request.email())) {
            throw new RecursoDuplicadoException(
                "Ya existe un usuario con el email: " + request.email());
        }

        Usuario usuario = new Usuario();
        usuario.setNombre(request.nombre());
        usuario.setEmail(request.email());
        usuario.setPassword(passwordEncoder.encode(request.password()));
        usuario.setRoles(Set.of(Rol.ROLE_USER));
        usuario.setActivo(true);

        userRepository.save(usuario);
        log.info("Usuario registrado: {}", request.email());

        return generarAuthResponse(usuario);
    }

    /**
     * Genera nuevos tokens usando un refresh token válido.
     */
    @Transactional
    public AuthResponse refreshToken(RefreshTokenRequest request) {
        String refreshToken = request.refreshToken();
        String username = jwtService.extraerUsername(refreshToken);

        UserDetails userDetails = userRepository.findByEmail(username)
            .orElseThrow(() -> new RecursoNoEncontradoException("Usuario no encontrado"));

        if (!jwtService.esTokenValido(refreshToken, userDetails)) {
            throw new TokenInvalidoException("Refresh token inválido o expirado");
        }

        return generarAuthResponse(userDetails);
    }

    private AuthResponse generarAuthResponse(UserDetails userDetails) {
        String accessToken = jwtService.generarAccessToken(userDetails);
        String refreshToken = jwtService.generarRefreshToken(userDetails);

        List<String> roles = userDetails.getAuthorities().stream()
            .map(GrantedAuthority::getAuthority)
            .toList();

        return new AuthResponse(
            accessToken, refreshToken, "Bearer", 900,
            userDetails.getUsername(), roles
        );
    }
}
```

### 6. SecurityConfig con JWT

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {

    private final JwtAuthenticationFilter jwtAuthFilter;
    private final UserDetailsService userDetailsService;

    public SecurityConfig(JwtAuthenticationFilter jwtAuthFilter,
                          UserDetailsService userDetailsService) {
        this.jwtAuthFilter = jwtAuthFilter;
        this.userDetailsService = userDetailsService;
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .cors(cors -> cors.configurationSource(corsConfigurationSource()))
            .sessionManagement(session ->
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/v1/auth/**").permitAll()
                .requestMatchers("/swagger-ui/**", "/v3/api-docs/**").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/v1/productos/**").permitAll()
                .requestMatchers("/api/v1/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .exceptionHandling(ex -> ex
                .authenticationEntryPoint(jwtAuthenticationEntryPoint())
                .accessDeniedHandler(jwtAccessDeniedHandler())
            )
            .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }

    @Bean
    public AuthenticationManager authenticationManager(
            AuthenticationConfiguration config) throws Exception {
        return config.getAuthenticationManager();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public AuthenticationEntryPoint jwtAuthenticationEntryPoint() {
        return (request, response, authException) -> {
            response.setContentType(MediaType.APPLICATION_JSON_VALUE);
            response.setStatus(HttpStatus.UNAUTHORIZED.value());
            response.getWriter().write("""
                {
                    "status": 401,
                    "error": "Unauthorized",
                    "mensaje": "Autenticación requerida. Proporcione un token JWT válido.",
                    "path": "%s"
                }
                """.formatted(request.getRequestURI()));
        };
    }

    @Bean
    public AccessDeniedHandler jwtAccessDeniedHandler() {
        return (request, response, accessDeniedException) -> {
            response.setContentType(MediaType.APPLICATION_JSON_VALUE);
            response.setStatus(HttpStatus.FORBIDDEN.value());
            response.getWriter().write("""
                {
                    "status": 403,
                    "error": "Forbidden",
                    "mensaje": "No tiene permisos para acceder a este recurso.",
                    "path": "%s"
                }
                """.formatted(request.getRequestURI()));
        };
    }

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of("http://localhost:3000", "http://localhost:5173"));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE"));
        config.setAllowedHeaders(List.of("*"));
        config.setExposedHeaders(List.of("Authorization"));
        config.setAllowCredentials(true);
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/api/**", config);
        return source;
    }
}
```

---

## Refresh Token: ¿Por Qué y Cómo?

```mermaid
graph TD
    A["Access Token<br/>Corta vida: 15 min"] --> B["Se envía en cada petición<br/>Header Authorization"]
    C["Refresh Token<br/>Larga vida: 7 días"] --> D["Solo para obtener<br/>nuevos access tokens"]

    B --> E{¿Expirado?}
    E -->|No| F[Petición exitosa]
    E -->|Sí| G["Usar refresh token<br/>POST /auth/refresh"]
    G --> H["Nuevo access token<br/>Nuevo refresh token"]
```

| Aspecto | Access Token | Refresh Token |
|---------|-------------|---------------|
| Duración | Corta (15 min - 1 hora) | Larga (7 - 30 días) |
| Uso | Cada petición a la API | Solo para renovar access token |
| Almacenamiento | Memoria o sessionStorage | httpOnly cookie o BD |
| Claims | Subject, roles, permisos | Solo subject |
| Revocación | Difícil (esperar expiración) | Fácil (eliminar de BD) |

---

## Blacklist de Tokens (Revocación)

```java
/**
 * Servicio para mantener una blacklist de tokens revocados.
 * En producción, usar Redis para almacenamiento distribuido.
 */
@Service
public class TokenBlacklistService {

    // En producción, reemplazar con Redis
    private final Set<String> blacklistedTokens = ConcurrentHashMap.newKeySet();

    /**
     * Agrega un token a la blacklist (al hacer logout).
     */
    public void revocar(String token) {
        blacklistedTokens.add(token);
    }

    /**
     * Verifica si un token está revocado.
     */
    public boolean estaRevocado(String token) {
        return blacklistedTokens.contains(token);
    }
}

// Modificar el JwtAuthenticationFilter para verificar blacklist
// En el método doFilterInternal, antes de autenticar:
if (tokenBlacklistService.estaRevocado(jwt)) {
    log.warn("Token revocado intentó acceder");
    filterChain.doFilter(request, response);
    return;
}
```

---

## Almacenamiento Seguro de Tokens en el Cliente

| Almacenamiento | Seguridad | XSS | CSRF | Recomendación |
|---------------|-----------|-----|------|---------------|
| `localStorage` | Baja | Vulnerable | No aplica | No recomendado |
| `sessionStorage` | Media | Vulnerable | No aplica | Aceptable para access token |
| Cookie `httpOnly` | Alta | Protegido | Vulnerable | Recomendado con CSRF token |
| Memoria (variable JS) | Alta | Protegido | No aplica | Ideal pero se pierde al refrescar |

---

## HS256 vs RS256

| Aspecto | HS256 (HMAC) | RS256 (RSA) |
|---------|-------------|-------------|
| Tipo de clave | Secreta compartida | Par público/privado |
| Quién firma | Cualquiera con la clave | Solo quien tiene la clave privada |
| Quién valida | Cualquiera con la clave | Cualquiera con la clave pública |
| Caso de uso | Un solo servidor | Microservicios, múltiples validadores |
| Rendimiento | Más rápido | Más lento |

---

## FAQ - Preguntas Frecuentes

**¿JWT o sesiones?**
JWT para APIs stateless (SPAs, móviles, microservicios). Sesiones para aplicaciones web monolíticas server-rendered. JWT escala mejor porque no necesita almacenamiento en el servidor.

**¿Cómo revocar un JWT?**
Los JWT son stateless por diseño. Estrategias: 1) Vida corta del access token, 2) Blacklist en Redis, 3) Revocar el refresh token en BD.

**¿Se puede poner información sensible en el payload?**
**No.** El payload está codificado en Base64 (no cifrado). Cualquiera puede decodificarlo.

---

## Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| "JWT está cifrado" | JWT está codificado (Base64) y firmado, no cifrado |
| No usar refresh tokens | Sin refresh tokens, el usuario debe re-autenticarse frecuentemente |
| Guardar JWT en localStorage | Vulnerable a XSS; preferir httpOnly cookies o memoria |
| Access token con vida larga | Máximo 15-60 minutos; usar refresh token para renovar |
| Poner datos sensibles en el payload | El payload es legible por cualquiera |
| No validar la firma del token | Siempre verificar la firma antes de confiar en los claims |

---

## Ejercicios Prácticos

### Ejercicio 1
Implementa el flujo completo de autenticación JWT: login, registro, refresh token y logout (blacklist).

### Ejercicio 2
Cambia el algoritmo de HS256 a RS256 usando par de claves RSA. Genera las claves con `keytool` o `openssl`.

### Ejercicio 3
Implementa un mecanismo de blacklist usando Redis para revocar tokens antes de su expiración.

---

## Enlaces y Referencias

- [RFC 7519 - JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519)
- [JWT.io - Debugger](https://jwt.io/)
- [JJWT GitHub](https://github.com/jwtk/jjwt)
- [Spring Security - JWT](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html)
- [OWASP - JWT Best Practices](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html)
