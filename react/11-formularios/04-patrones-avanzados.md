# 04 - Formularios Avanzados

[← Anterior: Validacion con Zod](./03-validacion-zod.md) | [Siguiente: Server Actions →](./05-server-actions-forms.md)

---

## Explicacion Teorica

Los formularios avanzados en React van mas alla de los campos estaticos con validacion simple. En aplicaciones empresariales reales, los formularios frecuentemente incluyen **campos dinamicos** que se agregan y eliminan, **formularios multi-paso** (wizards) que guian al usuario a traves de secciones, **carga de archivos** con previsualizacion y progreso, y **formularios condicionales** cuya estructura cambia segun las respuestas del usuario. Estos patrones requieren una combinacion cuidadosa de React Hook Form, Zod, y tecnicas de gestion de estado.

### Patrones Avanzados

```mermaid
graph TD
    A[Formularios Avanzados] --> B[Campos Dinamicos]
    A --> C[Multi-Step / Wizard]
    A --> D[File Upload]
    A --> E[Condicionales]

    B --> B1[useFieldArray]
    B --> B2[Agregar / Eliminar campos]
    B --> B3[Reordenar campos]

    C --> C1[Estado del paso actual]
    C --> C2[Validacion por paso]
    C --> C3[Navegacion adelante/atras]
    C --> C4[Barra de progreso]

    D --> D1[Input file]
    D --> D2[Drag and Drop]
    D --> D3[Preview de imagen]
    D --> D4[Barra de progreso]

    E --> E1[watch + renderizado condicional]
    E --> E2[Esquemas Zod dinamicos]
    E --> E3[Campos dependientes]

    style A fill:#9C27B0,color:#fff
    style B fill:#4CAF50,color:#fff
    style C fill:#2196F3,color:#fff
    style D fill:#FF9800,color:#fff
```

---

## Cuando Usar y Cuando NO Usar

### Usar formularios avanzados cuando:

- El formulario tiene mas de 10 campos y necesita organizarse en pasos
- Los usuarios necesitan agregar/eliminar items (lineas de factura, experiencia laboral)
- Se requiere carga de archivos con validacion de tipo y tamano
- La estructura del formulario cambia segun selecciones del usuario
- El proceso de llenado es largo y requiere guardar progreso

### NO usar estos patrones cuando:

- Un formulario simple con pocos campos es suficiente
- No hay justificacion de UX para dividir en pasos
- La complejidad adicional no aporta valor al usuario

---

## Ventajas y Desventajas

| Ventajas | Desventajas |
|----------|-------------|
| Mejor UX en formularios largos | Mayor complejidad de implementacion |
| Validacion progresiva por pasos | Mas estado que gestionar |
| Flexibilidad para datos variables | Mas dificil de testear |
| Experiencia guiada para el usuario | Mayor probabilidad de bugs |
| Reduccion de errores del usuario | Requiere mas planificacion |

---

## 1. Campos Dinamicos con useFieldArray

