# 04 - Responsive Design y Dark Mode con Tailwind

## Explicacion Teorica

Tailwind CSS utiliza un enfoque **mobile-first** para responsive design. Los breakpoints aplican de ese tamaño hacia arriba. Dark mode se implementa con la estrategia `class` o `media`.

## Breakpoints

| Prefix | Min-width | Dispositivo tipico |
|--------|-----------|-------------------|
| (none) | 0px | Mobile (default) |
| `sm` | 640px | Mobile landscape |
| `md` | 768px | Tablet |
| `lg` | 1024px | Laptop |
| `xl` | 1280px | Desktop |
| `2xl` | 1536px | Desktop grande |

## Cuando Utilizarlo

- Cualquier proyecto que necesite ser responsive
- Cuando necesitas dark mode toggle
- Interfaces que deben adaptarse a multiples dispositivos

## Cuando NO Utilizarlo

- Aplicaciones desktop-only sin necesidad de responsive
- Cuando usas un framework de componentes que ya maneja responsive (Material UI)

## Responsive - Mobile First

```tsx
// Los estilos BASE son para mobile
// Los prefijos AGREGAN estilos para pantallas mas grandes

export function ProductGrid() {
  return (
    <div className="
      grid
      grid-cols-1        {/* Mobile: 1 columna */}
      sm:grid-cols-2     {/* >= 640px: 2 columnas */}
      md:grid-cols-3     {/* >= 768px: 3 columnas */}
      lg:grid-cols-4     {/* >= 1024px: 4 columnas */}
      gap-4
      p-4 md:p-6 lg:p-8 {/* Padding progresivo */}
    ">
      {products.map(product => (
        <ProductCard key={product.id} product={product} />
      ))}
    </div>
  );
}

// Navegacion responsive
export function Navbar() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <nav className="bg-white dark:bg-gray-900 shadow">
      <div className="max-w-7xl mx-auto px-4">
        <div className="flex justify-between h-16">
          {/* Logo - siempre visible */}
          <div className="flex items-center">
            <Logo />
          </div>

          {/* Menu desktop - oculto en mobile */}
          <div className="hidden md:flex items-center space-x-8">
            <NavLink href="/products">Productos</NavLink>
            <NavLink href="/about">Nosotros</NavLink>
            <NavLink href="/contact">Contacto</NavLink>
          </div>

          {/* Hamburger button - solo mobile */}
          <button
            className="md:hidden flex items-center"
            onClick={() => setIsOpen(!isOpen)}
          >
            <MenuIcon className="h-6 w-6" />
          </button>
        </div>

        {/* Menu mobile - expandible */}
        {isOpen && (
          <div className="md:hidden pb-4 space-y-2">
            <NavLink href="/products" mobile>Productos</NavLink>
            <NavLink href="/about" mobile>Nosotros</NavLink>
            <NavLink href="/contact" mobile>Contacto</NavLink>
          </div>
        )}
      </div>
    </nav>
  );
}
```

## Layout Responsive Completo

```tsx
// Dashboard con sidebar responsive
export function DashboardLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="min-h-screen flex flex-col lg:flex-row">
      {/* Sidebar: bottom nav en mobile, lateral en desktop */}
      <aside className="
        fixed bottom-0 left-0 right-0 z-50
        lg:static lg:w-64 lg:min-h-screen
        bg-gray-900 text-white
        flex lg:flex-col
        justify-around lg:justify-start
        p-2 lg:p-4
      ">
        <SidebarContent />
      </aside>

      {/* Main content */}
      <main className="
        flex-1
        p-4 md:p-6 lg:p-8
        pb-20 lg:pb-8          {/* Espacio para bottom nav en mobile */}
        max-w-full overflow-x-hidden
      ">
        {children}
      </main>
    </div>
  );
}

// Card responsive
export function InfoCard({ title, value, trend }: InfoCardProps) {
  return (
    <div className="
      bg-white dark:bg-gray-800
      rounded-lg shadow-sm
      p-4 md:p-6
      flex flex-col sm:flex-row sm:items-center sm:justify-between
      gap-2
    ">
      <div>
        <h3 className="text-sm text-gray-500 dark:text-gray-400">{title}</h3>
        <p className="text-2xl md:text-3xl font-bold dark:text-white">{value}</p>
      </div>
      <span className={`text-sm ${trend > 0 ? 'text-green-500' : 'text-red-500'}`}>
        {trend > 0 ? '+' : ''}{trend}%
      </span>
    </div>
  );
}
```

## Dark Mode

### Configuracion

```typescript
// tailwind.config.ts
import type { Config } from 'tailwindcss';

const config: Config = {
  darkMode: 'class', // 'class' = manual toggle, 'media' = sigue OS
  content: ['./src/**/*.{ts,tsx}'],
  theme: {
    extend: {},
  },
};
export default config;
```

### Implementacion del Toggle

