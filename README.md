# Base de Conocimiento - Java/Spring Boot & React/Next.js

Wiki tecnica profesional para preparacion de pruebas tecnicas, entrevistas y desarrollo en empresas de nivel enterprise (Amazon, Mercado Libre, Globant, EPAM, Microsoft, Google, Oracle, IBM, Red Hat).

---

## Roadmap de Aprendizaje

```mermaid
graph LR
    subgraph "Java Backend"
        J1[Java Core] --> J2[POO]
        J2 --> J3[Colecciones/Streams]
        J3 --> J4[Concurrencia]
        J4 --> J5[Spring Framework]
        J5 --> J6[Spring Boot]
        J6 --> J7[REST APIs]
        J7 --> J8[Persistencia/JPA]
        J8 --> J9[Security]
        J9 --> J10[Testing]
        J10 --> J11[Docker/K8s]
        J11 --> J12[Arquitectura]
    end

    subgraph "React Frontend"
        R1[JavaScript ES6+] --> R2[TypeScript]
        R2 --> R3[React Core]
        R3 --> R4[Hooks]
        R4 --> R5[Next.js 15]
        R5 --> R6[State Management]
        R6 --> R7[Data Fetching]
        R7 --> R8[Forms]
        R8 --> R9[Testing]
        R9 --> R10[Performance]
        R10 --> R11[Arquitectura]
    end

    style J6 fill:#6DB33F,color:#fff
    style R5 fill:#000,color:#fff
```

---

## Indice - Java

| # | Seccion | Descripcion |
|---|---------|-------------|
| 01 | [Introduccion](./java/01-introduccion/README.md) | Que es Java, JVM, JDK, JRE, instalacion |
| 02 | [Java Core](./java/02-java/README.md) | Variables, tipos, operadores, control de flujo, funciones |
| 03 | [POO](./java/03-poo/README.md) | Clases, herencia, polimorfismo, interfaces, records, sealed classes |
| 04 | [Colecciones](./java/04-colecciones/README.md) | List, Set, Map, Queue, Comparable, Comparator |
| 05 | [Genericos](./java/05-genericos/README.md) | Clases genericas, wildcards, bounds, type erasure |
| 06 | [Streams](./java/06-streams/README.md) | Creacion, operaciones, collectors, Optional, streams paralelos |
| 07 | [Lambdas](./java/07-lambdas/README.md) | Expresiones lambda, interfaces funcionales, method references |
| 08 | [Concurrencia](./java/08-concurrencia/README.md) | Threads, ExecutorService, CompletableFuture, Virtual Threads |
| 09 | [Maven](./java/09-maven/README.md) | POM, dependencias, lifecycle, plugins, multi-module |
| 10 | [Gradle](./java/10-gradle/README.md) | Build scripts, tareas, plugins, multi-proyecto |
| 11 | [Spring Framework](./java/11-spring/README.md) | IoC, DI, Beans, AOP, scheduling, caching |
| 12 | [Spring Boot](./java/12-springboot/README.md) | Configuracion, starters, auto-configuration, actuator |
| 13 | [REST APIs](./java/13-rest/README.md) | Controllers, validaciones, paginacion, OpenAPI, versionado |
| 14 | [Seguridad](./java/14-seguridad/README.md) | Spring Security, JWT, OAuth2, CORS, CSRF |
| 15 | [Persistencia](./java/15-persistencia/README.md) | JPA, Hibernate, Spring Data, transacciones, optimizacion |
| 16 | [Testing](./java/16-testing/README.md) | JUnit 5, Mockito, TestContainers, MockMvc |
| 17 | [Docker](./java/17-docker/README.md) | Dockerfile, multi-stage, Docker Compose, produccion |
| 18 | [Kubernetes](./java/18-kubernetes/README.md) | Pods, Services, Deployments, ConfigMaps, scaling |
| 19 | [Cloud](./java/19-cloud/README.md) | Spring Cloud, mensajeria, AWS/Azure/GCP |
| 20 | [Patrones](./java/20-patrones/README.md) | GoF creacionales, estructurales, comportamiento, enterprise |
| 21 | [Arquitecturas](./java/21-arquitecturas/README.md) | MVC, Hexagonal, Clean, DDD, CQRS, Microservicios |
| 22 | [Clean Code](./java/22-clean-code/README.md) | SOLID, DRY, KISS, refactoring, code review |
| 23 | [Performance](./java/23-performance/README.md) | JVM, GC, profiling, optimizacion, benchmarking |
| 24 | [DevOps](./java/24-devops/README.md) | CI/CD, Git, monitoring |
| 25 | [Cheatsheets](./java/25-cheatsheets/README.md) | Java, Spring, Maven, Docker, Git, SQL |
| 26 | [Entrevistas](./java/26-entrevistas/README.md) | Junior, Semi Senior, Senior, Staff, Arquitectura |

---

## Indice - React