```tsx
import { useForm, useFieldArray } from 'react-hook-form';
import { z } from 'zod';
import { zodResolver } from '@hookform/resolvers/zod';

const experienciaSchema = z.object({
  empresa: z.string().min(1, 'Empresa requerida'),
  cargo: z.string().min(1, 'Cargo requerido'),
  fechaInicio: z.string().min(1, 'Fecha requerida'),
  fechaFin: z.string().optional(),
  actual: z.boolean().default(false),
  descripcion: z.string().max(500).optional(),
});

const cvSchema = z.object({
  nombreCompleto: z.string().min(2, 'Nombre requerido'),
  email: z.string().email('Email invalido'),
  telefono: z.string().min(9, 'Telefono invalido'),
  resumenProfesional: z.string().min(50, 'Minimo 50 caracteres').max(500),
  experiencia: z.array(experienciaSchema).min(1, 'Agrega al menos una experiencia'),
  habilidades: z.array(z.object({
    nombre: z.string().min(1, 'Habilidad requerida'),
    nivel: z.enum(['basico', 'intermedio', 'avanzado', 'experto']),
  })).min(1, 'Agrega al menos una habilidad'),
  idiomas: z.array(z.object({
    idioma: z.string().min(1),
    nivel: z.enum(['A1', 'A2', 'B1', 'B2', 'C1', 'C2', 'nativo']),
  })),
});

type CVFormData = z.infer<typeof cvSchema>;

export function FormularioCV() {
  const {
    register,
    control,
    handleSubmit,
    watch,
    formState: { errors },
  } = useForm<CVFormData>({
    resolver: zodResolver(cvSchema),
    defaultValues: {
      nombreCompleto: '',
      email: '',
      telefono: '',
      resumenProfesional: '',
      experiencia: [{ empresa: '', cargo: '', fechaInicio: '', fechaFin: '', actual: false }],
      habilidades: [{ nombre: '', nivel: 'intermedio' }],
      idiomas: [],
    },
  });

  const {
    fields: experienciaFields,
    append: appendExperiencia,
    remove: removeExperiencia,
    move: moveExperiencia,
  } = useFieldArray({ control, name: 'experiencia' });

  const {
    fields: habilidadFields,
    append: appendHabilidad,
    remove: removeHabilidad,
  } = useFieldArray({ control, name: 'habilidades' });

  const {
    fields: idiomaFields,
    append: appendIdioma,
    remove: removeIdioma,
  } = useFieldArray({ control, name: 'idiomas' });

  const onSubmit = async (data: CVFormData) => {
    console.log('CV completo:', data);
    await fetch('/api/cv', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(data),
    });
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate>
      <h2>Curriculum Vitae</h2>

      {/* Datos personales */}
      <section>
        <h3>Datos Personales</h3>
        <input {...register('nombreCompleto')} placeholder="Nombre completo" />
        {errors.nombreCompleto && <span>{errors.nombreCompleto.message}</span>}

        <input {...register('email')} type="email" placeholder="Email" />
        <input {...register('telefono')} placeholder="Telefono" />

        <textarea {...register('resumenProfesional')} placeholder="Resumen profesional" rows={4} />
        {errors.resumenProfesional && <span>{errors.resumenProfesional.message}</span>}
      </section>

      {/* Experiencia - Campo dinamico */}
      <section>
        <h3>Experiencia Laboral</h3>
        {experienciaFields.map((field, index) => {
          const esActual = watch(`experiencia.${index}.actual`);
          return (
            <div key={field.id} className="experiencia-item">
              <input {...register(`experiencia.${index}.empresa`)} placeholder="Empresa" />
              <input {...register(`experiencia.${index}.cargo`)} placeholder="Cargo" />
              <input {...register(`experiencia.${index}.fechaInicio`)} type="date" />

              <label>
                <input {...register(`experiencia.${index}.actual`)} type="checkbox" />
                Trabajo actual
              </label>

              {!esActual && (
                <input {...register(`experiencia.${index}.fechaFin`)} type="date" />
              )}

              <textarea {...register(`experiencia.${index}.descripcion`)} placeholder="Descripcion" />

              <div className="field-actions">
                {index > 0 && (
                  <button type="button" onClick={() => moveExperiencia(index, index - 1)}>
                    Subir
                  </button>
                )}
                {index < experienciaFields.length - 1 && (
                  <button type="button" onClick={() => moveExperiencia(index, index + 1)}>
                    Bajar
                  </button>
                )}
                {experienciaFields.length > 1 && (
                  <button type="button" onClick={() => removeExperiencia(index)}>
                    Eliminar
                  </button>
                )}
              </div>
            </div>
          );
        })}
        <button
          type="button"
          onClick={() => appendExperiencia({ empresa: '', cargo: '', fechaInicio: '', actual: false })}
        >
          Agregar Experiencia
        </button>
        {errors.experiencia?.root && <span>{errors.experiencia.root.message}</span>}
      </section>

      {/* Habilidades */}
      <section>
        <h3>Habilidades</h3>
        {habilidadFields.map((field, index) => (
          <div key={field.id} className="habilidad-row">
            <input {...register(`habilidades.${index}.nombre`)} placeholder="Habilidad" />
            <select {...register(`habilidades.${index}.nivel`)}>
              <option value="basico">Basico</option>
              <option value="intermedio">Intermedio</option>
              <option value="avanzado">Avanzado</option>
              <option value="experto">Experto</option>
            </select>
            <button type="button" onClick={() => removeHabilidad(index)}>X</button>
          </div>
        ))}
        <button type="button" onClick={() => appendHabilidad({ nombre: '', nivel: 'intermedio' })}>
          Agregar Habilidad
        </button>
      </section>

      {/* Idiomas */}
      <section>
        <h3>Idiomas</h3>
        {idiomaFields.map((field, index) => (
          <div key={field.id}>
            <input {...register(`idiomas.${index}.idioma`)} placeholder="Idioma" />
            <select {...register(`idiomas.${index}.nivel`)}>
              <option value="A1">A1</option>
              <option value="A2">A2</option>
              <option value="B1">B1</option>
              <option value="B2">B2</option>
              <option value="C1">C1</option>
              <option value="C2">C2</option>
              <option value="nativo">Nativo</option>
            </select>
            <button type="button" onClick={() => removeIdioma(index)}>X</button>
          </div>
        ))}
        <button type="button" onClick={() => appendIdioma({ idioma: '', nivel: 'B1' })}>
          Agregar Idioma
        </button>
      </section>

      <button type="submit">Guardar CV</button>
    </form>
  );
}
```

