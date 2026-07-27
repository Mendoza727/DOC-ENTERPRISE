# 06 - Metadata y SEO

## Objetivo

Configurar metadata para SEO en Next.js 15 usando la Metadata API: títulos,
descripciones, Open Graph, Twitter Cards, sitemap y robots.

---

## Metadata API — Configuración Estática

```typescript
// app/layout.tsx — Metadata global
import type { Metadata } from "next";

export const metadata: Metadata = {
  // Título de la pestaña del navegador
  title: {
    template: "%s | Mi App",    // Template: las páginas hijas insertan su título
    default: "Mi App"           // Si la página no define título
  },

  // Meta description (aparece en Google)
  description: "Plataforma de gestión de proyectos moderna y colaborativa",

  // Palabras clave (menos relevante hoy, pero no sobra)
  keywords: ["gestión", "proyectos", "colaboración", "Next.js"],

  // Autor
  authors: [{ name: "Mi Empresa", url: "https://miempresa.com" }],

  // URL canónica base
  metadataBase: new URL("https://miapp.com"),

  // Robots por defecto
  robots: {
    index: true,
    follow: true,
    googleBot: {
      index: true,
      follow: true,
      "max-video-preview": -1,
      "max-image-preview": "large",
      "max-snippet": -1,
    },
  },

  // Favicon
  icons: {
    icon: "/favicon.ico",
    apple: "/apple-touch-icon.png",
  },
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="es">
      <body>{children}</body>
    </html>
  );
}
```

### Metadata por página

```typescript
// app/about/page.tsx — Metadata específica
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Acerca de",  // Se inserta en el template: "Acerca de | Mi App"
  description: "Conoce más sobre nuestra empresa y equipo",
};

export default function AboutPage() {
  return <h1>Acerca de</h1>;
}
```

---

## Metadata Dinámica — generateMetadata

```typescript
// app/blog/[slug]/page.tsx — Metadata dinámica según el contenido
import type { Metadata, ResolvingMetadata } from "next";

interface PageProps {
  params: Promise<{ slug: string }>;
  searchParams: Promise<{ [key: string]: string | string[] | undefined }>;
}

// generateMetadata se ejecuta en el servidor antes del render
export async function generateMetadata(
  { params }: PageProps,
  parent: ResolvingMetadata
): Promise<Metadata> {
  const { slug } = await params;

  // Fetch datos para generar metadata
  const post = await fetch(`https://api.ejemplo.com/blog/${slug}`).then(r => r.json());

  // Acceder a metadata del padre si necesitas extenderla
  const previousImages = (await parent).openGraph?.images || [];

  return {
    title: post.titulo,
    description: post.resumen,
    openGraph: {
      title: post.titulo,
      description: post.resumen,
      images: [post.imagenUrl, ...previousImages],
      type: "article",
      publishedTime: post.fechaPublicacion,
      authors: [post.autor],
    },
    twitter: {
      card: "summary_large_image",
      title: post.titulo,
      description: post.resumen,
      images: [post.imagenUrl],
    },
  };
}

export default async function BlogPost({ params }: PageProps) {
  const { slug } = await params;
  const post = await fetch(`https://api.ejemplo.com/blog/${slug}`).then(r => r.json());

  return (
    <article>
      <h1>{post.titulo}</h1>
      <p>{post.contenido}</p>
    </article>
  );
}
```

---

## Open Graph

Open Graph controla cómo se ve tu página cuando se comparte en redes sociales.

```typescript
export const metadata: Metadata = {
  openGraph: {
    title: "Mi App - Gestión de Proyectos",
    description: "La mejor plataforma para gestionar proyectos",
    url: "https://miapp.com",
    siteName: "Mi App",
    images: [
      {
        url: "https://miapp.com/og-image.png",  // Imagen 1200x630px recomendada
        width: 1200,
        height: 630,
        alt: "Mi App - Gestión de Proyectos",
      },
    ],
    locale: "es_ES",
    type: "website",
  },
};
```

### Open Graph para artículos

```typescript
openGraph: {
  type: "article",
  publishedTime: "2025-01-15T00:00:00.000Z",
  modifiedTime: "2025-01-20T00:00:00.000Z",
  authors: ["Carlos García"],
  tags: ["React", "Next.js", "TypeScript"],
}
```

---

## Twitter Cards

```typescript
export const metadata: Metadata = {
  twitter: {
    card: "summary_large_image",    // "summary" | "summary_large_image" | "app" | "player"
    title: "Mi App",
    description: "Gestión de proyectos moderna",
    site: "@miapp",                 // Cuenta de Twitter
    creator: "@autor",              // Autor del contenido
    images: ["https://miapp.com/twitter-card.png"],
  },
};
```

---

## Sitemap

```typescript
// app/sitemap.ts — Genera sitemap.xml automáticamente
import type { MetadataRoute } from "next";

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  // Obtener rutas dinámicas
  const posts = await fetch("https://api.ejemplo.com/posts").then(r => r.json());

  const blogEntries: MetadataRoute.Sitemap = posts.map((post: { slug: string; updatedAt: string }) => ({
    url: `https://miapp.com/blog/${post.slug}`,
    lastModified: new Date(post.updatedAt),
    changeFrequency: "weekly" as const,
    priority: 0.7,
  }));

  return [
    {
      url: "https://miapp.com",
      lastModified: new Date(),
      changeFrequency: "daily",
      priority: 1,
    },
    {
      url: "https://miapp.com/about",
      lastModified: new Date(),
      changeFrequency: "monthly",
      priority: 0.5,
    },
    {
      url: "https://miapp.com/blog",
      lastModified: new Date(),
      changeFrequency: "daily",
      priority: 0.8,
    },
    ...blogEntries,
  ];
}
// Genera: https://miapp.com/sitemap.xml
```

---

## Robots

```typescript
// app/robots.ts — Genera robots.txt
import type { MetadataRoute } from "next";

