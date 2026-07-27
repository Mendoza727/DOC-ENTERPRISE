# 05 - Optimizacion y Tailwind Avanzado

## Explicacion Teorica

Tailwind CSS en produccion genera solo las clases que realmente usas gracias al JIT (Just-In-Time) compiler. Adicionalmente, existen patrones avanzados para mantener el codigo limpio y performante.

## Purging y JIT

```typescript
// tailwind.config.ts - El content define donde buscar clases
const config = {
  content: [
    './src/**/*.{ts,tsx,js,jsx}',
    './components/**/*.{ts,tsx}',
    // Incluir si usas librerias que generan clases
    './node_modules/@tremor/**/*.{js,ts,jsx,tsx}',
  ],
};
```

**Regla critica:** Nunca generar clases dinamicamente con string concatenation:

```tsx
// MAL - Tailwind no puede detectar estas clases
const color = 'red';
<div className={`bg-${color}-500`} /> // No funciona en produccion!

// BIEN - Clases completas
const bgColors = {
  red: 'bg-red-500',
  blue: 'bg-blue-500',
  green: 'bg-green-500',
} as const;
<div className={bgColors[color]} />

// BIEN - Safelist si es absolutamente necesario
// tailwind.config.ts
{
  safelist: ['bg-red-500', 'bg-blue-500', 'bg-green-500'],
}
```

## cn() Utility - clsx + tailwind-merge

```typescript
// lib/utils.ts - LA utilidad mas importante para Tailwind en React
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

// Uso: combina clases condicionalmente y resuelve conflictos
import { cn } from '@/lib/utils';

interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'danger';
  size?: 'sm' | 'md' | 'lg';
  className?: string;
  children: React.ReactNode;
}

export function Button({ variant = 'primary', size = 'md', className, children }: ButtonProps) {
  return (
    <button
      className={cn(
        // Base
        'inline-flex items-center justify-center rounded-lg font-medium transition-colors',
        'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2',
        'disabled:opacity-50 disabled:pointer-events-none',
        // Variants
        {
          'bg-blue-600 text-white hover:bg-blue-700': variant === 'primary',
          'bg-gray-100 text-gray-900 hover:bg-gray-200': variant === 'secondary',
          'bg-red-600 text-white hover:bg-red-700': variant === 'danger',
        },
        // Sizes
        {
          'h-8 px-3 text-sm': size === 'sm',
          'h-10 px-4 text-base': size === 'md',
          'h-12 px-6 text-lg': size === 'lg',
        },
        // Override externo (siempre gana gracias a twMerge)
        className
      )}
    >
      {children}
    </button>
  );
}

// El className externo sobreescribe correctamente
<Button className="bg-purple-600 hover:bg-purple-700">Custom</Button>
// twMerge resuelve: bg-purple-600 gana sobre bg-blue-600
```

## @apply - Extraer Componentes CSS

```css
/* globals.css - Usar con moderacion */
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer components {
  /* Solo para estilos que se repiten MUCHO y no son componentes React */
  .btn-base {
    @apply inline-flex items-center justify-center rounded-lg font-medium
           transition-colors focus-visible:outline-none focus-visible:ring-2;
  }

  .input-base {
    @apply w-full rounded-lg border border-gray-300 dark:border-gray-600
           bg-white dark:bg-gray-800 px-4 py-2
           text-gray-900 dark:text-white
           placeholder:text-gray-400
           focus:border-blue-500 focus:ring-1 focus:ring-blue-500;
  }
}

@layer base {
  /* Custom base styles */
  body {
    @apply bg-white dark:bg-gray-950 text-gray-900 dark:text-gray-50;
  }
}
```

**Regla:** Preferir componentes React sobre @apply. Usar @apply solo para elementos HTML nativos que se repiten (inputs, prose).

## Extending Theme

```typescript
// tailwind.config.ts
import type { Config } from 'tailwindcss';

const config: Config = {
  content: ['./src/**/*.{ts,tsx}'],
  darkMode: 'class',
  theme: {
    extend: {
      // Colores custom (accesibles como bg-brand-500, text-brand-600, etc.)
      colors: {
        brand: {
          50: '#eff6ff',
          100: '#dbeafe',
          500: '#3b82f6',
          600: '#2563eb',
          700: '#1d4ed8',
          900: '#1e3a5f',
        },
      },
      // Tipografia custom
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
        mono: ['JetBrains Mono', 'monospace'],
      },
      // Animaciones custom
      animation: {
        'fade-in': 'fadeIn 0.3s ease-in-out',
        'slide-up': 'slideUp 0.3s ease-out',
      },
      keyframes: {
        fadeIn: {
          '0%': { opacity: '0' },
          '100%': { opacity: '1' },
        },
        slideUp: {
          '0%': { transform: 'translateY(10px)', opacity: '0' },
          '100%': { transform: 'translateY(0)', opacity: '1' },
        },
      },
      // Spacing custom
      spacing: {
        '18': '4.5rem',
        '88': '22rem',
      },
    },
  },
  plugins: [
    require('@tailwindcss/forms'),
    require('@tailwindcss/typography'),
  ],
};
export default config;
```