---

## 2. Formularios Multi-Step (Wizard)

```mermaid
graph LR
    A[Paso 1: Datos Personales] --> B[Paso 2: Direccion]
    B --> C[Paso 3: Pago]
    C --> D[Paso 4: Confirmacion]
    D --> E[Enviar]

    style A fill:#4CAF50,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#2196F3,color:#fff
```

```tsx
import { useState } from 'react';
import { useForm, type UseFormReturn } from 'react-hook-form';
import { z } from 'zod';
import { zodResolver } from '@hookform/resolvers/zod';

// Esquemas por paso
const paso1Schema = z.object({
  nombre: z.string().min(2, 'Nombre requerido'),
  email: z.string().email('Email invalido'),
  telefono: z.string().min(9, 'Telefono requerido'),
});

const paso2Schema = z.object({
  calle: z.string().min(5, 'Direccion requerida'),
  ciudad: z.string().min(2, 'Ciudad requerida'),
  codigoPostal: z.string().regex(/^[0-9]{5}$/, 'CP invalido'),
  pais: z.string().min(2, 'Pais requerido'),
});

const paso3Schema = z.object({
  metodoPago: z.enum(['tarjeta', 'transferencia', 'paypal']),
  numeroTarjeta: z.string().optional(),
  titular: z.string().optional(),
}).refine(
  (data) => {
    if (data.metodoPago === 'tarjeta') {
      return data.numeroTarjeta && data.numeroTarjeta.length >= 16;
    }
    return true;
  },
  { message: 'Numero de tarjeta requerido', path: ['numeroTarjeta'] }
);

// Esquema completo
const checkoutSchema = paso1Schema.merge(paso2Schema).merge(paso3Schema);
type CheckoutData = z.infer<typeof checkoutSchema>;

// Esquemas por paso para validacion parcial
const schemasPorPaso = [paso1Schema, paso2Schema, paso3Schema] as const;

const PASOS = ['Datos Personales', 'Direccion', 'Pago', 'Confirmacion'];

export function FormularioMultiStep() {
  const [pasoActual, setPasoActual] = useState(0);

  const form = useForm<CheckoutData>({
    resolver: zodResolver(checkoutSchema),
    defaultValues: {
      nombre: '',
      email: '',
      telefono: '',
      calle: '',
      ciudad: '',
      codigoPostal: '',
      pais: '',
      metodoPago: 'tarjeta',
      numeroTarjeta: '',
      titular: '',
    },
    mode: 'onBlur',
  });

  const { handleSubmit, trigger, watch, formState: { errors } } = form;

  // Validar solo los campos del paso actual antes de avanzar
  const avanzar = async () => {
    const camposPorPaso: (keyof CheckoutData)[][] = [
      ['nombre', 'email', 'telefono'],
      ['calle', 'ciudad', 'codigoPostal', 'pais'],
      ['metodoPago', 'numeroTarjeta', 'titular'],
    ];

    const esValido = await trigger(camposPorPaso[pasoActual]);
    if (esValido) {
      setPasoActual((prev) => Math.min(prev + 1, PASOS.length - 1));
    }
  };

  const retroceder = () => {
    setPasoActual((prev) => Math.max(prev - 1, 0));
  };

  const onSubmit = async (data: CheckoutData) => {
    console.log('Checkout completo:', data);
    await fetch('/api/checkout', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(data),
    });
  };

  const todosLosDatos = watch();

  return (
    <div className="multi-step-form">
      {/* Barra de progreso */}
      <div className="progress-bar">
        {PASOS.map((paso, index) => (
          <div
            key={paso}
            className={`step ${index <= pasoActual ? 'active' : ''} ${index < pasoActual ? 'completed' : ''}`}
          >
            <span className="step-number">{index + 1}</span>
            <span className="step-label">{paso}</span>
          </div>
        ))}
      </div>

      <form onSubmit={handleSubmit(onSubmit)} noValidate>
        {/* Paso 1: Datos Personales */}
        {pasoActual === 0 && (
          <div className="step-content">
            <h3>Datos Personales</h3>
            <input {...form.register('nombre')} placeholder="Nombre completo" />
            {errors.nombre && <span>{errors.nombre.message}</span>}

            <input {...form.register('email')} type="email" placeholder="Email" />
            {errors.email && <span>{errors.email.message}</span>}

            <input {...form.register('telefono')} placeholder="Telefono" />
            {errors.telefono && <span>{errors.telefono.message}</span>}
          </div>
        )}

        {/* Paso 2: Direccion */}
        {pasoActual === 1 && (
          <div className="step-content">
            <h3>Direccion de Envio</h3>
            <input {...form.register('calle')} placeholder="Calle y numero" />
            {errors.calle && <span>{errors.calle.message}</span>}

            <input {...form.register('ciudad')} placeholder="Ciudad" />
            {errors.ciudad && <span>{errors.ciudad.message}</span>}

            <input {...form.register('codigoPostal')} placeholder="Codigo Postal" />
            {errors.codigoPostal && <span>{errors.codigoPostal.message}</span>}

            <input {...form.register('pais')} placeholder="Pais" />
            {errors.pais && <span>{errors.pais.message}</span>}
          </div>
        )}

        {/* Paso 3: Pago */}
        {pasoActual === 2 && (
          <div className="step-content">
            <h3>Metodo de Pago</h3>
            <select {...form.register('metodoPago')}>
              <option value="tarjeta">Tarjeta de credito</option>
              <option value="transferencia">Transferencia bancaria</option>
              <option value="paypal">PayPal</option>
            </select>

            {watch('metodoPago') === 'tarjeta' && (
              <>
                <input {...form.register('numeroTarjeta')} placeholder="Numero de tarjeta" />
                {errors.numeroTarjeta && <span>{errors.numeroTarjeta.message}</span>}

                <input {...form.register('titular')} placeholder="Titular" />
              </>
            )}
          </div>
        )}

        {/* Paso 4: Confirmacion */}
        {pasoActual === 3 && (
          <div className="step-content">
            <h3>Confirmacion del Pedido</h3>
            <div className="resumen">
              <p><strong>Nombre:</strong> {todosLosDatos.nombre}</p>
              <p><strong>Email:</strong> {todosLosDatos.email}</p>
              <p><strong>Direccion:</strong> {todosLosDatos.calle}, {todosLosDatos.ciudad}</p>
              <p><strong>CP:</strong> {todosLosDatos.codigoPostal}</p>
              <p><strong>Pago:</strong> {todosLosDatos.metodoPago}</p>
            </div>
          </div>
        )}

        {/* Navegacion */}
        <div className="step-navigation">
          {pasoActual > 0 && (
            <button type="button" onClick={retroceder}>
              Anterior
            </button>
          )}

          {pasoActual < PASOS.length - 1 ? (
            <button type="button" onClick={avanzar}>
              Siguiente
            </button>
          ) : (
            <button type="submit">
              Confirmar Pedido
            </button>
          )}
        </div>
      </form>
    </div>
  );
}
```

