# 07 - Estrategias de Rendering

[← Anterior: Middleware](./06-middleware.md) | [Siguiente: Deployment →](./08-deployment.md)

---

## Explicacion Teorica

### Rendering en Next.js 15

Next.js 15 ofrece multiples estrategias de rendering que permiten elegir **como y cuando** se genera el HTML de cada ruta. La eleccion correcta de la estrategia impacta directamente en el rendimiento, SEO y experiencia del usuario.

Las estrategias principales son:

1. **SSR (Server-Side Rendering)**: HTML generado en cada request
2. **SSG (Static Site Generation)**: HTML generado en build time
3. **ISR (Incremental Static Regeneration)**: HTML estatico que se revalida periodicamente
4. **CSR (Client-Side Rendering)**: HTML generado en el navegador
5. **Streaming**: HTML enviado progresivamente con Suspense
6. **PPR (Partial Prerendering)**: Combina contenido estatico y dinamico en una ruta (experimental)

### Ciclo de Rendering

```mermaid
flowchart TD
    A[Request del usuario] --> B{Tipo de rendering}

    B -->|SSG| C[HTML pre-generado en build]
    B -->|ISR| D[HTML cacheado + revalidacion]
    B -->|SSR| E[HTML generado en cada request]
    B -->|CSR| F[HTML minimo + JS del cliente]
    B -->|Streaming| G[HTML enviado progresivamente]
    B -->|PPR| H[Shell estatico + holes dinamicos]

    C --> I[Respuesta inmediata]
    D --> I
    E --> J[Respuesta con latencia del servidor]
    F --> K[Respuesta rapida, contenido tardio]
    G --> L[Respuesta progresiva]
    H --> M[Shell inmediato + streaming de dinamico]

    style C fill:#27ae60,color:#fff
    style D fill:#f39c12,color:#fff
    style E fill:#3498db,color:#fff
    style F fill:#e67e22,color:#fff
    style G fill:#9b59b6,color:#fff
    style H fill:#e74c3c,color:#fff
```

### SSR (Server-Side Rendering)

El HTML se genera en el servidor **en cada request**. Util para datos que cambian frecuentemente o son personalizados por usuario.

En Next.js 15, una ruta se vuelve SSR automaticamente cuando:
- Usa `cookies()` o `headers()`
- Usa `searchParams`
- Usa fetch con `cache: 'no-store'` o sin opcion de cache
- Usa `unstable_noStore()`

### SSG (Static Site Generation)

El HTML se genera **una vez en build time** y se sirve como archivo estatico. Es la estrategia mas rapida posible.

Una ruta es SSG cuando:
- No usa funciones dinamicas
- Todos los fetch usan `cache: 'force-cache'`
- Exporta `generateStaticParams` para rutas dinamicas

### ISR (Incremental Static Regeneration)

Combina los beneficios de SSG con actualizaciones periodicas. La pagina se genera estaticamente pero se **revalida** despues de un periodo de tiempo.

### Streaming con Suspense

Permite enviar HTML al cliente de forma progresiva. Las partes lentas de la pagina se envian cuando estan listas, mientras el usuario ya puede ver el resto.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Servidor

    Note over C,S: Rendering Tradicional (SSR)
    C->>S: Request
    S->>S: Renderizar TODO el HTML
    S-->>C: HTML completo (espera total)

    Note over C,S: Streaming con Suspense
    C->>S: Request
    S-->>C: Shell HTML + Fallbacks
    S->>S: Renderizar parte lenta
    S-->>C: Chunk 1 (reemplaza fallback 1)
    S->>S: Renderizar otra parte
    S-->>C: Chunk 2 (reemplaza fallback 2)
```

### Partial Prerendering (PPR) - Experimental

PPR es una estrategia experimental en Next.js 15 que permite que una **misma ruta** tenga partes estaticas y partes dinamicas. El shell estatico se sirve inmediatamente desde el CDN, y los "holes" dinamicos se llenan via streaming.

```mermaid
graph TD
    subgraph "Partial Prerendering"
        A[Ruta /dashboard] --> B[Shell Estatico - CDN]
        A --> C[Hole 1: Datos del usuario - Streaming]
        A --> D[Hole 2: Notificaciones - Streaming]
        A --> E[Hole 3: Estadisticas - Streaming]
    end

    B --> F[Servido inmediatamente]
    C --> G[Llena via Suspense]
    D --> G
    E --> G

    style B fill:#27ae60,color:#fff
    style C fill:#e67e22,color:#fff
    style D fill:#e67e22,color:#fff
    style E fill:#e67e22,color:#fff
