# 02 - Next.js App Router

## Introduccion

Next.js App Router (introducido en Next.js 13.4) es un sistema de routing basado en el sistema de archivos que soporta layouts persistentes, Server Components, streaming, parallel routes e intercepting routes. Es la forma recomendada de construir aplicaciones Next.js.

---

## Estructura de Archivos

```mermaid
graph TD
    A["app/"] --> B["layout.tsx (Root Layout)"]
    A --> C["page.tsx (/)"]
    A --> D["about/"]
    A --> E["blog/"]
    A --> F["dashboard/"]
    D --> D1["page.tsx (/about)"]
    E --> E1["page.tsx (/blog)"]
    E --> E2["[slug]/"]
    E2 --> E3["page.tsx (/blog/:slug)"]
    F --> F1["layout.tsx (Dashboard Layout)"]
    F --> F2["page.tsx (/dashboard)"]
    F --> F3["settings/"]
    F3 --> F4["page.tsx (/dashboard/settings)"]
```

---

## Archivos Especiales del App Router

| Archivo | Proposito | Scope |
|---------|-----------|-------|
| `page.tsx` | Define la UI de la ruta (hace la ruta accesible) | Ruta especifica |
| `layout.tsx` | Layout compartido (persiste entre navegaciones) | Ruta y sus hijos |
| `template.tsx` | Similar a layout pero se re-monta en cada navegacion | Ruta y sus hijos |
| `loading.tsx` | UI de carga (Suspense automatico) | Ruta y sus hijos |
| `error.tsx` | Error boundary automatico | Ruta y sus hijos |
| `not-found.tsx` | UI para rutas no encontradas | Ruta y sus hijos |
| `route.ts` | API endpoint (Route Handler) | Ruta especifica |
| `default.tsx` | Fallback para parallel routes | Slot especifico |

---

## Layout Raiz

```tsx
// app/layout.tsx - OBLIGATORIO, debe contener <html> y <body>
import type { Metadata } from "next";
import "./globals.css";

export const metadata: Metadata = {
  title: {
    template: "%s | Mi App",
    default: "Mi Aplicacion",
  },
  description: "Aplicacion con Next.js App Router",
};

interface RootLayoutProps {
  children: React.ReactNode;
}

export default function RootLayout({ children }: RootLayoutProps) {
  return (
    <html lang="es">
      <body>
        <header>
          <nav>Mi App</nav>
        </header>
        <main>{children}</main>
        <footer>2026</footer>
      </body>
    </html>
  );
}
```

---

## Pagina Basica (Server Component por Defecto)

```tsx
// app/page.tsx - Server Component
export default function HomePage() {
  return (
    <section>
      <h1>Bienvenido a la Aplicacion</h1>
      <p>Esta pagina se renderiza en el servidor.</p>
    </section>
  );
}
```

---

## Rutas Dinamicas

```tsx
// app/blog/[slug]/page.tsx
interface BlogPostPageProps {
  params: Promise<{ slug: string }>; // Next.js 15: params es Promise
}

export default async function BlogPostPage({ params }: BlogPostPageProps) {
  const { slug } = await params;
  const post = await fetchPost(slug);

  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.content}</p>
    </article>
  );
}

// Pre-generar rutas en build time (ISR/SSG)
export async function generateStaticParams() {
  const posts = await fetchAllPosts();
  return posts.map((post) => ({ slug: post.slug }));
}

// Metadata dinamica
export async function generateMetadata({ params }: BlogPostPageProps) {
  const { slug } = await params;
  const post = await fetchPost(slug);
  return { title: post.title, description: post.excerpt };
}
```

### Rutas Dinamicas Multiples

```tsx
// app/shop/[category]/[productId]/page.tsx
interface ProductPageProps {
  params: Promise<{
    category: string;
    productId: string;
  }>;
}

export default async function ProductPage({ params }: ProductPageProps) {
  const { category, productId } = await params;
  const product = await getProduct(category, productId);
  return <ProductDetail product={product} />;
}
```

