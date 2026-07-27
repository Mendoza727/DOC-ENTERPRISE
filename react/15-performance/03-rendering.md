# 03 - Rendering y Reconciliación en React

## Introducción

Entender cómo React renderiza, reconcilia y actualiza el DOM es fundamental para escribir aplicaciones performantes. Este documento cubre el Virtual DOM, el algoritmo de reconciliación, batching de actualizaciones y el impacto de las keys.

---

## Virtual DOM y Reconciliación

### ¿Qué es el Virtual DOM?

El Virtual DOM es una representación en memoria del DOM real. Cuando el estado cambia, React crea un nuevo Virtual DOM, lo compara con el anterior (diffing) y aplica solo los cambios mínimos necesarios al DOM real.

```mermaid
sequenceDiagram
    participant State as Estado
    participant VDOM1 as Virtual DOM (anterior)
    participant VDOM2 as Virtual DOM (nuevo)
    participant Diff as Algoritmo Diff
    participant DOM as DOM Real

    State->>VDOM2: setState() genera nuevo VDOM
    VDOM1->>Diff: Comparar árboles
    VDOM2->>Diff: Comparar árboles
    Diff->>DOM: Aplicar cambios mínimos
```

### Fases del rendering

```mermaid
graph LR
    A[Trigger] --> B[Render Phase]
    B --> C[Commit Phase]
    C --> D[Browser Paint]

    style A fill:#e74c3c,color:#fff
    style B fill:#f39c12,color:#fff
    style C fill:#3498db,color:#fff
    style D fill:#2ecc71,color:#fff
```

| Fase | Descripción | ¿Puede pausarse? |
|------|-------------|-------------------|
| **Trigger** | `setState`, `useReducer`, cambio de props | N/A |
| **Render** | React llama a los componentes para obtener el JSX | Sí (Concurrent) |
| **Commit** | React aplica cambios al DOM real | No |
| **Paint** | El navegador pinta los píxeles | No |

### Reglas del algoritmo de diffing

1. **Elementos de diferente tipo** generan árboles completamente nuevos.
2. **Elementos del mismo tipo** comparan atributos y actualizan solo los cambiados.
3. **Las keys** permiten a React identificar qué elementos en una lista cambiaron.

```typescript
// React destruye el componente y monta uno nuevo
// porque el tipo cambió de <div> a <section>
<div><Counter /></div>   // antes
<section><Counter /></section>  // después → Counter se desmonta y remonta

// React actualiza solo la clase porque el tipo es el mismo
<div className="old" />  // antes
<div className="new" />  // después → solo cambia className
```

---

## Re-renders: cuándo y por qué

### Causas de re-render

```mermaid
flowchart TD
    A[¿Por qué se re-renderiza?]
    A --> B[1. Su estado cambió]
    A --> C[2. Su padre se re-renderizó]
    A --> D[3. El contexto que consume cambió]
    A --> E[4. Un hook que usa forzó re-render]

    B --> B1["useState, useReducer"]
    C --> C1["Props iguales = re-render igual"]
    D --> D1["useContext detecta cambio"]
    E --> E1["useSyncExternalStore, etc."]

    style B fill:#e74c3c,color:#fff
    style C fill:#f39c12,color:#fff
    style D fill:#9b59b6,color:#fff
    style E fill:#3498db,color:#fff
```

### Ejemplo de re-renders en cascada

```typescript
function GrandParent() {
  const [count, setCount] = useState(0);
  console.log("GrandParent render");

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>+</button>
      <Parent count={count} />
      <Sibling />  {/* Se re-renderiza aunque no use count */}
    </div>
  );
}

function Parent({ count }: { count: number }) {
  console.log("Parent render");
  return <Child count={count} />;
}

function Child({ count }: { count: number }) {
  console.log("Child render");
  return <p>{count}</p>;
}

function Sibling() {
  console.log("Sibling render"); // Se re-renderiza innecesariamente
  return <p>No uso count</p>;
}
```

### Solución: `React.memo` o composición

