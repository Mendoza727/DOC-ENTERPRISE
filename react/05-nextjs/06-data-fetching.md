# 05 - Data Fetching

[← Anterior: Server Actions](./04-server-actions.md) | [Siguiente: Middleware →](./06-middleware.md)

---

## Explicacion Teorica

### Data Fetching en Next.js 15

Next.js 15 introduce un modelo de data fetching centrado en **Server Components** y la API nativa `fetch` extendida. El framework extiende `fetch` para agregar funcionalidades de **caching** y **revalidacion** que permiten controlar como y cuando se actualizan los datos.

El cambio mas importante en Next.js 15 respecto a la version 14 es que **fetch ya no cachea por defecto**. Esto significa que cada peticion es dinamica a menos que se especifique explicitamente una estrategia de cache.

### Modelo de Caching

```mermaid
flowchart TD
    A[fetch en Server Component] --> B{Opcion de cache}
    B -->|"cache: 'force-cache'"| C[Cacheado indefinidamente]
    B -->|"cache: 'no-store'"| D[Siempre dinamico]
    B -->|Sin opcion - Next.js 15| D
    B -->|"next: { revalidate: N }"| E["ISR: Revalida cada N segundos"]
    B -->|"next: { tags: ['tag'] }"| F[Cache con tag para revalidacion on-demand]

    C --> G[Estatico en build time]
    D --> H[Dinamico en cada request]
    E --> I[Estatico + revalidacion periodica]
    F --> J[Estatico + revalidacion manual]

    style A fill:#0070f3,color:#fff
    style C fill:#27ae60,color:#fff
    style D fill:#e74c3c,color:#fff
    style E fill:#f39c12,color:#fff
    style F fill:#9b59b6,color:#fff
```

### Estrategias de Revalidacion

Existen dos estrategias principales de revalidacion:

1. **Time-based (ISR)**: El cache se invalida automaticamente despues de un periodo de tiempo
2. **On-demand**: El cache se invalida manualmente mediante `revalidatePath` o `revalidateTag`

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Servidor Next.js
    participant Cache as Cache
    participant API as API Externa

    Note over C,API: ISR (Incremental Static Regeneration)
    C->>S: Request /productos
    S->>Cache: Buscar cache
    Cache-->>S: Hit (no expirado)
    S-->>C: HTML cacheado

    Note over C,API: Cache expirado (revalidate: 60)
    C->>S: Request /productos
    S->>Cache: Buscar cache
    Cache-->>S: Stale (expirado)
    S-->>C: HTML stale (servido inmediatamente)
    S->>API: Regenerar en background
    API-->>S: Datos frescos
    S->>Cache: Actualizar cache

    Note over C,API: On-demand revalidation
    C->>S: Server Action (crear producto)
    S->>API: POST /productos
    S->>Cache: revalidateTag('products')
    Cache-->>Cache: Invalida entradas con tag
    S-->>C: Redirect con datos frescos
```

---

## Cuando Usar / Cuando NO Usar

### Cuando usar fetch en Server Components

- **Datos que vienen de APIs externas** o backend propio
- **Contenido que necesita SEO** (renderizado en servidor)
- **Datos que se pueden cachear** para mejor rendimiento
- **Peticiones que necesitan secrets** (API keys, tokens)

### Cuando NO usar fetch en Server Components

- **Datos que dependen de interaccion del usuario** (usar Client Component)
- **Real-time data** (usar WebSockets, SWR o React Query en cliente)
- **Datos que cambian por cada usuario en tiempo real** (usar cliente con polling)

### Cuando usar ISR

- **Blogs, e-commerce, CMS** - Contenido que cambia periodicamente
- **Paginas con mucho trafico** - Reducir carga del servidor
- **Datos que toleran estar ligeramente desactualizados**

### Cuando usar on-demand revalidation

- **Despues de mutaciones** (crear, editar, eliminar)
- **Cuando un webhook notifica cambios**
- **CMS donde el editor publica nuevo contenido**

---

## Ventajas y Desventajas

| Ventajas | Desventajas |
|----------|-------------|
| Fetch nativo extendido (sin libreria extra) | Modelo de caching complejo de entender |
| Caching granular por request | Cambio de comportamiento entre versiones |
| ISR para contenido semi-estatico | Debugging de cache puede ser dificil |
| Deduplicacion automatica de requests | No reemplaza React Query para datos en cliente |
| Tags para revalidacion precisa | Requiere planificacion de estrategia de cache |
| Server Components eliminan waterfalls del cliente | Cache en desarrollo se comporta diferente a produccion |

---

## Errores Comunes

### 1. Asumir que fetch cachea por defecto en Next.js 15

```typescript
// ERROR: Asumir caching automatico (comportamiento de Next.js 14)
export default async function ProductsPage() {
  const res = await fetch("https://api.ejemplo.com/products");
  // En Next.js 15: NO cacheado (equivalente a cache: 'no-store')
  // En Next.js 14: SI cacheado (equivalente a cache: 'force-cache')
  const products = await res.json();
  return <ProductList products={products} />;
}

