# Primer Programa en Java

## Estructura de un Programa Java

```java
// 1. Declaración del paquete (opcional, pero recomendado)
package com.ejemplo.app;

// 2. Imports
import java.time.LocalDate;
import java.util.List;

// 3. Declaración de la clase (debe coincidir con el nombre del archivo)
public class MiPrimerPrograma {

    // 4. Método main - punto de entrada de la aplicación
    public static void main(String[] args) {
        System.out.println("¡Hola, Mundo!");
        System.out.println("Fecha actual: " + LocalDate.now());
    }
}
```

### Anatomía del `main`

```java
public    // Accesible desde cualquier lugar
static    // No requiere instancia de la clase
void      // No retorna nada
main      // Nombre obligatorio del método de entrada
(String[] args)  // Argumentos de línea de comandos
```

---

## Compilación y Ejecución

```bash
# Compilar
javac MiPrimerPrograma.java

# Ejecutar
java MiPrimerPrograma

# Desde Java 11: ejecutar directamente (single-file)
java MiPrimerPrograma.java

# Con argumentos
java MiPrimerPrograma arg1 arg2
```

---

## Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Clases** | PascalCase | `ProductoService`, `UsuarioController` |
| **Interfaces** | PascalCase | `Serializable`, `ProductoRepository` |
| **Métodos** | camelCase | `calcularTotal()`, `obtenerUsuario()` |
| **Variables** | camelCase | `nombreCompleto`, `precioUnitario` |
| **Constantes** | UPPER_SNAKE_CASE | `MAX_INTENTOS`, `URL_BASE` |
| **Paquetes** | minúsculas | `com.empresa.proyecto.servicio` |
| **Enums** | PascalCase (tipo), UPPER_SNAKE_CASE (valores) | `Estado.ACTIVO` |

---

## Estructura de un Proyecto Java Moderno

```
mi-proyecto/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/empresa/proyecto/
│   │   │       ├── MiAplicacion.java
│   │   │       ├── controller/
│   │   │       ├── service/
│   │   │       ├── repository/
│   │   │       ├── model/
│   │   │       └── config/
│   │   └── resources/
│   │       ├── application.yml
│   │       └── static/
│   └── test/
│       ├── java/
│       │   └── com/empresa/proyecto/
│       │       └── service/
│       └── resources/
├── pom.xml (Maven) o build.gradle (Gradle)
├── .gitignore
└── README.md
```

---

## Ejemplo: Programa con Features de Java 21

```java
import java.util.List;

public class DemoJava21 {

    // Record (Java 16+) - clase inmutable concisa
    record Persona(String nombre, int edad) {}

    // Sealed interface (Java 17+)
    sealed interface Saludo permits Formal, Informal {}
    record Formal(String titulo, String apellido) implements Saludo {}
    record Informal(String apodo) implements Saludo {}

    public static void main(String[] args) {
        // var - inferencia de tipos (Java 10+)
        var personas = List.of(
            new Persona("Ana", 28),
            new Persona("Carlos", 35),
            new Persona("Beatriz", 22)
        );

        // Streams + lambdas
        personas.stream()
            .filter(p -> p.edad() >= 25)
            .map(Persona::nombre)
            .forEach(System.out::println);

        // Text blocks (Java 15+)
        var json = """
            {
                "nombre": "Java 21",
                "tipo": "LTS",
                "año": 2023
            }
            """;
        System.out.println(json);

        // Pattern matching for switch (Java 21)
        Saludo saludo = new Formal("Sr.", "García");
        String mensaje = switch (saludo) {
            case Formal(var titulo, var apellido) -> "Buenos días, %s %s".formatted(titulo, apellido);
            case Informal(var apodo) -> "¡Hola, %s!".formatted(apodo);
        };
        System.out.println(mensaje);
    }
}
```

---

## Tipos de Datos Primitivos (Vista Rápida)

| Tipo | Tamaño | Rango | Valor Default |
|------|--------|-------|---------------|
| `byte` | 8 bits | -128 a 127 | 0 |
| `short` | 16 bits | -32,768 a 32,767 | 0 |
| `int` | 32 bits | -2³¹ a 2³¹-1 | 0 |
| `long` | 64 bits | -2⁶³ a 2⁶³-1 | 0L |
| `float` | 32 bits | IEEE 754 | 0.0f |
| `double` | 64 bits | IEEE 754 | 0.0d |
| `char` | 16 bits | Unicode (0 a 65,535) | '\u0000' |
| `boolean` | JVM-dependent | true/false | false |

---

## Errores Comunes del Primer Programa

1. **Nombre del archivo no coincide con la clase pública**: `MiClase.java` debe contener `public class MiClase`
2. **Olvidar el punto y coma**: Java requiere `;` al final de cada sentencia
3. **Main mal declarado**: Debe ser exactamente `public static void main(String[] args)`
4. **Confundir `System.out.println` con `system.out.println`**: Java es case-sensitive
5. **No compilar antes de ejecutar**: `javac` primero, `java` después (o usar `java` directamente con single-file desde Java 11)

---

## Buenas Prácticas

- ✅ Seguir las convenciones de nomenclatura de Java
- ✅ Un archivo `.java` por clase pública
- ✅ Usar paquetes para organizar el código
- ✅ Usar la estructura estándar de Maven/Gradle
- ✅ Siempre incluir el `package` al inicio del archivo
- ❌ No poner todo en el paquete default (sin package)
- ❌ No nombrar clases con minúsculas

---

## Checklist Final

- [ ] Puedo crear, compilar y ejecutar un programa Java
- [ ] Entiendo la estructura del método `main`
- [ ] Conozco las convenciones de nomenclatura
- [ ] Sé usar `javac` y `java` desde la terminal
- [ ] Conozco la estructura estándar de un proyecto Java

---

## Ejercicios Propuestos

1. **Básico**: Crea un programa que reciba tu nombre como argumento y muestre un saludo
2. **Intermedio**: Crea un programa con un Record `Producto(String nombre, double precio)` y muestra una lista filtrada por precio
3. **Avanzado**: Crea un programa que use sealed interfaces, records y pattern matching para modelar un sistema de notificaciones (Email, SMS, Push)

---

## Preguntas Frecuentes

### ¿Puedo tener varias clases en un archivo?
Sí, pero solo una puede ser `public` y debe coincidir con el nombre del archivo. En la práctica, se recomienda una clase por archivo.

### ¿Es obligatorio el método main?
Solo si es el punto de entrada de la aplicación. En Spring Boot, el main está en la clase principal con `@SpringBootApplication`.

### ¿Qué es `String[] args`?
Son los argumentos que se pasan por línea de comandos al ejecutar el programa.

---

## Errores Típicos en Entrevistas

1. **No saber por qué main es static** → Porque se invoca sin crear una instancia de la clase
2. **No conocer la firma exacta del main** → `public static void main(String[] args)`
3. **No saber qué pasa si main no es public** → La JVM no puede encontrar el punto de entrada

---

[← Anterior: Instalación](./03-instalacion-configuracion.md) | [Volver al índice →](./README.md)
