# 02 - Renderizado Condicional

## Introducción

El renderizado condicional en React permite mostrar u ocultar elementos del DOM según el estado de la aplicación. A diferencia de frameworks con directivas (`v-if`, `*ngIf`), React usa expresiones nativas de JavaScript para controlar qué se renderiza.

---

## Estrategias de Renderizado Condicional

### 1. Operador AND (`&&`)

Renderiza un elemento **solo si** la condición es verdadera.

```tsx
interface NotificationBadgeProps {
  count: number;
  showLabel?: boolean;
}

const NotificationBadge = ({ count, showLabel = true }: NotificationBadgeProps) => {
  return (
    <div className="notification">
      {count > 0 && <span className="badge">{count}</span>}
      {showLabel && <span className="label">Notificaciones</span>}
    </div>
  );
};
```

#### Trampa del `&&` con valores numéricos

```tsx
// MAL - si count es 0, renderiza "0" en pantalla
const Badge = ({ count }: { count: number }) => (
  <div>
    {count && <span>{count} items</span>}  {/* Renderiza "0" cuando count === 0 */}
  </div>
);

// BIEN - convertir a booleano explícitamente
const Badge = ({ count }: { count: number }) => (
  <div>
    {count > 0 && <span>{count} items</span>}
  </div>
);

// También válido
const Badge = ({ count }: { count: number }) => (
  <div>
    {!!count && <span>{count} items</span>}
  </div>
);
```

| Valor | `value && <X/>` muestra | `value > 0 && <X/>` muestra |
|-------|------------------------|-----------------------------|
| `0` | `"0"` (bug) | Nada |
| `""` | Nada | Nada |
| `null` | Nada | Nada |
| `undefined` | Nada | Nada |
| `false` | Nada | Nada |
| `5` | `<X/>` | `<X/>` |

---

### 2. Operador Ternario (`? :`)

Renderiza **uno u otro** elemento según la condición.

```tsx
interface AuthStatusProps {
  isAuthenticated: boolean;
  userName?: string;
}

const AuthStatus = ({ isAuthenticated, userName }: AuthStatusProps) => {
  return (
    <div className="auth-status">
      {isAuthenticated ? (
        <div className="user-menu">
          <span>Bienvenido, {userName}</span>
          <button>Cerrar Sesión</button>
        </div>
      ) : (
        <div className="auth-buttons">
          <button>Iniciar Sesión</button>
          <button>Registrarse</button>
        </div>
      )}
    </div>
  );
};
```

#### Ternarios Anidados (Evitar)

```tsx
// MAL - Ternarios anidados difíciles de leer
const StatusBadge = ({ status }: { status: string }) => (
  <span>
    {status === "active"
      ? "Activo"
      : status === "pending"
        ? "Pendiente"
        : status === "inactive"
          ? "Inactivo"
          : "Desconocido"}
  </span>
);

// BIEN - Usar un mapa o función auxiliar
const statusLabels: Record<string, string> = {
  active: "Activo",
  pending: "Pendiente",
  inactive: "Inactivo",
};

const StatusBadge = ({ status }: { status: string }) => (
  <span>{statusLabels[status] ?? "Desconocido"}</span>
);
```

---

### 3. Early Return

Retornar tempranamente del componente para manejar estados especiales.

```tsx
interface UserProfileProps {
  user: User | null;
  loading: boolean;
  error: string | null;
}

const UserProfile = ({ user, loading, error }: UserProfileProps) => {
  if (loading) {
    return <Skeleton variant="profile" />;
  }

  if (error) {
    return (
      <div className="error-container">
        <p>Error al cargar el perfil: {error}</p>
        <button onClick={() => window.location.reload()}>Reintentar</button>
      </div>
    );
  }

  if (!user) {
    return <p>Usuario no encontrado</p>;
  }

  // Renderizado principal - solo se alcanza si hay datos válidos
  return (
    <div className="user-profile">
      <h1>{user.nombre}</h1>
      <p>{user.email}</p>
      <p>Miembro desde: {user.fechaRegistro}</p>
    </div>
  );
};
```

---

### 4. Renderizado con Switch/Map

Para múltiples variantes, usa un objeto mapa o un switch.

```tsx
type AlertType = "success" | "warning" | "error" | "info";

interface AlertProps {
  type: AlertType;
  message: string;
  onClose?: () => void;
}

// Patrón con objeto mapa
const alertIcons: Record<AlertType, string> = {
  success: "check-circle",
  warning: "alert-triangle",
  error: "x-circle",
  info: "info",
};

const alertColors: Record<AlertType, string> = {
  success: "bg-green-100 text-green-800",
  warning: "bg-yellow-100 text-yellow-800",
  error: "bg-red-100 text-red-800",
  info: "bg-blue-100 text-blue-800",
};

const Alert = ({ type, message, onClose }: AlertProps) => {
  return (
    <div className={`alert ${alertColors[type]}`} role="alert">
      <Icon name={alertIcons[type]} />
      <span>{message}</span>
      {onClose && (
        <button onClick={onClose} aria-label="Cerrar alerta">
          <Icon name="x" />
        </button>
      )}
    </div>
  );
};
```

