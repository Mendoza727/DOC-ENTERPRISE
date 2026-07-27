# 01 - Preguntas de Entrevista: Nivel Junior

## Fundamentos de React

### 1. ¿Qué es React?
React es una biblioteca de JavaScript para construir interfaces de usuario. Fue creada por Meta (Facebook) y se basa en componentes reutilizables. No es un framework completo; se enfoca solo en la capa de vista.

### 2. ¿Qué es JSX?
JSX (JavaScript XML) es una extensión de sintaxis que permite escribir HTML dentro de JavaScript. Se transpila a llamadas `React.createElement()`. No es obligatorio pero hace el código más legible.

```typescript
// JSX
const element = <h1 className="title">Hola</h1>;

// Se transpila a:
const element = React.createElement("h1", { className: "title" }, "Hola");
```

### 3. ¿Cuál es la diferencia entre `class` y `className` en JSX?
En JSX se usa `className` en lugar de `class` porque `class` es una palabra reservada en JavaScript. Otros atributos que cambian: `htmlFor` en vez de `for`, `tabIndex` en vez de `tabindex`.

### 4. ¿Qué es un componente en React?
Un componente es una función (o clase) que retorna JSX. Es una pieza reutilizable de la UI que puede recibir datos (props) y manejar su propio estado.

```typescript
function Greeting({ name }: { name: string }) {
  return <h1>Hola, {name}</h1>;
}
```

### 5. ¿Cuál es la diferencia entre componentes funcionales y de clase?
Los componentes funcionales son funciones de JavaScript que retornan JSX. Los componentes de clase extienden `React.Component`. Desde React 16.8 (hooks), los funcionales pueden manejar estado y efectos, haciendo las clases innecesarias en la mayoría de los casos.

### 6. ¿Qué son las props?
Las props (properties) son los datos que un componente padre pasa a un componente hijo. Son de solo lectura; el hijo no debe modificarlas.

### 7. ¿Qué es el estado (state)?
El estado es un dato interno del componente que puede cambiar a lo largo del tiempo. Cuando el estado cambia, React re-renderiza el componente. Se maneja con `useState` en componentes funcionales.

### 8. ¿Cuál es la diferencia entre props y state?

| Aspecto | Props | State |
|---------|-------|-------|
| Origen | Padre | Propio componente |
| Mutable | No (readonly) | Sí (via setState) |
| Propósito | Configurar el componente | Datos internos que cambian |

### 9. ¿Qué es el Virtual DOM?
Es una representación en memoria del DOM real. Cuando el estado cambia, React crea un nuevo Virtual DOM, lo compara con el anterior (diffing) y aplica solo los cambios necesarios al DOM real. Esto es más eficiente que manipular el DOM directamente.

### 10. ¿Cómo se renderiza una lista en React?
Usando el método `.map()` sobre un array, retornando JSX para cada elemento. Cada elemento debe tener una prop `key` única.

```typescript
const items = ["React", "Vue", "Angular"];
return (
  <ul>
    {items.map((item) => (
      <li key={item}>{item}</li>
    ))}
  </ul>
);
```

---

## Hooks

### 11. ¿Qué son los hooks?
Los hooks son funciones especiales de React que permiten usar estado, efectos y otras características en componentes funcionales. Fueron introducidos en React 16.8.

### 12. ¿Cuáles son las reglas de los hooks?
1. Solo llamar hooks en el nivel superior (no dentro de condicionales, loops o funciones anidadas).
2. Solo llamar hooks en componentes funcionales o en otros hooks personalizados.

### 13. ¿Cómo funciona `useState`?
`useState` declara una variable de estado. Retorna un array con el valor actual y una función para actualizarlo. Cuando se llama la función de actualización, React re-renderiza el componente.

```typescript
const [count, setCount] = useState(0);
setCount(count + 1);           // Valor directo
setCount((prev) => prev + 1);  // Actualización funcional
```

### 14. ¿Cuándo usar la actualización funcional de useState?
Cuando el nuevo estado depende del estado anterior. `setCount(prev => prev + 1)` es más seguro que `setCount(count + 1)` porque no depende de un valor que podría estar desactualizado.

### 15. ¿Cómo funciona `useEffect`?
`useEffect` ejecuta side effects después del render. Recibe una función de efecto y un array de dependencias. Se ejecuta después de cada render si no tiene dependencias, o solo cuando las dependencias cambian.

```typescript
useEffect(() => {
  // Efecto
  document.title = `Count: ${count}`;
}, [count]); // Solo se ejecuta cuando count cambia
```

### 16. ¿Qué es la función de cleanup en useEffect?
Es la función retornada por el efecto. Se ejecuta antes de que el efecto se vuelva a ejecutar y cuando el componente se desmonta. Sirve para limpiar suscripciones, timers, event listeners.

