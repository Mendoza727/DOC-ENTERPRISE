# 01 - Estado Local

## Introducción

El estado local es la forma más básica y directa de gestionar estado en React. Comprende `useState` para valores simples, `useReducer` para lógica compleja, y el patrón de lifting state para compartir estado entre componentes hermanos.

---

## useState

```typescript
import { useState } from 'react';

// Estado primitivo
const [count, setCount] = useState<number>(0);

// Estado con tipo inferido
const [name, setName] = useState(''); // TypeScript infiere string

// Estado que puede ser null
const [user, setUser] = useState<User | null>(null);

// Estado con valor inicial diferido (lazy initialization)
// La función solo se ejecuta en el primer render
const [data, setData] = useState<ExpensiveData>(() => {
  return computeExpensiveInitialValue();
});
```

### Actualización Funcional

```typescript
// INCORRECTO: puede perder actualizaciones en batch
setCount(count + 1);
setCount(count + 1); // Solo incrementa 1 vez

// CORRECTO: actualización funcional (basada en el estado anterior)
setCount((prev) => prev + 1);
setCount((prev) => prev + 1); // Incrementa 2 veces correctamente
```

### Estado con Objetos

```typescript
interface FormData {
  name: string;
  email: string;
  age: number;
}

const [form, setForm] = useState<FormData>({
  name: '',
  email: '',
  age: 0,
});

// INCORRECTO: muta el estado directamente
// form.name = 'Juan'; // Nunca hacer esto

// CORRECTO: crear nuevo objeto con spread
const updateField = (field: keyof FormData, value: string | number): void => {
  setForm((prev) => ({
    ...prev,        // copiar todas las propiedades
    [field]: value,  // sobrescribir la que cambia
  }));
};
```

### Estado con Arrays

```typescript
const [items, setItems] = useState<Todo[]>([]);

// Agregar elemento
const addItem = (newItem: Todo): void => {
  setItems((prev) => [...prev, newItem]);
};

// Eliminar elemento
const removeItem = (id: number): void => {
  setItems((prev) => prev.filter((item) => item.id !== id));
};

// Actualizar elemento
const updateItem = (id: number, updates: Partial<Todo>): void => {
  setItems((prev) =>
    prev.map((item) =>
      item.id === id ? { ...item, ...updates } : item
    )
  );
};

// Reordenar elementos
const moveItem = (fromIndex: number, toIndex: number): void => {
  setItems((prev) => {
    const updated = [...prev];
    const [moved] = updated.splice(fromIndex, 1);
    updated.splice(toIndex, 0, moved);
    return updated;
  });
};
```

---

## useReducer

`useReducer` es preferible cuando el estado tiene múltiples sub-valores o cuando la lógica de actualización es compleja.

```mermaid
graph LR
    A[Componente] -->|dispatch action| B[Reducer]
    B -->|nuevo estado| A
    C[Estado Actual] --> B
    D[Action] --> B
```

### Patrón Completo con Discriminated Unions

```typescript
// Definir el estado
interface TodoState {
  todos: Todo[];
  filter: 'all' | 'active' | 'completed';
  isLoading: boolean;
  error: string | null;
}

// Definir acciones con discriminated unions (exhaustive checking)
type TodoAction =
  | { type: 'ADD_TODO'; payload: { text: string } }
  | { type: 'TOGGLE_TODO'; payload: { id: number } }
  | { type: 'DELETE_TODO'; payload: { id: number } }
  | { type: 'SET_FILTER'; payload: { filter: TodoState['filter'] } }
  | { type: 'LOAD_START' }
  | { type: 'LOAD_SUCCESS'; payload: { todos: Todo[] } }
  | { type: 'LOAD_ERROR'; payload: { error: string } };

// Estado inicial
const initialState: TodoState = {
  todos: [],
  filter: 'all',
  isLoading: false,
  error: null,
};

/**
 * Reducer: función pura que calcula el nuevo estado
 * basándose en el estado actual y la acción recibida.
 */
function todoReducer(state: TodoState, action: TodoAction): TodoState {
  switch (action.type) {
    case 'ADD_TODO':
      return {
        ...state,
        todos: [
          ...state.todos,
          {
            id: Date.now(),
            text: action.payload.text,
            completed: false,
          },
        ],
      };

    case 'TOGGLE_TODO':
      return {
        ...state,
        todos: state.todos.map((todo) =>
          todo.id === action.payload.id
            ? { ...todo, completed: !todo.completed }
            : todo
        ),
      };

    case 'DELETE_TODO':
      return {
        ...state,
        todos: state.todos.filter((todo) => todo.id !== action.payload.id),
      };

    case 'SET_FILTER':
      return { ...state, filter: action.payload.filter };

    case 'LOAD_START':
      return { ...state, isLoading: true, error: null };

    case 'LOAD_SUCCESS':
      return { ...state, isLoading: false, todos: action.payload.todos };

    case 'LOAD_ERROR':
      return { ...state, isLoading: false, error: action.payload.error };

    default:
      // TypeScript verifica que todas las acciones están manejadas
      const _exhaustive: never = action;
      return state;
  }
}
```

### Uso en Componente

