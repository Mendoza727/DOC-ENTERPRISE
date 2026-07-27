# 02 - React Hook Form

[← Anterior: Formularios Basicos](./01-formularios-basicos.md) | [Siguiente: Validacion con Zod →](./03-validacion-zod.md)

---

## Explicacion Teorica

**React Hook Form** (RHF) es la libreria de formularios mas popular en el ecosistema React. A diferencia del enfoque controlado tradicional con `useState`, RHF usa **inputs no controlados internamente** con refs para minimizar los re-renders, pero expone una API ergonomica que permite validacion declarativa, manejo de errores, observacion de campos y compatibilidad con componentes de UI de terceros.

### Por que React Hook Form

El problema principal de los formularios controlados con `useState` es que cada keystroke causa un re-render del componente. En un formulario con 20 campos, eso significa 20 re-renders por cada caracter que el usuario escribe. React Hook Form resuelve esto registrando los inputs mediante refs y solo re-renderizando cuando es absolutamente necesario (errores, submit, campos observados).

### Arquitectura Interna

```mermaid
graph TD
    A[useForm Hook] --> B[FormStore Interno]
    B --> C[Valores - refs no controlados]
    B --> D[Errores - trigger re-render]
    B --> E[Estado - isDirty, isValid, etc]

    A --> F[register]
    A --> G[handleSubmit]
    A --> H[control]
    A --> I[formState]
    A --> J[watch]

    F --> K[Input Nativo - ref + onChange + onBlur]
    H --> L[Controller - Componentes UI externos]
    H --> M[useFieldArray - Campos dinamicos]

    I --> N[errors]
    I --> O[isSubmitting]
    I --> P[isDirty]
    I --> Q[isValid]
    I --> R[touchedFields]

    style A fill:#EC5990,color:#fff
    style B fill:#333,color:#fff
    style F fill:#4CAF50,color:#fff
    style H fill:#2196F3,color:#fff
```

---

## Instalacion

```bash
npm install react-hook-form
```

---

## Cuando Usar y Cuando NO Usar

### Usar React Hook Form cuando:

- Formularios con mas de 3-5 campos
- Necesitas validacion avanzada (sync, async, condicional)
- Rendimiento es critico (formularios grandes)
- Usas componentes de UI de terceros (MUI, Shadcn, Radix)
- Necesitas formularios dinamicos con campos que se agregan/eliminan
- Quieres integracion con Zod o Yup para validacion de esquemas

### NO usar React Hook Form cuando:

- Formulario muy simple (1-2 campos) donde useState es suficiente
- No quieres agregar dependencias externas
- El formulario no necesita validacion

---

## Ventajas y Desventajas

| Ventajas | Desventajas |
|----------|-------------|
| Minimos re-renders | Curva de aprendizaje inicial |
| API declarativa y limpia | Concepto de Controller puede confundir |
| Excelente soporte TypeScript | Depurar refs es mas dificil |
| Integracion con Zod/Yup | Requiere dependencia adicional |
| useFieldArray para campos dinamicos | Documentacion a veces densa |
| Pequeno bundle (~9KB) | |
| Gran comunidad y ecosistema | |

---

## Ejemplo Simple: Formulario de Contacto

