# 09 - Preguntas de Entrevista Frontend Nivel Staff

## 1. ¿Como diseñas una arquitectura de micro-frontends?

**Cuando usarla:** Multiples equipos, aplicacion muy grande, deploys independientes necesarios.

**Approaches:**

| Approach | Pros | Contras |
|----------|------|---------|
| Module Federation (Webpack/Vite) | Compartir dependencias, lazy load | Config compleja |
| iframes | Aislamiento total | UX pobre, comunicacion limitada |
| Web Components | Framework agnostic | Hidratacion compleja |
| Route-based (Next.js zones) | Simple, familiar | Menos granular |

```tsx
// Module Federation - Shell App
// next.config.ts del shell
const nextConfig = {
  webpack: (config) => {
    config.plugins.push(
      new ModuleFederationPlugin({
        name: 'shell',
        remotes: {
          checkout: 'checkout@http://checkout.example.com/remoteEntry.js',
          catalog: 'catalog@http://catalog.example.com/remoteEntry.js',
        },
        shared: ['react', 'react-dom'],
      })
    );
    return config;
  },
};

// Consumir micro-frontend
const CheckoutModule = React.lazy(() => import('checkout/CheckoutPage'));

export default function CheckoutPage() {
  return (
    <Suspense fallback={<Loading />}>
      <CheckoutModule />
    </Suspense>
  );
}
```

**Decision clave:** Solo usar micro-frontends si tienes 3+ equipos trabajando en el mismo producto. Para < 3 equipos, un monorepo con Next.js es suficiente.

## 2. ¿Como estableces un Performance Budget?

```
Metricas objetivo:
- LCP (Largest Contentful Paint): < 2.5s
- FID (First Input Delay): < 100ms
- CLS (Cumulative Layout Shift): < 0.1
- TTI (Time to Interactive): < 3.5s
- Bundle size JS: < 200KB gzipped (initial load)
- Bundle size CSS: < 50KB gzipped
```

**Implementacion:**

```javascript
// next.config.ts - Performance budgets
const nextConfig = {
  experimental: {
    webpackBuildWorker: true,
  },
};

// bundle-analyzer para detectar dependencias grandes
// package.json
{
  "scripts": {
    "analyze": "ANALYZE=true next build"
  }
}
```

**Herramientas de monitoreo:**
- Lighthouse CI en el pipeline
- Web Vitals reportando a analytics
- Bundle size checks en PRs (bundlewatch)

## 3. ¿Como decides la estrategia de rendering en Next.js 15?

```mermaid
graph TD
    Q1{El contenido cambia por usuario?}
    Q1 -->|No| Q2{Cambia frecuentemente?}
    Q1 -->|Si| Q3{Necesita SEO?}

    Q2 -->|No| SSG[Static - SSG/ISR]
    Q2 -->|Si, cada minutos| ISR[ISR con revalidate]
    Q2 -->|Si, real-time| SSR[Server Component dinamic]

    Q3 -->|No| CSR[Client Component]
    Q3 -->|Si| SSR2[SSR con cookies/headers]

    style SSG fill:#4CAF50,color:#fff
    style CSR fill:#FF9800,color:#fff
    style SSR fill:#2196F3,color:#fff
```

| Estrategia | Pagina de ejemplo | Cache |
|------------|-------------------|-------|
| Static (SSG) | /about, /docs | Build time, CDN |
| ISR | /products/[id] | Revalidate cada N seg |
| Dynamic SSR | /dashboard | No cache o cache corto |
| Client (CSR) | Widgets interactivos | Browser cache |

## 4. ¿Como manejas state management a escala?

**Principio: Separar server state de client state.**

```tsx
// Server State -> TanStack Query (cache, sync, deduplication)
// Client State -> Zustand (UI state, forms, ephemeral)

// Estructura recomendada
src/
  stores/         // Zustand stores (client state)
    useAuthStore.ts
    useUIStore.ts
  hooks/
    queries/      // TanStack Query hooks (server state)
      useUsers.ts
      useOrders.ts
```

**Decision tree:**

| Tipo de estado | Herramienta | Ejemplo |
|---------------|-------------|---------|
| Server data (remote) | TanStack Query | Users, products, orders |
| Global UI | Zustand | Theme, sidebar open, modals |
| Form state | React Hook Form | Input values, validation |
| URL state | nuqs / searchParams | Filters, pagination, tabs |
| Local component | useState | Dropdown open, hover |

## 5. ¿Como creas un Design System escalable?

**Capas:**

1. **Tokens:** Colores, spacing, typography (CSS variables)
2. **Primitives:** Button, Input, Card (sin logica de negocio)
3. **Patterns:** SearchBar, DataTable, Pagination (composicion de primitives)
4. **Features:** ProductCard, UserProfile (domain-specific)

