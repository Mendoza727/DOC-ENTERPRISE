# 03 - Validacion con Zod

[← Anterior: React Hook Form](./02-react-hook-form.md) | [Siguiente: Formularios Avanzados →](./04-formularios-avanzados.md)

---

## Explicacion Teorica

**Zod** es una libreria de declaracion y validacion de esquemas con TypeScript-first design. A diferencia de Yup, Zod fue construida desde cero para TypeScript, lo que significa que los tipos se infieren automaticamente del esquema sin necesidad de duplicar definiciones. Combinada con React Hook Form a traves de `@hookform/resolvers`, Zod permite definir toda la logica de validacion en un solo lugar, separada del componente, reutilizable y testeable.

### Por que Zod sobre Yup

Zod fue disenada pensando en TypeScript desde el principio. Mientras que Yup requiere definir tipos separados y luego vincularlos al esquema, Zod genera los tipos automaticamente con `z.infer<typeof schema>`. Esto elimina la duplicacion y asegura que los tipos siempre esten sincronizados con la validacion.

### Flujo de Validacion

```mermaid
graph LR
    A[Esquema Zod] --> B[zodResolver]
    B --> C[useForm resolver]
    C --> D[handleSubmit]
    D --> E{Validacion}
    E -->|Pasa| F[onSubmit con datos tipados]
    E -->|Falla| G[errors en formState]
    G --> H[Mostrar errores en UI]

    style A fill:#3068B7,color:#fff
    style B fill:#EC5990,color:#fff
    style F fill:#4CAF50,color:#fff
    style G fill:#F44336,color:#fff
```

---

## Instalacion

```bash
npm install zod @hookform/resolvers
```

---

## Cuando Usar y Cuando NO Usar

### Usar Zod cuando:

- Necesitas validacion robusta con TypeScript
- Quieres que los tipos se infieran del esquema automaticamente
- Validas datos tanto en frontend como en backend (esquemas compartidos)
- Necesitas validaciones complejas (condicionales, transformaciones, refinamientos)
- Trabajas con Server Actions en Next.js
- El proyecto ya usa TypeScript

### NO usar Zod cuando:

- El formulario tiene solo 1-2 campos con validacion simple
- No usas TypeScript (pierde su mayor ventaja)
- El bundle size es una preocupacion critica (~14KB)

---

## Ventajas y Desventajas

| Ventajas | Desventajas |
|----------|-------------|
| TypeScript-first: inferencia automatica de tipos | Bundle size (~14KB) |
| Esquemas reutilizables entre frontend y backend | Curva de aprendizaje para esquemas complejos |
| Mensajes de error personalizables | Verboso para validaciones muy simples |
| Transformaciones integradas | Requiere @hookform/resolvers como puente |
| Composicion de esquemas (merge, extend, pick) | |
| Validacion asincrona soportada | |
| Gran ecosistema (tRPC, Next.js, Prisma) | |

---

## Ejemplo Simple: Esquema de Registro

```tsx
import { z } from 'zod';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';

// 1. Definir el esquema de validacion
const registroSchema = z.object({
  nombre: z
    .string()
    .min(2, 'El nombre debe tener al menos 2 caracteres')
    .max(50, 'El nombre no puede exceder 50 caracteres'),
  email: z
    .string()
    .email('Email invalido')
    .min(1, 'El email es obligatorio'),
  edad: z
    .number({ invalid_type_error: 'La edad debe ser un numero' })
    .int('La edad debe ser un numero entero')
    .min(18, 'Debes ser mayor de 18 anos')
    .max(120, 'Edad invalida'),
  password: z
    .string()
    .min(8, 'La contrasena debe tener al menos 8 caracteres')
    .regex(/[A-Z]/, 'Debe contener al menos una mayuscula')
    .regex(/[0-9]/, 'Debe contener al menos un numero')
    .regex(/[^A-Za-z0-9]/, 'Debe contener al menos un caracter especial'),
});

// 2. Inferir el tipo TypeScript del esquema
type RegistroFormData = z.infer<typeof registroSchema>;
// Resultado: { nombre: string; email: string; edad: number; password: string; }

// 3. Usar en el componente
export function FormularioRegistro() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<RegistroFormData>({
    resolver: zodResolver(registroSchema), // Conectar Zod con RHF
    defaultValues: {
      nombre: '',
      email: '',
      edad: 18,
      password: '',
    },
  });

  const onSubmit = async (data: RegistroFormData) => {
    // data ya esta validado y tipado correctamente
    console.log('Datos validos:', data);
    await fetch('/api/registro', {
      method: 'POST',
      body: JSON.stringify(data),
    });
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate>
      <div>
        <label htmlFor="nombre">Nombre</label>
        <input id="nombre" {...register('nombre')} />
        {errors.nombre && <span role="alert">{errors.nombre.message}</span>}
      </div>

      <div>
        <label htmlFor="email">Email</label>
        <input id="email" type="email" {...register('email')} />
        {errors.email && <span role="alert">{errors.email.message}</span>}
      </div>

      <div>
        <label htmlFor="edad">Edad</label>
        <input id="edad" type="number" {...register('edad', { valueAsNumber: true })} />
        {errors.edad && <span role="alert">{errors.edad.message}</span>}
      </div>

      <div>
        <label htmlFor="password">Contrasena</label>
        <input id="password" type="password" {...register('password')} />
        {errors.password && <span role="alert">{errors.password.message}</span>}
      </div>

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Registrando...' : 'Registrarse'}
      </button>
    </form>
  );
}
```

