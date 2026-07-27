# 01 - Componentes Funcionales

## Introducción

Un componente funcional en React es simplemente una función de JavaScript/TypeScript que recibe props como argumento y retorna JSX. Desde React 16.8, con la introducción de Hooks, los componentes funcionales reemplazaron completamente a los componentes de clase como el estándar de la industria.

---

## Anatomía de un Componente Funcional

```tsx
// Forma básica
function Saludo() {
  return <h1>Hola Mundo</h1>;
}

// Arrow function (preferida en equipos modernos)
const Saludo = () => {
  return <h1>Hola Mundo</h1>;
};

// Arrow function con retorno implícito
const Saludo = () => <h1>Hola Mundo</h1>;
```

### Convenciones de Nombre

| Convención | Ejemplo | Uso |
|------------|---------|-----|
| PascalCase | `UserCard` | **Obligatorio** para componentes |
| camelCase | `handleClick` | Funciones internas, handlers |
| UPPER_SNAKE | `MAX_ITEMS` | Constantes |
| kebab-case | `user-card.module.css` | Archivos CSS |

---

## Props: La Entrada del Componente

Las props (propiedades) son el mecanismo de React para pasar datos de un componente padre a un componente hijo. Son **de solo lectura** (inmutables).

### Tipado de Props con TypeScript

```tsx
// Definir la interfaz de props
interface UserCardProps {
  nombre: string;
  edad: number;
  email?: string; // Prop opcional
  activo: boolean;
}

// Usar la interfaz como tipo del parámetro
const UserCard = ({ nombre, edad, email, activo }: UserCardProps) => {
  return (
    <div className="user-card">
      <h2>{nombre}</h2>
      <p>Edad: {edad}</p>
      {email && <p>Email: {email}</p>}
      <span>{activo ? "Activo" : "Inactivo"}</span>
    </div>
  );
};

// Uso del componente
<UserCard nombre="Ana" edad={28} activo={true} />
<UserCard nombre="Luis" edad={35} email="luis@mail.com" activo={false} />
```

### Props con Valores por Defecto

```tsx
interface ButtonProps {
  texto: string;
  variante?: "primary" | "secondary" | "danger";
  tamano?: "sm" | "md" | "lg";
  disabled?: boolean;
}

const Button = ({
  texto,
  variante = "primary",
  tamano = "md",
  disabled = false,
}: ButtonProps) => {
  return (
    <button
      className={`btn btn-${variante} btn-${tamano}`}
      disabled={disabled}
    >
      {texto}
    </button>
  );
};

// Uso - variante y tamano usan valores por defecto
<Button texto="Guardar" />
<Button texto="Eliminar" variante="danger" tamano="lg" />
```

### Props de Tipo Función (Callbacks)

```tsx
interface SearchInputProps {
  placeholder?: string;
  onSearch: (query: string) => void;
  onClear?: () => void;
}

const SearchInput = ({ placeholder = "Buscar...", onSearch, onClear }: SearchInputProps) => {
  const [value, setValue] = useState("");

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    onSearch(value);
  };

  const handleClear = () => {
    setValue("");
    onClear?.();
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        value={value}
        onChange={(e) => setValue(e.target.value)}
        placeholder={placeholder}
      />
      <button type="submit">Buscar</button>
      {value && <button type="button" onClick={handleClear}>Limpiar</button>}
    </form>
  );
};
```

### Spread de Props

```tsx
interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {
  label: string;
  error?: string;
}

const Input = ({ label, error, ...rest }: InputProps) => {
  return (
    <div className="form-field">
      <label>{label}</label>
      <input {...rest} className={error ? "input-error" : "input"} />
      {error && <span className="error">{error}</span>}
    </div>
  );
};

// Uso - todas las props nativas de <input> son válidas
<Input label="Email" type="email" required placeholder="tu@email.com" />
```

---

## Children: Contenido Dinámico

La prop especial `children` permite pasar JSX como contenido hijo de un componente, habilitando la composición.

### Children Básico

```tsx
interface CardProps {
  children: React.ReactNode;
  titulo?: string;
}

const Card = ({ children, titulo }: CardProps) => {
  return (
    <div className="card">
      {titulo && <h3 className="card-title">{titulo}</h3>}
      <div className="card-body">{children}</div>
    </div>
  );
};

// Uso
<Card titulo="Perfil de Usuario">
  <img src="/avatar.png" alt="Avatar" />
  <p>Nombre: Ana García</p>
  <p>Rol: Desarrolladora Frontend</p>
</Card>
```

### Tipos de Children

