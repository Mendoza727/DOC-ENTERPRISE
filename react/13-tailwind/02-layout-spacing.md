# 02 - Layout y Spacing con Tailwind

## Introducción

Tailwind CSS ofrece un sistema completo de utilidades para layout basado en Flexbox y CSS Grid. Este documento cubre los patrones de layout más comunes en aplicaciones React.

---

## Flexbox

### Clases Principales

| Clase | CSS equivalente | Uso |
|-------|----------------|-----|
| `flex` | `display: flex` | Activar flexbox |
| `flex-row` | `flex-direction: row` | Horizontal (default) |
| `flex-col` | `flex-direction: column` | Vertical |
| `items-center` | `align-items: center` | Centrar verticalmente |
| `items-start` | `align-items: flex-start` | Alinear arriba |
| `justify-center` | `justify-content: center` | Centrar horizontalmente |
| `justify-between` | `justify-content: space-between` | Espacio entre elementos |
| `justify-end` | `justify-content: flex-end` | Alinear al final |
| `gap-4` | `gap: 1rem` | Espacio entre hijos |
| `flex-wrap` | `flex-wrap: wrap` | Permitir wrap |
| `flex-1` | `flex: 1 1 0%` | Crecer para llenar espacio |
| `flex-shrink-0` | `flex-shrink: 0` | No encoger |

### Patrones Comunes

```typescript
// Navbar horizontal
export function Navbar(): JSX.Element {
  return (
    <nav className="flex items-center justify-between px-6 py-4 bg-white shadow-sm">
      <div className="text-xl font-bold text-blue-600">Logo</div>

      <div className="flex items-center gap-6">
        <a href="/" className="text-gray-600 hover:text-blue-600">Inicio</a>
        <a href="/about" className="text-gray-600 hover:text-blue-600">About</a>
        <a href="/contact" className="text-gray-600 hover:text-blue-600">Contacto</a>
      </div>

      <div className="flex items-center gap-2">
        <button className="px-4 py-2 text-blue-600 border border-blue-600 rounded hover:bg-blue-50">
          Login
        </button>
        <button className="px-4 py-2 text-white bg-blue-600 rounded hover:bg-blue-700">
          Sign Up
        </button>
      </div>
    </nav>
  );
}

// Centrar vertical y horizontalmente
export function CenteredContent(): JSX.Element {
  return (
    <div className="flex items-center justify-center min-h-screen bg-gray-100">
      <div className="p-8 bg-white rounded-lg shadow-md max-w-md w-full">
        <h1 className="text-2xl font-bold text-center">Centrado</h1>
      </div>
    </div>
  );
}

// Layout con sidebar
export function DashboardLayout({ children }: { children: React.ReactNode }): JSX.Element {
  return (
    <div className="flex min-h-screen">
      {/* Sidebar fija */}
      <aside className="w-64 bg-gray-900 text-white flex-shrink-0">
        <div className="p-6">
          <h2 className="text-lg font-semibold">Dashboard</h2>
        </div>
        <nav className="flex flex-col gap-1 px-3">
          <a href="#" className="px-3 py-2 rounded hover:bg-gray-800">Inicio</a>
          <a href="#" className="px-3 py-2 rounded hover:bg-gray-800">Usuarios</a>
          <a href="#" className="px-3 py-2 rounded hover:bg-gray-800">Reportes</a>
        </nav>
      </aside>

      {/* Contenido principal que crece */}
      <main className="flex-1 p-6 bg-gray-50 overflow-auto">
        {children}
      </main>
    </div>
  );
}

// Stack vertical con separación
export function FormLayout(): JSX.Element {
  return (
    <form className="flex flex-col gap-4 max-w-md mx-auto p-6">
      <input className="border rounded px-3 py-2" placeholder="Nombre" />
      <input className="border rounded px-3 py-2" placeholder="Email" />
      <textarea className="border rounded px-3 py-2" placeholder="Mensaje" rows={4} />
      <button className="bg-blue-600 text-white py-2 rounded hover:bg-blue-700">
        Enviar
      </button>
    </form>
  );
}

// Fila con elementos de diferentes anchos
export function MediaRow(): JSX.Element {
  return (
    <div className="flex gap-4 items-start">
      {/* Imagen fija */}
      <img
        src="/avatar.jpg"
        alt="Avatar"
        className="w-12 h-12 rounded-full flex-shrink-0"
      />
      {/* Texto que crece */}
      <div className="flex-1 min-w-0">
        <h3 className="font-semibold truncate">Nombre del usuario</h3>
        <p className="text-gray-500 text-sm line-clamp-2">
          Este es un texto largo que se truncará si es necesario
        </p>
      </div>
      {/* Botón fijo */}
      <button className="px-3 py-1 text-sm border rounded flex-shrink-0">
        Ver
      </button>
    </div>
  );
}
```

