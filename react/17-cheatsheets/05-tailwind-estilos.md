# 05 - Cheatsheet: Tailwind CSS y Estilos

[<< Anterior: State Management](./04-state-management.md) | [Siguiente: Entrevistas >>](../18-entrevistas/README.md)

---

## Explicacion Teorica

**Tailwind CSS** es un framework de CSS utility-first que permite construir interfaces directamente en el markup mediante clases utilitarias. En lugar de escribir CSS personalizado, se combinan clases predefinidas como `flex`, `pt-4`, `text-center` y `bg-blue-500`. Tailwind v4 simplifica la configuracion con deteccion automatica de contenido y un sistema de temas basado en CSS custom properties.

En el ecosistema React moderno, Tailwind se complementa con **shadcn/ui** (componentes copiables basados en Radix UI), **clsx/cn** para clases condicionales, y **tailwind-merge** para resolver conflictos de clases. Esta combinacion ofrece un sistema de diseno completo, accesible y altamente personalizable.

---

## Cuando Usar / Cuando NO Usar

### Usar Tailwind cuando:
- Necesitas desarrollo rapido con consistencia visual
- El equipo quiere evitar archivos CSS separados
- Trabajas con un sistema de diseno (design tokens)
- Necesitas responsive, dark mode y temas
- Usas shadcn/ui o componentes basados en Radix

### NO usar Tailwind cuando:
- El equipo prefiere CSS-in-JS o CSS Modules firmemente
- Las clases utility causan problemas de legibilidad irresolubles
- Necesitas animaciones CSS muy complejas y personalizadas
- El proyecto tiene un sistema de diseno legacy con CSS existente

---

## Ventajas y Desventajas

| Ventajas | Desventajas |
|----------|-------------|
| Desarrollo rapido sin context-switching | Clases largas en componentes complejos |
| Bundle CSS minimo (solo clases usadas) | Curva de aprendizaje de las utilidades |
| Consistencia con design tokens | HTML menos legible con muchas clases |
| Responsive y dark mode integrados | Necesita tooling (prettier plugin, etc.) |
| No hay conflictos de nombres CSS | Personalizacion requiere configuracion |
| Excelente con componentes React | Dificil de depurar sin extension IDE |

---

## Utilidades Esenciales

### Layout

```html
<!-- Flexbox -->
<div class="flex items-center justify-between gap-4">
<div class="flex flex-col items-start gap-2">
<div class="inline-flex items-center">

<!-- Grid -->
<div class="grid grid-cols-3 gap-6">
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
<div class="col-span-2">

<!-- Container -->
<div class="container mx-auto px-4">
<div class="max-w-7xl mx-auto">

<!-- Position -->
<div class="relative">
  <div class="absolute top-0 right-0">
  <div class="fixed bottom-4 right-4 z-50">
  <div class="sticky top-0">
```

### Spacing

| Clase | Valor | Uso |
|-------|-------|-----|
| `p-0` | 0px | Sin padding |
| `p-1` | 4px (0.25rem) | Minimo |
| `p-2` | 8px (0.5rem) | Compacto |
| `p-4` | 16px (1rem) | Normal |
| `p-6` | 24px (1.5rem) | Amplio |
| `p-8` | 32px (2rem) | Muy amplio |
| `px-4` | 16px horizontal | Horizontal |
| `py-2` | 8px vertical | Vertical |
| `pt-4` | 16px top | Solo arriba |
| `m-auto` | auto | Centrar |
| `gap-4` | 16px entre items | Flex/Grid |

### Tipografia

```html
<!-- Tamanos -->
<p class="text-xs">12px</p>
<p class="text-sm">14px</p>
<p class="text-base">16px</p>
<p class="text-lg">18px</p>
<p class="text-xl">20px</p>
<p class="text-2xl">24px</p>
<p class="text-4xl">36px</p>

<!-- Peso -->
<p class="font-light">300</p>
<p class="font-normal">400</p>
<p class="font-medium">500</p>
<p class="font-semibold">600</p>
<p class="font-bold">700</p>

<!-- Otros -->
<p class="text-gray-600 leading-relaxed tracking-wide">
<p class="truncate">Texto muy largo que se corta...</p>
<p class="line-clamp-3">Limitar a 3 lineas...</p>
```