export default function robots(): MetadataRoute.Robots {
  return {
    rules: [
      {
        userAgent: "*",
        allow: "/",
        disallow: ["/api/", "/admin/", "/dashboard/"],
      },
      {
        userAgent: "Googlebot",
        allow: "/",
      },
    ],
    sitemap: "https://miapp.com/sitemap.xml",
  };
}
// Genera: https://miapp.com/robots.txt
```

---

## JSON-LD (Structured Data)

```typescript
// app/layout.tsx o en páginas específicas
export default function RootLayout({ children }: { children: React.ReactNode }) {
  const jsonLd = {
    "@context": "https://schema.org",
    "@type": "Organization",
    name: "Mi App",
    url: "https://miapp.com",
    logo: "https://miapp.com/logo.png",
    sameAs: [
      "https://twitter.com/miapp",
      "https://github.com/miapp",
    ],
  };

  return (
    <html lang="es">
      <body>
        {/* JSON-LD para datos estructurados de Google */}
        <script
          type="application/ld+json"
          dangerouslySetInnerHTML={{ __html: JSON.stringify(jsonLd) }}
        />
        {children}
      </body>
    </html>
  );
}

// JSON-LD para un artículo
function ArticleJsonLd({ post }: { post: { titulo: string; descripcion: string; fecha: string; autor: string; imagen: string } }) {
  const jsonLd = {
    "@context": "https://schema.org",
    "@type": "Article",
    headline: post.titulo,
    description: post.descripcion,
    image: post.imagen,
    datePublished: post.fecha,
    author: {
      "@type": "Person",
      name: post.autor,
    },
  };

  return (
    <script
      type="application/ld+json"
      dangerouslySetInnerHTML={{ __html: JSON.stringify(jsonLd) }}
    />
  );
}
```

---

## Tabla Resumen de Metadata

| Propiedad | Propósito | Dónde aparece |
|-----------|----------|---------------|
| `title` | Título de la pestaña | Pestaña del navegador, Google |
| `description` | Descripción | Resultados de búsqueda |
| `openGraph` | Vista previa en redes | Facebook, LinkedIn, WhatsApp |
| `twitter` | Vista previa en Twitter/X | Twitter/X |
| `robots` | Control de indexación | Crawlers |
| `sitemap` | Mapa del sitio | Crawlers |
| `icons` | Favicons | Pestaña, bookmarks |
| `manifest` | PWA manifest | Instalación de app |
| `alternates` | Idiomas / canonical | SEO internacional |

---

## Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Metadata en Client Components | `metadata` solo funciona en Server Components |
| No usar template para títulos | `title.template` evita repetir el nombre de la app |
| Olvidar metadataBase | Las URLs relativas en OG no funcionan sin ella |
| Imágenes OG de tamaño incorrecto | Recomendado: 1200x630px |
| No generar sitemap | Los crawlers indexan mejor con sitemap.xml |
| No usar generateMetadata para rutas dinámicas | Metadata estática no puede usar datos de la ruta |

---

## Ejercicios

1. Configura metadata global con título template y Open Graph para toda tu app.
2. Implementa `generateMetadata` para una página de producto con datos dinámicos.
3. Crea `sitemap.ts` con rutas estáticas y dinámicas.
4. Agrega JSON-LD para un producto (schema.org/Product).

---

## FAQ

**P: ¿La Metadata API reemplaza a `<Head>` de next/head?**
R: Sí, en App Router. `next/head` es del Pages Router (legacy).

**P: ¿Puedo tener metadata diferente por idioma?**
R: Sí. Usa `alternates.languages` y route groups por idioma.

**P: ¿La metadata afecta el rendimiento?**
R: No significativamente. Se genera en el servidor y se incluye en el HTML.

---

## Checklist

- [ ] Configuro metadata global con título template
- [ ] Uso generateMetadata para páginas dinámicas
- [ ] Configuro Open Graph con imagen adecuada
- [ ] Agrego Twitter Cards
- [ ] Genero sitemap.xml dinámico
- [ ] Configuro robots.txt
- [ ] Incluyo JSON-LD para datos estructurados
