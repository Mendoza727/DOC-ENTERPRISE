# 04 - Server Actions

[← Anterior: Server Components](./03-server-components.md) | [Siguiente: Data Fetching →](./05-data-fetching.md)

---

## Explicacion Teorica

### Que son los Server Actions

Los **Server Actions** son funciones asincronas que se ejecutan en el servidor y pueden ser invocadas directamente desde componentes de React (tanto Server como Client Components). Fueron introducidos como experimentales en Next.js 13 y son **estables desde Next.js 15**.

La directiva `'use server'` marca una funcion o un modulo completo como Server Action. Cuando un formulario o un evento invoca un Server Action, Next.js automaticamente:

1. Serializa los datos del formulario
2. Envia una peticion POST al servidor
3. Ejecuta la funcion en el servidor
4. Retorna el resultado al cliente
5. Opcionalmente revalida el cache o redirige

### Por que Server Actions

Antes de Server Actions, para mutar datos era necesario crear API Routes (Route Handlers), hacer fetch desde el cliente y manejar estados de carga manualmente. Server Actions simplifican este proceso drasticamente.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant F as Formulario (Client)
    participant SA as Server Action (Server)
    participant DB as Base de Datos

    U->>F: Envia formulario
    F->>SA: Invoca Server Action (POST automatico)
    SA->>DB: Mutacion de datos
    DB-->>SA: Resultado
    SA->>SA: revalidatePath / redirect
    SA-->>F: Resultado + UI actualizada
    F-->>U: Pagina actualizada
```

### Mecanismo Interno

```mermaid
flowchart TD
    A["Formulario con action={serverAction}"] --> B["Next.js serializa FormData"]
    B --> C["POST automatico al servidor"]
    C --> D["Ejecuta funcion 'use server'"]
    D --> E{Resultado}
    E -->|Exito| F["revalidatePath() o redirect()"]
    E -->|Error| G["Retorna error al cliente"]
    F --> H["UI se actualiza automaticamente"]
    G --> I["useActionState captura el error"]

    style A fill:#3498db,color:#fff
    style D fill:#16a085,color:#fff
    style H fill:#2ecc71,color:#fff
```

---

## Cuando Usar / Cuando NO Usar

### Cuando usar Server Actions

- **Formularios** de creacion, edicion, eliminacion de datos
- **Mutaciones** que requieren acceso a la base de datos
- **Operaciones sensibles** que necesitan validacion en servidor
- **Revalidacion de cache** despues de cambios en datos
- **Flujos simples** de CRUD sin necesidad de API REST completa

### Cuando NO usar Server Actions

- **Operaciones de solo lectura** (usar Server Components con fetch)
- **APIs publicas** que otros servicios necesitan consumir (usar Route Handlers)
- **Operaciones en tiempo real** (usar WebSockets o Server-Sent Events)
- **Logica de negocio compleja** que pertenece a un backend separado (Spring Boot)
- **Uploads de archivos grandes** (mejor usar una solucion dedicada)

---

## Ventajas y Desventajas

| Ventajas | Desventajas |
|----------|-------------|
| Sin necesidad de crear API Routes para mutaciones | Solo POST (no GET, PUT, DELETE explicitamente) |
| Progressive enhancement (funciona sin JS) | Debugging mas complejo que REST tradicional |
| Tipado end-to-end con TypeScript | No reutilizable como API publica |
| Revalidacion integrada con el cache de Next.js | Limitado a formularios y eventos |
| Menos codigo boilerplate | Curva de aprendizaje del modelo mental |
| Seguridad: validacion siempre en servidor | Serialization constraints en los datos |
| Composicion con useActionState y useFormStatus | Menos control sobre HTTP status codes |

---

## Errores Comunes

### 1. Olvidar la directiva 'use server'

```typescript
// ERROR: Funcion sin 'use server'
async function createUser(formData: FormData) {
  // Esto NO es un Server Action sin la directiva
  const name = formData.get("name");
  await db.user.create({ data: { name: name as string } });
}

