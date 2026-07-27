# 01 - Entrevista: React Core

[<< Anterior: README](./README.md) | [Siguiente: Next.js >>](./02-nextjs.md)

---

## Explicacion Teorica

Las preguntas sobre **React Core** evaluan la comprension profunda de los fundamentos del framework: como funciona el Virtual DOM, el algoritmo de reconciliacion, las reglas de los hooks, el proposito de las keys y el ciclo de vida de los componentes. Estos conceptos son la base sobre la cual se construyen todas las demas habilidades de React, y su comprension diferencia a un desarrollador que simplemente usa React de uno que realmente lo entiende.

Un candidato solido no solo conoce la API de React, sino que puede explicar las decisiones de diseno detras de ella: por que los hooks tienen reglas estrictas, por que las keys son necesarias en listas, y como React optimiza las actualizaciones del DOM.

---

## Cuando Estudiar Estos Temas

### Priorizar cuando:
- Preparas una entrevista para posicion React (cualquier nivel)
- Quieres entender errores de rendimiento en profundidad
- Necesitas tomar decisiones de arquitectura informadas
- Depuras problemas complejos de re-renders

### Puede esperar si:
- Estas aprendiendo React por primera vez (enfocate en la practica)
- La entrevista es especificamente sobre otro framework

---

## Ventajas de Dominar React Core

| Ventaja | Impacto |
|---------|---------|
| Debugging mas rapido | Entiendes el origen de los bugs |
| Codigo mas optimizado | Evitas anti-patrones por diseno |
| Mejores decisiones de arquitectura | Fundamentadas en como React funciona |
| Entrevistas exitosas | Las preguntas core son filtro obligatorio |
| Mentoria efectiva | Puedes explicar el "por que" al equipo |

---

## Preguntas de Entrevista

### Nivel Junior

#### P1: Que es el Virtual DOM y por que React lo usa?

**Respuesta esperada:**

El Virtual DOM es una representacion ligera en memoria del DOM real, implementada como un arbol de objetos JavaScript. Cuando el estado cambia, React crea un nuevo Virtual DOM, lo compara con el anterior (diffing), y aplica solo los cambios minimos necesarios al DOM real (reconciliacion).

React lo usa porque manipular el DOM real es costoso. El batching de multiples cambios y la aplicacion de un diff minimo es mas eficiente que actualizar el DOM directamente en cada cambio de estado.

```mermaid
graph LR
    A[setState] --> B[Nuevo Virtual DOM]
    B --> C[Diffing con anterior]
    C --> D[Lista de cambios minimos]
    D --> E[Aplicar al DOM real]
```

**Error comun del candidato:** Decir que "el Virtual DOM es mas rapido que el DOM real". No es mas rapido, es una optimizacion que permite batching inteligente.

#### P2: Para que sirven las keys en listas y por que no usar el indice?

**Respuesta esperada:**

Las keys son identificadores unicos que React usa para rastrear elementos en una lista durante la reconciliacion. Cuando una lista cambia, React usa las keys para determinar que elementos se agregaron, eliminaron o movieron.

Usar el indice como key es problematico cuando la lista puede reordenarse, filtrarse o tener inserciones al inicio. React asociaria el estado interno de un componente con el indice incorrecto, causando bugs visuales y de estado.

```typescript
// MAL - key con indice
{items.map((item, index) => (
  <TodoItem key={index} item={item} />
))}

// BIEN - key con id unico
{items.map((item) => (
  <TodoItem key={item.id} item={item} />
))}
```

**Error comun:** No saber explicar un caso concreto donde el indice causa bugs (ej: inputs controlados en lista reordenable).

#### P3: Cuales son las reglas de los Hooks y por que existen?

**Respuesta esperada:**

1. **Solo llamar hooks en el nivel superior** - No dentro de condicionales, bucles o funciones anidadas
2. **Solo llamar hooks en componentes funcionales o custom hooks** - No en funciones regulares de JavaScript

Estas reglas existen porque React depende del **orden de llamada** de los hooks para asociar cada hook con su estado interno. React mantiene una lista enlazada de hooks por componente, y en cada render recorre la lista en el mismo orden. Si un hook se salta por un condicional, todos los hooks siguientes se desincronizan.

```typescript
// MAL - hook condicional
function Component({ showName }: { showName: boolean }) {
  if (showName) {
    const [name, setName] = useState(''); // Rompe el orden
  }
  const [age, setAge] = useState(0);
}

// BIEN - condicion dentro del hook
function Component({ showName }: { showName: boolean }) {
  const [name, setName] = useState('');
  const [age, setAge] = useState(0);
  // Usar showName en el JSX, no para condicionar el hook
}
```

**Error comun:** No poder explicar la lista enlazada interna de hooks.

---

### Nivel Mid

#### P4: Que es la reconciliacion y como funciona el algoritmo de diffing?

**Respuesta esperada:**

La reconciliacion es el proceso por el cual React decide que cambios aplicar al DOM. El algoritmo de diffing compara dos arboles de Virtual DOM con dos heuristicas clave:

