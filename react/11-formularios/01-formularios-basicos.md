# 01 - Formularios Basicos en React

[← Volver al indice](./README.md) | [Siguiente: React Hook Form →](./02-react-hook-form.md)

---

## Explicacion Teorica

En React, los formularios funcionan de manera diferente al HTML tradicional. Mientras que en HTML puro el DOM mantiene su propio estado interno, en React queremos que el estado de la aplicacion sea la **unica fuente de verdad** (single source of truth). Esto nos lleva a dos enfoques fundamentales: **componentes controlados** y **componentes no controlados**.

### Componentes Controlados

Un componente controlado es aquel cuyo valor esta vinculado al estado de React mediante `useState`. Cada cambio en el input dispara un `onChange` que actualiza el estado, y el estado actualizado se refleja de vuelta en el input a traves de la prop `value`.

### Componentes No Controlados

Un componente no controlado permite que el DOM mantenga su propio estado. Se accede al valor del input mediante una referencia (`useRef`) en lugar de manejar cada cambio de estado. El valor se lee solo cuando es necesario (por ejemplo, al enviar el formulario).

---

## Diagrama de Flujo: Controlado vs No Controlado

```mermaid
graph LR
    subgraph Controlado
        A[Usuario escribe] --> B[onChange dispara]
        B --> C[setState actualiza]
        C --> D[Re-render con nuevo valor]
        D --> E[Input muestra value del estado]
    end

    subgraph No Controlado
        F[Usuario escribe] --> G[DOM mantiene valor]
        G --> H[useRef.current.value]
        H --> I[Se lee al enviar]
    end

    style A fill:#4CAF50,color:#fff
    style F fill:#2196F3,color:#fff
```

---

## Cuando Usar y Cuando NO Usar

### Usar Componentes Controlados cuando:

- Necesitas validacion en tiempo real
- Quieres formatear el input mientras el usuario escribe
- Necesitas habilitar/deshabilitar botones segun el estado del formulario
- Formularios con pocos campos (1-5)
- Necesitas logica condicional basada en los valores del formulario

### Usar Componentes No Controlados cuando:

- Formularios muy simples sin validacion compleja
- Integracion con librerias de terceros que manejan su propio DOM
- Inputs de tipo `file` (siempre son no controlados en React)
- Rendimiento critico con muchos campos

### NO usar formularios manuales cuando:

- El formulario tiene mas de 5-10 campos (usar React Hook Form)
- Necesitas validacion compleja (usar Zod)
- Formularios dinamicos con campos que se agregan/eliminan

---

## Ventajas y Desventajas

### Componentes Controlados

| Ventajas | Desventajas |
|----------|-------------|
| Control total sobre el valor del input | Re-render en cada keystroke |
| Validacion en tiempo real | Mas codigo boilerplate |
| Facil de depurar | Rendimiento pobre con muchos campos |
| Formateo en tiempo real | Requiere handler por cada campo |
| Facil de testear | Complejidad crece con el formulario |

### Componentes No Controlados

| Ventajas | Desventajas |
|----------|-------------|
| Mejor rendimiento | Sin validacion en tiempo real |
| Menos re-renders | Mas dificil de depurar |
| Codigo mas simple | No hay formateo en tiempo real |
| Ideal para integraciones | Dificulta el testing |
| Similar al HTML tradicional | No se puede resetear facilmente |

---

## Ejemplo Simple: Formulario Controlado