// CORRECTO: Con directiva inline
async function createUser(formData: FormData) {
  "use server";
  const name = formData.get("name");
  await db.user.create({ data: { name: name as string } });
}

// CORRECTO: Con directiva a nivel de modulo
// actions/user.ts
"use server";

export async function createUser(formData: FormData) {
  const name = formData.get("name");
  await db.user.create({ data: { name: name as string } });
}
```

### 2. No validar datos en el servidor

```typescript
// ERROR: Confiar en los datos del formulario sin validar
"use server";

export async function createUser(formData: FormData) {
  const email = formData.get("email") as string;
  await db.user.create({ data: { email } }); // Sin validacion
}

// CORRECTO: Validar con Zod u otra libreria
import { z } from "zod";

const UserSchema = z.object({
  email: z.string().email("Email invalido"),
  name: z.string().min(2, "Nombre muy corto").max(100),
});

export async function createUser(formData: FormData) {
  "use server";

  const rawData = {
    email: formData.get("email"),
    name: formData.get("name"),
  };

  const validated = UserSchema.safeParse(rawData);

  if (!validated.success) {
    return { error: validated.error.flatten().fieldErrors };
  }

  await db.user.create({ data: validated.data });
  revalidatePath("/users");
}
```

### 3. No manejar errores correctamente

```typescript
// ERROR: Server Action sin manejo de errores
"use server";
export async function deleteUser(id: string) {
  await db.user.delete({ where: { id } }); // Si falla, error no controlado
  revalidatePath("/users");
}

// CORRECTO: Con manejo de errores y tipo de retorno
"use server";

interface ActionResult {
  success: boolean;
  error?: string;
}

export async function deleteUser(id: string): Promise<ActionResult> {
  try {
    await db.user.delete({ where: { id } });
    revalidatePath("/users");
    return { success: true };
  } catch (error) {
    return { success: false, error: "No se pudo eliminar el usuario" };
  }
}
```

### 4. Usar Server Actions para lectura de datos

```typescript
// ERROR: Usar Server Action para leer datos
"use server";
export async function getUsers() {
  return await db.user.findMany(); // Esto deberia ser un Server Component
}

// CORRECTO: Leer datos en Server Components
// app/users/page.tsx (Server Component)
export default async function UsersPage() {
  const users = await db.user.findMany(); // Lectura directa
  return <UserList users={users} />;
}
```

---

## Mejores Practicas

1. **Separar Server Actions en archivos dedicados** (`actions/user.ts`)
2. **Siempre validar datos** con Zod o similar en el servidor
3. **Retornar tipos consistentes** con interfaces de resultado
4. **Usar `revalidatePath` o `revalidateTag`** despues de mutaciones
5. **Usar `redirect`** despues de creaciones exitosas
6. **Combinar con `useActionState`** para manejar estados en el cliente
7. **Usar `useFormStatus`** para mostrar estados de carga
8. **No exponer informacion sensible** en mensajes de error

---

## Ejemplo Simple: Formulario con Server Action

```typescript
// actions/contact.ts
"use server";

import { revalidatePath } from "next/cache";

interface ContactResult {
  success: boolean;
  message: string;
}

export async function submitContact(formData: FormData): Promise<ContactResult> {
  const name = formData.get("name") as string;
  const email = formData.get("email") as string;
  const message = formData.get("message") as string;

  if (!name || !email || !message) {
    return { success: false, message: "Todos los campos son obligatorios" };
  }

  // Simular guardado en base de datos
  await new Promise((resolve) => setTimeout(resolve, 1000));

  console.log("Contacto recibido:", { name, email, message });

  revalidatePath("/contact");
  return { success: true, message: "Mensaje enviado correctamente" };
}
```

```typescript
// app/contact/page.tsx - Server Component con formulario
import { submitContact } from "@/actions/contact";
import { ContactForm } from "@/components/contact-form";

