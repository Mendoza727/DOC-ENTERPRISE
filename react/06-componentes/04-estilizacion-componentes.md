# 04 - Estilización de Componentes

## Introducción

La estilización en React no tiene una solución única. A diferencia de Angular (que integra SCSS en su CLI) o Vue (que tiene `<style scoped>`), React deja la elección al desarrollador. Este documento cubre las tres estrategias fundamentales: CSS Modules, utilidades de clases dinámicas (`clsx`/`cn`) y el style prop inline.

---

## 1. CSS Modules

CSS Modules es una técnica donde cada archivo CSS se limita automáticamente al componente que lo importa, evitando colisiones de nombres globales. Viene integrado en Vite y Next.js sin configuración adicional.

### Cómo Funciona

```mermaid
graph LR
    A["Button.module.css"] -->|Import| B["Button.tsx"]
    A -->|Compilación| C[".Button_primary_x7k2f"]
    D["Card.module.css"] -->|Import| E["Card.tsx"]
    D -->|Compilación| F[".Card_primary_a3b9z"]
    C -.->|"No colisionan"| F
```

### Configuración

```
src/
├── components/
│   └── Button/
│       ├── Button.tsx
│       ├── Button.module.css      # CSS Module
│       └── index.ts
```

### Archivo CSS Module

```css
/* Button.module.css */
.button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  border: none;
  border-radius: 0.375rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
}

.button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* Variantes */
.primary {
  background-color: #3b82f6;
  color: white;
}

.primary:hover:not(:disabled) {
  background-color: #2563eb;
}

.secondary {
  background-color: #e5e7eb;
  color: #374151;
}

.secondary:hover:not(:disabled) {
  background-color: #d1d5db;
}

.danger {
  background-color: #ef4444;
  color: white;
}

.danger:hover:not(:disabled) {
  background-color: #dc2626;
}

/* Tamaños */
.sm {
  padding: 0.375rem 0.75rem;
  font-size: 0.875rem;
}

.md {
  padding: 0.5rem 1rem;
  font-size: 1rem;
}

.lg {
  padding: 0.75rem 1.5rem;
  font-size: 1.125rem;
}

/* Estado de carga */
.loading {
  position: relative;
  color: transparent;
}

.loading::after {
  content: "";
  position: absolute;
  width: 1rem;
  height: 1rem;
  border: 2px solid currentColor;
  border-right-color: transparent;
  border-radius: 50%;
  animation: spin 0.6s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
```

### Componente con CSS Module

```tsx
// Button.tsx
import styles from "./Button.module.css";

type ButtonVariant = "primary" | "secondary" | "danger";
type ButtonSize = "sm" | "md" | "lg";

interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: ButtonVariant;
  size?: ButtonSize;
  loading?: boolean;
  children: React.ReactNode;
}

export const Button = ({
  variant = "primary",
  size = "md",
  loading = false,
  children,
  className,
  disabled,
  ...rest
}: ButtonProps) => {
  const classes = [
    styles.button,
    styles[variant],
    styles[size],
    loading && styles.loading,
    className,
  ]
    .filter(Boolean)
    .join(" ");

  return (
    <button
      className={classes}
      disabled={disabled || loading}
      {...rest}
    >
      {children}
    </button>
  );
};
```

### TypeScript con CSS Modules

Para tipado completo de CSS Modules, crea un archivo de declaración:

```tsx
// src/types/css.d.ts
declare module "*.module.css" {
  const classes: { [key: string]: string };
  export default classes;
}

declare module "*.module.scss" {
  const classes: { [key: string]: string };
  export default classes;
}
```

### Composición en CSS Modules

```css
/* base.module.css */
.flex {
  display: flex;
}

.center {
  align-items: center;
  justify-content: center;
}

/* Card.module.css */
.card {
  composes: flex from "./base.module.css";
  background: white;
  border-radius: 0.5rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}
```

---

## 2. Clases Dinámicas: clsx y cn

### clsx

`clsx` es una utilidad ligera para construir strings de className condicionalmente.

```bash
pnpm add clsx
```

```tsx
import clsx from "clsx";

// Strings
clsx("foo", "bar");                    // "foo bar"

// Condicionales
clsx("foo", true && "bar");            // "foo bar"
clsx("foo", false && "bar");           // "foo"

// Objetos
clsx({ foo: true, bar: false, baz: true }); // "foo baz"

// Arrays
clsx(["foo", null, "bar", undefined]); // "foo bar"

// Mixto
clsx("base", { active: isActive }, isLarge && "lg"); // "base active lg"
```

### Ejemplo Real con clsx