```tsx
import { useState, type FormEvent, type ChangeEvent } from 'react';

interface FormData {
  nombre: string;
  email: string;
  mensaje: string;
}

export function FormularioControlado() {
  // Estado que controla cada campo del formulario
  const [formData, setFormData] = useState<FormData>({
    nombre: '',
    email: '',
    mensaje: '',
  });
  const [enviado, setEnviado] = useState(false);

  // Handler generico que actualiza cualquier campo
  const handleChange = (
    e: ChangeEvent<HTMLInputElement | HTMLTextAreaElement>
  ) => {
    const { name, value } = e.target;
    setFormData((prev) => ({
      ...prev,
      [name]: value,
    }));
  };

  const handleSubmit = (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault(); // Prevenir recarga de pagina
    console.log('Datos enviados:', formData);
    setEnviado(true);
    // Resetear formulario
    setFormData({ nombre: '', email: '', mensaje: '' });
  };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label htmlFor="nombre">Nombre:</label>
        <input
          id="nombre"
          name="nombre"
          type="text"
          value={formData.nombre}
          onChange={handleChange}
          required
        />
      </div>

      <div>
        <label htmlFor="email">Email:</label>
        <input
          id="email"
          name="email"
          type="email"
          value={formData.email}
          onChange={handleChange}
          required
        />
      </div>

      <div>
        <label htmlFor="mensaje">Mensaje:</label>
        <textarea
          id="mensaje"
          name="mensaje"
          value={formData.mensaje}
          onChange={handleChange}
          rows={4}
        />
      </div>

      <button type="submit">Enviar</button>
      {enviado && <p>Formulario enviado correctamente</p>}
    </form>
  );
}
```

---

## Ejemplo Simple: Formulario No Controlado

```tsx
import { useRef, type FormEvent } from 'react';

export function FormularioNoControlado() {
  // useRef para acceder al valor del DOM directamente
  const nombreRef = useRef<HTMLInputElement>(null);
  const emailRef = useRef<HTMLInputElement>(null);
  const mensajeRef = useRef<HTMLTextAreaElement>(null);

  const handleSubmit = (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault();

    const datos = {
      nombre: nombreRef.current?.value ?? '',
      email: emailRef.current?.value ?? '',
      mensaje: mensajeRef.current?.value ?? '',
    };

    console.log('Datos:', datos);

    // Resetear manualmente
    e.currentTarget.reset();
  };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label htmlFor="nombre">Nombre:</label>
        {/* defaultValue en lugar de value */}
        <input id="nombre" ref={nombreRef} type="text" defaultValue="" />
      </div>

      <div>
        <label htmlFor="email">Email:</label>
        <input id="email" ref={emailRef} type="email" defaultValue="" />
      </div>

      <div>
        <label htmlFor="mensaje">Mensaje:</label>
        <textarea id="mensaje" ref={mensajeRef} rows={4} defaultValue="" />
      </div>

      <button type="submit">Enviar</button>
    </form>
  );
}
```

---

## Ejemplo Empresarial: Formulario de Registro con Validacion

