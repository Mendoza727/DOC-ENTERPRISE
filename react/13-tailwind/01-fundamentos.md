# 01 - Fundamentos de Tailwind CSS

## Introducción

Tailwind CSS es un framework CSS utility-first. En lugar de escribir CSS personalizado, aplicas clases utilitarias directamente en el JSX. Cada clase hace una sola cosa (un padding, un color, un tamaño de fuente), y se componen para construir diseños completos.

---

## Paradigma Utility-First

```mermaid
graph LR
    A[CSS Tradicional] --> B["1. Inventar nombre de clase"]
    B --> C["2. Ir al archivo CSS"]
    C --> D["3. Escribir estilos"]
    D --> E["4. Volver al componente"]

    F[Tailwind] --> G["1. Aplicar clases utility"]
    G --> H["2. Listo"]

    style A fill:#f44336,color:#fff
    style F fill:#38bdf8,color:#000
```

### Comparación

```typescript
// CSS tradicional
// .card { padding: 1.5rem; border-radius: 0.5rem; box-shadow: ... }
<div className="card">...</div>

// Tailwind — todo en una línea, sin archivo CSS separado
<div className="p-6 rounded-lg shadow-md bg-white">...</div>
```

---

## Tipografía

```typescript
export function TypographyDemo(): JSX.Element {
  return (
    <div className="space-y-4">
      {/* Tamaños de fuente */}
      <p className="text-xs">Extra small (0.75rem)</p>
      <p className="text-sm">Small (0.875rem)</p>
      <p className="text-base">Base (1rem)</p>
      <p className="text-lg">Large (1.125rem)</p>
      <p className="text-xl">Extra large (1.25rem)</p>
      <p className="text-2xl">2XL (1.5rem)</p>
      <p className="text-4xl">4XL (2.25rem)</p>

      {/* Peso de fuente */}
      <p className="font-light">Light (300)</p>
      <p className="font-normal">Normal (400)</p>
      <p className="font-medium">Medium (500)</p>
      <p className="font-semibold">Semibold (600)</p>
      <p className="font-bold">Bold (700)</p>

      {/* Alineación y decoración */}
      <p className="text-center">Centrado</p>
      <p className="text-right">Derecha</p>
      <p className="underline">Subrayado</p>
      <p className="line-through">Tachado</p>
      <p className="italic">Itálica</p>

      {/* Truncar texto */}
      <p className="truncate w-48">
        Este texto se trunca con puntos suspensivos cuando es muy largo
      </p>
      <p className="line-clamp-2 w-48">
        Este texto se trunca después de exactamente dos líneas de contenido
        sin importar cuánto texto haya
      </p>

      {/* Line height */}
      <p className="leading-tight">Leading tight (1.25)</p>
      <p className="leading-relaxed">Leading relaxed (1.625)</p>

      {/* Letter spacing */}
      <p className="tracking-wide">Tracking wide</p>
      <p className="tracking-tight">Tracking tight</p>
    </div>
  );
}
```

---

## Colores

```typescript
export function ColorsDemo(): JSX.Element {
  return (
    <div className="space-y-2">
      {/* Colores de texto */}
      <p className="text-gray-500">Texto gris 500</p>
      <p className="text-blue-600">Texto azul 600</p>
      <p className="text-red-500">Texto rojo 500</p>
      <p className="text-green-600">Texto verde 600</p>

      {/* Colores de fondo */}
      <div className="bg-blue-100 p-4 rounded">Fondo azul claro</div>
      <div className="bg-blue-600 text-white p-4 rounded">Fondo azul</div>

      {/* Opacidad con / */}
      <div className="bg-blue-600/50 p-4 rounded">50% opacidad</div>
      <div className="bg-black/10 p-4 rounded">Negro 10%</div>

      {/* Bordes */}
      <div className="border border-gray-300 p-4 rounded">Borde gris</div>
      <div className="border-2 border-blue-500 p-4 rounded">Borde azul grueso</div>

      {/* Ring (outline accesible) */}
      <button className="ring-2 ring-blue-500 ring-offset-2 p-2 rounded">
        Con ring
      </button>
    </div>
  );
}
```

---

## Spacing (Margin y Padding)

Tailwind usa un sistema de espaciado basado en multiplicadores de 4px:

| Clase | Valor | Píxeles |
|-------|-------|---------|
| `p-0` | 0 | 0px |
| `p-1` | 0.25rem | 4px |
| `p-2` | 0.5rem | 8px |
| `p-3` | 0.75rem | 12px |
| `p-4` | 1rem | 16px |
| `p-6` | 1.5rem | 24px |
| `p-8` | 2rem | 32px |
| `p-12` | 3rem | 48px |
| `p-16` | 4rem | 64px |

```typescript
// Padding
<div className="p-4">     {/* padding: 1rem (todos) */}
<div className="px-4">    {/* padding horizontal */}
<div className="py-2">    {/* padding vertical */}
<div className="pt-4">    {/* padding-top */}
<div className="pr-2">    {/* padding-right */}

// Margin
<div className="m-4">     {/* margin: 1rem */}
<div className="mx-auto">  {/* margin: 0 auto (centrar) */}
<div className="mt-8">    {/* margin-top: 2rem */}
<div className="-mt-4">   {/* margin-top: -1rem (negativo) */}

// Space between (gap entre hijos)
<div className="space-y-4"> {/* gap vertical entre hijos directos */}
<div className="space-x-2"> {/* gap horizontal entre hijos directos */}
```

---

## Responsive Design

Tailwind usa breakpoints mobile-first. Las clases sin prefijo aplican a todos los tamaños; los prefijos aplican desde ese breakpoint hacia arriba.

