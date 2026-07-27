# 04 - OAuth2 en Spring Boot

## ¿Qué es OAuth2?

**OAuth 2.0** es un framework de autorización que permite a aplicaciones de terceros obtener acceso limitado a recursos protegidos en nombre de un usuario, sin exponer sus credenciales.

---

## Roles en OAuth2

```mermaid
graph LR
    A["Resource Owner<br/>(Usuario)"] --> B["Client<br/>(Tu aplicación)"]
    B --> C["Authorization Server<br/>(Google, Keycloak, Auth0)"]
    C --> D["Resource Server<br/>(API protegida)"]

    style A fill:#e3f2fd
    style B fill:#e8f5e9
    style C fill:#fff3e0
    style D fill:#fce4ec
```

| Rol | Descripción | Ejemplo |
|-----|-------------|---------|
| **Resource Owner** | El usuario dueño de los datos | Juan (usuario de Gmail) |
| **Client** | La aplicación que quiere acceder | Tu app Spring Boot |
| **Authorization Server** | Emite tokens después de autenticar | Google, Keycloak, Auth0 |
| **Resource Server** | Protege los recursos, valida tokens | Tu API REST |

---

## Grant Types (Flujos de Autorización)

```mermaid
graph TD
    A[Grant Types] --> B["Authorization Code<br/>(Recomendado para web)"]
    A --> C["Authorization Code + PKCE<br/>(SPAs, móviles)"]
    A --> D["Client Credentials<br/>(Servicio a servicio)"]
    A --> E["Resource Owner Password<br/>(Deprecado/Legacy)"]
```

| Grant Type | Caso de Uso | Seguridad |
|-----------|-------------|-----------|
| **Authorization Code** | Apps web con backend | Alta |
| **Authorization Code + PKCE** | SPAs, apps móviles (sin backend seguro) | Alta |
| **Client Credentials** | Comunicación entre servicios (sin usuario) | Alta |
| **Resource Owner Password** | Legacy, apps de confianza total | Baja (deprecado) |

---

## Authorization Code Flow

```mermaid
sequenceDiagram
    participant U as Usuario
    participant C as Client (Spring Boot)
    participant AS as Authorization Server
    participant RS as Resource Server

    U->>C: 1. Acceder a recurso protegido
    C->>AS: 2. Redirigir al login del AS
    U->>AS: 3. Autenticarse y autorizar
    AS->>C: 4. Redirect con authorization code
    C->>AS: 5. Intercambiar code por tokens
    AS->>C: 6. Access token + Refresh token
    C->>RS: 7. Acceder a recurso con access token
    RS->>C: 8. Datos del recurso
```

---

## Spring Boot como OAuth2 Client (Login Social)

### Dependencia

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-client</artifactId>
</dependency>
```

### Configuración (application.yml)

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          # Login con Google
          google:
            client-id: ${GOOGLE_CLIENT_ID}
            client-secret: ${GOOGLE_CLIENT_SECRET}
            scope: openid, profile, email
            redirect-uri: "{baseUrl}/login/oauth2/code/{registrationId}"

          # Login con GitHub
          github:
            client-id: ${GITHUB_CLIENT_ID}
            client-secret: ${GITHUB_CLIENT_SECRET}
            scope: read:user, user:email

          # Keycloak (propio)
          keycloak:
            client-id: mi-app
            client-secret: ${KEYCLOAK_SECRET}
            scope: openid, profile, email
            authorization-grant-type: authorization_code
            redirect-uri: "{baseUrl}/login/oauth2/code/{registrationId}"

        provider:
          keycloak:
            issuer-uri: http://localhost:8180/realms/mi-realm
            authorization-uri: http://localhost:8180/realms/mi-realm/protocol/openid-connect/auth
            token-uri: http://localhost:8180/realms/mi-realm/protocol/openid-connect/token
            user-info-uri: http://localhost:8180/realms/mi-realm/protocol/openid-connect/userinfo
            user-name-attribute: preferred_username
```

### SecurityConfig para OAuth2 Login