```tsx
import { useState, type FormEvent, type ChangeEvent } from 'react';

interface RegistroData {
  nombre: string;
  apellido: string;
  email: string;
  password: string;
  confirmPassword: string;
  telefono: string;
  aceptaTerminos: boolean;
}

interface RegistroErrors {
  [key: string]: string;
}

const INITIAL_STATE: RegistroData = {
  nombre: '',
  apellido: '',
  email: '',
  password: '',
  confirmPassword: '',
  telefono: '',
  aceptaTerminos: false,
};

// Funcion de validacion separada para testeo
function validarFormulario(data: RegistroData): RegistroErrors {
  const errors: RegistroErrors = {};

  if (!data.nombre.trim()) {
    errors.nombre = 'El nombre es obligatorio';
  } else if (data.nombre.length < 2) {
    errors.nombre = 'El nombre debe tener al menos 2 caracteres';
  }

  if (!data.email.trim()) {
    errors.email = 'El email es obligatorio';
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(data.email)) {
    errors.email = 'El email no es valido';
  }

  if (!data.password) {
    errors.password = 'La contrasena es obligatoria';
  } else if (data.password.length < 8) {
    errors.password = 'La contrasena debe tener al menos 8 caracteres';
  } else if (!/[A-Z]/.test(data.password)) {
    errors.password = 'Debe contener al menos una mayuscula';
  } else if (!/[0-9]/.test(data.password)) {
    errors.password = 'Debe contener al menos un numero';
  }

  if (data.password !== data.confirmPassword) {
    errors.confirmPassword = 'Las contrasenas no coinciden';
  }

  if (data.telefono && !/^\+?[0-9]{9,15}$/.test(data.telefono)) {
    errors.telefono = 'El telefono no es valido';
  }

  if (!data.aceptaTerminos) {
    errors.aceptaTerminos = 'Debes aceptar los terminos';
  }

  return errors;
}

export function FormularioRegistro() {
  const [formData, setFormData] = useState<RegistroData>(INITIAL_STATE);
  const [errors, setErrors] = useState<RegistroErrors>({});
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [touched, setTouched] = useState<Set<string>>(new Set());

  const handleChange = (e: ChangeEvent<HTMLInputElement>) => {
    const { name, value, type, checked } = e.target;
    const newValue = type === 'checkbox' ? checked : value;

    setFormData((prev) => ({ ...prev, [name]: newValue }));

    // Validar solo campos tocados
    if (touched.has(name)) {
      const newErrors = validarFormulario({
        ...formData,
        [name]: newValue,
      } as RegistroData);
      setErrors((prev) => ({
        ...prev,
        [name]: newErrors[name] || '',
      }));
    }
  };

  const handleBlur = (e: React.FocusEvent<HTMLInputElement>) => {
    const { name } = e.target;
    setTouched((prev) => new Set(prev).add(name));

    // Validar al perder foco
    const newErrors = validarFormulario(formData);
    setErrors((prev) => ({
      ...prev,
      [name]: newErrors[name] || '',
    }));
  };

  const handleSubmit = async (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault();

    const validationErrors = validarFormulario(formData);
    setErrors(validationErrors);

    if (Object.keys(validationErrors).length > 0) {
      return;
    }

    setIsSubmitting(true);
    try {
      const response = await fetch('/api/registro', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(formData),
      });

      if (!response.ok) throw new Error('Error en el registro');

      setFormData(INITIAL_STATE);
      setTouched(new Set());
      alert('Registro exitoso');
    } catch (error) {
      setErrors({ submit: 'Error al registrar. Intenta de nuevo.' });
    } finally {
      setIsSubmitting(false);
    }
  };

  return (
    <form onSubmit={handleSubmit} noValidate>
      <div>
        <label htmlFor="nombre">Nombre *</label>
        <input
          id="nombre"
          name="nombre"
          value={formData.nombre}
          onChange={handleChange}
          onBlur={handleBlur}
          aria-invalid={!!errors.nombre}
          aria-describedby={errors.nombre ? 'nombre-error' : undefined}
        />
        {errors.nombre && (
          <span id="nombre-error" role="alert" className="error">
            {errors.nombre}
          </span>
        )}
      </div>

      <div>
        <label htmlFor="email">Email *</label>
        <input
          id="email"
          name="email"
          type="email"
          value={formData.email}
          onChange={handleChange}
          onBlur={handleBlur}
          aria-invalid={!!errors.email}
        />
        {errors.email && <span role="alert" className="error">{errors.email}</span>}
      </div>

      <div>
        <label htmlFor="password">Contrasena *</label>
        <input
          id="password"
          name="password"
          type="password"
          value={formData.password}
          onChange={handleChange}
          onBlur={handleBlur}
          aria-invalid={!!errors.password}
        />
        {errors.password && <span role="alert" className="error">{errors.password}</span>}
      </div>

      <div>
        <label htmlFor="confirmPassword">Confirmar contrasena *</label>
        <input
          id="confirmPassword"
          name="confirmPassword"
          type="password"
          value={formData.confirmPassword}
          onChange={handleChange}
          onBlur={handleBlur}
          aria-invalid={!!errors.confirmPassword}
        />
        {errors.confirmPassword && (
          <span role="alert" className="error">{errors.confirmPassword}</span>
        )}
      </div>

      <div>
        <label>
          <input
            name="aceptaTerminos"
            type="checkbox"
            checked={formData.aceptaTerminos}
            onChange={handleChange}
          />
          Acepto los terminos y condiciones *
        </label>
        {errors.aceptaTerminos && (
          <span role="alert" className="error">{errors.aceptaTerminos}</span>
        )}
      </div>

      {errors.submit && <div className="error-general">{errors.submit}</div>}

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Registrando...' : 'Registrarse'}
      </button>
    </form>
  );
}
```

---

## Eventos de Formulario en React