```tsx
// hooks/useTheme.ts
'use client';
import { useEffect, useState } from 'react';

type Theme = 'light' | 'dark' | 'system';

export function useTheme() {
  const [theme, setTheme] = useState<Theme>('system');

  useEffect(() => {
    const stored = localStorage.getItem('theme') as Theme | null;
    if (stored) {
      setTheme(stored);
      applyTheme(stored);
    } else {
      applyTheme('system');
    }
  }, []);

  const applyTheme = (newTheme: Theme) => {
    const root = document.documentElement;
    if (newTheme === 'dark' ||
        (newTheme === 'system' && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
      root.classList.add('dark');
    } else {
      root.classList.remove('dark');
    }
  };

  const changeTheme = (newTheme: Theme) => {
    setTheme(newTheme);
    localStorage.setItem('theme', newTheme);
    applyTheme(newTheme);
  };

  return { theme, setTheme: changeTheme };
}

// ThemeToggle component
export function ThemeToggle() {
  const { theme, setTheme } = useTheme();

  return (
    <button
      onClick={() => setTheme(theme === 'dark' ? 'light' : 'dark')}
      className="
        p-2 rounded-lg
        bg-gray-100 dark:bg-gray-800
        text-gray-800 dark:text-gray-200
        hover:bg-gray-200 dark:hover:bg-gray-700
        transition-colors
      "
      aria-label="Toggle theme"
    >
      {theme === 'dark' ? <SunIcon /> : <MoonIcon />}
    </button>
  );
}
```

### Dark Mode en Componentes

```tsx
// Todos los componentes deben soportar dark mode
export function Card({ title, children }: CardProps) {
  return (
    <div className="
      bg-white dark:bg-gray-800
      border border-gray-200 dark:border-gray-700
      rounded-xl shadow-sm
      p-6
    ">
      <h2 className="text-lg font-semibold text-gray-900 dark:text-white">
        {title}
      </h2>
      <div className="mt-4 text-gray-600 dark:text-gray-300">
        {children}
      </div>
    </div>
  );
}

// Tabla con dark mode
export function DataTable({ data }: { data: Row[] }) {
  return (
    <table className="w-full">
      <thead>
        <tr className="border-b border-gray-200 dark:border-gray-700">
          <th className="text-left py-3 text-gray-500 dark:text-gray-400">Nombre</th>
          <th className="text-left py-3 text-gray-500 dark:text-gray-400">Email</th>
        </tr>
      </thead>
      <tbody>
        {data.map(row => (
          <tr key={row.id} className="
            border-b border-gray-100 dark:border-gray-800
            hover:bg-gray-50 dark:hover:bg-gray-700/50
            transition-colors
          ">
            <td className="py-3 text-gray-900 dark:text-white">{row.name}</td>
            <td className="py-3 text-gray-600 dark:text-gray-300">{row.email}</td>
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

## Responsive Typography

```tsx
// Tipografia que se adapta
export function Hero() {
  return (
    <section className="py-12 md:py-20 lg:py-28">
      <h1 className="
        text-3xl sm:text-4xl md:text-5xl lg:text-6xl
        font-bold tracking-tight
        text-gray-900 dark:text-white
      ">
        Construye aplicaciones modernas
      </h1>
      <p className="
        mt-4 md:mt-6
        text-base md:text-lg lg:text-xl
        text-gray-600 dark:text-gray-300
        max-w-2xl
      ">
        Descripcion del producto que se adapta al tamaño de pantalla.
      </p>
    </section>
  );
}
```

## Container Queries (Tailwind v3.4+)

```tsx
// Responsive basado en el container, no en el viewport
export function WidgetCard({ children }: { children: React.ReactNode }) {
  return (
    <div className="@container">
      <div className="
        flex flex-col
        @md:flex-row @md:items-center
        @lg:gap-6
        p-4 @md:p-6
      ">
        {children}
      </div>
    </div>
  );
}
```

## Buenas Practicas

1. **Mobile-first siempre** - Estilos base para mobile, agregar con breakpoints
2. **No abusar de breakpoints** - Usar flexbox/grid que se adapten naturalmente
3. **Dark mode desde el inicio** - Es mas dificil agregarlo despues
4. **Usar variables CSS** para colores que cambian con tema
5. **Testear en dispositivos reales** - El responsive del browser no es 100% fiel
6. **Usar `hidden`/`block` con breakpoints** para show/hide

## Errores Comunes

1. **Desktop-first** - Escribir para desktop y luego "arreglar" mobile
2. **Olvidar dark mode en un componente** - Resulta en texto invisible
3. **Usar px fijos** en vez de responsive utilities
4. **No testear entre breakpoints** - El layout se rompe en 800px si solo testeaste 768 y 1024

## Checklist

- [ ] Base styles son para mobile
- [ ] Breakpoints solo agregan/modifican (no base)
- [ ] Dark mode soportado en todos los componentes
- [ ] Navegacion responsive (hamburger menu)
- [ ] Tipografia responsive
- [ ] Imagenes responsive (object-fit, aspect-ratio)
- [ ] Touch targets >= 44px en mobile
- [ ] Testear en 320px, 375px, 768px, 1024px, 1440px

## Links Oficiales

- [Tailwind Responsive Design](https://tailwindcss.com/docs/responsive-design)
- [Tailwind Dark Mode](https://tailwindcss.com/docs/dark-mode)
- [Container Queries](https://tailwindcss.com/docs/responsive-design#container-queries)
