# 05 - Server Actions y Formularios

[← Anterior: Formularios Avanzados](./04-formularios-avanzados.md) | [Volver al indice →](./README.md)

---

## Explicacion Teorica

Los **Server Actions** son una caracteristica de Next.js (a partir de la version 14) que permite ejecutar funciones del servidor directamente desde componentes de React. En el contexto de formularios, esto significa que puedes procesar datos del formulario, validarlos, guardarlos en base de datos y manejar errores **sin necesidad de crear rutas API separadas**. Los Server Actions funcionan con el elemento nativo `<form>` de HTML y soportan **progressive enhancement**, lo que significa que el formulario funciona incluso sin JavaScript en el cliente.

### Flujo de un Server Action

```mermaid
sequenceDiagram
    participant U as Usuario
    participant C as Cliente (Browser)
    participant S as Servidor (Next.js)
    participant DB as Base de Datos

    U->>C: Llena formulario y envia
    C->>S: POST con FormData (o fetch)
    S->>S: Ejecuta Server Action
    S->>S: Valida datos con Zod
    alt Validacion exitosa
        S->>DB: Guarda datos
        DB-->>S: Confirmacion
        S-->>C: Retorna estado exitoso
        C->>C: revalidatePath / redirect
    else Validacion falla
        S-->>C: Retorna errores
        C->>C: Muestra errores en UI
    end
    C-->>U: Feedback visual
```

### Diferencia con API Routes

```mermaid
graph LR
    subgraph API Routes Tradicional
        A1[Formulario] --> B1[fetch /api/endpoint]
        B1 --> C1[Route Handler]
        C1 --> D1[Logica de servidor]
    end

    subgraph Server Actions
        A2[Formulario] --> B2[action={serverAction}]
        B2 --> C2[Funcion del servidor directa]
    end

    style A2 fill:#4CAF50,color:#fff
    style C2 fill:#4CAF50,color:#fff
```

---

## Cuando Usar y Cuando NO Usar

### Usar Server Actions cuando:

- Trabajas con Next.js App Router (version 14+)
- Necesitas mutaciones de datos (crear, actualizar, eliminar)
- Quieres progressive enhancement (funcionar sin JS)
- Formularios que interactuan directamente con la base de datos
- Validacion que debe ejecutarse en el servidor
- Quieres reducir la cantidad de codigo en el cliente

### NO usar Server Actions cuando:

- No usas Next.js o usas Pages Router
- Necesitas actualizaciones en tiempo real (usar WebSockets)
- La logica es puramente del cliente (calculos, UI)
- Necesitas una API publica que otros clientes consuman
- El formulario requiere interaccion intensa del cliente (drag & drop)

---

## Ventajas y Desventajas

| Ventajas | Desventajas |
|----------|-------------|
| Sin API routes separados | Solo funciona con Next.js App Router |
| Progressive enhancement nativo | Curva de aprendizaje (paradigma nuevo) |
| Menos codigo boilerplate | Depuracion mas compleja |
| Validacion en servidor integrada | Latencia de red en cada accion |
| Seguridad (logica en servidor) | No apto para interacciones en tiempo real |
| Revalidacion automatica de cache | Limitaciones con archivos grandes |
| TypeScript end-to-end | Requiere entender Client vs Server Components |
| Integra con useFormState/useFormStatus | |

---

## Ejemplo Simple: Server Action Basico

```tsx
// app/contacto/actions.ts
'use server';

import { z } from 'zod';
import { revalidatePath } from 'next/cache';

const contactoSchema = z.object({
  nombre: z.string().min(2, 'Nombre requerido'),
  email: z.string().email('Email invalido'),
  mensaje: z.string().min(10, 'Minimo 10 caracteres').max(500, 'Maximo 500 caracteres'),
});

export type ContactoState = {
  errors?: {
    nombre?: string[];
    email?: string[];
    mensaje?: string[];
    _form?: string[];
  };
  success?: boolean;
  message?: string;
};

export async function enviarContacto(
  prevState: ContactoState,
  formData: FormData
): Promise<ContactoState> {
  // 1. Extraer y validar datos
  const rawData = {
    nombre: formData.get('nombre'),
    email: formData.get('email'),
    mensaje: formData.get('mensaje'),
  };

  const resultado = contactoSchema.safeParse(rawData);

  if (!resultado.success) {
    return {
      errors: resultado.error.flatten().fieldErrors,
      success: false,
    };
  }

  // 2. Procesar datos (guardar en DB, enviar email, etc.)
  try {
    // Simular guardado en base de datos
    await guardarEnBaseDeDatos(resultado.data);

    // Simular envio de email
    await enviarEmailNotificacion(resultado.data);

    // 3. Revalidar cache si es necesario
    revalidatePath('/contacto');

    return {
      success: true,
      message: 'Mensaje enviado correctamente',
    };
  } catch (error) {
    return {
      errors: {
        _form: ['Error al enviar el mensaje. Intenta de nuevo.'],
      },
      success: false,
    };
  }
}

async function guardarEnBaseDeDatos(data: z.infer<typeof contactoSchema>) {
  // Logica de base de datos
  console.log('Guardando:', data);
}

async function enviarEmailNotificacion(data: z.infer<typeof contactoSchema>) {
  // Logica de email
  console.log('Enviando email sobre:', data.nombre);
}
```

