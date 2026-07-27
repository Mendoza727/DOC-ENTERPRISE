# 04 - Performance en Next.js

## Introducción

Next.js incluye optimizaciones de rendimiento integradas que cubren imágenes, fuentes, estrategias de renderizado y caching. Este documento cubre las principales herramientas y configuraciones para maximizar el rendimiento.

---

## `next/image`

### Optimización automática de imágenes

```typescript
import Image from "next/image";

// Imagen local (con dimensiones automáticas)
import heroImage from "@/public/hero.jpg";

function HeroSection() {
  return (
    <Image
      src={heroImage}
      alt="Hero banner"
      placeholder="blur"  // Muestra blur mientras carga
      priority            // Carga con prioridad (LCP)
      className="w-full h-auto"
    />
  );
}

// Imagen remota (requiere dimensiones)
function UserAvatar({ url, name }: { url: string; name: string }) {
  return (
    <Image
      src={url}
      alt={name}
      width={64}
      height={64}
      className="rounded-full"
    />
  );
}

// Imagen responsiva con fill
function BackgroundImage({ src }: { src: string }) {
  return (
    <div className="relative w-full h-[400px]">
      <Image
        src={src}
        alt="Background"
        fill
        className="object-cover"
        sizes="100vw"
      />
    </div>
  );
}
```

### Configuración de dominios remotos

```typescript
// next.config.ts
import type { NextConfig } from "next";

const config: NextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: "https",
        hostname: "cdn.ejemplo.com",
        pathname: "/images/**",
      },
      {
        protocol: "https",
        hostname: "avatars.githubusercontent.com",
      },
    ],
    formats: ["image/avif", "image/webp"],
    deviceSizes: [640, 750, 828, 1080, 1200, 1920, 2048],
    imageSizes: [16, 32, 48, 64, 96, 128, 256],
  },
};

export default config;
```

### Atributo `sizes` para responsive

```typescript
function ProductGrid() {
  return (
    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
      {products.map((product) => (
        <div key={product.id} className="relative aspect-square">
          <Image
            src={product.image}
            alt={product.name}
            fill
            sizes="(max-width: 768px) 100vw, (max-width: 1024px) 50vw, 25vw"
            className="object-cover rounded-lg"
          />
        </div>
      ))}
    </div>
  );
}
```

### Comparación de formatos

| Formato | Tamaño relativo | Soporte navegador | Calidad |
|---------|----------------|-------------------|---------|
| JPEG | 100% (base) | 100% | Buena |
| WebP | ~30% menor | 97%+ | Muy buena |
| AVIF | ~50% menor | 92%+ | Excelente |
| PNG | ~200% mayor | 100% | Sin pérdida |

---

## `next/font`

### Fuentes de Google (sin red externa)

```typescript
// app/layout.tsx
import { Inter, Roboto_Mono } from "next/font/google";

const inter = Inter({
  subsets: ["latin"],
  display: "swap",
  variable: "--font-inter",
});

const robotoMono = Roboto_Mono({
  subsets: ["latin"],
  display: "swap",
  variable: "--font-roboto-mono",
});

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="es" className={`${inter.variable} ${robotoMono.variable}`}>
      <body className="font-sans">{children}</body>
    </html>
  );
}
```

### Fuentes locales

```typescript
import localFont from "next/font/local";

const customFont = localFont({
  src: [
    {
      path: "../fonts/CustomFont-Regular.woff2",
      weight: "400",
      style: "normal",
    },
    {
      path: "../fonts/CustomFont-Bold.woff2",
      weight: "700",
      style: "normal",
    },
  ],
  variable: "--font-custom",
  display: "swap",
});
```

### Configuración en Tailwind

```typescript
// tailwind.config.ts
import type { Config } from "tailwindcss";

const config: Config = {
  theme: {
    extend: {
      fontFamily: {
        sans: ["var(--font-inter)", "system-ui", "sans-serif"],
        mono: ["var(--font-roboto-mono)", "monospace"],
      },
    },
  },
};

export default config;
```

### Beneficios de `next/font`

