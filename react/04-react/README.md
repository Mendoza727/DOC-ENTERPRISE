# 04 - React

## Descripción del módulo

Este es el módulo central del curso. Cubre **React** desde los fundamentos hasta los patrones avanzados: componentes, estado, efectos, Context API, refs, optimización de rendimiento, Suspense, Error Boundaries y custom hooks. Todo con TypeScript y las mejores prácticas de React 18/19.

---

## Contenido del módulo

| # | Archivo | Temas clave |
|---|---------|-------------|
| 1 | [01-componentes.md](./01-componentes.md) | Componentes funcionales, props, children, keys, fragmentos |
| 2 | [02-estado-eventos.md](./02-estado-eventos.md) | useState, eventos sintéticos, formularios controlados |
| 3 | [03-efectos.md](./03-efectos.md) | useEffect, lifecycle, cleanup, errores comunes |
| 4 | [04-context.md](./04-context.md) | createContext, useContext, Provider, patrones |
| 5 | [05-refs-portals.md](./05-refs-portals.md) | useRef, forwardRef, Portals, useImperativeHandle |
| 6 | [06-memo-callback-reducer.md](./06-memo-callback-reducer.md) | React.memo, useMemo, useCallback, useReducer |
| 7 | [07-suspense-lazy-error.md](./07-suspense-lazy-error.md) | React.lazy, Suspense, Error Boundaries, useTransition |
| 8 | [08-custom-hooks.md](./08-custom-hooks.md) | Custom hooks, reglas, useLocalStorage, useFetch, useDebounce |

---

## Objetivos de aprendizaje

Al finalizar este módulo serás capaz de:

- [ ] Crear componentes funcionales con props tipadas y composición.
- [ ] Gestionar estado local con useState y estado complejo con useReducer.
- [ ] Manejar efectos secundarios con useEffect correctamente.
- [ ] Compartir estado global con Context API.
- [ ] Usar refs para acceder al DOM y crear componentes con forwardRef.
- [ ] Optimizar rendimiento con React.memo, useMemo y useCallback.
- [ ] Implementar code splitting con React.lazy y Suspense.
- [ ] Crear custom hooks reutilizables y testeables.

---

## Mapa conceptual

```mermaid
graph TD
    A[React Core] --> B[Componentes]
    A --> C[Estado]
    A --> D[Efectos]
    A --> E[Context]
    A --> F[Refs y Portals]
    A --> G[Optimización]
    A --> H[Suspense / Lazy]
    A --> I[Custom Hooks]

    B --> B1[Props / Children]
    B --> B2[Keys / Fragmentos]

    C --> C1[useState]
    C --> C2[useReducer]
    C --> C3[Formularios]

    D --> D1[useEffect]
    D --> D2[Cleanup]
    D --> D3[Dependencies]

    E --> E1[createContext]
    E --> E2[Provider]
    E --> E3[useContext]

    G --> G1[React.memo]
    G --> G2[useMemo]
    G --> G3[useCallback]

    H --> H1[React.lazy]
    H --> H2[Suspense]
    H --> H3[Error Boundaries]
    H --> H4[useTransition]
```

---

## Flujo de estudio

```mermaid
flowchart LR
    A[01 Componentes] --> B[02 Estado]
    B --> C[03 Efectos]
    C --> D[04 Context]
    D --> E[05 Refs]
    E --> F[06 Optimización]
    F --> G[07 Suspense]
    G --> H[08 Custom Hooks]
    H --> I[Módulo 05: Next.js]
```

Estudia los documentos en orden. Cada uno construye sobre el anterior.

---

## Prerrequisitos

| Conocimiento | Nivel | Referencia |
|---|---|---|
| JavaScript ES6+ | Sólido | [Módulo 02](../02-javascript/README.md) |
| TypeScript | Intermedio | [Módulo 03](../03-typescript/README.md) |
| JSX / TSX | Básico | [03-jsx-tsx.md](../01-introduccion/03-jsx-tsx.md) |

---

## Recursos externos

- [React - Documentación oficial](https://react.dev/)
- [React - Tutorial interactivo](https://react.dev/learn)
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)

---

> **Módulo anterior:** [03 - TypeScript](../03-typescript/README.md) | **Módulo siguiente:** [05 - Next.js](../05-nextjs/README.md)