```tsx
// app/contacto/page.tsx
'use client';

import { useActionState } from 'react';
import { enviarContacto, type ContactoState } from './actions';
import { SubmitButton } from './submit-button';

const initialState: ContactoState = {
  errors: {},
  success: false,
  message: '',
};

export default function PaginaContacto() {
  const [state, formAction] = useActionState(enviarContacto, initialState);

  return (
    <div>
      <h1>Contacto</h1>

      {state.success && (
        <div className="success-message" role="alert">
          {state.message}
        </div>
      )}

      {state.errors?._form && (
        <div className="error-general" role="alert">
          {state.errors._form.map((error) => (
            <p key={error}>{error}</p>
          ))}
        </div>
      )}

      <form action={formAction}>
        <div>
          <label htmlFor="nombre">Nombre</label>
          <input id="nombre" name="nombre" type="text" required />
          {state.errors?.nombre && (
            <span role="alert">{state.errors.nombre[0]}</span>
          )}
        </div>

        <div>
          <label htmlFor="email">Email</label>
          <input id="email" name="email" type="email" required />
          {state.errors?.email && (
            <span role="alert">{state.errors.email[0]}</span>
          )}
        </div>

        <div>
          <label htmlFor="mensaje">Mensaje</label>
          <textarea id="mensaje" name="mensaje" rows={4} required />
          {state.errors?.mensaje && (
            <span role="alert">{state.errors.mensaje[0]}</span>
          )}
        </div>

        {/* Boton con estado de carga via useFormStatus */}
        <SubmitButton />
      </form>
    </div>
  );
}
```

```tsx
// app/contacto/submit-button.tsx
'use client';

import { useFormStatus } from 'react-dom';

export function SubmitButton() {
  // useFormStatus DEBE estar dentro de un <form>
  // y en un componente hijo (no en el mismo componente del form)
  const { pending } = useFormStatus();

  return (
    <button type="submit" disabled={pending}>
      {pending ? 'Enviando...' : 'Enviar Mensaje'}
    </button>
  );
}
```

---

## useFormStatus: Estado del Formulario

`useFormStatus` proporciona informacion sobre el estado de envio del formulario padre. **Debe usarse en un componente hijo** del `<form>`, no en el mismo componente.

```tsx
'use client';

import { useFormStatus } from 'react-dom';

// Componente reutilizable para botones de formulario
export function FormButton({
  children,
  loadingText = 'Procesando...',
  className = '',
}: {
  children: React.ReactNode;
  loadingText?: string;
  className?: string;
}) {
  const { pending, data, method, action } = useFormStatus();

  return (
    <button
      type="submit"
      disabled={pending}
      className={`${className} ${pending ? 'loading' : ''}`}
      aria-busy={pending}
    >
      {pending ? (
        <>
          <span className="spinner" aria-hidden="true" />
          {loadingText}
        </>
      ) : (
        children
      )}
    </button>
  );
}

// Componente para deshabilitar campos durante el envio
export function FormFieldset({ children }: { children: React.ReactNode }) {
  const { pending } = useFormStatus();

  return (
    <fieldset disabled={pending} className={pending ? 'opacity-50' : ''}>
      {children}
    </fieldset>
  );
}
```

---

## Ejemplo Empresarial: CRUD Completo con Server Actions

```tsx
// lib/schemas/producto.ts
import { z } from 'zod';

export const productoSchema = z.object({
  nombre: z.string().min(3, 'Minimo 3 caracteres').max(100),
  descripcion: z.string().min(10).max(1000),
  precio: z.coerce.number().positive('El precio debe ser positivo'),
  stock: z.coerce.number().int().min(0, 'Stock no puede ser negativo'),
  categoria: z.enum(['electronica', 'ropa', 'hogar', 'deportes']),
  activo: z.coerce.boolean().default(true),
  sku: z.string().regex(/^[A-Z]{2,4}-[0-9]{4,6}$/, 'Formato: XX-0000'),
});

export type ProductoInput = z.infer<typeof productoSchema>;
```

