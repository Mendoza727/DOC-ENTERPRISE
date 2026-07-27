# 04 - Entrevista: Arquitectura y Patrones

[<< Anterior: TypeScript](./03-typescript.md) | [Volver al indice >>](../README.md)

---

## Explicacion Teorica

Las preguntas de **arquitectura y patrones** son las mas importantes en entrevistas para posiciones mid-senior y senior. Evaluan la capacidad del candidato para tomar decisiones de diseno a nivel de aplicacion: como organizar el codigo, que patrones de componentes usar, como manejar el estado, y como disenar una estrategia de testing efectiva. Estas preguntas no tienen una unica respuesta correcta; lo que importa es el razonamiento y la capacidad de evaluar trade-offs.

Un candidato senior debe demostrar que puede disenar la arquitectura de una aplicacion React completa, justificar cada decision, y anticipar problemas de escalabilidad, mantenibilidad y rendimiento antes de que ocurran.

---

## Cuando Estudiar Estos Temas

### Priorizar cuando:
- La posicion es mid-senior, senior o staff
- La entrevista incluye system design o arquitectura
- El rol implica tomar decisiones tecnicas para el equipo
- Se espera liderazgo tecnico

### Puede esperar si:
- La posicion es junior o entry-level
- La entrevista se enfoca solo en coding challenges

---

## Ventajas de Dominar Arquitectura

| Ventaja | Impacto |
|---------|---------|
| Proyectos escalables | El codigo crece sin volverse inmanejable |
| Equipos productivos | Convenciones claras reducen friccion |
| Debugging eficiente | Arquitectura predecible facilita encontrar bugs |
| Onboarding rapido | Nuevos miembros entienden la estructura |
| Testing efectivo | Separacion de responsabilidades permite tests unitarios |

---

## Preguntas de Entrevista

### Nivel Mid

#### P1: Como organizarias la estructura de carpetas de una aplicacion React grande?

**Respuesta esperada:**

La estructura recomendada es **feature-first** (por funcionalidad), no **type-first** (por tipo de archivo):

```
src/
  app/                    # Rutas (Next.js App Router)
  features/               # Modulos por funcionalidad
    auth/
      components/         # Componentes especificos de auth
      hooks/              # Hooks de auth
      actions/            # Server actions de auth
      types.ts            # Tipos de auth
      index.ts            # Barrel export
    products/
      components/
      hooks/
      actions/
      types.ts
      index.ts
  components/
    ui/                   # Componentes genericos (shadcn/ui)
    layout/               # Header, Footer, Sidebar
  hooks/                  # Hooks compartidos
  lib/                    # Utilidades, configuraciones
  types/                  # Tipos globales
```

```mermaid
graph TD
    A[Aplicacion] --> B[features/]
    A --> C[components/]
    A --> D[hooks/]
    A --> E[lib/]
    B --> F[auth/]
    B --> G[products/]
    B --> H[orders/]
    F --> F1[components/]
    F --> F2[hooks/]
    F --> F3[actions/]
    C --> C1[ui/ - shadcn]
    C --> C2[layout/]
```

**Principios clave:**
- Cada feature es un modulo independiente
- Los componentes compartidos van en `components/`
- Las features no se importan entre si directamente (usar eventos o store compartido)
- Barrel exports (`index.ts`) controlan la API publica de cada feature

**Error comun:** Proponer la estructura type-first (`components/`, `hooks/`, `utils/` en raiz) que no escala.

#### P2: Que patrones de componentes usas y cuando?

**Respuesta esperada:**

| Patron | Cuando usar | Ejemplo |
|--------|-------------|---------|
| Compound Components | Componentes relacionados que comparten estado | `<Select>`, `<Tabs>`, `<Accordion>` |
| Render Props | Logica reutilizable con UI flexible | `<DataFetcher render={data => ...}>` |
| Custom Hooks | Logica reutilizable sin acoplamiento a UI | `useAuth()`, `useDebounce()` |
| HOC | Cross-cutting concerns (logging, auth) | `withAuth(Component)` |
| Container/Presentational | Separar logica de presentacion | Dashboard (data) + Chart (UI) |
| Polymorphic Components | Componentes que cambian de elemento HTML | `<Button as="a" href="...">` |