### Colores

```html
<!-- Texto -->
<p class="text-gray-900 dark:text-gray-100">
<p class="text-blue-600">
<p class="text-red-500">

<!-- Fondo -->
<div class="bg-white dark:bg-gray-900">
<div class="bg-blue-50 dark:bg-blue-950">
<div class="bg-gradient-to-r from-blue-500 to-purple-600">

<!-- Bordes -->
<div class="border border-gray-200 dark:border-gray-700">
<div class="border-l-4 border-blue-500">
<div class="ring-2 ring-blue-500 ring-offset-2">
```

---

## Responsive Design

```html
<!-- Mobile-first: sin prefijo = mobile -->
<div class="
  flex flex-col          /* Mobile: columna */
  md:flex-row            /* Tablet: fila */
  lg:gap-8               /* Desktop: gap mayor */
">

<!-- Ocultar/Mostrar -->
<nav class="hidden md:flex">        <!-- Oculto en mobile, visible en md+ -->
<button class="md:hidden">          <!-- Solo visible en mobile -->

<!-- Grid responsive -->
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4">
```

### Breakpoints por Defecto

| Prefijo | Min-width | Dispositivo |
|---------|-----------|-------------|
| (ninguno) | 0px | Mobile |
| `sm:` | 640px | Mobile grande |
| `md:` | 768px | Tablet |
| `lg:` | 1024px | Desktop |
| `xl:` | 1280px | Desktop grande |
| `2xl:` | 1536px | Pantalla ancha |

---

## Dark Mode

```html
<!-- Clases con dark: -->
<div class="bg-white dark:bg-gray-900 text-gray-900 dark:text-gray-100">
  <h1 class="text-black dark:text-white">Titulo</h1>
  <p class="text-gray-600 dark:text-gray-400">Texto secundario</p>
  <button class="bg-blue-600 dark:bg-blue-500 hover:bg-blue-700 dark:hover:bg-blue-400">
    Accion
  </button>
</div>
```

```typescript
// Hook para dark mode
'use client';
import { useEffect, useState } from 'react';

function useDarkMode() {
  const [isDark, setIsDark] = useState(false);

  useEffect(() => {
    const stored = localStorage.getItem('theme');
    const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
    const shouldBeDark = stored === 'dark' || (!stored && prefersDark);
    setIsDark(shouldBeDark);
    document.documentElement.classList.toggle('dark', shouldBeDark);
  }, []);

  const toggle = () => {
    const newValue = !isDark;
    setIsDark(newValue);
    localStorage.setItem('theme', newValue ? 'dark' : 'light');
    document.documentElement.classList.toggle('dark', newValue);
  };

  return { isDark, toggle };
}
```

---

## Funcion cn() y Clases Condicionales

```typescript
// lib/utils.ts
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

// Uso en componentes
type ButtonProps = {
  variant?: 'primary' | 'secondary' | 'danger';
  size?: 'sm' | 'md' | 'lg';
  className?: string;
  children: React.ReactNode;
} & React.ButtonHTMLAttributes<HTMLButtonElement>;

function Button({ variant = 'primary', size = 'md', className, children, ...props }: ButtonProps) {
  return (
    <button
      className={cn(
        // Base
        'inline-flex items-center justify-center rounded-md font-medium transition-colors',
        'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2',
        'disabled:pointer-events-none disabled:opacity-50',
        // Variantes
        {
          'bg-blue-600 text-white hover:bg-blue-700': variant === 'primary',
          'bg-gray-100 text-gray-900 hover:bg-gray-200': variant === 'secondary',
          'bg-red-600 text-white hover:bg-red-700': variant === 'danger',
        },
        // Tamanos
        {
          'h-8 px-3 text-sm': size === 'sm',
          'h-10 px-4 text-sm': size === 'md',
          'h-12 px-6 text-base': size === 'lg',
        },
        className // Permite override desde el padre
      )}
      {...props}
    >
      {children}
    </button>
  );
}
```

