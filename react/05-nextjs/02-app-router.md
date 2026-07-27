# 02 - App Router

[← Anterior: Introduccion](./01-introduccion-nextjs.md) | [Siguiente: Server Components →](./03-server-components.md)

---

## Explicacion Teorica

### Que es el App Router

El **App Router** es el sistema de enrutamiento moderno de Next.js, introducido en la version 13 y consolidado en Next.js 15. Se basa en el directorio `app/` y utiliza **file-based routing**: la estructura de carpetas y archivos define automaticamente las rutas de la aplicacion.

A diferencia del Pages Router (directorio `pages/`), el App Router soporta de forma nativa:

- **React Server Components** por defecto
- **Layouts anidados** que persisten entre navegaciones
- **Loading UI** y **Error Boundaries** por segmento de ruta
- **Grupos de rutas** para organizar sin afectar la URL
- **Rutas paralelas e interceptadas** para UIs complejas
- **Streaming** con Suspense integrado

### Archivos Especiales del App Router

Next.js reconoce una serie de archivos con nombres reservados dentro de cada carpeta del directorio `app/`. Cada uno cumple una funcion especifica en el ciclo de vida de una ruta.

```mermaid
graph TD
    A[Carpeta de Ruta] --> B[layout.tsx]
    A --> C[page.tsx]
    A --> D[loading.tsx]
    A --> E[error.tsx]
    A --> F[not-found.tsx]
    A --> G[template.tsx]
    A --> H[route.ts]

    B -->|Envuelve| C
    D -->|Suspense automatico| C
    E -->|Error Boundary| C
    F -->|notFound trigger| C

    style A fill:#0070f3,color:#fff
    style B fill:#16a085,color:#fff
    style C fill:#e67e22,color:#fff
    style D fill:#9b59b6,color:#fff
    style E fill:#e74c3c,color:#fff
    style F fill:#95a5a6,color:#fff
```

| Archivo | Proposito | Requerido |
|---------|-----------|-----------|
| `page.tsx` | Define la UI de la ruta (hace la ruta accesible) | Si (para que la ruta exista) |
| `layout.tsx` | UI compartida que envuelve paginas y layouts hijos | Si (al menos el root layout) |
| `loading.tsx` | UI de carga mostrada mientras la pagina se carga | No |
| `error.tsx` | UI de error cuando ocurre una excepcion | No |
| `not-found.tsx` | UI mostrada cuando se llama a `notFound()` | No |
| `template.tsx` | Similar a layout pero se remonta en cada navegacion | No |
| `route.ts` | API endpoint (Route Handler) | No |
| `default.tsx` | Fallback para rutas paralelas | No |

---

## Cuando Usar / Cuando NO Usar

### Cuando usar App Router

- **Todos los proyectos nuevos** con Next.js 13+
- Aplicaciones que necesitan **layouts anidados** persistentes
- Cuando se requieren **Server Components** para rendimiento
- Proyectos con **rutas complejas** (paralelas, interceptadas)
- Aplicaciones que necesitan **loading/error states** granulares

### Cuando NO usar App Router

- **Proyectos legacy** ya construidos con Pages Router (migrar gradualmente)
- Cuando una libreria critica **no soporta App Router** todavia
- **Prototipos muy rapidos** donde la estructura de carpetas puede ser overhead

---

## Ventajas y Desventajas

| Ventajas | Desventajas |
|----------|-------------|
| Layouts anidados y persistentes | Mas archivos y carpetas que Pages Router |
| Server Components por defecto | Curva de aprendizaje para el modelo mental |
| Loading/Error UI granular por segmento | Algunas librerias aun no soportan RSC |
| Grupos de rutas para organizacion | Debugging puede ser mas complejo |
| Streaming con Suspense integrado | Nombres de archivos son convenciones estrictas |
| Rutas paralelas e interceptadas | Migracion desde Pages Router requiere esfuerzo |
| Colocation de componentes junto a rutas | Mayor complejidad en rutas muy anidadas |

---

## Errores Comunes

### 1. No exportar un componente default en page.tsx

