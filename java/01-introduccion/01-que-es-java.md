# ¿Qué es Java?

## Explicación Teórica

Java es un **lenguaje de programación orientado a objetos**, de **propósito general**, **fuertemente tipado** y **compilado a bytecode** que se ejecuta sobre la Java Virtual Machine (JVM). Fue creado por **James Gosling** en **Sun Microsystems** en 1995 y actualmente es propiedad de **Oracle Corporation**.

### Características Principales

| Característica | Descripción |
|---|---|
| **Orientado a Objetos** | Todo es un objeto (excepto primitivos). Soporta herencia, polimorfismo, encapsulamiento y abstracción |
| **Independiente de Plataforma** | "Write Once, Run Anywhere" (WORA). El bytecode se ejecuta en cualquier JVM |
| **Fuertemente Tipado** | Las variables deben declarar su tipo. Detección de errores en compilación |
| **Garbage Collection** | Manejo automático de memoria |
| **Multithreading** | Soporte nativo para programación concurrente |
| **Seguro** | Sin punteros directos, verificación de bytecode, SecurityManager |
| **Robusto** | Manejo de excepciones, verificación en compilación y runtime |

### Historia y Evolución

```mermaid
timeline
    title Evolución de Java
    1995 : Java 1.0 - Lanzamiento inicial
    2004 : Java 5 - Generics, Enums, Annotations
    2014 : Java 8 - Lambdas, Streams, Optional
    2017 : Java 9 - Módulos (JPMS)
    2018 : Java 11 LTS - var, HTTP Client
    2021 : Java 17 LTS - Sealed Classes, Records, Pattern Matching
    2023 : Java 21 LTS - Virtual Threads, Pattern Matching for switch
```

### Versiones LTS (Long-Term Support)

| Versión | Año | Características Clave |
|---------|-----|----------------------|
| Java 8 | 2014 | Lambdas, Streams, Optional, Date/Time API |
| Java 11 | 2018 | var, HTTP Client, String methods, eliminación de Java EE |
| Java 17 | 2021 | Sealed Classes, Records, Pattern Matching instanceof |
| Java 21 | 2023 | Virtual Threads, Pattern Matching switch, Sequenced Collections, Record Patterns |

---

## Cuándo Utilizarlo

- **Aplicaciones empresariales** (banca, seguros, retail)
- **Microservicios** con Spring Boot
- **APIs REST** de alto rendimiento
- **Aplicaciones Android** (aunque Kotlin es ahora preferido)
- **Sistemas distribuidos** y de alta concurrencia
- **Big Data** (Hadoop, Spark están escritos en Java/Scala)
- **Aplicaciones de misión crítica** que requieren estabilidad

## Cuándo NO Utilizarlo

- **Scripts rápidos** → Mejor Python o Bash
- **Desarrollo frontend web** → JavaScript/TypeScript
- **Aplicaciones de sistemas** de bajo nivel → C/C++/Rust
- **Prototipado rápido** → Python, Node.js
- **Aplicaciones iOS** → Swift
- **Machine Learning** → Python (aunque DJL existe para Java)

---

## Ventajas

1. **Portabilidad**: El mismo bytecode corre en cualquier sistema con JVM
2. **Ecosistema maduro**: Maven Central tiene millones de librerías
3. **Rendimiento**: JIT compiler optimiza el código en runtime
4. **Backward compatibility**: Código de Java 8 sigue compilando en Java 21
5. **Comunidad**: Una de las comunidades más grandes del mundo
6. **Herramientas**: IDEs excelentes (IntelliJ IDEA, Eclipse, VS Code)
7. **Mercado laboral**: Alta demanda y salarios competitivos
8. **Seguridad**: Diseñado con seguridad en mente desde el inicio

## Desventajas

1. **Verbosidad**: Más código que lenguajes como Python o Kotlin (aunque mejora con Records y var)
2. **Consumo de memoria**: La JVM consume más memoria que aplicaciones nativas
3. **Tiempo de arranque**: Más lento que aplicaciones nativas (mitigado con GraalVM Native Image)
4. **Curva de aprendizaje**: OOP completo, genéricos, concurrencia pueden ser complejos
5. **Boilerplate**: Getters, setters, constructores (mitigado con Records y Lombok)