```mermaid
graph TD
    A[Eventos de Formulario] --> B[onChange]
    A --> C[onSubmit]
    A --> D[onBlur]
    A --> E[onFocus]
    A --> F[onInput]
    A --> G[onReset]

    B --> B1[Se dispara en cada cambio de valor]
    C --> C1[Se dispara al enviar el formulario]
    D --> D1[Se dispara al perder el foco]
    E --> E1[Se dispara al ganar el foco]
    F --> F1[Similar a onChange en React]
    G --> G1[Se dispara al resetear]

    style B fill:#4CAF50,color:#fff
    style C fill:#2196F3,color:#fff
    style D fill:#FF9800,color:#fff
```

---

## Manejo de Diferentes Tipos de Input

```tsx
import { useState, type ChangeEvent } from 'react';

interface FormularioCompleto {
  texto: string;
  numero: number;
  email: string;
  password: string;
  textarea: string;
  select: string;
  radio: string;
  checkbox: boolean;
  checkboxMultiple: string[];
  fecha: string;
  archivo: File | null;
  rango: number;
  color: string;
}

export function TodosLosInputs() {
  const [form, setForm] = useState<FormularioCompleto>({
    texto: '',
    numero: 0,
    email: '',
    password: '',
    textarea: '',
    select: '',
    radio: '',
    checkbox: false,
    checkboxMultiple: [],
    fecha: '',
    archivo: null,
    rango: 50,
    color: '#000000',
  });

  const handleChange = (
    e: ChangeEvent<HTMLInputElement | HTMLTextAreaElement | HTMLSelectElement>
  ) => {
    const { name, type } = e.target;

    if (type === 'checkbox' && e.target instanceof HTMLInputElement) {
      if (name === 'checkbox') {
        setForm((prev) => ({ ...prev, [name]: e.target.checked }));
      } else {
        // Checkbox multiple
        const value = (e.target as HTMLInputElement).value;
        setForm((prev) => ({
          ...prev,
          checkboxMultiple: prev.checkboxMultiple.includes(value)
            ? prev.checkboxMultiple.filter((v) => v !== value)
            : [...prev.checkboxMultiple, value],
        }));
      }
    } else if (type === 'file' && e.target instanceof HTMLInputElement) {
      setForm((prev) => ({
        ...prev,
        archivo: e.target.files?.[0] ?? null,
      }));
    } else if (type === 'number' || type === 'range') {
      setForm((prev) => ({
        ...prev,
        [name]: Number((e.target as HTMLInputElement).value),
      }));
    } else {
      setForm((prev) => ({ ...prev, [name]: e.target.value }));
    }
  };

  return (
    <form>
      {/* Texto */}
      <input name="texto" value={form.texto} onChange={handleChange} />

      {/* Numero */}
      <input name="numero" type="number" value={form.numero} onChange={handleChange} />

      {/* Select */}
      <select name="select" value={form.select} onChange={handleChange}>
        <option value="">Selecciona...</option>
        <option value="opcion1">Opcion 1</option>
        <option value="opcion2">Opcion 2</option>
      </select>

      {/* Radio */}
      <label>
        <input type="radio" name="radio" value="a" checked={form.radio === 'a'} onChange={handleChange} />
        Opcion A
      </label>
      <label>
        <input type="radio" name="radio" value="b" checked={form.radio === 'b'} onChange={handleChange} />
        Opcion B
      </label>

      {/* Checkbox */}
      <label>
        <input type="checkbox" name="checkbox" checked={form.checkbox} onChange={handleChange} />
        Acepto terminos
      </label>

      {/* Textarea */}
      <textarea name="textarea" value={form.textarea} onChange={handleChange} />

      {/* Fecha */}
      <input name="fecha" type="date" value={form.fecha} onChange={handleChange} />

      {/* Rango */}
      <input name="rango" type="range" min={0} max={100} value={form.rango} onChange={handleChange} />
    </form>
  );
}
```

---

## Tabla Comparativa: Controlado vs No Controlado

| Caracteristica | Controlado | No Controlado |
|----------------|-----------|---------------|
| Fuente de verdad | Estado React | DOM |
| Acceso al valor | `state` | `ref.current.value` |
| Re-renders | Cada cambio | Ninguno |
| Validacion en tiempo real | Si | No |
| Formateo en tiempo real | Si | No |
| Reseteo | `setState(initial)` | `form.reset()` |
| Prop del input | `value` | `defaultValue` |
| Evento principal | `onChange` | `onSubmit` |
| Inputs de archivo | No soportado | Soportado |
| Rendimiento | Menor con muchos campos | Mayor |
| Complejidad | Mayor | Menor |
| Testing | Mas facil | Mas dificil |