```tsx
import { useForm, type SubmitHandler } from 'react-hook-form';

interface ContactoForm {
  nombre: string;
  email: string;
  asunto: string;
  mensaje: string;
}

export function FormularioContacto() {
  const {
    register,       // Conecta inputs al formulario
    handleSubmit,   // Wrapper para submit con validacion
    formState: { errors, isSubmitting },
    reset,          // Resetear formulario
  } = useForm<ContactoForm>({
    defaultValues: {
      nombre: '',
      email: '',
      asunto: '',
      mensaje: '',
    },
    mode: 'onBlur', // Validar al perder foco
  });

  const onSubmit: SubmitHandler<ContactoForm> = async (data) => {
    await fetch('/api/contacto', {
      method: 'POST',
      body: JSON.stringify(data),
    });
    reset();
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate>
      <div>
        <label htmlFor="nombre">Nombre</label>
        <input
          id="nombre"
          {...register('nombre', {
            required: 'El nombre es obligatorio',
            minLength: { value: 2, message: 'Minimo 2 caracteres' },
          })}
          aria-invalid={!!errors.nombre}
        />
        {errors.nombre && (
          <span role="alert">{errors.nombre.message}</span>
        )}
      </div>

      <div>
        <label htmlFor="email">Email</label>
        <input
          id="email"
          type="email"
          {...register('email', {
            required: 'El email es obligatorio',
            pattern: {
              value: /^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}$/i,
              message: 'Email invalido',
            },
          })}
        />
        {errors.email && <span role="alert">{errors.email.message}</span>}
      </div>

      <div>
        <label htmlFor="asunto">Asunto</label>
        <input
          id="asunto"
          {...register('asunto', {
            required: 'El asunto es obligatorio',
          })}
        />
        {errors.asunto && <span role="alert">{errors.asunto.message}</span>}
      </div>

      <div>
        <label htmlFor="mensaje">Mensaje</label>
        <textarea
          id="mensaje"
          {...register('mensaje', {
            required: 'El mensaje es obligatorio',
            maxLength: { value: 500, message: 'Maximo 500 caracteres' },
          })}
          rows={4}
        />
        {errors.mensaje && <span role="alert">{errors.mensaje.message}</span>}
      </div>

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Enviando...' : 'Enviar'}
      </button>
    </form>
  );
}
```

---

## watch: Observar Valores en Tiempo Real

```tsx
import { useForm } from 'react-hook-form';

interface PedidoForm {
  producto: string;
  cantidad: number;
  precioUnitario: number;
  tieneDescuento: boolean;
  porcentajeDescuento: number;
}

export function FormularioPedido() {
  const { register, handleSubmit, watch } = useForm<PedidoForm>({
    defaultValues: {
      producto: '',
      cantidad: 1,
      precioUnitario: 0,
      tieneDescuento: false,
      porcentajeDescuento: 0,
    },
  });

  // watch() causa re-render solo cuando estos valores cambian
  const cantidad = watch('cantidad');
  const precioUnitario = watch('precioUnitario');
  const tieneDescuento = watch('tieneDescuento');
  const porcentajeDescuento = watch('porcentajeDescuento');

  const subtotal = cantidad * precioUnitario;
  const descuento = tieneDescuento ? subtotal * (porcentajeDescuento / 100) : 0;
  const total = subtotal - descuento;

  return (
    <form onSubmit={handleSubmit(console.log)}>
      <input {...register('producto', { required: true })} placeholder="Producto" />
      <input {...register('cantidad', { valueAsNumber: true, min: 1 })} type="number" />
      <input {...register('precioUnitario', { valueAsNumber: true, min: 0 })} type="number" />

      <label>
        <input {...register('tieneDescuento')} type="checkbox" />
        Aplicar descuento
      </label>

      {/* Renderizado condicional basado en watch */}
      {tieneDescuento && (
        <input
          {...register('porcentajeDescuento', { valueAsNumber: true, min: 0, max: 100 })}
          type="number"
          placeholder="% descuento"
        />
      )}

      <div>
        <p>Subtotal: ${subtotal.toFixed(2)}</p>
        {tieneDescuento && <p>Descuento: -${descuento.toFixed(2)}</p>}
        <p><strong>Total: ${total.toFixed(2)}</strong></p>
      </div>

      <button type="submit">Confirmar Pedido</button>
    </form>
  );
}
```

---

## Controller: Componentes UI Externos

`Controller` conecta React Hook Form con componentes que no exponen una ref nativa (Material UI, Radix, Shadcn, etc.).