---

## Ecosistema Java

```mermaid
graph TD
    A[Java Ecosystem] --> B[Build Tools]
    A --> C[Frameworks]
    A --> D[Testing]
    A --> E[Cloud/DevOps]

    B --> B1[Maven]
    B --> B2[Gradle]

    C --> C1[Spring Boot]
    C --> C2[Jakarta EE]
    C --> C3[Quarkus]
    C --> C4[Micronaut]

    D --> D1[JUnit 5]
    D --> D2[Mockito]
    D --> D3[TestContainers]

    E --> E1[Docker]
    E --> E2[Kubernetes]
    E --> E3[GraalVM]
```

---

## Comparación con Otros Lenguajes

| Aspecto | Java | Python | C# | Kotlin | Go |
|---------|------|--------|----|--------|----|
| Tipado | Estático fuerte | Dinámico | Estático fuerte | Estático fuerte | Estático fuerte |
| Rendimiento | Alto (JIT) | Bajo | Alto (JIT) | Alto (JVM) | Alto (compilado) |
| Verbosidad | Media-Alta | Baja | Media | Baja | Baja |
| Concurrencia | Threads + Virtual Threads | GIL limitado | async/await + Tasks | Coroutines | Goroutines |
| Ecosistema | Maduro/Enorme | Enorme | Grande (Microsoft) | Creciendo | Moderado |
| Curva aprendizaje | Media | Baja | Media | Baja-Media | Baja |

---

## Ejemplo Sencillo

```java
// HolaMundo.java
public class HolaMundo {
    public static void main(String[] args) {
        System.out.println("¡Hola, Mundo!");
    }
}
```

## Ejemplo Real - Clase con Java 21

```java
// Usando Records (Java 16+), Sealed Classes (Java 17+), Pattern Matching (Java 21+)
public sealed interface Forma permits Circulo, Rectangulo, Triangulo {
    double area();
}

public record Circulo(double radio) implements Forma {
    @Override
    public double area() {
        return Math.PI * radio * radio;
    }
}

public record Rectangulo(double ancho, double alto) implements Forma {
    @Override
    public double area() {
        return ancho * alto;
    }
}

public record Triangulo(double base, double altura) implements Forma {
    @Override
    public double area() {
        return (base * altura) / 2;
    }
}

// Uso con Pattern Matching for switch (Java 21)
public class CalculadoraFormas {
    public static String describir(Forma forma) {
        return switch (forma) {
            case Circulo c -> "Círculo con radio %.2f y área %.2f".formatted(c.radio(), c.area());
            case Rectangulo r -> "Rectángulo %sx%s con área %.2f".formatted(r.ancho(), r.alto(), r.area());
            case Triangulo t -> "Triángulo con base %.2f y área %.2f".formatted(t.base(), t.area());
        };
    }
}
```

## Ejemplo Empresarial - Estructura de Microservicio

```java
// Estructura típica de un microservicio Spring Boot con Java 21
@SpringBootApplication
public class ProductoServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(ProductoServiceApplication.class, args);
    }
}

// Record como DTO (inmutable, conciso)
public record ProductoDTO(
    Long id,
    @NotBlank String nombre,
    @Positive BigDecimal precio,
    @NotNull CategoriaDTO categoria
) {}

// Controlador REST
@RestController
@RequestMapping("/api/v1/productos")
@RequiredArgsConstructor
public class ProductoController {

    private final ProductoService productoService;

    @GetMapping
    public ResponseEntity<Page<ProductoDTO>> listar(Pageable pageable) {
        return ResponseEntity.ok(productoService.listarTodos(pageable));
    }

    @PostMapping
    public ResponseEntity<ProductoDTO> crear(@Valid @RequestBody ProductoDTO dto) {
        ProductoDTO creado = productoService.crear(dto);
        return ResponseEntity.status(HttpStatus.CREATED).body(creado);
    }
}
```

