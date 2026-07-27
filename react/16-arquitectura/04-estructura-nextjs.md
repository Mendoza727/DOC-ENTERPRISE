# 04 - Estructura Recomendada con Next.js App Router

## Introducción

Next.js App Router introduce convenciones de archivos (`page.tsx`, `layout.tsx`, `loading.tsx`) que definen la estructura del routing. Este documento presenta la estructura recomendada para proyectos medianos y grandes con App Router.

---

## Estructura completa recomendada

```
proyecto/
├── public/
│   ├── images/
│   ├── fonts/
│   └── favicon.ico
├── src/
│   ├── app/                         # App Router (rutas y layouts)
│   │   ├── (auth)/                  # Route group (sin afectar URL)
│   │   │   ├── login/
│   │   │   │   └── page.tsx
│   │   │   ├── register/
│   │   │   │   └── page.tsx
│   │   │   └── layout.tsx           # Layout para auth pages
│   │   ├── (dashboard)/
│   │   │   ├── dashboard/
│   │   │   │   ├── page.tsx
│   │   │   │   └── loading.tsx
│   │   │   ├── products/
│   │   │   │   ├── page.tsx
│   │   │   │   ├── [id]/
│   │   │   │   │   ├── page.tsx
│   │   │   │   │   ├── edit/
│   │   │   │   │   │   └── page.tsx
│   │   │   │   │   └── not-found.tsx
│   │   │   │   ├── new/
│   │   │   │   │   └── page.tsx
│   │   │   │   └── loading.tsx
│   │   │   ├── orders/
│   │   │   │   ├── page.tsx
│   │   │   │   └── [id]/
│   │   │   │       └── page.tsx
│   │   │   ├── settings/
│   │   │   │   └── page.tsx
│   │   │   └── layout.tsx           # Layout con sidebar
│   │   ├── api/                     # Route Handlers
│   │   │   ├── auth/
│   │   │   │   └── [...nextauth]/
│   │   │   │       └── route.ts
│   │   │   ├── webhooks/
│   │   │   │   └── stripe/
│   │   │   │       └── route.ts
│   │   │   └── revalidate/
│   │   │       └── route.ts
│   │   ├── error.tsx                # Error boundary global
│   │   ├── not-found.tsx            # 404 global
│   │   ├── layout.tsx               # Root layout
│   │   ├── page.tsx                 # Home page
│   │   └── globals.css
│   ├── components/                  # Componentes reutilizables
│   │   ├── ui/                      # Componentes base (design system)
│   │   │   ├── Button.tsx
│   │   │   ├── Input.tsx
│   │   │   ├── Modal.tsx
│   │   │   ├── DataTable.tsx
│   │   │   └── index.ts
│   │   ├── layout/                  # Componentes de layout
│   │   │   ├── Header.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   ├── Footer.tsx
│   │   │   └── Breadcrumbs.tsx
│   │   └── shared/                  # Componentes compartidos
│   │       ├── ErrorBoundary.tsx
│   │       ├── LoadingSkeleton.tsx
│   │       └── EmptyState.tsx
│   ├── features/                    # Módulos de negocio
│   │   ├── auth/
│   │   │   ├── components/
│   │   │   │   ├── LoginForm.tsx
│   │   │   │   └── RegisterForm.tsx
│   │   │   ├── actions/
│   │   │   │   └── auth.actions.ts
│   │   │   ├── hooks/
│   │   │   │   └── useSession.ts
│   │   │   └── index.ts
│   │   ├── products/
│   │   │   ├── components/
│   │   │   │   ├── ProductCard.tsx
│   │   │   │   ├── ProductGrid.tsx
│   │   │   │   └── ProductForm.tsx
│   │   │   ├── actions/
│   │   │   │   └── product.actions.ts
│   │   │   ├── queries/
│   │   │   │   └── product.queries.ts
│   │   │   └── index.ts
│   │   └── orders/
│   │       ├── components/
│   │       ├── actions/
│   │       └── index.ts
│   ├── lib/                         # Utilidades y configuración
│   │   ├── db.ts                    # Cliente de base de datos
│   │   ├── auth.ts                  # Configuración de auth
│   │   ├── utils.ts                 # Funciones utilitarias
│   │   └── validations.ts          # Schemas Zod
│   ├── types/                       # Tipos TypeScript globales
│   │   ├── database.types.ts
│   │   └── api.types.ts
│   └── config/
│       ├── site.ts                  # Metadata del sitio
│       └── nav.ts                   # Configuración de navegación
├── prisma/
│   └── schema.prisma
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

---

## Archivos especiales de App Router

```mermaid
graph TD
    A[app/productos/] --> B["layout.tsx<br/>Envuelve toda la ruta"]
    A --> C["page.tsx<br/>UI de la ruta"]
    A --> D["loading.tsx<br/>Suspense automático"]
    A --> E["error.tsx<br/>Error boundary"]
    A --> F["not-found.tsx<br/>404 de la ruta"]
    A --> G["route.ts<br/>API endpoint"]
    A --> H["template.tsx<br/>Layout sin estado"]

    style B fill:#3498db,color:#fff
    style C fill:#2ecc71,color:#fff
    style D fill:#f39c12,color:#fff
    style E fill:#e74c3c,color:#fff
    style F fill:#95a5a6,color:#fff
    style G fill:#9b59b6,color:#fff
    style H fill:#1abc9c,color:#fff