```tsx
// app/productos/actions.ts
'use server';

import { revalidatePath } from 'next/cache';
import { redirect } from 'next/navigation';
import { productoSchema, type ProductoInput } from '@/lib/schemas/producto';

// Tipo para el estado del formulario
export type ProductoActionState = {
  errors?: Record<string, string[]>;
  success?: boolean;
  message?: string;
  data?: ProductoInput;
};

// CREAR producto
export async function crearProducto(
  prevState: ProductoActionState,
  formData: FormData
): Promise<ProductoActionState> {
  const rawData = Object.fromEntries(formData.entries());
  const resultado = productoSchema.safeParse(rawData);

  if (!resultado.success) {
    return {
      errors: resultado.error.flatten().fieldErrors,
      success: false,
      data: rawData as unknown as ProductoInput,
    };
  }

  try {
    // Simular insercion en base de datos
    // const producto = await db.producto.create({ data: resultado.data });

    revalidatePath('/productos');
    redirect('/productos');
  } catch (error) {
    return {
      errors: { _form: ['Error al crear el producto'] },
      success: false,
    };
  }
}

// ACTUALIZAR producto
export async function actualizarProducto(
  id: string,
  prevState: ProductoActionState,
  formData: FormData
): Promise<ProductoActionState> {
  const rawData = Object.fromEntries(formData.entries());
  const resultado = productoSchema.safeParse(rawData);

  if (!resultado.success) {
    return {
      errors: resultado.error.flatten().fieldErrors,
      success: false,
    };
  }

  try {
    // await db.producto.update({ where: { id }, data: resultado.data });

    revalidatePath('/productos');
    revalidatePath(`/productos/${id}`);

    return {
      success: true,
      message: 'Producto actualizado correctamente',
    };
  } catch (error) {
    return {
      errors: { _form: ['Error al actualizar'] },
      success: false,
    };
  }
}

// ELIMINAR producto
export async function eliminarProducto(id: string): Promise<void> {
  try {
    // await db.producto.delete({ where: { id } });
    revalidatePath('/productos');
  } catch (error) {
    throw new Error('Error al eliminar el producto');
  }
}

// TOGGLE activo/inactivo
export async function toggleProductoActivo(
  id: string,
  activo: boolean
): Promise<void> {
  // await db.producto.update({ where: { id }, data: { activo } });
  revalidatePath('/productos');
}
```

```tsx
// app/productos/nuevo/page.tsx
'use client';

import { useActionState } from 'react';
import { crearProducto, type ProductoActionState } from '../actions';
import { FormButton, FormFieldset } from '@/components/form-helpers';

const initialState: ProductoActionState = {};

export default function NuevoProducto() {
  const [state, formAction] = useActionState(crearProducto, initialState);

  return (
    <div>
      <h1>Nuevo Producto</h1>

      {state.errors?._form && (
        <div className="error-banner" role="alert">
          {state.errors._form.join(', ')}
        </div>
      )}

      <form action={formAction}>
        <FormFieldset>
          <div>
            <label htmlFor="nombre">Nombre</label>
            <input
              id="nombre"
              name="nombre"
              defaultValue={state.data?.nombre ?? ''}
              required
            />
            {state.errors?.nombre && (
              <span role="alert">{state.errors.nombre[0]}</span>
            )}
          </div>

          <div>
            <label htmlFor="descripcion">Descripcion</label>
            <textarea
              id="descripcion"
              name="descripcion"
              defaultValue={state.data?.descripcion ?? ''}
              rows={4}
              required
            />
            {state.errors?.descripcion && (
              <span role="alert">{state.errors.descripcion[0]}</span>
            )}
          </div>

          <div>
            <label htmlFor="precio">Precio</label>
            <input
              id="precio"
              name="precio"
              type="number"
              step="0.01"
              defaultValue={state.data?.precio ?? ''}
              required
            />
            {state.errors?.precio && (
              <span role="alert">{state.errors.precio[0]}</span>
            )}
          </div>

          <div>
            <label htmlFor="stock">Stock</label>
            <input
              id="stock"
              name="stock"
              type="number"
              defaultValue={state.data?.stock ?? 0}
              required
            />
            {state.errors?.stock && (
              <span role="alert">{state.errors.stock[0]}</span>
            )}
          </div>

          <div>
            <label htmlFor="sku">SKU</label>
            <input
              id="sku"
              name="sku"
              defaultValue={state.data?.sku ?? ''}
              placeholder="XX-0000"
              required
            />
            {state.errors?.sku && (
              <span role="alert">{state.errors.sku[0]}</span>
            )}
          </div>

          <div>
            <label htmlFor="categoria">Categoria</label>
            <select id="categoria" name="categoria" defaultValue={state.data?.categoria ?? ''}>
              <option value="">Seleccionar...</option>
              <option value="electronica">Electronica</option>
              <option value="ropa">Ropa</option>
              <option value="hogar">Hogar</option>
              <option value="deportes">Deportes</option>
            </select>
            {state.errors?.categoria && (
              <span role="alert">{state.errors.categoria[0]}</span>
            )}
          </div>

          <div>
            <label>
              <input
                name="activo"
                type="checkbox"
                defaultChecked={state.data?.activo ?? true}
                value="true"
              />
              Producto activo
            </label>
          </div>
        </FormFieldset>

        <FormButton loadingText="Creando producto...">
          Crear Producto
        </FormButton>
      </form>
    </div>
  );
}
```