---

## Tipos de Validacion en Zod

```mermaid
graph TD
    A[Tipos Zod] --> B[Primitivos]
    A --> C[Objetos]
    A --> D[Arrays]
    A --> E[Composicion]
    A --> F[Refinamientos]

    B --> B1[z.string]
    B --> B2[z.number]
    B --> B3[z.boolean]
    B --> B4[z.date]
    B --> B5[z.enum]
    B --> B6[z.literal]

    C --> C1[z.object]
    C --> C2[.partial]
    C --> C3[.pick / .omit]
    C --> C4[.extend / .merge]

    D --> D1[z.array]
    D --> D2[.min / .max / .length]
    D --> D3[.nonempty]

    E --> E1[z.union]
    E --> E2[z.intersection]
    E --> E3[z.discriminatedUnion]

    F --> F1[.refine]
    F --> F2[.superRefine]
    F --> F3[.transform]

    style A fill:#3068B7,color:#fff
    style F fill:#FF9800,color:#fff
```

---

## Validaciones Personalizadas con refine y superRefine

```tsx
import { z } from 'zod';

// refine: validacion custom simple
const passwordSchema = z.object({
  password: z.string().min(8, 'Minimo 8 caracteres'),
  confirmPassword: z.string(),
}).refine(
  (data) => data.password === data.confirmPassword,
  {
    message: 'Las contrasenas no coinciden',
    path: ['confirmPassword'], // Campo donde mostrar el error
  }
);

// superRefine: multiples validaciones con control total
const formularioAvanzado = z.object({
  tipoDocumento: z.enum(['DNI', 'pasaporte', 'NIE']),
  numeroDocumento: z.string(),
  fechaNacimiento: z.string(),
  pais: z.string(),
}).superRefine((data, ctx) => {
  // Validacion condicional segun tipo de documento
  if (data.tipoDocumento === 'DNI') {
    if (!/^[0-9]{8}[A-Z]$/.test(data.numeroDocumento)) {
      ctx.addIssue({
        code: z.ZodIssueCode.custom,
        message: 'DNI invalido. Formato: 12345678A',
        path: ['numeroDocumento'],
      });
    }
  } else if (data.tipoDocumento === 'pasaporte') {
    if (data.numeroDocumento.length < 6) {
      ctx.addIssue({
        code: z.ZodIssueCode.custom,
        message: 'El pasaporte debe tener al menos 6 caracteres',
        path: ['numeroDocumento'],
      });
    }
  } else if (data.tipoDocumento === 'NIE') {
    if (!/^[XYZ][0-9]{7}[A-Z]$/.test(data.numeroDocumento)) {
      ctx.addIssue({
        code: z.ZodIssueCode.custom,
        message: 'NIE invalido. Formato: X1234567A',
        path: ['numeroDocumento'],
      });
    }
  }

  // Validar que sea mayor de edad
  const nacimiento = new Date(data.fechaNacimiento);
  const hoy = new Date();
  const edad = hoy.getFullYear() - nacimiento.getFullYear();
  if (edad < 18) {
    ctx.addIssue({
      code: z.ZodIssueCode.custom,
      message: 'Debes ser mayor de 18 anos',
      path: ['fechaNacimiento'],
    });
  }
});

// transform: transformar datos despues de validar
const precioSchema = z.object({
  precio: z
    .string()
    .transform((val) => parseFloat(val))
    .refine((val) => !isNaN(val), 'Debe ser un numero valido')
    .refine((val) => val > 0, 'El precio debe ser mayor a 0'),
  moneda: z.enum(['EUR', 'USD', 'GBP']).default('EUR'),
});
```

