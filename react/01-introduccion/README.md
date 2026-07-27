# 01 - Introducción a React

## Descripción del módulo

Este módulo sienta las bases fundamentales para comprender **React**, la biblioteca de JavaScript más popular para construir interfaces de usuario. Antes de escribir una sola línea de código React, es imprescindible entender qué problema resuelve, cómo se configura el entorno de desarrollo y cuál es la sintaxis especial (JSX/TSX) que utiliza.

---

## Contenido del módulo

| # | Archivo | Temas clave |
|---|---------|-------------|
| 1 | [01-que-es-react.md](./01-que-es-react.md) | Qué es React, Virtual DOM, ecosistema, filosofía declarativa |
| 2 | [02-entorno-desarrollo.md](./02-entorno-desarrollo.md) | Node.js, npm, pnpm, Vite, Next.js, estructura de proyectos |
| 3 | [03-jsx-tsx.md](./03-jsx-tsx.md) | JSX, TSX, reglas sintácticas, renderizado condicional |

---

## Objetivos de aprendizaje

Al finalizar este módulo serás capaz de:

- [ ] Explicar qué es React y por qué se utiliza en la industria.
- [ ] Describir el funcionamiento del Virtual DOM y el proceso de reconciliación.
- [ ] Configurar un entorno de desarrollo completo con Node.js y herramientas modernas.
- [ ] Crear un proyecto nuevo con Vite y con Next.js.
- [ ] Escribir JSX/TSX válido y entender sus reglas.
- [ ] Aplicar renderizado condicional y listas en JSX.

---

## Mapa conceptual del módulo

```mermaid
graph TD
    A[Introducción a React] --> B[¿Qué es React?]
    A --> C[Entorno de desarrollo]
    A --> D[JSX / TSX]

    B --> B1[Virtual DOM]
    B --> B2[Reconciliación]
    B --> B3[Ecosistema]

    C --> C1[Node.js / npm / pnpm]
    C --> C2[Vite]
    C --> C3[Next.js]

    D --> D1[Reglas de JSX]
    D --> D2[Expresiones]
    D --> D3[Renderizado condicional]
```

---

## Prerrequisitos

| Conocimiento | Nivel requerido | Referencia |
|---|---|---|
| HTML semántico | Básico | — |
| CSS | Básico | — |
| JavaScript ES6+ | Intermedio | [Módulo 02](../02-javascript/README.md) |
| TypeScript | Básico | [Módulo 03](../03-typescript/README.md) |

---

## Flujo de estudio recomendado

```mermaid
flowchart LR
    A[01 - Qué es React] --> B[02 - Entorno de desarrollo]
    B --> C[03 - JSX / TSX]
    C --> D[Módulo 02: JavaScript]
```

1. Lee primero **01-que-es-react.md** para entender la motivación y filosofía.
2. Configura tu entorno siguiendo **02-entorno-desarrollo.md**.
3. Practica la sintaxis con **03-jsx-tsx.md**.
4. Continúa con el [Módulo 02 - JavaScript](../02-javascript/README.md).

---

## Recursos externos recomendados

- [Documentación oficial de React](https://react.dev/)
- [Vite - Getting Started](https://vitejs.dev/guide/)
- [Next.js - Documentación](https://nextjs.org/docs)
- [MDN Web Docs - JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript)

---

## FAQ del módulo

**¿Es necesario saber JavaScript antes de React?**
Sí, absolutamente. React es una biblioteca de JavaScript; sin una base sólida en JS moderno (ES6+), el aprendizaje será mucho más difícil.

**¿React es un framework o una biblioteca?**
Técnicamente es una **biblioteca** (library) enfocada en la capa de vista. Sin embargo, combinada con herramientas como Next.js, se comporta como un framework completo.

**¿Debo usar TypeScript o JavaScript?**
En 2025-2026, TypeScript es el estándar de la industria para proyectos React profesionales. Este curso usa TypeScript en todos los ejemplos.

---

## Errores comunes en entrevistas

| Error | Corrección |
|---|---|
| "React es un framework" | React es una **biblioteca** para construir UIs |
| "El Virtual DOM es más rápido que el DOM real" | El Virtual DOM no es más rápido per se; permite hacer **actualizaciones eficientes** al minimizar las manipulaciones del DOM real |
| "JSX es HTML" | JSX es una **extensión de sintaxis de JavaScript** que se parece a HTML pero se transpila a llamadas `React.createElement()` |

---

> **Siguiente módulo:** [02 - JavaScript para React](../02-javascript/README.md)