| Sin next/font | Con next/font |
|---------------|---------------|
| Flash de texto sin estilo (FOUT) | Sin FOUT (font-display: swap) |
| Petición a Google Fonts CDN | Self-hosted (sin red externa) |
| CLS por cambio de fuente | Zero CLS |
| Carga bloqueante opcional | Optimizada automáticamente |

---

## ISR (Incremental Static Regeneration)

### Revalidación basada en tiempo

```typescript
// app/products/page.tsx
async function getProducts() {
  const res = await fetch("https://api.ejemplo.com/products", {
    next: { revalidate: 3600 }, // Revalidar cada hora
  });
  return res.json();
}

export default async function ProductsPage() {
  const products = await getProducts();

  return (
    <div className="grid grid-cols-3 gap-4">
      {products.map((product: Product) => (
        <ProductCard key={product.id} product={product} />
      ))}
    </div>
  );
}
```

### Revalidación bajo demanda (On-Demand)

```typescript
// app/api/revalidate/route.ts
import { revalidatePath, revalidateTag } from "next/cache";
import { NextRequest, NextResponse } from "next/server";

export async function POST(request: NextRequest) {
  const { searchParams } = new URL(request.url);
  const secret = searchParams.get("secret");

  if (secret !== process.env.REVALIDATION_SECRET) {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  const path = searchParams.get("path");
  const tag = searchParams.get("tag");

  if (path) {
    revalidatePath(path);
    return NextResponse.json({ revalidated: true, path });
  }

  if (tag) {
    revalidateTag(tag);
    return NextResponse.json({ revalidated: true, tag });
  }

  return NextResponse.json({ error: "Missing path or tag" }, { status: 400 });
}
```

### Tags para revalidación granular

```typescript
// Fetch con tags
async function getProduct(id: string) {
  const res = await fetch(`https://api.ejemplo.com/products/${id}`, {
    next: { tags: [`product-${id}`, "products"] },
  });
  return res.json();
}

// Revalidar un producto específico
revalidateTag("product-123");

// Revalidar todos los productos
revalidateTag("products");
```

### Diagrama de ISR

```mermaid
sequenceDiagram
    participant User1 as Usuario 1
    participant CDN as CDN/Edge
    participant Server as Next.js Server
    participant API as API Externa

    User1->>CDN: GET /products
    CDN->>CDN: Cache MISS
    CDN->>Server: Generar página
    Server->>API: Fetch datos
    API->>Server: Datos
    Server->>CDN: HTML + revalidate: 3600
    CDN->>User1: HTML (fresco)

    Note over CDN: Cache válido por 1 hora

    participant User2 as Usuario 2
    User2->>CDN: GET /products (30 min después)
    CDN->>User2: HTML (desde cache, rápido)

    participant User3 as Usuario 3
    User3->>CDN: GET /products (61 min después)
    CDN->>User3: HTML (stale, mientras revalida)
    CDN->>Server: Revalidar en background
    Server->>API: Fetch datos actualizados
    API->>Server: Datos nuevos
    Server->>CDN: HTML actualizado
```

---

## Caching en Next.js App Router

### Niveles de cache

| Nivel | Descripción | Ubicación | Duración |
|-------|-------------|-----------|----------|
| **Request Memoization** | Deduplica `fetch` iguales en un render | Server | 1 request |
| **Data Cache** | Cachea respuestas de `fetch` | Server | Persistente |
| **Full Route Cache** | Cachea HTML y RSC payload | Server | Persistente |
| **Router Cache** | Cachea RSC payload en el cliente | Client | Sesión |

### Controlar el cache

```typescript
// Sin cache (datos siempre frescos)
fetch(url, { cache: "no-store" });

// Cache con revalidación por tiempo
fetch(url, { next: { revalidate: 60 } });

// Cache permanente (default para GET en route handlers)
fetch(url, { cache: "force-cache" });

// A nivel de segmento de ruta
export const dynamic = "force-dynamic";  // Sin cache
export const revalidate = 3600;          // Revalidar cada hora
export const dynamic = "force-static";   // Siempre estático
```

### Opt-out de cache en componentes

```typescript
// app/dashboard/page.tsx
import { cookies, headers } from "next/headers";

