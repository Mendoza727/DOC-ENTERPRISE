# 01 - Memoización en React

## Introducción

La memoización evita recalcular valores o re-renderizar componentes cuando sus dependencias no han cambiado. React proporciona tres herramientas principales: `React.memo`, `useMemo` y `useCallback`.

---

## Cuándo memoizar (y cuándo NO)

| Situación | ¿Memoizar? | Por qué |
|-----------|-------------|---------|
| Componente con props simples | No | React ya es rápido |
| Componente con cálculos costosos | Sí | Evita recálculos innecesarios |
| Componente hijo que se re-renderiza por padre | Sí, si es costoso | `React.memo` previene re-render |
| Función pasada como prop | Sí | `useCallback` estabiliza la referencia |
| Objeto/array pasado como prop | Sí | `useMemo` estabiliza la referencia |
| Contexto con muchos consumidores | Sí | Memoizar el value del Provider |
| Lista de 10 elementos | No | No justifica la complejidad |
| Lista de 1000+ elementos | Sí | Virtualización + memoización |

> **Regla:** Si no puedes medir la mejora con el Profiler, probablemente no necesitas memoizar.

---

## `React.memo`

Memoriza un componente para que solo se re-renderice si sus props cambian (comparación superficial).

### Uso básico

```typescript
import { memo } from "react";

interface UserCardProps {
  name: string;
  email: string;
  avatar: string;
}

const UserCard = memo(function UserCard({ name, email, avatar }: UserCardProps) {
  console.log(`Renderizando UserCard: ${name}`);
  return (
    <div className="p-4 border rounded-lg">
      <img src={avatar} alt={name} className="w-16 h-16 rounded-full" />
      <h3 className="font-bold">{name}</h3>
      <p className="text-gray-600">{email}</p>
    </div>
  );
});

export { UserCard };
```

### Con comparador personalizado

```typescript
import { memo } from "react";

interface DataGridRowProps {
  id: number;
  data: Record<string, unknown>;
  isSelected: boolean;
  onSelect: (id: number) => void;
}

const DataGridRow = memo(
  function DataGridRow({ id, data, isSelected, onSelect }: DataGridRowProps) {
    return (
      <tr
        className={isSelected ? "bg-blue-100" : ""}
        onClick={() => onSelect(id)}
      >
        {Object.values(data).map((value, i) => (
          <td key={i}>{String(value)}</td>
        ))}
      </tr>
    );
  },
  // Comparador personalizado: retorna true si NO debe re-renderizar
  (prevProps, nextProps) => {
    return (
      prevProps.id === nextProps.id &&
      prevProps.isSelected === nextProps.isSelected &&
      prevProps.data === nextProps.data
    );
  }
);
```

### Cuándo `React.memo` NO funciona

```typescript
// PROBLEMA: objeto nuevo en cada render
function Parent() {
  // Este objeto se recrea cada render, invalidando el memo
  const style = { color: "red", fontSize: 14 };
  return <MemoizedChild style={style} />;
}

// SOLUCIÓN: memoizar el objeto
function Parent() {
  const style = useMemo(() => ({ color: "red", fontSize: 14 }), []);
  return <MemoizedChild style={style} />;
}
```

---

## `useMemo`

Memoriza el resultado de un cálculo costoso.

### Cálculo costoso

```typescript
import { useMemo, useState } from "react";

interface Product {
  id: number;
  name: string;
  price: number;
  category: string;
}

function ProductList({ products }: { products: Product[] }) {
  const [filter, setFilter] = useState("");
  const [sortBy, setSortBy] = useState<"name" | "price">("name");

  // Sin useMemo: se recalcula en CADA render
  // Con useMemo: solo cuando products, filter o sortBy cambian
  const filteredAndSorted = useMemo(() => {
    console.log("Recalculando lista filtrada...");
    return products
      .filter((p) =>
        p.name.toLowerCase().includes(filter.toLowerCase())
      )
      .sort((a, b) => {
        if (sortBy === "name") return a.name.localeCompare(b.name);
        return a.price - b.price;
      });
  }, [products, filter, sortBy]);

  return (
    <div>
      <input
        value={filter}
        onChange={(e) => setFilter(e.target.value)}
        placeholder="Buscar..."
      />
      <button onClick={() => setSortBy(sortBy === "name" ? "price" : "name")}>
        Ordenar por {sortBy === "name" ? "precio" : "nombre"}
      </button>
      <ul>
        {filteredAndSorted.map((p) => (
          <li key={p.id}>{p.name} - ${p.price}</li>
        ))}
      </ul>
    </div>
  );
}
```