```typescript
export function TodoApp(): JSX.Element {
  const [state, dispatch] = useReducer(todoReducer, initialState);

  const handleAddTodo = (text: string): void => {
    dispatch({ type: 'ADD_TODO', payload: { text } });
  };

  const handleToggle = (id: number): void => {
    dispatch({ type: 'TOGGLE_TODO', payload: { id } });
  };

  const filteredTodos = state.todos.filter((todo) => {
    if (state.filter === 'active') return !todo.completed;
    if (state.filter === 'completed') return todo.completed;
    return true;
  });

  if (state.isLoading) return <p>Cargando...</p>;
  if (state.error) return <p>Error: {state.error}</p>;

  return (
    <div>
      <TodoInput onAdd={handleAddTodo} />
      <FilterButtons
        current={state.filter}
        onChange={(filter) =>
          dispatch({ type: 'SET_FILTER', payload: { filter } })
        }
      />
      <TodoList
        todos={filteredTodos}
        onToggle={handleToggle}
        onDelete={(id) => dispatch({ type: 'DELETE_TODO', payload: { id } })}
      />
    </div>
  );
}
```

---

## Lifting State Up

```mermaid
graph TD
    A["Parent (estado compartido)"] --> B["ChildA (lee estado)"]
    A --> C["ChildB (modifica estado)"]
    C -->|callback| A
    A -->|props| B
```

```typescript
// El estado se "sube" al ancestro común más cercano

// Componente padre que posee el estado
function ProductPage(): JSX.Element {
  const [selectedCategory, setSelectedCategory] = useState<string>('all');
  const [sortOrder, setSortOrder] = useState<'asc' | 'desc'>('asc');

  return (
    <div className="product-page">
      {/* Pasa el estado y el setter como props */}
      <FilterSidebar
        selectedCategory={selectedCategory}
        onCategoryChange={setSelectedCategory}
        sortOrder={sortOrder}
        onSortChange={setSortOrder}
      />
      {/* Pasa solo el estado para leer */}
      <ProductGrid
        category={selectedCategory}
        sortOrder={sortOrder}
      />
    </div>
  );
}

// Componente hijo que modifica el estado
interface FilterSidebarProps {
  selectedCategory: string;
  onCategoryChange: (category: string) => void;
  sortOrder: 'asc' | 'desc';
  onSortChange: (order: 'asc' | 'desc') => void;
}

function FilterSidebar({
  selectedCategory,
  onCategoryChange,
  sortOrder,
  onSortChange,
}: FilterSidebarProps): JSX.Element {
  return (
    <aside>
      <select
        value={selectedCategory}
        onChange={(e) => onCategoryChange(e.target.value)}
      >
        <option value="all">Todas</option>
        <option value="electronics">Electrónica</option>
        <option value="clothing">Ropa</option>
      </select>
    </aside>
  );
}
```

---

## useState vs useReducer

| Criterio | useState | useReducer |
|----------|----------|------------|
| Complejidad del estado | Simple (1-3 valores) | Complejo (múltiples sub-valores) |
| Lógica de actualización | Directa | Acciones con switch/case |
| Testabilidad | Moderada | Alta (reducer es función pura) |
| Rendimiento | Igual | Igual |
| Tipado TypeScript | Sencillo | Excelente (discriminated unions) |
| Cantidad de setters | Varios setters | Un dispatch |

---

## Anti-patrones Comunes

```typescript
// 1. Estado derivado innecesario
// MAL: duplicar datos que se pueden calcular
const [todos, setTodos] = useState<Todo[]>([]);
const [completedCount, setCompletedCount] = useState(0); // INNECESARIO

// BIEN: calcular el valor derivado
const completedCount = todos.filter((t) => t.completed).length;

// 2. Estado para props
// MAL: copiar props a estado
const [name, setName] = useState(props.name); // Se desincroniza

// BIEN: usar la prop directamente o usar key para resetear
<UserForm key={userId} initialName={user.name} />

// 3. Estado profundamente anidado
// MAL: objetos con muchos niveles
const [state, setState] = useState({ a: { b: { c: { d: 1 } } } });

// BIEN: aplanar o usar useReducer
```

---

## Ejercicios Propuestos

1. **Básico:** Crea un contador con useState que soporte incrementar, decrementar y resetear
2. **Intermedio:** Implementa un carrito de compras con useReducer (agregar, eliminar, actualizar cantidad)
3. **Avanzado:** Crea un formulario multi-paso con lifting state entre componentes Step1, Step2, Step3
4. **Experto:** Implementa un tablero Kanban con drag-and-drop usando useReducer

## Checklist

- [ ] Dominar useState con primitivos, objetos y arrays
- [ ] Usar actualización funcional para evitar race conditions
- [ ] Implementar useReducer con discriminated unions
- [ ] Aplicar lifting state para compartir estado
- [ ] Evitar estado derivado innecesario
- [ ] Usar lazy initialization cuando sea apropiado

## FAQ

**¿Cuándo usar useReducer en vez de useState?**
Cuando tienes 3+ valores de estado relacionados, o cuando la lógica de actualización es compleja (condicionales, validaciones).

**¿El lifting state causa prop drilling?**
Sí, si hay muchos niveles. Para 1-2 niveles es perfectamente válido. Para más, considera Context API o una librería de estado.

## Enlaces

- [React - useState](https://react.dev/reference/react/useState)
- [React - useReducer](https://react.dev/reference/react/useReducer)
- [React - Sharing State](https://react.dev/learn/sharing-state-between-components)

---
> Siguiente: [02 - Context API](./02-context-api.md)
