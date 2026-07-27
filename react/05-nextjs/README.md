# Next.js 15 - Guia Completa

[← Anterior: React Fundamentos](../04-react/README.md) | [Siguiente: Componentes →](../06-componentes/README.md)

---

## Descripcion General

Next.js 15 es el framework de React mas utilizado en produccion para construir aplicaciones web modernas, escalables y de alto rendimiento. Esta seccion cubre desde los fundamentos del App Router hasta el despliegue en produccion.

---

## Indice de Contenidos

| # | Tema | Archivo | Descripcion |
|---|------|---------|-------------|
| 1 | Introduccion a Next.js | [01-introduccion-nextjs.md](./01-introduccion-nextjs.md) | Que es Next.js 15, App Router vs Pages Router, por que Next.js |
| 2 | App Router | [02-app-router.md](./02-app-router.md) | Enrutamiento basado en archivos, layout.tsx, page.tsx, loading.tsx, error.tsx, not-found.tsx |
| 3 | Server Components | [03-server-components.md](./03-server-components.md) | React Server Components (RSC), Server vs Client Components, directiva 'use client' |
| 4 | Server Actions | [04-server-actions.md](./04-server-actions.md) | Server Actions, 'use server', manejo de formularios, mutaciones, revalidacion |
| 5 | Data Fetching | [05-data-fetching.md](./05-data-fetching.md) | Patrones de obtencion de datos, fetch en server components, caching, ISR |
| 6 | Middleware | [06-middleware.md](./06-middleware.md) | Middleware, autenticacion, redirecciones, internacionalizacion |
| 7 | Rendering | [07-rendering.md](./07-rendering.md) | SSR, SSG, ISR, streaming, Suspense boundaries, partial prerendering |
| 8 | Deployment | [08-deployment.md](./08-deployment.md) | Despliegue en Vercel, Docker, self-hosted, variables de entorno, optimizacion |

---

## Requisitos Previos

Antes de comenzar con Next.js 15, asegurate de dominar:

- **React Fundamentos** - Componentes, hooks, estado, props
- **TypeScript** - Tipado basico, interfaces, generics
- **Node.js** - Conceptos basicos de servidor y npm/pnpm
- **HTML/CSS** - Estructura web y estilos

---

## Mapa de Aprendizaje

```mermaid
graph TD
    A[Introduccion a Next.js] --> B[App Router]
    B --> C[Server Components]
    C --> D[Server Actions]
    D --> E[Data Fetching]
    E --> F[Middleware]
    F --> G[Rendering]
    G --> H[Deployment]

    style A fill:#0070f3,color:#fff
    style B fill:#0070f3,color:#fff
    style C fill:#0070f3,color:#fff
    style D fill:#0070f3,color:#fff
    style E fill:#0070f3,color:#fff
    style F fill:#0070f3,color:#fff
    style G fill:#0070f3,color:#fff
    style H fill:#0070f3,color:#fff
```

---

## Inicio Rapido

```bash
# Crear un nuevo proyecto Next.js 15
npx create-next-app@latest mi-app --typescript --tailwind --app --src-dir

# Navegar al proyecto
cd mi-app

# Iniciar el servidor de desarrollo
npm run dev
```

---

## Estructura del Proyecto Next.js 15

```
mi-app/
├── src/
│   ├── app/
│   │   ├── layout.tsx          # Layout raiz
│   │   ├── page.tsx            # Pagina principal
│   │   ├── loading.tsx         # UI de carga
│   │   ├── error.tsx           # Manejo de errores
│   │   ├── not-found.tsx       # Pagina 404
│   │   ├── globals.css         # Estilos globales
│   │   ├── api/                # Route handlers
│   │   │   └── route.ts
│   │   └── dashboard/          # Ruta /dashboard
│   │       ├── layout.tsx
│   │       └── page.tsx
│   ├── components/             # Componentes reutilizables
│   ├── lib/                    # Utilidades y configuraciones
│   └── middleware.ts           # Middleware global
├── public/                     # Archivos estaticos
├── next.config.ts              # Configuracion de Next.js
├── tsconfig.json               # Configuracion de TypeScript
├── tailwind.config.ts          # Configuracion de Tailwind
└── package.json
```

---

## Tecnologias Cubiertas

| Tecnologia | Version | Proposito |
|------------|---------|-----------|
| Next.js | 15.x | Framework React |
| React | 19.x | Biblioteca UI |
| TypeScript | 5.x | Tipado estatico |
| Turbopack | Integrado | Bundler de desarrollo |
| App Router | v2 | Sistema de enrutamiento |

---

## Objetivos de Aprendizaje

Al finalizar este modulo seras capaz de:

- [ ] Entender la arquitectura de Next.js 15 con App Router
- [ ] Crear rutas con file-based routing y layouts anidados
- [ ] Diferenciar Server Components de Client Components
- [ ] Elegir la estrategia de rendering correcta (SSR, SSG, ISR, Streaming)
- [ ] Implementar Server Actions para mutaciones de datos
- [ ] Configurar middleware para autenticacion y redirecciones
- [ ] Aplicar patrones de data fetching con caching
- [ ] Desplegar una aplicacion Next.js en produccion

---

## Flujo de Estudio

```mermaid
flowchart LR
    A[01 Introduccion] --> B[02 App Router]
    B --> C[03 Server Components]
    C --> D[04 Server Actions]
    D --> E[05 Data Fetching]
    E --> F[06 Middleware]
    F --> G[07 Rendering]
    G --> H[08 Deployment]
```

---

## FAQ del Modulo

**Por que Next.js y no solo React?**
Next.js agrega SSR, routing, optimizacion de imagenes, API routes y mucho mas. Es el framework recomendado por el equipo de React.

**Next.js 14 o 15?**
Este modulo cubre Next.js 15, la version mas reciente con mejoras en caching, Server Actions estables y Turbopack.

**Necesito conocer Pages Router?**
No para proyectos nuevos. App Router es el estandar desde Next.js 13+. Solo si mantienes legacy.

---

## Recursos Oficiales

- [Documentacion oficial de Next.js](https://nextjs.org/docs)
- [Next.js Learn](https://nextjs.org/learn)
- [Blog de Next.js](https://nextjs.org/blog)
- [Repositorio GitHub de Next.js](https://github.com/vercel/next.js)
- [Vercel Platform](https://vercel.com)
- [Server Components RFC](https://github.com/reactjs/rfcs/blob/main/text/0188-server-components.md)

---

## Checklist General de la Seccion

- [ ] Entender que es Next.js y por que usarlo
- [ ] Dominar el sistema de App Router
- [ ] Comprender Server vs Client Components
- [ ] Implementar Server Actions para mutaciones
- [ ] Aplicar patrones de data fetching con caching
- [ ] Configurar middleware para autenticacion y redirecciones
- [ ] Conocer las estrategias de rendering (SSR, SSG, ISR, streaming)
- [ ] Desplegar una aplicacion Next.js en produccion

---

[← Anterior: React Fundamentos](../04-react/README.md) | [Siguiente: Componentes →](../06-componentes/README.md)