### Estabilizar referencias para hijos memorizados

```typescript
import { useMemo, memo } from "react";

interface ChartData {
  labels: string[];
  values: number[];
}

const ExpensiveChart = memo(function ExpensiveChart({ data }: { data: ChartData }) {
  // Renderizado costoso del chart
  return <canvas />;
});

function Dashboard({ sales }: { sales: number[] }) {
  // Sin useMemo, el objeto se recrea y el memo del Chart es inútil
  const chartData = useMemo<ChartData>(
    () => ({
      labels: sales.map((_, i) => `Mes ${i + 1}`),
      values: sales,
    }),
    [sales]
  );

  return <ExpensiveChart data={chartData} />;
}
```

---

## `useCallback`

Memoriza una función para estabilizar su referencia entre renders.

### Uso con componentes memorizados

```typescript
import { useCallback, useState, memo } from "react";

interface TodoItemProps {
  id: number;
  text: string;
  done: boolean;
  onToggle: (id: number) => void;
  onDelete: (id: number) => void;
}

const TodoItem = memo(function TodoItem({
  id, text, done, onToggle, onDelete,
}: TodoItemProps) {
  console.log(`Renderizando TodoItem: ${text}`);
  return (
    <li className="flex items-center gap-2">
      <input
        type="checkbox"
        checked={done}
        onChange={() => onToggle(id)}
      />
      <span className={done ? "line-through" : ""}>{text}</span>
      <button onClick={() => onDelete(id)}>Eliminar</button>
    </li>
  );
});

interface Todo {
  id: number;
  text: string;
  done: boolean;
}

function TodoList() {
  const [todos, setTodos] = useState<Todo[]>([]);

  // Sin useCallback, cada render crea funciones nuevas
  // y todos los TodoItem se re-renderizan
  const handleToggle = useCallback((id: number) => {
    setTodos((prev) =>
      prev.map((t) => (t.id === id ? { ...t, done: !t.done } : t))
    );
  }, []);

  const handleDelete = useCallback((id: number) => {
    setTodos((prev) => prev.filter((t) => t.id !== id));
  }, []);

  return (
    <ul>
      {todos.map((todo) => (
        <TodoItem
          key={todo.id}
          {...todo}
          onToggle={handleToggle}
          onDelete={handleDelete}
        />
      ))}
    </ul>
  );
}
```

### `useCallback` con `useEffect`

```typescript
import { useCallback, useEffect, useState } from "react";

function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}

function SearchComponent() {
  const [query, setQuery] = useState("");
  const debouncedQuery = useDebounce(query, 300);

  const fetchResults = useCallback(async (searchTerm: string) => {
    if (!searchTerm) return;
    const res = await fetch(`/api/search?q=${searchTerm}`);
    return res.json();
  }, []);

  useEffect(() => {
    fetchResults(debouncedQuery);
  }, [debouncedQuery, fetchResults]);

  return <input value={query} onChange={(e) => setQuery(e.target.value)} />;
}
```

---

## React DevTools Profiler

### Cómo usar el Profiler

```mermaid
graph LR
    A[Abrir React DevTools] --> B[Pestaña Profiler]
    B --> C[Click Record]
    C --> D[Interactuar con la app]
    D --> E[Click Stop]
    E --> F[Analizar flamegraph]
    F --> G{¿Re-renders innecesarios?}
    G -->|Sí| H[Aplicar memoización]
    G -->|No| I[Buscar otro cuello de botella]

    style H fill:#f39c12,color:#fff
    style I fill:#2ecc71,color:#fff
```