```typescript
// ERROR: page.tsx sin export default
// app/dashboard/page.tsx
export function DashboardPage() {
  return <h1>Dashboard</h1>;
}
// Next.js no reconoce esta pagina

// CORRECTO: export default obligatorio
export default function DashboardPage() {
  return <h1>Dashboard</h1>;
}
```

### 2. Colocar page.tsx y route.ts en la misma carpeta

```typescript
// ERROR: No pueden coexistir en la misma ruta
// app/api/users/page.tsx   <-- CONFLICTO
// app/api/users/route.ts   <-- CONFLICTO

// CORRECTO: Separar paginas de API routes
// app/users/page.tsx       <-- Pagina UI
// app/api/users/route.ts   <-- API endpoint
```

### 3. Olvidar que layout.tsx es Server Component

```typescript
// ERROR: Usar hooks de estado en layout.tsx sin 'use client'
// app/layout.tsx
import { useState } from "react"; // Error: hooks del cliente

export default function RootLayout({ children }: { children: React.ReactNode }) {
  const [open, setOpen] = useState(false); // No funciona en Server Component
  return <html><body>{children}</body></html>;
}

// CORRECTO: Extraer logica interactiva a un Client Component
// components/sidebar.tsx
"use client";
import { useState } from "react";
export function Sidebar() {
  const [open, setOpen] = useState(false);
  return <aside>{/* ... */}</aside>;
}

// app/layout.tsx (sigue siendo Server Component)
import { Sidebar } from "@/components/sidebar";
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="es">
      <body>
        <Sidebar />
        {children}
      </body>
    </html>
  );
}
```

### 4. No entender que error.tsx debe ser Client Component

```typescript
// ERROR: error.tsx sin 'use client'
// app/error.tsx
export default function Error({ error, reset }: { error: Error; reset: () => void }) {
  return <div>Error: {error.message}</div>;
}
// Esto fallara porque error.tsx REQUIERE 'use client'

// CORRECTO
"use client";
export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <div>
      <h2>Algo salio mal</h2>
      <p>{error.message}</p>
      <button onClick={() => reset()}>Intentar de nuevo</button>
    </div>
  );
}
```

---

## Mejores Practicas

1. **Un `layout.tsx` raiz es obligatorio** - Debe incluir `<html>` y `<body>`
2. **Usar grupos de rutas `(nombre)`** para organizar sin afectar URLs
3. **Colocar componentes especificos** junto a la ruta que los usa
4. **Usar `loading.tsx`** en cada segmento con data fetching significativo
5. **Usar `error.tsx`** para capturar errores de forma granular
6. **No duplicar logica** en layouts - aprovechar la herencia de layouts
7. **Usar `not-found.tsx`** personalizado para mejor UX en rutas inexistentes
8. **Separar claramente** paginas (`page.tsx`) de API routes (`route.ts`)

---

## Ejemplo Simple: File-Based Routing

```
app/
├── layout.tsx         # Layout raiz (/)
├── page.tsx           # Pagina inicio (/)
├── about/
│   └── page.tsx       # /about
├── blog/
│   ├── page.tsx       # /blog
│   └── [slug]/
│       └── page.tsx   # /blog/mi-articulo (dinamica)
├── loading.tsx        # Loading global
├── error.tsx          # Error global
└── not-found.tsx      # 404 global
```

```typescript
// app/layout.tsx - Layout raiz
import type { Metadata } from "next";
import "./globals.css";

export const metadata: Metadata = {
  title: {
    default: "Mi App",
    template: "%s | Mi App", // Titulo dinamico por pagina
  },
  description: "Aplicacion construida con Next.js 15",
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="es">
      <body>
        <header>
          <nav>
            <a href="/">Inicio</a>
            <a href="/about">Acerca</a>
            <a href="/blog">Blog</a>
          </nav>
        </header>
        <main>{children}</main>
        <footer>
          <p>Footer compartido en todas las paginas</p>
        </footer>
      </body>
    </html>
  );
}
```