1. **Elementos de diferente tipo** producen arboles completamente diferentes (se destruye y recrea el subarbol)
2. **Elementos del mismo tipo** se comparan atributo por atributo y solo se actualizan los que cambiaron
3. **Las keys** permiten identificar hijos en listas de manera eficiente

El algoritmo tiene complejidad O(n) gracias a estas heuristicas (comparar arboles genericos seria O(n^3)).

```mermaid
graph TD
    A[Comparar raiz] --> B{Mismo tipo?}
    B -->|No| C[Destruir subarbol anterior]
    C --> D[Crear nuevo subarbol]
    B -->|Si| E[Comparar atributos]
    E --> F[Actualizar atributos cambiados]
    F --> G[Recursion en hijos]
    G --> H{Hijos tienen keys?}
    H -->|Si| I[Matching por key - eficiente]
    H -->|No| J[Matching por posicion - ineficiente]
```

**Error comun:** No conocer la complejidad O(n) ni las dos heuristicas.

#### P5: Diferencia entre estado controlado y no controlado?

**Respuesta esperada:**

- **Controlado**: React controla el valor del input mediante estado. El valor siempre refleja el state.
- **No controlado**: El DOM mantiene su propio estado. Se accede al valor mediante refs.

```typescript
// Controlado
function ControlledInput() {
  const [value, setValue] = useState('');
  return <input value={value} onChange={(e) => setValue(e.target.value)} />;
}

// No controlado
function UncontrolledInput() {
  const inputRef = useRef<HTMLInputElement>(null);
  const handleSubmit = () => console.log(inputRef.current?.value);
  return <input ref={inputRef} defaultValue="" />;
}
```

| Aspecto | Controlado | No controlado |
|---------|-----------|---------------|
| Quien mantiene el estado | React (useState) | DOM |
| Validacion en tiempo real | Si | No |
| Valores por defecto | `value` | `defaultValue` |
| Rendimiento con muchos inputs | Mas re-renders | Menos re-renders |
| Uso recomendado | Formularios complejos | Formularios simples, integraciones |

**Error comun:** No saber cuando usar cada uno o no mencionar React Hook Form como solucion hibrida.

#### P6: Como prevenir re-renders innecesarios?

**Respuesta esperada:**

```typescript
// 1. React.memo para componentes puros
const ExpensiveList = React.memo(function ExpensiveList({ items }: { items: Item[] }) {
  return items.map(item => <ListItem key={item.id} item={item} />);
});

// 2. useMemo para valores derivados costosos
const sortedItems = useMemo(
  () => items.sort((a, b) => a.name.localeCompare(b.name)),
  [items]
);

// 3. useCallback para funciones pasadas como props
const handleClick = useCallback((id: string) => {
  setSelected(id);
}, []);

// 4. Composicion - mover estado hacia abajo
function Page() {
  return (
    <div>
      <Header /> {/* No se re-renderiza cuando SearchBar cambia */}
      <SearchBar /> {/* Estado local aqui */}
      <Footer />
    </div>
  );
}

// 5. Children pattern
function Layout({ children }: { children: React.ReactNode }) {
  const [count, setCount] = useState(0);
  return (
    <div>
      <button onClick={() => setCount(c => c + 1)}>{count}</button>
      {children} {/* No se re-renderiza */}
    </div>
  );
}
```

**Error comun:** Sugerir `React.memo` en todos los componentes sin medir primero.

---

### Nivel Senior

#### P7: Que son los React Server Components y como cambian la arquitectura?

**Respuesta esperada:**

Los RSC son componentes que se ejecutan **exclusivamente en el servidor**. No envian JavaScript al cliente, pueden acceder directamente a bases de datos, APIs internas y el sistema de archivos. Son el default en el App Router de Next.js.

Diferencias clave:
- **Server Components**: Sin estado, sin efectos, sin eventos del navegador. Pueden ser `async`.
- **Client Components**: Marcados con `'use client'`. Pueden usar hooks, estado y eventos.
- **La frontera**: Un Client Component puede renderizar Server Components como children, pero no importarlos directamente.

```mermaid
graph TD
    A[Server Component - layout.tsx] --> B[Server Component - page.tsx]
    B --> C["Client Component - 'use client' InteractiveWidget"]
    B --> D[Server Component - DataList]
    D --> E[Server Component - acceso DB directo]
    C --> F[useState, useEffect, onClick]
```

**Error comun:** Decir que los Server Components reemplazan SSR. Son complementarios.

#### P8: Explica el patron de composicion vs herencia en React

**Respuesta esperada:**

React favorece la **composicion sobre la herencia**. En lugar de crear jerarquias de clases, se componen componentes mediante:

1. **Children**: Pasar contenido como hijo
2. **Render props**: Pasar funciones que retornan JSX
3. **Slots nombrados**: Props que reciben ReactNode
4. **HOCs**: Funciones que envuelven componentes (menos comun hoy)
5. **Custom hooks**: Reutilizar logica sin afectar la jerarquia de componentes