### Profiler programático

```typescript
import { Profiler, type ProfilerOnRenderCallback } from "react";

const onRender: ProfilerOnRenderCallback = (
  id,           // ID del Profiler
  phase,        // "mount" | "update" | "nested-update"
  actualDuration,  // ms del render
  baseDuration,    // ms estimado sin memoización
  startTime,       // cuándo empezó
  commitTime       // cuándo terminó
) => {
  console.table({
    id,
    phase,
    actualDuration: `${actualDuration.toFixed(2)}ms`,
    baseDuration: `${baseDuration.toFixed(2)}ms`,
  });
};

function App() {
  return (
    <Profiler id="Dashboard" onRender={onRender}>
      <Dashboard />
    </Profiler>
  );
}
```

### `why-did-you-render`

```typescript
// src/wdyr.ts (importar ANTES de React)
import React from "react";

if (process.env.NODE_ENV === "development") {
  const { default: whyDidYouRender } = await import(
    "@welldone-software/why-did-you-render"
  );
  whyDidYouRender(React, {
    trackAllPureComponents: true,
    logOnDifferentValues: true,
  });
}
```

---

## Diagrama de decisión

```mermaid
flowchart TD
    START[¿Necesito memoizar?] --> Q1{¿El componente es lento?}
    Q1 -->|No| SKIP[No memoizar]
    Q1 -->|Sí| Q2{¿Se re-renderiza por props que no cambian?}
    Q2 -->|Sí| MEMO["React.memo()"]
    Q2 -->|No| Q3{¿Tiene cálculos costosos?}
    Q3 -->|Sí| USEMEMO["useMemo()"]
    Q3 -->|No| Q4{¿Pasa funciones como props a hijos memorizados?}
    Q4 -->|Sí| USECALLBACK["useCallback()"]
    Q4 -->|No| PROFILE[Usar Profiler para más datos]

    style SKIP fill:#2ecc71,color:#fff
    style MEMO fill:#3498db,color:#fff
    style USEMEMO fill:#9b59b6,color:#fff
    style USECALLBACK fill:#e67e22,color:#fff
```

---

## Antipatrones

| Antipatrón | Problema | Solución |
|------------|----------|----------|
| Memoizar todo | Overhead de comparación | Memoizar solo lo costoso |
| `useMemo` sin dependencias correctas | Cache invalidado siempre | Revisar array de deps |
| `useCallback` sin `React.memo` en hijo | No tiene efecto | Envolver hijo en `memo` |
| Objeto inline como prop | Invalida `memo` | Mover fuera o `useMemo` |
| Función inline en `onEvent` | Nueva referencia siempre | `useCallback` si hijo es `memo` |

---

## Ejercicios propuestos

1. **Profiler**: Usa el React DevTools Profiler para identificar el componente más lento de tu aplicación.
2. **Lista grande**: Renderiza 10,000 items y optimiza con `React.memo` + `useCallback`.
3. **Filtro**: Implementa un filtro con `useMemo` que ordene y filtre una lista de 5,000 productos.
4. **Comparación**: Mide el tiempo de render con y sin memoización usando el Profiler programático.

---

## FAQ

**¿`useMemo` y `useCallback` tienen costo?**
Sí, tienen un costo de memoria (guardan el valor anterior) y CPU (comparan dependencias). Solo valen la pena cuando el cálculo evitado es más costoso que la comparación.

**¿React Compiler reemplaza la memoización manual?**
El React Compiler (en desarrollo) automatiza la memoización. Cuando esté estable, gran parte de `useMemo` y `useCallback` manuales será innecesaria.

**¿`React.memo` compara props profundamente?**
No. Hace comparación superficial (shallow). Para objetos anidados, usa un comparador personalizado como segundo argumento.

---

> Siguiente: [02-bundle-optimization.md](./02-bundle-optimization.md)
