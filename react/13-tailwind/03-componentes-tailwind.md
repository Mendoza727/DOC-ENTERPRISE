# 03 - Componentes con Tailwind

## Introducción

Uno de los retos de Tailwind es crear componentes reutilizables con variantes limpias. Este documento cubre las herramientas clave: `cva` (Class Variance Authority), `tailwind-merge` y la función utilitaria `cn()`, que juntas forman el estándar de la industria para componentes React con Tailwind.

---

## Instalación

```bash
npm install class-variance-authority clsx tailwind-merge
```

---

## La Función cn()

```typescript
// src/lib/utils.ts
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

/**
 * cn() = clsx + twMerge
 * - clsx: maneja clases condicionales y arrays
 * - twMerge: resuelve conflictos de Tailwind (última clase gana)
 */
export function cn(...inputs: ClassValue[]): string {
  return twMerge(clsx(inputs));
}

// Ejemplos de lo que resuelve cn():
cn('p-4 p-8');                      // → "p-8" (twMerge elimina p-4)
cn('text-red-500', false && 'hidden'); // → "text-red-500" (clsx maneja boolean)
cn('px-4', undefined, 'py-2');      // → "px-4 py-2" (ignora undefined)
cn('bg-blue-500', 'bg-red-500');    // → "bg-red-500" (último gana)
```

---

## cva - Class Variance Authority

```mermaid
graph TD
    A[cva] --> B[Base styles]
    A --> C[Variants]
    A --> D[Compound Variants]
    A --> E[Default Variants]

    C --> C1[variant: primary, secondary, danger]
    C --> C2[size: sm, md, lg]
    D --> D1["variant=danger + size=lg → estilos extras"]
```

### Ejemplo Completo: Button

```typescript
// src/components/ui/Button.tsx
import { cva, type VariantProps } from 'class-variance-authority';
import { cn } from '@/lib/utils';

/**
 * cva() define un sistema de variantes para clases de Tailwind.
 * Primer argumento: clases base que siempre se aplican.
 * Segundo argumento: configuración de variantes.
 */
const buttonVariants = cva(
  // Clases base (siempre presentes)
  [
    'inline-flex items-center justify-center gap-2',
    'rounded-md font-medium',
    'transition-colors duration-200',
    'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2',
    'disabled:pointer-events-none disabled:opacity-50',
  ],
  {
    variants: {
      // Variante de estilo visual
      variant: {
        primary:
          'bg-blue-600 text-white hover:bg-blue-700 focus-visible:ring-blue-500',
        secondary:
          'bg-gray-100 text-gray-900 hover:bg-gray-200 focus-visible:ring-gray-500',
        destructive:
          'bg-red-600 text-white hover:bg-red-700 focus-visible:ring-red-500',
        outline:
          'border border-gray-300 bg-transparent text-gray-700 hover:bg-gray-50 focus-visible:ring-gray-500',
        ghost:
          'bg-transparent text-gray-700 hover:bg-gray-100 focus-visible:ring-gray-500',
        link:
          'bg-transparent text-blue-600 underline-offset-4 hover:underline',
      },
      // Variante de tamaño
      size: {
        sm: 'h-8 px-3 text-sm',
        md: 'h-10 px-4 text-sm',
        lg: 'h-12 px-6 text-base',
        icon: 'h-10 w-10',
      },
      // Variante de ancho
      fullWidth: {
        true: 'w-full',
      },
    },
    // Compound variants: estilos que aplican con combinaciones específicas
    compoundVariants: [
      {
        variant: 'destructive',
        size: 'lg',
        className: 'font-bold uppercase tracking-wide',
      },
    ],
    // Variantes por defecto
    defaultVariants: {
      variant: 'primary',
      size: 'md',
    },
  }
);

// VariantProps extrae los tipos de las variantes automáticamente
interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
  children: React.ReactNode;
}

/**
 * Componente Button con sistema de variantes tipado.
 * className adicional se fusiona con cn() para permitir override.
 */
export function Button({
  children,
  variant,
  size,
  fullWidth,
  className,
  ...props
}: ButtonProps): JSX.Element {
  return (
    <button
      className={cn(buttonVariants({ variant, size, fullWidth }), className)}
      {...props}
    >
      {children}
    </button>
  );
}

// Exportar variantes para uso externo (ej: Link estilizado como botón)
export { buttonVariants };
```

### Uso del Componente

```typescript
export function Actions(): JSX.Element {
  return (
    <div className="flex flex-wrap gap-2">
      {/* Variante por defecto (primary, md) */}
      <Button>Primary</Button>

      {/* Variantes explícitas */}
      <Button variant="secondary">Secondary</Button>
      <Button variant="destructive">Delete</Button>
      <Button variant="outline">Outline</Button>
      <Button variant="ghost">Ghost</Button>
      <Button variant="link">Link</Button>

      {/* Tamaños */}
      <Button size="sm">Small</Button>
      <Button size="lg">Large</Button>
      <Button size="icon">+</Button>

      {/* Full width */}
      <Button fullWidth>Full Width</Button>

      {/* className adicional se fusiona correctamente */}
      <Button className="rounded-full">Pill</Button>

      {/* Disabled */}
      <Button disabled>Disabled</Button>
    </div>
  );
}
```

---

## Más Componentes con cva

### Badge / Chip

```typescript
import { cva, type VariantProps } from 'class-variance-authority';
import { cn } from '@/lib/utils';

const badgeVariants = cva(
  'inline-flex items-center rounded-full px-2.5 py-0.5 text-xs font-medium transition-colors',
  {
    variants: {
      variant: {
        default: 'bg-gray-100 text-gray-800',
        primary: 'bg-blue-100 text-blue-800',
        success: 'bg-green-100 text-green-800',
        warning: 'bg-yellow-100 text-yellow-800',
        danger: 'bg-red-100 text-red-800',
      },
    },
    defaultVariants: {
      variant: 'default',
    },
  }
);

interface BadgeProps
  extends React.HTMLAttributes<HTMLSpanElement>,
    VariantProps<typeof badgeVariants> {}

export function Badge({ variant, className, ...props }: BadgeProps): JSX.Element {
  return <span className={cn(badgeVariants({ variant }), className)} {...props} />;
}
```

