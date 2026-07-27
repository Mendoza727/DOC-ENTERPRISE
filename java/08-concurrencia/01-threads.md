# 01 - Threads en Java

## Tabla de contenidos

- [¿Qué es un Thread?](#qué-es-un-thread)
- [Crear hilos: Thread vs Runnable](#crear-hilos-thread-vs-runnable)
- [start() vs run()](#start-vs-run)
- [Estados de un Thread](#estados-de-un-thread)
- [Hilos Daemon](#hilos-daemon)
- [sleep()](#sleep)
- [join()](#join)
- [interrupt()](#interrupt)
- [Prioridades](#prioridades)
- [ThreadGroup](#threadgroup)
- [Patrones comunes](#patrones-comunes)
- [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)
- [Ejercicios](#ejercicios)

---

## ¿Qué es un Thread?

Un **Thread** (hilo) es la unidad más pequeña de ejecución que puede ser planificada por el sistema operativo. En Java, cada programa comienza con al menos un hilo: el **main thread**. La clase `Thread` y la interfaz `Runnable` son las piezas fundamentales para trabajar con concurrencia.

```java
// El main thread es el hilo principal de cualquier aplicación Java
public class MainThreadDemo {
    public static void main(String[] args) {
        // Obtener referencia al hilo actual
        Thread currentThread = Thread.currentThread();

        System.out.println("Nombre: " + currentThread.getName());       // main
        System.out.println("ID: " + currentThread.threadId());           // 1 (Java 21)
        System.out.println("Prioridad: " + currentThread.getPriority()); // 5 (NORM_PRIORITY)
        System.out.println("Estado: " + currentThread.getState());       // RUNNABLE
        System.out.println("Es daemon: " + currentThread.isDaemon());    // false
        System.out.println("Grupo: " + currentThread.getThreadGroup().getName()); // main
    }
}
```

### Proceso vs Hilo

| Característica | Proceso | Hilo |
|---------------|---------|------|
| Memoria | Espacio de memoria propio | Comparten memoria del proceso |
| Comunicación | IPC (Inter-Process Communication) | Variables compartidas |
| Creación | Costoso | Relativamente barato |
| Aislamiento | Total (un crash no afecta otros) | Parcial (un crash puede afectar todo) |
| Context switch | Más costoso | Menos costoso |

---

## Crear hilos: Thread vs Runnable

### Opción 1: Extender Thread

```java
// Extender Thread - Forma clásica pero menos flexible
// No puedes extender otra clase (Java no tiene herencia múltiple)
public class MiHilo extends Thread {

    private final String mensaje;

    public MiHilo(String nombre, String mensaje) {
        super(nombre); // Establecer nombre del hilo
        this.mensaje = mensaje;
    }

    @Override
    public void run() {
        // Este código se ejecuta en el nuevo hilo
        for (int i = 0; i < 5; i++) {
            System.out.printf("[%s] %s - iteración %d%n",
                Thread.currentThread().getName(), mensaje, i);

            try {
                Thread.sleep(100); // Pausar 100ms
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt(); // Restaurar flag
                System.out.println("Hilo interrumpido");
                return;
            }
        }
    }
}

// Uso
public class ThreadExtendDemo {
    public static void main(String[] args) {
        MiHilo hilo1 = new MiHilo("Hilo-A", "Procesando datos");
        MiHilo hilo2 = new MiHilo("Hilo-B", "Enviando emails");

        hilo1.start(); // Iniciar ejecución concurrente
        hilo2.start();

        System.out.println("Main continúa ejecutándose...");
    }
}
```

### Opción 2: Implementar Runnable (recomendada)

```java
// Implementar Runnable - Más flexible, permite extender otra clase
// Es una interfaz funcional: se puede usar con lambdas
public class MiTarea implements Runnable {

    private final String nombre;

    public MiTarea(String nombre) {
        this.nombre = nombre;
    }

    @Override
    public void run() {
        System.out.printf("Ejecutando tarea '%s' en hilo %s%n",
            nombre, Thread.currentThread().getName());

        // Simular trabajo
        try {
            Thread.sleep(500);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            return;
        }

        System.out.printf("Tarea '%s' completada%n", nombre);
    }
}

// Uso con clase
public class RunnableDemo {
    public static void main(String[] args) {
        // Forma 1: Clase concreta
        Thread hilo1 = new Thread(new MiTarea("Backup"));
        hilo1.setName("worker-backup");
        hilo1.start();

        // Forma 2: Clase anónima
        Thread hilo2 = new Thread(new Runnable() {
            @Override
            public void run() {
                System.out.println("Clase anónima en " + Thread.currentThread().getName());
            }
        });
        hilo2.start();

        // Forma 3: Lambda (recomendada desde Java 8)
        Thread hilo3 = new Thread(() -> {
            System.out.println("Lambda en " + Thread.currentThread().getName());
        }, "worker-lambda"); // Segundo parámetro = nombre del hilo
        hilo3.start();

        // Forma 4: Method reference
        Thread hilo4 = new Thread(RunnableDemo::tareaPesada, "worker-method-ref");
        hilo4.start();
    }

    private static void tareaPesada() {
        System.out.println("Tarea pesada en " + Thread.currentThread().getName());
    }
}
```

### Opción 3: Thread.ofPlatform() (Java 21)

```java
// Java 21 introduce builders para crear threads
public class ThreadBuilderDemo {
    public static void main(String[] args) {
        // Builder para platform threads (hilos del SO)
        Thread hilo = Thread.ofPlatform()
            .name("mi-platform-thread")
            .daemon(false)
            .priority(Thread.NORM_PRIORITY)
            .unstarted(() -> {
                System.out.println("Platform thread: " + Thread.currentThread().getName());
            });

        hilo.start();

        // Factory para crear múltiples hilos con nombre secuencial
        Thread.Builder.OfPlatform factory = Thread.ofPlatform()
            .name("worker-", 0); // worker-0, worker-1, worker-2...

        for (int i = 0; i < 3; i++) {
            final int taskId = i;
            factory.start(() -> {
                System.out.printf("Tarea %d en %s%n", taskId, Thread.currentThread().getName());
            });
        }
    }
}
```

### Comparativa: Thread vs Runnable

| Aspecto | Extender Thread | Implementar Runnable |
|---------|----------------|---------------------|
| Herencia | No puedes extender otra clase | Puedes extender otra clase |
| Reutilización | La tarea está acoplada al hilo | La tarea es independiente del hilo |
| Pool de hilos | No compatible directamente | Compatible con ExecutorService |
| Testabilidad | Más difícil de testear | Fácil de testear (es solo un Runnable) |
| Lambdas | No aplicable | Sí (interfaz funcional) |
| **Recomendación** | **Evitar** | **Preferir siempre** |

---

## start() vs run()

Esta es una de las preguntas más clásicas de entrevistas Java.

```java
public class StartVsRunDemo {
    public static void main(String[] args) {
        Runnable tarea = () -> {
            System.out.println("Ejecutando en: " + Thread.currentThread().getName());
        };

        Thread hilo = new Thread(tarea, "mi-hilo");

        // *** INCORRECTO: Llamar a run() directamente ***
        // Ejecuta el código en el hilo ACTUAL (main), NO crea un nuevo hilo
        hilo.run(); // Imprime: "Ejecutando en: main"

        // *** CORRECTO: Llamar a start() ***
        // Crea un nuevo hilo del SO y ejecuta run() en él
        hilo.start(); // Imprime: "Ejecutando en: mi-hilo"

        // *** ERROR: Llamar start() dos veces ***
        // hilo.start(); // IllegalThreadStateException
    }
}
```

```mermaid
sequenceDiagram
    participant M as Main Thread
    participant H as Nuevo Hilo

    Note over M: hilo.run()
    M->>M: Ejecuta run() en main thread
    Note over M: No hay concurrencia

    Note over M: hilo.start()
    M->>H: Crea nuevo hilo del SO
    M->>M: Continúa ejecutando
    H->>H: Ejecuta run() concurrentemente
```

| Método | ¿Crea nuevo hilo? | ¿Dónde se ejecuta? | ¿Concurrencia? |
|--------|-------------------|---------------------|----------------|
| `run()` | No | En el hilo que lo llama | No |
| `start()` | Sí | En un nuevo hilo del SO | Sí |

---

## Estados de un Thread

Un thread en Java puede estar en uno de seis estados definidos en `Thread.State`:

```mermaid
stateDiagram-v2
    [*] --> NEW: new Thread()
    NEW --> RUNNABLE: start()
    RUNNABLE --> BLOCKED: Esperando monitor lock
    BLOCKED --> RUNNABLE: Lock adquirido
    RUNNABLE --> WAITING: wait(), join(), park()
    WAITING --> RUNNABLE: notify(), unpark()
    RUNNABLE --> TIMED_WAITING: sleep(ms), wait(ms), join(ms)
    TIMED_WAITING --> RUNNABLE: Timeout o notify
    RUNNABLE --> TERMINATED: run() termina
    BLOCKED --> TERMINATED: Excepción
    WAITING --> TERMINATED: Excepción
    TIMED_WAITING --> TERMINATED: Excepción
```

### Tabla de estados

| Estado | Descripción | Cómo entrar | Cómo salir |
|--------|-------------|-------------|------------|
| `NEW` | Creado pero no iniciado | `new Thread()` | `start()` |
| `RUNNABLE` | Ejecutándose o listo para ejecutar | `start()`, notificación, lock adquirido | Terminar, bloqueo, espera |
| `BLOCKED` | Esperando un monitor lock | `synchronized` con lock ocupado | Lock disponible |
| `WAITING` | Esperando indefinidamente | `wait()`, `join()`, `LockSupport.park()` | `notify()`, `notifyAll()`, `unpark()` |
| `TIMED_WAITING` | Esperando con timeout | `sleep(ms)`, `wait(ms)`, `join(ms)` | Timeout expira o notificación |
| `TERMINATED` | Finalizado | `run()` completa o lanza excepción | Estado final |

```java
// Demostración de estados de un thread
public class ThreadStatesDemo {

    private static final Object lock = new Object();

    public static void main(String[] args) throws InterruptedException {
        // Estado NEW
        Thread hilo = new Thread(() -> {
            try {
                // Estado TIMED_WAITING (por sleep)
                Thread.sleep(1000);

                // Estado BLOCKED (esperando el lock)
                synchronized (lock) {
                    // Estado WAITING (por wait)
                    lock.wait();
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "demo-thread");

        System.out.println("Después de new: " + hilo.getState()); // NEW

        hilo.start();
        System.out.println("Después de start: " + hilo.getState()); // RUNNABLE

        Thread.sleep(200);
        System.out.println("Durante sleep: " + hilo.getState()); // TIMED_WAITING

        // Adquirir el lock para que el hilo se bloquee
        synchronized (lock) {
            Thread.sleep(1200); // Esperar a que el hilo termine sleep e intente entrar
            System.out.println("Esperando lock: " + hilo.getState()); // BLOCKED
        }

        Thread.sleep(100);
        System.out.println("Después de wait: " + hilo.getState()); // WAITING

        synchronized (lock) {
            lock.notify();
        }

        hilo.join();
        System.out.println("Después de join: " + hilo.getState()); // TERMINATED
    }
}
```

---

## Hilos Daemon

Un **hilo daemon** es un hilo de servicio que se ejecuta en segundo plano. La JVM se cierra cuando solo quedan hilos daemon activos (no espera a que terminen).

```java
public class DaemonThreadDemo {
    public static void main(String[] args) throws InterruptedException {
        // Hilo daemon: monitoreo en background
        Thread monitorThread = new Thread(() -> {
            while (true) {
                System.out.println("[Monitor] Verificando salud del sistema...");
                try {
                    Thread.sleep(1000);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    return;
                }
            }
        }, "monitor-daemon");

        // IMPORTANTE: setDaemon() DEBE llamarse ANTES de start()
        monitorThread.setDaemon(true);
        monitorThread.start();

        // Hilo no-daemon (user thread)
        Thread workerThread = new Thread(() -> {
            System.out.println("[Worker] Procesando...");
            try {
                Thread.sleep(3000);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                return;
            }
            System.out.println("[Worker] Terminado");
        }, "worker");

        workerThread.start();

        // Cuando main y worker terminan, el daemon se detiene automáticamente
        // No es necesario detener explícitamente el daemon
        System.out.println("Main terminado");
    }
}
```

### Casos de uso para hilos daemon

| Caso de uso | Ejemplo |
|-------------|---------|
| Garbage Collector | La JVM lo ejecuta como daemon |
| Monitoreo | Health checks periódicos |
| Cache cleanup | Limpieza de cache expirada |
| Heartbeat | Envío de señales de vida |
| Logging asíncrono | Escritura de logs en background |

### Reglas de hilos daemon

1. `setDaemon(true)` debe llamarse **antes** de `start()`, o lanza `IllegalThreadStateException`
2. Un hilo hereda el estado daemon de su padre (el hilo que lo crea)
3. La JVM **no** ejecuta `finally` blocks en hilos daemon cuando se cierra
4. **No uses daemon threads** para operaciones que requieran completarse (escritura en disco, transacciones)

---

## sleep()

`Thread.sleep()` pausa la ejecución del hilo actual durante el tiempo especificado. No libera locks.

```java
public class SleepDemo {
    public static void main(String[] args) {
        // Forma clásica con try-catch
        Thread hilo1 = new Thread(() -> {
            System.out.println("Inicio tarea 1");
            try {
                Thread.sleep(2000); // Pausa 2 segundos
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                System.out.println("Tarea 1 interrumpida");
                return;
            }
            System.out.println("Fin tarea 1");
        });

        // Java 21: sleep con Duration (más legible)
        Thread hilo2 = new Thread(() -> {
            System.out.println("Inicio tarea 2");
            try {
                Thread.sleep(java.time.Duration.ofSeconds(2));
                // Thread.sleep(Duration.ofMillis(500));
                // Thread.sleep(Duration.ofMinutes(1));
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                return;
            }
            System.out.println("Fin tarea 2");
        });

        hilo1.start();
        hilo2.start();
    }
}
```

### Características de sleep()

| Propiedad | Comportamiento |
|-----------|---------------|
| ¿Libera el lock? | **NO** - Mantiene todos los locks adquiridos |
| ¿Precisión? | No garantizada (depende del SO, puede ser mayor) |
| ¿Qué estado entra? | `TIMED_WAITING` |
| ¿Qué pasa si se interrumpe? | Lanza `InterruptedException` |
| ¿sleep(0)? | Cede el turno al scheduler (como `yield()`) |

---

## join()

`Thread.join()` hace que el hilo actual espere a que otro hilo termine.

```java
public class JoinDemo {
    public static void main(String[] args) throws InterruptedException {
        // Simular descarga de 3 archivos en paralelo
        Thread descarga1 = new Thread(() -> {
            System.out.println("Descargando archivo 1...");
            pausar(2000);
            System.out.println("Archivo 1 descargado");
        }, "descarga-1");

        Thread descarga2 = new Thread(() -> {
            System.out.println("Descargando archivo 2...");
            pausar(3000);
            System.out.println("Archivo 2 descargado");
        }, "descarga-2");

        Thread descarga3 = new Thread(() -> {
            System.out.println("Descargando archivo 3...");
            pausar(1000);
            System.out.println("Archivo 3 descargado");
        }, "descarga-3");

        long inicio = System.currentTimeMillis();

        // Iniciar todas las descargas en paralelo
        descarga1.start();
        descarga2.start();
        descarga3.start();

        // Esperar a que TODAS terminen
        descarga1.join(); // Main espera a que descarga1 termine
        descarga2.join(); // Main espera a que descarga2 termine
        descarga3.join(); // Main espera a que descarga3 termine

        long duracion = System.currentTimeMillis() - inicio;

        // Las 3 descargas corren en paralelo, así que el tiempo total
        // es aproximadamente el de la más lenta (~3 segundos), no la suma (~6 segundos)
        System.out.printf("Todas las descargas completadas en %d ms%n", duracion);
        System.out.println("Procesando archivos descargados...");
    }

    // join() con timeout
    public static void joinConTimeout() throws InterruptedException {
        Thread tareaLarga = new Thread(() -> {
            pausar(10_000); // 10 segundos
        });

        tareaLarga.start();

        // Esperar máximo 3 segundos
        tareaLarga.join(3000);

        if (tareaLarga.isAlive()) {
            System.out.println("La tarea aún está ejecutándose, continuamos sin esperar");
            tareaLarga.interrupt(); // Opcionalmente interrumpir
        } else {
            System.out.println("La tarea terminó a tiempo");
        }
    }

    private static void pausar(long ms) {
        try {
            Thread.sleep(ms);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

```mermaid
sequenceDiagram
    participant M as Main
    participant D1 as Descarga 1 (2s)
    participant D2 as Descarga 2 (3s)
    participant D3 as Descarga 3 (1s)

    M->>D1: start()
    M->>D2: start()
    M->>D3: start()

    par Ejecución paralela
        D1->>D1: Descargando...
        D2->>D2: Descargando...
        D3->>D3: Descargando...
    end

    Note over D3: Termina (1s)
    Note over D1: Termina (2s)

    M->>D1: join() - ya terminó, retorna inmediatamente
    M->>D2: join() - espera...

    Note over D2: Termina (3s)

    Note over M: Todas completadas (~3s total)
```

---

## interrupt()

`interrupt()` es el mecanismo cooperativo de Java para solicitar la detención de un hilo. **No detiene el hilo forzosamente**: establece un flag que el hilo debe verificar.

```java
public class InterruptDemo {
    public static void main(String[] args) throws InterruptedException {

        // Caso 1: Interrumpir un hilo que está en sleep/wait/join
        Thread hiloSleeping = new Thread(() -> {
            try {
                System.out.println("Voy a dormir 10 segundos...");
                Thread.sleep(10_000);
                System.out.println("Desperté normalmente"); // No se ejecuta
            } catch (InterruptedException e) {
                // sleep() lanza InterruptedException cuando el hilo es interrumpido
                // El flag de interrupción se LIMPIA automáticamente
                System.out.println("Me despertaron antes de tiempo!");
                System.out.println("Flag de interrupción: " +
                    Thread.currentThread().isInterrupted()); // false

                // Buena práctica: restaurar el flag
                Thread.currentThread().interrupt();
            }
        });

        hiloSleeping.start();
        Thread.sleep(1000); // Esperar 1 segundo
        hiloSleeping.interrupt(); // Interrumpir el sleep

        // Caso 2: Interrumpir un hilo con bucle de trabajo
        Thread hiloBucle = new Thread(() -> {
            long contador = 0;

            // Verificar el flag de interrupción en cada iteración
            while (!Thread.currentThread().isInterrupted()) {
                contador++;
                // Trabajo intensivo sin sleep
                if (contador % 1_000_000 == 0) {
                    System.out.println("Procesados: " + contador);
                }
            }

            System.out.println("Bucle terminado después de " + contador + " iteraciones");
        });

        hiloBucle.start();
        Thread.sleep(100); // Dejar que trabaje 100ms
        hiloBucle.interrupt(); // Establecer flag de interrupción

        // Caso 3: Patrón robusto combinado
        Thread hiloRobusto = new Thread(() -> {
            try {
                while (!Thread.currentThread().isInterrupted()) {
                    // Hacer trabajo
                    procesarLote();

                    // Operación bloqueante que responde a interrupt
                    Thread.sleep(100);
                }
            } catch (InterruptedException e) {
                // Salir limpiamente
                Thread.currentThread().interrupt();
            } finally {
                // Limpieza (cerrar recursos, etc.)
                System.out.println("Limpieza completada");
            }
        });

        hiloRobusto.start();
        Thread.sleep(500);
        hiloRobusto.interrupt();
    }

    private static void procesarLote() {
        // Simular trabajo
    }
}
```

### Métodos de interrupción

| Método | Descripción | ¿Limpia el flag? |
|--------|-------------|-----------------|
| `interrupt()` | Establece el flag de interrupción | No (lo establece) |
| `isInterrupted()` | Verifica el flag | **No** |
| `Thread.interrupted()` | Verifica Y limpia el flag (estático) | **Sí** |

### Métodos que responden a interrupt()

Los siguientes métodos lanzan `InterruptedException` cuando el hilo es interrumpido:

- `Thread.sleep()`
- `Object.wait()`
- `Thread.join()`
- `BlockingQueue.take()` / `put()`
- `Lock.lockInterruptibly()`
- `Condition.await()`
- `Future.get()`

### Antipatrón: Tragarse la InterruptedException

```java
// *** MAL: Tragarse la excepción ***
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    // ¡NO HACER ESTO! Se pierde la señal de interrupción
}

// *** MAL: Solo loguear ***
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    log.error("Interrumpido", e); // El flag se perdió
}

// *** BIEN: Restaurar el flag ***
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt(); // Restaurar flag
    return; // Terminar el método
}

// *** BIEN: Propagar la excepción ***
public void miMetodo() throws InterruptedException {
    Thread.sleep(1000); // Propagar al llamador
}
```

---

## Prioridades

Las prioridades son **sugerencias** al scheduler del SO. No hay garantía de que un hilo con mayor prioridad se ejecute antes.

```java
public class PriorityDemo {
    public static void main(String[] args) {
        // Las prioridades van de 1 a 10
        Thread hiloMinimo = new Thread(() -> trabajo("MÍNIMA"), "prio-min");
        hiloMinimo.setPriority(Thread.MIN_PRIORITY); // 1

        Thread hiloNormal = new Thread(() -> trabajo("NORMAL"), "prio-norm");
        hiloNormal.setPriority(Thread.NORM_PRIORITY); // 5 (por defecto)

        Thread hiloMaximo = new Thread(() -> trabajo("MÁXIMA"), "prio-max");
        hiloMaximo.setPriority(Thread.MAX_PRIORITY); // 10

        hiloMinimo.start();
        hiloNormal.start();
        hiloMaximo.start();
    }

    private static void trabajo(String prioridad) {
        long suma = 0;
        for (int i = 0; i < 10_000_000; i++) {
            suma += i;
        }
        System.out.printf("[%s] Prioridad %s terminó (suma=%d)%n",
            Thread.currentThread().getName(), prioridad, suma);
    }
}
```

| Constante | Valor | Uso recomendado |
|-----------|-------|-----------------|
| `MIN_PRIORITY` | 1 | Tareas de background de baja importancia |
| `NORM_PRIORITY` | 5 | Valor por defecto, usar en la mayoría de casos |
| `MAX_PRIORITY` | 10 | Evitar - raramente necesario |

> **Consejo**: En la práctica, casi nunca necesitas cambiar prioridades. Usa mecanismos de sincronización y scheduling en su lugar.

---

## ThreadGroup

`ThreadGroup` permite agrupar hilos para gestionarlos colectivamente. Aunque existe desde Java 1.0, su uso es raro en aplicaciones modernas.

```java
public class ThreadGroupDemo {
    public static void main(String[] args) throws InterruptedException {
        // Crear un grupo
        ThreadGroup grupo = new ThreadGroup("workers");

        // Crear hilos dentro del grupo
        for (int i = 0; i < 3; i++) {
            final int id = i;
            Thread t = new Thread(grupo, () -> {
                try {
                    Thread.sleep(2000);
                } catch (InterruptedException e) {
                    System.out.println("Worker " + id + " interrumpido");
                    Thread.currentThread().interrupt();
                }
            }, "worker-" + i);
            t.start();
        }

        // Información del grupo
        System.out.println("Hilos activos en el grupo: " + grupo.activeCount());
        System.out.println("Nombre del grupo: " + grupo.getName());

        // Listar todos los hilos del grupo
        grupo.list(); // Imprime a System.out

        // Interrumpir todos los hilos del grupo
        Thread.sleep(500);
        grupo.interrupt(); // Envía interrupt a todos los hilos del grupo
    }
}
```

> **Nota**: En aplicaciones modernas, se prefiere `ExecutorService` sobre `ThreadGroup` para gestionar grupos de hilos.

---

## Patrones comunes

### Patrón: Hilo con parada limpia

```java
public class StoppableWorker implements Runnable {

    // volatile para garantizar visibilidad entre hilos
    private volatile boolean running = true;

    @Override
    public void run() {
        System.out.println("Worker iniciado");

        while (running) {
            try {
                doWork();
                Thread.sleep(100); // Intervalo entre trabajos
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                break;
            }
        }

        cleanup();
        System.out.println("Worker detenido limpiamente");
    }

    public void stop() {
        running = false;
    }

    private void doWork() {
        // Lógica de trabajo
    }

    private void cleanup() {
        // Cerrar recursos, flush de datos, etc.
    }
}

// Uso
public class StoppableWorkerDemo {
    public static void main(String[] args) throws InterruptedException {
        StoppableWorker worker = new StoppableWorker();
        Thread hilo = new Thread(worker, "stoppable-worker");
        hilo.start();

        Thread.sleep(5000); // Dejar trabajar 5 segundos

        worker.stop(); // Solicitar parada limpia
        hilo.join(2000); // Esperar máximo 2 segundos

        if (hilo.isAlive()) {
            hilo.interrupt(); // Forzar si no paró
        }
    }
}
```

### Patrón: Productor simple

```java
public class SimpleProducerConsumer {
    public static void main(String[] args) throws InterruptedException {
        // Buffer compartido (usar colecciones concurrentes en producción)
        java.util.concurrent.BlockingQueue<String> cola =
            new java.util.concurrent.LinkedBlockingQueue<>(10);

        // Productor
        Thread productor = new Thread(() -> {
            try {
                for (int i = 0; i < 20; i++) {
                    String item = "Item-" + i;
                    cola.put(item); // Bloquea si la cola está llena
                    System.out.println("Producido: " + item);
                    Thread.sleep(100);
                }
                cola.put("FIN"); // Señal de terminación
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "productor");

        // Consumidor
        Thread consumidor = new Thread(() -> {
            try {
                while (true) {
                    String item = cola.take(); // Bloquea si la cola está vacía
                    if ("FIN".equals(item)) break;
                    System.out.println("Consumido: " + item);
                    Thread.sleep(200); // Consumidor más lento
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "consumidor");

        productor.start();
        consumidor.start();

        productor.join();
        consumidor.join();

        System.out.println("Producción y consumo completados");
    }
}
```

---

## Errores comunes en entrevistas

### 1. Confundir start() con run()

```java
// PREGUNTA: ¿Qué imprime este código?
Thread t = new Thread(() -> System.out.println(Thread.currentThread().getName()));
t.setName("mi-hilo");
t.run(); // Imprime "main", NO "mi-hilo"
```

**Respuesta**: Imprime `main` porque `run()` se ejecuta en el hilo actual, no crea un nuevo hilo.

### 2. No manejar InterruptedException correctamente

```java
// PREGUNTA: ¿Qué está mal aquí?
while (true) {
    try {
        Thread.sleep(1000);
        doWork();
    } catch (InterruptedException e) {
        // Vacío — el hilo nunca se detendrá con interrupt()
    }
}
```

**Respuesta**: Se traga la `InterruptedException` sin restaurar el flag. El hilo será imposible de interrumpir.

### 3. Creer que Thread.sleep() libera el lock

```java
// PREGUNTA: ¿El otro hilo puede entrar al bloque synchronized mientras este duerme?
synchronized (lock) {
    Thread.sleep(5000); // ¿Se libera el lock?
}
```

**Respuesta**: **No**. `sleep()` NO libera el lock. Otros hilos que intenten adquirir `lock` quedarán en estado `BLOCKED`. Para liberar el lock mientras se espera, usar `lock.wait()`.

### 4. Llamar start() dos veces

```java
// PREGUNTA: ¿Qué pasa?
Thread t = new Thread(() -> System.out.println("Hola"));
t.start();
t.start(); // IllegalThreadStateException
```

### 5. No entender que yield() no garantiza nada

```java
// PREGUNTA: ¿Thread.yield() garantiza que otro hilo se ejecute?
Thread.yield();
```

**Respuesta**: No. `yield()` es solo una sugerencia al scheduler. Puede ser ignorada completamente.

---

## Checklist de buenas prácticas

- [ ] Implementar `Runnable` en vez de extender `Thread`
- [ ] Siempre nombrar los hilos (`new Thread(runnable, "nombre")`)
- [ ] Manejar `InterruptedException` correctamente (restaurar flag o propagar)
- [ ] Usar `volatile` o sincronización para variables compartidas
- [ ] No usar `Thread.stop()` (deprecated y peligroso)
- [ ] No usar `Thread.suspend()` / `Thread.resume()` (deprecated)
- [ ] Preferir `ExecutorService` sobre crear `Thread` manualmente
- [ ] Usar hilos daemon solo para tareas no críticas
- [ ] No depender de prioridades de hilos para lógica de negocio
- [ ] En Java 21+, considerar Virtual Threads para I/O-bound work

---

## Ejercicios

### Ejercicio 1: Descarga paralela simulada
Crea 5 hilos que simulen la descarga de archivos con diferentes duraciones. Usa `join()` para esperar a que todas terminen y mide el tiempo total.

### Ejercicio 2: Contador compartido (sin sincronización)
Crea 10 hilos que incrementen un contador compartido 10,000 veces cada uno. Verifica que el resultado final no es 100,000 (race condition). Luego arréglalo con `synchronized`.

### Ejercicio 3: Hilo con parada limpia
Implementa un hilo que genere números aleatorios cada 500ms y los acumule. Debe poder detenerse limpiamente con `interrupt()` y reportar el total acumulado.

### Ejercicio 4: Thread States Observer
Crea un programa que lance un hilo y un observador que imprima el estado del hilo cada 100ms, capturando todos los estados posibles.

---

## Links útiles

- [Java Thread Documentation (Java 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html)
- [Java Concurrency in Practice (Brian Goetz)](https://jcip.net/)
- [Baeldung - Java Threads](https://www.baeldung.com/java-thread-lifecycle)
- [Oracle Tutorial - Concurrency](https://docs.oracle.com/javase/tutorial/essential/concurrency/)

---

## FAQ

**P: ¿Cuántos hilos puedo crear?**
R: Depende de la memoria del sistema. Cada hilo del SO consume ~1MB de stack. Con 8GB de RAM, puedes crear miles, pero no cientos de miles. Para eso existen los Virtual Threads (Java 21).

**P: ¿Es seguro usar `Thread.stop()`?**
R: **No**. Está deprecated desde Java 1.2. Libera todos los locks abruptamente, dejando objetos en estados inconsistentes. Usa `interrupt()` en su lugar.

**P: ¿Cuál es la diferencia entre `sleep()` y `yield()`?**
R: `sleep(ms)` pausa el hilo por al menos `ms` milisegundos (estado `TIMED_WAITING`). `yield()` solo sugiere al scheduler que ceda el turno (puede ser ignorado, el hilo sigue en `RUNNABLE`).

**P: ¿Un hilo puede volver a iniciarse después de terminar?**
R: **No**. Una vez en estado `TERMINATED`, no puede reiniciarse. Debes crear un nuevo `Thread`.

---

> **Siguiente**: [02 - Sincronización](./02-sincronizacion.md)
