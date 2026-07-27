# 13 - Tailwind CSS en React

## Descripción General

Este módulo cubre Tailwind CSS en profundidad aplicado a proyectos React: desde los fundamentos utility-first hasta patrones avanzados con cva, tailwind-merge, dark mode y optimización de producción.

---

## Contenido del Módulo

| # | Archivo | Tema | Nivel |
|---|---------|------|-------|
| 1 | [01-fundamentos.md](./01-fundamentos.md) | Utility-first, responsive, hover/focus | Fundamental |
| 2 | [02-layout-spacing.md](./02-layout-spacing.md) | Flexbox, Grid, spacing, sizing | Fundamental |
| 3 | [03-componentes-tailwind.md](./03-componentes-tailwind.md) | cva, tailwind-merge, cn() | Intermedio |
| 4 | [04-dark-mode.md](./04-dark-mode.md) | Dark mode con Tailwind | Intermedio |
| 5 | [05-optimizacion.md](./05-optimizacion.md) | Purging, rendimiento, best practices | Avanzado |

---

## Mapa Conceptual

```mermaid
graph TD
    A[Tailwind CSS] --> B[Fundamentos]
    A --> C[Layout]
    A --> D[Componentización]
    A --> E[Dark Mode]
    A --> F[Optimización]

    B --> B1[Utility Classes]
    B --> B2[Responsive Design]
    B --> B3[States - hover, focus]
    B --> B4[Typography & Colors]

    C --> C1[Flexbox]
    C --> C2[CSS Grid]
    C --> C3[Spacing System]
    C --> C4[Container & Max-width]

    D --> D1[cva - Variantes]
    D --> D2[tailwind-merge]
    D --> D3["cn() helper"]
    D --> D4[Composición de clases]

    E --> E1[class strategy]
    E --> E2[System preference]
    E --> E3[Toggle manual]

    F --> F1[Content purging]
    F --> F2[Plugins]
    F --> F3[Custom config]

    style A fill:#38bdf8,color:#000
```

---

## Instalación

```bash
# Vite + React
npm install -D tailwindcss @tailwindcss/vite

# Agregar plugin a vite.config.ts
# import tailwindcss from '@tailwindcss/vite'
# plugins: [react(), tailwindcss()]

# Next.js (incluido por defecto con --tailwind flag)
npx create-next-app@latest --tailwind
```

---

## Checklist de Progreso

- [ ] Entender el paradigma utility-first
- [ ] Dominar clases de tipografía, colores y espaciado
- [ ] Implementar layouts con flex y grid
- [ ] Usar responsive design con breakpoints
- [ ] Crear componentes con cva y cn()
- [ ] Implementar dark mode
- [ ] Optimizar para producción

---

## FAQ

**¿Tailwind no ensucia el HTML?**
Es una objeción común. En React, las clases están en componentes reutilizables, no en HTML plano. Con cva y cn(), el código es limpio y mantenible.

**¿Tailwind es mejor que CSS puro?**
Para productividad y consistencia, sí. Para aprender CSS o proyectos muy personalizados con animaciones complejas, CSS puro puede ser mejor.

---

## Recursos

- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [Tailwind Play](https://play.tailwindcss.com/)
- [Tailwind UI](https://tailwindui.com/)

---

> **Anterior:** [12 - Estilos](../12-estilos/README.md)
