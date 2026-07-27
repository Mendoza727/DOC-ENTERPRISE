# 06 - Password Encoding

## Introducción

Almacenar contraseñas en texto plano es una de las vulnerabilidades más graves. Spring Security proporciona múltiples implementaciones de `PasswordEncoder` para hashear contraseñas de forma segura.

---

## ¿Por Qué Hashear?

```mermaid
graph TD
    A["Contraseña: 'MiPassword123'"]
    A -->|Texto plano| B["BD: MiPassword123<br/>Cualquiera puede leerla"]
    A -->|Hash BCrypt| C["BD: $2a$10$N9qo8uLOickgx2ZM...<br/>Irreversible"]
    A -->|Hash Argon2| D["BD: $argon2id$v=19$m=65536...<br/>Más seguro contra GPU"]
```

| Método | Seguridad | Descripción |
|--------|-----------|-------------|
| Texto plano | Ninguna | Cualquiera con acceso a la BD ve las contraseñas |
| MD5 / SHA-1 | Baja | Vulnerables a rainbow tables |
| SHA-256 + Salt | Media | Mejor, pero rápido de computar |
| **BCrypt** | **Alta** | Salt automático, factor de costo configurable |
| **Argon2** | **Muy alta** | Ganador de PHC, resistente a GPU/ASIC |
| **SCrypt** | **Muy alta** | Uso intensivo de memoria |

---

## BCryptPasswordEncoder

BCrypt es el estándar de la industria y la **opción por defecto recomendada**.

### Características

- Salt aleatorio incluido en cada hash automáticamente
- Factor de costo (strength) configurable: más alto = más lento = más seguro
- Resistente a ataques de rainbow tables
- Diseñado para ser computacionalmente costoso

```java
@Configuration
public class SecurityConfig {

    /**
     * Bean de PasswordEncoder usando BCrypt.
     * Strength 10 (default) = ~100ms para hashear.
     * Strength 12 = ~400ms (más seguro, más lento).
     */
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12);
    }
}
```

### Uso en el Servicio

```java
@Service
public class UsuarioService {

    private final UsuarioRepository usuarioRepository;
    private final PasswordEncoder passwordEncoder;

    public UsuarioService(UsuarioRepository usuarioRepository,
                          PasswordEncoder passwordEncoder) {
        this.usuarioRepository = usuarioRepository;
        this.passwordEncoder = passwordEncoder;
    }

    @Transactional
    public UsuarioDTO registrar(RegistroRequest request) {
        if (usuarioRepository.existsByEmail(request.email())) {
            throw new RecursoDuplicadoException("Email ya registrado");
        }

        Usuario usuario = new Usuario();
        usuario.setEmail(request.email());
        usuario.setNombre(request.nombre());

        // Hashear la contraseña antes de guardar
        // BCrypt genera un salt aleatorio automáticamente
        String hashedPassword = passwordEncoder.encode(request.password());
        usuario.setPassword(hashedPassword);
        // Resultado: $2a$12$LJ3m4ys1N3... (60 caracteres)

        usuario.setRoles(Set.of(Rol.ROLE_USER));
        return toDTO(usuarioRepository.save(usuario));
    }

    @Transactional
    public void cambiarPassword(Long userId, CambioPasswordRequest request) {
        Usuario usuario = usuarioRepository.findById(userId)
            .orElseThrow(() -> new RecursoNoEncontradoException("Usuario no encontrado"));

        // Verificar la contraseña actual con matches()
        if (!passwordEncoder.matches(request.passwordActual(), usuario.getPassword())) {
            throw new CredencialesInvalidasException("La contraseña actual es incorrecta");
        }

        // Verificar que la nueva sea diferente
        if (passwordEncoder.matches(request.passwordNueva(), usuario.getPassword())) {
            throw new ReglaNegocioException(
                "La nueva contraseña debe ser diferente a la actual");
        }

        usuario.setPassword(passwordEncoder.encode(request.passwordNueva()));
        usuarioRepository.save(usuario);
    }
}
```

### Anatomía de un Hash BCrypt