```tsx
import clsx from "clsx";
import styles from "./Alert.module.css";

type AlertType = "success" | "warning" | "error" | "info";

interface AlertProps {
  type: AlertType;
  message: string;
  dismissible?: boolean;
  className?: string;
  outlined?: boolean;
}

const Alert = ({
  type,
  message,
  dismissible = false,
  className,
  outlined = false,
}: AlertProps) => {
  const [visible, setVisible] = useState(true);

  if (!visible) return null;

  return (
    <div
      className={clsx(
        styles.alert,
        styles[type],
        {
          [styles.outlined]: outlined,
          [styles.dismissible]: dismissible,
        },
        className // Permite al consumidor añadir clases
      )}
      role="alert"
    >
      <span className={styles.message}>{message}</span>
      {dismissible && (
        <button
          className={styles.closeButton}
          onClick={() => setVisible(false)}
          aria-label="Cerrar"
        >
          x
        </button>
      )}
    </div>
  );
};
```

### cn (clsx + tailwind-merge)

La función `cn` es el estándar en proyectos con Tailwind CSS (popularizada por shadcn/ui). Combina `clsx` con `tailwind-merge` para resolver conflictos de clases de Tailwind.

```bash
pnpm add clsx tailwind-merge
```

```tsx
// src/lib/utils.ts
import { type ClassValue, clsx } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

#### ¿Por Qué `tailwind-merge`?

```tsx
import { cn } from "@/lib/utils";

// Sin tailwind-merge: ambas clases se aplican, conflicto
clsx("bg-red-500", "bg-blue-500");
// Resultado: "bg-red-500 bg-blue-500" (comportamiento impredecible)

// Con tailwind-merge: la última gana
cn("bg-red-500", "bg-blue-500");
// Resultado: "bg-blue-500" (correcto)

// Ejemplo real: componente con clases base que el consumidor puede sobrescribir
cn(
  "px-4 py-2 rounded-md bg-blue-500 text-white",  // base
  "bg-green-500 px-6"                               // override
);
// Resultado: "py-2 rounded-md text-white bg-green-500 px-6"
```

### Ejemplo con cn y Tailwind

```tsx
import { cn } from "@/lib/utils";

interface BadgeProps {
  variant?: "default" | "success" | "warning" | "error";
  size?: "sm" | "md" | "lg";
  children: React.ReactNode;
  className?: string;
}

const variantStyles: Record<string, string> = {
  default: "bg-gray-100 text-gray-800",
  success: "bg-green-100 text-green-800",
  warning: "bg-yellow-100 text-yellow-800",
  error: "bg-red-100 text-red-800",
};

const sizeStyles: Record<string, string> = {
  sm: "text-xs px-2 py-0.5",
  md: "text-sm px-2.5 py-0.5",
  lg: "text-base px-3 py-1",
};

export const Badge = ({
  variant = "default",
  size = "md",
  children,
  className,
}: BadgeProps) => (
  <span
    className={cn(
      "inline-flex items-center rounded-full font-medium",
      variantStyles[variant],
      sizeStyles[size],
      className
    )}
  >
    {children}
  </span>
);

// Uso
<Badge variant="success">Activo</Badge>
<Badge variant="error" size="lg" className="uppercase">Error</Badge>
<Badge className="bg-purple-100 text-purple-800">Custom</Badge>
```

---

## 3. Style Prop (Estilos Inline)

El prop `style` acepta un objeto de JavaScript con propiedades CSS en camelCase.

### Uso Básico

```tsx
const Box = () => (
  <div
    style={{
      backgroundColor: "#f3f4f6",
      padding: "1rem",
      borderRadius: "0.5rem",
      border: "1px solid #e5e7eb",
    }}
  >
    Contenido
  </div>
);
```

### Estilos Dinámicos

```tsx
interface ProgressBarProps {
  value: number; // 0-100
  color?: string;
  height?: number;
  animated?: boolean;
}

const ProgressBar = ({
  value,
  color = "#3b82f6",
  height = 8,
  animated = true,
}: ProgressBarProps) => {
  const clampedValue = Math.min(100, Math.max(0, value));

  return (
    <div
      style={{
        width: "100%",
        height: `${height}px`,
        backgroundColor: "#e5e7eb",
        borderRadius: `${height / 2}px`,
        overflow: "hidden",
      }}
      role="progressbar"
      aria-valuenow={clampedValue}
      aria-valuemin={0}
      aria-valuemax={100}
    >
      <div
        style={{
          width: `${clampedValue}%`,
          height: "100%",
          backgroundColor: color,
          borderRadius: `${height / 2}px`,
          transition: animated ? "width 0.3s ease" : "none",
        }}
      />
    </div>
  );
};
```

### CSS Custom Properties (Variables CSS)

```tsx
interface ThemeTokens {
  primaryColor: string;
  borderRadius: string;
  fontSize: string;
}

const ThemeWrapper = ({
  tokens,
  children,
}: {
  tokens: ThemeTokens;
  children: React.ReactNode;
}) => (
  <div
    style={{
      "--color-primary": tokens.primaryColor,
      "--border-radius": tokens.borderRadius,
      "--font-size": tokens.fontSize,
    } as React.CSSProperties}
  >
    {children}
  </div>
);

