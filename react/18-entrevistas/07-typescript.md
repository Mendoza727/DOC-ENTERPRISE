# 03 - Entrevista: TypeScript

[<< Anterior: Next.js](./02-nextjs.md) | [Siguiente: Arquitectura y Patrones >>](./04-arquitectura-patrones.md)

---

## Explicacion Teorica

Las preguntas de **TypeScript** en entrevistas React evaluan la capacidad del candidato para escribir codigo tipado seguro, usar genericos, aprovechar utility types y aplicar patrones de tipado avanzados. TypeScript se ha convertido en requisito implicito en posiciones React profesionales, y los entrevistadores esperan que el candidato pueda tipar componentes, hooks, eventos y estado de forma precisa y eficiente.

Mas alla de la sintaxis, los entrevistadores evaluan el **pensamiento de tipos**: la capacidad de disenar tipos que sean seguros, mantenibles y que aprovechen la inferencia del compilador. Un candidato que entiende TypeScript profundamente puede disenar APIs de componentes que guian al usuario hacia el uso correcto.

---

## Cuando Estudiar Estos Temas

### Priorizar cuando:
- La posicion requiere TypeScript (mayoria de posiciones React modernas)
- El proyecto usa React con TypeScript estricto
- La entrevista incluye ejercicios de codigo en vivo

### Puede esperar si:
- La posicion no menciona TypeScript
- Es un rol orientado unicamente a JavaScript vanilla

---

## Ventajas y Desventajas de Dominar TS para Entrevistas

| Ventaja | Desventaja |
|---------|------------|
| Diferenciacion clara como candidato | Curva de aprendizaje pronunciada para tipos avanzados |
| Demuestra rigor profesional | Puede ralentizar ejercicios de live coding si no hay practica |
| Mejor diseno de APIs de componentes | Verbosidad puede asustar en ejemplos cortos |
| Detecta bugs antes de compilar | Tipos complejos pueden sobreingeniarse |

---

## Preguntas de Entrevista

### Nivel Junior

#### P1: Cual es la diferencia entre `type` e `interface`?

**Respuesta esperada:**

| Aspecto | `type` | `interface` |
|---------|--------|-------------|
| Union types | Si (`type A = B \| C`) | No |
| Intersection | Si (`type A = B & C`) | No (usa `extends`) |
| Extension | Intersection (`&`) | `extends` |
| Declaration merging | No | Si (se fusionan automaticamente) |
| Computed properties | Si | No |
| Uso con primitivos | Si (`type ID = string`) | No |

```typescript
// type - mas flexible, recomendado para props React
type ButtonProps = {
  variant: 'primary' | 'secondary'; // Union literal
  size?: 'sm' | 'md' | 'lg';
  onClick: () => void;
};

// interface - mejor para contratos y extension
interface Repository {
  findById(id: string): Promise<Entity>;
  findAll(): Promise<Entity[]>;
}

interface UserRepository extends Repository {
  findByEmail(email: string): Promise<User | null>;
}

// Declaration merging (solo interfaces)
interface Window {
  analytics: AnalyticsService; // Se fusiona con el Window global
}
```

**Convencion moderna:** Usar `type` para props de componentes y datos. Usar `interface` para contratos de servicios y cuando se necesita declaration merging.

**Error comun:** Decir que son "lo mismo" o no poder dar un caso donde uno es mejor que el otro.

#### P2: Como se tipan los eventos en React?

**Respuesta esperada:**

```typescript
// Cada evento tiene su tipo especifico
const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {
  console.log(e.currentTarget.name);
};

const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  console.log(e.target.value);
};

const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
  e.preventDefault();
};

const handleKeyDown = (e: React.KeyboardEvent<HTMLInputElement>) => {
  if (e.key === 'Enter') submit();
};

// Patron: tipado inline (TypeScript infiere)
<input onChange={(e) => setName(e.target.value)} />
// TS infiere que e es React.ChangeEvent<HTMLInputElement>
```

**Error comun:** Usar `any` para los eventos o no especificar el elemento HTML generico.

---

### Nivel Mid

#### P3: Explica los genericos en TypeScript y da un ejemplo con React

**Respuesta esperada:**

Los genericos son parametros de tipo que permiten crear codigo reutilizable que funciona con multiples tipos manteniendo la seguridad de tipos. Son como "variables para tipos".