export default function ContactPage() {
  return (
    <div>
      <h1>Contacto</h1>
      <ContactForm action={submitContact} />
    </div>
  );
}
```

```typescript
// components/contact-form.tsx - Client Component para interactividad
"use client";

import { useActionState } from "react";
import { useFormStatus } from "react-dom";

function SubmitButton() {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending}>
      {pending ? "Enviando..." : "Enviar mensaje"}
    </button>
  );
}

interface ContactResult {
  success: boolean;
  message: string;
}

export function ContactForm({
  action,
}: {
  action: (formData: FormData) => Promise<ContactResult>;
}) {
  const [state, formAction] = useActionState(
    async (_prev: ContactResult | null, formData: FormData) => {
      return await action(formData);
    },
    null
  );

  return (
    <form action={formAction}>
      {state?.message && (
        <div className={state.success ? "text-green-600" : "text-red-600"}>
          {state.message}
        </div>
      )}
      <div>
        <label htmlFor="name">Nombre</label>
        <input type="text" id="name" name="name" required />
      </div>
      <div>
        <label htmlFor="email">Email</label>
        <input type="email" id="email" name="email" required />
      </div>
      <div>
        <label htmlFor="message">Mensaje</label>
        <textarea id="message" name="message" required />
      </div>
      <SubmitButton />
    </form>
  );
}
```

---

## Ejemplo Empresarial: CRUD Completo con Validacion

```typescript
// types/product.ts
export interface Product {
  id: string;
  name: string;
  price: number;
  description: string;
  category: string;
  active: boolean;
}

export interface ActionState {
  success: boolean;
  message: string;
  errors?: Record<string, string[]>;
}
```

```typescript
// lib/validations/product.ts
import { z } from "zod";

export const ProductSchema = z.object({
  name: z
    .string()
    .min(3, "El nombre debe tener al menos 3 caracteres")
    .max(100, "El nombre no puede exceder 100 caracteres"),
  price: z
    .number({ invalid_type_error: "El precio debe ser un numero" })
    .positive("El precio debe ser positivo")
    .max(999999, "El precio no puede exceder 999,999"),
  description: z
    .string()
    .min(10, "La descripcion debe tener al menos 10 caracteres")
    .max(1000, "La descripcion no puede exceder 1000 caracteres"),
  category: z.enum(["electronics", "clothing", "food", "other"], {
    errorMap: () => ({ message: "Categoria invalida" }),
  }),
});

export type ProductInput = z.infer<typeof ProductSchema>;
```

```typescript
// actions/product.ts
"use server";

import { revalidatePath, revalidateTag } from "next/cache";
import { redirect } from "next/navigation";
import { ProductSchema } from "@/lib/validations/product";
import type { ActionState } from "@/types/product";

export async function createProduct(
  _prevState: ActionState | null,
  formData: FormData
): Promise<ActionState> {
  // 1. Extraer y parsear datos
  const rawData = {
    name: formData.get("name") as string,
    price: parseFloat(formData.get("price") as string),
    description: formData.get("description") as string,
    category: formData.get("category") as string,
  };

  // 2. Validar con Zod
  const validated = ProductSchema.safeParse(rawData);

  if (!validated.success) {
    return {
      success: false,
      message: "Error de validacion",
      errors: validated.error.flatten().fieldErrors,
    };
  }

  // 3. Guardar en base de datos
  try {
    const response = await fetch(`${process.env.API_URL}/products`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        Authorization: `Bearer ${process.env.API_SECRET}`,
      },
      body: JSON.stringify(validated.data),
    });

    if (!response.ok) {
      throw new Error("Error del servidor");
    }
  } catch (error) {
    return {
      success: false,
      message: "Error al crear el producto. Intente de nuevo.",
    };
  }

  // 4. Revalidar cache y redirigir
  revalidateTag("products");
  revalidatePath("/products");
  redirect("/products");
}