// Los hijos pueden usar las variables CSS
// .button { background: var(--color-primary); }
```

### Cuándo Usar Style Prop

| Usar Cuando | No Usar Cuando |
|-------------|----------------|
| Valores calculados dinámicamente | Estilos estáticos |
| CSS variables dinámicas | Pseudo-selectores (`:hover`, `:focus`) |
| Posicionamiento basado en datos | Media queries |
| Animaciones con valores dinámicos | Estilos compartidos |
| Prototipos rápidos | Producción con muchos estilos |

---

## Comparativa de Estrategias

| Criterio | CSS Modules | clsx/cn | Style Prop |
|----------|-------------|---------|------------|
| Scope automático | Sí | No (depende de Tailwind) | Sí (inline) |
| Pseudo-selectores | Sí | Sí | No |
| Media queries | Sí | Sí | No |
| Valores dinámicos | No | Parcial | Sí |
| Performance | Excelente | Excelente | Buena |
| Bundle size | CSS separado | Utility-first | 0 (inline) |
| DevTools | Clases legibles | Clases utility | Inline |
| Reutilización | Composición CSS | Utility classes | Limitada |

---

## Patrón Completo: Componente con Todas las Estrategias

```tsx
// Card.module.css
// .card { ... }
// .card-header { ... }
// .card-body { ... }

import styles from "./Card.module.css";
import { cn } from "@/lib/utils";

interface CardProps {
  children: React.ReactNode;
  className?: string;
  hoverable?: boolean;
  padding?: number;
  maxWidth?: number;
}

export const Card = ({
  children,
  className,
  hoverable = false,
  padding = 16,
  maxWidth,
}: CardProps) => (
  <div
    className={cn(
      styles.card,                           // CSS Module base
      { [styles.hoverable]: hoverable },     // CSS Module condicional
      className                              // Clases externas
    )}
    style={{
      padding: `${padding}px`,              // Style prop dinámico
      ...(maxWidth && { maxWidth: `${maxWidth}px` }),
    }}
  >
    {children}
  </div>
);
```

---

## Errores Comunes

### 1. className vs class

```tsx
// MAL - HTML usa "class", React usa "className"
<div class="container">...</div>

// BIEN
<div className="container">...</div>
```

### 2. Unidades en style prop

```tsx
// MAL - sin unidades (excepto propiedades sin unidad como zIndex, opacity)
<div style={{ width: 100 }}>...</div>    // Se interpreta como "100px" (funciona pero es implícito)

// BIEN - explícito
<div style={{ width: "100px" }}>...</div>
<div style={{ width: "50%" }}>...</div>
<div style={{ width: "100vw" }}>...</div>

// Propiedades sin unidad - valor numérico es correcto
<div style={{ zIndex: 10, opacity: 0.5, flex: 1 }}>...</div>
```

### 3. Olvidar que style prop no soporta pseudo-selectores

```tsx
// MAL - esto NO funciona
<button style={{ ":hover": { backgroundColor: "blue" } }}>...</button>

// BIEN - usar CSS/CSS Modules para hover
// Button.module.css: .button:hover { background-color: blue; }
```

---

## Ejercicios Prácticos

### Ejercicio 1: Sistema de Diseño Mini
Crea componentes `Button`, `Input`, `Badge` y `Card` usando CSS Modules. Cada uno debe soportar variantes y tamaños.

### Ejercicio 2: Theme Switcher
Implementa un ThemeWrapper que use CSS custom properties vía style prop para cambiar entre tema claro y oscuro.

### Ejercicio 3: Grid Dinámico
Crea un componente `<Grid columns={3} gap={16}>` que use style prop para configurar CSS Grid dinámicamente.

### Ejercicio 4: Componente cn
Recrea la función `cn` desde cero, entendiendo cómo funciona `clsx` y `tailwind-merge`.

---

## FAQ

**¿CSS Modules o Tailwind?**
Depende del equipo. CSS Modules es mejor para equipos que prefieren CSS tradicional con scope. Tailwind es mejor para prototipado rápido y consistencia de diseño. Pueden coexistir.

**¿styled-components está muerto?**
No, pero su adopción ha disminuido frente a Tailwind y CSS Modules. Tiene problemas de rendimiento con SSR y bundle size. Ver módulo 12 para un análisis completo.

**¿Cuándo usar style prop en producción?**
Para valores verdaderamente dinámicos (posiciones calculadas, dimensiones basadas en datos, CSS custom properties). Para todo lo demás, preferir CSS Modules o utility classes.

---

## Recursos

- [CSS Modules - GitHub](https://github.com/css-modules/css-modules)
- [clsx - npm](https://www.npmjs.com/package/clsx)
- [tailwind-merge - npm](https://www.npmjs.com/package/tailwind-merge)
- [Vite - CSS Modules](https://vitejs.dev/guide/features#css-modules)
