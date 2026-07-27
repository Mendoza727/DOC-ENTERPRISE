# 02 - Atomic Design

## Introducción

Atomic Design es una metodología creada por Brad Frost que organiza los componentes de UI en cinco niveles jerárquicos: atoms, molecules, organisms, templates y pages. Es especialmente útil para Design Systems y librerías de componentes.

---

## Los cinco niveles

```mermaid
graph LR
    A[Atoms] --> M[Molecules]
    M --> O[Organisms]
    O --> T[Templates]
    T --> P[Pages]

    style A fill:#3498db,color:#fff
    style M fill:#2ecc71,color:#fff
    style O fill:#f39c12,color:#fff
    style T fill:#e74c3c,color:#fff
    style P fill:#9b59b6,color:#fff
```

| Nivel | Descripción | Ejemplos |
|-------|-------------|----------|
| **Atoms** | Elementos UI más pequeños e indivisibles | Button, Input, Label, Icon, Badge |
| **Molecules** | Grupos de atoms que funcionan juntos | SearchBar (Input + Button), FormField (Label + Input + Error) |
| **Organisms** | Secciones complejas compuestas por molecules y atoms | Header (Logo + Nav + SearchBar), ProductCard |
| **Templates** | Layouts que definen la estructura de la página | DashboardTemplate, AuthTemplate |
| **Pages** | Templates con datos reales | HomePage, ProductListPage |

---

## Estructura de carpetas

```
src/
├── components/
│   ├── atoms/
│   │   ├── Button/
│   │   │   ├── Button.tsx
│   │   │   ├── Button.test.tsx
│   │   │   ├── Button.stories.tsx
│   │   │   └── index.ts
│   │   ├── Input/
│   │   ├── Label/
│   │   ├── Badge/
│   │   ├── Icon/
│   │   ├── Spinner/
│   │   ├── Avatar/
│   │   └── index.ts
│   ├── molecules/
│   │   ├── FormField/
│   │   ├── SearchBar/
│   │   ├── NavLink/
│   │   ├── UserInfo/
│   │   ├── AlertMessage/
│   │   └── index.ts
│   ├── organisms/
│   │   ├── Header/
│   │   ├── Footer/
│   │   ├── Sidebar/
│   │   ├── ProductCard/
│   │   ├── LoginForm/
│   │   ├── DataTable/
│   │   └── index.ts
│   ├── templates/
│   │   ├── MainTemplate/
│   │   ├── AuthTemplate/
│   │   ├── DashboardTemplate/
│   │   └── index.ts
│   └── pages/
│       ├── HomePage/
│       ├── LoginPage/
│       ├── DashboardPage/
│       └── index.ts
```

---

## Atoms

Los bloques de construcción más básicos. No dependen de otros componentes del sistema.

```typescript
// components/atoms/Button/Button.tsx
import { type ButtonHTMLAttributes, forwardRef } from "react";
import { cva, type VariantProps } from "class-variance-authority";
import { cn } from "@/shared/utils/cn";

const buttonVariants = cva(
  "inline-flex items-center justify-center rounded-md font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 disabled:pointer-events-none disabled:opacity-50",
  {
    variants: {
      variant: {
        primary: "bg-blue-600 text-white hover:bg-blue-700",
        secondary: "bg-gray-200 text-gray-900 hover:bg-gray-300",
        destructive: "bg-red-600 text-white hover:bg-red-700",
        ghost: "hover:bg-gray-100",
        link: "text-blue-600 underline-offset-4 hover:underline",
      },
      size: {
        sm: "h-8 px-3 text-sm",
        md: "h-10 px-4 text-sm",
        lg: "h-12 px-6 text-base",
        icon: "h-10 w-10",
      },
    },
    defaultVariants: {
      variant: "primary",
      size: "md",
    },
  }
);

type ButtonProps = ButtonHTMLAttributes<HTMLButtonElement> &
  VariantProps<typeof buttonVariants> & {
    isLoading?: boolean;
  };

const Button = forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, size, isLoading, children, disabled, ...props }, ref) => {
    return (
      <button
        ref={ref}
        className={cn(buttonVariants({ variant, size }), className)}
        disabled={disabled || isLoading}
        {...props}
      >
        {isLoading ? <Spinner className="mr-2 h-4 w-4" /> : null}
        {children}
      </button>
    );
  }
);

Button.displayName = "Button";
export { Button, buttonVariants };
export type { ButtonProps };
```

```typescript
// components/atoms/Input/Input.tsx
import { type InputHTMLAttributes, forwardRef } from "react";
import { cn } from "@/shared/utils/cn";

interface InputProps extends InputHTMLAttributes<HTMLInputElement> {
  error?: boolean;
}

const Input = forwardRef<HTMLInputElement, InputProps>(
  ({ className, error, ...props }, ref) => {
    return (
      <input
        ref={ref}
        className={cn(
          "flex h-10 w-full rounded-md border bg-white px-3 py-2 text-sm",
          "placeholder:text-gray-400",
          "focus:outline-none focus:ring-2 focus:ring-blue-500",
          "disabled:cursor-not-allowed disabled:opacity-50",
          error ? "border-red-500 focus:ring-red-500" : "border-gray-300",
          className
        )}
        {...props}
      />
    );
  }
);

Input.displayName = "Input";
export { Input };
export type { InputProps };
```

