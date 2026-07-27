# 01 - useState

## Introducción

`useState` es el hook más fundamental de React. Permite agregar estado local a un componente funcional. Cada vez que el estado cambia, el componente se re-renderiza con el nuevo valor.

```tsx
const [state, setState] = useState<T>(initialValue);
```

---

## Sintaxis y Tipos

### Tipos Primitivos

```tsx
// String
const [nombre, setNombre] = useState<string>("");
const [nombre, setNombre] = useState(""); // TypeScript infiere string

// Number
const [edad, setEdad] = useState<number>(0);
const [edad, setEdad] = useState(0); // Inferido

// Boolean
const [activo, setActivo] = useState<boolean>(false);
const [activo, setActivo] = useState(false); // Inferido

// Union types
const [status, setStatus] = useState<"idle" | "loading" | "success" | "error">("idle");
```

### Tipos Complejos

```tsx
// Objetos
interface User {
  id: string;
  nombre: string;
  email: string;
  rol: "admin" | "user";
}

const [user, setUser] = useState<User | null>(null);

// Arrays
const [items, setItems] = useState<string[]>([]);
const [users, setUsers] = useState<User[]>([]);

// Arrays de objetos con valor inicial
const [todos, setTodos] = useState<Todo[]>([
  { id: "1", text: "Aprender React", completed: false },
  { id: "2", text: "Aprender TypeScript", completed: true },
]);
```

---

## Actualización de Estado

### Actualización Directa

```tsx
const Counter = () => {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Contador: {count}</p>
      <button onClick={() => setCount(count + 1)}>+1</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
};
```

### Actualización Funcional (Updater Function)

Cuando el nuevo estado depende del anterior, **siempre** usar la forma funcional:

```tsx
const Counter = () => {
  const [count, setCount] = useState(0);

  // MAL - puede perder actualizaciones si se llama múltiples veces
  const incrementBad = () => {
    setCount(count + 1);
    setCount(count + 1); // Ambas leen el mismo "count"
    // Resultado: count + 1 (no count + 2)
  };

  // BIEN - cada updater recibe el valor más reciente
  const incrementGood = () => {
    setCount((prev) => prev + 1);
    setCount((prev) => prev + 1); // Cada una recibe el valor actualizado
    // Resultado: count + 2
  };

  return (
    <div>
      <p>{count}</p>
      <button onClick={incrementGood}>+2</button>
    </div>
  );
};
```

### Actualización de Objetos (Inmutabilidad)

```tsx
interface FormData {
  nombre: string;
  email: string;
  edad: number;
  direccion: {
    calle: string;
    ciudad: string;
    pais: string;
  };
}

const FormComponent = () => {
  const [form, setForm] = useState<FormData>({
    nombre: "",
    email: "",
    edad: 0,
    direccion: {
      calle: "",
      ciudad: "",
      pais: "",
    },
  });

  // Actualizar campo de primer nivel
  const updateNombre = (nombre: string) => {
    setForm((prev) => ({ ...prev, nombre }));
  };

  // Actualizar campo anidado
  const updateCiudad = (ciudad: string) => {
    setForm((prev) => ({
      ...prev,
      direccion: {
        ...prev.direccion,
        ciudad,
      },
    }));
  };

  // Handler genérico para campos de primer nivel
  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const { name, value } = e.target;
    setForm((prev) => ({ ...prev, [name]: value }));
  };

  // MAL - mutar directamente
  const updateBad = () => {
    form.nombre = "Nuevo"; // NUNCA hacer esto
    setForm(form);         // React no detecta el cambio
  };

  return (
    <form>
      <input name="nombre" value={form.nombre} onChange={handleChange} />
      <input name="email" value={form.email} onChange={handleChange} />
    </form>
  );
};
```

### Actualización de Arrays