#### Patrón con Componentes Mapeados

```tsx
type Step = "info" | "payment" | "confirmation" | "success";

interface StepComponents {
  [key: string]: React.ComponentType<{ onNext: () => void }>;
}

const stepComponents: StepComponents = {
  info: InfoStep,
  payment: PaymentStep,
  confirmation: ConfirmationStep,
  success: SuccessStep,
};

const Wizard = () => {
  const [currentStep, setCurrentStep] = useState<Step>("info");

  const StepComponent = stepComponents[currentStep];

  if (!StepComponent) {
    return <p>Paso no encontrado</p>;
  }

  return (
    <div className="wizard">
      <StepIndicator current={currentStep} />
      <StepComponent onNext={() => goToNext(currentStep, setCurrentStep)} />
    </div>
  );
};
```

---

## Renderizado de Listas

### `.map()` para Renderizar Arrays

```tsx
interface Product {
  id: string;
  nombre: string;
  precio: number;
  categoria: string;
  enStock: boolean;
}

interface ProductListProps {
  products: Product[];
  onAddToCart: (productId: string) => void;
}

const ProductList = ({ products, onAddToCart }: ProductListProps) => {
  if (products.length === 0) {
    return (
      <div className="empty-state">
        <p>No se encontraron productos</p>
      </div>
    );
  }

  return (
    <div className="product-grid">
      {products.map((product) => (
        <ProductCard
          key={product.id}
          product={product}
          onAddToCart={() => onAddToCart(product.id)}
        />
      ))}
    </div>
  );
};
```

### Filtrar y Mapear

```tsx
const ProductList = ({ products, categoria }: ProductListProps & { categoria: string }) => {
  const filteredProducts = products
    .filter((p) => p.categoria === categoria)
    .filter((p) => p.enStock);

  return (
    <div className="product-grid">
      {filteredProducts.length > 0 ? (
        filteredProducts.map((product) => (
          <ProductCard key={product.id} product={product} />
        ))
      ) : (
        <p>No hay productos disponibles en esta categoría</p>
      )}
    </div>
  );
};
```

---

## La Prop `key`: Por Qué es Crítica

La prop `key` ayuda a React a identificar qué elementos han cambiado, se han agregado o eliminado en una lista. Es fundamental para el rendimiento y la correcta reconciliación del Virtual DOM.

### Reglas de Key

```mermaid
graph TD
    A["¿Tiene un ID único?"] -->|Sí| B["Usar el ID como key"]
    A -->|No| C["¿Es un dato estable?"]
    C -->|Sí| D["Combinar campos únicos"]
    C -->|No| E["¿La lista es estática?"]
    E -->|Sí| F["Usar index como último recurso"]
    E -->|No| G["Generar UUID al crear el dato"]
```

### Uso Correcto de Key

```tsx
// BIEN - ID único y estable
{users.map((user) => (
  <UserCard key={user.id} user={user} />
))}

// BIEN - Combinación de campos únicos
{transactions.map((tx) => (
  <TransactionRow key={`${tx.accountId}-${tx.timestamp}`} transaction={tx} />
))}

// MAL - Índice como key (problemas al reordenar/filtrar)
{users.map((user, index) => (
  <UserCard key={index} user={user} />  // No hacer esto si la lista cambia
))}

// MAL - Key no única
{users.map((user) => (
  <UserCard key={user.nombre} user={user} />  // Nombres pueden repetirse
))}

// MAL - Key generada en cada render
{users.map((user) => (
  <UserCard key={Math.random()} user={user} />  // NUNCA hacer esto
))}
```

### Problemas del Índice como Key

| Escenario | Index como key | ID como key |
|-----------|---------------|-------------|
| Lista estática | OK | OK |
| Agregar al final | OK | OK |
| Agregar al inicio | Bug visual | OK |
| Reordenar | Bug visual | OK |
| Filtrar | Bug visual | OK |
| Items con estado | Bug de estado | OK |

### Demostración del Bug con Index

```tsx
// Este componente tiene estado interno
const TodoItem = ({ todo }: { todo: Todo }) => {
  const [isEditing, setIsEditing] = useState(false);
  // Si usas index como key y agregas un item al inicio,
  // el estado de "isEditing" se queda en el índice anterior,
  // no en el item correcto.
  return (
    <div>
      {isEditing ? (
        <input defaultValue={todo.text} />
      ) : (
        <span onClick={() => setIsEditing(true)}>{todo.text}</span>
      )}
    </div>
  );
};

// MAL
{todos.map((todo, i) => <TodoItem key={i} todo={todo} />)}

// BIEN
{todos.map((todo) => <TodoItem key={todo.id} todo={todo} />)}
```