```
$2a$12$LJ3m4ys1N3kzGgTYREI78OQHPsWwjITaExrBGqchBPM0VfxWpt48K
│  │  │                                                          │
│  │  └─── Salt (22 caracteres, Base64)                          │
│  └────── Factor de costo (12 rounds = 2^12 iteraciones)        │
└───────── Versión del algoritmo ($2a$)                          │
                                             Hash resultante ────┘
```

---

## Argon2PasswordEncoder

**Argon2** ganó el Password Hashing Competition (PHC) en 2015. Es más resistente contra ataques con hardware especializado.

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new Argon2PasswordEncoder(
        16,      // saltLength: 16 bytes
        32,      // hashLength: 32 bytes
        1,       // parallelism: 1 thread
        65536,   // memory: 64 MB (en KB)
        3        // iterations: 3
    );
}
```

| Parámetro | Descripción | Valor Recomendado |
|-----------|-------------|-------------------|
| `saltLength` | Longitud del salt en bytes | 16 |
| `hashLength` | Longitud del hash en bytes | 32 |
| `parallelism` | Hilos paralelos | 1-4 |
| `memory` | Memoria en KB (65536 = 64MB) | 65536+ |
| `iterations` | Número de iteraciones | 3+ |

---

## SCryptPasswordEncoder

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new SCryptPasswordEncoder(
        65536,   // cpuCost: N (potencia de 2)
        8,       // memoryCost: r
        1,       // parallelization: p
        32,      // keyLength
        16       // saltLength
    );
}
```

---

## DelegatingPasswordEncoder

Permite usar **múltiples algoritmos** simultáneamente. Ideal para migrar de un algoritmo a otro.

```java
@Bean
public PasswordEncoder passwordEncoder() {
    // Crea un DelegatingPasswordEncoder con bcrypt como default
    return PasswordEncoderFactories.createDelegatingPasswordEncoder();
}

// O configuración manual:
@Bean
public PasswordEncoder passwordEncoder() {
    String defaultEncoder = "bcrypt";

    Map<String, PasswordEncoder> encoders = Map.of(
        "bcrypt", new BCryptPasswordEncoder(12),
        "argon2", new Argon2PasswordEncoder(16, 32, 1, 65536, 3),
        "scrypt", new SCryptPasswordEncoder(65536, 8, 1, 32, 16),
        "noop", NoOpPasswordEncoder.getInstance()   // Solo para desarrollo
    );

    return new DelegatingPasswordEncoder(defaultEncoder, encoders);
}
```

### Formato del Hash con DelegatingPasswordEncoder

```
{bcrypt}$2a$12$LJ3m4ys1N3kzGgTYREI78OQHPsWwjITaExrBGqchBPM0VfxWpt48K
│       │
│       └─── Hash BCrypt
└─────────── Prefijo que identifica el algoritmo

{argon2}$argon2id$v=19$m=65536,t=3,p=1$salt$hash
{noop}textoPlano  ← Solo para desarrollo
```

### Migración Transparente de Algoritmo

```java
@Service
public class LoginService {

    private final PasswordEncoder passwordEncoder;
    private final UserRepository userRepository;

    public LoginService(PasswordEncoder passwordEncoder,
                        UserRepository userRepository) {
        this.passwordEncoder = passwordEncoder;
        this.userRepository = userRepository;
    }

    @Transactional
    public AuthResponse login(LoginRequest request) {
        Usuario usuario = userRepository.findByEmail(request.email())
            .orElseThrow(() -> new CredencialesInvalidasException("Credenciales inválidas"));

        if (!passwordEncoder.matches(request.password(), usuario.getPassword())) {
            throw new CredencialesInvalidasException("Credenciales inválidas");
        }

        // Verificar si el hash necesita actualización (ej: de sha256 a bcrypt)
        if (passwordEncoder.upgradeEncoding(usuario.getPassword())) {
            String nuevoHash = passwordEncoder.encode(request.password());
            usuario.setPassword(nuevoHash);
            userRepository.save(usuario);
        }

        return generarTokens(usuario);
    }
}
```

---

## Comparativa de Algoritmos

