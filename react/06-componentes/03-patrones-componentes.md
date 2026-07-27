# 03 - Patrones de Componentes

## Introducción

Los patrones de componentes son soluciones probadas a problemas recurrentes de diseño en React. Dominar estos patrones es lo que separa a un desarrollador junior de un semi-senior o senior. Cada patrón resuelve un problema específico de reutilización, flexibilidad o control.

---

## Mapa de Patrones

```mermaid
graph TD
    A[Patrones de Componentes] --> B[Compound Components]
    A --> C[Render Props]
    A --> D[Higher-Order Components]
    A --> E[Controlled / Uncontrolled]
    A --> F[Provider Pattern]
    A --> G[Container / Presentational]

    B --> B1["Componentes que comparten estado implícito"]
    C --> C1["Delegación del renderizado al consumidor"]
    D --> D1["Función que envuelve un componente"]
    E --> E1["Quién controla el estado"]
    F --> F1["Context + Provider"]
    G --> G1["Separar lógica de presentación"]
```

---

## 1. Compound Components

Los Compound Components son componentes que trabajan juntos para formar una unidad cohesiva, compartiendo estado implícito a través de Context. El ejemplo clásico son `<select>` y `<option>` en HTML.

### Implementación con Context

```tsx
// === Tabs Compound Component ===

interface TabsContextType {
  activeTab: string;
  setActiveTab: (tab: string) => void;
}

const TabsContext = createContext<TabsContextType | null>(null);

const useTabsContext = () => {
  const context = useContext(TabsContext);
  if (!context) {
    throw new Error("Tabs compound components must be used within <Tabs>");
  }
  return context;
};

// Componente raíz
interface TabsProps {
  defaultTab: string;
  children: React.ReactNode;
  onChange?: (tab: string) => void;
}

const Tabs = ({ defaultTab, children, onChange }: TabsProps) => {
  const [activeTab, setActiveTab] = useState(defaultTab);

  const handleSetTab = (tab: string) => {
    setActiveTab(tab);
    onChange?.(tab);
  };

  return (
    <TabsContext.Provider value={{ activeTab, setActiveTab: handleSetTab }}>
      <div className="tabs">{children}</div>
    </TabsContext.Provider>
  );
};

// Sub-componente: Lista de tabs
const TabList = ({ children }: { children: React.ReactNode }) => (
  <div className="tab-list" role="tablist">
    {children}
  </div>
);

// Sub-componente: Tab individual
interface TabProps {
  value: string;
  children: React.ReactNode;
  disabled?: boolean;
}

const Tab = ({ value, children, disabled = false }: TabProps) => {
  const { activeTab, setActiveTab } = useTabsContext();
  const isActive = activeTab === value;

  return (
    <button
      role="tab"
      aria-selected={isActive}
      className={`tab ${isActive ? "tab-active" : ""}`}
      onClick={() => !disabled && setActiveTab(value)}
      disabled={disabled}
    >
      {children}
    </button>
  );
};

// Sub-componente: Panel de contenido
interface TabPanelProps {
  value: string;
  children: React.ReactNode;
}

const TabPanel = ({ value, children }: TabPanelProps) => {
  const { activeTab } = useTabsContext();

  if (activeTab !== value) return null;

  return (
    <div role="tabpanel" className="tab-panel">
      {children}
    </div>
  );
};

// Asignar sub-componentes al componente raíz
Tabs.List = TabList;
Tabs.Tab = Tab;
Tabs.Panel = TabPanel;

// === USO ===
const App = () => (
  <Tabs defaultTab="general" onChange={(tab) => console.log("Tab:", tab)}>
    <Tabs.List>
      <Tabs.Tab value="general">General</Tabs.Tab>
      <Tabs.Tab value="seguridad">Seguridad</Tabs.Tab>
      <Tabs.Tab value="notificaciones">Notificaciones</Tabs.Tab>
    </Tabs.List>

    <Tabs.Panel value="general">
      <GeneralSettings />
    </Tabs.Panel>
    <Tabs.Panel value="seguridad">
      <SecuritySettings />
    </Tabs.Panel>
    <Tabs.Panel value="notificaciones">
      <NotificationSettings />
    </Tabs.Panel>
  </Tabs>
);
```