---

## React Fragments

Cuando necesitas retornar múltiples elementos sin un wrapper DOM adicional.

```tsx
// Fragment largo
import { Fragment } from "react";

const UserInfo = ({ user }: { user: User }) => (
  <Fragment>
    <dt>{user.nombre}</dt>
    <dd>{user.email}</dd>
  </Fragment>
);

// Fragment corto (no acepta props)
const UserInfo = ({ user }: { user: User }) => (
  <>
    <dt>{user.nombre}</dt>
    <dd>{user.email}</dd>
  </>
);

// Fragment con key (necesario en listas)
const UserList = ({ users }: { users: User[] }) => (
  <dl>
    {users.map((user) => (
      <Fragment key={user.id}>
        <dt>{user.nombre}</dt>
        <dd>{user.email}</dd>
      </Fragment>
    ))}
  </dl>
);
```

---

## Patrón: Componente de Estado de Carga

```tsx
interface AsyncStateProps<T> {
  data: T | null;
  loading: boolean;
  error: string | null;
  loadingComponent?: React.ReactNode;
  errorComponent?: (error: string) => React.ReactNode;
  emptyComponent?: React.ReactNode;
  children: (data: T) => React.ReactNode;
  isEmpty?: (data: T) => boolean;
}

function AsyncState<T>({
  data,
  loading,
  error,
  loadingComponent = <p>Cargando...</p>,
  errorComponent = (err) => <p>Error: {err}</p>,
  emptyComponent = <p>Sin datos</p>,
  children,
  isEmpty = () => false,
}: AsyncStateProps<T>) {
  if (loading) return <>{loadingComponent}</>;
  if (error) return <>{errorComponent(error)}</>;
  if (!data || isEmpty(data)) return <>{emptyComponent}</>;
  return <>{children(data)}</>;
}

// Uso
<AsyncState
  data={users}
  loading={isLoading}
  error={errorMessage}
  isEmpty={(data) => data.length === 0}
  loadingComponent={<UserListSkeleton />}
>
  {(users) => (
    <ul>
      {users.map((u) => <li key={u.id}>{u.nombre}</li>)}
    </ul>
  )}
</AsyncState>
```

---

## Tabla Resumen de Estrategias

| Estrategia | Caso de Uso | Legibilidad | Ejemplo |
|------------|-------------|-------------|---------|
| `&&` | Mostrar/ocultar un solo elemento | Alta | `{show && <X/>}` |
| Ternario | Alternar entre dos elementos | Media | `{a ? <X/> : <Y/>}` |
| Early return | Estados de carga/error | Alta | `if (loading) return <S/>` |
| Objeto mapa | Múltiples variantes | Alta | `map[key]` |
| Switch | Lógica compleja | Media | `switch(state)` |

---

## Ejercicios Prácticos

### Ejercicio 1: Componente de Permisos
Crea un componente `<Can permission="admin">` que solo renderice sus children si el usuario actual tiene el permiso indicado.

### Ejercicio 2: Stepper Multi-Paso
Implementa un componente `<MultiStepForm>` que muestre diferentes formularios según el paso actual, usando un objeto mapa de componentes.

### Ejercicio 3: Lista Filtrable
Crea una lista de productos con filtros por categoría, rango de precio y disponibilidad. Muestra un estado vacío cuando no hay resultados.

### Ejercicio 4: Tabla con Ordenamiento
Renderiza una tabla de datos que se pueda ordenar por columna. Asegúrate de usar keys correctas cuando los datos se reordenen.

---

## Errores Comunes en Entrevistas

1. **No saber explicar por qué `{0 && <X/>}` renderiza "0"** - Porque `0` es falsy pero no es `false`, `null` ni `undefined`.
2. **Usar index como key siempre** - Solo es seguro en listas estáticas que no se reordenan.
3. **No conocer `React.Fragment`** - Especialmente `<Fragment key={id}>` para listas.
4. **Ternarios anidados** - Demuestran falta de conocimiento de patrones más limpios.

---

## FAQ

**¿Por qué no usar `display: none` en CSS?**
Porque el componente sigue montado en el DOM, ejecutando efectos y consumiendo memoria. Con renderizado condicional, el componente se desmonta completamente.

**¿Qué pasa si no pongo key?**
React muestra un warning en consola y usa el índice internamente como fallback, lo cual puede causar bugs de estado.

**¿Las keys deben ser globalmente únicas?**
No, solo deben ser únicas entre hermanos (siblings) en la misma lista.

---

## Recursos

- [React Docs - Conditional Rendering](https://react.dev/learn/conditional-rendering)
- [React Docs - Rendering Lists](https://react.dev/learn/rendering-lists)
- [Kent C. Dodds - Key Prop](https://kentcdodds.com/blog/understanding-reacts-key-prop)