---

## Composicion de Esquemas

```tsx
import { z } from 'zod';

// Esquema base reutilizable
const direccionSchema = z.object({
  calle: z.string().min(1, 'La calle es obligatoria'),
  ciudad: z.string().min(1, 'La ciudad es obligatoria'),
  codigoPostal: z.string().regex(/^[0-9]{5}$/, 'Codigo postal invalido'),
  pais: z.string().min(1, 'El pais es obligatorio'),
});

// Esquema de persona base
const personaBase = z.object({
  nombre: z.string().min(2),
  email: z.string().email(),
  telefono: z.string().optional(),
});

// Extender: crear esquema de empleado a partir de persona
const empleadoSchema = personaBase.extend({
  departamento: z.string(),
  salario: z.number().positive(),
  direccion: direccionSchema,
  fechaContratacion: z.coerce.date(),
});

// Pick: seleccionar campos especificos
const loginSchema = personaBase.pick({
  email: true,
});
// Resultado: { email: string }

// Omit: excluir campos
const personaSinTelefono = personaBase.omit({
  telefono: true,
});
// Resultado: { nombre: string; email: string }

// Partial: hacer todos los campos opcionales
const actualizarPersona = personaBase.partial();
// Resultado: { nombre?: string; email?: string; telefono?: string }

// Merge: combinar esquemas
const contactoCompleto = personaBase.merge(direccionSchema);

// Union: uno u otro
const documentoSchema = z.discriminatedUnion('tipo', [
  z.object({ tipo: z.literal('factura'), numeroFactura: z.string(), iva: z.number() }),
  z.object({ tipo: z.literal('presupuesto'), validoHasta: z.coerce.date() }),
  z.object({ tipo: z.literal('albaran'), transportista: z.string() }),
]);

// Inferir tipos de todos los esquemas
type Direccion = z.infer<typeof direccionSchema>;
type Empleado = z.infer<typeof empleadoSchema>;
type Login = z.infer<typeof loginSchema>;
type Documento = z.infer<typeof documentoSchema>;
```

---

## Ejemplo Empresarial: Formulario de Pedido con Zod Completo