| Algoritmo | Velocidad | Memoria | GPU-resistente | Recomendación |
|-----------|-----------|---------|----------------|---------------|
| **BCrypt** | Lento (configurable) | Baja | Parcial | Excelente opción general |
| **Argon2id** | Configurable | Alta (configurable) | Sí | Mejor para nuevos proyectos |
| **SCrypt** | Configurable | Alta | Sí | Buena alternativa |
| MD5/SHA | Muy rápido | Baja | No | **NUNCA para contraseñas** |

---

## Validación de Complejidad de Contraseña

```java
/**
 * Anotación personalizada para validar complejidad de contraseña.
 */
@Documented
@Constraint(validatedBy = PasswordSeguroValidator.class)
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
public @interface PasswordSeguro {
    String message() default "La contraseña no cumple los requisitos de seguridad";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class PasswordSeguroValidator
        implements ConstraintValidator<PasswordSeguro, String> {

    private static final String PASSWORD_PATTERN =
        "^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[@$!%*?&])[A-Za-z\\d@$!%*?&]{8,}$";

    private static final Pattern pattern = Pattern.compile(PASSWORD_PATTERN);

    @Override
    public boolean isValid(String password, ConstraintValidatorContext context) {
        if (password == null) return false;

        if (!pattern.matcher(password).matches()) {
            context.disableDefaultConstraintViolation();

            if (password.length() < 8) {
                context.buildConstraintViolationWithTemplate(
                    "La contraseña debe tener al menos 8 caracteres"
                ).addConstraintViolation();
            }
            if (!password.matches(".*[A-Z].*")) {
                context.buildConstraintViolationWithTemplate(
                    "Debe contener al menos una letra mayúscula"
                ).addConstraintViolation();
            }
            if (!password.matches(".*[a-z].*")) {
                context.buildConstraintViolationWithTemplate(
                    "Debe contener al menos una letra minúscula"
                ).addConstraintViolation();
            }
            if (!password.matches(".*\\d.*")) {
                context.buildConstraintViolationWithTemplate(
                    "Debe contener al menos un número"
                ).addConstraintViolation();
            }
            if (!password.matches(".*[@$!%*?&].*")) {
                context.buildConstraintViolationWithTemplate(
                    "Debe contener al menos un carácter especial (@$!%*?&)"
                ).addConstraintViolation();
            }
            return false;
        }
        return true;
    }
}

// Uso en DTO
public record RegistroRequest(
    @NotBlank String nombre,
    @NotBlank @Email String email,
    @NotBlank @PasswordSeguro String password
) {}
```

---

## FAQ - Preguntas Frecuentes

**¿BCrypt o Argon2 para un proyecto nuevo?**
**Argon2id** es la recomendación del OWASP. BCrypt sigue siendo perfectamente seguro y tiene mayor adopción. Para la mayoría de proyectos, BCrypt con factor 12+ es excelente.

**¿Cuál debe ser el factor de costo de BCrypt?**
El que haga que el hash tome entre **100ms y 500ms** en tu hardware. Factor 10 (~100ms), Factor 12 (~400ms).

**¿Puedo descifrar un hash BCrypt?**
**No.** El hashing es irreversible. Solo se puede verificar si una contraseña coincide con el hash usando `matches()`.

---

## Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Almacenar contraseñas en texto plano | Siempre hashear con BCrypt, Argon2 o SCrypt |
| Usar MD5 o SHA para contraseñas | Son demasiado rápidos; vulnerables a fuerza bruta |
| "BCrypt cifra la contraseña" | BCrypt hashea (irreversible), no cifra |
| No usar salt | BCrypt y Argon2 incluyen salt automáticamente |
| Hardcodear el factor de costo | Hacerlo configurable para ajustar al hardware |
| No validar complejidad de contraseña | Implementar reglas en el registro |

---

## Ejercicios Prácticos

### Ejercicio 1
Implementa registro con BCrypt y login que verifique la contraseña. Agrega endpoint para cambiar contraseña.

### Ejercicio 2
Configura `DelegatingPasswordEncoder` con BCrypt como default y Argon2 como alternativa con migración automática.

### Ejercicio 3
Crea una anotación `@PasswordSeguro` con validación personalizada de complejidad.

---

## Enlaces y Referencias

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [Spring Security - Password Encoding](https://docs.spring.io/spring-security/reference/features/authentication/password-storage.html)
- [Argon2 Specification](https://www.password-hashing.net/)