---

## 3. Carga de Archivos (File Upload)

```tsx
import { useState, useRef, type DragEvent } from 'react';
import { useForm } from 'react-hook-form';
import { z } from 'zod';
import { zodResolver } from '@hookform/resolvers/zod';

const MAX_FILE_SIZE = 5 * 1024 * 1024; // 5MB
const TIPOS_PERMITIDOS = ['image/jpeg', 'image/png', 'image/webp', 'application/pdf'];

const archivoSchema = z.object({
  titulo: z.string().min(1, 'Titulo requerido'),
  descripcion: z.string().max(500).optional(),
  categoria: z.enum(['documento', 'imagen', 'otro']),
});

type ArchivoFormData = z.infer<typeof archivoSchema>;

interface ArchivoPreview {
  file: File;
  preview: string;
  progress: number;
}

export function FormularioArchivos() {
  const [archivos, setArchivos] = useState<ArchivoPreview[]>([]);
  const [isDragging, setIsDragging] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const inputRef = useRef<HTMLInputElement>(null);

  const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm<ArchivoFormData>({
    resolver: zodResolver(archivoSchema),
    defaultValues: { titulo: '', descripcion: '', categoria: 'documento' },
  });

  const validarArchivo = (file: File): string | null => {
    if (file.size > MAX_FILE_SIZE) {
      return `${file.name} excede el tamano maximo de 5MB`;
    }
    if (!TIPOS_PERMITIDOS.includes(file.type)) {
      return `${file.name}: tipo no permitido. Usa JPG, PNG, WebP o PDF`;
    }
    return null;
  };

  const agregarArchivos = (fileList: FileList | File[]) => {
    const nuevosArchivos: ArchivoPreview[] = [];
    const errores: string[] = [];

    Array.from(fileList).forEach((file) => {
      const errorValidacion = validarArchivo(file);
      if (errorValidacion) {
        errores.push(errorValidacion);
        return;
      }

      const preview = file.type.startsWith('image/')
        ? URL.createObjectURL(file)
        : '/icons/documento.svg';

      nuevosArchivos.push({ file, preview, progress: 0 });
    });

    if (errores.length > 0) {
      setError(errores.join('. '));
    } else {
      setError(null);
    }

    setArchivos((prev) => [...prev, ...nuevosArchivos]);
  };

  const eliminarArchivo = (index: number) => {
    setArchivos((prev) => {
      const nuevo = [...prev];
      URL.revokeObjectURL(nuevo[index].preview); // Liberar memoria
      nuevo.splice(index, 1);
      return nuevo;
    });
  };

  // Drag and Drop handlers
  const handleDragEnter = (e: DragEvent) => {
    e.preventDefault();
    setIsDragging(true);
  };

  const handleDragLeave = (e: DragEvent) => {
    e.preventDefault();
    setIsDragging(false);
  };

  const handleDrop = (e: DragEvent) => {
    e.preventDefault();
    setIsDragging(false);
    if (e.dataTransfer.files.length > 0) {
      agregarArchivos(e.dataTransfer.files);
    }
  };

  const subirArchivo = async (archivo: ArchivoPreview, index: number): Promise<string> => {
    const formData = new FormData();
    formData.append('file', archivo.file);

    return new Promise((resolve, reject) => {
      const xhr = new XMLHttpRequest();

      xhr.upload.addEventListener('progress', (e) => {
        if (e.lengthComputable) {
          const progreso = Math.round((e.loaded / e.total) * 100);
          setArchivos((prev) => {
            const nuevo = [...prev];
            nuevo[index] = { ...nuevo[index], progress: progreso };
            return nuevo;
          });
        }
      });

      xhr.addEventListener('load', () => {
        if (xhr.status >= 200 && xhr.status < 300) {
          resolve(xhr.responseText);
        } else {
          reject(new Error(`Error al subir ${archivo.file.name}`));
        }
      });

      xhr.addEventListener('error', () => reject(new Error('Error de red')));
      xhr.open('POST', '/api/upload');
      xhr.send(formData);
    });
  };

  const onSubmit = async (data: ArchivoFormData) => {
    if (archivos.length === 0) {
      setError('Agrega al menos un archivo');
      return;
    }

    try {
      // Subir archivos con progreso
      const urls = await Promise.all(
        archivos.map((archivo, index) => subirArchivo(archivo, index))
      );

      // Enviar metadatos
      await fetch('/api/documentos', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ ...data, archivos: urls }),
      });

      // Limpiar
      archivos.forEach((a) => URL.revokeObjectURL(a.preview));
      setArchivos([]);
    } catch (err) {
      setError('Error al subir archivos');
    }
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate>
      <input {...register('titulo')} placeholder="Titulo" />
      {errors.titulo && <span>{errors.titulo.message}</span>}

      <textarea {...register('descripcion')} placeholder="Descripcion" />

      <select {...register('categoria')}>
        <option value="documento">Documento</option>
        <option value="imagen">Imagen</option>
        <option value="otro">Otro</option>
      </select>

      {/* Zona de Drag & Drop */}
      <div
        className={`drop-zone ${isDragging ? 'dragging' : ''}`}
        onDragEnter={handleDragEnter}
        onDragOver={(e) => e.preventDefault()}
        onDragLeave={handleDragLeave}
        onDrop={handleDrop}
        onClick={() => inputRef.current?.click()}
      >
        <p>Arrastra archivos aqui o haz clic para seleccionar</p>
        <p className="hint">JPG, PNG, WebP, PDF - Maximo 5MB</p>
        <input
          ref={inputRef}
          type="file"
          multiple
          accept={TIPOS_PERMITIDOS.join(',')}
          onChange={(e) => e.target.files && agregarArchivos(e.target.files)}
          style={{ display: 'none' }}
        />
      </div>

      {error && <div className="error">{error}</div>}

      {/* Lista de archivos con preview */}
      {archivos.length > 0 && (
        <div className="archivos-lista">
          {archivos.map((archivo, index) => (
            <div key={`${archivo.file.name}-${index}`} className="archivo-item">
              {archivo.file.type.startsWith('image/') && (
                <img src={archivo.preview} alt={archivo.file.name} width={60} height={60} />
              )}
              <div className="archivo-info">
                <span>{archivo.file.name}</span>
                <span>{(archivo.file.size / 1024).toFixed(1)} KB</span>
                {archivo.progress > 0 && archivo.progress < 100 && (
                  <div className="progress-bar">
                    <div style={{ width: `${archivo.progress}%` }} />
                  </div>
                )}
              </div>
              <button type="button" onClick={() => eliminarArchivo(index)}>X</button>
            </div>
          ))}
        </div>
      )}

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Subiendo...' : 'Subir Documentos'}
      </button>
    </form>
  );
}
```