```

---

## Cuando Usar / Cuando NO Usar

### SSG - Cuando usar

- Landing pages, paginas de marketing
- Documentacion, blogs con contenido que cambia raramente
- Paginas que no dependen de datos del usuario

### SSR - Cuando usar

- Paginas con datos personalizados por usuario
- Dashboards con datos en tiempo real
- Paginas que necesitan leer cookies/headers

### ISR - Cuando usar

- E-commerce (catalogo de productos)
- CMS con contenido que se actualiza periodicamente
- Paginas con mucho trafico y datos semi-estaticos

### Streaming - Cuando usar

- Paginas con multiples secciones independientes
- Cuando parte de la pagina es lenta pero el resto es rapido
- Dashboards con varios widgets de datos

### CSR - Cuando usar

- Componentes interactivos (formularios, drag & drop)
- Datos que cambian por interaccion del usuario
- Widgets que no necesitan SEO

---

## Ventajas y Desventajas

| Estrategia | Ventajas | Desventajas |
|------------|----------|-------------|
| SSG | Mas rapido, CDN-friendly, mejor SEO | Sin datos dinamicos, rebuild para cambios |
| SSR | Datos siempre frescos, personalizacion | Mayor latencia, mas carga en servidor |
| ISR | Balance rendimiento/frescura | Datos potencialmente stale, complejidad |
| Streaming | UX progresiva, TTFB rapido | Mas complejo, requiere Suspense boundaries |
| CSR | Interactividad total | Sin SEO, bundle grande, loading spinners |
| PPR | Lo mejor de estatico y dinamico | Experimental, requiere planificacion |

---

## Errores Comunes

### 1. No entender cuando una ruta se vuelve dinamica

```typescript
// Esta ruta es DINAMICA porque usa cookies()
import { cookies } from "next/headers";

export default async function Page() {
  const cookieStore = await cookies(); // Hace la ruta SSR
  const theme = cookieStore.get("theme");
  return <div>Tema: {theme?.value}</div>;
}

// Esta ruta es ESTATICA porque no usa funciones dinamicas
export default async function Page() {
  const res = await fetch("https://api.ejemplo.com/config", {
    cache: "force-cache",
  });
  const config = await res.json();
  return <div>Config: {config.appName}</div>;
}
```

### 2. No usar Suspense para streaming

```typescript
// ERROR: Sin Suspense, la pagina espera a todos los datos
export default async function Dashboard() {
  const users = await getUsers();       // 2 segundos
  const analytics = await getAnalytics(); // 5 segundos
  // Total: 7 segundos antes de ver algo

  return (
    <div>
      <UserList users={users} />
      <Analytics data={analytics} />
    </div>
  );
}

// CORRECTO: Con Suspense, el usuario ve contenido progresivamente
import { Suspense } from "react";

async function UserList() {
  const users = await getUsers(); // 2 segundos
  return <div>{users.map((u) => <p key={u.id}>{u.name}</p>)}</div>;
}

async function Analytics() {
  const data = await getAnalytics(); // 5 segundos
  return <div>{/* analytics charts */}</div>;
}

export default function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1> {/* Visible inmediatamente */}

      <Suspense fallback={<p>Cargando usuarios...</p>}>
        <UserList /> {/* Visible a los 2 segundos */}
      </Suspense>

      <Suspense fallback={<p>Cargando analiticas...</p>}>
        <Analytics /> {/* Visible a los 5 segundos */}
      </Suspense>
    </div>
  );
}
```

### 3. Confundir SSR con Server Components

```typescript
// Server Components != SSR
// Server Components: Se ejecutan en servidor, NO envian JS al cliente
// SSR: Renderiza HTML en servidor, LUEGO hidrata en cliente

// Un Server Component puede ser SSG, ISR o SSR dependiendo de los datos
// Un Client Component tambien pasa por SSR (pre-rendering) + hidratacion

// Server Component + SSG (estatico)
export default async function Page() {
  const data = await fetch("https://api.com/data", { cache: "force-cache" });
  return <div>{/* ... */}</div>;
}