```typescript
useEffect(() => {
  const timer = setInterval(() => tick(), 1000);
  return () => clearInterval(timer); // Cleanup
}, []);
```

### 17. ¿Qué es `useRef`?
`useRef` crea una referencia mutable que persiste entre renders sin causar re-renders. Se usa para acceder a elementos del DOM o almacenar valores que no deben provocar actualizaciones.

### 18. ¿Qué es `useContext`?
`useContext` permite consumir un contexto de React. El contexto es una forma de pasar datos a través del árbol de componentes sin prop drilling.

### 19. ¿Qué es un hook personalizado?
Es una función que empieza con `use` y puede usar otros hooks. Permite extraer y reutilizar lógica stateful entre componentes.

```typescript
function useToggle(initial = false) {
  const [value, setValue] = useState(initial);
  const toggle = () => setValue((v) => !v);
  return [value, toggle] as const;
}
```

### 20. ¿Cuál es la diferencia entre `useEffect` con `[]` y sin array?
Con `[]`: se ejecuta solo al montar (una vez). Sin array: se ejecuta después de cada render.

---

## Eventos y formularios

### 21. ¿Cómo se manejan los eventos en React?
Los eventos en React usan camelCase (`onClick`, `onChange`) en vez de minúsculas. Se pasa una función como handler, no un string.

```typescript
<button onClick={() => handleClick()}>Click</button>
<button onClick={handleClick}>Click</button> // Preferido
```

### 22. ¿Qué es un componente controlado?
Un componente de formulario cuyo valor es controlado por el estado de React. El estado es la "fuente de verdad".

```typescript
const [value, setValue] = useState("");
<input value={value} onChange={(e) => setValue(e.target.value)} />
```

### 23. ¿Qué es un componente no controlado?
Un componente donde el DOM maneja el valor internamente. Se usa `useRef` para acceder al valor cuando se necesita.

```typescript
const inputRef = useRef<HTMLInputElement>(null);
const handleSubmit = () => console.log(inputRef.current?.value);
<input ref={inputRef} defaultValue="inicial" />
```

### 24. ¿Cómo se previene el comportamiento por defecto de un formulario?
Llamando `e.preventDefault()` en el handler del evento `onSubmit`.

### 25. ¿Cómo se maneja un formulario con múltiples inputs?
Usando un objeto de estado o `useReducer`. Cada input actualiza su campo correspondiente.

```typescript
const [form, setForm] = useState({ name: "", email: "" });
const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  setForm({ ...form, [e.target.name]: e.target.value });
};
```

---

## Renderizado

### 26. ¿Qué es el renderizado condicional?
Mostrar diferentes elementos según una condición. Se puede hacer con ternarios, `&&` lógico o early returns.

### 27. ¿Por qué se necesitan keys en las listas?
Las keys ayudan a React a identificar qué elementos cambiaron, se agregaron o se eliminaron. Sin keys, React no puede reusar eficientemente los elementos del DOM.

### 28. ¿Por qué no usar el index como key?
Si la lista puede reordenarse, filtrarse o modificarse, el index causa bugs porque React asocia el estado con el index, no con el elemento real.

### 29. ¿Qué es el prop drilling?
Es cuando se pasan props a través de múltiples niveles de componentes que no las necesitan, solo para llegar al componente que sí las usa. Se soluciona con Context API o estado global.

### 30. ¿Qué es un Fragment?
Un Fragment permite agrupar múltiples elementos sin agregar un nodo extra al DOM. Se usa `<>...</>` o `<React.Fragment>`.

```typescript
return (
  <>
    <h1>Título</h1>
    <p>Párrafo</p>
  </>
);
```

---

## Estilado

### 31. ¿Cómo se aplican estilos en React?
Varias formas: CSS modules, inline styles, Tailwind CSS, CSS-in-JS (styled-components), o clases regulares de CSS.

### 32. ¿Cuál es la diferencia entre inline styles y CSS classes?
Inline styles usan un objeto JavaScript con propiedades camelCase. Las clases CSS se aplican con `className`.

```typescript
// Inline
<div style={{ backgroundColor: "red", fontSize: 16 }} />

// Clases
<div className="bg-red text-lg" />
```

### 33. ¿Qué son los CSS Modules?
Archivos CSS donde las clases se scopean automáticamente al componente. El nombre del archivo usa la convención `Component.module.css`.

---

## Comunicación entre componentes

### 34. ¿Cómo un hijo comunica datos al padre?
A través de funciones callback pasadas como props. El padre define la función y el hijo la invoca con datos.

### 35. ¿Cómo se comunican hermanos (siblings)?
Elevando el estado al componente padre común (lifting state up). El padre mantiene el estado y lo pasa a ambos hermanos.