### Catch-All y Optional Catch-All

```tsx
// app/docs/[...slug]/page.tsx - /docs/a, /docs/a/b, /docs/a/b/c
interface DocsPageProps {
  params: Promise<{ slug: string[] }>;
}

export default async function DocsPage({ params }: DocsPageProps) {
  const { slug } = await params;
  // /docs/react/hooks -> slug = ["react", "hooks"]
  const path = slug.join("/");
  return <Documentation path={path} />;
}

// app/docs/[[...slug]]/page.tsx - Tambien coincide con /docs (slug es undefined)
```

---

## Route Groups

```
app/
|-- (marketing)/        <-- Grupo: no afecta la URL
|   |-- layout.tsx      <-- Layout solo para marketing
|   |-- page.tsx        <-- / (raiz)
|   |-- about/
|       |-- page.tsx    <-- /about
|-- (shop)/             <-- Grupo: no afecta la URL
|   |-- layout.tsx      <-- Layout solo para shop
|   |-- products/
|       |-- page.tsx    <-- /products
|-- (auth)/
    |-- layout.tsx      <-- Layout para auth (sin header/footer)
    |-- login/
    |   |-- page.tsx    <-- /login
    |-- register/
        |-- page.tsx    <-- /register
```

```tsx
// app/(auth)/layout.tsx - Layout minimalista para autenticacion
export default function AuthLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="min-h-screen flex items-center justify-center">
      <div className="w-full max-w-md p-8 bg-white rounded-lg shadow">
        {children}
      </div>
    </div>
  );
}
```

---

## Layouts Anidados

```tsx
// app/dashboard/layout.tsx - Se anida dentro del layout raiz automaticamente
import { Sidebar } from "@/components/Sidebar";

export default function DashboardLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="grid grid-cols-[250px_1fr] min-h-screen">
      <Sidebar />
      <section className="p-6">{children}</section>
    </div>
  );
}
```

---

## Loading y Error States

```tsx
// app/dashboard/loading.tsx - Suspense automatico
export default function DashboardLoading() {
  return (
    <div className="animate-pulse space-y-4">
      <div className="h-8 bg-gray-200 rounded w-1/3" />
      <div className="h-4 bg-gray-200 rounded w-2/3" />
      <div className="h-4 bg-gray-200 rounded w-1/2" />
    </div>
  );
}
```

```tsx
// app/dashboard/error.tsx - DEBE ser Client Component
"use client";

interface ErrorProps {
  error: Error & { digest?: string };
  reset: () => void;
}

export default function DashboardError({ error, reset }: ErrorProps) {
  return (
    <div className="text-center py-10">
      <h2 className="text-xl font-bold text-red-600">Algo salio mal</h2>
      <p className="mt-2 text-gray-600">{error.message}</p>
      <button
        onClick={reset}
        className="mt-4 px-4 py-2 bg-blue-500 text-white rounded"
      >
        Intentar de nuevo
      </button>
    </div>
  );
}
```

---

## Navegacion

```tsx
// Link de Next.js - prefetch automatico en produccion
import Link from "next/link";

const Navigation = () => (
  <nav>
    <Link href="/">Inicio</Link>
    <Link href="/blog">Blog</Link>
    <Link href="/heavy-page" prefetch={false}>Pagina Pesada</Link>
  </nav>
);
```

```tsx
// Navegacion programatica (solo Client Components)
"use client";
import { useRouter, usePathname, useSearchParams } from "next/navigation";

const SearchForm = () => {
  const router = useRouter();
  const pathname = usePathname();
  const searchParams = useSearchParams();

  const handleSearch = (term: string) => {
    const params = new URLSearchParams(searchParams);
    params.set("q", term);
    router.push(`/search?${params.toString()}`);
  };

  return (
    <div>
      <p>Ruta: {pathname}</p>
      <input onChange={(e) => handleSearch(e.target.value)} />
      <button onClick={() => router.back()}>Volver</button>
    </div>
  );
};
```