```typescript
// app/page.tsx - Pagina de inicio
export default function HomePage() {
  return (
    <section>
      <h1>Bienvenido</h1>
      <p>Esta es la pagina de inicio renderizada en el servidor.</p>
    </section>
  );
}
```

```typescript
// app/loading.tsx - UI de carga
export default function Loading() {
  return (
    <div className="loading-container">
      <div className="spinner" />
      <p>Cargando...</p>
    </div>
  );
}
```

```typescript
// app/error.tsx - Manejo de errores
"use client";

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <div className="error-container">
      <h2>Ha ocurrido un error</h2>
      <p>{error.message}</p>
      <button onClick={() => reset()}>Reintentar</button>
    </div>
  );
}
```

```typescript
// app/not-found.tsx - Pagina 404
import Link from "next/link";

export default function NotFound() {
  return (
    <div>
      <h2>Pagina no encontrada</h2>
      <p>No pudimos encontrar la pagina que buscas.</p>
      <Link href="/">Volver al inicio</Link>
    </div>
  );
}
```

```typescript
// app/blog/[slug]/page.tsx - Ruta dinamica
interface Props {
  params: Promise<{ slug: string }>;
}

export default async function BlogPost({ params }: Props) {
  const { slug } = await params;

  return (
    <article>
      <h1>Articulo: {slug}</h1>
      <p>Contenido del articulo con slug dinamico.</p>
    </article>
  );
}
```

---

## Ejemplo Empresarial: Layouts Anidados y Grupos de Rutas

```
app/
├── layout.tsx                    # Layout raiz
├── page.tsx                      # /
├── (marketing)/                  # Grupo: no afecta URL
│   ├── layout.tsx                # Layout para marketing
│   ├── about/page.tsx            # /about
│   └── pricing/page.tsx          # /pricing
├── (dashboard)/                  # Grupo: no afecta URL
│   ├── layout.tsx                # Layout con sidebar
│   ├── overview/page.tsx         # /overview
│   ├── analytics/
│   │   ├── page.tsx              # /analytics
│   │   └── loading.tsx           # Loading especifico
│   └── settings/
│       ├── page.tsx              # /settings
│       ├── layout.tsx            # Sub-layout con tabs
│       ├── profile/page.tsx      # /settings/profile
│       └── security/page.tsx     # /settings/security
├── (auth)/                       # Grupo: no afecta URL
│   ├── layout.tsx                # Layout sin navbar
│   ├── login/page.tsx            # /login
│   └── register/page.tsx         # /register
└── api/
    └── health/route.ts           # /api/health
```

```typescript
// app/(dashboard)/layout.tsx - Layout del dashboard
import { Sidebar } from "@/components/layout/sidebar";
import { TopNav } from "@/components/layout/top-nav";
import { redirect } from "next/navigation";
import { getSession } from "@/lib/auth";

export default async function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  const session = await getSession();

  if (!session) {
    redirect("/login");
  }

  return (
    <div className="flex h-screen">
      <Sidebar user={session.user} />
      <div className="flex-1 flex flex-col">
        <TopNav user={session.user} />
        <main className="flex-1 overflow-auto p-6">{children}</main>
      </div>
    </div>
  );
}
```

```typescript
// app/(dashboard)/settings/layout.tsx - Sub-layout con tabs
import Link from "next/link";

const tabs = [
  { href: "/settings/profile", label: "Perfil" },
  { href: "/settings/security", label: "Seguridad" },
];

export default function SettingsLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div>
      <h1>Configuracion</h1>
      <nav className="tabs">
        {tabs.map((tab) => (
          <Link key={tab.href} href={tab.href}>
            {tab.label}
          </Link>
        ))}
      </nav>
      <div className="tab-content">{children}</div>
    </div>
  );
}
```

```typescript
// app/(auth)/layout.tsx - Layout minimalista para auth
export default function AuthLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-50">
      <div className="max-w-md w-full bg-white rounded-lg shadow p-8">
        {children}
      </div>
    </div>
  );
}
```

---

## Diagrama: Jerarquia de Renderizado