### Otro Ejemplo: Accordion

```tsx
interface AccordionContextType {
  openItems: Set<string>;
  toggle: (id: string) => void;
  multiple: boolean;
}

const AccordionContext = createContext<AccordionContextType | null>(null);

interface AccordionProps {
  children: React.ReactNode;
  multiple?: boolean;
  defaultOpen?: string[];
}

const Accordion = ({ children, multiple = false, defaultOpen = [] }: AccordionProps) => {
  const [openItems, setOpenItems] = useState<Set<string>>(new Set(defaultOpen));

  const toggle = (id: string) => {
    setOpenItems((prev) => {
      const next = new Set(prev);
      if (next.has(id)) {
        next.delete(id);
      } else {
        if (!multiple) next.clear();
        next.add(id);
      }
      return next;
    });
  };

  return (
    <AccordionContext.Provider value={{ openItems, toggle, multiple }}>
      <div className="accordion">{children}</div>
    </AccordionContext.Provider>
  );
};

const AccordionItem = ({ id, title, children }: {
  id: string;
  title: string;
  children: React.ReactNode;
}) => {
  const ctx = useContext(AccordionContext)!;
  const isOpen = ctx.openItems.has(id);

  return (
    <div className="accordion-item">
      <button
        className="accordion-trigger"
        onClick={() => ctx.toggle(id)}
        aria-expanded={isOpen}
      >
        {title}
        <span>{isOpen ? "−" : "+"}</span>
      </button>
      {isOpen && <div className="accordion-content">{children}</div>}
    </div>
  );
};

Accordion.Item = AccordionItem;
```

### Cuándo Usar Compound Components

| Usar Cuando | No Usar Cuando |
|-------------|----------------|
| Componentes relacionados semánticamente | Componentes independientes |
| Estado compartido entre hijos | Sin estado compartido |
| API flexible y declarativa | API simple con pocas props |
| El consumidor necesita control del layout | Layout fijo |

---

## 2. Render Props

El patrón Render Props permite que un componente delegue el control de qué renderizar a su consumidor, pasando datos a una función que retorna JSX.

```tsx
// === Toggle con Render Props ===
interface ToggleRenderProps {
  isOn: boolean;
  toggle: () => void;
  setOn: () => void;
  setOff: () => void;
}

interface ToggleProps {
  initialState?: boolean;
  children: (props: ToggleRenderProps) => React.ReactNode;
}

const Toggle = ({ initialState = false, children }: ToggleProps) => {
  const [isOn, setIsOn] = useState(initialState);

  const renderProps: ToggleRenderProps = {
    isOn,
    toggle: () => setIsOn((prev) => !prev),
    setOn: () => setIsOn(true),
    setOff: () => setIsOn(false),
  };

  return <>{children(renderProps)}</>;
};

// Uso - el consumidor decide cómo renderizar
<Toggle>
  {({ isOn, toggle }) => (
    <div>
      <p>El switch está {isOn ? "encendido" : "apagado"}</p>
      <button onClick={toggle}>Cambiar</button>
    </div>
  )}
</Toggle>

// Otro uso - completamente diferente con la misma lógica
<Toggle initialState={true}>
  {({ isOn, toggle, setOff }) => (
    <div className={`modal ${isOn ? "visible" : "hidden"}`}>
      <h2>Modal</h2>
      <p>Contenido del modal</p>
      <button onClick={setOff}>Cerrar</button>
    </div>
  )}
</Toggle>
```

### Mouse Tracker (Ejemplo Clásico)