```tsx
import { useForm, Controller, type SubmitHandler } from 'react-hook-form';
import { TextField, Select, MenuItem, Switch, Slider } from '@mui/material';
import DatePicker from 'react-datepicker';

interface PerfilForm {
  nombre: string;
  rol: string;
  fechaNacimiento: Date | null;
  notificaciones: boolean;
  experiencia: number;
}

export function FormularioPerfil() {
  const { control, handleSubmit, formState: { errors } } = useForm<PerfilForm>({
    defaultValues: {
      nombre: '',
      rol: 'user',
      fechaNacimiento: null,
      notificaciones: true,
      experiencia: 3,
    },
  });

  const onSubmit: SubmitHandler<PerfilForm> = (data) => {
    console.log(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      {/* Controller recibe render con field y fieldState */}
      <Controller
        name="nombre"
        control={control}
        rules={{ required: 'El nombre es obligatorio' }}
        render={({ field, fieldState }) => (
          <TextField
            {...field}
            label="Nombre"
            error={!!fieldState.error}
            helperText={fieldState.error?.message}
            fullWidth
          />
        )}
      />

      <Controller
        name="rol"
        control={control}
        render={({ field }) => (
          <Select {...field} label="Rol" fullWidth>
            <MenuItem value="user">Usuario</MenuItem>
            <MenuItem value="admin">Administrador</MenuItem>
            <MenuItem value="editor">Editor</MenuItem>
          </Select>
        )}
      />

      <Controller
        name="fechaNacimiento"
        control={control}
        rules={{ required: 'La fecha es obligatoria' }}
        render={({ field }) => (
          <DatePicker
            selected={field.value}
            onChange={field.onChange}
            dateFormat="dd/MM/yyyy"
            placeholderText="Selecciona fecha"
          />
        )}
      />

      <Controller
        name="notificaciones"
        control={control}
        render={({ field }) => (
          <label>
            <Switch checked={field.value} onChange={field.onChange} />
            Notificaciones
          </label>
        )}
      />

      <Controller
        name="experiencia"
        control={control}
        render={({ field }) => (
          <div>
            <label>Anos de experiencia: {field.value}</label>
            <Slider
              value={field.value}
              onChange={(_, val) => field.onChange(val)}
              min={0}
              max={30}
              step={1}
            />
          </div>
        )}
      />

      <button type="submit">Guardar Perfil</button>
    </form>
  );
}
```

---

## Ejemplo Empresarial: Formulario de Producto con Validacion Completa

