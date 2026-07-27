# 06 - TypeScript con React

## Tabla de contenidos

1. [Introducción](#introducción)
2. [Tipar componentes funcionales](#tipar-componentes-funcionales)
3. [Props: patrones de tipado](#props-patrones-de-tipado)
4. [children tipado](#children-tipado)
5. [Eventos tipados](#eventos-tipados)
6. [Hooks tipados](#hooks-tipados)
7. [Refs tipados](#refs-tipados)
8. [Context tipado](#context-tipado)
9. [Formularios tipados](#formularios-tipados)
10. [Tipos útiles de React](#tipos-útiles-de-react)
11. [Patrones avanzados](#patrones-avanzados)
12. [Ejercicios](#ejercicios)
13. [FAQ](#faq)
14. [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)

---

## Introducción

Este documento cubre cómo aplicar TypeScript específicamente en React: tipar props de componentes, eventos del DOM, hooks, refs, context y formularios. Es el puente entre el conocimiento de TypeScript puro y su aplicación práctica en la construcción de interfaces.

---

## Tipar componentes funcionales

### Forma recomendada (sin React.FC)

```typescript
// Forma preferida: tipar las props directamente en el parámetro
interface SaludoProps {
  nombre: string;
  edad?: number;
}

// Tipar el retorno como JSX.Element (o React.ReactElement)
const Saludo = ({ nombre, edad }: SaludoProps): JSX.Element => {
  return (
    <div>
      <h1>Hola, {nombre}</h1>
      {edad && <p>Edad: {edad}</p>}
    </div>
  );
};
```

### React.FC: ¿usarlo o no?

```typescript
// React.FC (Function Component) - NO recomendado en la mayoría de casos
const SaludoFC: React.FC<SaludoProps> = ({ nombre, edad }) => {
  return <h1>Hola, {nombre}</h1>;
};
```

| Aspecto | Sin `React.FC` | Con `React.FC` |
|---|---|---|
| `children` implícito | No (debes declararlo) | Sí (incluido automáticamente) |
| Retorno | Explícito (`JSX.Element`) | Implícito |
| Genéricos | Fácil de usar | Complicado |
| Consistencia | Con funciones regulares | Con componentes específicos |
| **Recomendación** | **Preferido** | Solo si el equipo lo usa |

---

## Props: patrones de tipado

### Props básicas

```typescript
interface CardProps {
  // Tipos primitivos
  titulo: string;
  contador: number;
  activo: boolean;

  // Tipos literales (restringir valores)
  variante: "primaria" | "secundaria" | "ghost";
  tamaño: "sm" | "md" | "lg";

  // Opcionales
  descripcion?: string;
  icono?: React.ReactNode;

  // Callbacks
  onClick?: () => void;
  onCambio?: (valor: string) => void;

  // Children
  children: React.ReactNode;
}
```

### Props con union discriminada

```typescript
// Props que cambian según un tipo
type InputProps =
  | {
      type: "text" | "email" | "password";
      maxLength?: number;
      pattern?: string;
    }
  | {
      type: "number";
      min?: number;
      max?: number;
      step?: number;
    }
  | {
      type: "select";
      options: Array<{ value: string; label: string }>;
      multiple?: boolean;
    };

// Cada variante tiene props específicas según el type
const FormField = (props: InputProps & { label: string }): JSX.Element => {
  switch (props.type) {
    case "text":
    case "email":
    case "password":
      return <input type={props.type} maxLength={props.maxLength} />;
    case "number":
      return <input type="number" min={props.min} max={props.max} />;
    case "select":
      return (
        <select multiple={props.multiple}>
          {props.options.map((opt) => (
            <option key={opt.value} value={opt.value}>{opt.label}</option>
          ))}
        </select>
      );
  }
};
```

### Props que extienden elementos HTML nativos

```typescript
// Extender las props nativas de un <button>
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variante?: "primaria" | "secundaria" | "danger";
  cargando?: boolean;
  icono?: React.ReactNode;
}

const Button = ({
  variante = "primaria",
  cargando = false,
  icono,
  children,
  disabled,
  className,
  ...rest // Todas las demás props HTML (onClick, type, etc.)
}: ButtonProps): JSX.Element => {
  return (
    <button
      className={`btn btn-${variante} ${className ?? ""}`}
      disabled={disabled || cargando}
      {...rest}
    >
      {cargando ? "Cargando..." : (
        <>
          {icono && <span className="btn-icon">{icono}</span>}
          {children}
        </>
      )}
    </button>
  );
};

// Uso: acepta TODAS las props nativas de button + las custom
// <Button variante="danger" onClick={handleDelete} type="submit">Eliminar</Button>
```

### ComponentPropsWithoutRef y ComponentPropsWithRef

```typescript
// Obtener las props de un componente existente
type ButtonNativeProps = React.ComponentPropsWithoutRef<"button">;
type InputNativeProps = React.ComponentPropsWithoutRef<"input">;
type AnchorNativeProps = React.ComponentPropsWithoutRef<"a">;

// Con ref (para forwardRef)
type ButtonWithRefProps = React.ComponentPropsWithRef<"button">;

// Obtener las props de un componente React personalizado
type MiButtonProps = React.ComponentPropsWithoutRef<typeof Button>;
```

---

## children tipado

```typescript
// React.ReactNode: acepta CUALQUIER cosa renderizable
interface LayoutProps {
  children: React.ReactNode;
  // Acepta: string, number, JSX, null, undefined, boolean, arrays, fragments
}

// React.ReactElement: solo JSX (no strings ni números)
interface WrapperProps {
  children: React.ReactElement;
  // Solo acepta: <Componente /> o <div>...</div>
}

// Función como children (render props pattern)
interface DataProviderProps<T> {
  children: (data: T, loading: boolean) => React.ReactNode;
}

const DataProvider = <T,>({ children }: DataProviderProps<T>): JSX.Element => {
  // children es una función que se llama con los datos
  return <>{children(data, loading)}</>;
};

// Uso:
// <DataProvider<Usuario[]>>
//   {(usuarios, loading) => loading ? <Spinner /> : <Lista items={usuarios} />}
// </DataProvider>

// PropsWithChildren: añade children a props existentes
type CardProps = React.PropsWithChildren<{
  titulo: string;
  className?: string;
}>;
// Equivale a: { titulo: string; className?: string; children?: React.ReactNode }
```

---

## Eventos tipados

### Tabla de tipos de eventos en React

| Evento | Tipo React | Elemento HTML |
|---|---|---|
| `onClick` | `React.MouseEvent<HTMLButtonElement>` | button, div, a, etc. |
| `onChange` | `React.ChangeEvent<HTMLInputElement>` | input, select, textarea |
| `onSubmit` | `React.FormEvent<HTMLFormElement>` | form |
| `onKeyDown` | `React.KeyboardEvent<HTMLInputElement>` | input, div, etc. |
| `onFocus` | `React.FocusEvent<HTMLInputElement>` | input, textarea, etc. |
| `onBlur` | `React.FocusEvent<HTMLInputElement>` | input, textarea, etc. |
| `onDragStart` | `React.DragEvent<HTMLDivElement>` | div, img, etc. |
| `onScroll` | `React.UIEvent<HTMLDivElement>` | div, etc. |
| `onTouchStart` | `React.TouchEvent<HTMLDivElement>` | div, etc. |

### Ejemplos de eventos tipados

```typescript
const Formulario = (): JSX.Element => {
  // onClick - Evento de ratón
  const handleClick = (e: React.MouseEvent<HTMLButtonElement>): void => {
    e.preventDefault();
    console.log("Coordenadas:", e.clientX, e.clientY);
  };

  // onChange - Evento de cambio en input
  const handleInputChange = (e: React.ChangeEvent<HTMLInputElement>): void => {
    const { name, value, type, checked } = e.target;
    console.log(name, type === "checkbox" ? checked : value);
  };

  // onChange - Evento de cambio en select
  const handleSelectChange = (e: React.ChangeEvent<HTMLSelectElement>): void => {
    console.log("Seleccionado:", e.target.value);
  };

  // onSubmit - Evento de formulario
  const handleSubmit = (e: React.FormEvent<HTMLFormElement>): void => {
    e.preventDefault();
    // Acceder a los datos del formulario
    const formData = new FormData(e.currentTarget);
    const email = formData.get("email") as string;
    console.log("Email:", email);
  };

  // onKeyDown - Evento de teclado
  const handleKeyDown = (e: React.KeyboardEvent<HTMLInputElement>): void => {
    if (e.key === "Enter" && !e.shiftKey) {
      e.preventDefault();
      console.log("Enter presionado");
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="email"
        type="email"
        onChange={handleInputChange}
        onKeyDown={handleKeyDown}
      />
      <select onChange={handleSelectChange}>
        <option value="a">Opción A</option>
        <option value="b">Opción B</option>
      </select>
      <button type="submit" onClick={handleClick}>Enviar</button>
    </form>
  );
};
```

### Handler genérico para múltiples inputs

```typescript
// Patrón: un handler para todos los campos del formulario
interface FormData {
  nombre: string;
  email: string;
  edad: number;
  aceptaTerminos: boolean;
}

const FormularioGenerico = (): JSX.Element => {
  const [form, setForm] = useState<FormData>({
    nombre: "",
    email: "",
    edad: 0,
    aceptaTerminos: false,
  });

  // Un solo handler para todos los inputs
  const handleChange = (
    e: React.ChangeEvent<HTMLInputElement | HTMLSelectElement>
  ): void => {
    const { name, value, type } = e.target;
    const checked = (e.target as HTMLInputElement).checked;

    setForm((prev) => ({
      ...prev,
      [name]: type === "checkbox" ? checked : type === "number" ? Number(value) : value,
    }));
  };

  return (
    <form>
      <input name="nombre" value={form.nombre} onChange={handleChange} />
      <input name="email" type="email" value={form.email} onChange={handleChange} />
      <input name="edad" type="number" value={form.edad} onChange={handleChange} />
      <input name="aceptaTerminos" type="checkbox" checked={form.aceptaTerminos} onChange={handleChange} />
    </form>
  );
};
```

---

## Hooks tipados

### useState

```typescript
// Inferencia automática (cuando hay valor inicial claro)
const [nombre, setNombre] = useState(""); // string
const [contador, setContador] = useState(0); // number
const [activo, setActivo] = useState(true); // boolean

// Tipo explícito necesario
const [usuario, setUsuario] = useState<Usuario | null>(null);
const [items, setItems] = useState<Producto[]>([]);
const [error, setError] = useState<string | null>(null);
const [estado, setEstado] = useState<"idle" | "loading" | "success" | "error">("idle");

// Con discriminated union
type EstadoAsync<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; error: string };

const [estadoFetch, setEstadoFetch] = useState<EstadoAsync<Usuario[]>>({ status: "idle" });
```

### useReducer

```typescript
// Estado del reducer
interface EstadoContador {
  cuenta: number;
  historial: number[];
}

// Acciones con discriminated union
type AccionContador =
  | { type: "INCREMENTAR" }
  | { type: "DECREMENTAR" }
  | { type: "ESTABLECER"; payload: number }
  | { type: "RESET" };

// Reducer tipado
const contadorReducer = (
  estado: EstadoContador,
  accion: AccionContador
): EstadoContador => {
  switch (accion.type) {
    case "INCREMENTAR":
      return {
        cuenta: estado.cuenta + 1,
        historial: [...estado.historial, estado.cuenta + 1],
      };
    case "DECREMENTAR":
      return {
        cuenta: estado.cuenta - 1,
        historial: [...estado.historial, estado.cuenta - 1],
      };
    case "ESTABLECER":
      return {
        cuenta: accion.payload, // TypeScript sabe que payload existe
        historial: [...estado.historial, accion.payload],
      };
    case "RESET":
      return { cuenta: 0, historial: [] };
  }
};

// Uso del hook
const [estado, dispatch] = useReducer(contadorReducer, {
  cuenta: 0,
  historial: [],
});

dispatch({ type: "INCREMENTAR" });            // OK
dispatch({ type: "ESTABLECER", payload: 42 }); // OK
// dispatch({ type: "ESTABLECER" });           // Error: falta payload
// dispatch({ type: "INVALIDO" });             // Error: tipo no válido
```

### useEffect

```typescript
// useEffect no necesita tipado especial en la mayoría de casos
useEffect(() => {
  const controller = new AbortController();

  const fetchData = async (): Promise<void> => {
    try {
      const res = await fetch("/api/datos", { signal: controller.signal });
      const data: Usuario[] = await res.json();
      setUsuarios(data);
    } catch (err) {
      if (err instanceof Error && err.name !== "AbortError") {
        setError(err.message);
      }
    }
  };

  fetchData();

  // Cleanup function retorna void
  return (): void => {
    controller.abort();
  };
}, []);

// IMPORTANTE: useEffect no puede ser async directamente
// useEffect(async () => { ... }); // ERROR: no retorna void
// Solución: definir la función async dentro del efecto
```

### useMemo y useCallback

```typescript
// useMemo: infiere el tipo del retorno
const usuariosFiltrados = useMemo((): Usuario[] => {
  return usuarios.filter((u) => u.activo);
}, [usuarios]);

// useCallback: tipas la función directamente
const handleBuscar = useCallback(
  (query: string): void => {
    console.log("Buscando:", query);
  },
  []
);

// useCallback con evento
const handleSubmit = useCallback(
  (e: React.FormEvent<HTMLFormElement>): void => {
    e.preventDefault();
    // ...
  },
  []
);
```

---

## Refs tipados

```typescript
// useRef para elementos del DOM
const inputRef = useRef<HTMLInputElement>(null);
const divRef = useRef<HTMLDivElement>(null);
const buttonRef = useRef<HTMLButtonElement>(null);
const canvasRef = useRef<HTMLCanvasElement>(null);

// Usar el ref
useEffect(() => {
  if (inputRef.current) {
    inputRef.current.focus(); // TypeScript sabe que es HTMLInputElement
  }
}, []);

// useRef para valores mutables (no renderiza al cambiar)
const intervalRef = useRef<ReturnType<typeof setInterval> | null>(null);
const prevValueRef = useRef<number>(0);
const renderCountRef = useRef<number>(0);

// forwardRef tipado
interface InputCustomProps {
  label: string;
  error?: string;
}

const InputCustom = React.forwardRef<HTMLInputElement, InputCustomProps>(
  ({ label, error, ...rest }, ref) => {
    return (
      <div>
        <label>{label}</label>
        <input ref={ref} {...rest} />
        {error && <span className="error">{error}</span>}
      </div>
    );
  }
);

InputCustom.displayName = "InputCustom";

// Uso del componente con ref
const MiFormulario = (): JSX.Element => {
  const emailRef = useRef<HTMLInputElement>(null);

  const focusEmail = (): void => {
    emailRef.current?.focus();
  };

  return (
    <div>
      <InputCustom ref={emailRef} label="Email" />
      <button onClick={focusEmail}>Focus Email</button>
    </div>
  );
};
```

### Tabla de tipos de elementos HTML para refs

| Elemento | Tipo TypeScript |
|---|---|
| `<input>` | `HTMLInputElement` |
| `<button>` | `HTMLButtonElement` |
| `<div>` | `HTMLDivElement` |
| `<form>` | `HTMLFormElement` |
| `<a>` | `HTMLAnchorElement` |
| `<img>` | `HTMLImageElement` |
| `<select>` | `HTMLSelectElement` |
| `<textarea>` | `HTMLTextAreaElement` |
| `<canvas>` | `HTMLCanvasElement` |
| `<video>` | `HTMLVideoElement` |

---

## Context tipado

```typescript
// 1. Definir el tipo del contexto
interface AuthContextType {
  usuario: Usuario | null;
  cargando: boolean;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
}

// 2. Crear el contexto con un valor por defecto o null
const AuthContext = createContext<AuthContextType | null>(null);

// 3. Crear un hook personalizado para consumir el contexto
const useAuth = (): AuthContextType => {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error("useAuth debe usarse dentro de un AuthProvider");
  }
  return context; // TypeScript sabe que no es null
};

// 4. Crear el Provider
const AuthProvider = ({ children }: { children: React.ReactNode }): JSX.Element => {
  const [usuario, setUsuario] = useState<Usuario | null>(null);
  const [cargando, setCargando] = useState(true);

  const login = async (email: string, password: string): Promise<void> => {
    setCargando(true);
    const res = await fetch("/api/login", {
      method: "POST",
      body: JSON.stringify({ email, password }),
    });
    const data: Usuario = await res.json();
    setUsuario(data);
    setCargando(false);
  };

  const logout = (): void => {
    setUsuario(null);
  };

  return (
    <AuthContext.Provider value={{ usuario, cargando, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
};

// 5. Usar el hook en un componente
const Navbar = (): JSX.Element => {
  const { usuario, logout } = useAuth(); // Completamente tipado

  return (
    <nav>
      {usuario ? (
        <>
          <span>{usuario.nombre}</span>
          <button onClick={logout}>Cerrar sesión</button>
        </>
      ) : (
        <a href="/login">Iniciar sesión</a>
      )}
    </nav>
  );
};
```

---

## Formularios tipados

### Con React Hook Form + Zod

```typescript
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

// 1. Definir el esquema de validación con Zod
const esquemaRegistro = z.object({
  nombre: z.string().min(2, "Mínimo 2 caracteres"),
  email: z.string().email("Email inválido"),
  edad: z.number().min(18, "Debes ser mayor de edad"),
  password: z.string().min(8, "Mínimo 8 caracteres"),
  confirmarPassword: z.string(),
}).refine((data) => data.password === data.confirmarPassword, {
  message: "Las contraseñas no coinciden",
  path: ["confirmarPassword"],
});

// 2. Inferir el tipo TypeScript desde Zod
type FormRegistro = z.infer<typeof esquemaRegistro>;

// 3. Usar en el componente
const Registro = (): JSX.Element => {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<FormRegistro>({
    resolver: zodResolver(esquemaRegistro),
  });

  const onSubmit = async (datos: FormRegistro): Promise<void> => {
    // datos está completamente tipado
    console.log(datos.nombre, datos.email);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register("nombre")} placeholder="Nombre" />
      {errors.nombre && <span>{errors.nombre.message}</span>}

      <input {...register("email")} placeholder="Email" />
      {errors.email && <span>{errors.email.message}</span>}

      <input {...register("edad", { valueAsNumber: true })} type="number" />
      {errors.edad && <span>{errors.edad.message}</span>}

      <input {...register("password")} type="password" />
      {errors.password && <span>{errors.password.message}</span>}

      <input {...register("confirmarPassword")} type="password" />
      {errors.confirmarPassword && <span>{errors.confirmarPassword.message}</span>}

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? "Registrando..." : "Registrar"}
      </button>
    </form>
  );
};
```

---

## Tipos útiles de React

```typescript
// Tipos que React exporta y deberías conocer
import type {
  ReactNode,           // Cualquier cosa renderizable
  ReactElement,        // Un elemento JSX específico
  JSX,                 // Namespace de JSX
  FC,                  // FunctionComponent (evitar)
  PropsWithChildren,   // Añade children a un tipo
  ComponentPropsWithoutRef,  // Props de un elemento HTML
  ComponentPropsWithRef,     // Props con ref
  CSSProperties,       // Para estilos inline
  Dispatch,            // Para useState setter
  SetStateAction,      // Para el argumento de setState
  ChangeEvent,         // Evento onChange
  FormEvent,           // Evento onSubmit
  MouseEvent,          // Evento onClick
  KeyboardEvent,       // Evento onKeyDown
  RefObject,           // Tipo de useRef
} from "react";

// Tipos derivados útiles
type SetState<T> = Dispatch<SetStateAction<T>>;
// Útil para props que reciben el setter de useState:
// interface Props { setNombre: SetState<string> }
```

---

## Patrones avanzados

### Componente polimórfico (as prop)

```typescript
// Componente que puede renderizarse como diferentes elementos HTML
type PolymorphicProps<E extends React.ElementType> = {
  as?: E;
  children: React.ReactNode;
} & Omit<React.ComponentPropsWithoutRef<E>, "as" | "children">;

const Box = <E extends React.ElementType = "div">({
  as,
  children,
  ...rest
}: PolymorphicProps<E>): JSX.Element => {
  const Component = as || "div";
  return <Component {...rest}>{children}</Component>;
};

// Uso: renderiza como diferentes elementos
// <Box>Div por defecto</Box>
// <Box as="section">Ahora es section</Box>
// <Box as="a" href="/about">Ahora es un link</Box>
// <Box as="button" onClick={handleClick}>Ahora es un button</Box>
```

### Hook con retorno de tupla tipada

```typescript
// Hook personalizado que retorna una tupla (como useState)
const useToggle = (valorInicial: boolean = false): [boolean, () => void] => {
  const [valor, setValor] = useState(valorInicial);
  const toggle = useCallback(() => setValor((prev) => !prev), []);
  return [valor, toggle];
};

// Uso
const [abierto, toggleAbierto] = useToggle(false);
```

---

## Ejercicios

### Ejercicio 1: Componente tipado

Crea un componente `Alert` con las siguientes props tipadas:
- `tipo`: "success" | "error" | "warning" | "info"
- `titulo`: string
- `mensaje`: string
- `onClose`: función opcional
- `acciones`: array opcional de `{ label: string; onClick: () => void }`

### Ejercicio 2: Hook tipado

Crea un hook `useFetch<T>(url: string)` que retorne `{ data: T | null, loading: boolean, error: string | null, refetch: () => void }`.

### Ejercicio 3: Context tipado

Crea un `ThemeContext` con `{ theme: "light" | "dark", toggleTheme: () => void }` con su Provider y hook personalizado.

### Ejercicio 4: Formulario tipado

Crea un formulario de contacto tipado con Zod + React Hook Form:
- nombre (requerido, mín 2 caracteres)
- email (requerido, formato email)
- asunto (enum: "consulta" | "soporte" | "otro")
- mensaje (requerido, mín 10 caracteres)

---

## FAQ

**¿Debo usar React.FC?**
No es necesario y muchos equipos lo evitan. Tipa las props directamente en el parámetro de la función.

**¿Cómo tipo un evento sin saber el tipo exacto?**
Pasa el cursor sobre el prop del evento en JSX: el IDE te mostrará el tipo correcto.

**¿Cómo tipo los datos de una API externa?**
Define la interface manualmente o usa herramientas como `quicktype.io` para generar tipos desde JSON. Para APIs con OpenAPI/Swagger, usa generadores como `openapi-typescript`.

**¿Cuándo necesito forwardRef?**
Cuando tu componente personalizado necesita exponer un ref al elemento DOM interno. Con React 19+, `ref` es una prop regular y `forwardRef` ya no es necesario.

---

## Errores comunes en entrevistas

| Error | Corrección |
|---|---|
| "useState no necesita tipo" | Necesita tipo explícito cuando el valor inicial es `null`, un array vacío, o un union type |
| "Los eventos en React se tipan como en el DOM" | React tiene sus **propios tipos** de eventos: `React.ChangeEvent`, `React.MouseEvent`, etc. |
| "useRef siempre necesita .current!" | Con elementos DOM, inicializa con `null` y verifica con `if (ref.current)` antes de usar |
| "Context no necesita tipado" | Sin tipado, los consumidores usan `any`. Siempre tipa el contexto y crea un hook personalizado |
| "React.FC es obligatorio" | `React.FC` es opcional y muchos equipos lo **evitan** por sus limitaciones con genéricos |

---

## Checklist de comprensión

- [ ] Puedo tipar componentes funcionales sin React.FC
- [ ] Sé crear interfaces de props con opcionales, callbacks y children
- [ ] Puedo extender props HTML nativas para componentes custom
- [ ] Tipo correctamente eventos: onChange, onClick, onSubmit, etc.
- [ ] Puedo tipar useState, useReducer, useEffect, useMemo y useCallback
- [ ] Sé usar useRef con elementos DOM y forwardRef
- [ ] Puedo crear un Context tipado con hook personalizado
- [ ] Conozco los tipos de React: ReactNode, ReactElement, CSSProperties, etc.

---

> **Anterior:** [05 - Tipos avanzados](./05-tipos-avanzados.md) | **Siguiente módulo:** [04 - React](../04-react/README.md)