```tsx
// app/productos/page.tsx (Server Component - lista de productos)
import { eliminarProducto, toggleProductoActivo } from './actions';

// Este es un Server Component - no necesita 'use client'
export default async function ListaProductos() {
  // const productos = await db.producto.findMany();
  const productos = [
    { id: '1', nombre: 'Laptop Pro', precio: 1299, stock: 15, activo: true },
    { id: '2', nombre: 'Mouse Gaming', precio: 59, stock: 200, activo: true },
  ];

  return (
    <div>
      <h1>Productos</h1>
      <a href="/productos/nuevo">Nuevo Producto</a>

      <table>
        <thead>
          <tr>
            <th>Nombre</th>
            <th>Precio</th>
            <th>Stock</th>
            <th>Estado</th>
            <th>Acciones</th>
          </tr>
        </thead>
        <tbody>
          {productos.map((producto) => (
            <tr key={producto.id}>
              <td>{producto.nombre}</td>
              <td>${producto.precio}</td>
              <td>{producto.stock}</td>
              <td>{producto.activo ? 'Activo' : 'Inactivo'}</td>
              <td>
                <a href={`/productos/${producto.id}/editar`}>Editar</a>

                {/* Server Action con bind para pasar el ID */}
                <form action={toggleProductoActivo.bind(null, producto.id, !producto.activo)}>
                  <button type="submit">
                    {producto.activo ? 'Desactivar' : 'Activar'}
                  </button>
                </form>

                <form action={eliminarProducto.bind(null, producto.id)}>
                  <button type="submit" className="danger">
                    Eliminar
                  </button>
                </form>
              </td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}
```

---

## Diagrama: useActionState vs useFormStatus

```mermaid
graph TD
    A[Hooks de Formularios Server] --> B[useActionState]
    A --> C[useFormStatus]

    B --> B1[Maneja estado del Server Action]
    B --> B2[Recibe: action + initialState]
    B --> B3[Retorna: state + formAction]
    B --> B4[Se usa en el componente del form]

    C --> C1[Estado de envio del form padre]
    C --> C2[Retorna: pending, data, method, action]
    C --> C3[DEBE estar en componente HIJO del form]
    C --> C4[Ideal para botones de submit]

    style B fill:#4CAF50,color:#fff
    style C fill:#2196F3,color:#fff
```

---

## Tabla Comparativa: Server Actions vs API Routes vs Client-Side

| Caracteristica | Server Actions | API Routes | Client-Side (RHF) |
|----------------|---------------|------------|-------------------|
| Ubicacion del codigo | Servidor (inline) | Servidor (route handler) | Cliente |
| Progressive enhancement | Si | No | No |
| Validacion | Servidor | Servidor | Cliente |
| Re-renders | Minimos | Depende | Depende del patron |
| Bundle size (cliente) | Minimo | Fetch necesario | Libreria incluida |
| Revalidacion de cache | Integrada | Manual | Manual |
| Typing end-to-end | Si | Parcial | Si con Zod |
| Complejidad | Baja | Media | Media |
| Casos de uso | Mutaciones CRUD | APIs publicas | Interaccion rica |
| SEO / Sin JS | Funciona | No aplica | No funciona |

---

## Errores Comunes