---

## CSS Grid

### Clases Principales

| Clase | CSS equivalente | Uso |
|-------|----------------|-----|
| `grid` | `display: grid` | Activar grid |
| `grid-cols-3` | `grid-template-columns: repeat(3, 1fr)` | 3 columnas iguales |
| `grid-cols-[200px_1fr]` | Custom columns | Arbitrario |
| `grid-rows-2` | `grid-template-rows: repeat(2, 1fr)` | 2 filas |
| `col-span-2` | `grid-column: span 2` | Ocupar 2 columnas |
| `row-span-2` | `grid-row: span 2` | Ocupar 2 filas |
| `gap-4` | `gap: 1rem` | Espacio entre celdas |

### Patrones de Grid

```typescript
// Grid de tarjetas responsive
export function ProductGrid(): JSX.Element {
  return (
    <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6 p-6">
      {products.map((product) => (
        <div key={product.id} className="bg-white rounded-lg shadow-md overflow-hidden">
          <img
            src={product.image}
            alt={product.name}
            className="w-full h-48 object-cover"
          />
          <div className="p-4">
            <h3 className="font-semibold text-lg">{product.name}</h3>
            <p className="text-gray-500 mt-1">${product.price}</p>
          </div>
        </div>
      ))}
    </div>
  );
}

// Dashboard grid con áreas de diferentes tamaños
export function DashboardGrid(): JSX.Element {
  return (
    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4 p-6">
      {/* Tarjetas de stats: 1 columna cada una */}
      <div className="bg-white p-6 rounded-lg shadow-sm">
        <p className="text-sm text-gray-500">Usuarios</p>
        <p className="text-3xl font-bold text-blue-600">1,234</p>
      </div>
      <div className="bg-white p-6 rounded-lg shadow-sm">
        <p className="text-sm text-gray-500">Ventas</p>
        <p className="text-3xl font-bold text-green-600">$45,678</p>
      </div>
      <div className="bg-white p-6 rounded-lg shadow-sm">
        <p className="text-sm text-gray-500">Pedidos</p>
        <p className="text-3xl font-bold text-orange-600">567</p>
      </div>
      <div className="bg-white p-6 rounded-lg shadow-sm">
        <p className="text-sm text-gray-500">Conversión</p>
        <p className="text-3xl font-bold text-purple-600">3.4%</p>
      </div>

      {/* Gráfico principal: ocupa 3 columnas */}
      <div className="bg-white p-6 rounded-lg shadow-sm lg:col-span-3">
        <h3 className="font-semibold mb-4">Ventas Mensuales</h3>
        <div className="h-64 bg-gray-100 rounded flex items-center justify-center">
          Gráfico aquí
        </div>
      </div>

      {/* Panel lateral: 1 columna */}
      <div className="bg-white p-6 rounded-lg shadow-sm">
        <h3 className="font-semibold mb-4">Actividad Reciente</h3>
        <div className="space-y-3">
          <p className="text-sm">Usuario registrado</p>
          <p className="text-sm">Venta completada</p>
          <p className="text-sm">Reporte generado</p>
        </div>
      </div>
    </div>
  );
}

// Layout Holy Grail con Grid
export function HolyGrailLayout(): JSX.Element {
  return (
    <div className="grid grid-rows-[auto_1fr_auto] min-h-screen">
      <header className="bg-white shadow-sm p-4">Header</header>

      <div className="grid grid-cols-[250px_1fr_200px]">
        <aside className="bg-gray-50 p-4 border-r">Sidebar</aside>
        <main className="p-6">Contenido Principal</main>
        <aside className="bg-gray-50 p-4 border-l">Panel Derecho</aside>
      </div>

      <footer className="bg-gray-800 text-white p-4">Footer</footer>
    </div>
  );
}
```

