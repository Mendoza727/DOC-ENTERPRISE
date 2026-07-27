# 02 - Optimización de Bundle

## Introducción

El tamaño del bundle JavaScript impacta directamente en el tiempo de carga de la aplicación. Un bundle más pequeño significa menor tiempo de descarga, parsing y ejecución.

---

## Code Splitting

Code splitting divide el bundle en chunks más pequeños que se cargan bajo demanda.

### `React.lazy` + `Suspense`

```typescript
import { lazy, Suspense } from "react";

// En lugar de:
// import { Dashboard } from "./pages/Dashboard";

// Se carga solo cuando se necesita:
const Dashboard = lazy(() => import("./pages/Dashboard"));
const Settings = lazy(() => import("./pages/Settings"));
const Analytics = lazy(() => import("./pages/Analytics"));

function App() {
  return (
    <Suspense fallback={<LoadingSpinner />}>
      <Routes>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/settings" element={<Settings />} />
        <Route path="/analytics" element={<Analytics />} />
      </Routes>
    </Suspense>
  );
}

function LoadingSpinner() {
  return (
    <div className="flex items-center justify-center min-h-screen">
      <div className="animate-spin h-12 w-12 border-4 border-blue-500 border-t-transparent rounded-full" />
    </div>
  );
}
```

### Lazy con named exports

```typescript
// utils/lazyImport.ts
export function lazyImport<
  T extends Record<string, unknown>,
  K extends keyof T
>(factory: () => Promise<T>, name: K) {
  return lazy(() =>
    factory().then((module) => ({
      default: module[name] as React.ComponentType,
    }))
  );
}

// Uso:
const UserProfile = lazyImport(
  () => import("./components/UserProfile"),
  "UserProfile"
);
```

### Lazy loading de componentes pesados

```typescript
import { lazy, Suspense, useState } from "react";

// El editor de código solo se carga si el usuario lo necesita
const CodeEditor = lazy(() => import("./components/CodeEditor"));
const ChartDashboard = lazy(() => import("./components/ChartDashboard"));

function FeaturePage() {
  const [showEditor, setShowEditor] = useState(false);
  const [showCharts, setShowCharts] = useState(false);

  return (
    <div>
      <button onClick={() => setShowEditor(true)}>Abrir Editor</button>
      <button onClick={() => setShowCharts(true)}>Ver Gráficos</button>

      {showEditor && (
        <Suspense fallback={<p>Cargando editor...</p>}>
          <CodeEditor />
        </Suspense>
      )}

      {showCharts && (
        <Suspense fallback={<p>Cargando gráficos...</p>}>
          <ChartDashboard />
        </Suspense>
      )}
    </div>
  );
}
```

---

## Dynamic Imports

### Import dinámico de módulos

```typescript
// Cargar una librería solo cuando se necesita
async function exportToPDF(data: ReportData) {
  const { jsPDF } = await import("jspdf");
  const doc = new jsPDF();
  doc.text(data.title, 10, 10);
  doc.save("report.pdf");
}

async function formatWithPrettier(code: string) {
  const prettier = await import("prettier/standalone");
  const parserTS = await import("prettier/plugins/typescript");
  return prettier.format(code, {
    parser: "typescript",
    plugins: [parserTS],
  });
}
```

---

## Tree Shaking

Tree shaking elimina código no utilizado del bundle final.

### Imports correctos (tree-shakeable)

```typescript
// MAL - importa todo el paquete
import _ from "lodash";
const result = _.groupBy(data, "category");

// BIEN - importa solo la función necesaria
import groupBy from "lodash/groupBy";
const result = groupBy(data, "category");

// MAL - barrel export puede prevenir tree shaking
import { Button } from "@/components";

// BIEN - import directo
import { Button } from "@/components/ui/Button";
```

### Verificar tree shaking

```typescript
// package.json - marcar el paquete como side-effect free
{
  "name": "mi-libreria",
  "sideEffects": false
  // o especificar archivos con side effects:
  // "sideEffects": ["*.css", "./src/polyfills.ts"]
}
```

### Alternativas más ligeras

| Paquete pesado | Alternativa ligera | Ahorro aprox. |
|---------------|-------------------|---------------|
| `moment` (300KB) | `date-fns` (tree-shakeable) | ~250KB |
| `lodash` (70KB) | `lodash-es` (tree-shakeable) | ~60KB |
| `axios` (30KB) | `ky` (5KB) o `fetch` nativo | ~25KB |
| `uuid` (12KB) | `crypto.randomUUID()` | 12KB |
| `classnames` (2KB) | `clsx` (< 1KB) | 1KB |
| `chart.js` (200KB) | Importar solo módulos usados | ~100KB |

---

## Bundle Analyzer

### Configuración con Vite

```bash
pnpm add -D rollup-plugin-visualizer
```

```typescript
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import { visualizer } from "rollup-plugin-visualizer";

export default defineConfig({
  plugins: [
    react(),
    visualizer({
      open: true,
      filename: "stats.html",
      gzipSize: true,
      brotliSize: true,
    }),
  ],
});
```