---

## Molecules

Combinaciones de atoms que forman una unidad funcional.

```typescript
// components/molecules/FormField/FormField.tsx
import { Label } from "@/components/atoms/Label";
import { Input, type InputProps } from "@/components/atoms/Input";

interface FormFieldProps extends InputProps {
  label: string;
  error?: string;
  helperText?: string;
}

export function FormField({
  label,
  error,
  helperText,
  id,
  ...inputProps
}: FormFieldProps) {
  const fieldId = id || label.toLowerCase().replace(/\s/g, "-");

  return (
    <div className="space-y-1">
      <Label htmlFor={fieldId}>{label}</Label>
      <Input id={fieldId} error={!!error} aria-describedby={error ? `${fieldId}-error` : undefined} {...inputProps} />
      {error && (
        <p id={`${fieldId}-error`} className="text-sm text-red-600" role="alert">
          {error}
        </p>
      )}
      {helperText && !error && (
        <p className="text-sm text-gray-500">{helperText}</p>
      )}
    </div>
  );
}
```

```typescript
// components/molecules/SearchBar/SearchBar.tsx
import { useState } from "react";
import { Input } from "@/components/atoms/Input";
import { Button } from "@/components/atoms/Button";
import { Icon } from "@/components/atoms/Icon";

interface SearchBarProps {
  onSearch: (query: string) => void;
  placeholder?: string;
  isLoading?: boolean;
}

export function SearchBar({
  onSearch,
  placeholder = "Buscar...",
  isLoading,
}: SearchBarProps) {
  const [query, setQuery] = useState("");

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    onSearch(query.trim());
  };

  return (
    <form onSubmit={handleSubmit} className="flex gap-2">
      <Input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder={placeholder}
        className="flex-1"
      />
      <Button type="submit" isLoading={isLoading} size="icon">
        <Icon name="search" size={18} />
      </Button>
    </form>
  );
}
```

---

## Organisms

Secciones completas de la UI compuestas por molecules y atoms.

```typescript
// components/organisms/Header/Header.tsx
import { Avatar } from "@/components/atoms/Avatar";
import { Button } from "@/components/atoms/Button";
import { SearchBar } from "@/components/molecules/SearchBar";
import { NavLink } from "@/components/molecules/NavLink";

interface HeaderProps {
  user?: { name: string; avatarUrl: string } | null;
  onSearch: (query: string) => void;
  onLogout: () => void;
}

export function Header({ user, onSearch, onLogout }: HeaderProps) {
  return (
    <header className="flex items-center justify-between px-6 py-4 border-b bg-white">
      <div className="flex items-center gap-8">
        <h1 className="text-xl font-bold text-blue-600">MiApp</h1>
        <nav className="hidden md:flex gap-4">
          <NavLink href="/">Inicio</NavLink>
          <NavLink href="/products">Productos</NavLink>
          <NavLink href="/about">Acerca de</NavLink>
        </nav>
      </div>

      <div className="flex items-center gap-4">
        <SearchBar onSearch={onSearch} />
        {user ? (
          <div className="flex items-center gap-3">
            <Avatar src={user.avatarUrl} alt={user.name} />
            <span className="text-sm font-medium">{user.name}</span>
            <Button variant="ghost" size="sm" onClick={onLogout}>
              Salir
            </Button>
          </div>
        ) : (
          <Button variant="primary" size="sm">
            Iniciar sesión
          </Button>
        )}
      </div>
    </header>
  );
}
```

```typescript
// components/organisms/LoginForm/LoginForm.tsx
import { useState } from "react";
import { Button } from "@/components/atoms/Button";
import { FormField } from "@/components/molecules/FormField";
import { AlertMessage } from "@/components/molecules/AlertMessage";

interface LoginFormProps {
  onSubmit: (email: string, password: string) => Promise<void>;
  error?: string;
}

export function LoginForm({ onSubmit, error }: LoginFormProps) {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [isSubmitting, setIsSubmitting] = useState(false);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setIsSubmitting(true);
    try {
      await onSubmit(email, password);
    } finally {
      setIsSubmitting(false);
    }
  };

  return (
    <form onSubmit={handleSubmit} className="space-y-4 w-full max-w-sm">
      <h2 className="text-2xl font-bold text-center">Iniciar sesión</h2>

      {error && <AlertMessage type="error" message={error} />}

      <FormField
        label="Email"
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        required
        placeholder="tu@email.com"
      />
      <FormField
        label="Contraseña"
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        required
        placeholder="Tu contraseña"
      />
      <Button type="submit" className="w-full" isLoading={isSubmitting}>
        Iniciar sesión
      </Button>
    </form>
  );
}
```

---

## Templates

Definen la estructura layout de una página sin datos reales.