```tsx
interface MousePosition {
  x: number;
  y: number;
}

interface MouseTrackerProps {
  children: (position: MousePosition) => React.ReactNode;
}

const MouseTracker = ({ children }: MouseTrackerProps) => {
  const [position, setPosition] = useState<MousePosition>({ x: 0, y: 0 });

  useEffect(() => {
    const handleMouseMove = (e: MouseEvent) => {
      setPosition({ x: e.clientX, y: e.clientY });
    };

    window.addEventListener("mousemove", handleMouseMove);
    return () => window.removeEventListener("mousemove", handleMouseMove);
  }, []);

  return <>{children(position)}</>;
};

// Uso
<MouseTracker>
  {({ x, y }) => (
    <div
      style={{
        position: "absolute",
        left: x - 25,
        top: y - 25,
        width: 50,
        height: 50,
        borderRadius: "50%",
        background: "rgba(0,0,255,0.3)",
      }}
    />
  )}
</MouseTracker>
```

### Render Props vs Custom Hooks

```tsx
// Render Prop (2018-2019 era)
<Toggle>
  {({ isOn, toggle }) => <Switch on={isOn} onClick={toggle} />}
</Toggle>

// Custom Hook (moderno, preferido)
const MyComponent = () => {
  const { isOn, toggle } = useToggle(false);
  return <Switch on={isOn} onClick={toggle} />;
};
```

> **Nota**: Los Custom Hooks han reemplazado la mayoría de usos de Render Props. Sin embargo, Render Props siguen siendo útiles cuando necesitas inyectar datos en la fase de renderizado sin crear un componente wrapper, como en librerías como TanStack Table.

---

## 3. Higher-Order Components (HOC)

Un HOC es una función que recibe un componente y retorna un nuevo componente con funcionalidad adicional. Es el equivalente a un decorador.

```tsx
// === withAuth HOC ===
interface WithAuthProps {
  user: User | null;
  isAuthenticated: boolean;
}

function withAuth<P extends object>(
  WrappedComponent: React.ComponentType<P & WithAuthProps>
) {
  const WithAuth = (props: P) => {
    const { user, isAuthenticated } = useAuth();

    if (!isAuthenticated) {
      return <Navigate to="/login" />;
    }

    return (
      <WrappedComponent
        {...props}
        user={user}
        isAuthenticated={isAuthenticated}
      />
    );
  };

  // Nombre para DevTools
  WithAuth.displayName = `withAuth(${
    WrappedComponent.displayName || WrappedComponent.name || "Component"
  })`;

  return WithAuth;
}

// Uso
interface DashboardProps extends WithAuthProps {
  title: string;
}

const Dashboard = ({ user, title }: DashboardProps) => (
  <div>
    <h1>{title}</h1>
    <p>Bienvenido, {user?.nombre}</p>
  </div>
);

const ProtectedDashboard = withAuth(Dashboard);

// En el router
<Route path="/dashboard" element={<ProtectedDashboard title="Mi Panel" />} />
```

### withLoading HOC

```tsx
interface WithLoadingProps {
  loading: boolean;
}

function withLoading<P extends object>(
  WrappedComponent: React.ComponentType<P>,
  LoadingComponent: React.ComponentType = DefaultSpinner
) {
  return function WithLoadingComponent(props: P & WithLoadingProps) {
    const { loading, ...restProps } = props;

    if (loading) {
      return <LoadingComponent />;
    }

    return <WrappedComponent {...(restProps as P)} />;
  };
}

// Uso
const UserListWithLoading = withLoading(UserList);

<UserListWithLoading
  loading={isLoading}
  users={users}
/>
```

### HOC vs Hooks: Comparativa

| Aspecto | HOC | Custom Hook |
|---------|-----|-------------|
| Complejidad | Alta | Baja |
| TypeScript | Difícil de tipar | Fácil de tipar |
| Composición | Wrapper hell | Limpio |
| DevTools | Componentes anidados | Plano |
| Uso moderno | Legacy/librerías | Estándar |
| Acceso al JSX | Puede interceptar | No directamente |

```mermaid
graph LR
    subgraph "HOC Wrapper Hell"
        A["withAuth(withTheme(withLoading(Component)))"]
    end
    subgraph "Hooks (limpio)"
        B["useAuth() + useTheme() + useLoading()"]
    end
```