```java
@Configuration
@EnableWebSecurity
public class OAuth2SecurityConfig {

    private final CustomOAuth2UserService customOAuth2UserService;
    private final OAuth2LoginSuccessHandler loginSuccessHandler;

    public OAuth2SecurityConfig(CustomOAuth2UserService customOAuth2UserService,
                                 OAuth2LoginSuccessHandler loginSuccessHandler) {
        this.customOAuth2UserService = customOAuth2UserService;
        this.loginSuccessHandler = loginSuccessHandler;
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/login", "/api/v1/auth/**").permitAll()
                .anyRequest().authenticated()
            )
            // Configurar OAuth2 Login
            .oauth2Login(oauth2 -> oauth2
                .userInfoEndpoint(userInfo -> userInfo
                    .userService(customOAuth2UserService)
                )
                .successHandler(loginSuccessHandler)
                .failureUrl("/login?error=true")
            );

        return http.build();
    }
}
```

### CustomOAuth2UserService

```java
/**
 * Servicio personalizado que se ejecuta después de la autenticación OAuth2.
 * Permite crear/actualizar el usuario local con los datos del provider.
 */
@Service
@Slf4j
public class CustomOAuth2UserService extends DefaultOAuth2UserService {

    private final UserRepository userRepository;

    public CustomOAuth2UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    @Override
    public OAuth2User loadUser(OAuth2UserRequest userRequest)
            throws OAuth2AuthenticationException {
        OAuth2User oauth2User = super.loadUser(userRequest);

        String provider = userRequest.getClientRegistration().getRegistrationId();
        String email = oauth2User.getAttribute("email");
        String nombre = oauth2User.getAttribute("name");
        String providerId = oauth2User.getAttribute("sub");

        log.info("OAuth2 login - Provider: {}, Email: {}", provider, email);

        // Buscar o crear usuario local
        Usuario usuario = userRepository.findByEmail(email)
            .orElseGet(() -> {
                Usuario nuevo = new Usuario();
                nuevo.setEmail(email);
                nuevo.setNombre(nombre);
                nuevo.setProvider(provider);
                nuevo.setProviderId(providerId);
                nuevo.setRoles(Set.of(Rol.ROLE_USER));
                nuevo.setActivo(true);
                log.info("Nuevo usuario creado via OAuth2: {}", email);
                return userRepository.save(nuevo);
            });

        // Retornar OAuth2User con authorities del usuario local
        return new DefaultOAuth2User(
            usuario.getAuthorities(),
            oauth2User.getAttributes(),
            "email"
        );
    }
}
```

### OAuth2 Login Success Handler (Generar JWT)

```java
/**
 * Después de un login OAuth2 exitoso, genera un JWT y redirige al frontend.
 */
@Component
public class OAuth2LoginSuccessHandler
        extends SimpleUrlAuthenticationSuccessHandler {

    private final JwtService jwtService;

    public OAuth2LoginSuccessHandler(JwtService jwtService) {
        this.jwtService = jwtService;
    }

    @Override
    public void onAuthenticationSuccess(HttpServletRequest request,
                                         HttpServletResponse response,
                                         Authentication authentication)
            throws IOException {
        OAuth2User oauth2User = (OAuth2User) authentication.getPrincipal();
        String email = oauth2User.getAttribute("email");

        // Generar JWT para el usuario autenticado
        UserDetails userDetails = User.builder()
            .username(email)
            .password("")
            .authorities(authentication.getAuthorities())
            .build();

        String accessToken = jwtService.generarAccessToken(userDetails);
        String refreshToken = jwtService.generarRefreshToken(userDetails);

        // Redirigir al frontend con los tokens
        String redirectUrl = "http://localhost:3000/oauth2/callback" +
            "?accessToken=" + accessToken +
            "&refreshToken=" + refreshToken;

        getRedirectStrategy().sendRedirect(request, response, redirectUrl);
    }
}
```

---

## Spring Boot como Resource Server

### Configuración

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:8180/realms/mi-realm
          jwk-set-uri: http://localhost:8180/realms/mi-realm/protocol/openid-connect/certs
```

### SecurityConfig como Resource Server

```java
@Configuration
@EnableWebSecurity
public class ResourceServerConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .authorizeHttpRequests(auth -> auth
                .requestMatchers(HttpMethod.GET, "/api/v1/productos/**").permitAll()
                .requestMatchers("/api/v1/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            // Configurar como Resource Server que valida JWT
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt
                    .jwtAuthenticationConverter(jwtAuthenticationConverter())
                )
            );

        return http.build();
    }

    /**
     * Convierte los claims del JWT en authorities de Spring Security.
     * Necesario porque Keycloak usa una estructura diferente para roles.
     */
    @Bean
    public JwtAuthenticationConverter jwtAuthenticationConverter() {
        JwtGrantedAuthoritiesConverter grantedAuthoritiesConverter =
            new JwtGrantedAuthoritiesConverter();
        grantedAuthoritiesConverter.setAuthorityPrefix("ROLE_");
        grantedAuthoritiesConverter.setAuthoritiesClaimName("roles");

        JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(grantedAuthoritiesConverter);
        return converter;
    }
}
```

---

## Client Credentials (Servicio a Servicio)

```java
/**
 * Configuración para obtener tokens Client Credentials
 * para comunicación entre microservicios.
 */