---

## Errores Comunes

1. **Confundir JDK con JRE**: JDK incluye herramientas de desarrollo, JRE solo el runtime
2. **No entender que Java es compilado E interpretado**: Se compila a bytecode, que luego la JVM interpreta/compila (JIT)
3. **Pensar que Java es lento**: El JIT compiler hace que Java sea muy rápido en ejecución prolongada
4. **Ignorar las versiones LTS**: En producción, usar siempre versiones LTS (8, 11, 17, 21)
5. **No aprovechar las features modernas**: Seguir escribiendo Java 8 cuando se usa Java 21

---

## Buenas Prácticas

- ✅ Usar la versión LTS más reciente (Java 21)
- ✅ Aprovechar Records, Sealed Classes, Pattern Matching
- ✅ Seguir las convenciones de nomenclatura de Java
- ✅ Usar un build tool (Maven o Gradle)
- ✅ Escribir tests desde el inicio
- ✅ Usar un IDE moderno (IntelliJ IDEA recomendado)
- ❌ No usar var para todo (solo cuando el tipo es obvio)
- ❌ No ignorar las excepciones (catch vacío)

---

## Checklist Final

- [ ] Entiendo qué es Java y sus características principales
- [ ] Conozco la diferencia entre JVM, JDK y JRE
- [ ] Sé qué versión LTS usar en producción
- [ ] Entiendo el concepto "Write Once, Run Anywhere"
- [ ] Conozco el ecosistema (Spring Boot, Maven/Gradle, JUnit)
- [ ] Sé cuándo usar Java y cuándo considerar alternativas
- [ ] Conozco las características de Java 21

---

## Links Oficiales

- [Oracle Java Documentation](https://docs.oracle.com/en/java/)
- [OpenJDK](https://openjdk.org/)
- [Java Language Specification](https://docs.oracle.com/javase/specs/)
- [Java API Documentation (Java 21)](https://docs.oracle.com/en/java/javase/21/docs/api/)
- [JEP Index (Java Enhancement Proposals)](https://openjdk.org/jeps/0)

---

## Ejercicios Propuestos

1. **Básico**: Instala Java 21 y verifica con `java -version` y `javac -version`
2. **Intermedio**: Crea un programa que use Records y Pattern Matching para modelar un sistema de figuras geométricas
3. **Avanzado**: Crea un proyecto Spring Boot con `spring initializr` que exponga un endpoint REST simple

---

## Preguntas Frecuentes

### ¿Java es gratuito?
Sí. OpenJDK es open source y gratuito. Oracle JDK requiere licencia para uso comercial en producción, pero hay distribuciones gratuitas como Adoptium (Eclipse Temurin), Amazon Corretto, Azul Zulu.

### ¿Qué versión de Java debería usar?
En producción: **Java 21 LTS**. Es la versión LTS más reciente con soporte extendido.

### ¿Java está muriendo?
No. Java sigue siendo uno de los lenguajes más usados según TIOBE, Stack Overflow y GitHub. Evoluciona constantemente con releases cada 6 meses.

### ¿Kotlin reemplazará a Java?
No completamente. Kotlin es excelente para Android y tiene sintaxis más concisa, pero Java sigue dominando en backend empresarial. Ambos pueden coexistir en la JVM.

---

## Errores Típicos en Entrevistas

1. **No saber la diferencia entre JDK, JRE y JVM** → Pregunta básica pero frecuente
2. **Decir que Java es interpretado** → Es compilado a bytecode y luego JIT-compiled
3. **No conocer las versiones LTS** → Demuestra falta de conocimiento del ecosistema
4. **Confundir Java con JavaScript** → Son lenguajes completamente diferentes
5. **No mencionar las características modernas** → Records, Sealed Classes, Virtual Threads muestran que estás actualizado

---

[← Volver al índice](./README.md) | [Siguiente: JVM, JDK y JRE →](./02-jvm-jdk-jre.md)