### 36. ¿Qué es Context API?
Una forma de compartir datos globalmente sin prop drilling. Se crea un Context, un Provider que envuelve el árbol, y los consumidores usan `useContext`.

### 37. ¿Cuándo usar Context vs prop drilling?
Context para datos verdaderamente globales (tema, idioma, usuario autenticado). Prop drilling para 1-2 niveles de profundidad.

---

## TypeScript

### 38. ¿Cómo se tipan las props de un componente?
Con interfaces o types de TypeScript.

```typescript
interface ButtonProps {
  label: string;
  onClick: () => void;
  disabled?: boolean;
}

function Button({ label, onClick, disabled = false }: ButtonProps) { /* ... */ }
```

### 39. ¿Cómo se tipa `useState`?
TypeScript infiere el tipo del valor inicial. Si es `null`, se usa un genérico.

```typescript
const [count, setCount] = useState(0);           // infiere number
const [user, setUser] = useState<User | null>(null);  // explícito
```

### 40. ¿Cómo se tipan los eventos?
Usando los tipos de React como `React.ChangeEvent<HTMLInputElement>` o `React.MouseEvent<HTMLButtonElement>`.

---

## Conceptos generales

### 41. ¿Qué es SPA (Single Page Application)?
Una aplicación web que carga una sola página HTML y actualiza el contenido dinámicamente sin recargar la página completa.

### 42. ¿Qué es `npm` y `package.json`?
`npm` es el gestor de paquetes de Node.js. `package.json` es el archivo que define las dependencias, scripts y metadata del proyecto.

### 43. ¿Qué es un transpilador?
Un programa que convierte código de un lenguaje a otro del mismo nivel (ej: JSX a JavaScript, TypeScript a JavaScript). Babel y SWC son transpiladores comunes.

### 44. ¿Qué es Vite?
Vite es un build tool y dev server rápido que usa ESBuild para desarrollo y Rollup para producción. Es la alternativa moderna a Create React App.

### 45. ¿Cuál es la diferencia entre `export default` y `export`?
`export default` permite un export por defecto por archivo (importado sin llaves). `export` (named) permite múltiples exports (importados con llaves).

### 46. ¿Qué es la desestructuración?
Extraer valores de objetos o arrays en variables individuales.

```typescript
// En props
function Component({ name, age }: Props) { }

// En arrays
const [first, second] = [1, 2];
```

### 47. ¿Qué es el spread operator?
El operador `...` que permite expandir arrays u objetos.

```typescript
const newObj = { ...oldObj, name: "nuevo" };
const newArr = [...oldArr, newItem];
```

### 48. ¿Qué es una arrow function?
Una función anónima con sintaxis concisa que no tiene su propio `this`.

```typescript
const add = (a: number, b: number) => a + b;
```

### 49. ¿Qué es `async/await`?
Sintaxis para trabajar con promesas de forma síncrona. `async` marca una función como asíncrona, `await` espera la resolución de una promesa.

### 50. ¿Cómo se instala y ejecuta un proyecto React?
```bash
pnpm create vite@latest mi-app -- --template react-ts
cd mi-app
pnpm install
pnpm dev
```

### 51. ¿Qué es `StrictMode`?
Un componente de React que activa comprobaciones adicionales en desarrollo (doble renderizado, detección de efectos inseguros). No afecta producción.

### 52. ¿Qué pasa cuando llamas a `setState`?
React programa un re-render del componente. El estado no se actualiza inmediatamente (es asíncrono). En el siguiente render, el componente se ejecuta con el nuevo estado.

### 53. ¿Puede un componente devolver `null`?
Sí. Retornar `null` hace que el componente no renderice nada en el DOM.

### 54. ¿Qué es Next.js?
Un framework construido sobre React que agrega SSR (Server Side Rendering), SSG (Static Site Generation), routing basado en archivos, y optimizaciones automáticas.

### 55. ¿Qué diferencia hay entre `==` y `===`?
`==` compara con coerción de tipos (`"1" == 1` es `true`). `===` compara sin coerción (`"1" === 1` es `false`). Siempre usar `===`.

---

## Ejercicios prácticos comunes en entrevistas Junior

1. **Contador**: Crea un componente contador con botones de incrementar, decrementar y resetear.
2. **Lista de tareas**: Crea un todo-list donde puedas agregar, marcar y eliminar tareas.
3. **Formulario**: Crea un formulario de registro con validación básica (campos requeridos, email válido).
4. **Fetch**: Crea un componente que obtenga y muestre datos de una API pública.
5. **Toggle**: Crea un componente que alterne entre modo claro y oscuro.

---

> Siguiente: [02-preguntas-semi-senior.md](./02-preguntas-semi-senior.md)
