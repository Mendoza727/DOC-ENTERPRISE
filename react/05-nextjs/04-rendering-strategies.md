# 04 - Estrategias de Rendering

## Objetivo

Entender las estrategias de rendering en Next.js 15: SSR, CSR, SSG, ISR
y Streaming. Saber cuándo usar cada una.

---

## Panorama de Estrategias

```mermaid
graph TD
    A[Estrategias de Rendering] --> B[SSG - Static Site Generation]
    A --> C[SSR - Server-Side Rendering]
    A --> D[ISR - Incremental Static Regeneration]
    A --> E[CSR - Client-Side Rendering]
    A --> F[Streaming]

    B --> B1[HTML generado en build]
    C --> C1[HTML generado por request]
    D --> D1[HTML estático + revalidación]
    E --> E1[HTML generado en navegador]
    F --> F1[HTML enviado progresivamente]
```

---

## SSG — Static Site Generation

El HTML se genera en tiempo de **build**. No se ejecuta servidor en cada request.

```typescript
// app/blog/page.tsx — Página estática (SSG por defecto)
// Si no hay nada dinámico, Next.js genera estático automáticamente

export default async function BlogPage() {
  // Este fetch se ejecuta en BUILD TIME
  const posts = await fetch("https://api.ejemplo.com/posts", {
    cache: "force-cache" // Explícitamente cachear (SSG)
  });
  const data = await posts.json();

  return (
    <main>
      <h1>Blog</h1>
      {data.map((post: { id: number; titulo: string }) => (
        <article key={post.id}>
          <h2>{post.titulo}</h2>
        </article>
      ))}
    </main>
  );
}

// Generar rutas estáticas para rutas dinámicas
// app/blog/[slug]/page.tsx
export async function generateStaticParams() {
  const posts = await fetch("https://api.ejemplo.com/posts").then(r => r.json());

  // Genera una página estática por cada post
  return posts.map((post: { slug: string }) => ({
    slug: post.slug,
  }));
}

export default async function PostPage({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const post = await fetch(`https://api.ejemplo.com/posts/${slug}`).then(r => r.json());

  return <article><h1>{post.titulo}</h1><p>{post.contenido}</p></article>;
}
```

---

## SSR — Server-Side Rendering

El HTML se genera en el **servidor en cada request**. Siempre datos frescos.

```typescript
// app/dashboard/page.tsx — SSR dinámico
// Usar cookies, headers o cache: "no-store" fuerza SSR

import { cookies } from "next/headers";

export default async function DashboardPage() {
  // Acceder a cookies fuerza SSR (cada request es diferente)
  const cookieStore = await cookies();
  const token = cookieStore.get("auth-token")?.value;

  // Este fetch se ejecuta en CADA REQUEST
  const datos = await fetch("https://api.ejemplo.com/dashboard", {
    headers: { Authorization: `Bearer ${token}` },
    cache: "no-store" // No cachear = SSR dinámico
  });
  const data = await datos.json();

  return (
    <main>
      <h1>Dashboard</h1>
      <p>Datos actualizados: {new Date().toLocaleTimeString()}</p>
      <pre>{JSON.stringify(data, null, 2)}</pre>
    </main>
  );
}
```

### Forzar rendering dinámico

```typescript
// Opción 1: export const dynamic = "force-dynamic"
export const dynamic = "force-dynamic";

// Opción 2: usar cookies() o headers()
import { headers } from "next/headers";

// Opción 3: fetch con cache: "no-store"
await fetch(url, { cache: "no-store" });

