# 02 - Cheatsheet: Next.js 15

[<< Anterior: React Hooks](./01-react-hooks.md) | [Siguiente: TypeScript React >>](./03-typescript-react.md)

---

## Explicacion Teorica

**Next.js 15** es el framework de React para produccion desarrollado por Vercel. Incorpora el **App Router** basado en el sistema de archivos, **React Server Components (RSC)** por defecto, **Server Actions** para mutaciones, y un sistema de caching granular. Next.js 15 introduce mejoras significativas en rendimiento, Partial Prerendering (PPR), y mejor integracion con el ecosistema React 19.

El App Router reemplaza al Pages Router como la arquitectura recomendada. Cada carpeta dentro de `app/` define un segmento de ruta, y archivos especiales como `page.tsx`, `layout.tsx`, `loading.tsx` y `error.tsx` controlan el comportamiento de cada segmento.

---

## Cuando Usar / Cuando NO Usar

### Usar Next.js cuando:
- Necesitas SEO y rendimiento con SSR/SSG
- Tu aplicacion requiere rutas dinamicas y estaticas
- Quieres Server Components para reducir JavaScript del cliente
- Necesitas un backend ligero (API Routes, Server Actions)
- Requieres optimizacion automatica de imagenes y fuentes

### NO usar Next.js cuando:
- Es una SPA pura sin necesidad de SEO
- El proyecto es un widget embebido
- No necesitas renderizado del servidor
- El equipo no tiene experiencia con SSR y plazos son cortos

---

## Ventajas y Desventajas

| Ventajas | Desventajas |
|----------|-------------|
| SSR/SSG/ISR integrado | Curva de aprendizaje con App Router |
| React Server Components | Vendor lock-in con Vercel para features avanzadas |
| Optimizacion automatica | Complejidad del sistema de caching |
| File-system routing | Build times largos en proyectos grandes |
| Streaming y Suspense nativos | Debugging mas complejo en server/client |
| Server Actions para mutaciones | Migracion de Pages Router costosa |

---

## Estructura del App Router

```
app/
  layout.tsx          # Layout raiz (obligatorio)
  page.tsx            # Ruta /
  loading.tsx         # UI de carga (Suspense)
  error.tsx           # Boundary de error
  not-found.tsx       # Pagina 404
  global-error.tsx    # Error boundary global
  dashboard/
    layout.tsx        # Layout anidado
    page.tsx          # Ruta /dashboard
    [id]/
      page.tsx        # Ruta /dashboard/:id
    @modal/
      (.)edit/
        page.tsx      # Ruta interceptada para modal
  api/
    users/
      route.ts        # API Route: /api/users
  (auth)/
    login/
      page.tsx        # Grupo de rutas (sin afectar URL)
    register/
      page.tsx
```

---

## Archivos Especiales

| Archivo | Proposito | Server/Client |
|---------|-----------|---------------|
| `layout.tsx` | UI compartida, no se re-renderiza en navegacion | Server |
| `page.tsx` | UI unica de la ruta, hace la ruta accesible | Server |
| `loading.tsx` | UI de fallback con Suspense automatico | Server |
| `error.tsx` | Error boundary para el segmento | **Client** |
| `not-found.tsx` | UI para `notFound()` | Server |
| `route.ts` | API endpoint (GET, POST, etc.) | Server |
| `template.tsx` | Similar a layout pero se re-monta | Server |
| `default.tsx` | Fallback para parallel routes | Server |

---

## Routing

### Links y Navegacion

```typescript
// Link component
import Link from 'next/link';
<Link href="/dashboard">Dashboard</Link>
<Link href={`/posts/${post.id}`}>Ver post</Link>
<Link href="/about" prefetch={false}>About</Link>

// Navegacion programatica (solo Client Components)
'use client';
import { useRouter, usePathname, useSearchParams } from 'next/navigation';

function Navigation() {
  const router = useRouter();
  const pathname = usePathname();
  const searchParams = useSearchParams();

  router.push('/dashboard');
  router.replace('/login');
  router.back();
  router.refresh(); // Re-fetch server components
}
```

### Rutas Dinamicas

```typescript
// app/blog/[slug]/page.tsx
type Props = { params: Promise<{ slug: string }> };

export default async function BlogPost({ params }: Props) {
  const { slug } = await params;
  const post = await getPost(slug);
  return <Article post={post} />;
}

// Generar rutas estaticas
export async function generateStaticParams() {
  const posts = await getPosts();
  return posts.map(post => ({ slug: post.slug }));
}

// app/shop/[...categories]/page.tsx - Catch-all
type Props = { params: Promise<{ categories: string[] }> };

// app/shop/[[...categories]]/page.tsx - Optional catch-all
```

