# 02 - Entrevista: Next.js

[<< Anterior: React Core](./01-react-core.md) | [Siguiente: TypeScript >>](./03-typescript.md)

---

## Explicacion Teorica

Las preguntas sobre **Next.js** en entrevistas evaluan la comprension del candidato sobre renderizado del lado del servidor, estrategias de caching, el App Router, React Server Components y la capacidad de tomar decisiones arquitectonicas informadas. Next.js se ha consolidado como el framework React dominante para produccion, por lo que su dominio es requisito en la mayoria de posiciones mid y senior.

Los entrevistadores buscan candidatos que no solo sepan usar Next.js, sino que entiendan las implicaciones de rendimiento, SEO y experiencia de usuario de cada estrategia de renderizado, y puedan justificar sus decisiones tecnicas.

---

## Cuando Estudiar Estos Temas

### Priorizar cuando:
- La posicion requiere Next.js explicitamente
- El proyecto usa SSR, SSG o ISR
- Se espera conocimiento de Server Components
- La entrevista incluye preguntas de arquitectura frontend

### Puede esperar si:
- La posicion es puramente frontend con SPA (Create React App / Vite)
- El rol es principalmente backend con algo de React

---

## Ventajas de Dominar Next.js en Entrevistas

| Ventaja | Impacto |
|---------|---------|
| Diferenciacion como candidato | Pocos dominan App Router en profundidad |
| Versatilidad tecnica | Demuestra capacidad full-stack |
| Arquitectura informada | Puedes justificar decisiones de rendering |
| Preparacion para el futuro | RSC es la direccion del ecosistema React |

---

## Preguntas de Entrevista

### Nivel Junior

#### P1: Cual es la diferencia entre SSR y SSG?

**Respuesta esperada:**

| Aspecto | SSR (Server-Side Rendering) | SSG (Static Site Generation) |
|---------|---------------------------|------------------------------|
| Cuando se genera | En cada request | En build time |
| Tiempo de respuesta | Depende del servidor | Instantaneo (CDN) |
| Datos | Siempre frescos | Estaticos hasta rebuild |
| Caso de uso | Dashboard, datos personalizados | Blog, docs, landing pages |
| Costo servidor | Alto (computa por request) | Bajo (archivos estaticos) |

```typescript
// SSG - Datos en build time
// app/blog/[slug]/page.tsx
export async function generateStaticParams() {
  const posts = await getPosts();
  return posts.map(post => ({ slug: post.slug }));
}

// SSR - Datos en cada request
// app/dashboard/page.tsx
export const dynamic = 'force-dynamic';
async function DashboardPage() {
  const data = await fetchDashboardData(); // Se ejecuta en cada request
  return <Dashboard data={data} />;
}
```

**Error comun:** No mencionar ISR (Incremental Static Regeneration) como punto intermedio.

#### P2: Que es el App Router y en que se diferencia del Pages Router?

**Respuesta esperada:**

| Caracteristica | Pages Router | App Router |
|----------------|-------------|------------|
| Directorio | `pages/` | `app/` |
| Componentes por defecto | Client Components | Server Components |
| Data fetching | `getServerSideProps`, `getStaticProps` | `fetch` directo en componentes async |
| Layouts | `_app.tsx`, `_document.tsx` | `layout.tsx` anidados (no se re-montan) |
| Loading states | Manual | `loading.tsx` automatico |
| Error handling | `_error.tsx` global | `error.tsx` por segmento |
| Streaming | No | Si, con Suspense |
| Server Actions | No | Si |

**Error comun:** No saber que los layouts del App Router se preservan en navegacion (no se re-montan).

---

### Nivel Mid

#### P3: Que son los React Server Components y cual es su beneficio?

**Respuesta esperada:**

Los React Server Components (RSC) se ejecutan exclusivamente en el servidor. Sus beneficios principales:

1. **Zero bundle JavaScript** - No envian JS al cliente
2. **Acceso directo a backend** - Pueden consultar DB, leer archivos, llamar APIs internas
3. **Streaming** - Se envian progresivamente al cliente
4. **Mejor rendimiento inicial** - Menos JavaScript = Time to Interactive mas rapido

```typescript
// Server Component (default en App Router)
async function ProductPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  // Acceso directo a base de datos - IMPOSIBLE en client component
  const product = await db.product.findUnique({ where: { id } });
  const reviews = await db.review.findMany({ where: { productId: id } });

  return (
    <div>
      <ProductInfo product={product} />       {/* Server Component */}
      <AddToCartButton productId={id} />      {/* Client Component */}
      <ReviewsList reviews={reviews} />        {/* Server Component */}
    </div>
  );
}

// Client Component - necesita 'use client'
'use client';
function AddToCartButton({ productId }: { productId: string }) {
  const [added, setAdded] = useState(false);
  return (
    <button onClick={() => { addToCart(productId); setAdded(true); }}>
      {added ? 'Agregado' : 'Agregar al carrito'}
    </button>
  );
}
```

