# 08 - Comparativa de Arquitecturas

## Resumen Visual

```mermaid
graph LR
    subgraph "Complejidad Creciente"
        A[MVC] --> B[Capas]
        B --> C[Hexagonal]
        C --> D[Clean Architecture]
        D --> E[DDD]
        E --> F[CQRS]
        F --> G[Microservicios]
    end

    style A fill:#4CAF50,color:#fff
    style B fill:#4CAF50,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#f44336,color:#fff
    style F fill:#f44336,color:#fff
    style G fill:#f44336,color:#fff
```

## Tabla Comparativa General

| Criterio | MVC | Capas | Hexagonal | Clean Arch | DDD | CQRS | Microservicios |
|----------|:---:|:-----:|:---------:|:----------:|:---:|:----:|:--------------:|
| Complejidad | Baja | Baja | Media | Media-Alta | Alta | Alta | Muy Alta |
| Curva aprendizaje | Facil | Facil | Media | Media | Dificil | Dificil | Dificil |
| Testabilidad | Media | Media | Alta | Muy Alta | Alta | Alta | Alta |
| Escalabilidad | Baja | Baja | Media | Media | Media | Alta | Muy Alta |
| Independencia FW | Baja | Baja | Alta | Muy Alta | Alta | Alta | Alta |
| Tamano equipo | 1-5 | 1-10 | 3-15 | 5-20 | 5-30 | 5-30 | 10-100+ |
| Tiempo setup | Minutos | Horas | Horas | Dias | Dias | Dias | Semanas |

## Cuando Usar Cada Arquitectura

### Decision por Tamano del Proyecto

```mermaid
graph TD
    Q1{Tamano del proyecto?}
    Q1 -->|Pequeno| Q2{API simple?}
    Q1 -->|Mediano| Q3{Dominio complejo?}
    Q1 -->|Grande| Q4{Equipos multiples?}

    Q2 -->|Si| R1[MVC]
    Q2 -->|No| R2[Capas]

    Q3 -->|No| R3[Hexagonal]
    Q3 -->|Si| R4[Clean Architecture + DDD]

    Q4 -->|No| R5[DDD + Hexagonal]
    Q4 -->|Si| R6[Microservicios + DDD + CQRS]

    style R1 fill:#4CAF50,color:#fff
    style R2 fill:#4CAF50,color:#fff
    style R3 fill:#FF9800,color:#fff
    style R4 fill:#FF9800,color:#fff
    style R5 fill:#f44336,color:#fff
    style R6 fill:#f44336,color:#fff
```

### Decision por Caso de Uso

| Caso de Uso | Arquitectura Recomendada | Justificacion |
|-------------|-------------------------|---------------|
| CRUD sencillo, MVP | MVC | Rapido, simple, bien documentado |
| App empresarial tipica | Capas | Separacion suficiente, equipo conoce |
| App que puede cambiar de BD | Hexagonal | Dominio aislado de infraestructura |
| App con logica compleja sin FW | Clean Architecture | Independencia total del framework |
| Dominio de negocio complejo | DDD | Modelado rico del dominio |
| Alta carga de lectura vs escritura | CQRS | Modelos optimizados por operacion |
| Sistema distribuido, multiples equipos | Microservicios | Independencia de despliegue |
| Startup con 1-3 devs | MVC o Capas | No over-engineer |
| Fintech con compliance estricto | DDD + Hexagonal | Dominio puro, auditable |
| E-commerce a escala | Microservicios + CQRS | Escala por componente |

## Comparativa de Estructura de Codigo

### MVC

```
src/
├── controller/
├── service/
├── repository/
└── model/
```

### Capas

```
src/
├── presentation/
│   ├── controller/
│   └── dto/
├── business/
│   ├── service/
│   └── validator/
└── persistence/
    ├── repository/
    └── entity/
```

### Hexagonal

```
src/
├── domain/
│   ├── model/
│   └── port/
│       ├── in/
│       └── out/
├── application/
│   └── service/
└── infrastructure/
    └── adapter/
        ├── in/rest/
        └── out/persistence/
```

### Clean Architecture

```
src/
├── entity/
├── usecase/
│   ├── port/
│   └── dto/
├── adapter/
│   ├── controller/
│   └── gateway/
└── framework/
    ├── config/
    └── persistence/
```

## Comparativa de Dependencias

```mermaid
graph TD
    subgraph "MVC / Capas"
        MC[Controller] --> MS[Service]
        MS --> MR[Repository]
        MR --> MDB[(DB)]
    end

    subgraph "Hexagonal / Clean"
        HC[Adapter IN] --> HP1[Port IN]
        HP1 --> HD[Domain]
        HD --> HP2[Port OUT]
        HP2 --> HA[Adapter OUT]
        HA --> HDB[(DB)]
    end

    style HD fill:#f44336,color:#fff
    style MC fill:#2196F3,color:#fff
```

