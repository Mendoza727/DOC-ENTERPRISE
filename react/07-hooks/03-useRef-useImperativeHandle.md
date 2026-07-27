# 03 - useRef y useImperativeHandle

## Introducción

`useRef` es un hook que crea una referencia mutable que persiste durante toda la vida del componente sin causar re-renders cuando cambia. Tiene dos usos principales: acceder a elementos del DOM y almacenar valores mutables.

`useImperativeHandle` permite personalizar qué métodos/propiedades se exponen cuando un componente padre usa `ref` en un componente hijo.

---

## useRef

### Sintaxis

```tsx
const ref = useRef<T>(initialValue);
// ref.current → valor actual (mutable)
```

### Diferencia con useState

| Característica | useState | useRef |
|----------------|----------|--------|
| Causa re-render al cambiar | Sí | No |
| Persiste entre renders | Sí | Sí |
| Mutable directamente | No (usar setter) | Sí (`.current = valor`) |
| Disponible de inmediato | No (siguiente render) | Sí |
| Uso principal | UI reactiva | DOM, valores auxiliares |

```mermaid
graph LR
    A[useRef] --> B[Acceso al DOM]
    A --> C[Valores Mutables]
    B --> B1[focus, scroll, medición]
    B --> B2[Canvas, video, audio]
    C --> C1[Previous value]
    C --> C2[Timer IDs]
    C --> C3[Flags de control]
    C --> C4[Instancias externas]
```

---

## Uso 1: Referencias al DOM

### Focus en Input

```tsx
const SearchForm = () => {
  const inputRef = useRef<HTMLInputElement>(null);

  useEffect(() => {
    // Auto-focus al montar
    inputRef.current?.focus();
  }, []);

  const handleClear = () => {
    if (inputRef.current) {
      inputRef.current.value = "";
      inputRef.current.focus();
    }
  };

  return (
    <div>
      <input ref={inputRef} type="text" placeholder="Buscar..." />
      <button onClick={handleClear}>Limpiar</button>
    </div>
  );
};
```

### Scroll a Elemento

```tsx
const ChatWindow = ({ messages }: { messages: Message[] }) => {
  const bottomRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    // Scroll al final cuando llegan nuevos mensajes
    bottomRef.current?.scrollIntoView({ behavior: "smooth" });
  }, [messages]);

  return (
    <div className="chat-window">
      {messages.map((msg) => (
        <div key={msg.id} className="message">
          <strong>{msg.author}:</strong> {msg.text}
        </div>
      ))}
      <div ref={bottomRef} /> {/* Elemento ancla para scroll */}
    </div>
  );
};
```

### Medir Dimensiones

```tsx
const useMeasure = <T extends HTMLElement>() => {
  const ref = useRef<T>(null);
  const [dimensions, setDimensions] = useState({ width: 0, height: 0 });

  useEffect(() => {
    if (!ref.current) return;

    const observer = new ResizeObserver(([entry]) => {
      setDimensions({
        width: entry.contentRect.width,
        height: entry.contentRect.height,
      });
    });

    observer.observe(ref.current);

    return () => observer.disconnect();
  }, []);

  return { ref, dimensions };
};

// Uso
const ResponsiveChart = () => {
  const { ref, dimensions } = useMeasure<HTMLDivElement>();

  return (
    <div ref={ref} className="chart-container">
      <Canvas width={dimensions.width} height={dimensions.height} />
      <p>Tamaño: {dimensions.width}x{dimensions.height}</p>
    </div>
  );
};
```

### Video / Audio Player