// CORRECTO: Ser explicito con la estrategia de cache
export default async function ProductsPage() {
  const res = await fetch("https://api.ejemplo.com/products", {
    cache: "force-cache", // Explicito: cacheado estaticamente
  });
  const products = await res.json();
  return <ProductList products={products} />;
}
```

### 2. No manejar errores en fetch

```typescript
// ERROR: Fetch sin manejo de errores
export default async function UserPage() {
  const res = await fetch("https://api.ejemplo.com/user/1");
  const user = await res.json(); // Si la API falla, crash
  return <UserProfile user={user} />;
}

// CORRECTO: Validar response y manejar errores
import { notFound } from "next/navigation";

export default async function UserPage() {
  const res = await fetch("https://api.ejemplo.com/user/1", {
    next: { revalidate: 300 },
  });

  if (!res.ok) {
    if (res.status === 404) notFound();
    throw new Error("Error al obtener datos del usuario");
  }

  const user = await res.json();
  return <UserProfile user={user} />;
}
```

### 3. Crear waterfalls secuenciales innecesarios

```typescript
// ERROR: Peticiones secuenciales (waterfall)
export default async function DashboardPage() {
  const users = await fetch("https://api.ejemplo.com/users").then((r) => r.json());
  const products = await fetch("https://api.ejemplo.com/products").then((r) => r.json());
  const orders = await fetch("https://api.ejemplo.com/orders").then((r) => r.json());
  // Cada fetch espera al anterior: lento

  return <Dashboard users={users} products={products} orders={orders} />;
}

// CORRECTO: Peticiones paralelas
export default async function DashboardPage() {
  const [users, products, orders] = await Promise.all([
    fetch("https://api.ejemplo.com/users").then((r) => r.json()),
    fetch("https://api.ejemplo.com/products").then((r) => r.json()),
    fetch("https://api.ejemplo.com/orders").then((r) => r.json()),
  ]);

  return <Dashboard users={users} products={products} orders={orders} />;
}
```

### 4. Usar fetch en Client Components cuando no es necesario

```typescript
// ERROR: Fetch en Client Component para datos estaticos
"use client";
import { useState, useEffect } from "react";

export function CategoryList() {
  const [categories, setCategories] = useState([]);

  useEffect(() => {
    fetch("/api/categories")
      .then((r) => r.json())
      .then(setCategories);
  }, []);

  return <ul>{categories.map((c: any) => <li key={c.id}>{c.name}</li>)}</ul>;
}

// CORRECTO: Fetch en Server Component
export default async function CategoryList() {
  const res = await fetch("https://api.ejemplo.com/categories", {
    cache: "force-cache",
  });
  const categories = await res.json();
  return <ul>{categories.map((c: any) => <li key={c.id}>{c.name}</li>)}</ul>;
}
```

---

## Mejores Practicas

1. **Ser explicito con la estrategia de cache** en cada fetch
2. **Usar `Promise.all`** para peticiones independientes en paralelo
3. **Usar `Suspense`** para streaming de datos lentos
4. **Implementar `error.tsx`** para capturar fallos de fetch
5. **Usar tags para revalidacion precisa** en vez de invalidar rutas completas
6. **Crear funciones de datos reutilizables** en `lib/data.ts`
7. **Usar `notFound()`** cuando un recurso no existe
8. **No duplicar fetches** - Next.js deduplica automaticamente requests identicos

---

## Ejemplo Simple: Fetch con Diferentes Estrategias

```typescript
// app/static/page.tsx - Datos estaticos (cacheados en build)
export default async function StaticPage() {
  const res = await fetch("https://api.ejemplo.com/config", {
    cache: "force-cache",
  });
  const config = await res.json();

  return (
    <div>
      <h1>Pagina Estatica</h1>
      <p>Estos datos se obtienen en build time y se cachean indefinidamente.</p>
      <pre>{JSON.stringify(config, null, 2)}</pre>
    </div>
  );
}
```

```typescript
// app/dynamic/page.tsx - Datos dinamicos (sin cache)
export default async function DynamicPage() {
  const res = await fetch("https://api.ejemplo.com/realtime-data", {
    cache: "no-store",
  });
  const data = await res.json();

  return (
    <div>
      <h1>Pagina Dinamica</h1>
      <p>Estos datos se obtienen en cada request. Timestamp: {data.timestamp}</p>
    </div>
  );
}
```

```typescript
// app/isr/page.tsx - ISR (revalidacion cada 60 segundos)
export default async function ISRPage() {
  const res = await fetch("https://api.ejemplo.com/products", {
    next: { revalidate: 60 },
  });
  const products = await res.json();

  return (
    <div>
      <h1>Productos (ISR)</h1>
      <p>Estos datos se revalidan cada 60 segundos.</p>
      <ul>
        {products.map((p: any) => (
          <li key={p.id}>{p.name} - ${p.price}</li>
        ))}
      </ul>
    </div>
  );
}
```

```typescript
// app/tagged/page.tsx - Cache con tags
export default async function TaggedPage() {
  const res = await fetch("https://api.ejemplo.com/articles", {
    next: { tags: ["articles"] },
  });
  const articles = await res.json();

  return (
    <div>
      <h1>Articulos (con tag)</h1>
      <p>Cache invalidado manualmente con revalidateTag('articles').</p>
      <ul>
        {articles.map((a: any) => (
          <li key={a.id}>{a.title}</li>
        ))}
      </ul>
    </div>
  );
}
```

---

## Ejemplo Empresarial: Data Layer Completo

```typescript
// lib/api-client.ts - Cliente HTTP empresarial
import "server-only";