---

## Tabla Comparativa de Patrones

| Patron | Complejidad | Caso de Uso | Libreria Recomendada |
|--------|------------|-------------|---------------------|
| Campos Dinamicos | Media | Facturas, CVs, listas | useFieldArray (RHF) |
| Multi-Step | Alta | Checkout, onboarding | RHF + estado de paso |
| File Upload | Media-Alta | Documentos, imagenes | Input nativo + XHR/fetch |
| Condicional | Baja-Media | Formularios adaptativos | watch (RHF) |
| Autoguardado | Media | Borradores, edicion larga | watch + debounce |
| Formularios anidados | Alta | Datos complejos jerarquicos | RHF + Zod nested |

---

## Errores Comunes

### 1. No liberar URLs de previsualizacion

```tsx
// MAL: memory leak al no liberar Object URLs
const preview = URL.createObjectURL(file);
// Nunca se llama URL.revokeObjectURL()

// BIEN: liberar al eliminar o desmontar
useEffect(() => {
  return () => {
    archivos.forEach((a) => URL.revokeObjectURL(a.preview));
  };
}, []);
```

### 2. Validar archivos solo en el backend

```tsx
// MAL: subir sin validar tamano ni tipo
const handleFileChange = (e) => {
  setArchivo(e.target.files[0]); // Sin validacion
};

// BIEN: validar antes de subir
const handleFileChange = (e) => {
  const file = e.target.files[0];
  if (file.size > MAX_SIZE) { setError('Muy grande'); return; }
  if (!TIPOS.includes(file.type)) { setError('Tipo invalido'); return; }
  setArchivo(file);
};
```