### Alert

```typescript
const alertVariants = cva(
  'relative rounded-lg border p-4 text-sm flex gap-3',
  {
    variants: {
      variant: {
        default: 'bg-gray-50 border-gray-200 text-gray-800',
        info: 'bg-blue-50 border-blue-200 text-blue-800',
        success: 'bg-green-50 border-green-200 text-green-800',
        warning: 'bg-yellow-50 border-yellow-200 text-yellow-800',
        error: 'bg-red-50 border-red-200 text-red-800',
      },
    },
    defaultVariants: {
      variant: 'default',
    },
  }
);

interface AlertProps
  extends React.HTMLAttributes<HTMLDivElement>,
    VariantProps<typeof alertVariants> {
  title?: string;
}

export function Alert({
  variant,
  title,
  children,
  className,
  ...props
}: AlertProps): JSX.Element {
  return (
    <div className={cn(alertVariants({ variant }), className)} role="alert" {...props}>
      <div>
        {title && <h5 className="font-medium mb-1">{title}</h5>}
        {children}
      </div>
    </div>
  );
}
```

### Input

```typescript
import { forwardRef } from 'react';
import { cn } from '@/lib/utils';

interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {
  error?: boolean;
}

/**
 * Input con forwardRef para compatibilidad con React Hook Form register().
 */
export const Input = forwardRef<HTMLInputElement, InputProps>(
  ({ className, error, ...props }, ref) => {
    return (
      <input
        ref={ref}
        className={cn(
          'flex h-10 w-full rounded-md border px-3 py-2 text-sm',
          'bg-white placeholder:text-gray-400',
          'focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent',
          'disabled:cursor-not-allowed disabled:opacity-50',
          error
            ? 'border-red-500 focus:ring-red-500'
            : 'border-gray-300',
          className
        )}
        {...props}
      />
    );
  }
);

Input.displayName = 'Input';
```

---

## Patrón: Componente con className Override

```typescript
// La clave es SIEMPRE pasar className como último argumento a cn()
// Esto permite que el consumidor pueda sobrescribir estilos

interface CardProps {
  children: React.ReactNode;
  className?: string;
}

export function Card({ children, className }: CardProps): JSX.Element {
  return (
    <div className={cn(
      'bg-white rounded-lg shadow-md p-6',  // estilos base
      className                               // override del consumidor
    )}>
      {children}
    </div>
  );
}

// El consumidor puede sobrescribir:
<Card className="bg-gray-50 shadow-none border">
  Contenido
</Card>
// cn() resuelve: bg-gray-50 reemplaza bg-white, shadow-none reemplaza shadow-md
```

---

## Link Estilizado como Button

```typescript
import { Link } from 'react-router-dom';
import { buttonVariants, type VariantProps } from './Button';
import { cn } from '@/lib/utils';

// Reutilizar las variantes del botón para un Link
interface ButtonLinkProps
  extends React.AnchorHTMLAttributes<HTMLAnchorElement>,
    VariantProps<typeof buttonVariants> {
  to: string;
}

export function ButtonLink({
  to,
  variant,
  size,
  className,
  ...props
}: ButtonLinkProps): JSX.Element {
  return (
    <Link
      to={to}
      className={cn(buttonVariants({ variant, size }), className)}
      {...props}
    />
  );
}
```

---

## Tabla Resumen

| Herramienta | Propósito | Ejemplo |
|-------------|-----------|---------|
| `clsx` | Clases condicionales | `clsx('p-4', isActive && 'bg-blue-500')` |
| `tailwind-merge` | Resolver conflictos | `twMerge('p-4 p-8')` → `'p-8'` |
| `cn()` | clsx + twMerge | `cn('p-4', className)` |
| `cva` | Sistema de variantes | Definir variant/size/compound |
| `VariantProps` | Tipos de variantes | Extraer tipos de cva |

---

## Ejercicios Propuestos

1. **Básico:** Crea un componente Badge con cva y 5 variantes de color
2. **Intermedio:** Implementa un Button completo con variant, size, fullWidth y compound variants
3. **Avanzado:** Crea un Input con estados (default, error, success) compatible con React Hook Form
4. **Experto:** Construye un mini design system (Button, Input, Badge, Alert, Card) con cva y cn()

## Checklist

- [ ] Configurar cn() con clsx + twMerge
- [ ] Crear componentes con cva
- [ ] Definir variantes con tipos VariantProps
- [ ] Implementar compound variants
- [ ] Permitir className override en todos los componentes
- [ ] Usar forwardRef para inputs
- [ ] Reutilizar variantes entre componentes (Button → ButtonLink)

## FAQ

**¿Por qué no usar solo clsx?**
clsx no resuelve conflictos de Tailwind. `clsx('p-4', 'p-8')` produce `'p-4 p-8'` (ambas aplican). `cn('p-4', 'p-8')` produce `'p-8'` (la última gana).

**¿cva es necesario para componentes simples?**
No. Para componentes sin variantes, cn() es suficiente. cva brilla cuando tienes 2+ variantes con múltiples opciones.

## Enlaces

- [cva Documentation](https://cva.style/docs)
- [tailwind-merge](https://github.com/dcastil/tailwind-merge)
- [clsx](https://github.com/lukeed/clsx)

---
> Siguiente: [04 - Dark Mode](./04-dark-mode.md)