```

| Archivo | Propósito | Renderizado |
|---------|-----------|-------------|
| `layout.tsx` | Layout persistente (no se re-renderiza en navegación) | Server |
| `page.tsx` | UI única de la ruta | Server (default) |
| `loading.tsx` | Fallback de Suspense automático | Server |
| `error.tsx` | Error boundary (`"use client"` requerido) | Client |
| `not-found.tsx` | Página 404 personalizada | Server |
| `route.ts` | API endpoint (GET, POST, etc.) | Server |
| `template.tsx` | Como layout pero se re-monta en cada navegación | Server |
| `default.tsx` | Fallback para parallel routes | Server |

---

## Route Groups

Los route groups `(nombre)` organizan rutas sin afectar la URL.

```
app/
├── (marketing)/          # URL: /about, /pricing
│   ├── about/page.tsx
│   ├── pricing/page.tsx
│   └── layout.tsx        # Layout sin sidebar
├── (dashboard)/          # URL: /dashboard, /products
│   ├── dashboard/page.tsx
│   ├── products/page.tsx
│   └── layout.tsx        # Layout con sidebar
└── (auth)/               # URL: /login, /register
    ├── login/page.tsx
    ├── register/page.tsx
    └── layout.tsx         # Layout centrado
```

```typescript
// app/(dashboard)/layout.tsx
import { Sidebar } from "@/components/layout/Sidebar";
import { Header } from "@/components/layout/Header";

export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div className="flex min-h-screen">
      <Sidebar />
      <div className="flex-1">
        <Header />
        <main className="p-6">{children}</main>
      </div>
    </div>
  );
}
```

---

## Server Components vs Client Components

### Regla general

```mermaid
graph TD
    A{¿Necesita interactividad?}
    A -->|No| SC[Server Component]
    A -->|Sí| B{¿Qué tipo?}
    B --> C["onClick, onChange, etc."] --> CC["'use client'"]
    B --> D["useState, useEffect"] --> CC
    B --> E["Browser APIs"] --> CC

    SC --> SC1["Puede: fetch, DB, fs"]
    CC --> CC1["Puede: hooks, eventos, estado"]

    style SC fill:#2ecc71,color:#fff
    style CC fill:#3498db,color:#fff
```

### Patrón: Server Component con Client islands

```typescript
// app/(dashboard)/products/page.tsx (Server Component)
import { ProductGrid } from "@/features/products";
import { getProducts } from "@/features/products/queries/product.queries";

export default async function ProductsPage() {
  const products = await getProducts();

  return (
    <div>
      <h1 className="text-2xl font-bold mb-6">Productos</h1>
      {/* ProductGrid es un Client Component para interactividad */}
      <ProductGrid initialProducts={products} />
    </div>
  );
}
```

```typescript
// features/products/components/ProductGrid.tsx
"use client";

import { useState } from "react";
import { ProductCard } from "./ProductCard";
import { SearchBar } from "@/components/ui";
import type { Product } from "../types";

interface ProductGridProps {
  initialProducts: Product[];
}

export function ProductGrid({ initialProducts }: ProductGridProps) {
  const [search, setSearch] = useState("");

  const filtered = initialProducts.filter((p) =>
    p.name.toLowerCase().includes(search.toLowerCase())
  );

  return (
    <div>
      <SearchBar value={search} onChange={setSearch} className="mb-4" />
      <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
        {filtered.map((product) => (
          <ProductCard key={product.id} product={product} />
        ))}
      </div>
    </div>
  );
}
```

---

## Server Actions

```typescript
// features/products/actions/product.actions.ts
"use server";

import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";
import { z } from "zod";
import { db } from "@/lib/db";

const createProductSchema = z.object({
  name: z.string().min(2, "Nombre requerido"),
  description: z.string().min(10, "Descripción muy corta"),
  price: z.coerce.number().positive("Precio debe ser positivo"),
  category: z.string().min(1, "Categoría requerida"),
});

export type ProductFormState = {
  errors?: Record<string, string[]>;
  message?: string;
  success?: boolean;
};

export async function createProduct(
  prevState: ProductFormState,
  formData: FormData
): Promise<ProductFormState> {
  const parsed = createProductSchema.safeParse({
    name: formData.get("name"),
    description: formData.get("description"),
    price: formData.get("price"),
    category: formData.get("category"),
  });

  if (!parsed.success) {
    return { errors: parsed.error.flatten().fieldErrors };
  }

  try {
    await db.product.create({ data: parsed.data });
  } catch {
    return { message: "Error al crear el producto" };
  }

  revalidatePath("/products");
  redirect("/products");
}
```

### Usar en componente

```typescript
// features/products/components/ProductForm.tsx
"use client";

