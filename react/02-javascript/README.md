# 02 - JavaScript moderno para React

## Descripción del módulo

Este módulo cubre las características de **JavaScript moderno (ES6+)** que son **imprescindibles** para trabajar con React. No se trata de un curso completo de JavaScript, sino de un repaso enfocado en las funcionalidades que usarás diariamente al construir aplicaciones React.

---

## Contenido del módulo

| # | Archivo | Temas clave |
|---|---------|-------------|
| 1 | [01-es6-fundamentos.md](./01-es6-fundamentos.md) | let/const, destructuring, spread/rest, optional chaining, nullish coalescing |
| 2 | [02-funciones.md](./02-funciones.md) | Arrow functions, closures, hoisting, callbacks |
| 3 | [03-arrays-objetos.md](./03-arrays-objetos.md) | map, filter, reduce, Object.keys/values/entries, inmutabilidad |
| 4 | [04-async.md](./04-async.md) | Promises, async/await, Promise.all, manejo de errores |
| 5 | [05-modulos.md](./05-modulos.md) | import/export, ES Modules vs CommonJS, barrel files |

---

## Objetivos de aprendizaje

Al finalizar este módulo serás capaz de:

- [ ] Usar `let`, `const`, destructuring y spread operator con fluidez.
- [ ] Escribir arrow functions y entender closures.
- [ ] Manipular arrays con `map`, `filter` y `reduce` sin mutar datos.
- [ ] Trabajar con código asíncrono usando `async/await`.
- [ ] Organizar código con ES Modules (`import`/`export`).

---

## Mapa conceptual

```mermaid
graph TD
    A[JavaScript para React] --> B[ES6+ Fundamentos]
    A --> C[Funciones]
    A --> D[Arrays y Objetos]
    A --> E[Asincronía]
    A --> F[Módulos]

    B --> B1[let / const]
    B --> B2[Destructuring]
    B --> B3[Spread / Rest]
    B --> B4[Optional Chaining]

    C --> C1[Arrow Functions]
    C --> C2[Closures]
    C --> C3[Hoisting]

    D --> D1[map / filter / reduce]
    D --> D2[Inmutabilidad]
    D --> D3[Object methods]

    E --> E1[Promises]
    E --> E2[async / await]
    E --> E3[Promise.all]

    F --> F1[import / export]
    F --> F2[ES Modules vs CommonJS]
```

---

## ¿Por qué JavaScript moderno es importante para React?

React depende fuertemente de características de ES6+. Sin dominar estas características, el código React será difícil de leer y escribir.

| Característica JS | Uso en React |
|---|---|
| `const` / `let` | Declaración de componentes, estado, variables |
| Destructuring | Extraer props: `({ nombre, edad }) => ...` |
| Spread operator | Copiar estado inmutablemente: `{ ...estado, campo: valor }` |
| Arrow functions | Componentes, event handlers, callbacks |
| `.map()` | Renderizar listas de componentes |
| `.filter()` | Filtrar datos antes de renderizar |
| `async/await` | Fetching de datos en efectos y server components |
| `import/export` | Importar componentes, hooks, utilidades |
| Optional chaining | Acceso seguro a datos: `usuario?.perfil?.nombre` |
| Template literals | Interpolación en strings y clases CSS dinámicas |

---

## Prerrequisitos

- Conocimiento básico de JavaScript (variables, funciones, condicionales, bucles).
- Un entorno de desarrollo configurado (ver [Módulo 01](../01-introduccion/README.md)).

---

## Flujo de estudio recomendado

```mermaid
flowchart LR
    A[01 - ES6 Fundamentos] --> B[02 - Funciones]
    B --> C[03 - Arrays y Objetos]
    C --> D[04 - Async]
    D --> E[05 - Módulos]
    E --> F[Módulo 03: TypeScript]
```

---

## Recursos externos

- [MDN Web Docs - JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript)
- [JavaScript.info](https://javascript.info/)
- [ES6 Features](https://es6-features.org/)

---

> **Módulo anterior:** [01 - Introducción](../01-introduccion/README.md) | **Módulo siguiente:** [03 - TypeScript](../03-typescript/README.md)