// Opción 4: searchParams
export default async function Page({
  searchParams
}: {
  searchParams: Promise<{ q?: string }>
}) {
  const { q } = await searchParams; // Acceder a searchParams → dinámico
  // ...
}
```

---

## ISR — Incremental Static Regeneration

Combina SSG con revalidación periódica. HTML estático que se actualiza automáticamente.

```typescript
// app/productos/page.tsx — ISR con revalidación temporal
export default async function ProductosPage() {
  const productos = await fetch("https://api.ejemplo.com/productos", {
    next: { revalidate: 60 } // Revalidar cada 60 segundos
  });
  const data = await productos.json();

  return (
    <main>
      <h1>Productos</h1>
      {data.map((p: { id: number; nombre: string; precio: number }) => (
        <div key={p.id}>
          <h3>{p.nombre}</h3>
          <p>${p.precio}</p>
        </div>
      ))}
    </main>
  );
}

// También se puede configurar a nivel de segmento de ruta
export const revalidate = 60; // Toda la ruta revalida cada 60s
```

### Revalidación bajo demanda (on-demand)

```typescript
// app/api/revalidar/route.ts — Endpoint para revalidar manualmente
import { revalidatePath, revalidateTag } from "next/cache";
import { NextRequest, NextResponse } from "next/server";

export async function POST(request: NextRequest) {
  const { path, tag } = await request.json();

  if (path) {
    revalidatePath(path); // Revalida una ruta específica
  }

  if (tag) {
    revalidateTag(tag); // Revalida todas las fetches con ese tag
  }

  return NextResponse.json({ revalidated: true, now: Date.now() });
}

// Uso con tags:
// En la página:
await fetch("https://api.ejemplo.com/productos", {
  next: { tags: ["productos"] } // Etiqueta para revalidación
});

// Para revalidar:
// POST /api/revalidar → { "tag": "productos" }
```

---

## CSR — Client-Side Rendering

El contenido se genera en el navegador con JavaScript.

```typescript
// components/GraficoTiempoReal.tsx — CSR (datos del cliente)
"use client";

import { useState, useEffect } from "react";

interface DatoTiempoReal {
  timestamp: number;
  valor: number;
}

export default function GraficoTiempoReal() {
  const [datos, setDatos] = useState<DatoTiempoReal[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Fetch en el CLIENTE
    const fetchDatos = async () => {
      const res = await fetch("/api/tiempo-real");
      const data = await res.json();
      setDatos(data);
      setLoading(false);
    };

    fetchDatos();
    const interval = setInterval(fetchDatos, 5000); // Polling cada 5s
    return () => clearInterval(interval);
  }, []);

  if (loading) return <p>Cargando gráfico...</p>;

  return (
    <div>
      <h3>Datos en Tiempo Real</h3>
      {/* Renderizar gráfico */}
    </div>
  );
}
```

---

## Streaming — Envío Progresivo

El servidor envía HTML de forma progresiva. Los componentes más lentos no bloquean los rápidos.

```typescript
// app/dashboard/page.tsx — Streaming con Suspense
import { Suspense } from "react";

// Componente lento (hace un fetch de 3 segundos)
async function GraficoVentas() {
  const ventas = await fetch("https://api.ejemplo.com/ventas-reporte", {
    cache: "no-store"
  });
  const data = await ventas.json();
  return <div className="grafico">{/* Renderizar gráfico */}</div>;
}

// Componente rápido
async function ResumenRapido() {
  const resumen = await fetch("https://api.ejemplo.com/resumen");
  const data = await resumen.json();
  return <div><p>Total: {data.total}</p></div>;
}

export default function DashboardPage() {
  return (
    <main>
      <h1>Dashboard</h1>

      {/* Resumen se muestra inmediatamente */}
      <Suspense fallback={<p>Cargando resumen...</p>}>
        <ResumenRapido />
      </Suspense>

      {/* Gráfico se muestra cuando esté listo (streaming) */}
      <Suspense fallback={<div className="skeleton-grafico" />}>
        <GraficoVentas />
      </Suspense>
    </main>
  );
}
```

### Diagrama: Streaming vs SSR tradicional

```mermaid
sequenceDiagram
    participant B as Navegador
    participant S as Servidor

    Note over B,S: SSR Tradicional
    B->>S: GET /dashboard
    S->>S: Esperar TODOS los datos (3s)
    S->>B: HTML completo (después de 3s)

    Note over B,S: Streaming
    B->>S: GET /dashboard
    S->>B: HTML parcial + skeleton (inmediato)
    S->>B: Chunk: ResumenRapido (200ms)
    S->>B: Chunk: GraficoVentas (3s después)
    B->>B: Cada chunk se inserta progresivamente