```tsx
import { useForm, Controller, useFieldArray, type SubmitHandler } from 'react-hook-form';

interface Variante {
  talla: string;
  color: string;
  stock: number;
  precio: number;
}

interface ProductoForm {
  nombre: string;
  descripcion: string;
  categoria: string;
  precioBase: number;
  sku: string;
  activo: boolean;
  variantes: Variante[];
  etiquetas: string;
}

export function FormularioProducto() {
  const {
    register,
    control,
    handleSubmit,
    watch,
    setValue,
    formState: { errors, isSubmitting, isDirty, isValid },
  } = useForm<ProductoForm>({
    defaultValues: {
      nombre: '',
      descripcion: '',
      categoria: '',
      precioBase: 0,
      sku: '',
      activo: true,
      variantes: [{ talla: '', color: '', stock: 0, precio: 0 }],
      etiquetas: '',
    },
    mode: 'onBlur',
  });

  const { fields, append, remove } = useFieldArray({
    control,
    name: 'variantes',
  });

  const precioBase = watch('precioBase');

  const onSubmit: SubmitHandler<ProductoForm> = async (data) => {
    const payload = {
      ...data,
      etiquetas: data.etiquetas.split(',').map((t) => t.trim()),
    };

    const response = await fetch('/api/productos', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload),
    });

    if (!response.ok) {
      throw new Error('Error al crear producto');
    }
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate>
      <h2>Nuevo Producto</h2>

      <section>
        <h3>Informacion General</h3>
        <input
          {...register('nombre', {
            required: 'El nombre es obligatorio',
            minLength: { value: 3, message: 'Minimo 3 caracteres' },
          })}
          placeholder="Nombre del producto"
        />
        {errors.nombre && <span role="alert">{errors.nombre.message}</span>}

        <textarea
          {...register('descripcion', {
            required: 'La descripcion es obligatoria',
            maxLength: { value: 1000, message: 'Maximo 1000 caracteres' },
          })}
          placeholder="Descripcion"
          rows={4}
        />
        {errors.descripcion && <span role="alert">{errors.descripcion.message}</span>}

        <select
          {...register('categoria', { required: 'Selecciona una categoria' })}
        >
          <option value="">Seleccionar...</option>
          <option value="ropa">Ropa</option>
          <option value="electronica">Electronica</option>
          <option value="hogar">Hogar</option>
        </select>
        {errors.categoria && <span role="alert">{errors.categoria.message}</span>}

        <input
          {...register('precioBase', {
            valueAsNumber: true,
            required: 'El precio es obligatorio',
            min: { value: 0.01, message: 'El precio debe ser mayor a 0' },
          })}
          type="number"
          step="0.01"
          placeholder="Precio base"
        />
        {errors.precioBase && <span role="alert">{errors.precioBase.message}</span>}

        <input
          {...register('sku', {
            required: 'El SKU es obligatorio',
            pattern: {
              value: /^[A-Z]{2,4}-[0-9]{4,6}$/,
              message: 'Formato: XX-0000 (ej: AB-1234)',
            },
          })}
          placeholder="SKU (ej: AB-1234)"
        />
        {errors.sku && <span role="alert">{errors.sku.message}</span>}
      </section>

      <section>
        <h3>Variantes</h3>
        {fields.map((field, index) => (
          <div key={field.id} className="variante-row">
            <input
              {...register(`variantes.${index}.talla`, { required: 'Requerido' })}
              placeholder="Talla"
            />
            <input
              {...register(`variantes.${index}.color`, { required: 'Requerido' })}
              placeholder="Color"
            />
            <input
              {...register(`variantes.${index}.stock`, {
                valueAsNumber: true,
                min: { value: 0, message: 'Min 0' },
              })}
              type="number"
              placeholder="Stock"
            />
            <input
              {...register(`variantes.${index}.precio`, {
                valueAsNumber: true,
                min: { value: 0, message: 'Min 0' },
              })}
              type="number"
              step="0.01"
              placeholder="Precio variante"
            />
            {fields.length > 1 && (
              <button type="button" onClick={() => remove(index)}>
                Eliminar
              </button>
            )}
          </div>
        ))}

        <button
          type="button"
          onClick={() => append({ talla: '', color: '', stock: 0, precio: precioBase })}
        >
          Agregar Variante
        </button>
      </section>

      <section>
        <h3>Etiquetas</h3>
        <input
          {...register('etiquetas')}
          placeholder="Separadas por coma (ej: nuevo, oferta, verano)"
        />
      </section>

      <label>
        <input {...register('activo')} type="checkbox" />
        Producto activo
      </label>

      <div className="form-actions">
        <button type="submit" disabled={isSubmitting || !isDirty}>
          {isSubmitting ? 'Guardando...' : 'Crear Producto'}
        </button>
      </div>
    </form>
  );
}
```

---

## Modos de Validacion

| Modo | Cuando valida | Re-renders | Uso recomendado |
|------|--------------|------------|-----------------|
| `onSubmit` | Solo al enviar (default) | Minimos | Formularios simples |
| `onBlur` | Al perder foco | Bajos | Recomendado general |
| `onChange` | En cada cambio | Altos | Validacion en tiempo real |
| `onTouched` | Primera vez al blur, luego onChange | Medios | UX balanceada |
| `all` | blur + change | Altos | Validacion estricta |

---

## Tabla de API Completa

| API | Proposito | Ejemplo |
|-----|-----------|---------|
| `register(name, rules)` | Conectar input nativo | `register('email', { required: true })` |
| `handleSubmit(onValid, onInvalid)` | Submit con validacion | `handleSubmit(onSubmit)` |
| `formState` | Estado del form | `{ errors, isSubmitting, isDirty, isValid }` |
| `watch(name)` | Observar valor en tiempo real | `watch('email')` |
| `setValue(name, value)` | Establecer valor | `setValue('email', 'test@test.com')` |
| `getValues(name?)` | Obtener valores sin re-render | `getValues('email')` |
| `reset(values?)` | Resetear formulario | `reset()` o `reset({ email: '' })` |
| `trigger(name?)` | Validacion manual | `trigger('email')` |
| `control` | Para Controller/useFieldArray | `<Controller control={control} />` |
| `setError(name, error)` | Error manual (server) | `setError('email', { message: 'Ya existe' })` |
| `clearErrors(name?)` | Limpiar errores | `clearErrors('email')` |
| `setFocus(name)` | Enfocar campo | `setFocus('email')` |
| `unregister(name)` | Desregistrar campo | `unregister('campoOpcional')` |

