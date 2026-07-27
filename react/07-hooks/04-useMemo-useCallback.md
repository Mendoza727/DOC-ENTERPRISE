# 04 - useMemo y useCallback

## Introducción

`useMemo` y `useCallback` son hooks de optimización de rendimiento. Permiten cachear (memoizar) valores calculados y funciones respectivamente, evitando recálculos innecesarios y re-renders de componentes hijos.

**Regla de oro**: No optimizar prematuramente. Medir primero, optimizar después.

---

## useMemo

Cachea el resultado de un cálculo costoso, recalculándolo solo cuando cambian las dependencias.

```tsx
const memoizedValue = useMemo(() => computeExpensiveValue(a, b), [a, b]);
```

### Ejemplo: Cálculo Costoso

```tsx
interface Product {
  id: string;
  name: string;
  price: number;
  category: string;
  rating: number;
}

const ProductDashboard = ({ products }: { products: Product[] }) => {
  const [filter, setFilter] = useState("");
  const [sortBy, setSortBy] = useState<"price" | "rating">("price");
  const [theme, setTheme] = useState<"light" | "dark">("light");

  // Sin useMemo: se recalcula en CADA render (incluso al cambiar theme)
  // Con useMemo: solo se recalcula cuando products, filter o sortBy cambian
  const processedProducts = useMemo(() => {
    console.log("Procesando productos..."); // Solo cuando las deps cambian

    const filtered = products.filter((p) =>
      p.name.toLowerCase().includes(filter.toLowerCase())
    );

    const sorted = [...filtered].sort((a, b) => {
      if (sortBy === "price") return a.price - b.price;
      return b.rating - a.rating;
    });

    return sorted;
  }, [products, filter, sortBy]); // theme NO es dependencia

  // Estadísticas derivadas - también memoizadas
  const stats = useMemo(() => ({
    total: processedProducts.length,
    avgPrice: processedProducts.reduce((sum, p) => sum + p.price, 0) / processedProducts.length || 0,
    maxRating: Math.max(...processedProducts.map((p) => p.rating), 0),
  }), [processedProducts]);

  return (
    <div className={theme}>
      <button onClick={() => setTheme(t => t === "light" ? "dark" : "light")}>
        Cambiar tema {/* No recalcula products */}
      </button>
      <input value={filter} onChange={(e) => setFilter(e.target.value)} />
      <p>Total: {stats.total} | Precio promedio: ${stats.avgPrice.toFixed(2)}</p>
      <ProductList products={processedProducts} />
    </div>
  );
};
```

### Referencia Estable de Objetos

```tsx
// Sin useMemo: nuevo objeto en cada render
const Component = ({ userId }: { userId: string }) => {
  // Este objeto se recrea en cada render
  const queryOptions = { userId, includeDeleted: false, limit: 50 };

  useEffect(() => {
    fetchData(queryOptions);
  }, [queryOptions]); // Se ejecuta en CADA render (loop potencial)
};

// Con useMemo: misma referencia si userId no cambia
const Component = ({ userId }: { userId: string }) => {
  const queryOptions = useMemo(
    () => ({ userId, includeDeleted: false, limit: 50 }),
    [userId]
  );

  useEffect(() => {
    fetchData(queryOptions);
  }, [queryOptions]); // Solo cuando userId cambia
};
```

---

## useCallback

Cachea una función, retornando la misma referencia entre renders mientras las dependencias no cambien.

```tsx
const memoizedFn = useCallback(() => {
  doSomething(a, b);
}, [a, b]);
```

### Equivalencia con useMemo

```tsx
// Estas dos líneas son equivalentes:
const memoizedFn = useCallback(fn, deps);
const memoizedFn = useMemo(() => fn, deps);
```

### Ejemplo: Evitar Re-renders de Hijos

```tsx
interface TodoItemProps {
  todo: Todo;
  onToggle: (id: string) => void;
  onDelete: (id: string) => void;
}

// Componente hijo memoizado
const TodoItem = memo(({ todo, onToggle, onDelete }: TodoItemProps) => {
  console.log(`Renderizando: ${todo.text}`);

  return (
    <div className="todo-item">
      <input
        type="checkbox"
        checked={todo.completed}
        onChange={() => onToggle(todo.id)}
      />
      <span>{todo.text}</span>
      <button onClick={() => onDelete(todo.id)}>Eliminar</button>
    </div>
  );
});

// Componente padre
const TodoList = () => {
  const [todos, setTodos] = useState<Todo[]>([]);
  const [filter, setFilter] = useState("");

  // Sin useCallback: nueva función en cada render
  // => TodoItem (memo) se re-renderiza porque onToggle cambió
  // Con useCallback: misma función entre renders
  // => TodoItem (memo) NO se re-renderiza innecesariamente
  const handleToggle = useCallback((id: string) => {
    setTodos((prev) =>
      prev.map((t) => (t.id === id ? { ...t, completed: !t.completed } : t))
    );
  }, []); // setTodos es estable, no necesita ser dependencia

  const handleDelete = useCallback((id: string) => {
    setTodos((prev) => prev.filter((t) => t.id !== id));
  }, []);

  const filteredTodos = useMemo(
    () => todos.filter((t) => t.text.includes(filter)),
    [todos, filter]
  );

  return (
    <div>
      <input value={filter} onChange={(e) => setFilter(e.target.value)} />
      {filteredTodos.map((todo) => (
        <TodoItem
          key={todo.id}
          todo={todo}
          onToggle={handleToggle}
          onDelete={handleDelete}
        />
      ))}
    </div>
  );
};
```