### 3. Perder estado al navegar entre pasos

```tsx
// MAL: cada paso tiene su propio useForm
// El estado se pierde al cambiar de paso

// BIEN: un solo useForm para todo el wizard
// Renderizar condicionalmente segun el paso actual
const form = useForm<TodoElFormulario>();
```

### 4. No validar por paso en multi-step

```tsx
// MAL: validar todo al final, el usuario no sabe que fallo
const avanzar = () => setPaso(paso + 1); // Sin validacion

// BIEN: validar los campos del paso actual
const avanzar = async () => {
  const valido = await trigger(camposDelPasoActual);
  if (valido) setPaso(paso + 1);
};
```

---

## Mejores Practicas

1. **Un solo useForm para formularios multi-step** - No crear multiples instancias
2. **Validar por paso con `trigger()`** - Pasar array de campos del paso actual
3. **Liberar Object URLs** con `URL.revokeObjectURL()` al desmontar o eliminar
4. **Validar archivos en frontend Y backend** - Nunca confiar solo en el cliente
5. **Mostrar progreso de upload** - Usar XMLHttpRequest o libreria especializada
6. **Usar `useFieldArray` para campos dinamicos** - No manejar arrays manualmente
7. **Guardar progreso parcial** - Implementar autoguardado en formularios largos
8. **Key unica en campos dinamicos** - Siempre usar `field.id`, nunca el index
9. **Limitar archivos** por cantidad, tamano y tipo
10. **Accesibilidad** - Asegurar que drag & drop tenga alternativa de click