---

## Data Fetching

### Server Components (fetch directo)

```typescript
// app/users/page.tsx - Server Component por defecto
async function UsersPage() {
  // Cacheado por defecto en Next.js 15
  const users = await fetch('https://api.example.com/users', {
    next: { revalidate: 3600 }, // ISR: revalidar cada hora
  }).then(res => res.json());

  return <UserList users={users} />;
}

// Sin cache
const data = await fetch(url, { cache: 'no-store' });

// Cache estatico (por defecto)
const data = await fetch(url, { cache: 'force-cache' });

// Tags para revalidacion on-demand
const data = await fetch(url, { next: { tags: ['users'] } });
```

### Revalidacion On-Demand

```typescript
// app/api/revalidate/route.ts
import { revalidateTag, revalidatePath } from 'next/cache';

export async function POST(request: Request) {
  const { tag } = await request.json();
  revalidateTag(tag);       // Revalidar por tag
  revalidatePath('/users'); // Revalidar por ruta
  return Response.json({ revalidated: true });
}
```

---

## Server Actions

```typescript
// app/actions/user.ts
'use server';

import { revalidatePath } from 'next/cache';
import { redirect } from 'next/navigation';
import { z } from 'zod';

const CreateUserSchema = z.object({
  name: z.string().min(2),
  email: z.string().email(),
});

export async function createUser(formData: FormData) {
  const parsed = CreateUserSchema.safeParse({
    name: formData.get('name'),
    email: formData.get('email'),
  });

  if (!parsed.success) {
    return { error: parsed.error.flatten().fieldErrors };
  }

  await db.user.create({ data: parsed.data });
  revalidatePath('/users');
  redirect('/users');
}

// Uso en Server Component
function CreateUserForm() {
  return (
    <form action={createUser}>
      <input name="name" required />
      <input name="email" type="email" required />
      <button type="submit">Crear</button>
    </form>
  );
}

// Uso en Client Component con useActionState
'use client';
import { useActionState } from 'react';

function CreateUserForm() {
  const [state, formAction, isPending] = useActionState(createUser, null);

  return (
    <form action={formAction}>
      <input name="name" required />
      {state?.error?.name && <p>{state.error.name}</p>}
      <input name="email" type="email" required />
      {state?.error?.email && <p>{state.error.email}</p>}
      <button disabled={isPending}>
        {isPending ? 'Creando...' : 'Crear'}
      </button>
    </form>
  );
}
```

---

## Middleware

```typescript
// middleware.ts (raiz del proyecto)
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;

  // Redireccion
  if (pathname === '/old-page') {
    return NextResponse.redirect(new URL('/new-page', request.url));
  }

  // Proteger rutas
  const token = request.cookies.get('session')?.value;
  if (pathname.startsWith('/dashboard') && !token) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  // Agregar headers
  const response = NextResponse.next();
  response.headers.set('x-custom-header', 'valor');

  // Rewrite (proxy interno)
  if (pathname.startsWith('/api/proxy')) {
    return NextResponse.rewrite(new URL('/api/internal', request.url));
  }

  return response;
}

export const config = {
  matcher: [
    '/((?!_next/static|_next/image|favicon.ico).*)',
  ],
};
```

---

## Diagrama: Flujo de Renderizado

```mermaid
graph TD
    A[Request del cliente] --> B[Middleware]
    B --> C{Tipo de ruta?}
    C -->|Pagina| D[Layout + Page]
    C -->|API| E[Route Handler]
    D --> F{Server o Client Component?}
    F -->|Server| G[Render en servidor]
    F -->|Client| H[Enviar JS al cliente]
    G --> I[HTML + RSC Payload]
    I --> J[Streaming al cliente]
    J --> K[Hydration selectiva]
    H --> K
    K --> L[Pagina interactiva]
```

```mermaid
graph LR
    subgraph Caching
        A[Full Route Cache] --> B[Data Cache]
        B --> C[Request Memoization]
        D[Router Cache] --> A
    end
    E[revalidatePath] -->|Invalida| A
    F[revalidateTag] -->|Invalida| B
    G[router.refresh] -->|Invalida| D
```

---

## Ejemplo Empresarial: Dashboard con Streaming

