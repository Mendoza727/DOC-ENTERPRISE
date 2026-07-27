# 05 - Guia de Code Review

## Que es un Code Review?

Un code review es la practica de revisar sistematicamente el codigo de un companero
antes de integrarlo a la rama principal. Es una de las practicas mas efectivas para
mejorar la calidad del codigo, compartir conocimiento y prevenir bugs.

## Objetivos del Code Review

```mermaid
graph TD
    A[Code Review] --> B[Encontrar Bugs]
    A --> C[Mejorar Calidad]
    A --> D[Compartir Conocimiento]
    A --> E[Consistencia]
    A --> F[Mentoring]

    style A fill:#2196F3,color:#fff
    style B fill:#f44336,color:#fff
    style C fill:#4CAF50,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#9C27B0,color:#fff
    style F fill:#795548,color:#fff
```

## Checklist del Revisor

### Funcionalidad

- [ ] El codigo hace lo que describe el ticket/PR?
- [ ] Los edge cases estan cubiertos?
- [ ] Hay validaciones de entrada adecuadas?
- [ ] El manejo de errores es correcto?
- [ ] Funciona con datos nulos, vacios, o limites?

### Diseno y Arquitectura

- [ ] Sigue los patrones del proyecto?
- [ ] Las clases tienen responsabilidad unica (SRP)?
- [ ] Las dependencias van en la direccion correcta?
- [ ] Hay acoplamiento innecesario entre modulos?
- [ ] Se pueden reutilizar componentes existentes?

### Codigo Limpio

- [ ] Los nombres son descriptivos y consistentes?
- [ ] Las funciones son pequenas y hacen una cosa?
- [ ] Hay codigo duplicado?
- [ ] Hay codigo muerto o comentado?
- [ ] Se usan constantes en lugar de "magic numbers"?

### Java 21 y Spring Boot 3.x

- [ ] Se usan Records donde aplica?
- [ ] Se usa Pattern Matching donde simplifica?
- [ ] Se usan Sealed Classes para jerarquias cerradas?
- [ ] Las anotaciones son de Jakarta (no javax)?
- [ ] Se usa Optional correctamente (no como parametro)?
- [ ] Se usan Text Blocks para strings multilinea?

### Testing

- [ ] Hay tests unitarios para la logica nueva?
- [ ] Los tests cubren los casos limite?
- [ ] Los tests son legibles y descriptivos?
- [ ] Se usan mocks apropiadamente?
- [ ] Los tests de integracion son necesarios y estan presentes?

### Seguridad

- [ ] No hay secrets o credenciales en el codigo?
- [ ] Se validan los inputs del usuario?
- [ ] Se previene SQL injection (parametros preparados)?
- [ ] Se previene XSS si aplica?
- [ ] Los endpoints estan protegidos con autorizacion?

### Performance

- [ ] Las queries son eficientes (indices, paginacion)?
- [ ] No hay N+1 queries en JPA?
- [ ] Se usa cache donde aplica?
- [ ] Los streams no procesan colecciones enormes en memoria?

---

## Como Dar Feedback Constructivo

### Tono y Comunicacion

| Malo | Bueno |
|------|-------|
| "Esto esta mal" | "Consideras usar X en lugar de Y? Porque..." |
| "No hagas eso" | "He visto que Z funciona mejor aqui porque..." |
| "Esto es horrible" | "Podriamos simplificar esto extrayendo un metodo?" |
| "Siempre haces esto mal" | "En este caso especifico, seria mejor..." |
| Sin explicacion | Con contexto y razon |

### Tipos de Comentarios

```markdown
# Prefijos para comentarios de review

[MUST]    - Obligatorio corregir antes de merge
[SHOULD]  - Fuertemente recomendado
[NIT]     - Mejora menor, no bloquea el merge
[Q]       - Pregunta para entender la decision
[PRAISE]  - Algo bien hecho, reconocimiento
[FYI]     - Informativo, para conocimiento futuro
```

### Ejemplos de Comentarios Buenos