## Custom Plugin

```typescript
// tailwind-plugins/animations.ts
import plugin from 'tailwindcss/plugin';

export const animationsPlugin = plugin(({ addUtilities }) => {
  addUtilities({
    '.text-balance': {
      'text-wrap': 'balance',
    },
    '.scrollbar-hide': {
      '-ms-overflow-style': 'none',
      'scrollbar-width': 'none',
      '&::-webkit-scrollbar': {
        display: 'none',
      },
    },
  });
});
```

## Performance en Produccion

### Bundle Size

```bash
# Con content bien configurado, Tailwind genera ~10-30KB gzipped
# Sin purge: 3.5MB+ (NUNCA en produccion)
```

### Optimizaciones en Next.js 15

```typescript
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  // PostCSS con Tailwind se optimiza automaticamente en production build
  experimental: {
    optimizeCss: true, // Experimental: minificacion adicional
  },
};
```

### Patterns para Performance

```tsx
// 1. Evitar estilos inline cuando puedes usar Tailwind
// MAL
<div style={{ marginTop: '1rem', padding: '0.5rem' }} />
// BIEN
<div className="mt-4 p-2" />

// 2. CVA (Class Variance Authority) para componentes complejos
import { cva, type VariantProps } from 'class-variance-authority';

const buttonVariants = cva(
  'inline-flex items-center justify-center rounded-lg font-medium transition-colors',
  {
    variants: {
      variant: {
        primary: 'bg-blue-600 text-white hover:bg-blue-700',
        secondary: 'bg-gray-100 text-gray-900 hover:bg-gray-200',
        ghost: 'hover:bg-gray-100 dark:hover:bg-gray-800',
      },
      size: {
        sm: 'h-8 px-3 text-sm',
        md: 'h-10 px-4',
        lg: 'h-12 px-6 text-lg',
      },
    },
    defaultVariants: {
      variant: 'primary',
      size: 'md',
    },
  }
);

type ButtonProps = React.ButtonHTMLAttributes<HTMLButtonElement> &
  VariantProps<typeof buttonVariants>;

export function Button({ variant, size, className, ...props }: ButtonProps) {
  return <button className={cn(buttonVariants({ variant, size }), className)} {...props} />;
}
```

## Tailwind con Shadcn/ui

```bash
# Inicializar shadcn (usa Tailwind + Radix + CVA)
npx shadcn@latest init

# Agregar componentes
npx shadcn@latest add button dialog table
```

```tsx
// Los componentes de shadcn son copiados a tu proyecto
// Puedes modificarlos libremente
import { Button } from '@/components/ui/button';

<Button variant="outline" size="sm">Click</Button>
```

## Buenas Practicas

1. **Siempre usar cn()** para componentes que aceptan className
2. **Orden de clases:** layout > spacing > sizing > typography > colors > effects
3. **No usar @apply para componentes React** - Crear componentes en su lugar
4. **Configurar prettier-plugin-tailwindcss** para ordenar clases automaticamente
5. **Usar CVA o cn()** para variantes, no condicionales manuales complejas

## Errores Comunes

1. **Clases dinamicas con template literals** - No funcionan en produccion
2. **No instalar tailwind-merge** - Clases conflictivas no se resuelven
3. **Usar important (!)** en vez de especificidad correcta
4. **No configurar content paths** - Produce CSS vacio en produccion
5. **Overuse de @apply** - Pierde las ventajas de utility-first

## Checklist

- [ ] content en tailwind.config cubre todos los archivos
- [ ] cn() utility creada en lib/utils.ts
- [ ] prettier-plugin-tailwindcss instalado
- [ ] Dark mode configurado desde el inicio
- [ ] No hay clases dinamicas con string interpolation
- [ ] Bundle CSS < 30KB gzipped en produccion
- [ ] Componentes aceptan className prop con cn()

## Links Oficiales

- [Tailwind Optimizing for Production](https://tailwindcss.com/docs/optimizing-for-production)
- [tailwind-merge](https://github.com/dcastil/tailwind-merge)
- [CVA - Class Variance Authority](https://cva.style/docs)
- [Shadcn/ui](https://ui.shadcn.com)
- [prettier-plugin-tailwindcss](https://github.com/tailwindlabs/prettier-plugin-tailwindcss)
