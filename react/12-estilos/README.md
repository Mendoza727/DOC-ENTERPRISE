# 12 - Estilos en React

## Descripción General

Este módulo cubre las principales estrategias de estilado en React: CSS Modules, SCSS, CSS-in-JS con styled-components, librerías de componentes como Material UI y shadcn/ui, junto con una comparativa para elegir la mejor opción.

---

## Contenido del Módulo

| # | Archivo | Tema | Nivel |
|---|---------|------|-------|
| 1 | [01-css-modules.md](./01-css-modules.md) | CSS Modules: scoped styles, composición | Fundamental |
| 2 | [02-scss.md](./02-scss.md) | SCSS/Sass: variables, mixins, nesting | Fundamental |
| 3 | [03-styled-components.md](./03-styled-components.md) | styled-components: CSS-in-JS, theming | Intermedio |
| 4 | [04-material-ui.md](./04-material-ui.md) | Material UI: componentes, customización | Intermedio |
| 5 | [05-shadcn-ui.md](./05-shadcn-ui.md) | shadcn/ui: componentes copiables, Radix | Intermedio |
| 6 | [06-comparativa.md](./06-comparativa.md) | Comparativa de soluciones de estilo | Referencia |

---

## Mapa Conceptual

```mermaid
graph TD
    A[Estilos en React] --> B[CSS Puro]
    A --> C[Preprocesadores]
    A --> D[CSS-in-JS]
    A --> E[Utility-First]
    A --> F[Librerías de Componentes]

    B --> B1[CSS Modules]
    C --> C1[SCSS/Sass]
    D --> D1[styled-components]
    D --> D2[Emotion]
    E --> E1[Tailwind CSS]
    F --> F1[Material UI]
    F --> F2[shadcn/ui + Radix]
    F --> F3[Ant Design]

    style E1 fill:#38bdf8,color:#000
    style F2 fill:#4CAF50,color:#fff
```

---

## Checklist de Progreso

- [ ] Dominar CSS Modules con composición
- [ ] Usar SCSS con variables y mixins
- [ ] Implementar styled-components con theming
- [ ] Customizar Material UI con sx y theme
- [ ] Instalar y usar componentes de shadcn/ui
- [ ] Elegir la estrategia correcta para cada proyecto

---

## FAQ

**¿Cuál es la mejor forma de hacer estilos en React?**
Depende del proyecto. Tailwind CSS + shadcn/ui es la combinación más popular en 2026. CSS Modules es la opción más segura sin dependencias.

**¿CSS-in-JS sigue siendo relevante?**
Está en declive para nuevos proyectos. Styled-components tiene problemas con Server Components de React. Utility-first (Tailwind) domina.

---

## Recursos

- [CSS Modules](https://github.com/css-modules/css-modules)
- [Tailwind CSS](https://tailwindcss.com/)
- [shadcn/ui](https://ui.shadcn.com/)

---

> **Anterior:** [11 - Formularios](../11-formularios/README.md) | **Siguiente:** [13 - Tailwind](../13-tailwind/README.md)