```typescript
// app/dashboard/layout.tsx
import { Sidebar } from '@/components/sidebar';

export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div className="flex h-screen">
      <Sidebar />
      <main className="flex-1 overflow-auto p-6">{children}</main>
    </div>
  );
}

// app/dashboard/page.tsx
import { Suspense } from 'react';
import { MetricsCards } from './metrics-cards';
import { RecentOrders } from './recent-orders';
import { RevenueChart } from './revenue-chart';
import { CardsSkeleton, TableSkeleton, ChartSkeleton } from '@/components/skeletons';

export default function DashboardPage() {
  return (
    <div className="space-y-6">
      <h1 className="text-2xl font-bold">Dashboard</h1>
      <Suspense fallback={<CardsSkeleton />}>
        <MetricsCards />
      </Suspense>
      <div className="grid grid-cols-2 gap-6">
        <Suspense fallback={<ChartSkeleton />}>
          <RevenueChart />
        </Suspense>
        <Suspense fallback={<TableSkeleton />}>
          <RecentOrders />
        </Suspense>
      </div>
    </div>
  );
}
```

---

## Errores Comunes

1. **Usar hooks en Server Components** - `useState`, `useEffect` solo funcionan en Client Components
2. **No marcar `'use client'`** - Olvidar la directiva cuando se usan hooks o eventos del navegador
3. **Serializar funciones en RSC** - No se pueden pasar funciones de Server a Client Components como props
4. **Ignorar el cache** - No entender que `fetch` tiene cache por defecto
5. **Middleware pesado** - Ejecutar logica costosa (DB queries) en middleware

---

## Buenas Practicas

1. **Mantener Client Components en las hojas** del arbol de componentes
2. **Usar Suspense boundaries** para streaming granular
3. **Validar Server Actions** con Zod siempre
4. **Prefetch estrategico** con `<Link prefetch>` solo en rutas probables
5. **Separar Server y Client** con archivos claros
6. **Usar `loading.tsx`** para feedback inmediato de navegacion
7. **Configurar `matcher` en middleware** para evitar ejecucion innecesaria
8. **Usar `generateStaticParams`** para pre-renderizar rutas dinamicas conocidas

---

## Tabla Comparativa: Estrategias de Rendering

| Estrategia | Cuando usar | Ejemplo | Config |
|------------|-------------|---------|--------|
| SSG (Static) | Contenido que no cambia | Blog, docs | `generateStaticParams` |
| SSR (Dynamic) | Datos por request | Dashboard | `cache: 'no-store'` |
| ISR | Contenido que cambia poco | E-commerce | `next: { revalidate: 60 }` |
| Streaming | Contenido parcialmente lento | Dashboard mixto | `<Suspense>` |
| CSR | Interactividad pura | Chat, editor | `'use client'` + `useEffect` |

---

## Checklist Next.js 15

- [ ] App Router configurado con `layout.tsx` raiz
- [ ] Server Components usados por defecto, `'use client'` solo donde es necesario
- [ ] Metadata configurada con `generateMetadata` o exportacion estatica
- [ ] `loading.tsx` en rutas que cargan datos
- [ ] `error.tsx` en segmentos criticos
- [ ] Server Actions validadas con Zod
- [ ] Middleware configurado con matcher apropiado
- [ ] Imagenes optimizadas con `next/image`
- [ ] Variables de entorno separadas (NEXT_PUBLIC_ vs server-only)
- [ ] Estrategia de caching definida por ruta

---

## Errores Comunes en Entrevistas

1. **No diferenciar Server vs Client Components** - Es la pregunta mas comun en entrevistas Next.js
2. **Confundir Pages Router con App Router** - Son arquitecturas diferentes
3. **No explicar el sistema de caching** - Tiene 4 capas distintas
4. **Ignorar Streaming** - Es clave para entender el rendimiento moderno
5. **No saber cuando usar Server Actions vs API Routes** - Actions para mutaciones, Routes para APIs publicas

---

## Enlaces Oficiales

- [Next.js Documentation](https://nextjs.org/docs)
- [App Router](https://nextjs.org/docs/app)
- [Server Actions](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations)
- [Caching in Next.js](https://nextjs.org/docs/app/building-your-application/caching)
- [Middleware](https://nextjs.org/docs/app/building-your-application/routing/middleware)

---

[<< Anterior: React Hooks](./01-react-hooks.md) | [Siguiente: TypeScript React >>](./03-typescript-react.md)