```typescript
// Opción 1: React.memo
const Sibling = memo(function Sibling() {
  console.log("Sibling render"); // Ya no se re-renderiza
  return <p>No uso count</p>;
});

// Opción 2: Mover estado hacia abajo (composition pattern)
function GrandParent() {
  return (
    <div>
      <CounterSection />  {/* Estado aislado aquí */}
      <Sibling />         {/* No se re-renderiza */}
    </div>
  );
}

function CounterSection() {
  const [count, setCount] = useState(0);
  return (
    <>
      <button onClick={() => setCount(count + 1)}>+</button>
      <p>{count}</p>
    </>
  );
}

// Opción 3: Children as props (composition)
function GrandParent() {
  return (
    <CounterWrapper>
      <Sibling />  {/* No se re-renderiza */}
    </CounterWrapper>
  );
}

function CounterWrapper({ children }: { children: React.ReactNode }) {
  const [count, setCount] = useState(0);
  return (
    <div>
      <button onClick={() => setCount(count + 1)}>+</button>
      <p>{count}</p>
      {children}  {/* children es la misma referencia */}
    </div>
  );
}
```

---

## Batching de actualizaciones

### React 18: Automatic Batching

React 18 agrupa automáticamente múltiples `setState` en un solo re-render.

```typescript
function FormComponent() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [isSubmitting, setIsSubmitting] = useState(false);

  async function handleSubmit() {
    // React 18: estas 3 actualizaciones causan UN solo re-render
    setName("");
    setEmail("");
    setIsSubmitting(true);

    const response = await fetch("/api/submit", { method: "POST" });

    // Incluso después del await, React 18 agrupa:
    setIsSubmitting(false);
    // Solo 2 re-renders total (uno antes del await, uno después)
  }

  console.log("render"); // Se ejecuta 2 veces, no 4
  return <form onSubmit={handleSubmit}>...</form>;
}
```

### Forzar flush inmediato

```typescript
import { flushSync } from "react-dom";

function handleClick() {
  // Esto fuerza un re-render inmediato (raro necesitarlo)
  flushSync(() => {
    setCount((c) => c + 1);
  });
  // El DOM ya se actualizó aquí

  flushSync(() => {
    setFlag((f) => !f);
  });
  // Otro re-render separado
}
```

---

## Keys y su impacto en el rendimiento

### Keys en listas

```typescript
interface Item {
  id: string;
  text: string;
}

// MAL: usar index como key
function BadList({ items }: { items: Item[] }) {
  return (
    <ul>
      {items.map((item, index) => (
        <li key={index}>{item.text}</li>  // Problemas al reordenar
      ))}
    </ul>
  );
}

// BIEN: usar ID único como key
function GoodList({ items }: { items: Item[] }) {
  return (
    <ul>
      {items.map((item) => (
        <li key={item.id}>{item.text}</li>  // Correcto
      ))}
    </ul>
  );
}
```

### Problemas con key={index}

```mermaid
graph TD
    subgraph "Antes (key=index)"
        A0["key=0: Alice"]
        A1["key=1: Bob"]
        A2["key=2: Charlie"]
    end

    subgraph "Después de eliminar Bob (key=index)"
        B0["key=0: Alice ✓"]
        B1["key=1: Charlie ✗ (React cree que es Bob modificado)"]
    end

    subgraph "Después de eliminar Bob (key=id)"
        C0["key=a1: Alice ✓"]
        C2["key=a3: Charlie ✓ (React sabe que Bob se eliminó)"]
    end
```

### Key como herramienta de reset

```typescript
function EditableProfile({ userId }: { userId: string }) {
  // Cambiar la key fuerza un remount completo del componente
  return <ProfileForm key={userId} userId={userId} />;
}

function ProfileForm({ userId }: { userId: string }) {
  // Este estado se resetea cuando userId cambia gracias a la key
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");

  // useEffect para cargar datos del usuario
  useEffect(() => {
    loadUser(userId).then((user) => {
      setName(user.name);
      setEmail(user.email);
    });
  }, [userId]);

  return (
    <form>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <input value={email} onChange={(e) => setEmail(e.target.value)} />
    </form>
  );
}
```

---

## Virtualización para listas largas

### React Window

```bash
pnpm add react-window
pnpm add -D @types/react-window
```

