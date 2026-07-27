# 03 - Cheatsheet: TypeScript con React

[<< Anterior: Next.js 15](./02-nextjs.md) | [Siguiente: State Management >>](./04-state-management.md)

---

## Explicacion Teorica

**TypeScript** es un superset tipado de JavaScript que se ha convertido en el estandar de facto para proyectos React profesionales. Proporciona verificacion de tipos en tiempo de compilacion, autocompletado avanzado en IDEs, documentacion implicita del codigo y deteccion temprana de errores. En el contexto de React, TypeScript permite tipar props, estado, eventos, refs, contextos y hooks de manera precisa, reduciendo bugs en produccion significativamente.

La combinacion de TypeScript con React permite que el compilador valide que los componentes se usen correctamente: que reciban las props correctas, que los eventos manejen los tipos adecuados y que los hooks devuelvan los tipos esperados.

---

## Cuando Usar / Cuando NO Usar

### Usar TypeScript cuando:
- El proyecto tiene mas de un desarrollador
- La base de codigo sera mantenida a largo plazo
- Necesitas refactoring seguro y frecuente
- Trabajas con APIs externas y necesitas contratos tipados
- El equipo ya conoce TypeScript

### NO usar TypeScript cuando:
- Prototipo rapido desechable (aunque TSX es casi igual de rapido)
- Script simple de una sola vez
- El equipo completo es nuevo en TypeScript y el deadline es inmediato

---

## Ventajas y Desventajas

| Ventajas | Desventajas |
|----------|-------------|
| Deteccion de errores en compilacion | Configuracion inicial mas compleja |
| Autocompletado superior en IDE | Tipos de librerias externas a veces incompletos |
| Refactoring seguro | Verbosidad en tipos complejos |
| Documentacion implicita | Curva de aprendizaje para tipos avanzados |
| Mejor colaboracion en equipo | Build time ligeramente mayor |

---

## Tipos de Componentes

```typescript
// Function Component con type
type ButtonProps = {
  label: string;
  variant?: 'primary' | 'secondary' | 'danger';
  disabled?: boolean;
  onClick: () => void;
};

function Button({ label, variant = 'primary', disabled, onClick }: ButtonProps) {
  return (
    <button className={variant} disabled={disabled} onClick={onClick}>
      {label}
    </button>
  );
}

// Con children
type CardProps = {
  title: string;
  children: React.ReactNode;
};

function Card({ title, children }: CardProps) {
  return (
    <div className="card">
      <h2>{title}</h2>
      {children}
    </div>
  );
}

// Props que extienden HTML
type InputProps = React.ComponentPropsWithoutRef<'input'> & {
  label: string;
  error?: string;
};

const Input = React.forwardRef<HTMLInputElement, InputProps>(
  ({ label, error, ...rest }, ref) => (
    <div>
      <label>{label}</label>
      <input ref={ref} {...rest} />
      {error && <span className="error">{error}</span>}
    </div>
  )
);
```

---

## Tipos de Eventos

```typescript
// Eventos del mouse
const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {};
const handleMouseOver = (e: React.MouseEvent<HTMLDivElement>) => {};

// Eventos de formulario
const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
  e.preventDefault();
};

const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  console.log(e.target.value);
};

const handleSelectChange = (e: React.ChangeEvent<HTMLSelectElement>) => {
  console.log(e.target.value);
};

// Eventos del teclado
const handleKeyDown = (e: React.KeyboardEvent<HTMLInputElement>) => {
  if (e.key === 'Enter') submit();
};

// Eventos de foco
const handleFocus = (e: React.FocusEvent<HTMLInputElement>) => {};
const handleBlur = (e: React.FocusEvent<HTMLInputElement>) => {};

// Eventos de drag
const handleDragStart = (e: React.DragEvent<HTMLDivElement>) => {};
```

### Tabla de Referencia de Eventos

| Evento | Tipo | Elemento tipico |
|--------|------|-----------------|
| onClick | `React.MouseEvent<HTMLButtonElement>` | button, div, a |
| onChange | `React.ChangeEvent<HTMLInputElement>` | input, select, textarea |
| onSubmit | `React.FormEvent<HTMLFormElement>` | form |
| onKeyDown | `React.KeyboardEvent<HTMLInputElement>` | input, div |
| onFocus | `React.FocusEvent<HTMLInputElement>` | input, textarea |
| onDrag | `React.DragEvent<HTMLDivElement>` | div |
| onScroll | `React.UIEvent<HTMLDivElement>` | div, window |
| onTouchStart | `React.TouchEvent<HTMLDivElement>` | div |

---

## Componentes Genericos