// Server Component + SSR (dinamico)
export default async function Page() {
  const data = await fetch("https://api.com/data", { cache: "no-store" });
  return <div>{/* ... */}</div>;
}
```

### 4. Poner loading.tsx en la raiz esperando que funcione para todo

```typescript
// loading.tsx funciona por SEGMENTO de ruta
// app/loading.tsx          -> Loading para /
// app/dashboard/loading.tsx -> Loading para /dashboard y sub-rutas

// Si quieres loading granular, coloca loading.tsx en cada segmento
// que tenga data fetching significativo
```

---

## Mejores Practicas

1. **Preferir SSG/ISR** cuando sea posible para mejor rendimiento
2. **Usar Suspense boundaries** para streaming en paginas con datos lentos
3. **Colocar loading.tsx** en segmentos con data fetching significativo
4. **Usar Promise.all** para evitar waterfalls secuenciales
5. **No hacer toda la pagina dinamica** por una sola cookie/header
6. **Separar contenido estatico de dinamico** con composicion de componentes
7. **Usar generateStaticParams** para pre-generar rutas dinamicas
8. **Medir con Web Vitals** para validar la estrategia elegida

---

## Ejemplo Simple: Diferentes Estrategias

```typescript
// app/static-page/page.tsx - SSG (Static Site Generation)
export default async function StaticPage() {
  const res = await fetch("https://api.ejemplo.com/config", {
    cache: "force-cache", // Cacheado en build time
  });
  const config = await res.json();

  return (
    <div>
      <h1>Pagina Estatica (SSG)</h1>
      <p>Generada en build time. No cambia hasta el proximo deploy.</p>
      <p>App: {config.appName}</p>
    </div>
  );
}
```

```typescript
// app/dynamic-page/page.tsx - SSR (Server-Side Rendering)
import { cookies } from "next/headers";

export default async function DynamicPage() {
  const cookieStore = await cookies();
  const userId = cookieStore.get("userId")?.value;

  const res = await fetch(`https://api.ejemplo.com/users/${userId}`, {
    cache: "no-store", // Siempre fresco
  });
  const user = await res.json();

  return (
    <div>
      <h1>Pagina Dinamica (SSR)</h1>
      <p>Generada en cada request. Datos personalizados.</p>
      <p>Bienvenido, {user.name}</p>
    </div>
  );
}
```

```typescript
// app/isr-page/page.tsx - ISR (Incremental Static Regeneration)
export default async function ISRPage() {
  const res = await fetch("https://api.ejemplo.com/products", {
    next: { revalidate: 3600 }, // Revalidar cada hora
  });
  const products = await res.json();

  return (
    <div>
      <h1>Pagina ISR</h1>
      <p>Estatica pero se revalida cada hora.</p>
      <p>Productos: {products.length}</p>
    </div>
  );
}
```

```typescript
// app/streaming-page/page.tsx - Streaming con Suspense
import { Suspense } from "react";

async function SlowComponent() {
  const res = await fetch("https://api.ejemplo.com/slow-data", {
    cache: "no-store",
  });
  const data = await res.json();
  return <div>Datos lentos: {JSON.stringify(data)}</div>;
}

async function FastComponent() {
  const res = await fetch("https://api.ejemplo.com/fast-data", {
    cache: "force-cache",
  });
  const data = await res.json();
  return <div>Datos rapidos: {JSON.stringify(data)}</div>;
}

export default function StreamingPage() {
  return (
    <div>
      <h1>Pagina con Streaming</h1>

      <Suspense fallback={<p>Cargando rapido...</p>}>
        <FastComponent />
      </Suspense>

      <Suspense fallback={<p>Cargando lento...</p>}>
        <SlowComponent />
      </Suspense>
    </div>
  );
}
```

---

## Ejemplo Empresarial: Dashboard con Streaming y PPR

```typescript
// app/dashboard/page.tsx - Dashboard empresarial con streaming
import { Suspense } from "react";
import {
  RevenueChart,
  RevenueChartSkeleton,
} from "@/components/dashboard/revenue-chart";
import {
  RecentOrders,
  RecentOrdersSkeleton,
} from "@/components/dashboard/recent-orders";
import {
  TopProducts,
  TopProductsSkeleton,
} from "@/components/dashboard/top-products";
import { KPICards, KPICardsSkeleton } from "@/components/dashboard/kpi-cards";