```tsx
interface Todo {
  id: string;
  text: string;
  completed: boolean;
}

const TodoList = () => {
  const [todos, setTodos] = useState<Todo[]>([]);

  // Agregar
  const addTodo = (text: string) => {
    const newTodo: Todo = {
      id: crypto.randomUUID(),
      text,
      completed: false,
    };
    setTodos((prev) => [...prev, newTodo]);
  };

  // Eliminar
  const removeTodo = (id: string) => {
    setTodos((prev) => prev.filter((todo) => todo.id !== id));
  };

  // Actualizar un elemento
  const toggleTodo = (id: string) => {
    setTodos((prev) =>
      prev.map((todo) =>
        todo.id === id ? { ...todo, completed: !todo.completed } : todo
      )
    );
  };

  // Reordenar
  const moveTodo = (fromIndex: number, toIndex: number) => {
    setTodos((prev) => {
      const next = [...prev];
      const [moved] = next.splice(fromIndex, 1);
      next.splice(toIndex, 0, moved);
      return next;
    });
  };

  // Agregar al inicio
  const prependTodo = (text: string) => {
    setTodos((prev) => [{ id: crypto.randomUUID(), text, completed: false }, ...prev]);
  };

  return (
    <div>
      {todos.map((todo) => (
        <div key={todo.id}>
          <input
            type="checkbox"
            checked={todo.completed}
            onChange={() => toggleTodo(todo.id)}
          />
          <span>{todo.text}</span>
          <button onClick={() => removeTodo(todo.id)}>X</button>
        </div>
      ))}
    </div>
  );
};
```

---

## Lazy Initialization

Para estados con valores iniciales costosos de calcular, usar una función como valor inicial. Solo se ejecuta en el primer render.

```tsx
// MAL - se ejecuta en CADA render (aunque solo se use el primer valor)
const [data, setData] = useState(expensiveCalculation(props.items));

// BIEN - lazy initialization, solo se ejecuta una vez
const [data, setData] = useState(() => expensiveCalculation(props.items));

// Ejemplo práctico: leer de localStorage
const [preferences, setPreferences] = useState<UserPreferences>(() => {
  try {
    const saved = localStorage.getItem("preferences");
    return saved ? JSON.parse(saved) : defaultPreferences;
  } catch {
    return defaultPreferences;
  }
});

// Ejemplo: ordenar un array grande
const [sortedItems, setSortedItems] = useState(() => {
  return [...initialItems].sort((a, b) => a.name.localeCompare(b.name));
});
```

---

## Batching de Actualizaciones

React 18+ agrupa automáticamente múltiples actualizaciones de estado en un solo re-render.

```tsx
const Component = () => {
  const [count, setCount] = useState(0);
  const [flag, setFlag] = useState(false);
  const [text, setText] = useState("");

  // React 18+: UN solo re-render (batching automático)
  const handleClick = () => {
    setCount((c) => c + 1);
    setFlag((f) => !f);
    setText("updated");
    // React agrupa las 3 actualizaciones en 1 render
  };

  // También en async (novedad React 18)
  const handleAsync = async () => {
    const data = await fetchData();
    setCount(data.count);
    setFlag(true);
    setText(data.message);
    // React 18: 1 render. React 17: 3 renders
  };

  // Para forzar un render inmediato (raro, casi nunca necesario)
  const handleFlush = () => {
    flushSync(() => {
      setCount((c) => c + 1);
    });
    // El DOM ya se actualizó aquí
    flushSync(() => {
      setFlag((f) => !f);
    });
  };
};
```

---

## Patrones Avanzados

### Estado Derivado (No Usar useState)

```tsx
// MAL - estado duplicado/derivado
const ProductList = ({ products }: { products: Product[] }) => {
  const [filteredProducts, setFilteredProducts] = useState(products);
  const [searchTerm, setSearchTerm] = useState("");

  // Sincronizar manualmente - propenso a bugs
  useEffect(() => {
    setFilteredProducts(products.filter(p => p.name.includes(searchTerm)));
  }, [products, searchTerm]);

  // ...
};

// BIEN - calcular durante el render
const ProductList = ({ products }: { products: Product[] }) => {
  const [searchTerm, setSearchTerm] = useState("");

  // Derivar durante el render, sin estado adicional
  const filteredProducts = products.filter((p) =>
    p.name.toLowerCase().includes(searchTerm.toLowerCase())
  );

  return (
    <div>
      <input value={searchTerm} onChange={(e) => setSearchTerm(e.target.value)} />
      {filteredProducts.map((p) => <ProductCard key={p.id} product={p} />)}
    </div>
  );
};
```

### Toggle Pattern

```tsx
const useToggle = (initialValue = false) => {
  const [value, setValue] = useState(initialValue);

  const toggle = useCallback(() => setValue((v) => !v), []);
  const setTrue = useCallback(() => setValue(true), []);
  const setFalse = useCallback(() => setValue(false), []);

  return { value, toggle, setTrue, setFalse } as const;
};

// Uso
const { value: isOpen, toggle, setFalse: close } = useToggle();
```