```tsx
const VideoPlayer = ({ src }: { src: string }) => {
  const videoRef = useRef<HTMLVideoElement>(null);
  const [isPlaying, setIsPlaying] = useState(false);
  const [currentTime, setCurrentTime] = useState(0);
  const [duration, setDuration] = useState(0);

  const togglePlay = () => {
    if (!videoRef.current) return;

    if (isPlaying) {
      videoRef.current.pause();
    } else {
      videoRef.current.play();
    }
    setIsPlaying(!isPlaying);
  };

  const seek = (time: number) => {
    if (videoRef.current) {
      videoRef.current.currentTime = time;
    }
  };

  return (
    <div className="video-player">
      <video
        ref={videoRef}
        src={src}
        onTimeUpdate={() => setCurrentTime(videoRef.current?.currentTime ?? 0)}
        onLoadedMetadata={() => setDuration(videoRef.current?.duration ?? 0)}
        onEnded={() => setIsPlaying(false)}
      />
      <div className="controls">
        <button onClick={togglePlay}>{isPlaying ? "Pausa" : "Play"}</button>
        <input
          type="range"
          min={0}
          max={duration}
          value={currentTime}
          onChange={(e) => seek(Number(e.target.value))}
        />
        <span>{formatTime(currentTime)} / {formatTime(duration)}</span>
      </div>
    </div>
  );
};
```

---

## Uso 2: Valores Mutables

### Previous Value

```tsx
const usePrevious = <T,>(value: T): T | undefined => {
  const ref = useRef<T | undefined>(undefined);

  useEffect(() => {
    ref.current = value;
  }, [value]);

  return ref.current;
};

// Uso
const PriceDisplay = ({ price }: { price: number }) => {
  const prevPrice = usePrevious(price);

  const direction = prevPrice !== undefined
    ? price > prevPrice ? "up" : price < prevPrice ? "down" : "same"
    : "same";

  return (
    <div className={`price price-${direction}`}>
      ${price.toFixed(2)}
      {direction === "up" && " ↑"}
      {direction === "down" && " ↓"}
    </div>
  );
};
```

### Timer IDs

```tsx
const Stopwatch = () => {
  const [time, setTime] = useState(0);
  const [running, setRunning] = useState(false);
  const intervalRef = useRef<ReturnType<typeof setInterval> | null>(null);

  const start = () => {
    if (running) return;
    setRunning(true);
    intervalRef.current = setInterval(() => {
      setTime((t) => t + 10); // Cada 10ms
    }, 10);
  };

  const stop = () => {
    if (intervalRef.current) {
      clearInterval(intervalRef.current);
      intervalRef.current = null;
    }
    setRunning(false);
  };

  const reset = () => {
    stop();
    setTime(0);
  };

  // Cleanup al desmontar
  useEffect(() => {
    return () => {
      if (intervalRef.current) {
        clearInterval(intervalRef.current);
      }
    };
  }, []);

  return (
    <div>
      <p>{formatMilliseconds(time)}</p>
      <button onClick={start} disabled={running}>Iniciar</button>
      <button onClick={stop} disabled={!running}>Detener</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
};
```

### Render Count (Debug)