```mermaid
graph TD
    A[Request] --> B[Server Component Tree]
    B --> C[HTML + RSC Payload]
    C --> D[Enviar al cliente]
    D --> E[Hidratar solo Client Components]
    E --> F[Pagina interactiva]

    style B fill:#d4edda
    style E fill:#fff3cd
```

**Error comun:** Decir que RSC reemplazan SSR. Son complementarios: RSC define que componentes se ejecutan en el servidor, SSR define cuando se renderiza la pagina.

#### P4: Explica el sistema de caching de Next.js

**Respuesta esperada:**

Next.js tiene 4 capas de cache:

| Capa | Que cachea | Donde | Duracion | Invalidacion |
|------|-----------|-------|----------|-------------|
| Request Memoization | Llamadas `fetch` duplicadas en un render | Servidor | Un request | Automatica |
| Data Cache | Respuestas de `fetch` | Servidor | Persistente | `revalidateTag`, `revalidatePath` |
| Full Route Cache | HTML y RSC payload de rutas estaticas | Servidor | Persistente | Revalidacion, redeploy |
| Router Cache | RSC payload de rutas visitadas | Cliente | Sesion | `router.refresh()`, navegacion |

```typescript
// Sin cache - datos siempre frescos
const data = await fetch(url, { cache: 'no-store' });

// Cache con revalidacion temporal (ISR)
const data = await fetch(url, { next: { revalidate: 3600 } }); // 1 hora

// Cache con tags para invalidacion on-demand
const data = await fetch(url, { next: { tags: ['products'] } });

// Invalidar cache
import { revalidateTag, revalidatePath } from 'next/cache';
revalidateTag('products');
revalidatePath('/products');
```

**Error comun:** No conocer las 4 capas o confundir Data Cache con Full Route Cache.

#### P5: Como funciona el middleware en Next.js y cuando usarlo?

**Respuesta esperada:**

El middleware se ejecuta **antes** de que la request llegue a la ruta. Se define en `middleware.ts` en la raiz del proyecto. Se ejecuta en el Edge Runtime (no Node.js completo).

Casos de uso validos:
- Autenticacion y proteccion de rutas
- Redirecciones y rewrites
- A/B testing (con cookies)
- Geolocalizacion y i18n
- Rate limiting basico
- Headers de seguridad

Casos donde NO usar middleware:
- Consultas a base de datos (Edge Runtime limitado)
- Logica de negocio pesada
- Operaciones que requieren Node.js APIs completas

```typescript
// middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  const token = request.cookies.get('auth-token')?.value;
  const { pathname } = request.nextUrl;

  // Proteger rutas del dashboard
  if (pathname.startsWith('/dashboard') && !token) {
    const loginUrl = new URL('/login', request.url);
    loginUrl.searchParams.set('redirect', pathname);
    return NextResponse.redirect(loginUrl);
  }

  // Internacionalizacion
  const locale = request.headers.get('accept-language')?.split(',')[0] ?? 'es';
  const response = NextResponse.next();
  response.headers.set('x-locale', locale);
  return response;
}

export const config = {
  matcher: ['/((?!api|_next/static|_next/image|favicon.ico).*)'],
};
```

**Error comun:** Poner logica de base de datos en middleware o no configurar el matcher.

---

### Nivel Senior

#### P6: Como implementarias Partial Prerendering (PPR)?

**Respuesta esperada:**

PPR combina contenido estatico y dinamico en la misma ruta. La shell estatica se sirve instantaneamente desde CDN, mientras el contenido dinamico se streama despues usando Suspense boundaries.

```typescript
// app/product/[id]/page.tsx
import { Suspense } from 'react';

// La shell estatica incluye layout, header, estructura
// El contenido dinamico se streama despues
export default async function ProductPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  // Parte estatica: se prerenderiza
  const product = await getProduct(id); // cached/static

  return (
    <div>
      <ProductHeader product={product} />  {/* Estatico - instantaneo */}
      <Suspense fallback={<PriceSkeleton />}>
        <DynamicPrice productId={id} />    {/* Dinamico - streamed */}
      </Suspense>
      <Suspense fallback={<ReviewsSkeleton />}>
        <LiveReviews productId={id} />     {/* Dinamico - streamed */}
      </Suspense>
      <ProductDescription product={product} /> {/* Estatico - instantaneo */}
    </div>
  );
}
```

```mermaid
graph LR
    A[Request] --> B[Shell estatica desde CDN]
    B --> C[Envio instantaneo al cliente]
    C --> D[Streamed: Precio dinamico]
    C --> E[Streamed: Reviews en vivo]
    D --> F[Pagina completa]
    E --> F
```

**Error comun:** Confundir PPR con ISR o no entender el papel de Suspense en PPR.

#### P7: Server Actions vs API Routes - cuando usar cada uno?

**Respuesta esperada:**