| Tipo | Descripción | Ejemplo |
|------|-------------|---------|
| `React.ReactNode` | Cualquier cosa renderizable | Texto, elementos, null, arrays |
| `React.ReactElement` | Solo elementos React (JSX) | `<div>...</div>` |
| `string` | Solo texto | `"Hola"` |
| `() => React.ReactNode` | Función que retorna JSX (Render Prop) | `(data) => <p>{data}</p>` |

### Children como Función (Render Prop)

```tsx
interface DataFetcherProps<T> {
  url: string;
  children: (data: T | null, loading: boolean, error: string | null) => React.ReactNode;
}

function DataFetcher<T>({ url, children }: DataFetcherProps<T>) {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    fetch(url)
      .then((res) => res.json())
      .then((json) => setData(json))
      .catch((err) => setError(err.message))
      .finally(() => setLoading(false));
  }, [url]);

  return <>{children(data, loading, error)}</>;
}

// Uso
<DataFetcher<User[]> url="/api/users">
  {(users, loading, error) => {
    if (loading) return <p>Cargando...</p>;
    if (error) return <p>Error: {error}</p>;
    return (
      <ul>
        {users?.map((u) => <li key={u.id}>{u.nombre}</li>)}
      </ul>
    );
  }}
</DataFetcher>
```

---

## Composición de Componentes

La composición es el patrón fundamental de React. En lugar de herencia, React promueve construir componentes complejos combinando componentes simples.

### Composición Básica

```tsx
const Avatar = ({ src, alt }: { src: string; alt: string }) => (
  <img src={src} alt={alt} className="avatar" />
);

const UserInfo = ({ nombre, rol }: { nombre: string; rol: string }) => (
  <div className="user-info">
    <h4>{nombre}</h4>
    <span>{rol}</span>
  </div>
);

const UserCard = ({ user }: { user: User }) => (
  <div className="user-card">
    <Avatar src={user.avatarUrl} alt={user.nombre} />
    <UserInfo nombre={user.nombre} rol={user.rol} />
  </div>
);
```

### Composición con Slots

```tsx
interface PageLayoutProps {
  header: React.ReactNode;
  sidebar: React.ReactNode;
  children: React.ReactNode;
  footer?: React.ReactNode;
}

const PageLayout = ({ header, sidebar, children, footer }: PageLayoutProps) => {
  return (
    <div className="page-layout">
      <header className="page-header">{header}</header>
      <div className="page-content">
        <aside className="page-sidebar">{sidebar}</aside>
        <main className="page-main">{children}</main>
      </div>
      {footer && <footer className="page-footer">{footer}</footer>}
    </div>
  );
};

// Uso
<PageLayout
  header={<NavBar />}
  sidebar={<SideMenu items={menuItems} />}
  footer={<Footer />}
>
  <h1>Contenido Principal</h1>
  <ProductList products={products} />
</PageLayout>
```

### Composición vs Herencia

```mermaid
graph LR
    subgraph "Herencia (evitar)"
        A[BaseComponent] --> B[SpecialComponent]
        B --> C[SuperSpecialComponent]
    end
    subgraph "Composición (preferir)"
        D[Container] --> E[ComponentA]
        D --> F[ComponentB]
        D --> G[ComponentC]
    end
```

| Aspecto | Herencia | Composición |
|---------|----------|-------------|
| Flexibilidad | Rígida | Alta |
| Acoplamiento | Alto | Bajo |
| Reutilización | Limitada | Amplia |
| Testing | Complejo | Simple |
| Recomendación React | No | Sí |

---

## Componentes Genéricos con TypeScript

```tsx
interface ListProps<T> {
  items: T[];
  renderItem: (item: T, index: number) => React.ReactNode;
  emptyMessage?: string;
  className?: string;
}

function List<T>({ items, renderItem, emptyMessage = "Sin elementos", className }: ListProps<T>) {
  if (items.length === 0) {
    return <p className="empty">{emptyMessage}</p>;
  }

  return (
    <ul className={className}>
      {items.map((item, index) => (
        <li key={index}>{renderItem(item, index)}</li>
      ))}
    </ul>
  );
}

// Uso con tipos inferidos
<List
  items={usuarios}
  renderItem={(user) => <span>{user.nombre} - {user.email}</span>}
  emptyMessage="No hay usuarios registrados"
/>

<List
  items={productos}
  renderItem={(producto) => (
    <div>
      <strong>{producto.nombre}</strong>
      <span>${producto.precio}</span>
    </div>
  )}
/>
```

---

## Patrones de Exportación

