# 16 - Arquitectura Frontend en React

## Descripción

Módulo dedicado a patrones de arquitectura y organización de código en aplicaciones React y Next.js. Cubre desde la estructura de carpetas hasta la implementación de Clean Architecture en el frontend.

## Contenido del módulo

| # | Archivo | Tema |
|---|---------|------|
| 1 | [01-feature-first.md](./01-feature-first.md) | Organización por features, barrel exports |
| 2 | [02-atomic-design.md](./02-atomic-design.md) | Atoms, molecules, organisms, templates, pages |
| 3 | [03-clean-frontend.md](./03-clean-frontend.md) | Clean Architecture en frontend |
| 4 | [04-estructura-nextjs.md](./04-estructura-nextjs.md) | Estructura recomendada con App Router |

## Principios de arquitectura

```mermaid
graph TD
    A[Buena Arquitectura]
    A --> B[Mantenibilidad]
    A --> C[Escalabilidad]
    A --> D[Testabilidad]
    A --> E[Consistencia]

    B --> B1[Código fácil de entender y modificar]
    C --> C1[Crece sin volverse caótico]
    D --> D1[Cada capa se puede testear aislada]
    E --> E1[Convenciones claras para el equipo]

    style A fill:#3498db,color:#fff
```

## Comparación de enfoques

| Enfoque | Ideal para | Complejidad | Escalabilidad |
|---------|-----------|-------------|---------------|
| Feature-First | Apps medianas-grandes | Media | Alta |
| Atomic Design | Design systems, UI libraries | Media | Media |
| Clean Architecture | Apps enterprise | Alta | Muy alta |
| Next.js App Router | Apps Full-stack | Media | Alta |

## Reglas universales

1. **Colocación** — Pon los archivos donde se usan. Si solo un feature necesita un componente, va dentro de ese feature.
2. **Acoplamiento bajo** — Los módulos no deben saber detalles internos de otros módulos.
3. **Cohesión alta** — Los archivos relacionados van juntos.
4. **Barrel exports controlados** — Expón solo lo público a través de `index.ts`.
5. **Convención sobre configuración** — Establece reglas claras y síguelas.

## Checklist de arquitectura

- [ ] Definir patrón de organización del equipo
- [ ] Documentar convenciones de nombres y estructura
- [ ] Configurar path aliases (`@/`)
- [ ] Establecer reglas de importación (eslint-plugin-boundaries)
- [ ] Separar lógica de negocio de la UI
- [ ] Crear shared/common para código reutilizable
- [ ] Revisar la arquitectura cada 3-6 meses

## Links de referencia

- [Bulletproof React](https://github.com/alan2207/bulletproof-react)
- [Feature-Sliced Design](https://feature-sliced.design/)
- [Atomic Design - Brad Frost](https://bradfrost.com/blog/post/atomic-web-design/)
- [Next.js Project Structure](https://nextjs.org/docs/getting-started/project-structure)

---

> Siguiente: [01-feature-first.md](./01-feature-first.md)