export default function DashboardPage() {
  return (
    <div className="space-y-6">
      <h1 className="text-2xl font-bold">Dashboard</h1>

      {/* KPIs - Datos criticos, se muestran primero */}
      <Suspense fallback={<KPICardsSkeleton />}>
        <KPICards />
      </Suspense>

      <div className="grid grid-cols-2 gap-6">
        {/* Grafico de ingresos - Datos mas lentos */}
        <Suspense fallback={<RevenueChartSkeleton />}>
          <RevenueChart />
        </Suspense>

        {/* Productos top - Datos semi-lentos */}
        <Suspense fallback={<TopProductsSkeleton />}>
          <TopProducts />
        </Suspense>
      </div>

      {/* Ordenes recientes - Datos dinamicos */}
      <Suspense fallback={<RecentOrdersSkeleton />}>
        <RecentOrders />
      </Suspense>
    </div>
  );
}
```

```typescript
// components/dashboard/kpi-cards.tsx - Server Component asincrono
interface KPI {
  label: string;
  value: string;
  change: number;
}

async function getKPIs(): Promise<KPI[]> {
  const res = await fetch(`${process.env.API_URL}/dashboard/kpis`, {
    next: { revalidate: 300, tags: ["dashboard-kpis"] }, // ISR: 5 min
  });
  if (!res.ok) throw new Error("Error obteniendo KPIs");
  return res.json();
}

export async function KPICards() {
  const kpis = await getKPIs();

  return (
    <div className="grid grid-cols-4 gap-4">
      {kpis.map((kpi) => (
        <div key={kpi.label} className="bg-white rounded-lg shadow p-4">
          <p className="text-sm text-gray-500">{kpi.label}</p>
          <p className="text-2xl font-bold">{kpi.value}</p>
          <p className={kpi.change >= 0 ? "text-green-600" : "text-red-600"}>
            {kpi.change >= 0 ? "+" : ""}{kpi.change}%
          </p>
        </div>
      ))}
    </div>
  );
}

export function KPICardsSkeleton() {
  return (
    <div className="grid grid-cols-4 gap-4">
      {[1, 2, 3, 4].map((i) => (
        <div key={i} className="bg-gray-200 rounded-lg h-24 animate-pulse" />
      ))}
    </div>
  );
}
```

```typescript
// components/dashboard/revenue-chart.tsx
async function getRevenueData() {
  const res = await fetch(`${process.env.API_URL}/dashboard/revenue`, {
    next: { revalidate: 600, tags: ["dashboard-revenue"] },
  });
  if (!res.ok) throw new Error("Error obteniendo ingresos");
  return res.json();
}

export async function RevenueChart() {
  const data = await getRevenueData();

  return (
    <div className="bg-white rounded-lg shadow p-6">
      <h2 className="text-lg font-semibold mb-4">Ingresos Mensuales</h2>
      <div className="h-64">
        {/* Aqui iria un componente de grafico como recharts */}
        <pre className="text-xs">{JSON.stringify(data, null, 2)}</pre>
      </div>
    </div>
  );
}

export function RevenueChartSkeleton() {
  return (
    <div className="bg-white rounded-lg shadow p-6">
      <div className="h-6 w-48 bg-gray-200 rounded animate-pulse mb-4" />
      <div className="h-64 bg-gray-100 rounded animate-pulse" />
    </div>
  );
}
```

```typescript
// app/blog/[slug]/page.tsx - SSG con generateStaticParams
interface Post {
  slug: string;
  title: string;
  content: string;
}

// Pre-generar paginas en build time
export async function generateStaticParams() {
  const res = await fetch(`${process.env.API_URL}/posts`, {
    cache: "force-cache",
  });
  const posts: Post[] = await res.json();

  return posts.map((post) => ({
    slug: post.slug,
  }));
}