```mermaid
graph TD
    A["layout.tsx (raiz)"] --> B["loading.tsx"]
    A --> C["error.tsx"]
    A --> D["page.tsx"]

    subgraph "Jerarquia de componentes generada"
        E["RootLayout"] --> F["ErrorBoundary (error.tsx)"]
        F --> G["Suspense (loading.tsx)"]
        G --> H["Page (page.tsx)"]
    end

    subgraph "Con layout anidado"
        I["RootLayout"] --> J["DashboardLayout"]
        J --> K["ErrorBoundary"]
        K --> L["Suspense"]
        L --> M["SettingsLayout"]
        M --> N["Page"]
    end
```

---

## Tabla Comparativa: Archivos Especiales

| Archivo | Tipo Componente | Proposito | Se remonta en navegacion |
|---------|----------------|-----------|--------------------------|
| `layout.tsx` | Server (default) | UI compartida, estado persistente | No (persiste) |
| `template.tsx` | Server (default) | UI compartida, nueva instancia por ruta | Si (se remonta) |
| `page.tsx` | Server (default) | UI unica de la ruta | Si |
| `loading.tsx` | Server (default) | Skeleton/spinner durante carga | Si |
| `error.tsx` | **Client** (obligatorio) | Captura errores del segmento | Depende del error |
| `not-found.tsx` | Server (default) | UI cuando se llama notFound() | Si |
| `route.ts` | N/A (API) | Endpoint HTTP | N/A |

---

## Tabla: Tipos de Rutas

| Tipo | Sintaxis | Ejemplo URL | Ejemplo Carpeta |
|------|----------|-------------|-----------------|
| Estatica | `carpeta/page.tsx` | `/about` | `app/about/page.tsx` |
| Dinamica | `[param]/page.tsx` | `/blog/hola-mundo` | `app/blog/[slug]/page.tsx` |
| Catch-all | `[...params]/page.tsx` | `/docs/a/b/c` | `app/docs/[...slug]/page.tsx` |
| Optional catch-all | `[[...params]]/page.tsx` | `/docs` o `/docs/a/b` | `app/docs/[[...slug]]/page.tsx` |
| Grupo | `(nombre)/page.tsx` | No afecta URL | `app/(admin)/users/page.tsx` |
| Paralela | `@slot/page.tsx` | Multiples slots en un layout | `app/@modal/page.tsx` |

---

## Checklist

- [ ] Entiendo el concepto de file-based routing en App Router
- [ ] Se crear rutas estaticas, dinamicas y con catch-all
- [ ] Domino los archivos especiales: page, layout, loading, error, not-found
- [ ] Comprendo la diferencia entre layout.tsx y template.tsx
- [ ] Se usar grupos de rutas para organizacion sin afectar URLs
- [ ] Entiendo la jerarquia de renderizado de los archivos especiales
- [ ] Puedo crear layouts anidados para diferentes secciones
- [ ] Se que error.tsx debe ser un Client Component

---

## Errores Comunes en Entrevistas

| Error | Correccion |
|-------|-----------|
| "Las carpetas en app/ siempre crean rutas" | Solo si contienen page.tsx o route.ts |
| No conocer los grupos de rutas `(nombre)` | Permiten organizar sin afectar la URL |
| Confundir layout.tsx con template.tsx | Layout persiste; template se remonta |
| "error.tsx puede ser Server Component" | Debe ser Client Component obligatoriamente |
| No saber que params es async en Next.js 15 | En Next 15, params retorna una Promise |
| "loading.tsx usa useEffect" | Es un Server Component que crea un Suspense boundary automatico |

---

## Enlaces Oficiales

- [App Router - Documentacion](https://nextjs.org/docs/app)
- [Routing Fundamentals](https://nextjs.org/docs/app/building-your-application/routing)
- [File Conventions](https://nextjs.org/docs/app/api-reference/file-conventions)
- [Dynamic Routes](https://nextjs.org/docs/app/building-your-application/routing/dynamic-routes)
- [Route Groups](https://nextjs.org/docs/app/building-your-application/routing/route-groups)

---

[← Anterior: Introduccion](./01-introduccion-nextjs.md) | [Siguiente: Server Components →](./03-server-components.md)