```tsx
// === Exportación nombrada (preferida en proyectos grandes) ===
// components/ui/Button.tsx
export const Button = ({ texto }: ButtonProps) => { ... };

// components/ui/index.ts (barrel file)
export { Button } from "./Button";
export { Input } from "./Input";
export { Card } from "./Card";

// Importación
import { Button, Input, Card } from "@/components/ui";


// === Exportación por defecto ===
// pages/Home.tsx
const Home = () => { ... };
export default Home;

// Importación
import Home from "@/pages/Home";
```

### Barrel Files: Pros y Contras

| Pros | Contras |
|------|---------|
| Imports más limpios | Puede afectar tree-shaking |
| API pública clara | Circular dependencies potenciales |
| Refactoring más fácil | Más archivos que mantener |

---

## Buenas Prácticas

### 1. Un componente por archivo

```tsx
// Bien: Button.tsx contiene solo Button
export const Button = () => { ... };

// Evitar: múltiples componentes exportados en un archivo
// (excepto componentes auxiliares pequeños y privados)
```

### 2. Destructuring de props en el parámetro

```tsx
// Bien
const Card = ({ titulo, children }: CardProps) => { ... };

// Evitar
const Card = (props: CardProps) => {
  return <h1>{props.titulo}</h1>;
};
```

### 3. Componentes puros y predecibles

```tsx
// Bien - puro, sin side effects
const Precio = ({ valor, moneda }: PrecioProps) => (
  <span>{moneda} {valor.toFixed(2)}</span>
);

// Mal - side effect en el render
const Precio = ({ valor }: { valor: number }) => {
  document.title = `Precio: ${valor}`; // Side effect en render
  return <span>{valor}</span>;
};
```

---

## Errores Comunes

### 1. Mutar props

```tsx
// MAL - nunca mutar props
const Lista = ({ items }: { items: string[] }) => {
  items.sort(); // Muta el array original
  return <ul>{items.map(i => <li key={i}>{i}</li>)}</ul>;
};

// BIEN - crear copia
const Lista = ({ items }: { items: string[] }) => {
  const sorted = [...items].sort();
  return <ul>{sorted.map(i => <li key={i}>{i}</li>)}</ul>;
};
```

### 2. Olvidar tipar children

```tsx
// MAL - children no tipado
const Card = ({ children }: any) => <div>{children}</div>;

// BIEN - children tipado
const Card = ({ children }: { children: React.ReactNode }) => (
  <div>{children}</div>
);
```

### 3. Nombres en minúscula

```tsx
// MAL - React lo interpreta como tag HTML
const myComponent = () => <div>Hola</div>;
<myComponent /> // Error: no se renderiza

// BIEN - PascalCase
const MyComponent = () => <div>Hola</div>;
<MyComponent /> // Correcto
```

---

## Ejercicios Prácticos

### Ejercicio 1: Componente Badge
Crea un componente `Badge` que acepte `text`, `color` (union type de colores) y `variant` ("solid" | "outline"). Debe tipar todas las props correctamente.

### Ejercicio 2: Layout con Slots
Crea un componente `DashboardLayout` que reciba `header`, `sidebar`, `content` y `footer` como props de tipo `ReactNode`. Implementa un diseño con CSS Grid.

### Ejercicio 3: Lista Genérica
Crea un componente genérico `Table<T>` que reciba `data: T[]`, `columns: Column<T>[]` y renderice una tabla HTML. Cada columna define `header`, `accessor` (keyof T) y un `render` opcional.

### Ejercicio 4: Composición de Formulario
Crea componentes `Form`, `FormField`, `FormLabel`, `FormError` que se compongan entre sí para construir formularios con validación visual.

---

## FAQ

**¿`React.FC` o tipado directo de props?**
Se recomienda tipado directo de props (`({ nombre }: Props) => ...`) en lugar de `React.FC<Props>`. `React.FC` fue desrecomendado porque incluía `children` implícitamente y dificultaba los genéricos.

**¿Arrow function o function declaration?**
Ambas funcionan igual. Arrow functions son más comunes en la industria, pero function declarations permiten hoisting y son ligeramente más legibles para algunos equipos.

**¿Cuándo usar `React.ReactNode` vs `React.ReactElement`?**
`ReactNode` es más permisivo (acepta strings, numbers, null, etc.). `ReactElement` solo acepta elementos JSX. Usa `ReactNode` para children en la mayoría de casos.

---

## Recursos

- [React Docs - Your First Component](https://react.dev/learn/your-first-component)
- [React Docs - Passing Props](https://react.dev/learn/passing-props-to-a-component)
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)