```

---

## Tabla Comparativa

| Estrategia | Cuándo se genera | Datos frescos | Performance | SEO | Caso de uso |
|-----------|-----------------|---------------|-------------|-----|-------------|
| SSG | Build time | No (hasta rebuild) | Excelente | Excelente | Blog, docs, landing |
| SSR | Cada request | Sí (siempre) | Buena | Excelente | Dashboard personalizado |
| ISR | Build + revalidación | Periódicamente | Excelente | Excelente | E-commerce, noticias |
| CSR | En navegador | Sí (del cliente) | Variable | Pobre | Admin panels, tiempo real |
| Streaming | Progresivo | Sí (del servidor) | Excelente | Excelente | Páginas con datos mixtos |

---

## Cómo Elegir la Estrategia

```mermaid
flowchart TD
    A{¿Los datos cambian?}
    A -->|Nunca/Raramente| B[SSG]
    A -->|Cada X minutos/horas| C[ISR]
    A -->|En cada request| D{¿Necesita SEO?}
    D -->|Sí| E[SSR + Streaming]
    D -->|No| F{¿Datos por usuario?}
    F -->|Sí| G[SSR]
    F -->|No| H[CSR]
```

---

## Caching en Next.js 15

```typescript
// Next.js 15: fetch NO cachea por defecto (cambio vs Next 14)

// Sin caché (dinámico por defecto en Next 15)
await fetch(url);

// Forzar caché (estático)
await fetch(url, { cache: "force-cache" });

// Revalidación temporal (ISR)
await fetch(url, { next: { revalidate: 3600 } });

// Sin caché explícito (SSR)
await fetch(url, { cache: "no-store" });

// Con tags para revalidación selectiva
await fetch(url, { next: { tags: ["productos"] } });
```

---

## Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Confundir SSR con Server Components | SSR = técnica de rendering; SC = modelo de componentes |
| "SSG no puede tener datos" | SSG hace fetch en build time |
| No usar Streaming con Suspense | Es la estrategia más moderna para datos mixtos |
| Pensar que ISR necesita redeployment | ISR revalida automáticamente sin redeploy |
| No saber que fetch cambió en Next 15 | En Next 15, fetch no cachea por defecto |
| "CSR es malo" | CSR es perfecto para dashboards privados y datos en tiempo real |

---

## Ejercicios

1. Crea una página de blog con SSG y `generateStaticParams`.
2. Crea un dashboard con SSR que use cookies para autenticación.
3. Implementa una página de productos con ISR (revalidación cada 5 minutos).
4. Usa Streaming con Suspense para cargar 3 secciones de datos a diferente velocidad.

---

## FAQ

**P: ¿Puedo mezclar estrategias en una misma app?**
R: Sí. Cada ruta puede tener su propia estrategia. Es lo normal.

**P: ¿ISR funciona sin Vercel?**
R: Sí, pero requiere un servidor Node.js. En exportación estática no funciona.

**P: ¿Streaming funciona con todos los hosting?**
R: Necesita un servidor que soporte streaming HTTP. Vercel, AWS Lambda (streaming mode), etc.

---

## Checklist

- [ ] Entiendo SSG, SSR, ISR, CSR y Streaming
- [ ] Sé cuándo usar cada estrategia
- [ ] Puedo generar páginas estáticas con generateStaticParams
- [ ] Uso revalidación temporal y bajo demanda
- [ ] Implemento Streaming con Suspense
- [ ] Entiendo el sistema de caching de Next.js 15