### Patrón: Event Handler con Datos

```tsx
const UserList = ({ users }: { users: User[] }) => {
  // MAL - nueva función por cada item en cada render
  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>
          <button onClick={() => deleteUser(user.id)}>Eliminar</button>
        </li>
      ))}
    </ul>
  );

  // BIEN - useCallback para la función base, el item se pasa como argumento
  const handleDelete = useCallback((id: string) => {
    setUsers((prev) => prev.filter((u) => u.id !== id));
  }, []);

  return (
    <ul>
      {users.map((user) => (
        <UserItem key={user.id} user={user} onDelete={handleDelete} />
      ))}
    </ul>
  );
};
```

---

## memo(): Complemento de useCallback

`React.memo` envuelve un componente para que solo se re-renderice si sus props cambian (shallow comparison).

```tsx
// Sin memo: se re-renderiza siempre que el padre se re-renderiza
const ExpensiveChart = ({ data, title }: ChartProps) => {
  // Renderizado costoso...
  return <canvas>...</canvas>;
};

// Con memo: solo se re-renderiza si data o title cambian
const ExpensiveChart = memo(({ data, title }: ChartProps) => {
  return <canvas>...</canvas>;
});

// Con comparador personalizado
const ExpensiveChart = memo(
  ({ data, title }: ChartProps) => {
    return <canvas>...</canvas>;
  },
  (prevProps, nextProps) => {
    // Retorna true si los props son iguales (NO re-renderizar)
    return (
      prevProps.title === nextProps.title &&
      prevProps.data.length === nextProps.data.length
    );
  }
);
```

### Triángulo de Memoización

```mermaid
graph TD
    A["memo()"] -->|"Requiere"| B["useCallback para callbacks"]
    A -->|"Requiere"| C["useMemo para objetos/arrays"]
    B -->|"Sin ellos"| D["memo() es inútil"]
    C -->|"Sin ellos"| D

    style D fill:#f44,color:white
```

**Regla**: `memo()` es inútil si le pasas funciones o objetos sin memoizar, porque siempre serán nuevas referencias.

---

## Cuándo Usar (y Cuándo NO)

### Usar useMemo Cuando

```tsx
// 1. Cálculos genuinamente costosos (O(n log n), O(n^2))
const sorted = useMemo(() => [...bigArray].sort(compareFn), [bigArray]);

// 2. Objetos pasados como dependencias de useEffect
const config = useMemo(() => ({ url, headers }), [url, headers]);
useEffect(() => { fetch(config.url, config.headers); }, [config]);

// 3. Valores pasados a componentes memo()
const chartData = useMemo(() => transformData(rawData), [rawData]);
<MemoizedChart data={chartData} />

// 4. Contexto - evitar re-renders de todos los consumidores
const value = useMemo(() => ({ user, login, logout }), [user]);
<AuthContext.Provider value={value}>{children}</AuthContext.Provider>
```

### NO Usar Cuando

```tsx
// 1. Operaciones triviales
// MAL - el overhead de useMemo es mayor que el cálculo
const doubled = useMemo(() => count * 2, [count]);
// BIEN
const doubled = count * 2;

// 2. Crear JSX simple
// MAL
const title = useMemo(() => <h1>{name}</h1>, [name]);
// BIEN
const title = <h1>{name}</h1>;

// 3. Sin componentes memo() downstream que lo necesiten
// Si ningún hijo usa memo(), useCallback no aporta nada
```

### Tabla de Decisión

| Escenario | ¿Memoizar? | Hook |
|-----------|-----------|------|
| Array.sort() de 10 items | No | - |
| Array.sort() de 10,000 items | Sí | `useMemo` |
| Callback pasado a hijo sin `memo()` | No | - |
| Callback pasado a hijo con `memo()` | Sí | `useCallback` |
| Objeto pasado como dep de `useEffect` | Sí | `useMemo` |
| String/number derivado | No | - |
| Context value | Sí | `useMemo` |
| Crear un nuevo regex | No | - |
| Parsear JSON grande | Sí | `useMemo` |

---

## React Compiler (React 19+)

El React Compiler (anteriormente React Forget) automatiza la memoización, haciendo que `useMemo` y `useCallback` sean innecesarios en la mayoría de casos.