---

## shadcn/ui

```bash
# Inicializar en proyecto Next.js
npx shadcn@latest init

# Agregar componentes individuales
npx shadcn@latest add button
npx shadcn@latest add card
npx shadcn@latest add dialog
npx shadcn@latest add form
npx shadcn@latest add table
```

```typescript
// Uso de componentes shadcn/ui
import { Button } from '@/components/ui/button';
import { Card, CardHeader, CardTitle, CardContent } from '@/components/ui/card';
import {
  Dialog, DialogContent, DialogHeader, DialogTitle, DialogTrigger,
} from '@/components/ui/dialog';

function ProductCard({ product }: { product: Product }) {
  return (
    <Card>
      <CardHeader>
        <CardTitle>{product.name}</CardTitle>
      </CardHeader>
      <CardContent>
        <p className="text-gray-600">{product.description}</p>
        <div className="flex gap-2 mt-4">
          <Button variant="default">Comprar</Button>
          <Dialog>
            <DialogTrigger asChild>
              <Button variant="outline">Detalles</Button>
            </DialogTrigger>
            <DialogContent>
              <DialogHeader>
                <DialogTitle>{product.name}</DialogTitle>
              </DialogHeader>
              <p>{product.fullDescription}</p>
            </DialogContent>
          </Dialog>
        </div>
      </CardContent>
    </Card>
  );
}
```

---

## Ejemplo Empresarial: Sistema de Diseno

```typescript
// components/ui/badge.tsx
import { cn } from '@/lib/utils';
import { cva, type VariantProps } from 'class-variance-authority';

const badgeVariants = cva(
  'inline-flex items-center rounded-full px-2.5 py-0.5 text-xs font-semibold transition-colors',
  {
    variants: {
      variant: {
        default: 'bg-blue-100 text-blue-800 dark:bg-blue-900 dark:text-blue-300',
        success: 'bg-green-100 text-green-800 dark:bg-green-900 dark:text-green-300',
        warning: 'bg-yellow-100 text-yellow-800 dark:bg-yellow-900 dark:text-yellow-300',
        error: 'bg-red-100 text-red-800 dark:bg-red-900 dark:text-red-300',
        outline: 'border border-current bg-transparent',
      },
    },
    defaultVariants: { variant: 'default' },
  }
);

type BadgeProps = React.HTMLAttributes<HTMLSpanElement> & VariantProps<typeof badgeVariants>;

function Badge({ className, variant, ...props }: BadgeProps) {
  return <span className={cn(badgeVariants({ variant }), className)} {...props} />;
}

// Uso
<Badge variant="success">Activo</Badge>
<Badge variant="error">Error</Badge>
<Badge variant="warning">Pendiente</Badge>
```

---

## Diagrama: Ecosistema de Estilos React

```mermaid
graph TD
    A[Estilos en React] --> B[Tailwind CSS]
    A --> C[CSS Modules]
    A --> D[CSS-in-JS]
    B --> E[shadcn/ui]
    B --> F[clsx + tailwind-merge]
    B --> G[CVA - Class Variance Authority]
    E --> H[Radix UI - Accesibilidad]
    C --> I[*.module.css]
    D --> J[styled-components]
    D --> K[Emotion]
```

```mermaid
graph LR
    subgraph "Pipeline de Clases"
        A[Variante del componente] --> B[cva - genera clases]
        B --> C[clsx - condicionales]
        C --> D[twMerge - resuelve conflictos]
        D --> E[className final]
    end
```

---

## Tabla Comparativa de Soluciones de Estilos