> En MVC/Capas las dependencias van de arriba a abajo.
> En Hexagonal/Clean las dependencias apuntan hacia el dominio (centro).

## Comparativa de Testing

| Arquitectura | Unit Test | Integration Test | E2E Test |
|-------------|-----------|------------------|----------|
| MVC | Dificil sin Spring | Con `@SpringBootTest` | Con `TestRestTemplate` |
| Capas | Medio, requiere mocks | Con `@DataJpaTest` | Con `MockMvc` |
| Hexagonal | Facil, dominio puro | Solo adaptadores | Con infra real |
| Clean | Muy facil, sin framework | Solo gateways | Minimal |
| DDD | Facil, entidades ricas | Solo repositorios | Bounded context |

### Ejemplo de Test por Arquitectura

```java
// Test en MVC/Capas: Necesita Spring y mocks
@SpringBootTest
class ProductoServiceTest {
    @MockBean
    private ProductoRepository repository; // Requiere mock de Spring
    @Autowired
    private ProductoService service;

    @Test
    void debeCrearProducto() { /* ... */ }
}

// Test en Hexagonal/Clean: Java puro
class PedidoDomainServiceTest {
    private PedidoDomainService service;

    @BeforeEach
    void setUp() {
        // Sin framework - In-memory fakes
        service = new PedidoDomainService(
            new InMemoryPedidoRepository(),
            new FakeNotificacionPort()
        );
    }

    @Test
    void debeCrearPedido() { /* ... */ }
}
```

## Evolucion Tipica de un Proyecto

```mermaid
graph LR
    A[MVP: MVC] -->|Crece| B[v2: Capas]
    B -->|Complejidad| C[v3: Hexagonal]
    C -->|Dominio rico| D[v4: DDD]
    D -->|Escala| E[v5: Microservicios]

    style A fill:#4CAF50,color:#fff
    style B fill:#4CAF50,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#f44336,color:#fff
```

## Costos y Trade-offs

| Arquitectura | Costo Inicial | Costo Mantenimiento | Costo Cambio |
|-------------|:---:|:---:|:---:|
| MVC | Bajo | Crece rapido | Alto |
| Capas | Bajo | Moderado | Medio |
| Hexagonal | Medio | Bajo | Bajo |
| Clean Architecture | Medio-Alto | Bajo | Muy Bajo |
| DDD | Alto | Bajo (si bien modelado) | Bajo |
| CQRS | Alto | Medio | Medio |
| Microservicios | Muy Alto | Alto (infra) | Bajo (por servicio) |

## Anti-patrones a Evitar

| Anti-patron | Descripcion | Solucion |
|-------------|-------------|----------|
| Over-engineering | Microservicios para un CRUD | Empezar simple |
| Big Ball of Mud | Sin estructura clara | Elegir una arquitectura |
| Distributed Monolith | Microservicios acoplados | Verdadera independencia |
| Modelo Anemico | Entidades sin logica | DDD con modelo rico |
| Framework Coupling | Dominio depende de Spring | Hexagonal / Clean |

## Checklist para Elegir Arquitectura

- [ ] Definir tamano y complejidad del proyecto
- [ ] Evaluar tamano y experiencia del equipo
- [ ] Considerar requisitos de escalabilidad
- [ ] Analizar la complejidad del dominio de negocio
- [ ] Evaluar necesidades de testing
- [ ] Considerar costos de infraestructura
- [ ] Planificar la evolucion a futuro
- [ ] No sobre-disenar: YAGNI

## FAQ

**P: Puedo combinar arquitecturas?**
R: Si. Es comun usar DDD dentro de cada microservicio, con hexagonal interna y CQRS para modulos de alta carga.

**P: Debo migrar mi monolito a microservicios?**
R: No necesariamente. Un monolito bien estructurado (modular) puede ser mejor que microservicios mal implementados.

**P: Cual es la mas popular en empresas?**
R: Capas sigue siendo la mas comun. Hexagonal y Clean Architecture estan ganando popularidad. Microservicios en empresas grandes.

**P: Que pasa si elijo mal?**
R: Empieza simple y evoluciona. Es mas facil pasar de MVC a Hexagonal que de Microservicios a Monolito.

## Links

- [Software Architecture Patterns - O'Reilly](https://www.oreilly.com/library/view/software-architecture-patterns/9781491971437/)
- [Fundamentals of Software Architecture](https://www.oreilly.com/library/view/fundamentals-of-software/9781492043447/)
- [The Software Architecture Chronicles](https://herbertograca.com/2017/07/03/the-software-architecture-chronicles/)