| Criterio | Server Actions | API Routes |
|----------|---------------|------------|
| Proposito | Mutaciones desde UI React | API publica/externa |
| Invocacion | `form action` o llamada directa | HTTP request |
| Seguridad | CSRF automatico | Manual |
| Validacion | Zod + Server Action | Zod + Route handler |
| Consumidores | Solo tu app React | Mobile, terceros, webhooks |
| Progresiva enhancement | Si (funciona sin JS) | No |
| Revalidacion | `revalidatePath/Tag` integrado | Manual |

```typescript
// Server Action - para mutaciones desde la UI
'use server';
export async function updateProfile(formData: FormData) {
  const data = ProfileSchema.parse(Object.fromEntries(formData));
  await db.user.update({ where: { id: data.id }, data });
  revalidatePath('/profile');
}

// API Route - para API publica
// app/api/users/route.ts
export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);
  const page = Number(searchParams.get('page') ?? '1');
  const users = await db.user.findMany({ skip: (page - 1) * 10, take: 10 });
  return Response.json({ users, page });
}
```

**Error comun:** Usar API Routes para todo, incluso mutaciones internas que serian mas simples con Server Actions.

---

## Ejemplo Empresarial: E-commerce con Next.js

```typescript
// Estructura de un e-commerce real
// app/
//   layout.tsx              - Header, footer, providers
//   page.tsx                - Homepage (SSG + ISR)
//   products/
//     page.tsx              - Catalogo (ISR 60s)
//     [slug]/page.tsx       - Detalle producto (SSG + dynamic price)
//   cart/page.tsx            - Carrito ('use client')
//   checkout/page.tsx        - Checkout (protegido por middleware)
//   api/
//     webhook/route.ts       - Webhooks de pago
//     products/route.ts      - API publica para mobile
//   actions/
//     cart.ts                - Server Actions para carrito
//     order.ts               - Server Actions para pedidos

// Estrategia de rendering por pagina
// Homepage:        SSG (revalidate: 3600)
// Catalogo:        ISR (revalidate: 60)
// Detalle:         SSG + PPR (precio dinamico)
// Carrito:         CSR (estado local)
// Checkout:        SSR (datos del usuario)
```

---

## Diagrama: Flujo Completo de Next.js

```mermaid
graph TD
    A[Cliente] --> B[CDN/Edge]
    B --> C{Ruta cacheada?}
    C -->|Si| D[Respuesta desde cache]
    C -->|No| E[Middleware]
    E --> F{Autenticado?}
    F -->|No| G[Redirect /login]
    F -->|Si| H[Route Handler/Page]
    H --> I{Server Component?}
    I -->|Si| J[Render en servidor]
    I -->|No| K[Enviar JS bundle]
    J --> L[Streaming HTML + RSC Payload]
    L --> M[Hydration selectiva]
    K --> M
    M --> N[Pagina interactiva]
    D --> N
```

---

## Errores Comunes en Entrevistas

1. **Confundir Pages Router con App Router** - Son arquitecturas completamente diferentes, mencionar la correcta
2. **No conocer las 4 capas de cache** - Es la pregunta trampa mas comun en entrevistas Next.js
3. **Decir que RSC son solo SSR** - RSC es un modelo de componentes, SSR es una estrategia de rendering
4. **No saber cuando usar Server Actions vs API Routes** - Demuestra falta de criterio arquitectonico
5. **Ignorar el Edge Runtime** - Middleware y algunas rutas corren en Edge, no Node.js completo

---

## Buenas Practicas para Responder

1. **Siempre menciona trade-offs** - "SSG es mas rapido pero los datos pueden estar desactualizados"
2. **Conecta con rendimiento** - Los entrevistadores valoran que pienses en el usuario final
3. **Da ejemplos de proyectos reales** - "En un e-commerce usaria SSG para el catalogo e ISR para precios"
4. **Menciona alternativas** - "Podria usar Server Actions, pero si necesito una API publica, prefiero Route Handlers"
5. **Habla de migracion** - Si conoces Pages Router, explica como migrarias

---

## Checklist Pre-Entrevista Next.js

- [ ] Puedo explicar SSR vs SSG vs ISR con casos de uso reales
- [ ] Entiendo el App Router y sus archivos especiales
- [ ] Se que son los React Server Components y sus limitaciones
- [ ] Puedo describir las 4 capas de caching de Next.js
- [ ] Entiendo middleware y sus casos de uso apropiados
- [ ] Se la diferencia entre Server Actions y API Routes
- [ ] Puedo explicar Streaming y Suspense en Next.js
- [ ] Conozco generateStaticParams y su proposito
- [ ] Entiendo la directiva 'use client' y cuando es necesaria
- [ ] Puedo disenar la estrategia de rendering de una aplicacion real

---

## Enlaces Oficiales

- [Next.js Documentation](https://nextjs.org/docs)
- [App Router](https://nextjs.org/docs/app)
- [Caching](https://nextjs.org/docs/app/building-your-application/caching)
- [Server Components](https://nextjs.org/docs/app/building-your-application/rendering/server-components)
- [Server Actions](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations)

---

[<< Anterior: React Core](./01-react-core.md) | [Siguiente: TypeScript >>](./03-typescript.md)