| # | Seccion | Descripcion |
|---|---------|-------------|
| 01 | [Introduccion](./react/01-introduccion/README.md) | Que es React, entorno, JSX/TSX |
| 02 | [JavaScript](./react/02-javascript/README.md) | ES6+, async/await, arrays, modulos |
| 03 | [TypeScript](./react/03-typescript/README.md) | Tipos, interfaces, generics, utility types |
| 04 | [React Core](./react/04-react/README.md) | Componentes, estado, efectos, context, hooks |
| 05 | [Next.js 15](./react/05-nextjs/README.md) | App Router, Server Components, Server Actions |
| 06 | [Componentes](./react/06-componentes/README.md) | Patrones, renderizado condicional, composicion |
| 07 | [Hooks](./react/07-hooks/README.md) | useState, useEffect, useRef, useMemo, useReducer |
| 08 | [Routing](./react/08-routing/README.md) | React Router, Next.js routing, navegacion |
| 09 | [Data Fetching](./react/09-fetch/README.md) | fetch, axios, TanStack Query, SWR |
| 10 | [State Management](./react/10-state/README.md) | Context, Zustand, Redux Toolkit, Jotai |
| 11 | [Formularios](./react/11-formularios/README.md) | React Hook Form, Zod, Server Actions forms |
| 12 | [Estilos](./react/12-estilos/README.md) | CSS Modules, SCSS, Styled Components, Material UI, Shadcn |
| 13 | [Tailwind](./react/13-tailwind/README.md) | Fundamentos, responsive, dark mode, optimizacion |
| 14 | [Testing](./react/14-testing/README.md) | Vitest, React Testing Library, Playwright, Cypress |
| 15 | [Performance](./react/15-performance/README.md) | Memoizacion, bundle, code splitting, lazy loading |
| 16 | [Arquitectura](./react/16-arquitectura/README.md) | Feature First, Atomic Design, Clean Frontend |
| 17 | [Cheatsheets](./react/17-cheatsheets/README.md) | React, Next.js, TypeScript, State, Tailwind |
| 18 | [Entrevistas](./react/18-entrevistas/README.md) | Junior, Semi Senior, Senior, Staff, por tema |

---

## Arbol de Decision - Arquitectura Backend

```mermaid
graph TD
    Q1{Tamano del equipo?}
    Q1 -->|1-5 devs| Q2{Complejidad del dominio?}
    Q1 -->|5-15 devs| Q3{Necesita escalar independientemente?}
    Q1 -->|15+ devs| R4[Microservicios]

    Q2 -->|Baja| R1[MVC + Capas]
    Q2 -->|Media| R2[Clean Architecture]
    Q2 -->|Alta| R3[Hexagonal + DDD]

    Q3 -->|No| R5[Monolito Modular]
    Q3 -->|Si| R4

    style R1 fill:#4CAF50,color:#fff
    style R2 fill:#2196F3,color:#fff
    style R3 fill:#9C27B0,color:#fff
    style R4 fill:#f44336,color:#fff
    style R5 fill:#FF9800,color:#fff
```

## Arbol de Decision - State Management Frontend

```mermaid
graph TD
    Q1{Estado compartido entre componentes?}
    Q1 -->|No| R1[useState local]
    Q1 -->|Si| Q2{Cuantos componentes lo usan?}

    Q2 -->|2-3 cercanos| R2[Props / Composition]
    Q2 -->|Muchos distantes| Q3{Frecuencia de actualizacion?}

    Q3 -->|Baja - config/theme| R3[Context API]
    Q3 -->|Media| R4[Zustand]
    Q3 -->|Alta - real-time| R5[Zustand o Jotai]

    Q4{Necesitas cache de servidor?}
    Q4 -->|Si| R6[TanStack Query]

    style R1 fill:#4CAF50,color:#fff
    style R4 fill:#FF9800,color:#fff
    style R6 fill:#9C27B0,color:#fff
```

---

## Comandos Rapidos

### Maven

| Comando | Descripcion |
|---------|-------------|
| `mvn clean install` | Limpiar, compilar, testear, empaquetar |
| `mvn spring-boot:run` | Ejecutar aplicacion Spring Boot |
| `mvn test` | Ejecutar tests |
| `mvn dependency:tree` | Ver arbol de dependencias |
| `mvn versions:display-dependency-updates` | Ver actualizaciones disponibles |
| `mvn package -DskipTests` | Empaquetar sin tests |

### Docker

| Comando | Descripcion |
|---------|-------------|
| `docker build -t app .` | Construir imagen |
| `docker run -p 8080:8080 app` | Ejecutar contenedor |
| `docker compose up -d` | Levantar servicios en background |
| `docker compose logs -f` | Ver logs en tiempo real |
| `docker system prune -a` | Limpiar todo no utilizado |

### Git

| Comando | Descripcion |
|---------|-------------|
| `git log --oneline -20` | Ultimos 20 commits |
| `git stash` / `git stash pop` | Guardar/recuperar cambios temporales |
| `git rebase -i HEAD~3` | Reescribir ultimos 3 commits |
| `git cherry-pick <hash>` | Traer commit especifico |
| `git bisect start` | Buscar commit que introdujo bug |

### npm / pnpm

| Comando | Descripcion |
|---------|-------------|
| `pnpm create next-app@latest` | Crear proyecto Next.js |
| `pnpm add <pkg>` | Instalar dependencia |
| `pnpm add -D <pkg>` | Instalar devDependency |
| `pnpm dlx <pkg>` | Ejecutar sin instalar (como npx) |
| `pnpm build` | Build de produccion |
| `pnpm dev` | Servidor de desarrollo |

---

## Links Rapidos

- **Cheatsheets Java:** [Java](./java/25-cheatsheets/01-java-cheatsheet.md) | [Spring](./java/25-cheatsheets/02-spring-cheatsheet.md) | [Docker](./java/25-cheatsheets/04-docker-k8s-cheatsheet.md)
- **Cheatsheets React:** [React](./react/17-cheatsheets/01-react-hooks.md) | [Next.js](./react/17-cheatsheets/02-nextjs.md) | [TypeScript](./react/17-cheatsheets/03-typescript-react.md)
- **Entrevistas:** [Java](./java/26-entrevistas/) | [React](./react/18-entrevistas/)

---

> Actualizado para **Java 21**, **Spring Boot 3.x**, **Next.js 15**, **React 19**