```typescript
// Compound Components
function Tabs({ children, defaultValue }: TabsProps) {
  const [active, setActive] = useState(defaultValue);
  return (
    <TabsContext.Provider value={{ active, setActive }}>
      {children}
    </TabsContext.Provider>
  );
}

Tabs.List = function TabsList({ children }: { children: React.ReactNode }) {
  return <div role="tablist">{children}</div>;
};

Tabs.Trigger = function TabsTrigger({ value, children }: TabsTriggerProps) {
  const { active, setActive } = useTabsContext();
  return (
    <button
      role="tab"
      aria-selected={active === value}
      onClick={() => setActive(value)}
    >
      {children}
    </button>
  );
};

Tabs.Content = function TabsContent({ value, children }: TabsContentProps) {
  const { active } = useTabsContext();
  return active === value ? <div role="tabpanel">{children}</div> : null;
};

// Uso - API declarativa y flexible
<Tabs defaultValue="tab1">
  <Tabs.List>
    <Tabs.Trigger value="tab1">General</Tabs.Trigger>
    <Tabs.Trigger value="tab2">Avanzado</Tabs.Trigger>
  </Tabs.List>
  <Tabs.Content value="tab1"><GeneralSettings /></Tabs.Content>
  <Tabs.Content value="tab2"><AdvancedSettings /></Tabs.Content>
</Tabs>
```

**Error comun:** Solo conocer un patron o proponer HOCs para todo (estan en desuso).

#### P3: Como elegirias una solucion de state management?

**Respuesta esperada:**

La eleccion depende del **tipo de estado** y la **complejidad del proyecto**:

```mermaid
graph TD
    A[Que tipo de estado?] --> B{Server State?}
    B -->|Si| C[TanStack Query]
    B -->|No| D{Cuantos componentes?}
    D -->|1-2| E[useState / useReducer]
    D -->|Arbol completo| F{Frecuencia de cambio?}
    F -->|Baja - auth, theme| G[Context API]
    F -->|Alta - UI, filtros| H{Tamano del equipo?}
    H -->|Pequeno| I[Zustand]
    H -->|Grande, reglas estrictas| J[Redux Toolkit]
```

| Criterio | useState | Context | Zustand | Redux Toolkit | TanStack Query |
|----------|---------|---------|---------|---------------|----------------|
| Complejidad | Nula | Baja | Baja | Media | Baja-Media |
| Boilerplate | 0 | Medio | Minimo | Alto | Bajo |
| Rendimiento | Excelente | Problematico | Excelente | Bueno | Excelente |
| DevTools | React DevTools | React DevTools | Si | Excelente | Si |
| Server State | No | No | No | Con middleware | Nativo |
| Mejor para | Local | Config global | UI state | Apps enterprise | API data |

**Respuesta ideal:** "Separo estado del servidor (TanStack Query) del estado del cliente (Zustand). Context solo para valores que cambian infrecuentemente como tema o idioma. useState para estado local de un componente."

**Error comun:** Proponer Redux para todo sin considerar alternativas.

---

### Nivel Senior

#### P4: Disenar la arquitectura frontend de un e-commerce

**Respuesta esperada (estructura de pensamiento):**