```java
// Ejemplo de codigo a revisar:
public ResponseEntity<?> getUser(@PathVariable String id) {
    User user = repo.findById(Long.parseLong(id)).orElse(null);
    if (user == null) return ResponseEntity.notFound().build();
    return ResponseEntity.ok(user);
}

// ---- COMENTARIOS DEL REVISOR ----

// [MUST] El parseo de Long puede lanzar NumberFormatException si id no es numerico.
// Sugerencia: usar @PathVariable Long id directamente, Spring maneja la conversion.

// [SHOULD] Evitar retornar la entidad JPA directamente - expone estructura interna.
// Sugerencia: usar un DTO/Record como UserResponse.

// [NIT] El metodo retorna ResponseEntity<?> (wildcard). Seria mas expresivo
// usar ResponseEntity<UserResponse> para documentar el tipo de retorno.

// Codigo sugerido:
// @GetMapping("/{id}")
// public ResponseEntity<UserResponse> getUser(@PathVariable Long id) {
//     return service.findById(id)
//         .map(UserResponse::from)
//         .map(ResponseEntity::ok)
//         .orElse(ResponseEntity.notFound().build());
// }
```

---

## Patrones Comunes a Detectar en Reviews

### 1. Controller con Logica de Negocio

```java
// RED FLAG: Logica de negocio en el controller
@PostMapping("/pedidos")
public ResponseEntity<?> crear(@RequestBody PedidoDTO dto) {
    // Todo esto deberia estar en un Service
    Producto prod = productoRepo.findById(dto.productoId()).orElseThrow();
    if (prod.getStock() < dto.cantidad()) {
        return ResponseEntity.badRequest().body("Sin stock");
    }
    prod.setStock(prod.getStock() - dto.cantidad());
    productoRepo.save(prod);

    Pedido pedido = new Pedido();
    pedido.setProducto(prod);
    pedido.setTotal(prod.getPrecio().multiply(BigDecimal.valueOf(dto.cantidad())));
    pedidoRepo.save(pedido);

    emailService.enviar(/* ... */);
    return ResponseEntity.ok(pedido);
}

// COMENTARIO DE REVIEW:
// [MUST] La logica de negocio (validacion de stock, calculo de total,
// actualizacion de inventario, notificacion) debe estar en PedidoService.
// El controller solo debe recibir la request y delegar.
```

### 2. N+1 Query en JPA

```java
// RED FLAG: N+1 queries
@GetMapping("/pedidos")
public List<PedidoDTO> listar() {
    List<Pedido> pedidos = pedidoRepo.findAll(); // 1 query
    return pedidos.stream()
        .map(p -> new PedidoDTO(
            p.getId(),
            p.getCliente().getNombre(), // N queries adicionales (lazy loading)
            p.getTotal()
        ))
        .toList();
}

// COMENTARIO DE REVIEW:
// [MUST] Esto genera N+1 queries. Cada p.getCliente() ejecuta un SELECT.
// Solucion: usar @EntityGraph o JOIN FETCH en el repositorio.
//
// @Query("SELECT p FROM Pedido p JOIN FETCH p.cliente")
// List<Pedido> findAllConCliente();
```

### 3. Manejo Incorrecto de Optional

```java
// RED FLAGS con Optional
Optional<Usuario> opt = repo.findById(id);
if (opt.isPresent()) {           // Anti-patron: usar isPresent + get
    return opt.get();
}

Optional<String> nombre = null;  // NUNCA asignar null a un Optional

public void procesar(Optional<String> param) {} // NUNCA como parametro

// COMENTARIO DE REVIEW:
// [MUST] Usar Optional de forma idiomatica:
// return repo.findById(id)
//     .orElseThrow(() -> new NotFoundException(id));
```

---

## Proceso de Code Review

```mermaid
sequenceDiagram
    participant A as Autor
    participant R as Revisor
    participant CI as CI/CD

    A->>A: Escribir codigo + tests
    A->>CI: Push & crear PR
    CI->>CI: Build + Tests + Lint
    CI-->>A: Resultado CI

    A->>R: Solicitar review
    R->>R: Revisar codigo
    R-->>A: Comentarios

    alt Cambios necesarios
        A->>A: Aplicar cambios
        A->>CI: Push cambios
        A->>R: Re-solicitar review
        R-->>A: Aprobar
    else Todo bien
        R-->>A: Aprobar
    end

    A->>A: Merge a main
```