---

## Errores Comunes

### 1. Olvidar defaultValues

```tsx
// MAL: sin defaultValues, los campos son undefined
const { register } = useForm<FormData>();

// BIEN: siempre definir defaultValues
const { register } = useForm<FormData>({
  defaultValues: {
    nombre: '',
    email: '',
  },
});
```

### 2. Usar index como key en useFieldArray

```tsx
// MAL: React pierde el tracking
{fields.map((field, index) => (
  <div key={index}>...</div>
))}

// BIEN: usar field.id que es unico
{fields.map((field, index) => (
  <div key={field.id}>...</div>
))}
```

### 3. No usar valueAsNumber para inputs numericos

```tsx
// MAL: el valor sera string "5" en vez de number 5
<input type="number" {...register('edad')} />

// BIEN: convierte automaticamente a numero
<input type="number" {...register('edad', { valueAsNumber: true })} />
```

### 4. Destructurar formState parcialmente

```tsx
// MAL: puede no re-renderizar al cambiar errors
const { formState } = useForm();
// ... luego usar formState.errors

// BIEN: destructurar lo que necesitas
const { formState: { errors, isSubmitting } } = useForm();
```

---

## Mejores Practicas

1. **Siempre usar `defaultValues`** para evitar warnings y comportamiento inesperado
2. **Preferir `mode: 'onBlur'`** para un balance entre UX y rendimiento
3. **Usar `register` para inputs nativos**, `Controller` solo para componentes de terceros
4. **Usar `field.id` como key** en useFieldArray, nunca el index
5. **Usar `valueAsNumber` y `valueAsDate`** para conversion automatica de tipos
6. **Separar el formulario en componentes** para formularios grandes
7. **Integrar con Zod** para validacion de esquemas (ver siguiente archivo)
8. **Usar `setError` para errores del servidor** (ej: "email ya registrado")
9. **Deshabilitar submit con `isSubmitting`** para evitar envios duplicados
10. **Usar `isDirty` para advertir** antes de navegar con cambios sin guardar

---

## Checklist

- [ ] Instalar react-hook-form
- [ ] Configurar useForm con defaultValues y modo de validacion
- [ ] Usar register con reglas de validacion
- [ ] Mostrar errores de validacion con accesibilidad
- [ ] Usar Controller para componentes UI externos
- [ ] Implementar useFieldArray para campos dinamicos
- [ ] Manejar submit con loading state (isSubmitting)
- [ ] Usar watch para dependencias entre campos
- [ ] Usar setValue y setError para errores del servidor
- [ ] Resetear formulario con reset() tras envio exitoso

---

## Errores Tipicos en Entrevistas

1. **No saber por que RHF es mejor que useState** - La respuesta clave es: menos re-renders porque usa refs internamente
2. **Confundir register con Controller** - register es para inputs nativos HTML; Controller es para componentes de UI que no exponen ref
3. **No mencionar los modos de validacion** - Conocer los 5 modos muestra dominio de la libreria
4. **No saber que es useFieldArray** - Es fundamental para formularios con campos dinamicos
5. **Olvidar la integracion con Zod** - En entrevistas senior se espera que conozcas la combinacion RHF + Zod

---

## Enlaces Oficiales

- [React Hook Form - Documentacion](https://react-hook-form.com/)
- [React Hook Form - API](https://react-hook-form.com/docs)
- [React Hook Form - Ejemplos](https://react-hook-form.com/get-started#Applyvalidation)
- [React Hook Form - DevTools](https://react-hook-form.com/dev-tools)
- [React Hook Form - GitHub](https://github.com/react-hook-form/react-hook-form)

---

[← Anterior: Formularios Basicos](./01-formularios-basicos.md) | [Siguiente: Validacion con Zod →](./03-validacion-zod.md)
