# 05 - shadcn/ui

## Introducción

shadcn/ui no es una librería de componentes tradicional: es una colección de componentes copiables que se instalan directamente en tu proyecto. Basado en Radix UI primitives y Tailwind CSS, ofrece componentes accesibles, personalizables y sin dependencia de versiones. Es la solución más popular en el ecosistema React/Next.js en 2026.

---

## Diagrama de Arquitectura

```mermaid
graph TD
    A[shadcn/ui CLI] --> B[Copia componentes a tu proyecto]
    B --> C[src/components/ui/]
    D[Radix UI Primitives] --> C
    E[Tailwind CSS] --> C
    F[class-variance-authority] --> C
    G[tailwind-merge] --> C

    C --> H[Personalización total]
    C --> I[Sin versiones que rompen]
    C --> J[Tu código, tu control]

    style A fill:#000,color:#fff
    style C fill:#4CAF50,color:#fff
```

---

## Instalación

```bash
# Inicializar shadcn/ui en el proyecto
npx shadcn@latest init

# Responder a las preguntas:
# - TypeScript? Yes
# - Style? Default
# - Base color? Slate
# - CSS variables? Yes
# - tailwind.config location
# - Components alias: @/components
# - Utils alias: @/lib/utils
```

### Agregar Componentes

```bash
# Instalar componentes individuales (se copian a tu proyecto)
npx shadcn@latest add button
npx shadcn@latest add card
npx shadcn@latest add input
npx shadcn@latest add dialog
npx shadcn@latest add dropdown-menu
npx shadcn@latest add table
npx shadcn@latest add form    # Incluye React Hook Form + Zod
npx shadcn@latest add toast

# Instalar varios a la vez
npx shadcn@latest add button card input dialog table
```

---

## Componentes en tu Proyecto

Después de instalar, los componentes viven en tu código:

```
src/
  components/
    ui/
      button.tsx       ← Tu código, personalizable
      card.tsx
      input.tsx
      dialog.tsx
      dropdown-menu.tsx
      table.tsx
  lib/
    utils.ts           ← Función cn() para merge de clases
```

---

## La Función cn()

```typescript
// src/lib/utils.ts
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

/**
 * cn() combina clsx (condicionales) + twMerge (resuelve conflictos de Tailwind).
 * Ejemplo: cn("p-4 p-8") → "p-8" (twMerge elimina conflictos)
 */
export function cn(...inputs: ClassValue[]): string {
  return twMerge(clsx(inputs));
}
```

---

## Uso de Componentes

### Button

```typescript
import { Button } from '@/components/ui/button';

export function Actions(): JSX.Element {
  return (
    <div className="flex gap-2">
      <Button>Default</Button>
      <Button variant="destructive">Eliminar</Button>
      <Button variant="outline">Cancelar</Button>
      <Button variant="secondary">Secundario</Button>
      <Button variant="ghost">Ghost</Button>
      <Button variant="link">Link</Button>
      <Button size="sm">Pequeño</Button>
      <Button size="lg">Grande</Button>
      <Button disabled>Deshabilitado</Button>
    </div>
  );
}
```

### Card

```typescript
import {
  Card,
  CardContent,
  CardDescription,
  CardFooter,
  CardHeader,
  CardTitle,
} from '@/components/ui/card';
import { Button } from '@/components/ui/button';

export function UserCard({ user }: { user: User }): JSX.Element {
  return (
    <Card>
      <CardHeader>
        <CardTitle>{user.name}</CardTitle>
        <CardDescription>{user.email}</CardDescription>
      </CardHeader>
      <CardContent>
        <p>Rol: {user.role}</p>
        <p>Registrado: {user.createdAt}</p>
      </CardContent>
      <CardFooter className="flex justify-between">
        <Button variant="outline">Editar</Button>
        <Button variant="destructive">Eliminar</Button>
      </CardFooter>
    </Card>
  );
}
```

### Dialog (Modal)

```typescript
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogFooter,
  DialogHeader,
  DialogTitle,
  DialogTrigger,
} from '@/components/ui/dialog';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';

export function CreateUserDialog(): JSX.Element {
  return (
    <Dialog>
      {/* DialogTrigger abre el diálogo al hacer click */}
      <DialogTrigger asChild>
        <Button>Crear Usuario</Button>
      </DialogTrigger>

      <DialogContent className="sm:max-w-[425px]">
        <DialogHeader>
          <DialogTitle>Nuevo Usuario</DialogTitle>
          <DialogDescription>
            Completa los campos para crear un nuevo usuario.
          </DialogDescription>
        </DialogHeader>

        <div className="grid gap-4 py-4">
          <div className="grid grid-cols-4 items-center gap-4">
            <Label htmlFor="name" className="text-right">Nombre</Label>
            <Input id="name" className="col-span-3" />
          </div>
          <div className="grid grid-cols-4 items-center gap-4">
            <Label htmlFor="email" className="text-right">Email</Label>
            <Input id="email" type="email" className="col-span-3" />
          </div>
        </div>

        <DialogFooter>
          <Button type="submit">Crear</Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  );
}
```

---