export async function updateProduct(
  id: string,
  _prevState: ActionState | null,
  formData: FormData
): Promise<ActionState> {
  const rawData = {
    name: formData.get("name") as string,
    price: parseFloat(formData.get("price") as string),
    description: formData.get("description") as string,
    category: formData.get("category") as string,
  };

  const validated = ProductSchema.safeParse(rawData);

  if (!validated.success) {
    return {
      success: false,
      message: "Error de validacion",
      errors: validated.error.flatten().fieldErrors,
    };
  }

  try {
    const response = await fetch(`${process.env.API_URL}/products/${id}`, {
      method: "PUT",
      headers: {
        "Content-Type": "application/json",
        Authorization: `Bearer ${process.env.API_SECRET}`,
      },
      body: JSON.stringify(validated.data),
    });

    if (!response.ok) throw new Error("Error del servidor");
  } catch (error) {
    return {
      success: false,
      message: "Error al actualizar el producto.",
    };
  }

  revalidateTag("products");
  revalidatePath(`/products/${id}`);
  return { success: true, message: "Producto actualizado correctamente" };
}

export async function deleteProduct(id: string): Promise<ActionState> {
  try {
    const response = await fetch(`${process.env.API_URL}/products/${id}`, {
      method: "DELETE",
      headers: {
        Authorization: `Bearer ${process.env.API_SECRET}`,
      },
    });

    if (!response.ok) throw new Error("Error del servidor");
  } catch (error) {
    return {
      success: false,
      message: "Error al eliminar el producto.",
    };
  }

  revalidateTag("products");
  revalidatePath("/products");
  redirect("/products");
}
```

```typescript
// components/product-form.tsx - Formulario reutilizable
"use client";

import { useActionState } from "react";
import { useFormStatus } from "react-dom";
import type { Product, ActionState } from "@/types/product";

function SubmitButton({ label }: { label: string }) {
  const { pending } = useFormStatus();
  return (
    <button
      type="submit"
      disabled={pending}
      className="bg-blue-600 text-white px-4 py-2 rounded disabled:opacity-50"
    >
      {pending ? "Procesando..." : label}
    </button>
  );
}

interface ProductFormProps {
  action: (
    prevState: ActionState | null,
    formData: FormData
  ) => Promise<ActionState>;
  product?: Product;
}

