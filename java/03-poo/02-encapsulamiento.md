# 02 - Encapsulamiento en Java

## Tabla de contenidos

- [Introduccion](#introduccion)
- [Que es el encapsulamiento](#que-es-el-encapsulamiento)
- [Modificadores de acceso](#modificadores-de-acceso)
- [Getters y Setters](#getters-y-setters)
- [Inmutabilidad](#inmutabilidad)
- [Encapsulamiento en la practica](#encapsulamiento-en-la-practica)
- [Ejemplos empresariales con Spring Boot](#ejemplos-empresariales-con-spring-boot)
- [Comparaciones y tablas](#comparaciones-y-tablas)
- [Errores comunes](#errores-comunes)
- [Buenas practicas](#buenas-practicas)
- [Preguntas frecuentes en entrevistas](#preguntas-frecuentes-en-entrevistas)
- [Ejercicios propuestos](#ejercicios-propuestos)
- [Checklist final](#checklist-final)
- [Enlaces oficiales](#enlaces-oficiales)

---

## Introduccion

El encapsulamiento es uno de los cuatro pilares de la POO. Consiste en **ocultar los detalles internos** de un objeto y exponer solo una interfaz controlada para interactuar con el. Es como el panel de un coche: el conductor usa el volante y los pedales sin necesidad de conocer como funciona el motor internamente.

En Java, el encapsulamiento se logra principalmente mediante los **modificadores de acceso** y la exposicion controlada a traves de **getters y setters** (o metodos de negocio mas significativos).

---

## Que es el encapsulamiento

El encapsulamiento tiene dos dimensiones:

1. **Agrupacion**: agrupar datos (atributos) y comportamiento (metodos) en una unidad (la clase).
2. **Ocultacion de informacion** (information hiding): restringir el acceso directo al estado interno y forzar la interaccion a traves de metodos controlados.

### Por que es importante

- **Protege la integridad de los datos**: se pueden validar valores antes de asignarlos.
- **Reduce el acoplamiento**: los clientes de la clase no dependen de la implementacion interna.
- **Facilita el mantenimiento**: se puede cambiar la implementacion interna sin afectar al codigo externo.
- **Permite la evolucion**: se pueden agregar validaciones, logging, caching, etc., sin romper la API.

```mermaid
flowchart LR
    subgraph "Clase Encapsulada"
        direction TB
        A[Atributos privados]
        B[Logica interna]
        C[Metodos publicos]
    end
    D[Codigo externo] -->|Solo accede a| C
    C -->|Controla acceso a| A
    C -->|Usa| B
```

---

## Modificadores de acceso

Java tiene cuatro niveles de acceso, de mas restrictivo a menos restrictivo:

### 1. `private` - Solo la propia clase

```java
public class CuentaBancaria {
    private double saldo; // Solo accesible dentro de esta clase

    private void registrarMovimiento(String tipo, double monto) {
        // Solo la propia clase puede llamar a este metodo
        System.out.println(tipo + ": " + monto);
    }

    public void depositar(double monto) {
        if (monto <= 0) {
            throw new IllegalArgumentException("El monto debe ser positivo");
        }
        this.saldo += monto;
        registrarMovimiento("DEPOSITO", monto);
    }
}
```

**Cuando usarlo:**
- Atributos de clase (casi siempre).
- Metodos auxiliares internos.
- Detalles de implementacion que no forman parte de la API publica.

### 2. `default` (package-private) - Mismo paquete

No se escribe ninguna palabra clave. Es el acceso por defecto si no especificas nada.

```java
package com.empresa.modelo;

class HelperInterno { // Clase solo visible en el paquete com.empresa.modelo
    void procesar() { // Metodo solo visible en el mismo paquete
        System.out.println("Procesando...");
    }
}
```

**Cuando usarlo:**
- Clases auxiliares que solo se usan dentro de un paquete.
- Colaboracion entre clases del mismo paquete sin exponer al exterior.
- Testing: en el mismo paquete de test se puede acceder sin necesidad de `public`.

### 3. `protected` - Mismo paquete + subclases

```java
package com.empresa.modelo;

public class Entidad {
    protected Long id; // Accesible en subclases y en el mismo paquete

    protected void validar() {
        if (id != null && id < 0) {
            throw new IllegalStateException("ID invalido");
        }
    }
}
```

```java
package com.empresa.modelo.producto;

import com.empresa.modelo.Entidad;

public class Producto extends Entidad {
    private String nombre;

    public void guardar() {
        validar(); // OK: metodo protected accesible desde subclase
        this.id = 1L; // OK: campo protected accesible desde subclase
    }
}
```

**Cuando usarlo:**
- Metodos que las subclases necesitan sobreescribir o invocar.
- Constructores de clases pensadas para ser extendidas.
- **Evitar para campos**: usar metodos protegidos es preferible a exponer campos.

### 4. `public` - Accesible desde cualquier parte

```java
public class ServicioPublico {
    public String obtenerVersion() { // Cualquier clase puede llamarlo
        return "1.0.0";
    }
}
```

**Cuando usarlo:**
- La API publica de la clase (los metodos que los clientes deben usar).
- Clases principales del dominio.
- Constantes que necesitan ser accesibles globalmente.

### Tabla resumen de accesibilidad

| Modificador | Misma clase | Mismo paquete | Subclase (otro paquete) | Cualquier clase |
|-------------|:-----------:|:-------------:|:-----------------------:|:---------------:|
| `private` | SI | NO | NO | NO |
| `default` | SI | SI | NO | NO |
| `protected` | SI | SI | SI | NO |
| `public` | SI | SI | SI | SI |

### Donde se pueden aplicar

| Modificador | Clases top-level | Clases internas | Campos | Metodos | Constructores |
|-------------|:----------------:|:---------------:|:------:|:-------:|:-------------:|
| `private` | NO | SI | SI | SI | SI |
| `default` | SI | SI | SI | SI | SI |
| `protected` | NO | SI | SI | SI | SI |
| `public` | SI | SI | SI | SI | SI |

---

## Getters y Setters

### Que son

Son metodos que controlan el acceso a los atributos privados:

- **Getter**: metodo que retorna el valor de un atributo. Convencion: `getTipo()` o `isTipo()` para booleanos.
- **Setter**: metodo que asigna un nuevo valor a un atributo. Convencion: `setTipo(valor)`.

### Ejemplo basico

```java
public class Empleado {
    private String nombre;
    private double salario;
    private boolean activo;

    // Getter para String
    public String getNombre() {
        return nombre;
    }

    // Setter con validacion
    public void setNombre(String nombre) {
        if (nombre == null || nombre.isBlank()) {
            throw new IllegalArgumentException("El nombre no puede estar vacio");
        }
        if (nombre.length() > 100) {
            throw new IllegalArgumentException("El nombre no puede exceder 100 caracteres");
        }
        this.nombre = nombre.trim();
    }

    public double getSalario() {
        return salario;
    }

    public void setSalario(double salario) {
        if (salario < 0) {
            throw new IllegalArgumentException("El salario no puede ser negativo");
        }
        this.salario = salario;
    }

    // Para booleanos se usa "is" en lugar de "get"
    public boolean isActivo() {
        return activo;
    }

    public void setActivo(boolean activo) {
        this.activo = activo;
    }
}
```

### Getters con logica de transformacion

Los getters no tienen por que devolver el campo tal cual. Pueden transformar o calcular valores:

```java
public class Producto {
    private double precioBase;
    private double porcentajeImpuesto;

    public double getPrecioBase() {
        return precioBase;
    }

    // Getter calculado: no corresponde a un campo directo
    public double getPrecioConImpuesto() {
        return precioBase * (1 + porcentajeImpuesto / 100);
    }

    // Getter que formatea
    public String getPrecioFormateado() {
        return String.format("$%.2f", getPrecioConImpuesto());
    }
}
```

### Cuando NO usar getters/setters

No todas las clases necesitan getters y setters para todos los campos. Antes de agregar un setter, preguntate:

1. **Realmente necesita cambiar despues de la creacion?** Si no, hazlo `final` y no pongas setter.
2. **El getter expone un detalle de implementacion?** Si es asi, reconsidera.
3. **Seria mejor un metodo de negocio?** En lugar de `setSaldo()`, usa `depositar()` y `retirar()`.

```java
// MAL: exponer setter directo para el saldo
public class CuentaMal {
    private double saldo;

    public void setSaldo(double saldo) {
        this.saldo = saldo; // Cualquiera puede poner cualquier valor
    }
}

// BIEN: metodos de negocio con validacion
public class CuentaBien {
    private double saldo;

    public double getSaldo() {
        return saldo;
    }

    // No hay setSaldo(). El saldo solo cambia via operaciones de negocio
    public void depositar(double monto) {
        if (monto <= 0) throw new IllegalArgumentException("Monto debe ser positivo");
        this.saldo += monto;
    }

    public void retirar(double monto) {
        if (monto <= 0) throw new IllegalArgumentException("Monto debe ser positivo");
        if (monto > saldo) throw new IllegalStateException("Saldo insuficiente");
        this.saldo -= monto;
    }
}
```

---

## Inmutabilidad

Un objeto **inmutable** es aquel cuyo estado no puede cambiar despues de la creacion. Es la forma mas fuerte de encapsulamiento.

### Como crear una clase inmutable

```java
// Clase inmutable: todos los campos son final y no hay setters
public final class Coordenada {      // 1. Clase final (no extensible)
    private final double latitud;     // 2. Campos private final
    private final double longitud;

    public Coordenada(double latitud, double longitud) {  // 3. Constructor que inicializa todo
        if (latitud < -90 || latitud > 90) {
            throw new IllegalArgumentException("Latitud invalida");
        }
        if (longitud < -180 || longitud > 180) {
            throw new IllegalArgumentException("Longitud invalida");
        }
        this.latitud = latitud;
        this.longitud = longitud;
    }

    public double getLatitud() { return latitud; }    // 4. Solo getters, no setters
    public double getLongitud() { return longitud; }

    // 5. Si necesitas "modificar", retorna una nueva instancia
    public Coordenada conLatitud(double nuevaLatitud) {
        return new Coordenada(nuevaLatitud, this.longitud);
    }

    @Override
    public String toString() {
        return "(%f, %f)".formatted(latitud, longitud);
    }
}
```

### Reglas de inmutabilidad

1. Declarar la clase como `final` (o usar sealed).
2. Hacer todos los campos `private final`.
3. No proporcionar setters.
4. Inicializar todos los campos en el constructor.
5. Para campos mutables (listas, mapas, fechas), hacer **copias defensivas**.

### Copias defensivas

```java
public final class Pedido {
    private final String id;
    private final List<String> items;

    public Pedido(String id, List<String> items) {
        this.id = id;
        // Copia defensiva: evitar que el caller modifique la lista original
        this.items = List.copyOf(items); // Lista inmutable
    }

    public List<String> getItems() {
        // Retornar copia inmutable
        return items; // Ya es inmutable por List.copyOf()
    }
}
```

### Ventajas de la inmutabilidad

| Ventaja | Descripcion |
|---------|-------------|
| Thread-safe | No requiere sincronizacion |
| Cacheable | Se puede compartir sin riesgo |
| Predecible | El estado no cambia inesperadamente |
| HashMap-friendly | Seguro como clave de mapas |
| Sin efectos laterales | Mas facil de razonar y testear |

---

## Encapsulamiento en la practica

### Patron Tell, Don't Ask

En lugar de "preguntar" por el estado de un objeto y tomar decisiones fuera, "dile" al objeto que haga algo:

```java
// MAL: Ask (preguntar y decidir fuera)
if (empleado.getSalario() > 50000 && empleado.getAntiguedad() > 5) {
    double bono = empleado.getSalario() * 0.10;
    empleado.setSalario(empleado.getSalario() + bono);
}

// BIEN: Tell (decirle al objeto que actue)
empleado.aplicarBonoSiCorresponde(); // La logica esta DENTRO de la clase
```

```java
public class Empleado {
    private double salario;
    private int antiguedad;

    public void aplicarBonoSiCorresponde() {
        if (salario > 50000 && antiguedad > 5) {
            this.salario *= 1.10;
        }
    }
}
```

### Ley de Demeter

"Solo habla con tus amigos inmediatos". Evita cadenas de llamadas como:

```java
// MAL: violacion de la Ley de Demeter
String ciudad = pedido.getCliente().getDireccion().getCiudad();

// BIEN: el pedido expone lo necesario directamente
String ciudad = pedido.getCiudadEntrega();
```

```java
public class Pedido {
    private Cliente cliente;

    // Metodo delegado que cumple la Ley de Demeter
    public String getCiudadEntrega() {
        return cliente.getCiudadDireccion();
    }
}
```

---

## Ejemplos empresariales con Spring Boot

### DTO con validacion (encapsulamiento de datos de entrada)

```java
public class CrearUsuarioDTO {
    @NotBlank(message = "El nombre es obligatorio")
    @Size(max = 100, message = "El nombre no puede exceder 100 caracteres")
    private String nombre;

    @Email(message = "Email no valido")
    @NotBlank(message = "El email es obligatorio")
    private String email;

    @Size(min = 8, message = "La contrasena debe tener al menos 8 caracteres")
    private String contrasena;

    // Constructor, getters (sin setters para inmutabilidad del DTO)
    public CrearUsuarioDTO(String nombre, String email, String contrasena) {
        this.nombre = nombre;
        this.email = email;
        this.contrasena = contrasena;
    }

    public String getNombre() { return nombre; }
    public String getEmail() { return email; }
    public String getContrasena() { return contrasena; }
}
```

### Entidad con encapsulamiento fuerte

```java
@Entity
@Table(name = "cuentas_bancarias")
public class CuentaBancaria {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String numeroCuenta;

    @Column(nullable = false)
    private BigDecimal saldo;

    @Column(nullable = false)
    @Enumerated(EnumType.STRING)
    private EstadoCuenta estado;

    @OneToMany(mappedBy = "cuenta", cascade = CascadeType.ALL)
    private List<Movimiento> movimientos = new ArrayList<>();

    protected CuentaBancaria() {} // JPA

    public CuentaBancaria(String numeroCuenta, BigDecimal saldoInicial) {
        this.numeroCuenta = numeroCuenta;
        this.saldo = saldoInicial;
        this.estado = EstadoCuenta.ACTIVA;
    }

    // NO hay setSaldo() - solo operaciones de negocio
    public void depositar(BigDecimal monto) {
        validarCuentaActiva();
        validarMontoPositivo(monto);
        this.saldo = this.saldo.add(monto);
        movimientos.add(new Movimiento(this, TipoMovimiento.DEPOSITO, monto));
    }

    public void retirar(BigDecimal monto) {
        validarCuentaActiva();
        validarMontoPositivo(monto);
        if (saldo.compareTo(monto) < 0) {
            throw new SaldoInsuficienteException(numeroCuenta, saldo, monto);
        }
        this.saldo = this.saldo.subtract(monto);
        movimientos.add(new Movimiento(this, TipoMovimiento.RETIRO, monto));
    }

    public void bloquear() {
        this.estado = EstadoCuenta.BLOQUEADA;
    }

    // Getters (sin setters directos para campos criticos)
    public Long getId() { return id; }
    public String getNumeroCuenta() { return numeroCuenta; }
    public BigDecimal getSaldo() { return saldo; }
    public EstadoCuenta getEstado() { return estado; }

    public List<Movimiento> getMovimientos() {
        return Collections.unmodifiableList(movimientos); // Copia defensiva
    }

    // Metodos privados de validacion
    private void validarCuentaActiva() {
        if (estado != EstadoCuenta.ACTIVA) {
            throw new CuentaInactivaException(numeroCuenta);
        }
    }

    private void validarMontoPositivo(BigDecimal monto) {
        if (monto == null || monto.compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("El monto debe ser positivo");
        }
    }
}
```

### Servicio con encapsulamiento de logica

```java
@Service
@Transactional
public class TransferenciaService {

    private final CuentaRepository cuentaRepository;
    private final NotificacionService notificacionService;

    public TransferenciaService(CuentaRepository cuentaRepository,
                                 NotificacionService notificacionService) {
        this.cuentaRepository = cuentaRepository;
        this.notificacionService = notificacionService;
    }

    // La logica de transferencia esta encapsulada en este servicio
    public void transferir(String cuentaOrigen, String cuentaDestino, BigDecimal monto) {
        CuentaBancaria origen = cuentaRepository.findByNumeroCuenta(cuentaOrigen)
            .orElseThrow(() -> new CuentaNoEncontradaException(cuentaOrigen));
        CuentaBancaria destino = cuentaRepository.findByNumeroCuenta(cuentaDestino)
            .orElseThrow(() -> new CuentaNoEncontradaException(cuentaDestino));

        // La logica de retiro y deposito esta encapsulada en la entidad
        origen.retirar(monto);
        destino.depositar(monto);

        cuentaRepository.save(origen);
        cuentaRepository.save(destino);

        notificacionService.notificarTransferencia(origen, destino, monto);
    }
}
```

---

## Comparaciones y tablas

### Niveles de encapsulamiento

| Nivel | Descripcion | Ejemplo |
|-------|-------------|---------|
| Sin encapsulamiento | Campos publicos sin control | `public double saldo;` |
| Encapsulamiento basico | Campos privados + getters/setters | `private double saldo;` + `getSaldo()`/`setSaldo()` |
| Encapsulamiento fuerte | Campos privados + metodos de negocio | `depositar()`, `retirar()` sin `setSaldo()` |
| Inmutabilidad | Campos `private final`, sin setters | `record`, clase `final` con campos `final` |

### Getter/Setter vs Metodo de negocio

| Aspecto | Getter/Setter | Metodo de negocio |
|---------|---------------|-------------------|
| Granularidad | Un campo | Puede afectar varios campos |
| Validacion | Opcional | Siempre incluida |
| Semantica | Tecnica (get/set) | De dominio (depositar, activar) |
| Acoplamiento | Alto (expone estructura) | Bajo (expone comportamiento) |
| Cuando usar | DTOs, configuraciones | Entidades de dominio |

---

## Errores comunes

### 1. Campos publicos

```java
// MAL: sin encapsulamiento
public class Punto {
    public double x; // Cualquiera puede asignar cualquier valor
    public double y;
}

// BIEN: campos privados con control
public class Punto {
    private double x;
    private double y;

    public Punto(double x, double y) {
        this.x = x;
        this.y = y;
    }

    public double getX() { return x; }
    public double getY() { return y; }
}
```

### 2. Getters que exponen referencias mutables

```java
// MAL: el getter devuelve la referencia interna
public class Equipo {
    private List<String> miembros = new ArrayList<>();

    public List<String> getMiembros() {
        return miembros; // Peligro: el caller puede modificar la lista interna
    }
}

// Uso inseguro:
equipo.getMiembros().clear(); // Borro todos los miembros directamente

// BIEN: retornar copia inmutable
public List<String> getMiembros() {
    return Collections.unmodifiableList(miembros);
}
```

### 3. Setters sin validacion

```java
// MAL
public void setEdad(int edad) {
    this.edad = edad; // Acepta -5, 500, etc.
}

// BIEN
public void setEdad(int edad) {
    if (edad < 0 || edad > 150) {
        throw new IllegalArgumentException("Edad invalida: " + edad);
    }
    this.edad = edad;
}
```

### 4. Usar protected en campos en lugar de metodos

```java
// MAL: campo protected expuesto
public class Base {
    protected List<String> datos = new ArrayList<>(); // Subclases acceden directamente
}

// BIEN: metodo protected para control
public class Base {
    private List<String> datos = new ArrayList<>();

    protected void agregarDato(String dato) {
        if (dato != null && !dato.isBlank()) {
            datos.add(dato);
        }
    }

    protected List<String> getDatos() {
        return Collections.unmodifiableList(datos);
    }
}
```

### 5. Generar getters/setters para todo automaticamente

Usar la generacion automatica del IDE para **todos** los campos sin pensar viola el principio de encapsulamiento. Solo genera los que realmente necesitas.

---

## Buenas practicas

1. **Empezar con `private`**: haz todo privado y abre el acceso solo cuando sea necesario.
2. **Preferir inmutabilidad**: usa `final` en campos que no cambien. Considera `record` para DTOs.
3. **Validar en setters y constructores**: nunca aceptes datos invalidos silenciosamente.
4. **Usar metodos de negocio sobre getters/setters**: `activar()` es mejor que `setActivo(true)`.
5. **Copias defensivas**: protege colecciones y objetos mutables.
6. **Ley de Demeter**: no encadenes multiples getters (`a.getB().getC().getD()`).
7. **No usar `default` (package-private) por accidente**: si quieres `public`, escribelo explicitamente.
8. **Documentar la API publica**: los metodos publicos y protegidos deben tener Javadoc.
9. **Separar la interfaz de la implementacion**: la API publica no debe revelar como se almacenan los datos.
10. **Considerar `record`** (Java 16+) para clases que son simples contenedores de datos inmutables.

---

## Preguntas frecuentes en entrevistas

### 1. "Cual es la diferencia entre `default` y `protected`?"

`default` (package-private) permite acceso solo dentro del mismo paquete. `protected` permite acceso en el mismo paquete **y ademas** en subclases de otros paquetes. Erroneamente muchos creen que `protected` es "mas restrictivo" que `default`, pero es al reves.

### 2. "Por que los campos deben ser `private`?"

Para proteger la integridad de los datos, permitir validacion, facilitar el mantenimiento y reducir el acoplamiento. Si un campo es publico, cualquier parte del codigo puede modificarlo sin control.

### 3. "Encapsulamiento y abstraccion son lo mismo?"

No. El encapsulamiento se enfoca en **ocultar los detalles internos** y proteger el estado. La abstraccion se enfoca en **simplificar la complejidad** mostrando solo lo relevante. Estan relacionados pero son conceptos distintos.

### 4. "Se puede acceder a un miembro `private` desde otra instancia de la misma clase?"

Si. `private` restringe a nivel de **clase**, no de **instancia**. Una instancia puede acceder a los campos privados de otra instancia de la misma clase:

```java
public class Punto {
    private double x, y;

    public double distanciaA(Punto otro) {
        // Accedemos a otro.x y otro.y directamente (misma clase)
        return Math.sqrt(Math.pow(this.x - otro.x, 2) + Math.pow(this.y - otro.y, 2));
    }
}
```

### 5. "Que es una clase POJO vs un Java Bean?"

| Aspecto | POJO | Java Bean |
|---------|------|-----------|
| Campos | Cualquiera | Privados |
| Getters/Setters | Opcionales | Obligatorios (convencion get/set/is) |
| Constructor | Cualquiera | Debe tener constructor sin argumentos |
| Serializable | Opcional | Debe implementar `Serializable` |
| Restricciones | Ninguna | Sigue la especificacion JavaBeans |

### 6. "Se puede usar reflexion para acceder a campos privados?"

Si, usando `Field.setAccessible(true)` se puede romper el encapsulamiento en tiempo de ejecucion. Por eso los frameworks como Hibernate y Spring pueden inyectar valores en campos privados. Sin embargo, esto no es una buena practica en codigo de aplicacion y en Java 9+ el sistema de modulos puede restringir este acceso.

---

## Ejercicios propuestos

### Nivel basico

1. **Clase Persona**: Crea una clase con campos `nombre`, `edad` y `email` privados. Agrega getters para todos y setters con validacion (edad entre 0 y 150, email con formato valido, nombre no vacio).

2. **Clase Rectangulo inmutable**: Crea una clase inmutable con `ancho` y `alto`. Agrega metodos `getArea()` y `getPerimetro()` calculados. Agrega un metodo `escalar(double factor)` que retorne un nuevo `Rectangulo`.

### Nivel intermedio

3. **Cuenta bancaria**: Implementa una clase `CuentaAhorro` con saldo, tasa de interes y titular. No permitas acceso directo al saldo. Implementa `depositar()`, `retirar()`, `calcularInteres()`, `getEstadoCuenta()`.

4. **Carrito de compras**: Crea una clase `CarritoCompras` que encapsule una lista de items. No expongas la lista directamente. Ofrece `agregarItem()`, `removerItem()`, `getTotal()`, `getItems()` (inmutable).

### Nivel avanzado

5. **Patron Builder inmutable**: Crea una clase `Configuracion` inmutable con 8+ campos opcionales. Usa el patron Builder (clase interna) para construirla. Asegurate de que la instancia resultante sea inmutable.

6. **Refactorizacion**: Toma una clase con todos los campos publicos y multiples setters sin validacion. Refactoriza aplicando encapsulamiento fuerte con metodos de negocio, validaciones, copias defensivas e inmutabilidad donde sea posible.

---

## Checklist final

- [ ] Todos mis campos son `private` (o `private final`)
- [ ] Solo expongo getters/setters cuando son realmente necesarios
- [ ] Mis setters validan los datos de entrada
- [ ] Uso metodos de negocio en lugar de setters para operaciones complejas
- [ ] Hago copias defensivas de colecciones y objetos mutables
- [ ] Conozco la diferencia entre los cuatro modificadores de acceso
- [ ] Prefiero inmutabilidad cuando es posible
- [ ] No encadeno multiples getters (Ley de Demeter)
- [ ] Entiendo que `private` es a nivel de clase, no de instancia

---

## Enlaces oficiales

- [Controlling Access to Members - Oracle Tutorial](https://docs.oracle.com/javase/tutorial/java/javaOO/accesscontrol.html)
- [Java Language Specification - Access Control](https://docs.oracle.com/javase/specs/jls/se21/html/jls-6.html#jls-6.6)
- [Effective Java, Item 15: Minimize the accessibility of classes and members](https://www.oreilly.com/library/view/effective-java/9780134686097/)
- [Effective Java, Item 16: In public classes, use accessor methods, not public fields](https://www.oreilly.com/library/view/effective-java/9780134686097/)
- [Effective Java, Item 17: Minimize mutability](https://www.oreilly.com/library/view/effective-java/9780134686097/)
