# Instalación y Configuración de Java 21

## Explicación Teórica

Para desarrollar en Java necesitas instalar el **JDK (Java Development Kit)**. Existen múltiples distribuciones, pero las más recomendadas para producción son **Eclipse Temurin** y **Amazon Corretto** (ambas gratuitas).

---

## Métodos de Instalación

### 1. SDKMan (Recomendado para Linux/macOS)

```bash
# Instalar sdkman
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"

# Ver versiones disponibles
sdk list java

# Instalar Java 21 (Eclipse Temurin)
sdk install java 21.0.2-tem

# Cambiar entre versiones
sdk use java 21.0.2-tem
sdk default java 21.0.2-tem

# Verificar
java -version
javac -version
```

### 2. Windows - Descarga Directa

```bash
# Opción 1: Winget (Windows Package Manager)
winget install EclipseAdoptium.Temurin.21.JDK

# Opción 2: Chocolatey
choco install temurin21

# Opción 3: Scoop
scoop bucket add java
scoop install temurin21-jdk
```

### 3. macOS - Homebrew

```bash
brew install --cask temurin@21

# O con sdkman (recomendado)
sdk install java 21.0.2-tem
```

### 4. Linux - Package Manager

```bash
# Ubuntu/Debian
sudo apt install openjdk-21-jdk

# Fedora/RHEL
sudo dnf install java-21-openjdk-devel

# Arch Linux
sudo pacman -S jdk-openjdk
```

---

## Configuración de JAVA_HOME

### Windows

```cmd
REM Configurar variable de entorno
setx JAVA_HOME "C:\Program Files\Eclipse Adoptium\jdk-21.0.2.13-hotspot"
setx PATH "%PATH%;%JAVA_HOME%\bin"
```

### Linux/macOS

```bash
# Agregar a ~/.bashrc o ~/.zshrc
export JAVA_HOME=$HOME/.sdkman/candidates/java/current
export PATH=$JAVA_HOME/bin:$PATH

# Verificar
echo $JAVA_HOME
java -version
```

---

## IDEs Recomendados

| IDE | Tipo | Mejor Para |
|-----|------|-----------|
| **IntelliJ IDEA** | Community (gratis) / Ultimate (pago) | Desarrollo profesional. El más completo |
| **VS Code** | Gratuito + extensiones | Proyectos ligeros, múltiples lenguajes |
| **Eclipse** | Gratuito | Legacy, algunos equipos empresariales |
| **NetBeans** | Gratuito | Educación, proyectos Apache |

### Configuración IntelliJ IDEA

1. Descargar de [jetbrains.com/idea](https://www.jetbrains.com/idea/)
2. **Community Edition** es suficiente para Spring Boot con plugins
3. Configurar JDK: `File > Project Structure > SDK > Add JDK`
4. Plugins recomendados: Lombok, .env files, GitToolBox

### Configuración VS Code

```bash
# Extensiones recomendadas
code --install-extension vscjava.vscode-java-pack
code --install-extension vmware.vscode-spring-boot
code --install-extension vscjava.vscode-spring-initializr
```

---

## Verificación de la Instalación

```bash
# Verificar Java
java -version
# openjdk version "21.0.2" 2024-01-16
# OpenJDK Runtime Environment Temurin-21.0.2+13 (build 21.0.2+13)
# OpenJDK 64-Bit Server VM Temurin-21.0.2+13 (build 21.0.2+13, mixed mode, sharing)

# Verificar compilador
javac -version
# javac 21.0.2

# Verificar JAVA_HOME
echo $JAVA_HOME
# /home/user/.sdkman/candidates/java/21.0.2-tem

# Probar con jshell (REPL)
jshell
jshell> System.out.println("Java 21 funciona!")
jshell> /exit
```

---

## Errores Comunes

1. **JAVA_HOME no configurado**: Maven y Gradle fallan sin esta variable
2. **Múltiples versiones en conflicto**: Usar sdkman para gestionar versiones
3. **PATH apuntando a versión incorrecta**: Verificar con `which java` (Linux/Mac) o `where java` (Windows)
4. **Instalar JRE en vez de JDK**: Siempre instalar el JDK para desarrollo
5. **No reiniciar la terminal** después de configurar variables de entorno

---

## Buenas Prácticas

- ✅ Usar **sdkman** para gestionar múltiples versiones de Java
- ✅ Especificar la versión de Java en el proyecto (`pom.xml` o `build.gradle`)
- ✅ Usar **IntelliJ IDEA** para desarrollo profesional
- ✅ Configurar `JAVA_HOME` y `PATH` correctamente
- ✅ En Docker, usar imágenes oficiales de Eclipse Temurin
- ❌ No instalar Java desde sitios no oficiales
- ❌ No usar Oracle JDK sin verificar la licencia

---

## Checklist Final

- [ ] Java 21 JDK instalado
- [ ] `java -version` muestra la versión correcta
- [ ] `javac -version` funciona
- [ ] `JAVA_HOME` configurado correctamente
- [ ] IDE instalado y configurado con el JDK
- [ ] `jshell` funciona (REPL interactivo)

---

## Links Oficiales

- [Eclipse Temurin Downloads](https://adoptium.net/temurin/releases/)
- [Amazon Corretto Downloads](https://aws.amazon.com/corretto/)
- [SDKMan](https://sdkman.io/)
- [IntelliJ IDEA](https://www.jetbrains.com/idea/)
- [VS Code Java Extension Pack](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)

---

## Ejercicios Propuestos

1. Instala Java 21 usando sdkman (o tu método preferido)
2. Configura `JAVA_HOME` y verifica que funciona
3. Abre `jshell` y ejecuta operaciones básicas
4. Configura IntelliJ IDEA o VS Code con Java 21

---

[← Anterior: JVM, JDK y JRE](./02-jvm-jdk-jre.md) | [Siguiente: Primer Programa →](./04-primer-programa.md)