| Prefijo | Min-width | Dispositivo |
|---------|-----------|-------------|
| (ninguno) | 0px | Mobile |
| `sm:` | 640px | Tablet small |
| `md:` | 768px | Tablet |
| `lg:` | 1024px | Desktop |
| `xl:` | 1280px | Desktop large |
| `2xl:` | 1536px | Desktop extra large |

```typescript
export function ResponsiveCard(): JSX.Element {
  return (
    <div className={`
      p-4              // Mobile: padding 16px
      sm:p-6           // Tablet: padding 24px
      md:p-8           // Desktop: padding 32px

      text-sm          // Mobile: texto pequeño
      md:text-base     // Desktop: texto normal
      lg:text-lg       // Desktop grande: texto grande

      grid
      grid-cols-1      // Mobile: 1 columna
      sm:grid-cols-2   // Tablet: 2 columnas
      lg:grid-cols-3   // Desktop: 3 columnas
      xl:grid-cols-4   // Desktop grande: 4 columnas
      gap-4
    `}>
      <Card />
      <Card />
      <Card />
      <Card />
    </div>
  );
}
```

---

## Estados (hover, focus, active)

```typescript
export function InteractiveDemo(): JSX.Element {
  return (
    <div className="space-y-4">
      {/* Hover */}
      <button className="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700 transition-colors">
        Hover me
      </button>

      {/* Focus (accesibilidad) */}
      <input
        className="border border-gray-300 rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent"
        placeholder="Focus me"
      />

      {/* Active */}
      <button className="bg-green-600 text-white px-4 py-2 rounded active:scale-95 transition-transform">
        Click me
      </button>

      {/* Disabled */}
      <button className="bg-blue-600 text-white px-4 py-2 rounded disabled:opacity-50 disabled:cursor-not-allowed" disabled>
        Disabled
      </button>

      {/* Group hover (hover en padre afecta hijo) */}
      <div className="group p-4 border rounded hover:bg-gray-50 cursor-pointer transition-colors">
        <h3 className="font-semibold group-hover:text-blue-600 transition-colors">
          Título
        </h3>
        <p className="text-gray-500 group-hover:text-gray-700">
          Pasa el mouse sobre la tarjeta
        </p>
      </div>

      {/* First, last, odd, even (para listas) */}
      <ul className="divide-y divide-gray-200">
        {items.map((item) => (
          <li key={item.id} className="py-2 first:pt-0 last:pb-0 odd:bg-gray-50">
            {item.name}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

## Transiciones y Animaciones

```typescript
export function AnimationsDemo(): JSX.Element {
  return (
    <div className="space-y-4">
      {/* Transición básica */}
      <div className="bg-blue-500 text-white p-4 rounded transition-all duration-300 hover:bg-blue-700 hover:shadow-lg hover:-translate-y-1">
        Hover con transición
      </div>

      {/* Animaciones predefinidas */}
      <div className="animate-bounce">Bounce</div>
      <div className="animate-spin w-8 h-8 border-4 border-blue-500 border-t-transparent rounded-full" />
      <div className="animate-pulse bg-gray-200 h-12 rounded" />

      {/* Duración y timing */}
      <div className="transition-transform duration-500 ease-in-out hover:rotate-12">
        Rotación lenta
      </div>
    </div>
  );
}
```

---

## Tabla de Clases Más Usadas

| Categoría | Clases | Ejemplo |
|-----------|--------|---------|
| Display | `block`, `flex`, `grid`, `hidden` | `flex items-center` |
| Posición | `relative`, `absolute`, `fixed`, `sticky` | `absolute top-0 right-0` |
| Width/Height | `w-full`, `h-screen`, `max-w-md` | `w-full max-w-lg` |
| Border | `border`, `rounded-lg`, `divide-y` | `border border-gray-200 rounded` |
| Shadow | `shadow-sm`, `shadow-md`, `shadow-lg` | `shadow-md` |
| Overflow | `overflow-hidden`, `overflow-auto` | `overflow-y-auto` |
| Cursor | `cursor-pointer`, `cursor-not-allowed` | `cursor-pointer` |
| Z-index | `z-10`, `z-50`, `z-auto` | `z-50` |

---

## Ejercicios Propuestos

1. **Básico:** Crea una tarjeta de perfil con foto, nombre, bio y botones usando solo Tailwind
2. **Intermedio:** Implementa un navbar responsive que colapse en mobile (hamburger menu)
3. **Avanzado:** Crea un hero section con gradient, texto responsive y animaciones hover
4. **Experto:** Construye una landing page completa (hero, features, testimonials, footer) sin CSS personalizado

## Checklist

- [ ] Entender el sistema de espaciado (múltiplos de 4px)
- [ ] Dominar clases de tipografía y colores
- [ ] Implementar diseños responsive con breakpoints
- [ ] Usar estados (hover, focus, active, disabled)
- [ ] Aplicar transiciones y animaciones
- [ ] Usar group-hover para interacciones complejas
- [ ] Entender mobile-first design

## FAQ

**¿No genera un CSS enorme?**
No en producción. Tailwind purga automáticamente las clases no usadas. El CSS final suele ser 5-15 KB gzipped.

**¿Cómo memorizo tantas clases?**
No necesitas memorizarlas. Usa la extensión Tailwind CSS IntelliSense en VS Code para autocompletado.

## Enlaces

- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [Tailwind CSS Cheat Sheet](https://nerdcave.com/tailwind-cheat-sheet)
- [Tailwind CSS IntelliSense (VS Code)](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)

---
> Siguiente: [02 - Layout y Spacing](./02-layout-spacing.md)