const API_BASE = process.env.API_URL!;
const API_KEY = process.env.API_KEY!;

interface FetchOptions {
  cache?: RequestCache;
  revalidate?: number;
  tags?: string[];
}

async function apiRequest<T>(
  endpoint: string,
  options: FetchOptions = {}
): Promise<T> {
  const { cache, revalidate, tags } = options;

  const fetchOptions: RequestInit & { next?: { revalidate?: number; tags?: string[] } } = {
    headers: {
      "Content-Type": "application/json",
      "X-API-Key": API_KEY,
    },
  };

  if (cache) fetchOptions.cache = cache;
  if (revalidate || tags) {
    fetchOptions.next = {};
    if (revalidate) fetchOptions.next.revalidate = revalidate;
    if (tags) fetchOptions.next.tags = tags;
  }

  const res = await fetch(`${API_BASE}${endpoint}`, fetchOptions);

  if (!res.ok) {
    throw new Error(`API Error: ${res.status} - ${await res.text()}`);
  }

  return res.json();
}

// Funciones de datos tipadas y reutilizables
export async function getProducts() {
  return apiRequest<Product[]>("/products", {
    revalidate: 120,
    tags: ["products"],
  });
}

export async function getProductById(id: string) {
  return apiRequest<Product>(`/products/${id}`, {
    revalidate: 300,
    tags: ["products", `product-${id}`],
  });
}

export async function getCategories() {
  return apiRequest<Category[]>("/categories", {
    cache: "force-cache",
    tags: ["categories"],
  });
}

export async function getOrders(userId: string) {
  return apiRequest<Order[]>(`/users/${userId}/orders`, {
    tags: [`orders-${userId}`],
  });
}

interface Product {
  id: string;
  name: string;
  price: number;
  categoryId: string;
}

interface Category {
  id: string;
  name: string;
}

interface Order {
  id: string;
  total: number;
  status: string;
}
```

```typescript
// app/products/page.tsx - Pagina con streaming y Suspense
import { Suspense } from "react";
import { getProducts, getCategories } from "@/lib/api-client";

async function ProductList() {
  const products = await getProducts();
  return (
    <div className="grid grid-cols-3 gap-4">
      {products.map((product) => (
        <div key={product.id} className="border rounded p-4">
          <h3>{product.name}</h3>
          <p className="text-lg font-bold">${product.price}</p>
        </div>
      ))}
    </div>
  );
}

async function CategoryFilter() {
  const categories = await getCategories();
  return (
    <aside>
      <h2>Categorias</h2>
      <ul>
        {categories.map((cat) => (
          <li key={cat.id}>{cat.name}</li>
        ))}
      </ul>
    </aside>
  );
}

export default function ProductsPage() {
  return (
    <div className="flex gap-6">
      <Suspense fallback={<div>Cargando categorias...</div>}>
        <CategoryFilter />
      </Suspense>

      <main className="flex-1">
        <h1>Productos</h1>
        <Suspense fallback={<div>Cargando productos...</div>}>
          <ProductList />
        </Suspense>
      </main>
    </div>
  );
}
```

```typescript
// actions/product-actions.ts - Revalidacion on-demand
"use server";

import { revalidateTag } from "next/cache";
import { redirect } from "next/navigation";