```typescript
// components/templates/DashboardTemplate/DashboardTemplate.tsx
import { Header } from "@/components/organisms/Header";
import { Sidebar } from "@/components/organisms/Sidebar";

interface DashboardTemplateProps {
  children: React.ReactNode;
  sidebar?: React.ReactNode;
  header?: React.ReactNode;
}

export function DashboardTemplate({
  children,
  sidebar,
  header,
}: DashboardTemplateProps) {
  return (
    <div className="min-h-screen flex flex-col">
      {header}
      <div className="flex flex-1">
        {sidebar && (
          <aside className="w-64 border-r bg-gray-50 p-4">
            {sidebar}
          </aside>
        )}
        <main className="flex-1 p-6">{children}</main>
      </div>
    </div>
  );
}
```

---

## Pages

Templates con datos reales inyectados.

```typescript
// components/pages/DashboardPage/DashboardPage.tsx
import { DashboardTemplate } from "@/components/templates/DashboardTemplate";
import { Header } from "@/components/organisms/Header";
import { Sidebar } from "@/components/organisms/Sidebar";
import { StatsGrid } from "@/components/organisms/StatsGrid";
import { useAuth } from "@/features/auth";
import { useDashboardData } from "@/features/dashboard";

export function DashboardPage() {
  const { user, logout } = useAuth();
  const { stats, recentOrders } = useDashboardData();

  return (
    <DashboardTemplate
      header={
        <Header user={user} onSearch={console.log} onLogout={logout} />
      }
      sidebar={<Sidebar />}
    >
      <h2 className="text-2xl font-bold mb-6">Dashboard</h2>
      <StatsGrid stats={stats} />
      <RecentOrdersTable orders={recentOrders} />
    </DashboardTemplate>
  );
}
```

---

## Diagrama de composición completo

```mermaid
graph TD
    subgraph Pages
        PAGE[DashboardPage]
    end

    subgraph Templates
        TPL[DashboardTemplate]
    end

    subgraph Organisms
        HDR[Header]
        SDB[Sidebar]
        STATS[StatsGrid]
    end

    subgraph Molecules
        SEARCH[SearchBar]
        NAV[NavLink]
        FIELD[FormField]
    end

    subgraph Atoms
        BTN[Button]
        INP[Input]
        LBL[Label]
        ICN[Icon]
        AVT[Avatar]
    end

    PAGE --> TPL
    PAGE --> HDR
    PAGE --> SDB
    PAGE --> STATS

    TPL --> HDR
    TPL --> SDB

    HDR --> SEARCH
    HDR --> NAV
    HDR --> AVT
    HDR --> BTN

    SEARCH --> INP
    SEARCH --> BTN
    SEARCH --> ICN

    FIELD --> LBL
    FIELD --> INP

    NAV --> ICN

    style Pages fill:#9b59b6,color:#fff
    style Templates fill:#e74c3c,color:#fff
    style Organisms fill:#f39c12,color:#fff
    style Molecules fill:#2ecc71,color:#fff
    style Atoms fill:#3498db,color:#fff
```

---

## Cuándo usar Atomic Design

| Escenario | Recomendado | Por qué |
|-----------|-------------|---------|
| Design System / UI Library | Si | Es su caso de uso principal |
| Equipo grande con diseñadores | Si | Vocabulario compartido |
| App pequeña (< 20 componentes) | No | Overhead innecesario |
| Feature-heavy app | Combinar | Atomic para shared/ui, feature-first para lógica |
| Storybook-driven | Si | Cada nivel se documenta naturalmente |

---

## Checklist de Atomic Design

- [ ] Definir qué componentes son atoms, molecules y organisms
- [ ] Crear estructura de carpetas por nivel
- [ ] Documentar cada atom en Storybook
- [ ] Los atoms no deben tener lógica de negocio
- [ ] Las molecules combinan atoms con lógica mínima
- [ ] Los organisms pueden conectarse a hooks y estado
- [ ] Los templates solo definen layout
- [ ] Las pages inyectan datos reales

---

## Ejercicios propuestos

1. **Atoms**: Crea un sistema de 5 atoms (Button, Input, Label, Badge, Avatar) con variantes usando CVA.
2. **Molecules**: Combina atoms para crear FormField, UserInfo y AlertMessage.
3. **Organisms**: Crea un Header responsive con SearchBar, NavLinks y Avatar.
4. **Storybook**: Documenta cada nivel en Storybook con variantes y estados.

---

## FAQ

**¿Atomic Design y Feature-First son incompatibles?**
No. Puedes usar Atomic Design para la capa de UI (`shared/components/`) y Feature-First para la lógica de negocio. Es una combinación muy potente.

**¿Los organisms pueden tener estado?**
Sí. Los organisms pueden usar hooks, manejar estado local y conectarse a stores. Son las "secciones" de la UI con funcionalidad completa.

**¿Dónde van los hooks y servicios en Atomic Design?**
Atomic Design solo cubre la capa de UI. Hooks, servicios y lógica van en otra estructura (features/, lib/, etc.).

---

> Siguiente: [03-clean-frontend.md](./03-clean-frontend.md)