| Criterio | Tailwind | CSS Modules | styled-components | Inline styles |
|----------|----------|-------------|-------------------|---------------|
| Bundle size | Minimo (purge) | Normal | Runtime JS | 0 CSS |
| Dark mode | Integrado | Manual | Manual | Manual |
| Responsive | Clases `md:` | Media queries | Media queries | No soportado |
| TypeScript | Plugin TS | No tipado | Tipado | Tipado |
| SSR | Sin flash | Sin flash | Requiere setup | Sin flash |
| DX (Developer Experience) | Excelente | Buena | Buena | Limitada |
| Rendimiento | Excelente | Excelente | Bueno (runtime) | Excelente |
| Caso ideal | React moderno | Legacy/migracion | Temas dinamicos | Estilos inline simples |

---

## Errores Comunes

### 1. No usar cn() para merge de clases

```typescript
// MAL - clases conflictivas no se resuelven
<div className={`p-4 ${className}`}> // Si className tiene p-2, ambos aplican

// BIEN - tailwind-merge resuelve conflictos
<div className={cn('p-4', className)}> // Si className tiene p-2, gana p-2
```

### 2. Usar @apply en exceso

```css
/* MAL - reinventa CSS tradicional, pierde ventajas de Tailwind */
.card {
  @apply flex flex-col gap-4 rounded-lg border p-6 shadow-sm;
}

/* BIEN - crear componente React con las clases */
```

### 3. Estilos no responsive

```html
<!-- MAL - tamano fijo -->
<div class="w-[800px]">

<!-- BIEN - responsive -->
<div class="w-full max-w-4xl mx-auto px-4">
```

### 4. Ignorar accesibilidad

```html
<!-- MAL - sin focus visible -->
<button class="bg-blue-500 text-white rounded px-4 py-2">

<!-- BIEN - con focus ring -->
<button class="bg-blue-500 text-white rounded px-4 py-2
  focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:ring-offset-2">
```

---

## Buenas Practicas

1. **Usar `cn()` siempre** para combinar clases condicionales
2. **Mobile-first** - Disenar para mobile, agregar breakpoints ascendentes
3. **Componentes sobre @apply** - Encapsular estilos en componentes React
4. **CVA para variantes** - class-variance-authority para botones, badges, etc.
5. **shadcn/ui como base** - Componentes accesibles y personalizables
6. **Prettier plugin** - `prettier-plugin-tailwindcss` para ordenar clases
7. **Design tokens en config** - Definir colores, fuentes y espaciado en la configuracion
8. **Evitar valores arbitrarios** - Usar la escala de Tailwind, `w-[347px]` es un code smell

---

## Checklist Tailwind + React

- [ ] Tailwind configurado con deteccion automatica de contenido
- [ ] Funcion `cn()` disponible en `lib/utils.ts`
- [ ] Plugin de Prettier para ordenar clases instalado
- [ ] Dark mode configurado (`class` strategy)
- [ ] Breakpoints mobile-first usados consistentemente
- [ ] Componentes usan `cn(baseClasses, className)` para permitir override
- [ ] shadcn/ui inicializado con tema personalizado
- [ ] CVA usado para componentes con multiples variantes
- [ ] Focus visible configurado para accesibilidad
- [ ] Sin valores arbitrarios innecesarios (`w-[123px]`)

---

## Errores Comunes en Entrevistas

1. **No saber que es utility-first** - Concepto fundamental de Tailwind
2. **No poder explicar mobile-first** - Los breakpoints son min-width
3. **Ignorar accesibilidad** - focus-visible, aria attributes
4. **No conocer shadcn/ui** - Es el estandar actual en el ecosistema React
5. **No saber como funciona el purge** - Tailwind solo incluye clases usadas

---

## Enlaces Oficiales

- [Tailwind CSS](https://tailwindcss.com/docs)
- [shadcn/ui](https://ui.shadcn.com/)
- [CVA - Class Variance Authority](https://cva.style/docs)
- [Radix UI](https://www.radix-ui.com/)
- [tailwind-merge](https://github.com/dcastil/tailwind-merge)
- [Prettier Tailwind Plugin](https://github.com/tailwindlabs/prettier-plugin-tailwindcss)

---

[<< Anterior: State Management](./04-state-management.md) | [Siguiente: Entrevistas >>](../18-entrevistas/README.md)