```typescript
// Funcion generica
function getFirst<T>(arr: T[]): T | undefined {
  return arr[0];
}

const num = getFirst([1, 2, 3]);       // TypeScript infiere: number
const str = getFirst(['a', 'b']);       // TypeScript infiere: string

// Componente generico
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

// TypeScript valida que el value sea uno de los options
type Status = 'active' | 'inactive' | 'pending';
const statusOptions: { value: Status; label: string }[] = [
  { value: 'active', label: 'Activo' },
  { value: 'inactive', label: 'Inactivo' },
  { value: 'pending', label: 'Pendiente' },
];

<Select<Status>
  options={statusOptions}
  value="active"
  onChange={(status) => { /* status es de tipo Status */ }}
/>

// Hook generico
function useLocalStorage<T>(key: string, defaultValue: T): [T, (value: T) => void] {
  const [value, setValue] = useState<T>(() => {
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : defaultValue;
  });

  const setAndStore = useCallback((newValue: T) => {
    setValue(newValue);
    localStorage.setItem(key, JSON.stringify(newValue));
  }, [key]);

  return [value, setAndStore];
}
```

**Error comun:** No poder crear un componente o hook generico en vivo.

#### P4: Que son los utility types y cuales usas mas frecuentemente?

**Respuesta esperada:**

Los utility types son tipos predefinidos que transforman otros tipos. Los mas usados en React:

```typescript
type User = {
  id: string;
  name: string;
  email: string;
  role: 'admin' | 'user';
  createdAt: Date;
};

// Partial<T> - todas las propiedades opcionales
type UserUpdate = Partial<User>;
// { id?: string; name?: string; email?: string; ... }

// Required<T> - todas las propiedades requeridas
type CompleteUser = Required<User>;

// Pick<T, K> - seleccionar propiedades
type UserPreview = Pick<User, 'id' | 'name'>;
// { id: string; name: string }

// Omit<T, K> - excluir propiedades
type CreateUser = Omit<User, 'id' | 'createdAt'>;
// { name: string; email: string; role: 'admin' | 'user' }

// Record<K, V> - mapeo de claves a valores
type UserMap = Record<string, User>;
// { [key: string]: User }

// Readonly<T> - propiedades de solo lectura
type ImmutableUser = Readonly<User>;

// Extract / Exclude - para union types
type AdminRole = Extract<User['role'], 'admin'>; // 'admin'
type NonAdminRole = Exclude<User['role'], 'admin'>; // 'user'

// ReturnType<T> - tipo de retorno de una funcion
type FetchResult = ReturnType<typeof fetchUser>; // Promise<User>

// Uso real en React: props derivadas
type UserFormProps = {
  user: Partial<User>;                    // Todos los campos opcionales
  onSave: (data: Omit<User, 'id'>) => void; // Sin id
  readOnly?: boolean;
};
```

**Error comun:** Solo conocer Partial y Pick, sin poder explicar Record, Extract o ReturnType.

#### P5: Que son los type guards y como se usan?

**Respuesta esperada:**

Los type guards son expresiones que refinan el tipo de una variable en un bloque de codigo, permitiendo que TypeScript sepa el tipo exacto en ese contexto.

```typescript
// typeof guard
function processValue(value: string | number) {
  if (typeof value === 'string') {
    return value.toUpperCase(); // TS sabe que es string
  }
  return value.toFixed(2); // TS sabe que es number
}

// instanceof guard
function handleError(error: unknown) {
  if (error instanceof Error) {
    console.log(error.message); // TS sabe que es Error
  }
}

// in operator guard
type Dog = { bark: () => void; breed: string };
type Cat = { meow: () => void; indoor: boolean };

function makeSound(animal: Dog | Cat) {
  if ('bark' in animal) {
    animal.bark(); // TS sabe que es Dog
  } else {
    animal.meow(); // TS sabe que es Cat
  }
}

// Custom type guard (type predicate)
function isUser(value: unknown): value is User {
  return (
    typeof value === 'object' &&
    value !== null &&
    'id' in value &&
    'name' in value &&
    'email' in value
  );
}

// Uso con API responses
async function fetchData(): Promise<User | ApiError> {
  const response = await fetch('/api/user');
  const data = await response.json();

  if (isUser(data)) {
    return data; // Tipo: User
  }
  return { code: 'INVALID_RESPONSE', message: 'Datos invalidos' };
}

// Discriminated union guard
type Result<T> =
  | { success: true; data: T }
  | { success: false; error: string };

function handleResult<T>(result: Result<T>) {
  if (result.success) {
    console.log(result.data); // TS sabe que data existe
  } else {
    console.log(result.error); // TS sabe que error existe
  }
}
```