```tsx
import { z } from 'zod';
import { useForm, useFieldArray } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';

// Esquema de linea de pedido
const lineaPedidoSchema = z.object({
  productoId: z.string().min(1, 'Selecciona un producto'),
  cantidad: z
    .number({ invalid_type_error: 'Cantidad requerida' })
    .int('Debe ser entero')
    .min(1, 'Minimo 1 unidad')
    .max(999, 'Maximo 999 unidades'),
  precioUnitario: z.number().positive('El precio debe ser positivo'),
  descuento: z.number().min(0).max(100).default(0),
  notas: z.string().max(200, 'Maximo 200 caracteres').optional(),
});

// Esquema de direccion de envio
const direccionEnvioSchema = z.object({
  nombreDestinatario: z.string().min(2, 'Nombre requerido'),
  direccion: z.string().min(5, 'Direccion requerida'),
  ciudad: z.string().min(2, 'Ciudad requerida'),
  codigoPostal: z.string().regex(/^[0-9]{5}$/, 'CP invalido (5 digitos)'),
  telefono: z.string().regex(/^[+]?[0-9]{9,15}$/, 'Telefono invalido'),
  instrucciones: z.string().max(500).optional(),
});

// Esquema principal del pedido
const pedidoSchema = z.object({
  clienteId: z.string().min(1, 'Selecciona un cliente'),
  referencia: z
    .string()
    .regex(/^PED-[0-9]{4,8}$/, 'Formato: PED-0000')
    .optional(),
  fechaEntrega: z.coerce
    .date()
    .min(new Date(), 'La fecha debe ser futura'),
  prioridad: z.enum(['baja', 'normal', 'alta', 'urgente'], {
    errorMap: () => ({ message: 'Selecciona una prioridad' }),
  }),
  lineas: z
    .array(lineaPedidoSchema)
    .min(1, 'El pedido debe tener al menos una linea')
    .max(50, 'Maximo 50 lineas por pedido'),
  direccionEnvio: direccionEnvioSchema,
  mismaFacturacion: z.boolean().default(true),
  direccionFacturacion: direccionEnvioSchema.optional(),
  observaciones: z.string().max(1000).optional(),
}).refine(
  (data) => data.mismaFacturacion || data.direccionFacturacion !== undefined,
  {
    message: 'Proporciona la direccion de facturacion',
    path: ['direccionFacturacion'],
  }
);

type PedidoFormData = z.infer<typeof pedidoSchema>;

export function FormularioPedido() {
  const {
    register,
    control,
    handleSubmit,
    watch,
    formState: { errors, isSubmitting },
  } = useForm<PedidoFormData>({
    resolver: zodResolver(pedidoSchema),
    defaultValues: {
      clienteId: '',
      referencia: '',
      prioridad: 'normal',
      lineas: [{ productoId: '', cantidad: 1, precioUnitario: 0, descuento: 0 }],
      direccionEnvio: {
        nombreDestinatario: '',
        direccion: '',
        ciudad: '',
        codigoPostal: '',
        telefono: '',
      },
      mismaFacturacion: true,
      observaciones: '',
    },
  });

  const { fields, append, remove } = useFieldArray({
    control,
    name: 'lineas',
  });

  const mismaFacturacion = watch('mismaFacturacion');
  const lineas = watch('lineas');

  const total = lineas?.reduce((sum, linea) => {
    const subtotal = (linea.cantidad || 0) * (linea.precioUnitario || 0);
    const descuento = subtotal * ((linea.descuento || 0) / 100);
    return sum + subtotal - descuento;
  }, 0) ?? 0;

  const onSubmit = async (data: PedidoFormData) => {
    const response = await fetch('/api/pedidos', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(data),
    });
    if (!response.ok) throw new Error('Error al crear pedido');
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate>
      <h2>Nuevo Pedido</h2>

      <select {...register('clienteId')}>
        <option value="">Seleccionar cliente...</option>
        <option value="c1">Cliente A</option>
        <option value="c2">Cliente B</option>
      </select>
      {errors.clienteId && <span role="alert">{errors.clienteId.message}</span>}

      <select {...register('prioridad')}>
        <option value="baja">Baja</option>
        <option value="normal">Normal</option>
        <option value="alta">Alta</option>
        <option value="urgente">Urgente</option>
      </select>

      <input type="date" {...register('fechaEntrega')} />
      {errors.fechaEntrega && <span role="alert">{errors.fechaEntrega.message}</span>}

      <h3>Lineas del Pedido</h3>
      {fields.map((field, index) => (
        <div key={field.id}>
          <input {...register(`lineas.${index}.productoId`)} placeholder="Producto" />
          <input {...register(`lineas.${index}.cantidad`, { valueAsNumber: true })} type="number" />
          <input {...register(`lineas.${index}.precioUnitario`, { valueAsNumber: true })} type="number" step="0.01" />
          <input {...register(`lineas.${index}.descuento`, { valueAsNumber: true })} type="number" placeholder="% dto" />
          {fields.length > 1 && (
            <button type="button" onClick={() => remove(index)}>Eliminar</button>
          )}
          {errors.lineas?.[index] && (
            <span role="alert">
              {Object.values(errors.lineas[index] || {}).map((e: any) => e.message).join(', ')}
            </span>
          )}
        </div>
      ))}
      <button type="button" onClick={() => append({ productoId: '', cantidad: 1, precioUnitario: 0, descuento: 0 })}>
        Agregar Linea
      </button>

      <p><strong>Total: ${total.toFixed(2)}</strong></p>

      <h3>Direccion de Envio</h3>
      <input {...register('direccionEnvio.nombreDestinatario')} placeholder="Destinatario" />
      <input {...register('direccionEnvio.direccion')} placeholder="Direccion" />
      <input {...register('direccionEnvio.ciudad')} placeholder="Ciudad" />
      <input {...register('direccionEnvio.codigoPostal')} placeholder="CP" />
      <input {...register('direccionEnvio.telefono')} placeholder="Telefono" />

      <label>
        <input type="checkbox" {...register('mismaFacturacion')} />
        Misma direccion para facturacion
      </label>

      {!mismaFacturacion && (
        <>
          <h3>Direccion de Facturacion</h3>
          <input {...register('direccionFacturacion.nombreDestinatario')} placeholder="Destinatario" />
          <input {...register('direccionFacturacion.direccion')} placeholder="Direccion" />
          <input {...register('direccionFacturacion.ciudad')} placeholder="Ciudad" />
          <input {...register('direccionFacturacion.codigoPostal')} placeholder="CP" />
          <input {...register('direccionFacturacion.telefono')} placeholder="Telefono" />
        </>
      )}

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Creando pedido...' : 'Crear Pedido'}
      </button>
    </form>
  );
}
```