// Usar cookies() o headers() hace la ruta dinámica automáticamente
export default async function DashboardPage() {
  const cookieStore = await cookies();
  const token = cookieStore.get("session")?.value;

  const data = await fetch("https://api.ejemplo.com/dashboard", {
    headers: { Authorization: `Bearer ${token}` },
    cache: "no-store",
  });

  return <Dashboard data={await data.json()} />;
}
```

---

## Streaming y Suspense

```typescript
// app/dashboard/page.tsx
import { Suspense } from "react";

export default function DashboardPage() {
  return (
    <div className="grid grid-cols-2 gap-4">
      {/* Se muestra inmediatamente */}
      <h1>Dashboard</h1>

      {/* Se carga en streaming */}
      <Suspense fallback={<ChartSkeleton />}>
        <RevenueChart />
      </Suspense>

      <Suspense fallback={<TableSkeleton />}>
        <RecentOrders />
      </Suspense>

      <Suspense fallback={<StatsSkeleton />}>
        <UserStats />
      </Suspense>
    </div>
  );
}

// Cada componente async se resuelve independientemente
async function RevenueChart() {
  const data = await fetch("/api/revenue"); // 2 segundos
  return <Chart data={await data.json()} />;
}

async function RecentOrders() {
  const data = await fetch("/api/orders"); // 1 segundo
  return <OrderTable data={await data.json()} />;
}
```

---

## Otras optimizaciones

### Script loading

```typescript
import Script from "next/script";

export default function Layout({ children }: { children: React.ReactNode }) {
  return (
    <>
      {children}
      {/* Carga después de que la página sea interactiva */}
      <Script
        src="https://analytics.ejemplo.com/script.js"
        strategy="afterInteractive"
      />
      {/* Carga en idle time */}
      <Script
        src="https://third-party.com/widget.js"
        strategy="lazyOnload"
      />
    </>
  );
}
```

### Metadata para SEO y rendimiento

```typescript
// app/layout.tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  metadataBase: new URL("https://ejemplo.com"),
  title: {
    default: "Mi App",
    template: "%s | Mi App",
  },
  description: "Descripción de la aplicación",
  openGraph: {
    type: "website",
    locale: "es_ES",
  },
};
```

---

## Checklist de performance Next.js

- [ ] Usar `next/image` para todas las imágenes
- [ ] Configurar `priority` en imágenes LCP (above the fold)
- [ ] Usar `next/font` para todas las fuentes
- [ ] Implementar ISR para páginas que cambian poco
- [ ] Usar `Suspense` para streaming de componentes lentos
- [ ] Configurar caching apropiado por ruta
- [ ] Cargar scripts de terceros con `next/script`
- [ ] Usar `sizes` apropiado en imágenes responsivas
- [ ] Implementar revalidación on-demand para contenido dinámico
- [ ] Medir Core Web Vitals en producción

---

## Ejercicios propuestos

1. **Imágenes**: Convierte una galería de imágenes para usar `next/image` con `fill`, `sizes` y `placeholder="blur"`.
2. **ISR**: Implementa una página de blog con ISR que se revalide cada 10 minutos y bajo demanda via webhook.
3. **Streaming**: Crea un dashboard con 4 secciones que carguen en streaming con diferentes tiempos de respuesta.
4. **Font**: Configura `next/font` con una fuente de Google y una fuente local, integradas con Tailwind.

---

## FAQ

**¿`next/image` afecta la calidad de las imágenes?**
Por defecto usa quality 75, que ofrece un buen balance. Puedes ajustarlo con el prop `quality={90}` para imágenes donde la calidad es crítica.

**¿ISR funciona en Edge Runtime?**
Sí, ISR funciona tanto en Node.js como en Edge Runtime. En Edge, el cache se distribuye globalmente.

**¿Cuándo usar `force-dynamic` vs `no-store`?**
`force-dynamic` hace toda la ruta dinámica. `cache: "no-store"` solo afecta un `fetch` específico. Prefiere `no-store` para mayor granularidad.

---

> Volver al [README.md](./README.md)