export function ProductForm({ action, product }: ProductFormProps) {
  const [state, formAction] = useActionState(action, null);

  return (
    <form action={formAction} className="space-y-4">
      {state?.message && (
        <div
          className={`p-3 rounded ${
            state.success
              ? "bg-green-100 text-green-800"
              : "bg-red-100 text-red-800"
          }`}
        >
          {state.message}
        </div>
      )}

      <div>
        <label htmlFor="name">Nombre del producto</label>
        <input
          type="text"
          id="name"
          name="name"
          defaultValue={product?.name}
          className="w-full border rounded p-2"
        />
        {state?.errors?.name && (
          <p className="text-red-600 text-sm">{state.errors.name[0]}</p>
        )}
      </div>

      <div>
        <label htmlFor="price">Precio</label>
        <input
          type="number"
          id="price"
          name="price"
          step="0.01"
          defaultValue={product?.price}
          className="w-full border rounded p-2"
        />
        {state?.errors?.price && (
          <p className="text-red-600 text-sm">{state.errors.price[0]}</p>
        )}
      </div>

      <div>
        <label htmlFor="description">Descripcion</label>
        <textarea
          id="description"
          name="description"
          defaultValue={product?.description}
          className="w-full border rounded p-2"
        />
        {state?.errors?.description && (
          <p className="text-red-600 text-sm">{state.errors.description[0]}</p>
        )}
      </div>

      <div>
        <label htmlFor="category">Categoria</label>
        <select
          id="category"
          name="category"
          defaultValue={product?.category}
          className="w-full border rounded p-2"
        >
          <option value="">Seleccionar...</option>
          <option value="electronics">Electronica</option>
          <option value="clothing">Ropa</option>
          <option value="food">Alimentos</option>
          <option value="other">Otros</option>
        </select>
        {state?.errors?.category && (
          <p className="text-red-600 text-sm">{state.errors.category[0]}</p>
        )}
      </div>

      <SubmitButton label={product ? "Actualizar" : "Crear producto"} />
    </form>
  );
}
```

---

## Tabla Comparativa: Server Actions vs Route Handlers

| Aspecto | Server Actions | Route Handlers |
|---------|---------------|----------------|
| Proposito | Mutaciones desde UI | APIs reutilizables |
| Directiva | `'use server'` | N/A |
| Metodo HTTP | POST automatico | GET, POST, PUT, DELETE |
| Invocacion | `action={fn}` en form | `fetch('/api/...')` |
| Progressive enhancement | Si (funciona sin JS) | No |
| Reutilizable por otros servicios | No | Si |
| Tipado end-to-end | Si | Manual |
| Control HTTP status | Limitado | Completo |

---

## Diagrama: Flujo Completo de Server Action con Revalidacion

```mermaid
flowchart TD
    A[Usuario llena formulario] --> B[Submit]
    B --> C{"useActionState"}
    C --> D["POST al servidor (automatico)"]
    D --> E["Server Action ejecuta"]
    E --> F{Validacion Zod}
    F -->|Valido| G[Mutacion en DB/API]
    F -->|Invalido| H[Retorna errores de campo]
    G -->|Exito| I["revalidatePath() / revalidateTag()"]
    G -->|Error| J[Retorna mensaje de error]
    I --> K["redirect() o retorna exito"]
    H --> L[UI muestra errores por campo]
    J --> L
    K --> M[UI actualizada con datos frescos]

    style A fill:#3498db,color:#fff
    style E fill:#16a085,color:#fff
    style M fill:#2ecc71,color:#fff
```

---

## Checklist

- [ ] Entiendo que son los Server Actions y como funcionan
- [ ] Se usar la directiva 'use server' (inline y a nivel de modulo)
- [ ] Puedo crear formularios con Server Actions
- [ ] Domino useActionState y useFormStatus para estados del formulario
- [ ] Se validar datos con Zod en Server Actions
- [ ] Comprendo revalidatePath y revalidateTag para actualizar cache
- [ ] Se cuando usar Server Actions vs Route Handlers
- [ ] Puedo implementar CRUD completo con Server Actions

---

## Errores Comunes en Entrevistas

| Error | Correccion |
|-------|-----------|
| "Server Actions reemplazan las APIs REST" | Solo para mutaciones desde la UI; APIs publicas necesitan Route Handlers |
| "No necesito validar en servidor si valido en cliente" | La validacion del cliente se puede bypassear; siempre validar en servidor |
| Confundir useActionState con useState | useActionState esta disenado especificamente para Server Actions |
| "Server Actions son GET requests" | Siempre son POST requests |
| No saber que Server Actions funcionan sin JavaScript | Progressive enhancement: el form se envia como HTML form nativo |
| "revalidatePath recarga la pagina" | Solo invalida el cache; Next.js actualiza la UI sin recarga completa |

---

## Enlaces Oficiales

- [Server Actions - Documentacion](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations)
- [useActionState - React](https://react.dev/reference/react/useActionState)
- [useFormStatus - React DOM](https://react.dev/reference/react-dom/hooks/useFormStatus)
- [revalidatePath](https://nextjs.org/docs/app/api-reference/functions/revalidatePath)
- [revalidateTag](https://nextjs.org/docs/app/api-reference/functions/revalidateTag)

---

[← Anterior: Server Components](./03-server-components.md) | [Siguiente: Data Fetching →](./05-data-fetching.md)