---

## Checklist

- [ ] Implementar campos dinamicos con useFieldArray
- [ ] Crear formularios multi-step con validacion por paso
- [ ] Implementar carga de archivos con validacion
- [ ] Agregar drag & drop para archivos
- [ ] Mostrar progreso de upload
- [ ] Implementar previsualizacion de imagenes
- [ ] Manejar formularios condicionales con watch
- [ ] Implementar autoguardado con debounce
- [ ] Liberar recursos (Object URLs) correctamente
- [ ] Testear cada patron individualmente

---

## Errores Tipicos en Entrevistas

1. **No saber implementar multi-step** - Es un patron muy comun en aplicaciones reales
2. **No mencionar useFieldArray** - Es la forma estandar de manejar campos dinamicos en RHF
3. **Ignorar el manejo de archivos** - File upload es un requisito frecuente
4. **No hablar de validacion por paso** - El `trigger()` con campos especificos es clave
5. **Olvidar la limpieza de memoria** - `URL.revokeObjectURL()` es critico en file previews

---

## Enlaces Oficiales

- [React Hook Form - useFieldArray](https://react-hook-form.com/docs/usefieldarray)
- [MDN - File API](https://developer.mozilla.org/es/docs/Web/API/File_API)
- [MDN - Drag and Drop](https://developer.mozilla.org/es/docs/Web/API/HTML_Drag_and_Drop_API)
- [MDN - FormData](https://developer.mozilla.org/es/docs/Web/API/FormData)

---

[← Anterior: Validacion con Zod](./03-validacion-zod.md) | [Siguiente: Server Actions →](./05-server-actions-forms.md)