---

## Sizing (Width y Height)

```typescript
// Width
<div className="w-full">     {/* 100% */}
<div className="w-1/2">      {/* 50% */}
<div className="w-1/3">      {/* 33.33% */}
<div className="w-64">       {/* 16rem = 256px */}
<div className="w-screen">   {/* 100vw */}
<div className="max-w-md">   {/* max-width: 28rem */}
<div className="max-w-lg">   {/* max-width: 32rem */}
<div className="max-w-xl">   {/* max-width: 36rem */}
<div className="max-w-7xl">  {/* max-width: 80rem */}
<div className="min-w-0">    {/* min-width: 0 (para truncate en flex) */}

// Height
<div className="h-screen">   {/* 100vh */}
<div className="min-h-screen"> {/* min-height: 100vh */}
<div className="h-64">       {/* 16rem */}
<div className="h-full">     {/* 100% */}

// Aspect ratio
<div className="aspect-video">  {/* 16:9 */}
<div className="aspect-square"> {/* 1:1 */}
```

---

## Container

```typescript
// Container centrado con padding responsive
export function PageLayout({ children }: { children: React.ReactNode }): JSX.Element {
  return (
    <div className="container mx-auto px-4 sm:px-6 lg:px-8">
      {children}
    </div>
  );
}

// Alternativa con max-w
export function ContentWrapper({ children }: { children: React.ReactNode }): JSX.Element {
  return (
    <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      {children}
    </div>
  );
}
```

---

## Diagrama: Flex vs Grid

```mermaid
graph TD
    A[Layout] --> B{Dirección?}
    B -->|Una dimensión| C[Flexbox]
    B -->|Dos dimensiones| D[CSS Grid]

    C --> C1["flex + flex-row (horizontal)"]
    C --> C2["flex + flex-col (vertical)"]
    C --> C3[Navbar, botones, media objects]

    D --> D1[grid + grid-cols-N]
    D --> D2[col-span, row-span]
    D --> D3[Layouts complejos, dashboards, galleries]

    style C fill:#4CAF50,color:#fff
    style D fill:#2196F3,color:#fff
```

---

## Ejercicios Propuestos

1. **Básico:** Crea un navbar responsive con flex que colapse items en mobile
2. **Intermedio:** Implementa un dashboard grid con 4 stat cards + gráfico + sidebar
3. **Avanzado:** Crea un layout Holy Grail responsive que colapse sidebars en mobile
4. **Experto:** Construye un Masonry layout con CSS Grid y auto-rows

## Checklist

- [ ] Dominar flex para layouts unidimensionales
- [ ] Usar grid para layouts bidimensionales
- [ ] Implementar responsive design con breakpoints
- [ ] Usar container/max-w para centrar contenido
- [ ] Aplicar gap correctamente en flex y grid
- [ ] Manejar overflow y min-w-0 para truncate
- [ ] Usar col-span/row-span para layouts complejos

## FAQ

**¿Flex o Grid?**
Flex para una dimensión (navbar, listas, botones). Grid para dos dimensiones (dashboards, galleries, layouts complejos). A menudo se combinan.

**¿Cómo hago un sidebar que se oculte en mobile?**
`hidden md:block` oculta en mobile y muestra desde tablet. Agrega un botón hamburger con `md:hidden`.

## Enlaces

- [Tailwind Flexbox](https://tailwindcss.com/docs/flex)
- [Tailwind Grid](https://tailwindcss.com/docs/grid-template-columns)

---
> Siguiente: [03 - Componentes con Tailwind](./03-componentes-tailwind.md)