```
1. STACK
   - Next.js 15 (App Router)
   - TypeScript estricto
   - TanStack Query (server state)
   - Zustand (client state: carrito, UI)
   - Tailwind + shadcn/ui
   - Vitest + Playwright

2. ESTRUCTURA
   features/
     catalog/     - Listado, filtros, busqueda
     product/     - Detalle, variantes, reviews
     cart/         - Carrito, cupones
     checkout/     - Pago, direcciones
     auth/         - Login, registro, perfil
     orders/       - Historial, tracking

3. ESTRATEGIA DE RENDERING
   Homepage:       SSG + ISR (revalidate: 3600)
   Catalogo:       ISR (revalidate: 60) + client-side filters
   Producto:       SSG (generateStaticParams) + PPR (precio dinamico)
   Carrito:        CSR (estado local con Zustand persist)
   Checkout:       SSR (datos del usuario, protegido)
   Dashboard admin: SSR (protegido por middleware)

4. ESTADO
   Server: TanStack Query (productos, ordenes, reviews)
   Client: Zustand (carrito, wishlist, filtros UI)
   URL: nuqs (filtros de busqueda, paginacion)
   Form: React Hook Form + Zod (checkout, perfil)

5. TESTING
   Unit: Vitest (hooks, utils, reducers)
   Componentes: React Testing Library (interaccion usuario)
   E2E: Playwright (flujos criticos: compra, login)
   Visual: Storybook + Chromatic
```

```mermaid
graph TD
    A[E-commerce Architecture] --> B[Next.js App Router]
    B --> C[Server Components - Catalogo, Producto]
    B --> D[Client Components - Carrito, Checkout forms]
    A --> E[State Management]
    E --> F[TanStack Query - API data]
    E --> G[Zustand - Cart, UI]
    E --> H[URL state - Filtros]
    A --> I[Testing]
    I --> J[Vitest - Unit]
    I --> K[RTL - Components]
    I --> L[Playwright - E2E]
```

**Error comun:** No mencionar la estrategia de rendering por pagina o proponer una solucion monolitica.

#### P5: Como implementarias una estrategia de testing efectiva?

**Respuesta esperada:**

La piramide de testing en React difiere de la piramide tradicional. Se favorecen los **tests de integracion** sobre los unitarios puros:

```mermaid
graph TD
    A[Piramide de Testing React] --> B[E2E - Playwright]
    A --> C[Integracion - RTL]
    A --> D[Unit - Vitest]
    B --> B1["Pocos: flujos criticos<br/>Login, compra, registro"]
    C --> C1["Muchos: componentes + hooks<br/>Simular interaccion real del usuario"]
    D --> D1["Moderados: utils, reducers, hooks puros<br/>Logica sin UI"]
```

```typescript
// Unit test - logica pura
// __tests__/utils/formatPrice.test.ts
import { formatPrice } from '@/lib/utils';

describe('formatPrice', () => {
  it('formatea precio en dolares', () => {
    expect(formatPrice(1999)).toBe('$19.99');
  });

  it('maneja precio cero', () => {
    expect(formatPrice(0)).toBe('$0.00');
  });
});

// Integration test - componente con interaccion
// __tests__/components/AddToCart.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { AddToCart } from '@/features/cart/components/AddToCart';

describe('AddToCart', () => {
  it('agrega producto al carrito y muestra confirmacion', async () => {
    const user = userEvent.setup();
    render(<AddToCart product={mockProduct} />);

    await user.click(screen.getByRole('button', { name: /agregar/i }));

    expect(screen.getByText(/agregado al carrito/i)).toBeInTheDocument();
    expect(screen.getByRole('button', { name: /agregar/i })).toBeDisabled();
  });
});

// E2E test - flujo completo
// e2e/checkout.spec.ts
import { test, expect } from '@playwright/test';

test('usuario puede completar una compra', async ({ page }) => {
  await page.goto('/products');
  await page.click('[data-testid="product-card"]:first-child');
  await page.click('button:has-text("Agregar al carrito")');
  await page.goto('/checkout');
  await page.fill('[name="email"]', 'test@example.com');
  await page.fill('[name="card"]', '4242424242424242');
  await page.click('button:has-text("Pagar")');
  await expect(page.locator('h1')).toHaveText('Pedido confirmado');
});
```

| Tipo | Herramienta | Que testear | Cantidad |
|------|-------------|-------------|----------|
| Unit | Vitest | Utils, reducers, hooks puros | Moderada |
| Integracion | RTL + Vitest | Componentes con interaccion | Alta |
| E2E | Playwright | Flujos criticos del negocio | Baja |
| Visual | Storybook + Chromatic | Regresiones visuales | Automatica |

