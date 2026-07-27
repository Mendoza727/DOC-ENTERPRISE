# 15 - Performance en React

## Descripción

Módulo dedicado a la optimización de rendimiento en aplicaciones React y Next.js: memoización, optimización de bundles, rendering eficiente y características específicas de Next.js.

## Contenido del módulo

| # | Archivo | Tema |
|---|---------|------|
| 1 | [01-memoizacion.md](./01-memoizacion.md) | React.memo, useMemo, useCallback, Profiler |
| 2 | [02-bundle-optimization.md](./02-bundle-optimization.md) | Code splitting, lazy, tree shaking, bundle analyzer |
| 3 | [03-rendering.md](./03-rendering.md) | Reconciliación, Virtual DOM, batching, keys |
| 4 | [04-nextjs-performance.md](./04-nextjs-performance.md) | next/image, next/font, ISR, caching |

## Regla de oro

> **No optimices prematuramente.** Mide primero, optimiza después. La mayoría de los problemas de rendimiento en React vienen de re-renders innecesarios o bundles demasiado grandes.

## Flujo de optimización

```mermaid
graph TD
    A[Detectar problema] --> B{¿Dónde está?}
    B -->|UI lenta| C[React DevTools Profiler]
    B -->|Carga lenta| D[Bundle Analyzer]
    B -->|Network| E[Chrome DevTools Network]

    C --> F[Identificar re-renders]
    F --> G[Aplicar memoización]

    D --> H[Identificar módulos grandes]
    H --> I[Code splitting / lazy]

    E --> J[Optimizar assets]
    J --> K[next/image, compresión]

    G --> L[Medir de nuevo]
    I --> L
    K --> L

    style A fill:#e74c3c,color:#fff
    style L fill:#2ecc71,color:#fff
```

## Métricas clave (Core Web Vitals)

| Métrica | Descripción | Objetivo |
|---------|-------------|----------|
| **LCP** | Largest Contentful Paint | < 2.5s |
| **INP** | Interaction to Next Paint | < 200ms |
| **CLS** | Cumulative Layout Shift | < 0.1 |
| **FCP** | First Contentful Paint | < 1.8s |
| **TTFB** | Time to First Byte | < 800ms |

## Herramientas de diagnóstico

| Herramienta | Propósito |
|-------------|-----------|
| React DevTools Profiler | Medir re-renders y tiempos |
| Chrome Lighthouse | Auditoría completa de rendimiento |
| `webpack-bundle-analyzer` | Visualizar tamaño del bundle |
| `why-did-you-render` | Detectar re-renders innecesarios |
| Web Vitals Extension | Monitorear Core Web Vitals |
| `@next/bundle-analyzer` | Analizar bundle de Next.js |

## Checklist de performance

- [ ] Medir Core Web Vitals con Lighthouse
- [ ] Analizar bundle con bundle analyzer
- [ ] Implementar code splitting en rutas
- [ ] Lazy load de componentes pesados
- [ ] Optimizar imágenes (next/image o similar)
- [ ] Implementar memoización donde sea necesario
- [ ] Revisar re-renders con React Profiler
- [ ] Configurar caching en Next.js
- [ ] Minificar y comprimir assets
- [ ] Verificar tree shaking funciona correctamente

## Links de referencia

- [React Performance - Docs oficiales](https://react.dev/learn/render-and-commit)
- [Web Vitals](https://web.dev/vitals/)
- [Next.js Optimizing](https://nextjs.org/docs/app/building-your-application/optimizing)

---

> Siguiente: [01-memoizacion.md](./01-memoizacion.md)