```tsx
// Sin React Compiler: manual
const Component = ({ items }: Props) => {
  const sorted = useMemo(() => [...items].sort(), [items]);
  const handleClick = useCallback(() => { /* ... */ }, []);
  return <MemoizedChild data={sorted} onClick={handleClick} />;
};

// Con React Compiler: automático
const Component = ({ items }: Props) => {
  const sorted = [...items].sort(); // El compiler lo memoiza automáticamente
  const handleClick = () => { /* ... */ }; // También memoizado
  return <Child data={sorted} onClick={handleClick} />;
};
```

> **Estado actual**: El React Compiler está disponible experimentalmente. Mientras no esté en producción generalizada, seguir usando `useMemo`/`useCallback` manualmente.

---

## Patrones Avanzados

### Custom Hook con Memoización Interna

```tsx
const useFilteredData = <T,>(
  data: T[],
  filterFn: (item: T) => boolean,
  sortFn?: (a: T, b: T) => number
) => {
  const stableFilterFn = useCallback(filterFn, [filterFn]);
  const stableSortFn = useCallback(sortFn ?? (() => 0), [sortFn]);

  const result = useMemo(() => {
    const filtered = data.filter(stableFilterFn);
    return sortFn ? [...filtered].sort(stableSortFn) : filtered;
  }, [data, stableFilterFn, stableSortFn, sortFn]);

  return result;
};
```

### Memoización de Context Value

```tsx
const AuthProvider = ({ children }: { children: React.ReactNode }) => {
  const [user, setUser] = useState<User | null>(null);

  const login = useCallback(async (credentials: Credentials) => {
    const user = await authService.login(credentials);
    setUser(user);
  }, []);

  const logout = useCallback(() => {
    authService.logout();
    setUser(null);
  }, []);

  // CRUCIAL: memoizar el value del context
  // Sin esto, TODOS los consumidores se re-renderizan en cada render del Provider
  const value = useMemo(
    () => ({ user, isAuthenticated: !!user, login, logout }),
    [user, login, logout]
  );

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
};
```

---

## Errores Comunes

### 1. Memoizar sin memo() en los hijos

```tsx
// INÚTIL - Child no usa memo()
const Parent = () => {
  const handleClick = useCallback(() => {}, []);
  return <Child onClick={handleClick} />; // Child se re-renderiza igualmente
};

// ÚTIL - Child usa memo()
const Child = memo(({ onClick }: { onClick: () => void }) => {
  return <button onClick={onClick}>Click</button>;
});
```

### 2. Dependencias incorrectas

```tsx
// MAL - función dentro de useMemo que usa variable externa sin declararla
const result = useMemo(() => {
  return items.filter((i) => i.category === selectedCategory);
}, [items]); // Falta selectedCategory

// BIEN
const result = useMemo(() => {
  return items.filter((i) => i.category === selectedCategory);
}, [items, selectedCategory]);
```

### 3. Over-memoization

```tsx
// MAL - todo memoizado innecesariamente
const Component = () => {
  const name = useMemo(() => "Juan", []);           // Innecesario
  const doubled = useMemo(() => count * 2, [count]); // Innecesario
  const handler = useCallback(() => alert("hi"), []); // Innecesario si el hijo no usa memo
};
```

---

## Ejercicios Prácticos

### Ejercicio 1: Tabla con Ordenamiento y Filtro
Crea una tabla de 1000 filas con filtro por texto y ordenamiento por columna. Usa `useMemo` para las transformaciones y `memo` + `useCallback` para evitar re-renders de filas.

### Ejercicio 2: Profiling
Usa React DevTools Profiler para comparar un componente con y sin memoización. Mide el tiempo de render en ambos casos.

### Ejercicio 3: Context Optimizado
Crea un AuthContext + ThemeContext con values memoizados. Verifica que cambiar el tema no re-renderiza componentes que solo consumen auth.

### Ejercicio 4: Virtualización
Combina `useMemo` con `react-window` para renderizar una lista virtual de 100,000 items con filtro y ordenamiento.

---

## FAQ

**¿useMemo garantiza que el valor se mantenga en cache?**
No. React puede descartar valores memoizados bajo presión de memoria. El código debe funcionar correctamente sin memoización (solo más lento).

**¿useCallback es solo para prevenir re-renders?**
Principalmente sí. También es útil cuando una función se pasa como dependencia de `useEffect`.

**¿Debería memoizar todo por defecto?**
No. La memoización tiene un costo (memoria, complejidad). Solo memoizar cuando hay un problema de rendimiento medible o cuando es semánticamente necesario (dependencias de effects, context values).

---

## Recursos

- [React Docs - useMemo](https://react.dev/reference/react/useMemo)
- [React Docs - useCallback](https://react.dev/reference/react/useCallback)
- [Kent C. Dodds - When to useMemo and useCallback](https://kentcdodds.com/blog/usememo-and-usecallback)
- [React Compiler](https://react.dev/learn/react-compiler)