## Metricas de Code Review

| Metrica | Objetivo | Alerta |
|---------|----------|--------|
| Tiempo de primera revision | < 4 horas | > 24 horas |
| Tamano del PR | < 400 lineas | > 1000 lineas |
| Numero de rondas de review | 1-2 | > 4 |
| Comentarios por PR | 3-10 | > 30 |
| Tiempo total de review | < 1 dia | > 3 dias |

## Tamano Ideal de un PR

| Tamano | Lineas | Calidad del Review | Tiempo |
|--------|--------|-------------------|--------|
| XS | < 50 | Excelente | 5-10 min |
| S | 50-200 | Muy buena | 15-30 min |
| M | 200-400 | Buena | 30-60 min |
| L | 400-800 | Regular | 1-2 horas |
| XL | > 800 | Mala (dividir) | > 2 horas |

> **Regla**: Si un PR tiene mas de 400 lineas, probablemente deberia dividirse.

## Automatizar lo Automatizable

```yaml
# Herramientas que reducen la carga del reviewer

# SonarQube (quality gate)
sonar:
  qualitygate:
    conditions:
      - metric: coverage
        operator: LESS_THAN
        error: 80
      - metric: duplicated_lines_density
        operator: GREATER_THAN
        error: 3

# Checkstyle (estilo de codigo)
# SpotBugs (bugs potenciales)
# ArchUnit (reglas de arquitectura)
```

```java
// ArchUnit: tests que verifican reglas de arquitectura automaticamente
@AnalyzeClasses(packages = "com.example")
class ArchitectureTests {

    @ArchTest
    static final ArchRule controllerNoAccedeRepository =
        noClasses()
            .that().resideInAPackage("..controller..")
            .should().accessClassesThat().resideInAPackage("..repository..")
            .because("Controllers deben usar Services, no Repositories directamente");

    @ArchTest
    static final ArchRule serviciosNoAccedenControllers =
        noClasses()
            .that().resideInAPackage("..service..")
            .should().accessClassesThat().resideInAPackage("..controller..");

    @ArchTest
    static final ArchRule entidadesNoDependendeSpring =
        noClasses()
            .that().resideInAPackage("..domain.model..")
            .should().dependOnClassesThat()
            .resideInAPackage("org.springframework..");
}
```

## Errores Comunes en Code Reviews

1. **Revisar solo el "happy path"** - Siempre pensar en errores y edge cases
2. **Bikeshedding** - Debatir horas sobre estilo y segundos sobre logica
3. **No revisar los tests** - Los tests son tan importantes como el codigo
4. **Reviews demasiado grandes** - Pedir que se divida el PR
5. **No dar feedback positivo** - Reconocer el buen trabajo motiva

## FAQ

**P: Cuantos reviewers deberia tener un PR?**
R: Minimo 1, idealmente 2 para cambios criticos. Mas de 3 raramente agrega valor.

**P: El reviewer debe ejecutar el codigo localmente?**
R: Para la mayoria de cambios, no. El CI deberia encargarse. Para cambios de UI o complejos, si.

**P: Que hacer si no estoy de acuerdo con un comentario del reviewer?**
R: Discutirlo profesionalmente en el PR. Si no se resuelve, escalar a un tercero o tech lead.

## Ejercicios

1. Hacer un code review de un PR abierto y documentar los hallazgos
2. Crear un checklist personalizado para tu equipo
3. Configurar ArchUnit con reglas de arquitectura del proyecto
4. Implementar un pre-commit hook con checkstyle

## Links

- [Google Engineering Practices - Code Review](https://google.github.io/eng-practices/review/)
- [How to Do Code Reviews - Michaela Greiler](https://www.michaelagreiler.com/code-reviews/)
- [ArchUnit](https://www.archunit.org/)
