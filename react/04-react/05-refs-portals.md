# 05 - Refs y Portals

## Tabla de contenidos

1. [Introducción](#introducción)
2. [useRef para acceder al DOM](#useref-para-acceder-al-dom)
3. [useRef para valores mutables](#useref-para-valores-mutables)
4. [forwardRef](#forwardref)
5. [useImperativeHandle](#useimperativehandle)
6. [Portals](#portals)
7. [Ejercicios](#ejercicios)
8. [FAQ](#faq)
9. [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)

---

## Introducción

Los **refs** (referencias) permiten acceder directamente a elementos del DOM o almacenar valores mutables que persisten entre renders sin causar re-renders. Los **Portals** permiten renderizar elementos fuera del árbol DOM del componente padre.

---

## useRef para acceder al DOM

```typescript
import { useRef, useEffect } from "react";

const FocusInput = (): JSX.Element => {
  // Crear un ref tipado para un input HTML
  const inputRef = useRef<HTMLInputElement>(null);

  // Enfocar el input al montar
  useEffect(() => {
    inputRef.current?.focus();
  }, []);

  const handleClick = (): void => {
    // Acceder al elemento DOM directamente
    inputRef.current?.focus();
    inputRef.current?.select(); // Seleccionar el texto
  };

  return (
    <div>
      {/* Conectar el ref al elemento DOM */}
      <input ref={inputRef} placeholder="Auto-focus al cargar" />
      <button onClick={handleClick}>Enfocar</button>
    </div>
  );
};
```

### Tabla de tipos de ref por elemento

| Elemento HTML | Tipo de Ref |
|---|---|
| `<input>` | `useRef<HTMLInputElement>(null)` |
| `<div>` | `useRef<HTMLDivElement>(null)` |
| `<button>` | `useRef<HTMLButtonElement>(null)` |
| `<form>` | `useRef<HTMLFormElement>(null)` |
| `<canvas>` | `useRef<HTMLCanvasElement>(null)` |
| `<video>` | `useRef<HTMLVideoElement>(null)` |
| `<textarea>` | `useRef<HTMLTextAreaElement>(null)` |

### Medir elementos del DOM

```typescript
const MedirElemento = (): JSX.Element => {
  const divRef = useRef<HTMLDivElement>(null);
  const [dimensiones, setDimensiones] = useState({ width: 0, height: 0 });

  useEffect(() => {
    if (divRef.current) {
      const rect = divRef.current.getBoundingClientRect();
      setDimensiones({ width: rect.width, height: rect.height });
    }
  }, []);

  return (
    <div ref={divRef} style={{ padding: "20px", border: "1px solid #ccc" }}>
      <p>Ancho: {dimensiones.width}px | Alto: {dimensiones.height}px</p>
    </div>
  );
};
```

---

## useRef para valores mutables

`useRef` también sirve para almacenar **cualquier valor mutable** que:
- Persiste entre renders (no se reinicia)
- **No causa re-render** al cambiar (a diferencia de useState)

```typescript
// Almacenar el ID de un interval/timeout
const Timer = (): JSX.Element => {
  const [segundos, setSegundos] = useState(0);
  const intervalRef = useRef<ReturnType<typeof setInterval> | null>(null);

  const iniciar = (): void => {
    if (intervalRef.current) return; // Ya está corriendo
    intervalRef.current = setInterval(() => {
      setSegundos((prev) => prev + 1);
    }, 1000);
  };

  const pausar = (): void => {
    if (intervalRef.current) {
      clearInterval(intervalRef.current);
      intervalRef.current = null;
    }
  };

  // Cleanup al desmontar
  useEffect(() => {
    return () => {
      if (intervalRef.current) clearInterval(intervalRef.current);
    };
  }, []);

  return (
    <div>
      <p>{segundos}s</p>
      <button onClick={iniciar}>Iniciar</button>
      <button onClick={pausar}>Pausar</button>
    </div>
  );
};

// Almacenar el valor previo de una prop o estado
const usePrevious = <T,>(valor: T): T | undefined => {
  const ref = useRef<T | undefined>(undefined);

  useEffect(() => {
    ref.current = valor;
  }, [valor]);

  return ref.current; // Retorna el valor del render anterior
};

// Contar renders (sin causar re-render)
const ContadorRenders = (): JSX.Element => {
  const renderCount = useRef(0);
  renderCount.current++; // Incrementar en cada render

  return <p>Este componente se ha renderizado {renderCount.current} veces</p>;
};
```

### useState vs useRef

| Aspecto | `useState` | `useRef` |
|---|---|---|
| Causa re-render al cambiar | **Sí** | **No** |
| Persiste entre renders | Sí | Sí |
| Acceso al valor | `estado` | `ref.current` |
| Uso principal | Datos que afectan la UI | Valores internos, refs al DOM |

---

## forwardRef

`forwardRef` permite que un componente padre pase un `ref` a un elemento DOM dentro de un componente hijo.

```typescript
import { forwardRef } from "react";

interface InputProps {
  label: string;
  error?: string;
  type?: string;
}

// forwardRef<TipoDelRef, TipoDeProps>
const Input = forwardRef<HTMLInputElement, InputProps>(
  ({ label, error, type = "text", ...rest }, ref) => {
    return (
      <div className="form-group">
        <label>{label}</label>
        {/* El ref del padre se conecta directamente al <input> */}
        <input ref={ref} type={type} className={error ? "input-error" : ""} {...rest} />
        {error && <span className="error-msg">{error}</span>}
      </div>
    );
  }
);

Input.displayName = "Input"; // Necesario para DevTools

// Uso: el padre puede acceder al input interno
const Formulario = (): JSX.Element => {
  const emailRef = useRef<HTMLInputElement>(null);

  const enfocarEmail = (): void => {
    emailRef.current?.focus();
  };

  return (
    <form>
      <Input ref={emailRef} label="Email" type="email" />
      <button type="button" onClick={enfocarEmail}>Enfocar Email</button>
    </form>
  );
};
```

> **Nota React 19+:** En React 19, `ref` se puede pasar como prop regular sin necesidad de `forwardRef`. Sin embargo, `forwardRef` sigue siendo necesario si soportas React 18.

---

## useImperativeHandle

Personaliza qué métodos expone un ref al componente padre. Útil para crear APIs imperativas limitadas.

```typescript
import { forwardRef, useImperativeHandle, useRef } from "react";

// Definir la API que el padre podrá usar
interface VideoPlayerAPI {
  play: () => void;
  pause: () => void;
  reset: () => void;
}

interface VideoPlayerProps {
  src: string;
}

const VideoPlayer = forwardRef<VideoPlayerAPI, VideoPlayerProps>(
  ({ src }, ref) => {
    const videoRef = useRef<HTMLVideoElement>(null);

    // Exponer solo los métodos que queremos
    useImperativeHandle(ref, () => ({
      play: () => videoRef.current?.play(),
      pause: () => videoRef.current?.pause(),
      reset: () => {
        if (videoRef.current) {
          videoRef.current.pause();
          videoRef.current.currentTime = 0;
        }
      },
    }));

    return <video ref={videoRef} src={src} />;
  }
);

// Uso: el padre solo puede llamar play, pause, reset
const App = (): JSX.Element => {
  const playerRef = useRef<VideoPlayerAPI>(null);

  return (
    <div>
      <VideoPlayer ref={playerRef} src="/video.mp4" />
      <button onClick={() => playerRef.current?.play()}>Play</button>
      <button onClick={() => playerRef.current?.pause()}>Pause</button>
      <button onClick={() => playerRef.current?.reset()}>Reset</button>
    </div>
  );
};
```

---

## Portals

Los **Portals** permiten renderizar un componente en un nodo DOM diferente al de su componente padre. Útiles para modales, tooltips, dropdowns y toasts.

```typescript
import { createPortal } from "react-dom";

// Modal usando Portal
interface ModalProps {
  isOpen: boolean;
  onClose: () => void;
  titulo: string;
  children: React.ReactNode;
}

const Modal = ({ isOpen, onClose, titulo, children }: ModalProps): JSX.Element | null => {
  if (!isOpen) return null;

  // createPortal renderiza el contenido en document.body
  // pero mantiene el contexto de React (eventos, context, etc.)
  return createPortal(
    <div className="modal-overlay" onClick={onClose}>
      <div className="modal-content" onClick={(e) => e.stopPropagation()}>
        <div className="modal-header">
          <h2>{titulo}</h2>
          <button onClick={onClose} aria-label="Cerrar">X</button>
        </div>
        <div className="modal-body">{children}</div>
      </div>
    </div>,
    document.body // Nodo DOM donde se renderiza
  );
};

// Uso
const App = (): JSX.Element => {
  const [modalAbierto, setModalAbierto] = useState(false);

  return (
    <div>
      <button onClick={() => setModalAbierto(true)}>Abrir Modal</button>
      <Modal
        isOpen={modalAbierto}
        onClose={() => setModalAbierto(false)}
        titulo="Confirmar acción"
      >
        <p>¿Estás seguro de que deseas continuar?</p>
        <button onClick={() => setModalAbierto(false)}>Confirmar</button>
      </Modal>
    </div>
  );
};
```

### ¿Por qué usar Portals?

```mermaid
flowchart TD
    A["Sin Portal:<br/>Modal dentro del div padre"] --> B["overflow: hidden del padre<br/>CORTA el modal"]
    C["Con Portal:<br/>Modal en document.body"] --> D["El modal se muestra<br/>sobre TODA la página"]

    style B fill:#e74c3c,color:#fff
    style D fill:#2ecc71,color:#fff
```

| Caso de uso | ¿Necesita Portal? | Razón |
|---|---|---|
| Modal / Dialog | Sí | Debe estar encima de todo |
| Tooltip | A veces | Si el padre tiene `overflow: hidden` |
| Dropdown menu | A veces | Si el padre recorta |
| Toast / Snackbar | Sí | Posición fija global |
| Select custom | A veces | Si el contenedor es restrictivo |

---

## Ejercicios

### Ejercicio 1: Auto-focus

Crea un formulario que auto-enfoque el primer campo con error después del submit.

### Ejercicio 2: forwardRef

Crea un componente `TextArea` con forwardRef que exponga un método `clear()` usando useImperativeHandle.

### Ejercicio 3: Modal con Portal

Crea un componente Modal accesible con Portal, cierre con Escape, cierre al click fuera, y focus trap.

### Ejercicio 4: usePrevious

Implementa un hook `usePrevious(valor)` que retorne el valor del render anterior usando useRef.

---

## FAQ

**¿Cuándo usar ref vs estado?**
Usa estado si el valor afecta lo que se muestra en pantalla. Usa ref si el valor es "interno" (IDs de timers, contadores de render, elementos DOM).

**¿forwardRef será necesario en el futuro?**
React 19 permite pasar `ref` como prop regular. `forwardRef` seguirá funcionando pero será innecesario en React 19+.

**¿Los Portals rompen el contexto de React?**
No. Un portal hereda el contexto de React (Context API, eventos bubbling) del componente padre, no del nodo DOM donde se renderiza.

---

## Errores comunes en entrevistas

| Error | Corrección |
|---|---|
| "useRef causa re-render al cambiar" | useRef **NO** causa re-render. Solo useState/useReducer lo hacen |
| "No puedo pasar ref a componentes custom" | Usa **forwardRef** (React 18) o pásalo como prop (React 19+) |
| "Los Portals pierden el contexto de React" | Los Portals **mantienen** el contexto de React (events, Context API) |
| "useRef es solo para el DOM" | También sirve para almacenar **cualquier valor mutable** (timers, valores previos, etc.) |

---

## Checklist de comprensión

- [ ] Puedo usar useRef para acceder a elementos del DOM
- [ ] Sé usar useRef para valores mutables (timers, contadores, valores previos)
- [ ] Entiendo la diferencia entre useState y useRef
- [ ] Puedo crear componentes con forwardRef
- [ ] Sé usar useImperativeHandle para APIs imperativas
- [ ] Puedo crear modales y tooltips con Portals

---

> **Anterior:** [04 - Context](./04-context.md) | **Siguiente:** [06 - Memo, Callback y Reducer](./06-memo-callback-reducer.md)