@Configuration
public class OAuth2ClientConfig {

    @Bean
    public OAuth2AuthorizedClientManager authorizedClientManager(
            ClientRegistrationRepository clientRegistrationRepository,
            OAuth2AuthorizedClientService authorizedClientService) {

        OAuth2AuthorizedClientProvider authorizedClientProvider =
            OAuth2AuthorizedClientProviderBuilder.builder()
                .clientCredentials()
                .refreshToken()
                .build();

        AuthorizedClientServiceOAuth2AuthorizedClientManager clientManager =
            new AuthorizedClientServiceOAuth2AuthorizedClientManager(
                clientRegistrationRepository, authorizedClientService);
        clientManager.setAuthorizedClientProvider(authorizedClientProvider);

        return clientManager;
    }
}
```

---

## Tabla Comparativa: JWT propio vs OAuth2

| Aspecto | JWT Propio | OAuth2 con Provider |
|---------|-----------|-------------------|
| Complejidad | Menor | Mayor |
| Login social | Manual | Integrado |
| Single Sign-On (SSO) | No nativo | Sí |
| Gestión de usuarios | Tu responsabilidad | Delegada al provider |
| Escalabilidad | Buena | Excelente |
| Caso ideal | APIs simples, un solo servicio | Microservicios, login social, enterprise |

---

## OIDC (OpenID Connect)

```mermaid
graph TD
    A[OAuth 2.0] --> B["Autorización<br/>(acceder a recursos)"]
    C[OpenID Connect] --> D["Autenticación<br/>(identidad del usuario)"]
    C --> E["Construido sobre OAuth 2.0"]
    C --> F["ID Token (JWT con datos del usuario)"]
```

| Aspecto | OAuth 2.0 | OpenID Connect |
|---------|----------|----------------|
| Propósito | Autorización | Autenticación + Autorización |
| Token | Access Token | Access Token + ID Token |
| Info usuario | Endpoint userinfo | Claims en el ID Token |
| Scope obligatorio | No | `openid` |

---

## FAQ - Preguntas Frecuentes

**¿OAuth2 es autenticación o autorización?**
OAuth2 es un framework de **autorización**. OpenID Connect (OIDC) es la capa de **autenticación** construida sobre OAuth2.

**¿Cuándo usar Client Credentials?**
Cuando un servicio necesita acceder a otro servicio sin contexto de usuario, como un job batch que llama a una API interna.

**¿Keycloak, Auth0 o propio?**
Para producción, usa un Authorization Server dedicado. Keycloak para self-hosted, Auth0/Okta para SaaS.

---

## Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| "OAuth2 es para autenticación" | OAuth2 es autorización; OIDC es autenticación sobre OAuth2 |
| Confundir Client con Resource Server | Client obtiene tokens; Resource Server los valida |
| No usar PKCE para SPAs | Sin PKCE, el authorization code puede ser interceptado |
| Usar Resource Owner Password Grant | Está deprecado; usar Authorization Code + PKCE |
| Hardcodear client secrets | Usar variables de entorno o vault |

---

## Ejercicios Prácticos

### Ejercicio 1
Configura login con Google y GitHub en una aplicación Spring Boot. Después del login OAuth2, genera un JWT propio.

### Ejercicio 2
Configura un Resource Server que valide tokens JWT emitidos por Keycloak.

### Ejercicio 3
Implementa comunicación entre dos microservicios usando Client Credentials.

---

## Enlaces y Referencias

- [OAuth 2.0 Specification](https://oauth.net/2/)
- [OpenID Connect](https://openid.net/developers/how-connect-works/)
- [Spring Security OAuth2](https://docs.spring.io/spring-security/reference/servlet/oauth2/index.html)
- [Keycloak Documentation](https://www.keycloak.org/documentation)