```tsx
const useRenderCount = (componentName: string) => {
  const renderCount = useRef(0);

  useEffect(() => {
    renderCount.current += 1;
    console.log(`[${componentName}] Render #${renderCount.current}`);
  });

  return renderCount.current;
};
```

### Flag para Evitar Ejecución en Mount

```tsx
const useUpdateEffect = (effect: React.EffectCallback, deps: React.DependencyList) => {
  const isFirstMount = useRef(true);

  useEffect(() => {
    if (isFirstMount.current) {
      isFirstMount.current = false;
      return;
    }
    return effect();
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, deps);
};

// Uso - solo se ejecuta cuando el valor cambia, NO en el mount
useUpdateEffect(() => {
  console.log("searchTerm cambió:", searchTerm);
  performSearch(searchTerm);
}, [searchTerm]);
```

---

## Callback Refs

Cuando necesitas ejecutar lógica al momento de asignar/desasignar la referencia:

```tsx
const useCallbackRef = <T extends HTMLElement>(
  callback: (node: T | null) => void
) => {
  const ref = useRef<T | null>(null);

  const setRef = useCallback(
    (node: T | null) => {
      ref.current = node;
      callback(node);
    },
    [callback]
  );

  return setRef;
};

// Uso: focus automático con callback ref
const AutoFocusInput = () => {
  const setInputRef = useCallbackRef<HTMLInputElement>((node) => {
    if (node) {
      node.focus();
    }
  });

  return <input ref={setInputRef} />;
};
```

---

## useImperativeHandle

Permite que un componente hijo exponga métodos específicos al padre a través de `ref`, en lugar de exponer todo el nodo DOM.

### Sintaxis

```tsx
useImperativeHandle(ref, () => ({
  // Métodos/propiedades a exponer
}), [dependencies]);
```

### Ejemplo: Input Personalizado

```tsx
// Definir la interfaz pública del componente
interface CustomInputHandle {
  focus: () => void;
  clear: () => void;
  getValue: () => string;
  shake: () => void;
}

interface CustomInputProps {
  label: string;
  placeholder?: string;
  onChange?: (value: string) => void;
}

const CustomInput = forwardRef<CustomInputHandle, CustomInputProps>(
  ({ label, placeholder, onChange }, ref) => {
    const inputRef = useRef<HTMLInputElement>(null);
    const [value, setValue] = useState("");

    useImperativeHandle(ref, () => ({
      focus: () => inputRef.current?.focus(),
      clear: () => {
        setValue("");
        onChange?.("");
      },
      getValue: () => value,
      shake: () => {
        inputRef.current?.classList.add("shake-animation");
        setTimeout(() => {
          inputRef.current?.classList.remove("shake-animation");
        }, 500);
      },
    }), [value, onChange]);

    return (
      <div className="custom-input">
        <label>{label}</label>
        <input
          ref={inputRef}
          value={value}
          placeholder={placeholder}
          onChange={(e) => {
            setValue(e.target.value);
            onChange?.(e.target.value);
          }}
        />
      </div>
    );
  }
);

CustomInput.displayName = "CustomInput";

// Uso en el padre
const Form = () => {
  const inputRef = useRef<CustomInputHandle>(null);

  const handleValidate = () => {
    const value = inputRef.current?.getValue() ?? "";
    if (value.length < 3) {
      inputRef.current?.shake(); // Animación de error
      inputRef.current?.focus();
    }
  };

  return (
    <div>
      <CustomInput ref={inputRef} label="Nombre" placeholder="Min. 3 caracteres" />
      <button onClick={handleValidate}>Validar</button>
      <button onClick={() => inputRef.current?.clear()}>Limpiar</button>
    </div>
  );
};
```

### Ejemplo: Modal con Métodos Imperativos

```tsx
interface ModalHandle {
  open: () => void;
  close: () => void;
  isOpen: () => boolean;
}

interface ModalProps {
  title: string;
  children: React.ReactNode;
  onClose?: () => void;
}

const Modal = forwardRef<ModalHandle, ModalProps>(
  ({ title, children, onClose }, ref) => {
    const [isOpen, setIsOpen] = useState(false);
    const dialogRef = useRef<HTMLDialogElement>(null);

    useImperativeHandle(ref, () => ({
      open: () => {
        setIsOpen(true);
        dialogRef.current?.showModal();
      },
      close: () => {
        setIsOpen(false);
        dialogRef.current?.close();
        onClose?.();
      },
      isOpen: () => isOpen,
    }), [isOpen, onClose]);

    return (
      <dialog ref={dialogRef} className="modal">
        <header>
          <h2>{title}</h2>
          <button onClick={() => {
            setIsOpen(false);
            dialogRef.current?.close();
            onClose?.();
          }}>X</button>
        </header>
        <div className="modal-body">{children}</div>
      </dialog>
    );
  }
);

// Uso
const Page = () => {
  const modalRef = useRef<ModalHandle>(null);

  return (
    <div>
      <button onClick={() => modalRef.current?.open()}>Abrir Modal</button>
      <Modal ref={modalRef} title="Confirmación" onClose={() => console.log("cerrado")}>
        <p>¿Estás seguro?</p>
      </Modal>
    </div>
  );
};
```

---

## React 19: ref como Prop (sin forwardRef)

A partir de React 19, ya no necesitas `forwardRef`. La prop `ref` se pasa directamente:

```tsx
// React 19 - sin forwardRef
interface CustomInputProps {
  label: string;
  ref?: React.Ref<CustomInputHandle>;
}

const CustomInput = ({ label, ref }: CustomInputProps) => {
  const inputRef = useRef<HTMLInputElement>(null);

  useImperativeHandle(ref, () => ({
    focus: () => inputRef.current?.focus(),
  }));

  return (
    <div>
      <label>{label}</label>
      <input ref={inputRef} />
    </div>
  );
};
```

---

## Cuándo Usar Cada Herramienta

| Necesidad | Herramienta |
|-----------|-------------|
| Acceder a un nodo DOM | `useRef<HTMLElement>(null)` |
| Guardar un valor mutable sin re-render | `useRef<T>(initialValue)` |
| Guardar un timer ID | `useRef<ReturnType<typeof setInterval>>` |
| Exponer métodos al padre | `useImperativeHandle` + `forwardRef` |
| Medir un elemento | `useRef` + `ResizeObserver` |
| Almacenar valor anterior | `useRef` + `useEffect` |

---

## Errores Comunes

### 1. Acceder a ref.current antes de que se asigne

```tsx
// MAL - ref.current es null en el primer render
const Component = () => {
  const ref = useRef<HTMLDivElement>(null);
  console.log(ref.current?.clientHeight); // null en el primer render

  // BIEN - acceder en useEffect o event handler
  useEffect(() => {
    console.log(ref.current?.clientHeight); // Valor correcto
  }, []);

  return <div ref={ref}>Contenido</div>;
};
```

### 2. Usar ref para estado que debe causar re-render

```tsx
// MAL - el UI no se actualiza
const Counter = () => {
  const count = useRef(0);
  return (
    <div>
      <p>{count.current}</p> {/* No se actualiza visualmente */}
      <button onClick={() => count.current++}>+1</button>
    </div>
  );
};

// BIEN - usar useState si el UI depende del valor
const Counter = () => {
  const [count, setCount] = useState(0);
  return (
    <div>
      <p>{count}</p>
      <button onClick={() => setCount(c => c + 1)}>+1</button>
    </div>
  );
};
```

### 3. Olvidar displayName en forwardRef

```tsx
// DevTools muestra "ForwardRef" sin nombre
const Input = forwardRef<HTMLInputElement, InputProps>((props, ref) => {
  return <input ref={ref} {...props} />;
});

// BIEN
Input.displayName = "Input";
```

---

## Ejercicios Prácticos

### Ejercicio 1: Auto-Resize Textarea
Crea un `<AutoResizeTextarea>` que ajuste su altura automáticamente según el contenido, usando `useRef` para acceder al elemento DOM.

### Ejercicio 2: Click Outside Hook
Crea `useClickOutside(ref, callback)` que ejecute el callback cuando se haga click fuera del elemento referenciado.

### Ejercicio 3: Form con Métodos Imperativos
Crea un componente `<SmartForm>` que exponga `reset()`, `validate()`, `getValues()` y `setFocus(fieldName)` via `useImperativeHandle`.

### Ejercicio 4: Canvas Drawing
Crea un componente de dibujo libre usando `<canvas>` y `useRef` para acceder al contexto 2D.

---

## FAQ

**¿useRef causa re-renders?**
No. Cambiar `ref.current` nunca causa un re-render. Si necesitas que el UI refleje el cambio, usa `useState`.

**¿Cuándo usar useRef vs useState?**
Si el valor solo se necesita para lógica interna (timer IDs, flags, valores anteriores) y no afecta el renderizado, usa `useRef`. Si el UI depende del valor, usa `useState`.

**¿forwardRef desaparecerá?**
En React 19, `ref` se puede pasar como prop regular, haciendo `forwardRef` innecesario. Sin embargo, seguirá siendo compatible por retrocompatibilidad.

---

## Recursos

- [React Docs - useRef](https://react.dev/reference/react/useRef)
- [React Docs - useImperativeHandle](https://react.dev/reference/react/useImperativeHandle)
- [React Docs - forwardRef](https://react.dev/reference/react/forwardRef)
