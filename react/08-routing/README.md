# 08 - Routing en React

## Descripcion General

El routing en aplicaciones React SPA permite navegar entre diferentes vistas sin recargar el navegador. Este modulo cubre React Router v6, el sistema de routing basado en archivos de Next.js, y patrones comunes de navegacion.

---

## Contenido del Modulo

| # | Archivo | Tema | Nivel |
|---|---------|------|-------|
| 1 | `01-react-router.md` | React Router v6: routes, outlet, nested, loaders | Fundamental |
| 2 | `02-nextjs-routing.md` | App Router, layouts, file-based routing | Intermedio |
| 3 | `03-navegacion-patrones.md` | Guards, breadcrumbs, lazy loading, scroll | Intermedio |

---

## Mapa Conceptual

```mermaid
graph TD
    A[Routing en React] --> B[React Router v6]
    A --> C[Next.js App Router]
    A --> D[Patrones de Navegacion]

    B --> B1[createBrowserRouter]
    B --> B2[Routes / Route]
    B --> B3[Nested Routes / Outlet]
    B --> B4[Protected Routes]
    B --> B5[Loaders / Actions]

    C --> C1[File-based Routing]
    C --> C2[Dynamic Routes]
    C --> C3[Layouts / Templates]
    C --> C4[Route Groups]
    C --> C5[Parallel / Intercepting Routes]

    D --> D1[Auth Guards]
    D --> D2[Lazy Loading]
    D --> D3[Breadcrumbs]
    D --> D4[Scroll Restoration]
    D --> D5[Route Transitions]
```

---

## Comparativa Rapida

| Caracteristica | React Router v6 | Next.js App Router | TanStack Router |
|----------------|-----------------|-------------------|-----------------|
| Tipo | Libreria | Framework | Libreria |
| Definicion de rutas | Codigo JSX u objetos | Sistema de archivos | Codigo con tipos |
| SSR | No nativo | Integrado | Opcional |
| Type Safety | Parcial | Parcial | Total |
| Lazy loading | React.lazy | Automatico | Integrado |
| Data loading | Loaders (Remix-style) | Server Components | Loaders |
| Middleware | No nativo | middleware.ts | beforeLoad |

---

## Prerrequisitos

- [x] Componentes funcionales y hooks basicos
- [x] TypeScript (genericos, discriminated unions)
- [x] Comprension de SPA vs MPA
- [x] Concepto de client-side vs server-side rendering

---

## Objetivos de Aprendizaje

Al finalizar este modulo seras capaz de:

1. **Configurar React Router v6** con rutas anidadas y protegidas
2. **Implementar routing basado en archivos** con Next.js App Router
3. **Aplicar patrones avanzados** de navegacion en produccion
4. **Manejar autenticacion y autorizacion** a nivel de rutas
5. **Implementar breadcrumbs dinamicos** y scroll restoration
6. **Optimizar carga** con lazy loading de paginas

---

## Instalacion Rapida

```bash
# React Router
pnpm add react-router-dom

# Next.js (proyecto nuevo)
pnpm create next-app@latest mi-app --typescript --app --tailwind

# TanStack Router (alternativa type-safe)
pnpm add @tanstack/react-router
```

---

## Checklist de Progreso

- [ ] Comprender la diferencia entre client-side y server-side routing
- [ ] Configurar React Router v6 con BrowserRouter
- [ ] Implementar rutas anidadas con Outlet
- [ ] Crear rutas protegidas con guards
- [ ] Usar parametros de ruta y query strings
- [ ] Dominar el App Router de Next.js
- [ ] Implementar rutas dinamicas y catch-all
- [ ] Aplicar navegacion programatica
- [ ] Configurar breadcrumbs dinamicos
- [ ] Implementar scroll restoration
- [ ] Lazy loading de paginas

---

## FAQ

**React Router o Next.js para mi proyecto?**
Si necesitas SSR/SSG, SEO, o un framework full-stack, Next.js. Para SPAs tradicionales o cuando ya tienes un backend separado, React Router.

**Que version de React Router usar?**
React Router v6 es la version actual y recomendada. Evita v5 en proyectos nuevos.

**Puedo usar React Router dentro de Next.js?**
No es recomendable. Next.js tiene su propio sistema de routing integrado.

**TanStack Router vale la pena?**
Si priorizas type-safety total y file-based routing con Vite, es una excelente opcion. Es mas nuevo pero crece rapidamente.

---

## Recursos Externos

- [React Router Docs](https://reactrouter.com/)
- [Next.js Routing Docs](https://nextjs.org/docs/app/building-your-application/routing)
- [TanStack Router](https://tanstack.com/router/latest)

---

> **Anterior:** [07 - Hooks](../07-hooks/README.md) | **Siguiente:** [09 - Fetch](../09-fetch/README.md)