export default async function BlogPost({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;

  const res = await fetch(`${process.env.API_URL}/posts/${slug}`, {
    next: { revalidate: 3600, tags: [`post-${slug}`] },
  });

  if (!res.ok) {
    const { notFound } = await import("next/navigation");
    notFound();
  }

  const post: Post = await res.json();

  return (
    <article className="max-w-3xl mx-auto">
      <h1 className="text-3xl font-bold">{post.title}</h1>
      <div dangerouslySetInnerHTML={{ __html: post.content }} />
    </article>
  );
}
```

---

## Tabla Comparativa: Estrategias de Rendering

| Estrategia | TTFB | FCP | SEO | Datos frescos | Carga servidor | Interactividad |
|------------|------|-----|-----|---------------|----------------|----------------|
| SSG | Excelente | Excelente | Excelente | No (build time) | Ninguna | No (sin JS) |
| ISR | Excelente | Excelente | Excelente | Periodicamente | Baja | No (sin JS) |
| SSR | Medio | Bueno | Excelente | Siempre | Alta | Tras hidratacion |
| CSR | Excelente | Pobre | Pobre | Segun implementacion | Ninguna | Si |
| Streaming | Excelente | Bueno | Excelente | Segun fetch | Media | Progresiva |
| PPR | Excelente | Excelente | Excelente | Parcialmente | Baja | Progresiva |

---

## Tabla: Funciones que Hacen una Ruta Dinamica

| Funcion/API | Efecto | Alternativa estatica |
|-------------|--------|---------------------|
| `cookies()` | Ruta dinamica (SSR) | Leer cookie en middleware y pasar via header |
| `headers()` | Ruta dinamica (SSR) | Evitar si no es necesario |
| `searchParams` | Ruta dinamica (SSR) | Usar rutas estaticas con generateStaticParams |
| `fetch({ cache: 'no-store' })` | Ruta dinamica (SSR) | Usar `revalidate` o `force-cache` |
| `unstable_noStore()` | Ruta dinamica (SSR) | Separar en componente con Suspense |
| Sin opcion de cache (Next 15) | Ruta dinamica (SSR) | Agregar `cache: 'force-cache'` |

---

## Diagrama: Decision de Estrategia de Rendering

```mermaid
flowchart TD
    A[Nueva pagina] --> B{Los datos cambian?}
    B -->|Nunca| C[SSG - force-cache]
    B -->|Periodicamente| D{Cada cuanto?}
    B -->|En cada request| E{Datos personalizados?}
    B -->|Por usuario| F[SSR + cookies/headers]

    D -->|Minutos/Horas| G[ISR - revalidate: N]
    D -->|Cuando un admin publica| H[On-demand - revalidateTag]

    E -->|No| I[ISR con revalidacion corta]
    E -->|Si| F

    C --> J{Partes lentas?}
    G --> J
    I --> J
    F --> J

    J -->|Si| K[Suspense + Streaming]
    J -->|No| L[Rendering normal]

    style C fill:#27ae60,color:#fff
    style G fill:#f39c12,color:#fff
    style F fill:#3498db,color:#fff
    style K fill:#9b59b6,color:#fff
```

---

## Checklist

- [ ] Entiendo las diferencias entre SSG, SSR, ISR, CSR y Streaming
- [ ] Se identificar que hace una ruta dinamica vs estatica
- [ ] Puedo implementar streaming con Suspense boundaries
- [ ] Se usar generateStaticParams para pre-generar rutas dinamicas
- [ ] Comprendo el concepto de Partial Prerendering (PPR)
- [ ] Puedo crear skeleton/fallback components para loading states
- [ ] Se elegir la estrategia correcta segun el caso de uso
- [ ] Entiendo la diferencia entre Server Components y SSR

---

## Errores Comunes en Entrevistas

| Error | Correccion |
|-------|-----------|
| "SSG no soporta actualizaciones" | ISR permite revalidar paginas estaticas |
| "SSR es lo mismo que Server Components" | SSR es una estrategia de rendering; RSC es un modelo de componentes |
| "Streaming solo funciona con SSR" | Funciona con cualquier Server Component asincrono |
| "Suspense es solo para lazy loading" | En Next.js, Suspense habilita streaming de Server Components |
| No conocer generateStaticParams | Es esencial para pre-generar rutas dinamicas (SSG) |
| "PPR esta listo para produccion" | Es experimental en Next.js 15 |
| "loading.tsx es lo mismo que Suspense" | loading.tsx crea un Suspense boundary automatico por segmento de ruta |

---

## Enlaces Oficiales

- [Rendering - Documentacion](https://nextjs.org/docs/app/building-your-application/rendering)
- [Static and Dynamic Rendering](https://nextjs.org/docs/app/building-your-application/rendering/server-components#static-rendering-default)
- [Streaming with Suspense](https://nextjs.org/docs/app/building-your-application/routing/loading-ui-and-streaming)
- [generateStaticParams](https://nextjs.org/docs/app/api-reference/functions/generate-static-params)
- [Partial Prerendering](https://nextjs.org/docs/app/building-your-application/rendering/partial-prerendering)

---

[← Anterior: Middleware](./06-middleware.md) | [Siguiente: Deployment →](./08-deployment.md)
