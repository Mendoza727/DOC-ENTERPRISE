# 14 - Testing en React

## Descripción

Módulo dedicado a las estrategias, herramientas y patrones de testing en aplicaciones React modernas con TypeScript.

## Contenido del módulo

| # | Archivo | Tema |
|---|---------|------|
| 1 | [01-vitest-jest.md](./01-vitest-jest.md) | Configuración de Vitest/Jest, describe, mocking, coverage |
| 2 | [02-react-testing-library.md](./02-react-testing-library.md) | render, screen, queries, fireEvent, userEvent |
| 3 | [03-playwright-cypress.md](./03-playwright-cypress.md) | Testing E2E con Playwright y Cypress |
| 4 | [04-patrones-testing.md](./04-patrones-testing.md) | MSW, testing de hooks, stores y Next.js |

## Pirámide de Testing

```mermaid
graph TB
    E2E["E2E Tests<br/>(Playwright / Cypress)"]
    INT["Integration Tests<br/>(React Testing Library)"]
    UNIT["Unit Tests<br/>(Vitest / Jest)"]
    STATIC["Static Analysis<br/>(TypeScript / ESLint)"]

    E2E --> INT --> UNIT --> STATIC

    style E2E fill:#e74c3c,color:#fff
    style INT fill:#f39c12,color:#fff
    style UNIT fill:#2ecc71,color:#fff
    style STATIC fill:#3498db,color:#fff
```

## Principios fundamentales

1. **Testear comportamiento, no implementación** — el usuario no sabe si usas `useState` o `useReducer`.
2. **Cuanto más se parezca el test al uso real, más confianza da** — filosofía de Testing Library.
3. **Cobertura no es calidad** — 100% de coverage no garantiza 0 bugs.
4. **Cada nivel de la pirámide tiene su propósito** — no todo debe ser E2E.

## Herramientas principales

| Herramienta | Propósito | Velocidad |
|-------------|-----------|-----------|
| Vitest | Unit tests, mocking | Muy rápida |
| Jest | Unit tests (legacy) | Rápida |
| React Testing Library | Tests de componentes | Rápida |
| Playwright | E2E cross-browser | Media |
| Cypress | E2E con UI interactiva | Media |
| MSW | Mock de APIs | N/A |

## Configuración rápida

```bash
# Vitest + React Testing Library
pnpm add -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom

# Playwright
pnpm add -D @playwright/test
npx playwright install

# MSW
pnpm add -D msw
```

## Checklist de testing

- [ ] Configurar framework de testing (Vitest recomendado)
- [ ] Instalar React Testing Library
- [ ] Configurar coverage mínimo (80%+)
- [ ] Añadir tests unitarios para utils y hooks
- [ ] Añadir tests de integración para componentes
- [ ] Configurar MSW para mocks de API
- [ ] Añadir tests E2E para flujos críticos
- [ ] Integrar tests en CI/CD

## Links de referencia

- [Vitest Docs](https://vitest.dev/)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
- [Playwright](https://playwright.dev/)
- [MSW](https://mswjs.io/)
- [Testing Trophy - Kent C. Dodds](https://kentcdodds.com/blog/the-testing-trophy-and-testing-classifications)

## FAQ

**¿Vitest o Jest?**
Vitest es la opción recomendada para proyectos nuevos. Es compatible con la API de Jest, pero nativo de Vite y significativamente más rápido.

**¿Cuánto coverage debo tener?**
Un 80% es un buen objetivo. Más importante que el número es la calidad de los tests: cubrir caminos críticos y edge cases.

**¿Necesito E2E si tengo tests de integración?**
Sí, los tests E2E validan el sistema completo incluyendo backend, navegación y flujos reales del usuario.

---

> Siguiente: [01-vitest-jest.md](./01-vitest-jest.md)