```typescript
import { FixedSizeList as List } from "react-window";

interface RowProps {
  index: number;
  style: React.CSSProperties;
}

function VirtualizedList({ items }: { items: string[] }) {
  const Row = ({ index, style }: RowProps) => (
    <div style={style} className="flex items-center px-4 border-b">
      {items[index]}
    </div>
  );

  return (
    <List
      height={600}
      itemCount={items.length}
      itemSize={50}
      width="100%"
    >
      {Row}
    </List>
  );
}
```

### Comparación de rendimiento

| Escenario | Sin virtualización | Con virtualización |
|-----------|-------------------|-------------------|
| 100 items | ~5ms render | ~5ms render |
| 1,000 items | ~50ms render | ~5ms render |
| 10,000 items | ~500ms render | ~5ms render |
| 100,000 items | Congelamiento | ~5ms render |

---

## Concurrent Features (React 18+)

### `useTransition`

```typescript
import { useState, useTransition } from "react";

function SearchWithTransition() {
  const [query, setQuery] = useState("");
  const [results, setResults] = useState<string[]>([]);
  const [isPending, startTransition] = useTransition();

  function handleChange(e: React.ChangeEvent<HTMLInputElement>) {
    // Actualización urgente: el input responde inmediatamente
    setQuery(e.target.value);

    // Actualización no urgente: puede interrumpirse
    startTransition(() => {
      const filtered = heavyFilterOperation(e.target.value);
      setResults(filtered);
    });
  }

  return (
    <div>
      <input value={query} onChange={handleChange} />
      {isPending && <p>Filtrando...</p>}
      <ul>
        {results.map((r) => <li key={r}>{r}</li>)}
      </ul>
    </div>
  );
}
```

### `useDeferredValue`

```typescript
import { useState, useDeferredValue, memo } from "react";

function SearchPage() {
  const [query, setQuery] = useState("");
  // El valor deferred se actualiza con menor prioridad
  const deferredQuery = useDeferredValue(query);

  return (
    <div>
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Buscar..."
      />
      <SearchResults query={deferredQuery} />
    </div>
  );
}

const SearchResults = memo(function SearchResults({ query }: { query: string }) {
  // Este componente solo se re-renderiza cuando deferredQuery cambia
  const results = heavySearch(query);
  return <ul>{results.map((r) => <li key={r.id}>{r.name}</li>)}</ul>;
});
```

---

## Checklist de optimización de rendering

- [ ] Identificar re-renders innecesarios con React DevTools Profiler
- [ ] Usar composición (children pattern) antes que `React.memo`
- [ ] Mover estado lo más cerca posible de donde se usa
- [ ] Usar keys estables (IDs) en listas, nunca index para listas dinámicas
- [ ] Virtualizar listas de 500+ elementos
- [ ] Usar `useTransition` para actualizaciones costosas no urgentes
- [ ] Evitar crear objetos/funciones inline en el render
- [ ] Aprovechar el automatic batching de React 18

---

## Ejercicios propuestos

1. **Re-renders**: Crea un componente con 3 hijos y demuestra cómo evitar re-renders usando composición.
2. **Keys**: Demuestra el bug de `key={index}` con una lista que permite eliminar elementos con inputs controlados.
3. **Virtualización**: Renderiza una lista de 50,000 elementos usando `react-window`.
4. **Transition**: Implementa un buscador que filtra 10,000 items sin bloquear el input.

---

## FAQ

**¿El Virtual DOM es más rápido que el DOM real?**
No. El Virtual DOM tiene overhead. Su ventaja es que React calcula el diff eficientemente y aplica solo los cambios necesarios, lo cual es más rápido que reconstruir el DOM manualmente en la mayoría de los casos.

**¿Por qué no usar `key={Math.random()}`?**
Porque cada render genera un key diferente, forzando a React a destruir y recrear todos los elementos. Es el peor escenario posible para el rendimiento.

**¿`useTransition` y `useDeferredValue` hacen lo mismo?**
Son similares pero diferentes. `useTransition` envuelve la actualización de estado. `useDeferredValue` envuelve un valor ya existente. Usa `useTransition` cuando controlas el setState, y `useDeferredValue` cuando recibes el valor como prop.

---

> Siguiente: [04-nextjs-performance.md](./04-nextjs-performance.md)