export async function createProduct(formData: FormData) {
  const res = await fetch(`${process.env.API_URL}/products`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "X-API-Key": process.env.API_KEY!,
    },
    body: JSON.stringify({
      name: formData.get("name"),
      price: Number(formData.get("price")),
      categoryId: formData.get("categoryId"),
    }),
  });

  if (!res.ok) throw new Error("Error al crear producto");

  // Revalidar solo el cache de productos
  revalidateTag("products");
  redirect("/products");
}

export async function deleteProduct(id: string) {
  await fetch(`${process.env.API_URL}/products/${id}`, {
    method: "DELETE",
    headers: { "X-API-Key": process.env.API_KEY! },
  });

  revalidateTag("products");
  revalidateTag(`product-${id}`);
  redirect("/products");
}
```

---

## Tabla Comparativa: Estrategias de Cache

| Estrategia | Opcion fetch | Cuando se obtienen datos | Uso tipico |
|------------|-------------|--------------------------|------------|
| Estatico | `cache: 'force-cache'` | En build time (una vez) | Config, datos inmutables |
| Dinamico | `cache: 'no-store'` | En cada request | Datos en tiempo real, personalizados |
| ISR | `next: { revalidate: N }` | Periodicamente cada N segundos | Blog, e-commerce, CMS |
| On-demand | `next: { tags: [...] }` | Cuando se llama revalidateTag | Despues de mutaciones |
| Default (Next 15) | Sin opcion | En cada request (no-store) | - |

---

## Tabla: fetch en Server Components vs Client Components

| Aspecto | Server Component | Client Component |
|---------|-----------------|------------------|
| Donde se ejecuta | Servidor | Navegador |
| Acceso a secrets | Si (env vars privadas) | No (solo NEXT_PUBLIC_) |
| Caching de Next.js | Si (extendido) | No (fetch nativo) |
| Contribuye a bundle | No | Si |
| SEO | Si (HTML renderizado) | No (necesita hidratacion) |
| Librerias recomendadas | fetch nativo | SWR, React Query, fetch |
| Waterfalls | Evitables con Promise.all | Comunes con useEffect |

---

## Diagrama: Deduplicacion de Requests

```mermaid
flowchart TD
    A["Layout.tsx: fetch('/api/user')"] --> D{Request Cache}
    B["Page.tsx: fetch('/api/user')"] --> D
    C["Component.tsx: fetch('/api/user')"] --> D
    D -->|"Misma URL + opciones"| E["1 sola peticion al servidor"]
    E --> F[Resultado compartido]
    F --> A
    F --> B
    F --> C

    style D fill:#f39c12,color:#fff
    style E fill:#27ae60,color:#fff
```

---

## Checklist

- [ ] Entiendo que fetch no cachea por defecto en Next.js 15
- [ ] Se usar las diferentes opciones de cache (force-cache, no-store, revalidate)
- [ ] Comprendo ISR y cuando aplicarlo
- [ ] Se usar tags para revalidacion on-demand
- [ ] Puedo evitar waterfalls con Promise.all
- [ ] Entiendo la deduplicacion automatica de requests
- [ ] Se crear una capa de datos reutilizable con funciones tipadas
- [ ] Puedo combinar Suspense con data fetching para streaming

---

## Errores Comunes en Entrevistas

| Error | Correccion |
|-------|-----------|
| "fetch cachea por defecto en Next.js 15" | Cambio en Next 15: no cachea por defecto (a diferencia de Next 14) |
| "ISR solo funciona en Vercel" | Funciona en cualquier hosting con Node.js |
| "Necesito React Query en Server Components" | No; fetch nativo con cache de Next.js es suficiente en servidor |
| No conocer revalidateTag | Es la forma mas precisa de invalidar cache on-demand |
| "Cada componente que hace fetch causa una peticion" | Next.js deduplica fetch con misma URL y opciones |
| Confundir ISR con SSR | ISR genera paginas estaticas que se revalidan; SSR renderiza en cada request |

---

## Enlaces Oficiales

- [Data Fetching - Documentacion](https://nextjs.org/docs/app/building-your-application/data-fetching)
- [Caching in Next.js](https://nextjs.org/docs/app/building-your-application/caching)
- [Incremental Static Regeneration](https://nextjs.org/docs/app/building-your-application/data-fetching/incremental-static-regeneration)
- [revalidateTag](https://nextjs.org/docs/app/api-reference/functions/revalidateTag)
- [revalidatePath](https://nextjs.org/docs/app/api-reference/functions/revalidatePath)

---

[← Anterior: Server Actions](./04-server-actions.md) | [Siguiente: Middleware →](./06-middleware.md)