```tsx
// Tokens via CSS variables + Tailwind
// globals.css
@layer base {
  :root {
    --color-primary: 220 90% 56%;
    --color-secondary: 260 80% 50%;
    --radius: 0.5rem;
  }
  .dark {
    --color-primary: 220 90% 66%;
    --color-secondary: 260 80% 70%;
  }
}

// tailwind.config.ts
{
  theme: {
    extend: {
      colors: {
        primary: 'hsl(var(--color-primary) / <alpha-value>)',
        secondary: 'hsl(var(--color-secondary) / <alpha-value>)',
      },
      borderRadius: {
        DEFAULT: 'var(--radius)',
      }
    }
  }
}
```

**Tooling:** Storybook para documentacion, Chromatic para visual regression testing.

## 6. ¿Como implementas accesibilidad (a11y) a escala?

**Checklist obligatorio por componente:**
- Keyboard navigation (Tab, Enter, Escape, Arrow keys)
- Screen reader support (aria-labels, roles, live regions)
- Color contrast (4.5:1 texto normal, 3:1 texto grande)
- Focus management (visible focus rings, focus trapping en modals)
- Reduced motion (`prefers-reduced-motion`)

```tsx
// Headless UI pattern - accesibilidad built-in
import { Dialog, DialogContent, DialogTitle } from '@radix-ui/react-dialog';

// Focus trap automatico, Escape cierra, aria-* automaticos
export function Modal({ open, onClose, title, children }) {
  return (
    <Dialog open={open} onOpenChange={onClose}>
      <DialogContent>
        <DialogTitle>{title}</DialogTitle>
        {children}
      </DialogContent>
    </Dialog>
  );
}

// Testing de accesibilidad automatizado
// jest-axe en unit tests
import { axe } from 'jest-axe';

test('Button is accessible', async () => {
  const { container } = render(<Button>Click me</Button>);
  const results = await axe(container);
  expect(results).toHaveNoViolations();
});
```

## 7. ¿Como configuras CI/CD para un proyecto frontend?

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'pnpm'
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint
      - run: pnpm type-check
      - run: pnpm test --coverage
      - run: pnpm build

  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
      - run: pnpm install --frozen-lockfile
      - run: pnpm exec playwright install --with-deps
      - run: pnpm test:e2e

  lighthouse:
    runs-on: ubuntu-latest
    needs: quality
    steps:
      - uses: treosh/lighthouse-ci-action@v11
        with:
          budgetPath: ./lighthouse-budget.json
          uploadArtifacts: true
```

## 8. ¿Monorepo o multirepo para frontend?

| Aspecto | Monorepo | Multirepo |
|---------|----------|-----------|
| Compartir codigo | Facil (workspace packages) | Necesita npm packages |
| Refactoring cross-package | Atomico | Coordinado entre repos |
| CI/CD | Complejo (affected only) | Simple por repo |
| Tooling | Turborepo, Nx | Standard |
| **Usar cuando** | 1 equipo, codigo compartido | Equipos independientes |

```
# Estructura monorepo con Turborepo
apps/
  web/          # Next.js app principal
  admin/        # Dashboard admin
  docs/         # Documentacion
packages/
  ui/           # Design system compartido
  config/       # ESLint, TS, Tailwind configs
  utils/        # Helpers compartidos
  api-client/   # Cliente API tipado
```

## 9. ¿Como optimizas Web Vitals en produccion?

**LCP (< 2.5s):**
- Preload critical assets (`<link rel="preload">`)
- next/image con priority para hero images
- Server Components para HTML inmediato
- Font optimization (`next/font`)

**CLS (< 0.1):**
- Siempre definir width/height en imagenes
- Skeleton loaders con tamanos fijos
- No inyectar contenido above-the-fold despues del load

**INP (< 200ms) - reemplazo de FID:**
- Evitar renders pesados en event handlers
- useTransition para updates no urgentes
- Web Workers para calculo pesado
- Virtualizar listas largas (TanStack Virtual)

```tsx
// useTransition para no bloquear la UI
function SearchPage() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);
  const [isPending, startTransition] = useTransition();

  function handleSearch(e) {
    setQuery(e.target.value); // Urgente: actualizar input
    startTransition(() => {
      setResults(filterLargeDataset(e.target.value)); // No urgente
    });
  }

  return (
    <>
      <input value={query} onChange={handleSearch} />
      {isPending ? <Spinner /> : <ResultsList results={results} />}
    </>
  );
}
```

## 10. ¿Como manejas feature flags en frontend?

```tsx
// Feature flag provider
import { useFeatureFlags } from '@/lib/feature-flags';

export function ProductPage({ product }) {
  const { isEnabled } = useFeatureFlags();

  return (
    <div>
      <ProductInfo product={product} />

      {isEnabled('new-checkout-flow') && (
        <NewCheckoutButton product={product} />
      )}

      {!isEnabled('new-checkout-flow') && (
        <LegacyCheckoutButton product={product} />
      )}

      {isEnabled('ai-recommendations') && (
        <AIRecommendations productId={product.id} />
      )}
    </div>
  );
}
```

**Herramientas:** LaunchDarkly, Unleash, Flagsmith, o custom con Redis + API.

**Principios:**
- Flags deben ser temporales (remover despues de rollout completo)
- Nombrar descriptivamente: `enable-new-checkout-v2`
- Separar flags de negocio (A/B test) de flags de release
