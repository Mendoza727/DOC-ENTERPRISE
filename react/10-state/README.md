# 10 - Gestión de Estado en React

## Descripción General

Este módulo cubre todas las estrategias de gestión de estado en React: desde el estado local con hooks, pasando por Context API, hasta librerías especializadas como Zustand, Redux Toolkit y Jotai. Incluye una comparativa detallada para elegir la solución adecuada.

---

## Contenido del Módulo

| # | Archivo | Tema | Nivel |
|---|---------|------|-------|
| 1 | [01-estado-local.md](./01-estado-local.md) | useState, useReducer, lifting state | Fundamental |
| 2 | [02-context-api.md](./02-context-api.md) | Context API para estado global | Fundamental |
| 3 | [03-zustand.md](./03-zustand.md) | Zustand: stores, selectores, middleware | Intermedio |
| 4 | [04-redux-toolkit.md](./04-redux-toolkit.md) | Redux Toolkit: slices, RTK Query | Intermedio |
| 5 | [05-jotai.md](./05-jotai.md) | Jotai: atoms, derived atoms | Intermedio |
| 6 | [06-comparativa.md](./06-comparativa.md) | Tabla comparativa de soluciones | Referencia |

---

## Mapa Conceptual

```mermaid
graph TD
    A[Estado en React] --> B[Estado Local]
    A --> C[Estado Global]
    A --> D[Estado del Servidor]

    B --> B1[useState]
    B --> B2[useReducer]
    B --> B3[Lifting State]

    C --> C1[Context API]
    C --> C2[Zustand]
    C --> C3[Redux Toolkit]
    C --> C4[Jotai]

    D --> D1[TanStack Query]
    D --> D2[SWR]
    D --> D3[RTK Query]

    style B fill:#4CAF50,color:#fff
    style C fill:#2196F3,color:#fff
    style D fill:#FF9800,color:#fff
```

---

## Cuándo Usar Cada Solución

```mermaid
flowchart TD
    A[Necesito gestionar estado] --> B{Dónde se usa?}
    B -->|1-2 componentes| C[useState / useReducer]
    B -->|Rama del árbol| D{Complejidad?}
    B -->|Toda la app| E{Cuántos cambios?}

    D -->|Simple| F[Lifting State + Props]
    D -->|Compleja| G[Context API]

    E -->|Pocos, estático| G
    E -->|Muchos, dinámico| H{Preferencia?}

    H -->|Minimalista| I[Zustand]
    H -->|Atómico| J[Jotai]
    H -->|Enterprise| K[Redux Toolkit]

    style C fill:#4CAF50,color:#fff
    style F fill:#4CAF50,color:#fff
    style G fill:#2196F3,color:#fff
    style I fill:#FF9800,color:#fff
    style J fill:#9C27B0,color:#fff
    style K fill:#764abc,color:#fff
```

---

## Prerrequisitos

- [x] Hooks básicos (useState, useEffect, useCallback)
- [x] TypeScript (generics, discriminated unions)
- [x] Componentes funcionales
- [x] Inmutabilidad en JavaScript

---

## Objetivos de Aprendizaje

1. **Dominar useState y useReducer** para estado local
2. **Implementar Context API** correctamente para estado global
3. **Crear stores con Zustand** con selectores y middleware
4. **Configurar Redux Toolkit** con slices y RTK Query
5. **Usar Jotai** para estado atómico granular
6. **Elegir la solución correcta** para cada escenario

---

## Instalación

```bash
# Context API - incluido en React, no requiere instalación

# Zustand
npm install zustand

# Redux Toolkit
npm install @reduxjs/toolkit react-redux

# Jotai
npm install jotai
```

---

## Checklist de Progreso

- [ ] Dominar useState para estado simple
- [ ] Usar useReducer para estado complejo
- [ ] Aplicar lifting state correctamente
- [ ] Crear contextos con tipado TypeScript
- [ ] Optimizar Context con split y memoización
- [ ] Crear stores con Zustand
- [ ] Configurar Redux Toolkit con slices
- [ ] Implementar RTK Query
- [ ] Usar Jotai para estado atómico
- [ ] Saber elegir la solución adecuada por escenario

---

## FAQ

**¿Necesito una librería de estado global?**
No siempre. Muchas apps funcionan bien con useState + Context. Solo agrega una librería cuando Context se vuelve un cuello de botella o la complejidad lo justifica.

**¿Redux sigue siendo relevante?**
Sí, especialmente Redux Toolkit. Es el estándar en proyectos enterprise con equipos grandes. Para proyectos medianos, Zustand es más práctico.

**¿Qué es "estado del servidor"?**
Datos que vienen del backend (usuarios, productos, etc.). Se gestiona mejor con TanStack Query o SWR, no con Redux/Zustand.

---

## Recursos

- [React State Docs](https://react.dev/learn/managing-state)
- [Zustand](https://zustand-demo.pmnd.rs/)
- [Redux Toolkit](https://redux-toolkit.js.org/)
- [Jotai](https://jotai.org/)

---

> **Anterior:** [09 - Fetch](../09-fetch/README.md) | **Siguiente:** [11 - Formularios](../11-formularios/README.md)