---

## Errores Comunes

### 1. No prevenir el comportamiento por defecto

```tsx
// MAL: la pagina se recarga
const handleSubmit = (data: FormData) => {
  console.log(data);
};

// BIEN: preventDefault evita la recarga
const handleSubmit = (e: FormEvent) => {
  e.preventDefault();
  console.log(formData);
};
```

### 2. Mezclar controlado y no controlado

```tsx
// MAL: value sin onChange causa input de solo lectura
<input value={nombre} />

// MAL: cambiar de no controlado a controlado
const [nombre, setNombre] = useState<string | undefined>(undefined);
// En el primer render value es undefined (no controlado)
// Cuando se actualiza, pasa a controlado -> Warning de React

// BIEN: siempre inicializar con string vacio
const [nombre, setNombre] = useState('');
<input value={nombre} onChange={(e) => setNombre(e.target.value)} />
```

### 3. Mutar el estado directamente

```tsx
// MAL: mutar objeto directamente
const handleChange = (e: ChangeEvent<HTMLInputElement>) => {
  formData.nombre = e.target.value; // NO hacer esto
  setFormData(formData);
};

// BIEN: crear nuevo objeto
const handleChange = (e: ChangeEvent<HTMLInputElement>) => {
  setFormData((prev) => ({ ...prev, nombre: e.target.value }));
};
```

### 4. No usar htmlFor en labels

```tsx
// MAL: label no asociado al input
<label>Nombre</label>
<input id="nombre" />

// BIEN: label asociado correctamente
<label htmlFor="nombre">Nombre</label>
<input id="nombre" />
```

---

## Mejores Practicas

1. **Usar `noValidate` en el form** cuando implementas validacion custom para evitar la validacion nativa del navegador
2. **Siempre usar `e.preventDefault()`** en el handler de submit
3. **Inicializar el estado con valores definidos** (string vacio, no undefined)
4. **Separar la logica de validacion** del componente para facilitar el testing
5. **Usar `aria-invalid` y `role="alert"`** para accesibilidad
6. **Deshabilitar el boton de submit** mientras se envia el formulario
7. **Usar un handler generico** para multiples campos en vez de un handler por campo
8. **Considerar React Hook Form** para formularios con mas de 5 campos
9. **Asociar labels con inputs** usando `htmlFor` e `id`
10. **Mostrar errores solo en campos tocados** (touched) para mejor UX

---

## Checklist

- [ ] Entiendo la diferencia entre controlado y no controlado
- [ ] Se cuando usar cada enfoque
- [ ] Puedo manejar todos los tipos de input (text, number, select, radio, checkbox, file, date)
- [ ] Implemento validacion con feedback visual
- [ ] Uso aria-invalid y role="alert" para accesibilidad
- [ ] Prevengo el comportamiento por defecto con preventDefault
- [ ] Manejo el estado de carga (isSubmitting)
- [ ] Separo la logica de validacion del componente

---

## Errores Tipicos en Entrevistas

1. **No saber explicar la diferencia entre controlado y no controlado** - Es la pregunta mas comun sobre formularios en React
2. **Decir que no controlado es "malo"** - Ambos tienen casos de uso validos
3. **Olvidar que los inputs de archivo siempre son no controlados** - React no puede controlar el valor de `<input type="file" />`
4. **No mencionar el rendimiento** - En formularios grandes, los re-renders de controlados son un problema real
5. **No conocer React Hook Form** - En entrevistas senior se espera que conozcas librerias de formularios

---

## Enlaces Oficiales

- [React - Input](https://react.dev/reference/react-dom/components/input)
- [React - Textarea](https://react.dev/reference/react-dom/components/textarea)
- [React - Select](https://react.dev/reference/react-dom/components/select)
- [React - Form](https://react.dev/reference/react-dom/components/form)
- [MDN - Formularios HTML](https://developer.mozilla.org/es/docs/Learn/Forms)

---

[← Volver al indice](./README.md) | [Siguiente: React Hook Form →](./02-react-hook-form.md)