**Error comun:** Proponer solo tests unitarios o solo E2E. La clave es el balance.

#### P6: Como manejas la optimizacion de rendimiento en una app React grande?

**Respuesta esperada:**

Estrategia en 3 niveles: **medir, identificar, optimizar**.

```typescript
// 1. MEDIR - React DevTools Profiler + Web Vitals
import { onCLS, onLCP, onINP } from 'web-vitals';
onCLS(console.log);  // Cumulative Layout Shift
onLCP(console.log);  // Largest Contentful Paint
onINP(console.log);  // Interaction to Next Paint

// 2. IDENTIFICAR - causas comunes de re-renders
// a) Props que cambian referencia en cada render
// b) Context providers sin memoizacion
// c) Estado demasiado arriba en el arbol
// d) Listas grandes sin virtualizacion

// 3. OPTIMIZAR

// a) Composicion - bajar el estado
function Page() {
  return (
    <div>
      <ExpensiveTree />     {/* No re-renderiza */}
      <SearchSection />     {/* Estado local aqui */}
    </div>
  );
}

// b) React.memo para componentes puros costosos
const ProductCard = React.memo(function ProductCard({ product }: Props) {
  return <div>{/* renderizado costoso */}</div>;
});

// c) Virtualizacion para listas grandes
import { useVirtualizer } from '@tanstack/react-virtual';

function VirtualList({ items }: { items: Item[] }) {
  const parentRef = useRef<HTMLDivElement>(null);
  const virtualizer = useVirtualizer({
    count: items.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 50,
  });

  return (
    <div ref={parentRef} style={{ height: '400px', overflow: 'auto' }}>
      <div style={{ height: `${virtualizer.getTotalSize()}px`, position: 'relative' }}>
        {virtualizer.getVirtualItems().map((virtualRow) => (
          <div
            key={virtualRow.key}
            style={{
              position: 'absolute',
              top: 0,
              transform: `translateY(${virtualRow.start}px)`,
              height: `${virtualRow.size}px`,
            }}
          >
            {items[virtualRow.index].name}
          </div>
        ))}
      </div>
    </div>
  );
}

// d) Code splitting con lazy
const AdminPanel = lazy(() => import('./features/admin/AdminPanel'));

// e) Selectores granulares en stores
const userName = useUserStore((s) => s.name); // Solo re-render si name cambia
```

**Error comun:** Saltar directamente a `React.memo` sin medir, o no conocer virtualizacion.

#### P7: Que patrones de error handling usas en una aplicacion React de produccion?

**Respuesta esperada:**

```typescript
// 1. Error Boundaries - errores de render
// app/error.tsx (Next.js - por segmento)
'use client';
export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  useEffect(() => {
    Sentry.captureException(error); // Reportar a monitoring
  }, [error]);

  return (
    <div>
      <h2>Algo salio mal</h2>
      <button onClick={reset}>Reintentar</button>
    </div>
  );
}

// 2. Server Actions - errores de mutacion
'use server';
export async function createOrder(formData: FormData) {
  try {
    const data = OrderSchema.parse(Object.fromEntries(formData));
    await db.order.create({ data });
    revalidatePath('/orders');
  } catch (error) {
    if (error instanceof z.ZodError) {
      return { success: false, errors: error.flatten().fieldErrors };
    }
    Sentry.captureException(error);
    return { success: false, errors: { _form: ['Error inesperado'] } };
  }
}

// 3. TanStack Query - errores de fetch
const { data, error, isError } = useQuery({
  queryKey: ['users'],
  queryFn: fetchUsers,
  retry: 3,
  retryDelay: (attempt) => Math.min(1000 * 2 ** attempt, 30000),
});

// 4. Patron Result para funciones utilitarias
type Result<T, E = Error> =
  | { ok: true; value: T }
  | { ok: false; error: E };

function parseJSON<T>(json: string): Result<T> {
  try {
    return { ok: true, value: JSON.parse(json) };
  } catch (e) {
    return { ok: false, error: e instanceof Error ? e : new Error(String(e)) };
  }
}
```