## Formularios con shadcn/ui + React Hook Form + Zod

```bash
npx shadcn@latest add form input select
```

```typescript
import { zodResolver } from '@hookform/resolvers/zod';
import { useForm } from 'react-hook-form';
import { z } from 'zod';
import { Button } from '@/components/ui/button';
import {
  Form,
  FormControl,
  FormDescription,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from '@/components/ui/form';
import { Input } from '@/components/ui/input';

const schema = z.object({
  username: z.string().min(2, 'Mínimo 2 caracteres'),
  email: z.string().email('Email inválido'),
});

type FormData = z.infer<typeof schema>;

export function UserForm(): JSX.Element {
  const form = useForm<FormData>({
    resolver: zodResolver(schema),
    defaultValues: { username: '', email: '' },
  });

  const onSubmit = (data: FormData) => console.log(data);

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-6">
        <FormField
          control={form.control}
          name="username"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Nombre de usuario</FormLabel>
              <FormControl>
                <Input placeholder="johndoe" {...field} />
              </FormControl>
              <FormDescription>
                Este será tu nombre público.
              </FormDescription>
              <FormMessage />
            </FormItem>
          )}
        />

        <FormField
          control={form.control}
          name="email"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Email</FormLabel>
              <FormControl>
                <Input placeholder="john@example.com" {...field} />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />

        <Button type="submit">Enviar</Button>
      </form>
    </Form>
  );
}
```

---

## Personalización

Como los componentes son tu código, puedes modificarlos directamente:

```typescript
// src/components/ui/button.tsx — PERSONALIZADO
import { cva, type VariantProps } from 'class-variance-authority';
import { cn } from '@/lib/utils';

// cva define variantes CSS con Tailwind
const buttonVariants = cva(
  // Base styles
  'inline-flex items-center justify-center rounded-md text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 disabled:pointer-events-none disabled:opacity-50',
  {
    variants: {
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive: 'bg-destructive text-destructive-foreground hover:bg-destructive/90',
        outline: 'border border-input bg-background hover:bg-accent hover:text-accent-foreground',
        secondary: 'bg-secondary text-secondary-foreground hover:bg-secondary/80',
        ghost: 'hover:bg-accent hover:text-accent-foreground',
        link: 'text-primary underline-offset-4 hover:underline',
        // AGREGAR tu propia variante
        success: 'bg-green-600 text-white hover:bg-green-700',
      },
      size: {
        default: 'h-10 px-4 py-2',
        sm: 'h-9 rounded-md px-3',
        lg: 'h-11 rounded-md px-8',
        icon: 'h-10 w-10',
      },
    },
    defaultVariants: {
      variant: 'default',
      size: 'default',
    },
  }
);

export { buttonVariants };
```

---

## Tabla: shadcn/ui vs MUI vs Ant Design

| Característica | shadcn/ui | Material UI | Ant Design |
|----------------|-----------|-------------|------------|
| Enfoque | Copiable | Librería npm | Librería npm |
| Estilado | Tailwind CSS | Emotion CSS-in-JS | CSS/Less |
| Personalización | Total (tu código) | Theme + sx | Theme + ConfigProvider |
| Bundle size | Solo lo que usas | Grande (~80KB) | Grande (~100KB) |
| Server Components | Compatible | Parcial | Parcial |
| Accesibilidad | Radix (excelente) | Buena | Buena |
| Actualizaciones | Tú decides | Puede romper | Puede romper |
| Design system | Neutro | Material Design | Ant Design |

---

## Ejercicios Propuestos

1. **Básico:** Instala shadcn/ui e implementa una página con Card, Button y Input
2. **Intermedio:** Crea un formulario con Form + Zod + validación y Dialog de confirmación
3. **Avanzado:** Construye un dashboard con Sidebar (Sheet), Table con paginación y DropdownMenu
4. **Experto:** Crea un componente personalizado que extienda el sistema de variantes con cva

## Checklist

- [ ] Inicializar shadcn/ui en el proyecto
- [ ] Instalar componentes básicos (button, card, input)
- [ ] Entender la función cn() (clsx + twMerge)
- [ ] Usar Form con React Hook Form + Zod
- [ ] Crear Dialog para modales
- [ ] Personalizar componentes modificando el código fuente
- [ ] Agregar variantes personalizadas con cva

## FAQ

**¿shadcn/ui es una librería?**
No en el sentido tradicional. Es una colección de componentes que se copian a tu proyecto. No instalas un paquete npm que se actualiza.

**¿Puedo usar shadcn/ui sin Tailwind?**
No. Tailwind CSS es un requisito. Los componentes están construidos con utilidades de Tailwind.

**¿Qué es Radix UI?**
Son primitives headless (sin estilos) que manejan la lógica, accesibilidad y comportamiento de componentes complejos (Dialog, DropdownMenu, etc.). shadcn/ui les agrega los estilos.

## Enlaces

- [shadcn/ui Docs](https://ui.shadcn.com/)
- [Radix UI](https://www.radix-ui.com/)
- [cva - Class Variance Authority](https://cva.style/docs)

---
> Siguiente: [06 - Comparativa](./06-comparativa.md)