### Counter Pattern

```tsx
const useCounter = (initialValue = 0, { min, max, step = 1 }: {
  min?: number;
  max?: number;
  step?: number;
} = {}) => {
  const [count, setCount] = useState(initialValue);

  const increment = () => setCount((c) => {
    const next = c + step;
    return max !== undefined ? Math.min(next, max) : next;
  });

  const decrement = () => setCount((c) => {
    const next = c - step;
    return min !== undefined ? Math.max(next, min) : next;
  });

  const reset = () => setCount(initialValue);
  const set = (value: number) => setCount(value);

  return { count, increment, decrement, reset, set } as const;
};
```

---

## Diagrama de Flujo de useState

```mermaid
sequenceDiagram
    participant U as Usuario
    participant C as Componente
    participant R as React
    participant D as DOM

    U->>C: Interacción (click, input)
    C->>R: setState(newValue)
    R->>R: Encolar actualización
    R->>R: Batching (agrupar)
    R->>C: Re-render con nuevo estado
    C->>R: Retornar nuevo JSX
    R->>R: Reconciliación (diff)
    R->>D: Aplicar cambios mínimos
    D->>U: UI actualizada
```

---

## Errores Comunes

### 1. No usar la forma funcional para actualizaciones dependientes

```tsx
// MAL
const increment = () => setCount(count + 1);

// BIEN
const increment = () => setCount((prev) => prev + 1);
```

### 2. Mutar el estado directamente

```tsx
// MAL
const addItem = (item: string) => {
  items.push(item);        // Mutación directa
  setItems(items);          // Misma referencia, React no re-renderiza
};

// BIEN
const addItem = (item: string) => {
  setItems((prev) => [...prev, item]); // Nuevo array
};
```

### 3. Usar estado para datos derivados

```tsx
// MAL - estado innecesario
const [fullName, setFullName] = useState("");
useEffect(() => {
  setFullName(`${firstName} ${lastName}`);
}, [firstName, lastName]);

// BIEN - calcular en render
const fullName = `${firstName} ${lastName}`;
```

### 4. Inicialización costosa sin lazy init

```tsx
// MAL - parsear en cada render
const [config, setConfig] = useState(JSON.parse(localStorage.getItem("config")!));

// BIEN - lazy init
const [config, setConfig] = useState(() => JSON.parse(localStorage.getItem("config")!));
```

---

## Ejercicios Prácticos

### Ejercicio 1: Formulario Multi-Paso
Crea un formulario de 3 pasos con `useState` para manejar el paso actual y los datos de cada paso. Implementa navegación adelante/atrás sin perder datos.

### Ejercicio 2: Carrito de Compras
Implementa un carrito con `useState` que permita agregar, eliminar, actualizar cantidad y calcular totales. Usa actualización funcional correctamente.

### Ejercicio 3: Filtro Avanzado
Crea un componente con filtros por texto, categoría y rango de precio. Usa estado derivado (no `useState`) para los resultados filtrados.

### Ejercicio 4: useUndo Hook
Crea un custom hook `useUndo<T>(initialValue)` que mantenga historial de estados y permita undo/redo.

---

## FAQ

**¿Cuántos useState puedo tener en un componente?**
Los que necesites, pero si tienes más de 4-5, considera agrupar en un objeto o usar `useReducer`.

**¿useState es síncrono o asíncrono?**
La actualización se encola y se aplica en el siguiente render. No es inmediata. Con React 18+ el batching hace que múltiples actualizaciones se apliquen juntas.

**¿Puedo usar useState para estado global?**
No directamente. Para estado global usa Context, Zustand, Redux Toolkit u otra solución. `useState` es para estado local del componente.

**¿Qué pasa si llamo setState con el mismo valor?**
React hace un bail-out: detecta que el valor es igual (usando `Object.is`) y no re-renderiza el componente.

---

## Recursos

- [React Docs - useState](https://react.dev/reference/react/useState)
- [React Docs - Updating Objects in State](https://react.dev/learn/updating-objects-in-state)
- [React Docs - Updating Arrays in State](https://react.dev/learn/updating-arrays-in-state)
