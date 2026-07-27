# 02 - Sincronización en Java

## Tabla de contenidos

- [¿Por qué sincronizar?](#por-qué-sincronizar)
- [Race conditions](#race-conditions)
- [synchronized](#synchronized)
- [volatile](#volatile)
- [Deadlock](#deadlock)
- [wait(), notify(), notifyAll()](#wait-notify-notifyall)
- [Problemas clásicos](#problemas-clásicos)
- [Comparativa de mecanismos](#comparativa-de-mecanismos)
- [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)
- [Ejercicios](#ejercicios)

---

## ¿Por qué sincronizar?

Cuando múltiples hilos acceden a datos compartidos simultáneamente, pueden ocurrir problemas de **visibilidad** (un hilo no ve los cambios de otro) y **atomicidad** (operaciones compuestas se intercalan). La sincronización garantiza que el acceso a recursos compartidos sea seguro.

```mermaid
graph TD
    A[Hilo 1: lee x=0] --> B[Hilo 1: x = x + 1]
    C[Hilo 2: lee x=0] --> D[Hilo 2: x = x + 1]
    B --> E[Hilo 1: escribe x=1]
    D --> F[Hilo 2: escribe x=1]
    E --> G[Resultado: x=1]
    F --> G
    G --> H[Esperado: x=2 - ERROR!]

    style H fill:#f66,color:#fff
```

---

## Race conditions

Una **race condition** ocurre cuando el resultado de un programa depende del orden de ejecución de los hilos, que no es determinista.

```java
public class RaceConditionDemo {

    // Variable compartida SIN protección
    private static int contador = 0;

    public static void main(String[] args) throws InterruptedException {
        int numHilos = 10;
        int incrementosPorHilo = 100_000;

        Thread[] hilos = new Thread[numHilos];

        for (int i = 0; i < numHilos; i++) {
            hilos[i] = new Thread(() -> {
                for (int j = 0; j < incrementosPorHilo; j++) {
                    // *** RACE CONDITION ***
                    // contador++ NO es atómica. Son 3 operaciones:
                    // 1. Leer valor actual de contador
                    // 2. Sumar 1
                    // 3. Escribir nuevo valor
                    // Otro hilo puede leer entre los pasos 1 y 3
                    contador++;
                }
            });
            hilos[i].start();
        }

        // Esperar a que todos terminen
        for (Thread hilo : hilos) {
            hilo.join();
        }

        // Esperado: 1,000,000
        // Real: Número menor y diferente en cada ejecución
        System.out.println("Resultado: " + contador);
        System.out.println("Esperado:  " + (numHilos * incrementosPorHilo));
        // Ejemplo de salida: Resultado: 876,432 (varía en cada ejecución)
    }
}
```

### Tipos de race conditions

| Tipo | Descripción | Ejemplo |
|------|-------------|---------|
| **Check-then-act** | Verificar una condición y actuar no es atómico | `if (map.containsKey(k)) map.get(k)` |
| **Read-modify-write** | Leer, modificar y escribir no es atómico | `counter++` |
| **Compound actions** | Varias operaciones que deberían ser una | `if (!list.contains(x)) list.add(x)` |

---

## synchronized

La palabra clave `synchronized` garantiza que solo un hilo a la vez pueda ejecutar un bloque de código protegido por el mismo monitor (lock).

### Método synchronized

```java
public class ContadorSeguro {

    private int valor = 0;

    // Synchronized en método de instancia:
    // El lock es "this" (la instancia del objeto)
    public synchronized void incrementar() {
        valor++; // Solo un hilo a la vez puede ejecutar esto
    }

    public synchronized int getValor() {
        return valor;
    }

    // Synchronized en método estático:
    // El lock es el objeto Class (ContadorSeguro.class)
    private static int contadorGlobal = 0;

    public static synchronized void incrementarGlobal() {
        contadorGlobal++;
    }
}
```

### Bloque synchronized

```java
public class SynchronizedBlockDemo {

    private final Object lockA = new Object();
    private final Object lockB = new Object();

    private int recursoA = 0;
    private int recursoB = 0;

    // Bloque synchronized: más control granular
    // Solo sincronizas lo estrictamente necesario
    public void operacionA() {
        // Código no sincronizado (puede ejecutarse en paralelo)
        System.out.println("Preparando operación A...");

        synchronized (lockA) {
            // Solo esta sección está protegida
            recursoA++;
        }

        // Más código no sincronizado
        System.out.println("Operación A completada");
    }

    public void operacionB() {
        synchronized (lockB) {
            // Usa un lock diferente, así operacionA y operacionB
            // pueden ejecutarse simultáneamente
            recursoB++;
        }
    }

    // Ejemplo: Transferencia bancaria
    public void transferir(CuentaBancaria origen, CuentaBancaria destino, double monto) {
        // Sincronizar en ambas cuentas para evitar inconsistencias
        // CUIDADO: Esto puede causar deadlock (ver sección deadlock)
        synchronized (origen) {
            synchronized (destino) {
                if (origen.getSaldo() >= monto) {
                    origen.debitar(monto);
                    destino.acreditar(monto);
                }
            }
        }
    }
}
```

### ¿Qué puede ser un lock?

```java
public class LockObjectsDemo {

    // 1. this — método de instancia synchronized
    public synchronized void metodo1() { }
    // equivale a:
    public void metodo1Equivalente() {
        synchronized (this) { }
    }

    // 2. Class — método estático synchronized
    public static synchronized void metodo2() { }
    // equivale a:
    public static void metodo2Equivalente() {
        synchronized (LockObjectsDemo.class) { }
    }

    // 3. Objeto dedicado (RECOMENDADO)
    private final Object lock = new Object();
    public void metodo3() {
        synchronized (lock) { }
    }

    // *** MAL: Nunca sincronizar en objetos mutables ***
    private String nombre = "inicial";
    public void metodoMalo() {
        synchronized (nombre) { // MAL: String puede cambiar de referencia
            nombre = "nuevo"; // Ahora otro hilo puede entrar con el viejo lock
        }
    }

    // *** MAL: Nunca sincronizar en Integer, Long, etc. ***
    private Integer count = 0;
    public void metodoMalo2() {
        synchronized (count) { // MAL: Integer es inmutable, count++ crea nueva referencia
            count++;
        }
    }
}
```

### Reentrant locking

`synchronized` es **reentrant**: un hilo que ya tiene un lock puede adquirirlo de nuevo sin bloquearse.

```java
public class ReentrantDemo {

    public synchronized void metodoA() {
        System.out.println("En metodoA");
        metodoB(); // Puede entrar porque el hilo ya tiene el lock (this)
    }

    public synchronized void metodoB() {
        System.out.println("En metodoB");
        metodoC(); // Puede entrar porque el hilo ya tiene el lock (this)
    }

    public synchronized void metodoC() {
        System.out.println("En metodoC");
    }
}
```

### Métricas de rendimiento

```java
public class SyncPerformanceDemo {

    private int sinSync = 0;
    private int conSync = 0;
    private final Object lock = new Object();

    // Medir impacto de sincronización
    public static void main(String[] args) {
        SyncPerformanceDemo demo = new SyncPerformanceDemo();
        int iteraciones = 100_000_000;

        // Sin sincronización (un solo hilo, solo para comparar)
        long inicio = System.nanoTime();
        for (int i = 0; i < iteraciones; i++) {
            demo.sinSync++;
        }
        long sinSyncTime = System.nanoTime() - inicio;

        // Con sincronización (un solo hilo)
        inicio = System.nanoTime();
        for (int i = 0; i < iteraciones; i++) {
            synchronized (demo.lock) {
                demo.conSync++;
            }
        }
        long conSyncTime = System.nanoTime() - inicio;

        System.out.printf("Sin sync: %d ms%n", sinSyncTime / 1_000_000);
        System.out.printf("Con sync: %d ms%n", conSyncTime / 1_000_000);
        System.out.printf("Overhead: %.2fx%n", (double) conSyncTime / sinSyncTime);
        // Overhead típico: 2x-5x en un solo hilo (la JVM optimiza uncontended locks)
    }
}
```

---

## volatile

`volatile` garantiza **visibilidad** de cambios entre hilos, pero **NO atomicidad**.

```java
public class VolatileDemo {

    // Sin volatile: el hilo de lectura podría cachear el valor
    // y nunca ver el cambio hecho por el hilo de escritura
    private volatile boolean running = true;

    // Sin volatile: podría generar un bucle infinito en el reader
    // porque la JVM/CPU puede optimizar y cachear el valor de running

    public void writer() {
        // Simular trabajo
        try { Thread.sleep(2000); } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }

        running = false; // Este cambio será visible inmediatamente para todos los hilos
        System.out.println("Writer: running = false");
    }

    public void reader() {
        int iteraciones = 0;
        while (running) { // Sin volatile, podría no ver el cambio
            iteraciones++;
        }
        System.out.println("Reader: salió del bucle después de " + iteraciones + " iteraciones");
    }

    public static void main(String[] args) {
        VolatileDemo demo = new VolatileDemo();

        new Thread(demo::reader, "reader").start();
        new Thread(demo::writer, "writer").start();
    }
}
```

### Volatile NO es suficiente para operaciones compuestas

```java
public class VolatileInsuficiente {

    private volatile int contador = 0;

    // *** SIGUE SIENDO INSEGURO ***
    // volatile garantiza visibilidad, pero contador++ sigue siendo 3 operaciones
    public void incrementar() {
        contador++; // READ -> MODIFY -> WRITE (no atómica)
    }

    // Para operaciones atómicas, usar AtomicInteger
    private final java.util.concurrent.atomic.AtomicInteger contadorSeguro =
        new java.util.concurrent.atomic.AtomicInteger(0);

    public void incrementarSeguro() {
        contadorSeguro.incrementAndGet(); // Operación atómica
    }
}
```

### Comparativa: synchronized vs volatile

| Característica | `synchronized` | `volatile` |
|---------------|---------------|-----------|
| Visibilidad | Sí | Sí |
| Atomicidad | Sí (del bloque completo) | **No** |
| Bloqueo | Sí (puede causar deadlock) | No |
| Rendimiento | Mayor overhead | Menor overhead |
| Uso | Operaciones compuestas | Flags, variables simples de lectura/escritura |
| Aplica a | Bloques de código, métodos | Solo variables |
| Reordenamiento | Previene dentro del bloque | Previene en la variable |

### Cuándo usar volatile

```java
// CASO 1: Flag de parada (el caso más común)
private volatile boolean stopRequested = false;

// CASO 2: Double-checked locking (Singleton)
public class Singleton {
    private static volatile Singleton instancia; // volatile necesario aquí

    public static Singleton getInstance() {
        if (instancia == null) {                    // Primera verificación (sin lock)
            synchronized (Singleton.class) {
                if (instancia == null) {            // Segunda verificación (con lock)
                    instancia = new Singleton();    // Sin volatile, otro hilo podría
                                                    // ver una referencia parcialmente construida
                }
            }
        }
        return instancia;
    }
}

// CASO 3: Publicar un objeto inmutable
private volatile ImmutableConfig config; // Cambiar la referencia es atómico

public void actualizarConfig(ImmutableConfig nuevaConfig) {
    this.config = nuevaConfig; // Otros hilos verán la nueva config inmediatamente
}
```

---

## Deadlock

Un **deadlock** ocurre cuando dos o más hilos se bloquean mutuamente, esperando cada uno un recurso que el otro tiene.

```mermaid
graph LR
    A[Hilo 1] -->|tiene| L1[Lock A]
    A -->|espera| L2[Lock B]
    B[Hilo 2] -->|tiene| L2
    B -->|espera| L1

    style A fill:#f66,color:#fff
    style B fill:#f66,color:#fff
```

### Ejemplo clásico de deadlock

```java
public class DeadlockDemo {

    private static final Object lockA = new Object();
    private static final Object lockB = new Object();

    public static void main(String[] args) {
        // Hilo 1: adquiere lockA, luego intenta lockB
        Thread hilo1 = new Thread(() -> {
            synchronized (lockA) {
                System.out.println("Hilo 1: tiene lockA");

                // Pequeña pausa para aumentar probabilidad de deadlock
                try { Thread.sleep(100); } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }

                System.out.println("Hilo 1: esperando lockB...");
                synchronized (lockB) { // DEADLOCK: lockB lo tiene Hilo 2
                    System.out.println("Hilo 1: tiene lockA y lockB");
                }
            }
        }, "Hilo-1");

        // Hilo 2: adquiere lockB, luego intenta lockA (orden inverso)
        Thread hilo2 = new Thread(() -> {
            synchronized (lockB) {
                System.out.println("Hilo 2: tiene lockB");

                try { Thread.sleep(100); } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }

                System.out.println("Hilo 2: esperando lockA...");
                synchronized (lockA) { // DEADLOCK: lockA lo tiene Hilo 1
                    System.out.println("Hilo 2: tiene lockB y lockA");
                }
            }
        }, "Hilo-2");

        hilo1.start();
        hilo2.start();

        // El programa se congela aquí - los dos hilos están bloqueados mutuamente
    }
}
```

### Condiciones necesarias para deadlock (Coffman)

| Condición | Descripción |
|-----------|-------------|
| **Exclusión mutua** | Al menos un recurso no se puede compartir |
| **Hold and wait** | Un hilo tiene un recurso y espera otro |
| **No preemption** | No se pueden quitar recursos a un hilo |
| **Espera circular** | A espera B, B espera A (cadena circular) |

### Estrategias para prevenir deadlock

```java
public class DeadlockPrevention {

    // ESTRATEGIA 1: Orden consistente de locks
    // Siempre adquirir locks en el mismo orden global
    private static final Object lockA = new Object();
    private static final Object lockB = new Object();

    public void metodoSeguro1() {
        synchronized (lockA) {  // Siempre lockA primero
            synchronized (lockB) {
                // Trabajo
            }
        }
    }

    public void metodoSeguro2() {
        synchronized (lockA) {  // Siempre lockA primero (mismo orden)
            synchronized (lockB) {
                // Trabajo
            }
        }
    }

    // ESTRATEGIA 2: Ordenar por identityHashCode para locks dinámicos
    public void transferir(Object cuenta1, Object cuenta2) {
        Object primerLock, segundoLock;

        if (System.identityHashCode(cuenta1) < System.identityHashCode(cuenta2)) {
            primerLock = cuenta1;
            segundoLock = cuenta2;
        } else {
            primerLock = cuenta2;
            segundoLock = cuenta1;
        }

        synchronized (primerLock) {
            synchronized (segundoLock) {
                // Transferencia segura
            }
        }
    }

    // ESTRATEGIA 3: Usar tryLock con timeout (java.util.concurrent.locks.ReentrantLock)
    private final java.util.concurrent.locks.ReentrantLock lock1 =
        new java.util.concurrent.locks.ReentrantLock();
    private final java.util.concurrent.locks.ReentrantLock lock2 =
        new java.util.concurrent.locks.ReentrantLock();

    public void operacionConTimeout() throws InterruptedException {
        boolean adquirido1 = false;
        boolean adquirido2 = false;

        try {
            adquirido1 = lock1.tryLock(1, java.util.concurrent.TimeUnit.SECONDS);
            adquirido2 = lock2.tryLock(1, java.util.concurrent.TimeUnit.SECONDS);

            if (adquirido1 && adquirido2) {
                // Trabajo seguro
            } else {
                // No se pudieron adquirir ambos locks, reintentar o abortar
                System.out.println("No se pudieron adquirir los locks, reintentando...");
            }
        } finally {
            if (adquirido2) lock2.unlock();
            if (adquirido1) lock1.unlock();
        }
    }

    // ESTRATEGIA 4: Reducir granularidad (un solo lock)
    private final Object lockUnico = new Object();

    public void operacionSimple() {
        synchronized (lockUnico) {
            // Todo protegido por un solo lock - imposible deadlock
            // Pero menor concurrencia
        }
    }
}
```

### Detectar deadlocks

```java
// Programáticamente con ThreadMXBean
import java.lang.management.ManagementFactory;
import java.lang.management.ThreadInfo;
import java.lang.management.ThreadMXBean;

public class DeadlockDetector {

    public static void detectarDeadlocks() {
        ThreadMXBean bean = ManagementFactory.getThreadMXBean();
        long[] deadlockedThreads = bean.findDeadlockedThreads();

        if (deadlockedThreads != null) {
            System.out.println("¡DEADLOCK DETECTADO!");
            ThreadInfo[] infos = bean.getThreadInfo(deadlockedThreads, true, true);

            for (ThreadInfo info : infos) {
                System.out.println("Hilo: " + info.getThreadName());
                System.out.println("Estado: " + info.getThreadState());
                System.out.println("Esperando lock de: " + info.getLockOwnerName());
                System.out.println("Stack trace:");
                for (StackTraceElement ste : info.getStackTrace()) {
                    System.out.println("  " + ste);
                }
                System.out.println();
            }
        } else {
            System.out.println("No se detectaron deadlocks");
        }
    }
}
```

> **Herramientas para detectar deadlocks en producción:**
> - `jstack <pid>` - Imprime stack traces y detecta deadlocks
> - `jconsole` - GUI con detección de deadlocks
> - `VisualVM` - Profiler con detección de deadlocks
> - Thread dump en IntelliJ IDEA

---

## wait(), notify(), notifyAll()

Estos métodos de `Object` permiten la **comunicación entre hilos**. Deben llamarse dentro de un bloque `synchronized`.

```java
// Patrón Productor-Consumidor con wait/notify
public class ProducerConsumerWaitNotify {

    private final java.util.LinkedList<Integer> buffer = new java.util.LinkedList<>();
    private final int CAPACIDAD = 5;
    private final Object lock = new Object();

    // Productor: agrega elementos al buffer
    public void producir(int valor) throws InterruptedException {
        synchronized (lock) {
            // IMPORTANTE: usar while, NO if
            // Puede haber spurious wakeups (despertar sin notify)
            while (buffer.size() == CAPACIDAD) {
                System.out.println("Buffer lleno, productor esperando...");
                lock.wait(); // Libera el lock y espera
                // Cuando se despierta, re-adquiere el lock automáticamente
            }

            buffer.add(valor);
            System.out.println("Producido: " + valor + " | Buffer: " + buffer.size());

            lock.notifyAll(); // Despertar consumidores que puedan estar esperando
        }
    }

    // Consumidor: retira elementos del buffer
    public int consumir() throws InterruptedException {
        synchronized (lock) {
            while (buffer.isEmpty()) {
                System.out.println("Buffer vacío, consumidor esperando...");
                lock.wait(); // Libera el lock y espera
            }

            int valor = buffer.removeFirst();
            System.out.println("Consumido: " + valor + " | Buffer: " + buffer.size());

            lock.notifyAll(); // Despertar productores que puedan estar esperando
            return valor;
        }
    }

    public static void main(String[] args) {
        ProducerConsumerWaitNotify pc = new ProducerConsumerWaitNotify();

        // Productor
        Thread productor = new Thread(() -> {
            try {
                for (int i = 0; i < 20; i++) {
                    pc.producir(i);
                    Thread.sleep(50);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "productor");

        // Consumidor (más lento)
        Thread consumidor = new Thread(() -> {
            try {
                for (int i = 0; i < 20; i++) {
                    pc.consumir();
                    Thread.sleep(150);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "consumidor");

        productor.start();
        consumidor.start();
    }
}
```

### Reglas de wait/notify

| Regla | Descripción |
|-------|-------------|
| Requiere lock | `wait()`, `notify()`, `notifyAll()` deben llamarse dentro de `synchronized` |
| `wait()` libera lock | El hilo libera el lock y entra en `WAITING` |
| `notify()` no libera lock | El hilo notificado espera a que el notificador salga del `synchronized` |
| Usar `while` | Siempre verificar la condición en un `while`, no en un `if` (spurious wakeups) |
| `notifyAll()` preferible | `notify()` despierta solo un hilo aleatorio; `notifyAll()` despierta todos |

### Comparativa: wait/notify vs sleep

| Aspecto | `wait()` | `sleep()` |
|---------|---------|-----------|
| Clase | `Object` | `Thread` |
| Libera lock | **Sí** | **No** |
| Requiere `synchronized` | **Sí** | No |
| Se despierta con | `notify()` / `notifyAll()` | Timeout o `interrupt()` |
| Propósito | Comunicación entre hilos | Pausa temporal |
| Estado del hilo | `WAITING` o `TIMED_WAITING` | `TIMED_WAITING` |

### Antipatrón: usar if en vez de while

```java
// *** MAL: usar if ***
synchronized (lock) {
    if (buffer.isEmpty()) { // Un solo chequeo
        lock.wait();
    }
    // Puede llegar aquí por spurious wakeup
    // o porque otro consumidor tomó el elemento primero
    buffer.remove(); // ¡Puede fallar!
}

// *** BIEN: usar while ***
synchronized (lock) {
    while (buffer.isEmpty()) { // Re-verificar al despertar
        lock.wait();
    }
    buffer.remove(); // Seguro: el while garantiza que hay elementos
}
```

---

## Problemas clásicos

### Livelock

Similar a deadlock, pero los hilos no están bloqueados: están activos pero no progresan.

```java
public class LivelockDemo {

    static class Persona {
        private final String nombre;
        private boolean estaComiendo = false;

        public Persona(String nombre) { this.nombre = nombre; }

        public String getNombre() { return nombre; }
        public boolean estaComiendo() { return estaComiendo; }

        // Cada persona intenta ceder el turno al otro — nadie come nunca
        public void comer(Persona otro) {
            while (!estaComiendo) {
                // Si el otro no está comiendo, cederle el turno
                if (!otro.estaComiendo()) {
                    System.out.println(nombre + ": Por favor, come tú primero, " + otro.getNombre());
                    try { Thread.sleep(100); } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                        return;
                    }
                    continue; // Reintentar
                }

                estaComiendo = true;
                System.out.println(nombre + ": ¡Comiendo!");
            }
        }
    }

    // Ambos hilos están activos (no bloqueados) pero ninguno progresa
}
```

### Starvation

Un hilo nunca obtiene acceso a un recurso porque otros hilos de mayor prioridad siempre se lo llevan.

```java
// Ejemplo: Un ReentrantLock con fairness previene starvation
import java.util.concurrent.locks.ReentrantLock;

public class StarvationDemo {

    // Lock injusto (por defecto): puede causar starvation
    private final ReentrantLock lockInjusto = new ReentrantLock(false);

    // Lock justo: los hilos se atienden en orden de llegada (FIFO)
    private final ReentrantLock lockJusto = new ReentrantLock(true);

    public void operacionJusta() {
        lockJusto.lock();
        try {
            // Trabajo protegido
            // Los hilos se atienden en orden FIFO, nadie muere de hambre
        } finally {
            lockJusto.unlock();
        }
    }
}
```

---

## Comparativa de mecanismos

| Mecanismo | Visibilidad | Atomicidad | Bloqueo | Rendimiento | Cuándo usar |
|-----------|-------------|------------|---------|-------------|-------------|
| `synchronized` | Sí | Sí | Sí | Medio | Secciones críticas generales |
| `volatile` | Sí | No* | No | Alto | Flags, referencias inmutables |
| `AtomicInteger` | Sí | Sí | No (CAS) | Alto | Contadores, acumuladores |
| `ReentrantLock` | Sí | Sí | Sí | Medio | Cuando necesitas tryLock, fairness |
| `ReadWriteLock` | Sí | Sí | Sí | Alto (lecturas) | Muchas lecturas, pocas escrituras |
| `StampedLock` | Sí | Sí | Sí | Más alto | Lecturas optimistas |

*`volatile` garantiza atomicidad solo para lecturas/escrituras simples de la variable, no para operaciones compuestas como `++`.

---

## Errores comunes en entrevistas

### 1. ¿Qué pasa si llamas wait() fuera de synchronized?

```java
Object lock = new Object();
lock.wait(); // IllegalMonitorStateException en runtime
```

### 2. ¿notify() o notifyAll()?

```java
// notify() despierta UN solo hilo (aleatorio) — puede causar que el hilo
// equivocado se despierte y vuelva a wait(), mientras el correcto sigue durmiendo
lock.notify();

// notifyAll() despierta TODOS los hilos esperando — cada uno re-evalúa
// su condición en el while y decide si continuar o volver a esperar
lock.notifyAll(); // PREFERIR este en la mayoría de casos
```

### 3. ¿volatile garantiza thread-safety?

**No**. Solo garantiza visibilidad. `volatile int x; x++;` sigue siendo inseguro. Usar `AtomicInteger` o `synchronized`.

### 4. ¿Synchronized en qué lock?

```java
public class Ejemplo {
    public synchronized void a() { } // Lock: this
    public synchronized void b() { } // Lock: this (MISMO lock, a y b son mutuamente excluyentes)
    public static synchronized void c() { } // Lock: Ejemplo.class (lock diferente)
}
```

### 5. ¿Qué es un spurious wakeup?

Un hilo puede despertar de `wait()` sin que nadie haya llamado `notify()`. Es un comportamiento permitido por la especificación. Por eso siempre usar `while` y no `if`.

---

## Checklist de buenas prácticas

- [ ] Minimizar el alcance de `synchronized` (solo lo estrictamente necesario)
- [ ] Usar objetos `private final` como locks (no `this`, no `String`, no `Integer`)
- [ ] Siempre usar `while` con `wait()`, nunca `if`
- [ ] Preferir `notifyAll()` sobre `notify()` salvo que sepas exactamente qué haces
- [ ] Adquirir locks siempre en el mismo orden para prevenir deadlocks
- [ ] No llamar a métodos desconocidos (callbacks) dentro de `synchronized`
- [ ] Considerar `java.util.concurrent` antes de implementar sincronización manual
- [ ] Documentar la política de sincronización de tus clases
- [ ] Usar `@ThreadSafe` y `@NotThreadSafe` de JCIP para documentar

---

## Ejercicios

### Ejercicio 1: Singleton thread-safe
Implementa un Singleton usando double-checked locking con `volatile`. Luego implementa la versión con `enum` (la más simple y segura).

### Ejercicio 2: Bounded Buffer
Implementa un buffer de tamaño fijo con `wait()`/`notifyAll()` que soporte múltiples productores y consumidores.

### Ejercicio 3: Detector de deadlock
Crea un programa que genere un deadlock a propósito y usa `ThreadMXBean` para detectarlo y reportar los hilos involucrados.

### Ejercicio 4: Read-Write Lock manual
Implementa tu propio ReadWriteLock usando `synchronized` y `wait()`/`notifyAll()` que permita múltiples lectores simultáneos pero solo un escritor exclusivo.

---

## FAQ

**P: ¿synchronized es más lento que volatile?**
R: Generalmente sí, pero la JVM optimiza agresivamente locks no contendidos (biased locking, lock elision). En la práctica, la diferencia es mínima para locks sin contención.

**P: ¿Puedo hacer un HashMap thread-safe con synchronized?**
R: Técnicamente sí (`Collections.synchronizedMap(map)`), pero es ineficiente. Usar `ConcurrentHashMap` es mucho mejor porque usa lock striping (locks por segmento).

**P: ¿El operador = es atómico?**
R: Para tipos primitivos de 32 bits (int, float, boolean, char) y referencias, la escritura es atómica. Para `long` y `double` (64 bits), **no** está garantizado sin `volatile`.

---

## Links útiles

- [Java Concurrency in Practice (Brian Goetz)](https://jcip.net/)
- [Baeldung - Java synchronized](https://www.baeldung.com/java-synchronized)
- [Oracle - Intrinsic Locks](https://docs.oracle.com/javase/tutorial/essential/concurrency/locksync.html)

---

> **Siguiente**: [03 - ExecutorService](./03-executor-service.md)