**Error comun:** No conocer los custom type guards con `value is Type`.

---

### Nivel Senior

#### P6: Como crearias tipos condicionales y mapped types para un sistema de formularios?

**Respuesta esperada:**

```typescript
// Mapped type: crear tipo de errores a partir del tipo del formulario
type FormErrors<T> = {
  [K in keyof T]?: string;
};

// Conditional type: diferentes validadores segun el tipo del campo
type Validator<T> = T extends string
  ? (value: string) => string | null
  : T extends number
  ? (value: number) => string | null
  : T extends boolean
  ? (value: boolean) => string | null
  : never;

// Uso practico
type LoginForm = {
  email: string;
  password: string;
  rememberMe: boolean;
};

type LoginErrors = FormErrors<LoginForm>;
// { email?: string; password?: string; rememberMe?: string }

type LoginValidators = {
  [K in keyof LoginForm]: Validator<LoginForm[K]>;
};
// {
//   email: (value: string) => string | null;
//   password: (value: string) => string | null;
//   rememberMe: (value: boolean) => string | null;
// }

// Template literal types
type EventName<T extends string> = `on${Capitalize<T>}`;
type ClickEvent = EventName<'click'>; // 'onClick'
type ChangeEvent = EventName<'change'>; // 'onChange'

// Uso real: API tipada
type ApiEndpoints = {
  '/users': { GET: User[]; POST: CreateUser };
  '/users/:id': { GET: User; PUT: UpdateUser; DELETE: void };
  '/products': { GET: Product[]; POST: CreateProduct };
};

type ApiResponse<
  Path extends keyof ApiEndpoints,
  Method extends keyof ApiEndpoints[Path]
> = ApiEndpoints[Path][Method];

// TypeScript valida automaticamente
type UsersGet = ApiResponse<'/users', 'GET'>; // User[]
type UserPost = ApiResponse<'/users', 'POST'>; // CreateUser
```

**Error comun:** No poder escribir un mapped type o conditional type sin ayuda.

#### P7: Explica `satisfies` y `as const` y cuando usarlos

**Respuesta esperada:**

```typescript
// as const - convierte valores en tipos literales inmutables
const ROUTES = {
  home: '/',
  about: '/about',
  contact: '/contact',
} as const;

type Route = typeof ROUTES[keyof typeof ROUTES];
// '/' | '/about' | '/contact' (no string)

const STATUS_CODES = [200, 404, 500] as const;
type StatusCode = typeof STATUS_CODES[number]; // 200 | 404 | 500

// satisfies - valida tipo SIN perder inferencia
type Theme = {
  colors: Record<string, string>;
  spacing: Record<string, number>;
};

// Con satisfies: TypeScript valida la estructura Y mantiene los tipos literales
const theme = {
  colors: {
    primary: '#3B82F6',
    secondary: '#10B981',
    danger: '#EF4444',
  },
  spacing: {
    sm: 4,
    md: 8,
    lg: 16,
  },
} satisfies Theme;

// theme.colors.primary es tipo string (inferido)
// Pero TypeScript validó que cumple con Theme

// Sin satisfies (usando : Theme) perderiamos la inferencia:
const theme2: Theme = { colors: { primary: '#3B82F6' }, spacing: { sm: 4 } };
// theme2.colors.primary -> TS no sabe que 'primary' existe, solo sabe Record<string, string>

// Ejemplo React: configuracion tipada
type RouteConfig = {
  path: string;
  component: React.ComponentType;
  auth?: boolean;
};

const routes = [
  { path: '/', component: HomePage },
  { path: '/dashboard', component: DashboardPage, auth: true },
  { path: '/login', component: LoginPage, auth: false },
] satisfies RouteConfig[];
// TypeScript valida la estructura y mantiene los tipos literales de cada ruta
```

**Error comun:** No saber la diferencia entre `satisfies` y la anotacion de tipo directa (`:Type`).