```typescript
// Lista generica
type ListProps<T> = {
  items: T[];
  renderItem: (item: T, index: number) => React.ReactNode;
  keyExtractor: (item: T) => string;
  emptyMessage?: string;
};

function List<T>({ items, renderItem, keyExtractor, emptyMessage }: ListProps<T>) {
  if (items.length === 0) return <p>{emptyMessage ?? 'Sin elementos'}</p>;
  return (
    <ul>
      {items.map((item, index) => (
        <li key={keyExtractor(item)}>{renderItem(item, index)}</li>
      ))}
    </ul>
  );
}

// Uso
<List<User>
  items={users}
  renderItem={(user) => <span>{user.name}</span>}
  keyExtractor={(user) => user.id}
/>

// Select generico
type SelectProps<T extends string> = {
  options: { value: T; label: string }[];
  value: T;
  onChange: (value: T) => void;
};

function Select<T extends string>({ options, value, onChange }: SelectProps<T>) {
  return (
    <select value={value} onChange={(e) => onChange(e.target.value as T)}>
      {options.map((opt) => (
        <option key={opt.value} value={opt.value}>{opt.label}</option>
      ))}
    </select>
  );
}

// Table generica
type Column<T> = {
  key: keyof T;
  header: string;
  render?: (value: T[keyof T], row: T) => React.ReactNode;
};

type TableProps<T> = {
  data: T[];
  columns: Column<T>[];
  onRowClick?: (row: T) => void;
};

function DataTable<T extends { id: string | number }>({
  data, columns, onRowClick,
}: TableProps<T>) {
  return (
    <table>
      <thead>
        <tr>{columns.map(col => <th key={String(col.key)}>{col.header}</th>)}</tr>
      </thead>
      <tbody>
        {data.map(row => (
          <tr key={row.id} onClick={() => onRowClick?.(row)}>
            {columns.map(col => (
              <td key={String(col.key)}>
                {col.render ? col.render(row[col.key], row) : String(row[col.key])}
              </td>
            ))}
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

---

## Utility Types para React

```typescript
// Partial - todas las propiedades opcionales
type UserUpdate = Partial<User>;

// Required - todas las propiedades requeridas
type CompleteUser = Required<User>;

// Pick - seleccionar propiedades
type UserSummary = Pick<User, 'id' | 'name' | 'email'>;

// Omit - excluir propiedades
type CreateUserDto = Omit<User, 'id' | 'createdAt'>;

// Record - mapeo de claves a valores
type UserRoles = Record<string, 'admin' | 'user' | 'viewer'>;

// Extract / Exclude - union types
type Status = 'loading' | 'success' | 'error' | 'idle';
type ActiveStatus = Extract<Status, 'loading' | 'success'>; // 'loading' | 'success'
type InactiveStatus = Exclude<Status, 'loading' | 'success'>; // 'error' | 'idle'

// ReturnType - tipo de retorno de funcion
type ApiResponse = ReturnType<typeof fetchUsers>;

// Parameters - tipos de parametros
type FetchParams = Parameters<typeof fetchUsers>;

// ComponentProps - extraer props de un componente
type MyButtonProps = React.ComponentProps<typeof Button>;

// PropsWithChildren
type LayoutProps = React.PropsWithChildren<{ title: string }>;
```

---

## Hooks Tipados

```typescript
// useState
const [user, setUser] = useState<User | null>(null);
const [items, setItems] = useState<Item[]>([]);
const [status, setStatus] = useState<'idle' | 'loading' | 'error'>('idle');

// useRef
const inputRef = useRef<HTMLInputElement>(null);
const timerRef = useRef<ReturnType<typeof setTimeout>>();
const valueRef = useRef<number>(0); // valor mutable

// useReducer
type State = { items: Item[]; loading: boolean; error: string | null };
type Action =
  | { type: 'FETCH_START' }
  | { type: 'FETCH_SUCCESS'; payload: Item[] }
  | { type: 'FETCH_ERROR'; payload: string };

const [state, dispatch] = useReducer(reducer, initialState);

// useContext tipado
const ThemeContext = createContext<Theme | undefined>(undefined);

function useTheme(): Theme {
  const ctx = useContext(ThemeContext);
  if (ctx === undefined) throw new Error('useTheme fuera de ThemeProvider');
  return ctx;
}

// Custom hook tipado
function useToggle(initial = false): [boolean, () => void] {
  const [value, setValue] = useState(initial);
  const toggle = useCallback(() => setValue(v => !v), []);
  return [value, toggle];
}

// Custom hook con genericos
function useFetch<T>(url: string): { data: T | null; loading: boolean; error: Error | null } {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    fetch(url)
      .then(res => res.json())
      .then((d: T) => { setData(d); setLoading(false); })
      .catch((e: Error) => { setError(e); setLoading(false); });
  }, [url]);

  return { data, loading, error };
}
```

---

## Discriminated Unions para Estado

```typescript
// Patron poderoso para estados mutuamente excluyentes
type AsyncState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; error: Error };