---

## Parallel Routes

```tsx
// app/dashboard/layout.tsx
// @analytics y @metrics son "slots" que se renderizan en paralelo
interface DashboardLayoutProps {
  children: React.ReactNode;
  analytics: React.ReactNode;
  metrics: React.ReactNode;
}

export default function DashboardLayout({
  children,
  analytics,
  metrics,
}: DashboardLayoutProps) {
  return (
    <div className="dashboard">
      <div className="main">{children}</div>
      <div className="sidebar">
        {analytics}
        {metrics}
      </div>
    </div>
  );
}

// Estructura:
// app/dashboard/@analytics/page.tsx
// app/dashboard/@metrics/page.tsx
// app/dashboard/page.tsx
```

---

## Intercepting Routes

```
app/
|-- feed/
|   |-- page.tsx
|-- photo/
|   |-- [id]/
|       |-- page.tsx            <-- Pagina completa: /photo/123
|-- @modal/
    |-- (.)photo/
        |-- [id]/
            |-- page.tsx        <-- Modal interceptado desde feed
```

| Convencion | Intercepta |
|------------|-----------|
| `(.)` | Mismo nivel |
| `(..)` | Un nivel arriba |
| `(..)(..)` | Dos niveles arriba |
| `(...)` | Desde la raiz |

---

## Middleware

```tsx
// middleware.ts (en la raiz del proyecto)
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const token = request.cookies.get("session")?.value;
  const isAuthPage = request.nextUrl.pathname.startsWith("/login");
  const isProtected = request.nextUrl.pathname.startsWith("/dashboard");

  if (isProtected && !token) {
    return NextResponse.redirect(new URL("/login", request.url));
  }

  if (isAuthPage && token) {
    return NextResponse.redirect(new URL("/dashboard", request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*", "/login"],
};
```

---

## Diagrama de Renderizado

```mermaid
sequenceDiagram
    participant U as Usuario
    participant B as Browser
    participant S as Server

    U->>B: Navega a /dashboard
    B->>S: Request (Server Component)
    S->>S: Ejecuta layout.tsx
    S->>S: Muestra loading.tsx (streaming)
    S->>S: Ejecuta page.tsx
    S->>B: HTML + RSC Payload
    B->>U: Pagina renderizada
    Note over B: Hydration de Client Components
```

---

## Ejercicios Propuestos

### Ejercicio 1: Blog con ISR
Crea un blog con rutas dinamicas `[slug]`, `generateStaticParams`, y metadata dinamica.

### Ejercicio 2: Dashboard con Route Groups
Separa marketing, dashboard y autenticacion con Route Groups y layouts diferentes.

### Ejercicio 3: Galeria con Intercepting Routes
Crea una galeria de imagenes que abra modales con intercepting routes y muestre la pagina completa en acceso directo.

### Ejercicio 4: Multi-Idioma
Implementa routing multi-idioma con `[locale]` y middleware para deteccion automatica.

---

## FAQ

**Server Component o Client Component?**
Usa Server Components por defecto. Solo agrega `"use client"` cuando necesites interactividad (useState, onClick, etc.).

**Como manejo la autenticacion en App Router?**
Usa `middleware.ts` para proteger rutas a nivel de servidor. Complementa con verificaciones en layouts/pages.

**layout.tsx vs template.tsx?**
`layout.tsx` persiste entre navegaciones (no se re-monta). `template.tsx` se re-monta en cada navegacion (util para animaciones de entrada/salida).

---

## Recursos

- [Next.js App Router Docs](https://nextjs.org/docs/app)
- [Server Components](https://nextjs.org/docs/app/building-your-application/rendering/server-components)
- [Next.js Examples](https://github.com/vercel/next.js/tree/canary/examples)

---

> **Siguiente:** [03 - Patrones de Navegacion](./03-navegacion-patrones.md)