```typescript
// Composicion con slots
type DialogProps = {
  trigger: React.ReactNode;
  title: React.ReactNode;
  children: React.ReactNode;
  footer?: React.ReactNode;
};

function Dialog({ trigger, title, children, footer }: DialogProps) {
  const [open, setOpen] = useState(false);
  return (
    <>
      <div onClick={() => setOpen(true)}>{trigger}</div>
      {open && (
        <div className="dialog">
          <header>{title}</header>
          <main>{children}</main>
          {footer && <footer>{footer}</footer>}
        </div>
      )}
    </>
  );
}

// Uso flexible
<Dialog
  trigger={<Button>Abrir</Button>}
  title={<h2>Confirmar accion</h2>}
  footer={<Button onClick={confirm}>Aceptar</Button>}
>
  <p>Estas seguro de continuar?</p>
</Dialog>
```

**Error comun:** No poder dar un ejemplo concreto de composicion vs herencia.

#### P9: Como implementarias Suspense y Error Boundaries en una aplicacion real?

**Respuesta esperada:**

```typescript
// Error Boundary (aun requiere clase en React 19)
'use client';
import { Component, type ReactNode } from 'react';

type Props = { children: ReactNode; fallback: ReactNode };
type State = { hasError: boolean; error: Error | null };

class ErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false, error: null };

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    reportError(error, info); // Enviar a Sentry, etc.
  }

  render() {
    if (this.state.hasError) return this.props.fallback;
    return this.props.children;
  }
}

// Composicion con Suspense
function DashboardPage() {
  return (
    <ErrorBoundary fallback={<ErrorPage />}>
      <Suspense fallback={<DashboardSkeleton />}>
        <DashboardContent />
      </Suspense>
    </ErrorBoundary>
  );
}

// Granular: diferentes boundaries por seccion
function ProductPage({ id }: { id: string }) {
  return (
    <div>
      <ErrorBoundary fallback={<p>Error cargando producto</p>}>
        <Suspense fallback={<ProductSkeleton />}>
          <ProductDetails id={id} />
        </Suspense>
      </ErrorBoundary>
      <ErrorBoundary fallback={<p>Error cargando reviews</p>}>
        <Suspense fallback={<ReviewsSkeleton />}>
          <ProductReviews productId={id} />
        </Suspense>
      </ErrorBoundary>
    </div>
  );
}
```

**Error comun:** No saber que Error Boundaries no capturan errores en event handlers ni en codigo asincrono.

---

## Diagrama: Conceptos Interconectados

```mermaid
graph TD
    A[React Core] --> B[Virtual DOM]
    A --> C[Reconciliacion]
    A --> D[Hooks]
    A --> E[Componentes]
    B --> C
    C --> F[Keys]
    C --> G[Diffing O-n]
    D --> H[useState]
    D --> I[useEffect]
    D --> J[Reglas de Hooks]
    E --> K[Server Components]
    E --> L[Client Components]
    E --> M[Composicion]
    K --> N[No JS al cliente]
    L --> O[Interactividad]
```

---

## Errores Comunes en Entrevistas

1. **Recitar documentacion** sin entender los conceptos - Los entrevistadores detectan respuestas memorizadas
2. **No dar ejemplos practicos** - Siempre conectar la teoria con un caso real
3. **Confundir Virtual DOM con Shadow DOM** - Son conceptos completamente diferentes
4. **No saber explicar closures en hooks** - Es la causa raiz de muchos bugs de useEffect
5. **Decir que useMemo/useCallback siempre mejoran rendimiento** - Tienen costo de memoria y comparacion

---

## Buenas Practicas para Responder

1. **Estructura tu respuesta**: Definicion breve > Como funciona > Por que importa > Ejemplo
2. **Menciona trade-offs**: Todo tiene ventajas y desventajas
3. **Conecta conceptos**: "Esto se relaciona con X porque..."
4. **Se honesto**: "No he usado eso en produccion pero entiendo que..."
5. **Pregunta contexto**: "Depende del caso de uso, podria dar un ejemplo de cada?"

---

## Checklist Pre-Entrevista React Core

- [ ] Puedo explicar Virtual DOM y reconciliacion con un diagrama mental
- [ ] Se las dos reglas de hooks y por que existen
- [ ] Puedo explicar por que las keys importan con un ejemplo de bug
- [ ] Entiendo la diferencia entre controlado y no controlado
- [ ] Puedo describir al menos 3 tecnicas para evitar re-renders
- [ ] Se que son los React Server Components y cuando usarlos
- [ ] Puedo explicar composicion vs herencia con un ejemplo
- [ ] Entiendo Suspense y Error Boundaries y como combinarlos
- [ ] Se la diferencia entre useEffect, useMemo y useCallback
- [ ] Puedo explicar el ciclo de vida en componentes funcionales

---

## Enlaces Oficiales

- [React - How React Works](https://react.dev/learn/understanding-your-ui-as-a-tree)
- [Reconciliation](https://legacy.reactjs.org/docs/reconciliation.html)
- [Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks)
- [Server Components](https://react.dev/reference/rsc/server-components)
- [Suspense](https://react.dev/reference/react/Suspense)

---

[<< Anterior: README](./README.md) | [Siguiente: Next.js >>](./02-nextjs.md)
