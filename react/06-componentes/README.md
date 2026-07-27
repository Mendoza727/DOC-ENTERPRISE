# 06 - Componentes en React

## Descripción General

Los componentes son la unidad fundamental de construcción en React. Todo en React gira alrededor de componentes: piezas reutilizables, independientes y composables que encapsulan lógica, estado y presentación.

Este módulo cubre desde los fundamentos de los componentes funcionales hasta patrones avanzados utilizados en aplicaciones profesionales.

---

## Contenido del Módulo

| # | Archivo | Tema | Nivel |
|---|---------|------|-------|
| 1 | `01-componentes-funcionales.md` | Props, children, composición | Fundamental |
| 2 | `02-renderizado-condicional.md` | &&, ternario, listas, key | Fundamental |
| 3 | `03-patrones-componentes.md` | Compound, Render Props, HOC, Controlled/Uncontrolled | Intermedio-Avanzado |
| 4 | `04-estilizacion-componentes.md` | CSS Modules, clsx/cn, style prop | Fundamental |

---

## Mapa Conceptual

```mermaid
graph TD
    A[Componentes React] --> B[Funcionales]
    A --> C[Renderizado Condicional]
    A --> D[Patrones Avanzados]
    A --> E[Estilización]

    B --> B1[Props]
    B --> B2[Children]
    B --> B3[Composición]

    C --> C1["Operador &&"]
    C --> C2[Ternario]
    C --> C3[Listas y Key]

    D --> D1[Compound Components]
    D --> D2[Render Props]
    D --> D3[HOC]
    D --> D4[Controlled / Uncontrolled]

    E --> E1[CSS Modules]
    E --> E2[clsx / cn]
    E --> E3[Style Prop]
```

---

## Prerrequisitos

- [x] Conocimientos básicos de TypeScript
- [x] Entender JSX/TSX
- [x] Familiaridad con ES6+ (destructuring, spread, arrow functions)
- [x] Node.js y npm/pnpm instalados

---

## Objetivos de Aprendizaje

Al finalizar este módulo serás capaz de:

1. **Crear componentes funcionales** con tipado fuerte en TypeScript
2. **Gestionar props** incluyendo children, default props y prop drilling
3. **Aplicar renderizado condicional** con múltiples estrategias
4. **Implementar listas** con keys correctas y optimizadas
5. **Utilizar patrones avanzados** como Compound Components y Render Props
6. **Estilizar componentes** usando CSS Modules, clsx y style prop

---

## Configuración Rápida

```bash
# Crear proyecto con Vite + React + TypeScript
pnpm create vite@latest mi-app -- --template react-ts
cd mi-app
pnpm install
pnpm dev
```

---

## Estructura de Proyecto Recomendada

```
src/
├── components/
│   ├── ui/                  # Componentes genéricos (Button, Input, Card)
│   │   ├── Button.tsx
│   │   ├── Button.module.css
│   │   └── index.ts
│   ├── layout/              # Componentes de layout (Header, Footer, Sidebar)
│   │   ├── Header.tsx
│   │   └── index.ts
│   └── features/            # Componentes de dominio
│       ├── UserCard.tsx
│       └── ProductList.tsx
├── pages/
├── hooks/
├── types/
└── utils/
```

---

## Reglas Fundamentales de los Componentes

1. **Un componente = una responsabilidad** (Single Responsibility Principle)
2. **Props hacia abajo, eventos hacia arriba** (flujo unidireccional)
3. **Inmutabilidad**: nunca mutar props ni estado directamente
4. **Puro por defecto**: mismo input = mismo output (sin side effects en el render)
5. **Composición sobre herencia**: React favorece la composición de componentes

---

## FAQ

**¿Aún se usan componentes de clase?**
No en proyectos nuevos. Desde React 16.8 (Hooks) y especialmente desde React 18/19, los componentes funcionales son el estándar. Solo encontrarás clases en codebases legacy.

**¿Cuándo extraer un componente?**
Cuando un bloque de JSX se repite, cuando la lógica se vuelve compleja, o cuando necesitas reutilizar la pieza en otro lugar.

**¿Cuál es la diferencia entre componente y elemento?**
Un componente es una función que retorna JSX. Un elemento es lo que React crea internamente (`React.createElement`) como representación del DOM virtual.

---

## Recursos Externos

- [Documentación oficial de React](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Patterns.dev - React Patterns](https://www.patterns.dev/)
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)

---

## Checklist de Progreso

- [ ] Componentes funcionales con TypeScript
- [ ] Props y children tipados
- [ ] Composición de componentes
- [ ] Renderizado condicional (&&, ternario)
- [ ] Listas con key
- [ ] Compound Components
- [ ] Render Props
- [ ] Higher-Order Components
- [ ] Controlled vs Uncontrolled
- [ ] CSS Modules
- [ ] clsx/cn para clases dinámicas
- [ ] Style prop inline

---

> **Siguiente módulo:** [07 - Hooks](../07-hooks/README.md)
