# 03 - TypeScript para React

## Descripción del módulo

Este módulo cubre **TypeScript** desde los fundamentos hasta los tipos avanzados, con énfasis especial en cómo se aplica TypeScript en proyectos React. TypeScript es el estándar de la industria para desarrollo React profesional y dominar su sistema de tipos es imprescindible.

---

## Contenido del módulo

| # | Archivo | Temas clave |
|---|---------|-------------|
| 1 | [01-tipos-basicos.md](./01-tipos-basicos.md) | string, number, boolean, any, unknown, never, void, enums, tuplas |
| 2 | [02-interfaces-types.md](./02-interfaces-types.md) | interface vs type, extends, intersection, declaration merging |
| 3 | [03-generics.md](./03-generics.md) | Funciones genéricas, constraints, keyof, typeof |
| 4 | [04-utility-types.md](./04-utility-types.md) | Partial, Required, Pick, Omit, Record, ReturnType, Extract, Exclude |
| 5 | [05-tipos-avanzados.md](./05-tipos-avanzados.md) | Union discriminada, narrowing, type guards, infer, satisfies, template literals |
| 6 | [06-typescript-react.md](./06-typescript-react.md) | Props tipadas, eventos, refs, hooks, Server Components |

---

## Objetivos de aprendizaje

Al finalizar este módulo serás capaz de:

- [ ] Tipar variables, funciones y objetos con los tipos básicos de TypeScript.
- [ ] Elegir entre `interface` y `type` según el contexto.
- [ ] Crear funciones y componentes genéricos reutilizables.
- [ ] Usar utility types para transformar tipos existentes.
- [ ] Aplicar narrowing, type guards y discriminated unions.
- [ ] Tipar componentes React: props, eventos, refs, hooks y context.

---

## Mapa conceptual

```mermaid
graph TD
    A[TypeScript para React] --> B[Tipos básicos]
    A --> C[Interfaces y Types]
    A --> D[Genéricos]
    A --> E[Utility Types]
    A --> F[Tipos avanzados]
    A --> G[TypeScript + React]

    B --> B1[Primitivos]
    B --> B2[any / unknown / never]
    B --> B3[Enums / Tuplas]

    C --> C1[interface vs type]
    C --> C2[extends / intersection]

    D --> D1[Funciones genéricas]
    D --> D2[Constraints]
    D --> D3[keyof / typeof]

    E --> E1[Partial / Required]
    E --> E2[Pick / Omit]
    E --> E3[Record / ReturnType]

    F --> F1[Discriminated unions]
    F --> F2[Narrowing / type guards]
    F --> F3[infer / satisfies]

    G --> G1[Props tipadas]
    G --> G2[Eventos]
    G --> G3[Hooks tipados]
```

---

## Prerrequisitos

| Conocimiento | Nivel requerido | Referencia |
|---|---|---|
| JavaScript ES6+ | Intermedio | [Módulo 02](../02-javascript/README.md) |
| Funciones y closures | Intermedio | [02-funciones.md](../02-javascript/02-funciones.md) |
| Arrays y Objetos | Intermedio | [03-arrays-objetos.md](../02-javascript/03-arrays-objetos.md) |

---

## ¿Por qué TypeScript?

| Beneficio | Descripción |
|---|---|
| **Detección temprana de errores** | Errores en compilación, no en producción |
| **Autocompletado inteligente** | El IDE sugiere propiedades, métodos y tipos |
| **Documentación implícita** | Los tipos son documentación viva del código |
| **Refactoring seguro** | Renombrar o cambiar tipos propaga errores automáticamente |
| **Ecosistema React** | Todos los frameworks y librerías principales soportan TypeScript |

---

## Flujo de estudio

```mermaid
flowchart LR
    A[01 - Tipos básicos] --> B[02 - Interfaces y Types]
    B --> C[03 - Genéricos]
    C --> D[04 - Utility Types]
    D --> E[05 - Tipos avanzados]
    E --> F[06 - TypeScript + React]
    F --> G[Módulo 04: React]
```

---

## FAQ del módulo

**¿TypeScript es obligatorio para React?**
No es obligatorio técnicamente, pero sí es el estándar profesional. El 90%+ de los proyectos React nuevos usan TypeScript.

**¿TypeScript hace el código más lento?**
No. TypeScript se compila a JavaScript puro. Los tipos se eliminan completamente en la compilación. No hay impacto en rendimiento en producción.

**¿Necesito ser experto en TypeScript para empezar con React?**
No. Con los documentos 01 a 03 de este módulo tienes suficiente para empezar. Los tipos avanzados (04-06) los irás dominando con la práctica.

---

## Recursos externos

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/)
- [TypeScript Playground](https://www.typescriptlang.org/play)
- [Total TypeScript (Matt Pocock)](https://www.totaltypescript.com/)
- [Type Challenges](https://github.com/type-challenges/type-challenges)
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)

---

> **Módulo anterior:** [02 - JavaScript](../02-javascript/README.md) | **Módulo siguiente:** [04 - React](../04-react/README.md)