### Configuración con Next.js

```bash
pnpm add -D @next/bundle-analyzer
```

```typescript
// next.config.ts
import type { NextConfig } from "next";

const withBundleAnalyzer = require("@next/bundle-analyzer")({
  enabled: process.env.ANALYZE === "true",
});

const config: NextConfig = {
  // ...
};

export default withBundleAnalyzer(config);
```

```bash
ANALYZE=true pnpm build
```

### Interpretar el reporte

```mermaid
graph TD
    A[Bundle Total: 500KB] --> B[vendor.js: 300KB]
    A --> C[app.js: 150KB]
    A --> D[chunks: 50KB]

    B --> B1[react-dom: 130KB]
    B --> B2[date-fns: 40KB]
    B --> B3[zod: 30KB]
    B --> B4[zustand: 5KB]
    B --> B5[otros: 95KB]

    C --> C1[pages: 80KB]
    C --> C2[components: 50KB]
    C --> C3[utils: 20KB]

    style B fill:#e74c3c,color:#fff
    style B1 fill:#c0392b,color:#fff
```

---

## Estrategias de chunking

### Vite: manual chunks

```typescript
// vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          "react-vendor": ["react", "react-dom"],
          "router": ["react-router-dom"],
          "query": ["@tanstack/react-query"],
          "ui": ["@radix-ui/react-dialog", "@radix-ui/react-dropdown-menu"],
        },
      },
    },
  },
});
```

### Función de chunking inteligente

```typescript
// vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks(id) {
          if (id.includes("node_modules")) {
            if (id.includes("react") || id.includes("react-dom")) {
              return "react-vendor";
            }
            if (id.includes("@tanstack")) {
              return "tanstack";
            }
            return "vendor";
          }
        },
      },
    },
  },
});
```

---

## Compresión y minificación

### Configuración de compresión

```bash
pnpm add -D vite-plugin-compression
```

```typescript
import viteCompression from "vite-plugin-compression";

export default defineConfig({
  plugins: [
    react(),
    viteCompression({
      algorithm: "brotliCompress",
      ext: ".br",
    }),
    viteCompression({
      algorithm: "gzip",
      ext: ".gz",
    }),
  ],
});
```

### Comparación de compresión

| Método | Ratio típico | Soporte navegador |
|--------|-------------|-------------------|
| Sin compresión | 1x | Todos |
| Gzip | 3-5x | 99%+ |
| Brotli | 4-6x | 97%+ |

---

## Presupuesto de bundle

```typescript
// vite.config.ts
export default defineConfig({
  build: {
    chunkSizeWarningLimit: 500, // KB - warning si chunk > 500KB
    rollupOptions: {
      output: {
        // Limitar tamaño de chunks
        experimentalMinChunkSize: 10_000, // bytes
      },
    },
  },
});
```

### Tabla de presupuesto recomendado

| Tipo de chunk | Máximo recomendado | Crítico |
|---------------|-------------------|---------|
| Entry point | 100KB (gzip) | > 200KB |
| Vendor | 150KB (gzip) | > 300KB |
| Lazy chunk | 50KB (gzip) | > 100KB |
| CSS total | 50KB (gzip) | > 100KB |
| Total app | 300KB (gzip) | > 500KB |

---

## Checklist de optimización de bundle

- [ ] Ejecutar bundle analyzer y revisar módulos grandes
- [ ] Reemplazar librerías pesadas por alternativas ligeras
- [ ] Implementar code splitting en rutas
- [ ] Lazy load de componentes pesados (editores, charts, mapas)
- [ ] Verificar que tree shaking funciona (`sideEffects: false`)
- [ ] Configurar compresión Brotli/Gzip
- [ ] Establecer presupuesto de bundle
- [ ] Configurar manual chunks para separar vendor
- [ ] Usar dynamic imports para funcionalidad ocasional

---

## Ejercicios propuestos

1. **Análisis**: Ejecuta el bundle analyzer en tu proyecto y documenta los 5 módulos más grandes.
2. **Code splitting**: Implementa lazy loading en todas las rutas de una SPA.
3. **Tree shaking**: Reemplaza imports de `lodash` por `lodash-es` y mide la diferencia.
4. **Presupuesto**: Configura un CI check que falle si el bundle supera un límite.

---

## FAQ

**¿Cuánto debería pesar mi app React?**
Una app React típica debería estar por debajo de 200-300KB (gzipped) para el bundle inicial. Con Next.js y Server Components, el JavaScript enviado al cliente puede ser mucho menor.

**¿El code splitting afecta la experiencia del usuario?**
Puede haber un breve loading al navegar por primera vez. Usa `<link rel="prefetch">` o `router.prefetch()` para pre-cargar rutas probables.

**¿Tree shaking funciona con CommonJS?**
No eficientemente. Los bundlers necesitan ESM (`import/export`) para hacer tree shaking. Busca versiones ESM de las librerías (como `lodash-es`).

---

> Siguiente: [03-rendering.md](./03-rendering.md)
