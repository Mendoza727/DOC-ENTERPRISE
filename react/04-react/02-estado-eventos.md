# 02 - Estado y Eventos

## Tabla de contenidos

1. [Introducción](#introducción)
2. [useState](#usestate)
3. [Reglas del estado](#reglas-del-estado)
4. [Actualización del estado](#actualización-del-estado)
5. [Estado con objetos y arrays](#estado-con-objetos-y-arrays)
6. [Eventos sintéticos en React](#eventos-sintéticos-en-react)
7. [Formularios controlados](#formularios-controlados)
8. [Formularios no controlados](#formularios-no-controlados)
9. [Patrones avanzados de estado](#patrones-avanzados-de-estado)
10. [Ejercicios](#ejercicios)
11. [FAQ](#faq)
12. [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)

---

## Introducción

El **estado** es lo que hace que los componentes React sean interactivos. Mientras las props son datos que vienen del padre (lectura), el estado son datos que el propio componente gestiona y que, al cambiar, provocan un **re-render** (React vuelve a ejecutar la función del componente para actualizar la UI).

---

## useState

`useState` es el hook fundamental para añadir estado local a un componente funcional.

```typescript
import { useState } from "react";

const Contador = (): JSX.Element => {
  // useState retorna una tupla: [valorActual, funciónParaCambiar]
  // El argumento es el valor inicial
  const [contador, setContador] = useState<number>(0);

  return (
    <div>
      <p>Contador: {contador}</p>
      <button onClick={() => setContador(contador + 1)}>+1</button>
      <button onClick={() => setContador(contador - 1)}>-1</button>
      <button onClick={() => setContador(0)}>Reset</button>
    </div>
  );
};
```

### Tipado de useState

```typescript
// Inferencia automática (cuando el valor inicial es suficiente)
const [nombre, setNombre] = useState(""); // TypeScript infiere: string
const [edad, setEdad] = useState(0);      // number
const [activo, setActivo] = useState(true); // boolean

// Tipo explícito necesario cuando:
// 1. El valor inicial es null
const [usuario, setUsuario] = useState<Usuario | null>(null);

// 2. El valor inicial es un array vacío
const [items, setItems] = useState<Producto[]>([]);

// 3. El tipo es una unión
const [estado, setEstado] = useState<"idle" | "loading" | "error">("idle");

// 4. El tipo es más complejo que lo inferido
const [form, setForm] = useState<FormData>({
  nombre: "",
  email: "",
  edad: 0,
});
```

### Inicialización perezosa (lazy initialization)

```typescript
// Si el cálculo del valor inicial es costoso, usa una función
const [datos, setDatos] = useState(() => {
  // Esta función solo se ejecuta en el PRIMER render
  const guardados = localStorage.getItem("datos");
  return guardados ? JSON.parse(guardados) : valorPorDefecto;
});

// INCORRECTO: esto se ejecuta en CADA render (desperdicio)
const [datos2, setDatos2] = useState(
  JSON.parse(localStorage.getItem("datos") ?? "null")
);
```

---

## Reglas del estado

### 1. El estado es asíncrono (batching)

```typescript
const Ejemplo = (): JSX.Element => {
  const [count, setCount] = useState(0);

  const handleClick = (): void => {
    setCount(count + 1);
    console.log(count); // Aún muestra el valor ANTERIOR
    // React agrupa (batch) las actualizaciones y re-renderiza UNA vez
  };

  return <button onClick={handleClick}>{count}</button>;
};
```

### 2. El estado es inmutable

```typescript
// INCORRECTO: mutar el estado directamente
const [usuario, setUsuario] = useState({ nombre: "Ana", edad: 28 });
// usuario.nombre = "María"; // NUNCA hacer esto
// setUsuario(usuario);      // React no detecta el cambio (misma referencia)

// CORRECTO: crear un nuevo objeto
setUsuario({ ...usuario, nombre: "María" });
// o con forma funcional:
setUsuario((prev) => ({ ...prev, nombre: "María" }));
```

### 3. Los hooks se llaman siempre en el mismo orden

```typescript
// INCORRECTO: hook dentro de condicional
const Componente = ({ mostrar }: { mostrar: boolean }): JSX.Element => {
  if (mostrar) {
    const [valor, setValor] = useState(""); // ERROR: hook condicional
  }
  return <div />;
};

// CORRECTO: siempre al inicio del componente
const ComponenteCorrecto = ({ mostrar }: { mostrar: boolean }): JSX.Element => {
  const [valor, setValor] = useState("");
  // Usar la condición en el JSX, no en el hook
  return mostrar ? <input value={valor} onChange={(e) => setValor(e.target.value)} /> : <div />;
};
```

---

## Actualización del estado

### Actualización directa vs funcional

```typescript
const Contador = (): JSX.Element => {
  const [count, setCount] = useState(0);

  // Actualización directa: usa el valor actual
  const incrementar = (): void => {
    setCount(count + 1);
  };

  // Actualización funcional: recibe el valor previo
  // Usar cuando el nuevo valor depende del anterior
  const incrementarSeguro = (): void => {
    setCount((prev) => prev + 1);
  };

  // ¿Por qué importa? Batching con múltiples actualizaciones
  const incrementarTres = (): void => {
    // INCORRECTO: las tres usan el mismo 'count' (closure stale)
    setCount(count + 1); // count=0 → 1
    setCount(count + 1); // count=0 → 1 (¡no 2!)
    setCount(count + 1); // count=0 → 1 (¡no 3!)
    // Resultado: count = 1

    // CORRECTO: cada una recibe el valor actualizado
    setCount((prev) => prev + 1); // prev=0 → 1
    setCount((prev) => prev + 1); // prev=1 → 2
    setCount((prev) => prev + 1); // prev=2 → 3
    // Resultado: count = 3
  };

  return (
    <div>
      <p>{count}</p>
      <button onClick={incrementarTres}>+3</button>
    </div>
  );
};
```

### Diagrama de batching

```mermaid
flowchart TD
    A["setCount(count + 1)<br/>setCount(count + 1)<br/>setCount(count + 1)"] --> B["React agrupa (batch)<br/>las actualizaciones"]
    B --> C["Un solo re-render"]
    C --> D["count = 1 (no 3)"]

    E["setCount(prev => prev + 1)<br/>setCount(prev => prev + 1)<br/>setCount(prev => prev + 1)"] --> F["React aplica<br/>secuencialmente"]
    F --> G["Un solo re-render"]
    G --> H["count = 3 (correcto)"]

    style D fill:#e74c3c,color:#fff
    style H fill:#2ecc71,color:#fff
```

---

## Estado con objetos y arrays

### Actualizar objetos

```typescript
interface Perfil {
  nombre: string;
  email: string;
  bio: string;
  direccion: {
    ciudad: string;
    pais: string;
  };
}

const EditorPerfil = (): JSX.Element => {
  const [perfil, setPerfil] = useState<Perfil>({
    nombre: "",
    email: "",
    bio: "",
    direccion: { ciudad: "", pais: "" },
  });

  // Actualizar propiedad de primer nivel
  const cambiarNombre = (nombre: string): void => {
    setPerfil((prev) => ({ ...prev, nombre }));
  };

  // Actualizar propiedad anidada
  const cambiarCiudad = (ciudad: string): void => {
    setPerfil((prev) => ({
      ...prev,
      direccion: { ...prev.direccion, ciudad },
    }));
  };

  // Handler genérico para inputs de primer nivel
  const handleChange = (e: React.ChangeEvent<HTMLInputElement>): void => {
    const { name, value } = e.target;
    setPerfil((prev) => ({ ...prev, [name]: value }));
  };

  return (
    <form>
      <input name="nombre" value={perfil.nombre} onChange={handleChange} />
      <input name="email" value={perfil.email} onChange={handleChange} />
      <input
        value={perfil.direccion.ciudad}
        onChange={(e) => cambiarCiudad(e.target.value)}
      />
    </form>
  );
};
```

### Actualizar arrays

```typescript
interface Todo {
  id: number;
  texto: string;
  completada: boolean;
}

const TodoApp = (): JSX.Element => {
  const [todos, setTodos] = useState<Todo[]>([]);
  const [input, setInput] = useState("");

  // AGREGAR
  const agregar = (): void => {
    if (!input.trim()) return;
    const nuevo: Todo = { id: Date.now(), texto: input, completada: false };
    setTodos((prev) => [...prev, nuevo]);
    setInput("");
  };

  // ELIMINAR
  const eliminar = (id: number): void => {
    setTodos((prev) => prev.filter((todo) => todo.id !== id));
  };

  // TOGGLE (actualizar un elemento)
  const toggle = (id: number): void => {
    setTodos((prev) =>
      prev.map((todo) =>
        todo.id === id ? { ...todo, completada: !todo.completada } : todo
      )
    );
  };

  // EDITAR
  const editar = (id: number, nuevoTexto: string): void => {
    setTodos((prev) =>
      prev.map((todo) =>
        todo.id === id ? { ...todo, texto: nuevoTexto } : todo
      )
    );
  };

  return (
    <div>
      <input value={input} onChange={(e) => setInput(e.target.value)} />
      <button onClick={agregar}>Agregar</button>
      <ul>
        {todos.map((todo) => (
          <li key={todo.id}>
            <input
              type="checkbox"
              checked={todo.completada}
              onChange={() => toggle(todo.id)}
            />
            <span>{todo.texto}</span>
            <button onClick={() => eliminar(todo.id)}>Eliminar</button>
          </li>
        ))}
      </ul>
    </div>
  );
};
```

---

## Eventos sintéticos en React

React envuelve los eventos nativos del navegador en **SyntheticEvent**, normalizando el comportamiento entre navegadores.

```typescript
const DemoEventos = (): JSX.Element => {
  // Click
  const handleClick = (e: React.MouseEvent<HTMLButtonElement>): void => {
    console.log("Posición:", e.clientX, e.clientY);
    console.log("Tecla Ctrl:", e.ctrlKey);
  };

  // Input change
  const handleChange = (e: React.ChangeEvent<HTMLInputElement>): void => {
    console.log("Valor:", e.target.value);
    console.log("Nombre:", e.target.name);
  };

  // Form submit
  const handleSubmit = (e: React.FormEvent<HTMLFormElement>): void => {
    e.preventDefault(); // Prevenir recarga de página
    const formData = new FormData(e.currentTarget);
    console.log("Email:", formData.get("email"));
  };

  // Keyboard
  const handleKeyDown = (e: React.KeyboardEvent<HTMLInputElement>): void => {
    if (e.key === "Enter") {
      console.log("Enter presionado");
    }
    if (e.key === "Escape") {
      console.log("Escape presionado");
    }
  };

  // Focus / Blur
  const handleFocus = (e: React.FocusEvent<HTMLInputElement>): void => {
    e.target.style.borderColor = "blue";
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="email"
        onChange={handleChange}
        onKeyDown={handleKeyDown}
        onFocus={handleFocus}
      />
      <button type="submit" onClick={handleClick}>Enviar</button>
    </form>
  );
};
```

### Tabla de eventos más comunes

| Evento | Tipo TypeScript | Uso |
|---|---|---|
| `onClick` | `MouseEvent<HTMLElement>` | Clicks en botones, divs, etc. |
| `onChange` | `ChangeEvent<HTMLInputElement>` | Cambios en inputs, selects |
| `onSubmit` | `FormEvent<HTMLFormElement>` | Envío de formularios |
| `onKeyDown` | `KeyboardEvent<HTMLInputElement>` | Teclas presionadas |
| `onFocus` / `onBlur` | `FocusEvent<HTMLInputElement>` | Foco de inputs |
| `onMouseEnter` / `onMouseLeave` | `MouseEvent<HTMLElement>` | Hover |
| `onScroll` | `UIEvent<HTMLDivElement>` | Scroll |

---

## Formularios controlados

En un formulario **controlado**, React es la "fuente de verdad": el valor del input viene del estado.

```typescript
interface FormularioContacto {
  nombre: string;
  email: string;
  asunto: string;
  mensaje: string;
  aceptaTerminos: boolean;
}

const FormularioContacto = (): JSX.Element => {
  const [form, setForm] = useState<FormularioContacto>({
    nombre: "",
    email: "",
    asunto: "consulta",
    mensaje: "",
    aceptaTerminos: false,
  });

  const [errores, setErrores] = useState<Partial<Record<keyof FormularioContacto, string>>>({});

  // Handler genérico para todos los inputs
  const handleChange = (
    e: React.ChangeEvent<HTMLInputElement | HTMLSelectElement | HTMLTextAreaElement>
  ): void => {
    const { name, value, type } = e.target;
    const checked = (e.target as HTMLInputElement).checked;

    setForm((prev) => ({
      ...prev,
      [name]: type === "checkbox" ? checked : value,
    }));

    // Limpiar error del campo al escribir
    if (errores[name as keyof FormularioContacto]) {
      setErrores((prev) => ({ ...prev, [name]: undefined }));
    }
  };

  // Validación
  const validar = (): boolean => {
    const nuevosErrores: typeof errores = {};

    if (!form.nombre.trim()) nuevosErrores.nombre = "Nombre requerido";
    if (!form.email.includes("@")) nuevosErrores.email = "Email inválido";
    if (!form.mensaje.trim()) nuevosErrores.mensaje = "Mensaje requerido";
    if (!form.aceptaTerminos) nuevosErrores.aceptaTerminos = "Debes aceptar los términos";

    setErrores(nuevosErrores);
    return Object.keys(nuevosErrores).length === 0;
  };

  const handleSubmit = (e: React.FormEvent<HTMLFormElement>): void => {
    e.preventDefault();
    if (validar()) {
      console.log("Enviando:", form);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label htmlFor="nombre">Nombre</label>
        <input id="nombre" name="nombre" value={form.nombre} onChange={handleChange} />
        {errores.nombre && <span className="error">{errores.nombre}</span>}
      </div>

      <div>
        <label htmlFor="email">Email</label>
        <input id="email" name="email" type="email" value={form.email} onChange={handleChange} />
        {errores.email && <span className="error">{errores.email}</span>}
      </div>

      <div>
        <label htmlFor="asunto">Asunto</label>
        <select id="asunto" name="asunto" value={form.asunto} onChange={handleChange}>
          <option value="consulta">Consulta</option>
          <option value="soporte">Soporte</option>
          <option value="otro">Otro</option>
        </select>
      </div>

      <div>
        <label htmlFor="mensaje">Mensaje</label>
        <textarea id="mensaje" name="mensaje" value={form.mensaje} onChange={handleChange} />
        {errores.mensaje && <span className="error">{errores.mensaje}</span>}
      </div>

      <div>
        <label>
          <input type="checkbox" name="aceptaTerminos" checked={form.aceptaTerminos} onChange={handleChange} />
          Acepto los términos
        </label>
      </div>

      <button type="submit">Enviar</button>
    </form>
  );
};
```

---

## Formularios no controlados

En formularios **no controlados**, el DOM es la fuente de verdad. Se usa `useRef` o `FormData` para acceder a los valores.

```typescript
const FormNoControlado = (): JSX.Element => {
  const handleSubmit = (e: React.FormEvent<HTMLFormElement>): void => {
    e.preventDefault();
    // Acceder a los datos sin estado
    const formData = new FormData(e.currentTarget);
    const datos = Object.fromEntries(formData);
    console.log(datos);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input name="nombre" defaultValue="" />
      <input name="email" type="email" defaultValue="" />
      <button type="submit">Enviar</button>
    </form>
  );
};
```

### Controlado vs No controlado

| Aspecto | Controlado | No controlado |
|---|---|---|
| Fuente de verdad | Estado de React | DOM |
| Validación en tiempo real | Fácil | Difícil |
| Complejidad | Mayor | Menor |
| Rendimiento | Más re-renders | Menos re-renders |
| Uso recomendado | Formularios interactivos | Formularios simples |

---

## Patrones avanzados de estado

### Estado derivado (no usar estado innecesario)

```typescript
// INCORRECTO: estado redundante
const ListaFiltrada = ({ items }: { items: string[] }): JSX.Element => {
  const [filtro, setFiltro] = useState("");
  const [itemsFiltrados, setItemsFiltrados] = useState(items); // REDUNDANTE

  // Esto es un antipatrón: sincronizar dos estados relacionados

  // CORRECTO: calcular el valor derivado directamente
  const itemsFiltrados2 = items.filter((item) =>
    item.toLowerCase().includes(filtro.toLowerCase())
  );

  return (
    <div>
      <input value={filtro} onChange={(e) => setFiltro(e.target.value)} />
      <ul>{itemsFiltrados2.map((item) => <li key={item}>{item}</li>)}</ul>
    </div>
  );
};
```

### Levantar el estado (lifting state up)

```typescript
// Cuando dos componentes necesitan compartir estado,
// se "levanta" al padre común más cercano
const ConversorTemperatura = (): JSX.Element => {
  // Estado en el padre
  const [celsius, setCelsius] = useState<number>(0);

  // Valor derivado (no necesita estado propio)
  const fahrenheit = celsius * 9 / 5 + 32;

  return (
    <div>
      <InputTemperatura
        label="Celsius"
        valor={celsius}
        onChange={setCelsius}
      />
      <InputTemperatura
        label="Fahrenheit"
        valor={fahrenheit}
        onChange={(f) => setCelsius((f - 32) * 5 / 9)}
      />
    </div>
  );
};

interface InputTemperaturaProps {
  label: string;
  valor: number;
  onChange: (valor: number) => void;
}

const InputTemperatura = ({ label, valor, onChange }: InputTemperaturaProps): JSX.Element => {
  return (
    <label>
      {label}:
      <input
        type="number"
        value={valor.toFixed(1)}
        onChange={(e) => onChange(parseFloat(e.target.value) || 0)}
      />
    </label>
  );
};
```

---

## Ejercicios

### Ejercicio 1: Contador avanzado

Crea un contador con: incrementar, decrementar, reset, establecer valor personalizado, historial de cambios.

### Ejercicio 2: Formulario de registro

Crea un formulario controlado con: nombre, email, contraseña, confirmación de contraseña, aceptar términos. Incluye validación en tiempo real.

### Ejercicio 3: Lista de tareas

Crea una aplicación de tareas con: agregar, eliminar, editar, marcar como completada, filtrar (todas/pendientes/completadas), contador de pendientes.

### Ejercicio 4: Conversor de unidades

Crea un conversor bidireccional entre km/millas, kg/libras, y celsius/fahrenheit usando el patrón de "lifting state up".

---

## FAQ

**¿Por qué el estado no se actualiza inmediatamente?**
React agrupa (batch) las actualizaciones de estado por rendimiento. El nuevo estado estará disponible en el siguiente render.

**¿Cuántos useState puedo tener?**
No hay límite, pero si tienes más de 3-4, considera usar `useReducer` o agrupar estado relacionado en un objeto.

**¿Formularios controlados o no controlados?**
Controlados para la mayoría de casos (validación en tiempo real, lógica condicional). No controlados para formularios muy simples o con muchos campos donde el rendimiento importa.

---

## Errores comunes en entrevistas

| Error | Corrección |
|---|---|
| "setState actualiza el valor inmediatamente" | setState es **asíncrono** (batched). El valor se actualiza en el siguiente render |
| "Puedo mutar el estado directamente" | **Nunca** mutar. Siempre crear nuevos objetos/arrays con spread |
| "Uso useState para todo" | Los valores **derivados** no necesitan estado; se calculan en cada render |
| "onChange en React es igual que en HTML" | En React, `onChange` se dispara en **cada tecla** (no solo al perder foco como en HTML) |
| "Batching solo funciona en event handlers" | Desde React 18, batching funciona en **todo**: promises, setTimeout, eventos nativos |

---

## Checklist de comprensión

- [ ] Puedo usar useState con todos los tipos (primitivos, objetos, arrays, unions)
- [ ] Entiendo la diferencia entre actualización directa y funcional
- [ ] Puedo actualizar objetos y arrays en el estado sin mutar
- [ ] Sé tipar eventos de React (onClick, onChange, onSubmit, etc.)
- [ ] Puedo crear formularios controlados con validación
- [ ] Entiendo el patrón de "lifting state up"
- [ ] Sé identificar estado derivado y evitar estado redundante

---

> **Anterior:** [01 - Componentes](./01-componentes.md) | **Siguiente:** [03 - Efectos](./03-efectos.md)