---

## Diagrama: Sistema de Tipos en React

```mermaid
graph TD
    A[TypeScript en React] --> B[Tipos basicos]
    A --> C[Tipos avanzados]
    A --> D[Tipos especificos React]
    B --> E[type / interface]
    B --> F[Union / Intersection]
    B --> G[Literales / Enums]
    C --> H[Genericos]
    C --> I[Utility Types]
    C --> J[Conditional Types]
    C --> K[Mapped Types]
    D --> L[React.ReactNode]
    D --> M[React.MouseEvent]
    D --> N[ComponentProps]
    D --> O[PropsWithChildren]
```

```mermaid
graph LR
    subgraph "Nivel Junior"
        A[type vs interface]
        B[Eventos tipados]
        C[Props basicas]
    end
    subgraph "Nivel Mid"
        D[Genericos]
        E[Utility Types]
        F[Type Guards]
    end
    subgraph "Nivel Senior"
        G[Conditional Types]
        H[Mapped Types]
        I[satisfies / as const]
    end
    A --> D --> G
```

---

## Tabla de Referencia: Tipos React Comunes

| Tipo | Uso | Ejemplo |
|------|-----|---------|
| `React.ReactNode` | Cualquier contenido renderizable | `children: React.ReactNode` |
| `React.ReactElement` | Solo elementos JSX | `icon: React.ReactElement` |
| `React.ComponentType<P>` | Componente como prop | `as: React.ComponentType<P>` |
| `React.ComponentPropsWithoutRef<'div'>` | Props HTML nativas | Extender componentes |
| `React.ComponentPropsWithRef<'input'>` | Props HTML con ref | forwardRef components |
| `React.MouseEvent<HTMLButtonElement>` | Evento click | `onClick` handler |
| `React.ChangeEvent<HTMLInputElement>` | Evento change | `onChange` handler |
| `React.FormEvent<HTMLFormElement>` | Evento submit | `onSubmit` handler |
| `React.CSSProperties` | Estilos inline | `style: React.CSSProperties` |
| `React.Ref<HTMLInputElement>` | Referencia | `ref` prop |

---

## Errores Comunes en Entrevistas

1. **Usar `any` como solucion a problemas de tipos** - Demuestra falta de conocimiento
2. **No saber cuando usar genericos** - Es la pregunta mas comun de nivel mid
3. **Confundir type guards con type assertions** - `as Type` no es un guard, es una asercion
4. **No conocer `satisfies`** - Es relativamente nuevo pero muy preguntado
5. **No poder tipar un custom hook** - Demuestra falta de practica con React + TS

---

## Buenas Practicas para Responder

1. **Escribe tipos primero** - En live coding, define los tipos antes del componente
2. **Explica tu razonamiento** - "Uso Pick aqui porque solo necesito estas 3 propiedades"
3. **Menciona inferencia** - "TypeScript puede inferir esto, no necesito anotacion explicita"
4. **Muestra alternativas** - "Podria usar interface aqui, pero prefiero type porque..."
5. **Habla de DX** - "Este tipo mejora el autocompletado para quien use el componente"

---

## Checklist Pre-Entrevista TypeScript

- [ ] Puedo explicar type vs interface con ejemplos concretos
- [ ] Se tipar eventos React (click, change, submit, keyboard)
- [ ] Puedo crear componentes y hooks genericos
- [ ] Conozco al menos 6 utility types y cuando usarlos
- [ ] Entiendo type guards incluyendo custom predicates
- [ ] Puedo explicar discriminated unions con un ejemplo React
- [ ] Se que es `satisfies` y cuando usarlo vs anotacion directa
- [ ] Puedo escribir mapped types y conditional types basicos
- [ ] Entiendo `as const` y sus beneficios para configuracion
- [ ] Puedo tipar un contexto React completo con hook helper

---

## Enlaces Oficiales

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/)
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)
- [TypeScript Playground](https://www.typescriptlang.org/play)
- [Total TypeScript](https://www.totaltypescript.com/)
- [Matt Pocock - TypeScript Tips](https://www.totaltypescript.com/tips)

---

[<< Anterior: Next.js](./02-nextjs.md) | [Siguiente: Arquitectura y Patrones >>](./04-arquitectura-patrones.md)