---

## 4. Controlled vs Uncontrolled Components

### Controlled: React Controla el Estado

```tsx
// El estado vive en React
const ControlledInput = () => {
  const [value, setValue] = useState("");
  const [error, setError] = useState("");

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const newValue = e.target.value;
    setValue(newValue);

    // Validación en tiempo real
    if (newValue.length < 3) {
      setError("Mínimo 3 caracteres");
    } else {
      setError("");
    }
  };

  return (
    <div>
      <input
        type="text"
        value={value}         // React controla el valor
        onChange={handleChange} // React maneja cada cambio
      />
      {error && <span className="error">{error}</span>}
      <p>Caracteres: {value.length}</p>
    </div>
  );
};
```

### Uncontrolled: El DOM Controla el Estado

```tsx
// El estado vive en el DOM
const UncontrolledInput = () => {
  const inputRef = useRef<HTMLInputElement>(null);

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    // Acceder al valor solo cuando se necesita
    const value = inputRef.current?.value;
    console.log("Valor:", value);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        ref={inputRef}           // Referencia al DOM
        defaultValue="inicial"   // Valor inicial (no controlado)
      />
      <button type="submit">Enviar</button>
    </form>
  );
};
```

### Componente que Soporta Ambos Modos

```tsx
interface InputProps {
  // Modo controlado
  value?: string;
  onChange?: (value: string) => void;
  // Modo no controlado
  defaultValue?: string;
  // Comunes
  label: string;
  placeholder?: string;
  name: string;
}

const Input = ({ value, onChange, defaultValue, label, placeholder, name }: InputProps) => {
  const isControlled = value !== undefined;

  // Validar que no se mezclen modos
  if (isControlled && defaultValue !== undefined) {
    console.warn("Input: No mezclar value y defaultValue");
  }

  return (
    <div className="form-field">
      <label htmlFor={name}>{label}</label>
      <input
        id={name}
        name={name}
        placeholder={placeholder}
        {...(isControlled
          ? { value, onChange: (e) => onChange?.(e.target.value) }
          : { defaultValue }
        )}
      />
    </div>
  );
};

// Uso controlado
const [email, setEmail] = useState("");
<Input label="Email" name="email" value={email} onChange={setEmail} />

// Uso no controlado
<Input label="Email" name="email" defaultValue="" />
```

### Tabla Comparativa

| Característica | Controlled | Uncontrolled |
|----------------|------------|--------------|
| Fuente de verdad | Estado de React | DOM |
| Validación en tiempo real | Sí | No (solo al submit) |
| Formato dinámico | Sí | No |
| Rendimiento | Más re-renders | Menos re-renders |
| Integración con formularios | Completa | Básica |
| Caso de uso | Formularios complejos | Formularios simples, archivos |
| Librería típica | Formik, React Hook Form | React Hook Form (modo register) |

---

## 5. Provider Pattern

```tsx
// === Theme Provider ===
type Theme = "light" | "dark" | "system";

interface ThemeContextType {
  theme: Theme;
  resolvedTheme: "light" | "dark";
  setTheme: (theme: Theme) => void;
  toggleTheme: () => void;
}

const ThemeContext = createContext<ThemeContextType | null>(null);

export const useTheme = () => {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error("useTheme must be used within ThemeProvider");
  return ctx;
};

export const ThemeProvider = ({ children }: { children: React.ReactNode }) => {
  const [theme, setTheme] = useState<Theme>(() => {
    return (localStorage.getItem("theme") as Theme) ?? "system";
  });

  const resolvedTheme = useMemo(() => {
    if (theme === "system") {
      return window.matchMedia("(prefers-color-scheme: dark)").matches
        ? "dark"
        : "light";
    }
    return theme;
  }, [theme]);

  useEffect(() => {
    localStorage.setItem("theme", theme);
    document.documentElement.classList.toggle("dark", resolvedTheme === "dark");
  }, [theme, resolvedTheme]);

  const toggleTheme = () => {
    setTheme((prev) => (prev === "dark" ? "light" : "dark"));
  };

  return (
    <ThemeContext.Provider value={{ theme, resolvedTheme, setTheme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
};
```