function UserProfile() {
  const [state, setState] = useState<AsyncState<User>>({ status: 'idle' });

  switch (state.status) {
    case 'idle':
      return <p>Presiona buscar</p>;
    case 'loading':
      return <Spinner />;
    case 'success':
      return <ProfileCard user={state.data} />;  // TS sabe que data existe
    case 'error':
      return <ErrorMessage error={state.error} />; // TS sabe que error existe
  }
}
```

---

## Diagrama: Flujo de Tipos en React

```mermaid
graph TD
    A[Definir Types/Interfaces] --> B[Props del Componente]
    A --> C[Estado - useState/useReducer]
    A --> D[Contexto - createContext]
    B --> E[Componente Funcional]
    C --> E
    D --> E
    E --> F[JSX Tipado]
    F --> G[Eventos Tipados]
    F --> H[Children Tipados]
    G --> I[Handlers con tipos correctos]
```

```mermaid
graph LR
    subgraph "Utility Types"
        A[User] --> B[Partial - User]
        A --> C[Pick - User, 'id','name']
        A --> D[Omit - User, 'password']
        A --> E[Required - User]
    end
    subgraph "Componente"
        B -->|Props de edicion| F[EditForm]
        C -->|Props de lista| G[UserCard]
        D -->|Props de creacion| H[CreateForm]
    end
```

---

## Errores Comunes

### 1. Usar `any` como escape

```typescript
// MAL
const handleData = (data: any) => { /* ... */ };

// BIEN
const handleData = (data: unknown) => {
  if (isUser(data)) { /* data es User */ }
};
```

### 2. No tipar el estado inicial como null

```typescript
// MAL - TS infiere tipo incompleto
const [user, setUser] = useState({ name: '', email: '' });
// Luego: setUser(apiResponse) puede fallar si apiResponse tiene mas campos

// BIEN
const [user, setUser] = useState<User | null>(null);
```

### 3. Tipar children incorrectamente

```typescript
// MAL
type Props = { children: JSX.Element }; // No acepta strings ni arrays

// BIEN
type Props = { children: React.ReactNode }; // Acepta todo renderizable
```

### 4. Assertion innecesaria

```typescript
// MAL
const inputRef = useRef<HTMLInputElement>(null);
inputRef.current!.focus(); // Non-null assertion peligrosa

// BIEN
inputRef.current?.focus(); // Optional chaining seguro
```

### 5. Interfaces vs Types sin criterio

```typescript
// Convencion recomendada:
// - type para props, unions, intersections
// - interface para contratos publicos de API, clases

type ButtonProps = { label: string; onClick: () => void };
interface UserService { getUser(id: string): Promise<User> }
```

---

## Buenas Practicas

1. **Activar strict mode** en `tsconfig.json` siempre
2. **Usar `React.ReactNode`** para children, no `JSX.Element`
3. **Preferir `type` sobre `interface`** para props de componentes
4. **Discriminated unions** para estados mutuamente excluyentes
5. **Evitar `any`** - usar `unknown` + type guards cuando sea necesario
6. **Exportar tipos** junto a los componentes para reutilizacion
7. **`satisfies`** para validar tipos sin perder inferencia
8. **`as const`** para literales inmutables

---

## Checklist TypeScript + React

- [ ] `tsconfig.json` con `strict: true`
- [ ] Props tipadas con `type` (no `any`)
- [ ] Eventos tipados con el tipo React correcto
- [ ] `useState` tipado explicitamente cuando el tipo no se infiere
- [ ] `useRef` con el tipo de elemento HTML correcto
- [ ] Children tipados como `React.ReactNode`
- [ ] Componentes genericos para listas, tablas y selects reutilizables
- [ ] Discriminated unions para estados async
- [ ] Utility types usados para derivar tipos (Pick, Omit, Partial)
- [ ] Sin uso de `any` en el codigo

---

## Errores Comunes en Entrevistas

1. **No saber la diferencia entre `type` e `interface`** - interfaces se extienden, types usan interseccion
2. **No poder explicar genericos** - Es fundamental poder crear componentes genericos
3. **Confundir `React.FC` con funciones normales** - `React.FC` esta deprecado en la practica moderna
4. **No conocer utility types** - Pick, Omit, Partial son preguntas frecuentes
5. **No saber que es una discriminated union** - Patron critico para estado tipado

---

## Enlaces Oficiales

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/)
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)
- [TypeScript Playground](https://www.typescriptlang.org/play)
- [DefinitelyTyped - @types/react](https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/react)
- [Matt Pocock - Total TypeScript](https://www.totaltypescript.com/)

---

[<< Anterior: Next.js 15](./02-nextjs.md) | [Siguiente: State Management >>](./04-state-management.md)