---

## Tabla Comparativa: Zod vs Yup

| Caracteristica | Zod | Yup |
|----------------|-----|-----|
| TypeScript-first | Si | No (tipos anadidos) |
| Inferencia de tipos | `z.infer<>` automatica | Requiere `InferType` manual |
| Bundle size | ~14KB | ~16KB |
| API | Encadenable, inmutable | Encadenable, mutable |
| Validacion async | .refine() con async | .test() con async |
| Transformaciones | .transform() integrado | .transform() integrado |
| Discriminated unions | Soportado nativamente | No soportado |
| Ecosistema | tRPC, Next.js, Prisma | Legacy, Formik |
| Comunidad | En crecimiento rapido | Estable, decreciendo |
| Coerce | z.coerce.number() | .cast() |
| Mensajes custom | Por metodo | Por metodo + .label() |

---

## Errores Comunes

### 1. No usar coerce para inputs HTML

```tsx
// MAL: los inputs HTML siempre devuelven string
const schema = z.object({
  edad: z.number(), // Falla porque el input devuelve "25" (string)
});

// BIEN: coerce convierte automaticamente
const schema = z.object({
  edad: z.coerce.number().int().min(18),
});
// O usar valueAsNumber en register
```

### 2. Olvidar path en refine

```tsx
// MAL: el error aparece en el formulario general, no en el campo
.refine((data) => data.password === data.confirmPassword, {
  message: 'No coinciden',
  // Falta path!
});

// BIEN: especificar path para que el error se muestre en el campo correcto
.refine((data) => data.password === data.confirmPassword, {
  message: 'No coinciden',
  path: ['confirmPassword'],
});
```

### 3. Duplicar tipos e interfaces

```tsx
// MAL: definir el tipo Y el esquema por separado
interface FormData {
  nombre: string;
  email: string;
}
const schema = z.object({
  nombre: z.string(),
  email: z.string().email(),
});

// BIEN: inferir el tipo del esquema
const schema = z.object({
  nombre: z.string(),
  email: z.string().email(),
});
type FormData = z.infer<typeof schema>;
```

---

## Mejores Practicas

1. **Siempre inferir tipos con `z.infer`** en vez de definir interfaces separadas
2. **Usar `z.coerce`** para inputs HTML que siempre devuelven strings
3. **Especificar `path` en `.refine()`** para errores a nivel de campo
4. **Componer esquemas** con extend, merge, pick, omit para reutilizacion
5. **Separar esquemas en archivos** `schemas/` para reutilizar entre frontend y backend
6. **Usar `.superRefine()`** para validaciones complejas con multiples errores
7. **Definir mensajes de error claros** y en el idioma del usuario
8. **Usar `.default()`** para valores por defecto en campos opcionales
9. **Usar `.optional()` y `.nullable()`** correctamente (son diferentes)
10. **Testear los esquemas unitariamente** con `schema.safeParse()`

---

## Checklist

- [ ] Instalar zod y @hookform/resolvers
- [ ] Crear esquemas de validacion con z.object
- [ ] Inferir tipos con z.infer
- [ ] Conectar con React Hook Form via zodResolver
- [ ] Implementar validaciones custom con refine
- [ ] Usar superRefine para validaciones complejas
- [ ] Componer esquemas con extend/merge/pick/omit
- [ ] Usar coerce para conversion de tipos
- [ ] Compartir esquemas entre frontend y backend
- [ ] Testear esquemas unitariamente

---

## Errores Tipicos en Entrevistas

1. **No saber la diferencia entre Zod y Yup** - Zod es TypeScript-first con inferencia automatica
2. **No poder explicar z.infer** - Es la clave para eliminar duplicacion de tipos
3. **Confundir refine con superRefine** - refine es para una validacion, superRefine para multiples con addIssue
4. **No conocer la composicion de esquemas** - extend, merge, pick, omit son fundamentales
5. **Olvidar que los esquemas son reutilizables** - El mismo esquema puede usarse en frontend y backend

---

## Enlaces Oficiales

- [Zod - Documentacion](https://zod.dev/)
- [Zod - GitHub](https://github.com/colinhacks/zod)
- [@hookform/resolvers](https://github.com/react-hook-form/resolvers)
- [React Hook Form - Schema Validation](https://react-hook-form.com/get-started#SchemaValidation)

---

[← Anterior: React Hook Form](./02-react-hook-form.md) | [Siguiente: Formularios Avanzados →](./04-formularios-avanzados.md)