### 1. Usar useFormStatus en el mismo componente del form

```tsx
// MAL: useFormStatus no funciona si esta en el mismo componente que <form>
export function MiFormulario() {
  const { pending } = useFormStatus(); // NO detecta el form!

  return (
    <form action={miAction}>
      <button disabled={pending}>Enviar</button>
    </form>
  );
}

// BIEN: useFormStatus en un componente hijo
function BotonSubmit() {
  const { pending } = useFormStatus(); // Detecta el <form> padre
  return <button disabled={pending}>Enviar</button>;
}

export function MiFormulario() {
  return (
    <form action={miAction}>
      <BotonSubmit />
    </form>
  );
}
```

### 2. Olvidar 'use server' en la funcion

```tsx
// MAL: sin 'use server', la funcion se ejecuta en el cliente
export async function crearUsuario(formData: FormData) {
  // Esto se ejecuta en el cliente!
  await db.usuario.create(/*...*/);
}

// BIEN: marcar como Server Action
'use server';
export async function crearUsuario(formData: FormData) {
  // Esto se ejecuta en el servidor
  await db.usuario.create(/*...*/);
}
```

### 3. No manejar errores del servidor

```tsx
// MAL: si falla, el usuario no ve nada
export async function crearProducto(formData: FormData) {
  await db.producto.create({ data: Object.fromEntries(formData) });
  redirect('/productos');
}

// BIEN: try/catch con estado de error
export async function crearProducto(
  prevState: State,
  formData: FormData
): Promise<State> {
  try {
    const data = productoSchema.parse(Object.fromEntries(formData));
    await db.producto.create({ data });
    redirect('/productos');
  } catch (error) {
    if (error instanceof z.ZodError) {
      return { errors: error.flatten().fieldErrors };
    }
    return { errors: { _form: ['Error interno del servidor'] } };
  }
}
```

### 4. No preservar datos del formulario al fallar

```tsx
// MAL: al fallar la validacion, los campos se vacian
<input name="nombre" />

// BIEN: usar defaultValue con los datos del state anterior
<input name="nombre" defaultValue={state.data?.nombre ?? ''} />
```

---

## Mejores Practicas

1. **Siempre validar en el servidor** con Zod, aunque tambien valides en el cliente
2. **Usar `useActionState`** para manejar el estado de la accion (errores, exito)
3. **Separar `useFormStatus` en un componente hijo** del formulario
4. **Preservar datos del formulario** en el estado cuando falla la validacion
5. **Usar `revalidatePath`** para actualizar datos cacheados tras mutaciones
6. **Usar `redirect`** dentro del try-catch para navegacion post-exito
7. **Definir tipos explicitos** para el estado del formulario
8. **Usar `.bind()`** para pasar argumentos adicionales a Server Actions
9. **Separar esquemas de validacion** en archivos reutilizables
10. **Implementar optimistic updates** con `useOptimistic` para mejor UX

---

## Checklist

- [ ] Entender la diferencia entre Server Actions y API Routes
- [ ] Crear Server Actions con 'use server'
- [ ] Usar useActionState para manejar estado
- [ ] Implementar useFormStatus para estados de carga
- [ ] Validar datos con Zod en el servidor
- [ ] Manejar errores y mostrar mensajes al usuario
- [ ] Preservar datos del formulario al fallar
- [ ] Usar revalidatePath tras mutaciones
- [ ] Implementar CRUD completo con Server Actions
- [ ] Entender progressive enhancement

---

## Errores Tipicos en Entrevistas

1. **No saber que son Server Actions** - Es una pregunta cada vez mas comun en entrevistas de Next.js
2. **Confundir Server Actions con API Routes** - Son complementarios, no reemplazos
3. **No mencionar progressive enhancement** - Es una ventaja clave de Server Actions
4. **Olvidar useFormStatus** - Es el hook companero esencial para UX
5. **No saber que useFormStatus va en componente hijo** - Es el error mas comun
6. **Confundir useFormState (deprecado) con useActionState** - En React 19 se renombro a useActionState

---

## Enlaces Oficiales

- [Next.js - Server Actions](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations)
- [React - useActionState](https://react.dev/reference/react/useActionState)
- [React - useFormStatus](https://react.dev/reference/react-dom/hooks/useFormStatus)
- [React - form](https://react.dev/reference/react-dom/components/form)
- [Next.js - Formularios y Mutaciones](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations)

---

[← Anterior: Formularios Avanzados](./04-formularios-avanzados.md) | [Volver al indice →](./README.md)