**Error comun:** No tener estrategia de error handling o solo usar try-catch basico.

---

## Diagrama: Arquitectura Completa

```mermaid
graph TD
    A[Arquitectura React Moderna] --> B[Estructura]
    A --> C[Patrones]
    A --> D[Estado]
    A --> E[Testing]
    A --> F[Rendimiento]

    B --> B1[Feature-first]
    B --> B2[Barrel exports]
    B --> B3[Separacion Server/Client]

    C --> C1[Compound Components]
    C --> C2[Custom Hooks]
    C --> C3[Composicion]

    D --> D1[TanStack Query - Server]
    D --> D2[Zustand - Client]
    D --> D3[URL State]

    E --> E1[Unit - Vitest]
    E --> E2[Integration - RTL]
    E --> E3[E2E - Playwright]

    F --> F1[Code Splitting]
    F --> F2[Virtualizacion]
    F --> F3[Memoizacion selectiva]
```

---

## Errores Comunes en Entrevistas

1. **Respuestas dogmaticas** - "Siempre uso Redux" sin considerar alternativas
2. **No mencionar trade-offs** - Toda decision tiene pros y contras
3. **Ignorar testing** - Un senior debe tener estrategia de testing clara
4. **No pensar en el equipo** - La arquitectura debe ser comprensible para todo el equipo
5. **Sobreingenieria** - Proponer patrones complejos para problemas simples

---

## Buenas Practicas para Responder

1. **Piensa en voz alta** - El proceso importa mas que la respuesta final
2. **Pregunta requisitos** - "Cuantos desarrolladores? Cual es el tamano esperado?"
3. **Dibuja diagramas** - En pizarra o papel, visualiza la arquitectura
4. **Menciona experiencia real** - "En mi proyecto anterior usamos X porque..."
5. **Considera escalabilidad** - "Esta solucion funciona ahora, pero si crece..."
6. **Habla de observabilidad** - Logging, monitoring, error tracking

---

## Tabla de Referencia: Decisiones Arquitectonicas

| Decision | Opcion Simple | Opcion Escalable | Criterio |
|----------|--------------|-------------------|----------|
| Estructura | Flat por tipo | Feature-first | Tamano del equipo |
| Componentes | Componentes simples | Compound + Hooks | Reutilizacion |
| Estado global | Context | Zustand / Redux | Frecuencia de cambio |
| Server state | fetch + useEffect | TanStack Query | Complejidad de cache |
| Formularios | Controlados | React Hook Form + Zod | Cantidad de campos |
| Testing | Solo unit | Unit + Integration + E2E | Criticidad del negocio |
| Estilos | CSS Modules | Tailwind + shadcn/ui | Consistencia del equipo |
| Routing | Pages Router | App Router | Necesidad de RSC/Streaming |

---

## Checklist Pre-Entrevista Arquitectura

- [ ] Puedo disenar la estructura de carpetas feature-first de una app
- [ ] Conozco al menos 3 patrones de componentes y cuando usarlos
- [ ] Puedo justificar la eleccion de state management para un proyecto
- [ ] Tengo una estrategia de testing clara (piramide/diamante)
- [ ] Se como optimizar rendimiento: medir, identificar, optimizar
- [ ] Puedo disenar la arquitectura de un e-commerce, dashboard o SaaS
- [ ] Entiendo error handling en multiples capas (UI, server, fetch)
- [ ] Puedo explicar code splitting y lazy loading
- [ ] Conozco virtualizacion para listas grandes
- [ ] Puedo hablar de observabilidad (Sentry, logging, Web Vitals)

---

## Enlaces Oficiales

- [React Patterns](https://react.dev/learn/thinking-in-react)
- [Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
- [Playwright](https://playwright.dev/)
- [Vitest](https://vitest.dev/)
- [Web Vitals](https://web.dev/articles/vitals)
- [Bulletproof React Architecture](https://github.com/alan2207/bulletproof-react)

---

[<< Anterior: TypeScript](./03-typescript.md) | [Volver al indice >>](../README.md)