---

## 6. Container / Presentational (Separación de Responsabilidades)

```tsx
// === Presentational: solo renderizado ===
interface UserTableViewProps {
  users: User[];
  sortColumn: string;
  sortDirection: "asc" | "desc";
  onSort: (column: string) => void;
  onDelete: (id: string) => void;
}

const UserTableView = ({
  users,
  sortColumn,
  sortDirection,
  onSort,
  onDelete,
}: UserTableViewProps) => (
  <table>
    <thead>
      <tr>
        <th onClick={() => onSort("nombre")}>
          Nombre {sortColumn === "nombre" && (sortDirection === "asc" ? "↑" : "↓")}
        </th>
        <th onClick={() => onSort("email")}>Email</th>
        <th>Acciones</th>
      </tr>
    </thead>
    <tbody>
      {users.map((user) => (
        <tr key={user.id}>
          <td>{user.nombre}</td>
          <td>{user.email}</td>
          <td>
            <button onClick={() => onDelete(user.id)}>Eliminar</button>
          </td>
        </tr>
      ))}
    </tbody>
  </table>
);

// === Container: lógica y estado ===
const UserTableContainer = () => {
  const { data: users, isLoading } = useQuery({ queryKey: ["users"], queryFn: fetchUsers });
  const deleteMutation = useMutation({ mutationFn: deleteUser });
  const { sorted, sortColumn, sortDirection, handleSort } = useSort(users ?? []);

  if (isLoading) return <TableSkeleton />;

  return (
    <UserTableView
      users={sorted}
      sortColumn={sortColumn}
      sortDirection={sortDirection}
      onSort={handleSort}
      onDelete={(id) => deleteMutation.mutate(id)}
    />
  );
};
```

---

## Resumen de Patrones

| Patrón | Problema que Resuelve | Complejidad | Uso Moderno |
|--------|----------------------|-------------|-------------|
| Compound Components | API declarativa flexible | Media | Muy usado |
| Render Props | Delegación de renderizado | Media | Moderado |
| HOC | Reutilizar lógica cross-cutting | Alta | Legacy |
| Controlled/Uncontrolled | Control del estado | Baja | Fundamental |
| Provider | Estado global compartido | Media | Muy usado |
| Container/Presentational | Separar lógica de UI | Baja | Evolucionó a hooks |

---

## Ejercicios Prácticos

### Ejercicio 1: Dropdown Compound
Crea un `<Dropdown>` con `<Dropdown.Trigger>`, `<Dropdown.Menu>` y `<Dropdown.Item>` usando el patrón Compound Components.

### Ejercicio 2: withPermissions HOC
Crea un HOC `withPermissions(Component, requiredPermissions)` que muestre el componente solo si el usuario tiene todos los permisos requeridos.

### Ejercicio 3: Formulario Dual-Mode
Crea un componente `<SmartForm>` que funcione tanto en modo controlado como no controlado, con validación.

### Ejercicio 4: Data Table con Render Props
Crea un `<DataTable>` que use render props para personalizar el renderizado de cada celda.

---

## FAQ

**¿Los HOC están muertos?**
No del todo. Librerías como React Redux (`connect`) y React Router aún los usan. Sin embargo, para código nuevo se prefieren hooks.

**¿Puedo combinar patrones?**
Sí, es común combinar Compound Components con Provider Pattern, o usar hooks dentro de un HOC.

**¿Cuándo elegir Compound Components sobre props simples?**
Cuando el componente tiene múltiples sub-elementos configurables y el consumidor necesita controlar la estructura del layout.

---

## Recursos

- [Patterns.dev - React Patterns](https://www.patterns.dev/)
- [Kent C. Dodds - Compound Components](https://kentcdodds.com/blog/compound-components-with-react-hooks)
- [React Docs - Thinking in React](https://react.dev/learn/thinking-in-react)