import { useActionState } from "react";
import { createProduct, type ProductFormState } from "../actions/product.actions";
import { Button } from "@/components/ui/Button";

export function ProductForm() {
  const [state, formAction, isPending] = useActionState<ProductFormState, FormData>(
    createProduct,
    {}
  );

  return (
    <form action={formAction} className="space-y-4 max-w-lg">
      {state.message && (
        <p className="text-red-600 bg-red-50 p-3 rounded">{state.message}</p>
      )}

      <div>
        <label htmlFor="name" className="block text-sm font-medium">Nombre</label>
        <input id="name" name="name" className="mt-1 block w-full rounded border p-2" />
        {state.errors?.name && (
          <p className="text-red-500 text-sm">{state.errors.name[0]}</p>
        )}
      </div>

      <div>
        <label htmlFor="price" className="block text-sm font-medium">Precio</label>
        <input id="price" name="price" type="number" step="0.01" className="mt-1 block w-full rounded border p-2" />
        {state.errors?.price && (
          <p className="text-red-500 text-sm">{state.errors.price[0]}</p>
        )}
      </div>

      <Button type="submit" isLoading={isPending}>
        Crear producto
      </Button>
    </form>
  );
}
```

---

## Data Fetching patterns

```typescript
// features/products/queries/product.queries.ts
import { db } from "@/lib/db";
import { cache } from "react";

// React cache para deduplicar en el mismo request
export const getProducts = cache(async () => {
  return db.product.findMany({
    orderBy: { createdAt: "desc" },
  });
});

export const getProductById = cache(async (id: string) => {
  return db.product.findUnique({
    where: { id },
    include: { category: true },
  });
});

// Fetch externo con cache de Next.js
export async function getExternalProducts() {
  const res = await fetch("https://api.ejemplo.com/products", {
    next: { revalidate: 3600, tags: ["products"] },
  });

  if (!res.ok) throw new Error("Error al obtener productos");
  return res.json();
}
```

---

## Middleware

```typescript
// middleware.ts (raíz del proyecto)
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const token = request.cookies.get("session")?.value;
  const { pathname } = request.nextUrl;

  // Rutas protegidas
  const protectedRoutes = ["/dashboard", "/products", "/orders", "/settings"];
  const isProtected = protectedRoutes.some((route) =>
    pathname.startsWith(route)
  );

  if (isProtected && !token) {
    const loginUrl = new URL("/login", request.url);
    loginUrl.searchParams.set("callbackUrl", pathname);
    return NextResponse.redirect(loginUrl);
  }

  // Redirigir usuarios autenticados fuera de auth
  if ((pathname === "/login" || pathname === "/register") && token) {
    return NextResponse.redirect(new URL("/dashboard", request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: [
    "/((?!api|_next/static|_next/image|favicon.ico).*)",
  ],
};
```

---

## Convenciones de nombres

| Tipo | Convención | Ejemplo |
|------|-----------|---------|
| Componentes | PascalCase | `ProductCard.tsx` |
| Server Actions | camelCase con sufijo | `product.actions.ts` |
| Queries | camelCase con sufijo | `product.queries.ts` |
| Hooks | camelCase con prefix `use` | `useProducts.ts` |
| Utilidades | camelCase | `formatCurrency.ts` |
| Tipos | camelCase con sufijo | `product.types.ts` |
| Schemas Zod | camelCase | `productSchema.ts` |

---

## Checklist de estructura Next.js

- [ ] Usar route groups para separar layouts
- [ ] Server Components por defecto, `"use client"` solo cuando sea necesario
- [ ] Server Actions para mutaciones
- [ ] `loading.tsx` para cada ruta con data fetching
- [ ] `error.tsx` para manejo de errores por segmento
- [ ] Middleware para autenticación y redirecciones
- [ ] Features separadas de la carpeta `app/`
- [ ] Componentes UI reutilizables en `components/ui/`
- [ ] Queries cacheadas con `cache()` de React
- [ ] Path aliases configurados (`@/`)

---

## Ejercicios propuestos

1. **Scaffold**: Crea la estructura completa para un e-commerce con auth, products, cart y orders.
2. **Route Groups**: Implementa 3 layouts diferentes (marketing, dashboard, auth) usando route groups.
3. **Server Actions**: Crea un CRUD completo con Server Actions y validación Zod.
4. **Middleware**: Implementa middleware de autenticación con roles (admin vs user).

---

## FAQ

**¿Debo poner todo en `app/` o separar en `features/`?**
Separa. La carpeta `app/` debe contener solo archivos de routing (`page.tsx`, `layout.tsx`). Los componentes y lógica van en `features/` o `components/`.

**¿Server Components pueden importar Client Components?**
Sí. Un Server Component puede renderizar un Client Component. Pero un Client Component no puede importar directamente un Server Component (puede recibirlo como children).

**¿Cuándo usar Route Handlers vs Server Actions?**
Server Actions para mutaciones desde formularios. Route Handlers para APIs externas, webhooks, y endpoints consumidos por terceros.

---

> Volver al [README.md](./README.md)
