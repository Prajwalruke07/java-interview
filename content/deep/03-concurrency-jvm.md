## Threads and their life cycle
### Process and thread
A process is a running program with its own memory. Threads live inside it and **share the heap**, while each has its own stack. Sharing is what makes them fast and also dangerous.

### Creating one
Pass a `Runnable` (or a `Callable` to an executor). Extending `Thread` is possible but mixes the task with the worker.

### States
- NEW: created, not started.
- RUNNABLE: running or ready to run.
- BLOCKED: waiting to enter a synchronized block.
- WAITING: in `wait()`, `join()` or `park()` with no limit.
- TIMED_WAITING: `sleep` or a timed wait.
- TERMINATED: finished.

### Stopping politely
There is no safe force-stop. Call `interrupt()`. Blocking methods throw `InterruptedException`; loops should check `isInterrupted()`. If you catch it and cannot rethrow, restore the flag with `Thread.currentThread().interrupt()`.

### Daemon threads
The JVM exits when only daemon threads remain.

### wait and notify
Call them only while holding the object's monitor, and always wait inside a `while` loop, because wake-ups can be spurious.

## Race conditions and synchronized
### What a race is
The result depends on timing between threads. It needs shared, mutable data and at least one writer without coordination.

### synchronized
Every object has a **monitor**. A synchronized instance method locks `this`; a static one locks the Class object; a block locks the object you name. The lock is reentrant: a thread can take it again.

```java
private final Object lock = new Object();
void add() { synchronized (lock) { count++; } }
```

A private lock object stops outside code from interfering.

### It gives two things
Mutual exclusion and **visibility**: everything written before unlocking is visible to the next thread that locks the same monitor. This is the *happens-before* rule of the Java Memory Model.

### Common mistakes
- Synchronising reads is skipped, so stale values appear.
- Locking different objects for the same data.
- Holding a lock during slow I/O.

### Alternatives
Atomic classes, concurrent collections, immutability, or not sharing at all.

## volatile and atomic classes
### Visibility problem
The compiler and CPU may keep a value in a register or reorder writes, so one thread may never notice another's change.

### volatile
Reads and writes go through main memory semantics and cannot be reordered across it. A write to a volatile happens-before a later read. It suits flags and safely publishing one reference.

It does **not** make `count++` atomic.

### Atomic classes
`AtomicInteger`, `AtomicLong`, `AtomicReference` use **compare-and-swap**: "set the new value only if it is still what I read", retrying otherwise. No thread blocks.

```java
ref.updateAndGet(old -> old + 1);
```

### LongAdder
Under heavy contention it splits the count into cells and sums on demand, much faster than one AtomicLong for statistics.

### ABA problem
CAS can be fooled when a value changes A→B→A. `AtomicStampedReference` adds a version number.

### Double-checked locking
The lazy singleton works only if the field is volatile.

## Locks and deadlock
### java.util.concurrent.locks
`ReentrantLock` offers `tryLock`, timeouts, interruptible acquisition, optional fairness and multiple `Condition`s. You must unlock in `finally`.

`ReadWriteLock` lets many readers or one writer. `StampedLock` adds optimistic reads.

### Deadlock
All four must hold: mutual exclusion, hold and wait, no preemption, circular wait. Break any one:
- Acquire locks in one global order.
- Use `tryLock` with a timeout and back off.
- Hold only one lock at a time.

### Related problems
- **Livelock:** threads keep reacting to each other and make no progress.
- **Starvation:** a thread never gets its turn.

### Finding it
Take a thread dump with `jstack` or `jcmd <pid> Thread.print`; the JVM reports detected monitor deadlocks.

### Coordination tools
`CountDownLatch` (wait for n events, one use), `CyclicBarrier` (threads meet, reusable), `Semaphore` (limit how many at once), `BlockingQueue` (producer and consumer).

## Executors and thread pools
### Why pool
Platform threads are costly to create and each reserves stack memory. A pool reuses a few and queues the rest.

### ThreadPoolExecutor, in order
- Fewer than `corePoolSize` threads: start a new one.
- Otherwise put the task in the queue.
- Queue full and below `maximumPoolSize`: start another.
- Otherwise apply the rejection policy: abort (default), caller runs, discard, discard oldest.

### Factory methods and their risks
`newFixedThreadPool` has an unbounded queue; `newCachedThreadPool` has unlimited threads. In production, build the executor with explicit bounds.

### Sizing
CPU-bound work: about the number of cores. I/O-bound: more, or virtual threads.

### Lifecycle
`shutdown` finishes queued work; `shutdownNow` interrupts. An exception thrown in a `submit`ted task is stored in the Future and is silent unless you call `get`.

### ForkJoinPool
Work-stealing pool for divide-and-conquer; parallel streams use its common pool.

## CompletableFuture
### Beyond Future
`Future.get` blocks. `CompletableFuture` lets you describe what happens next.

- `supplyAsync`, `runAsync` start work.
- `thenApply` transforms, `thenAccept` consumes, `thenRun` ignores the value.
- `thenCompose` chains another async call.
- `thenCombine` merges two; `allOf` and `anyOf` wait for many.
- `exceptionally`, `handle`, `whenComplete` deal with failure.
- `orTimeout`, `completeOnTimeout` (Java 9).

### Which thread runs it
Non-async callbacks run on whichever thread completes the stage. `...Async` methods use the common ForkJoinPool unless you pass an executor. Give blocking calls their own executor, or they starve the shared pool.

### Errors
Exceptions skip later stages until handled; `join` wraps them in `CompletionException`.

### With virtual threads
Plain blocking code is often simpler than long chains now.

## Virtual threads
### The old limit
One request per platform thread meant a few thousand concurrent requests at most, even though the threads mostly waited.

### How virtual threads work
They are Java objects scheduled onto a small set of **carrier** threads. On a blocking call the virtual thread **unmounts**, its stack is saved on the heap, and the carrier runs another.

### Use them for
Many tasks that wait on databases, HTTP or files. They do not make CPU work faster.

### Rules
- One per task; never pool them.
- To limit access to a resource, use a `Semaphore`.
- Be careful with large `ThreadLocal` values; consider scoped values.
- Before Java 24, blocking inside `synchronized` pinned the carrier. Java 24 removed that problem; native calls can still pin.

```java
Thread.startVirtualThread(() -> fetch(url));
```

Spring Boot can enable them with `spring.threads.virtual.enabled=true`.

## Stack and heap
### Stack
One per thread. Each method call pushes a **frame** with local variables, operand stack and return address. Freed automatically on return. Too deep: `StackOverflowError`.

### Heap
Shared by all threads; all objects and arrays live here, managed by the garbage collector. Exhausted: `OutOfMemoryError: Java heap space`.

### Other areas
- **Metaspace:** class metadata, native memory.
- **Code cache:** JIT-compiled code.
- Program counter and native stacks per thread.

### Optimisation worth knowing
**Escape analysis** lets the JIT avoid a heap allocation when an object never leaves a method.

### Settings
`-Xms` and `-Xmx` for heap, `-Xss` for stack size. In containers the JVM reads the memory limit; `-XX:MaxRAMPercentage` is handy.

### Thread safety angle
Local variables are private to a thread; the objects they point to may not be.

## Garbage collection
### Reachability
Starting from **GC roots** (stack variables, static fields, active threads, JNI references), everything reachable is alive. Cycles with no root path are collected.

### Generations
Most objects die young. New ones go to Eden; survivors move between survivor spaces and eventually to the old generation. Young collections are quick and frequent.

### Collectors
- **Serial:** single thread, small heaps.
- **Parallel:** throughput.
- **G1:** region based, pause-time goal, the default.
- **ZGC, Shenandoah:** pauses around a millisecond or less on large heaps.

### Reference types
Strong, soft (cleared under memory pressure), weak (cleared at next GC, used by `WeakHashMap`), phantom (cleanup notification).

### Leaks in Java
Ever-growing static collections, forgotten listeners, unbounded caches, ThreadLocals in pools, inner classes holding outer objects.

### Diagnosing
GC logs (`-Xlog:gc`), heap dump (`jcmd <pid> GC.heap_dump file`), Java Flight Recorder and a memory analyser.

## Class loading
### When
Lazily, at first real use: creating an instance, calling a static method, or touching a non-constant static field.

### Three phases
- **Loading:** read the bytes and create the Class object.
- **Linking:** verify the bytecode, prepare static fields with defaults, resolve references.
- **Initialisation:** run static initialisers, once, thread safely.

That last guarantee gives the neat lazy singleton:

```java
class Config {
    private static class Holder { static final Config INSTANCE = new Config(); }
    static Config get() { return Holder.INSTANCE; }
}
```

### Delegation
A loader asks its parent first, so core classes cannot be replaced by yours. The same class loaded by two loaders counts as two different types, which explains odd ClassCastExceptions in application servers.

### Compile-time constants
They are copied into the caller, so changing one requires recompiling the users.

## File I/O and NIO
### Two APIs
`java.io`: streams of bytes (`InputStream`) and characters (`Reader`). `java.nio`: `Path`, `Files`, channels and buffers, and selectors for handling many connections with few threads.

### Everyday tools
`Files.readString`, `writeString`, `readAllLines`, `lines`, `newBufferedReader`, `copy`, `move`, `walk`, `createDirectories`.

### Buffering
Each unbuffered read can be a system call. A buffer fetches a block once.

### Encoding
Bytes and characters are different. Since Java 18 the default charset is UTF-8, but being explicit is still clearer.

### Large files
`readAllLines` loads everything; `lines` streams lazily and must be closed.

### Design note
The `java.io` classes are the textbook **decorator** pattern: `new BufferedReader(new InputStreamReader(in))`.

## Serialization
### Mechanism
`ObjectOutputStream` writes an object graph to bytes. The class must implement the marker interface `Serializable`, and so must the referenced fields unless marked `transient`. Static fields are not written.

### Versioning
Declare `private static final long serialVersionUID`. Without it the compiler computes one that changes easily.

### Why it is discouraged
Deserializing hostile bytes can execute unexpected code; many serious vulnerabilities came from this. Prefer JSON or Protocol Buffers with explicit types, and if you must, use an `ObjectInputFilter`.

### Details interviewers like
- Constructors of serializable classes are not run when reading (records are the exception: their constructor is used, which is safer).
- `Externalizable` gives full manual control.
- `readResolve` can protect a singleton; an enum singleton needs nothing.

## Annotations and reflection
### Annotations
Metadata attached to code. Built in: `@Override`, `@Deprecated`, `@SuppressWarnings`, `@FunctionalInterface`. Meta-annotations: `@Retention` (SOURCE, CLASS, RUNTIME) and `@Target`.

### Two ways to use them
- At compile time, by annotation processors (Lombok, MapStruct).
- At run time, through reflection (Spring, JPA, JUnit).

### Reflection
`Class` objects let you list fields and methods, create instances and invoke them, even private ones where module rules allow.

```java
Method m = obj.getClass().getDeclaredMethod("secret");
m.setAccessible(true);
m.invoke(obj);
```

### Costs
Slower, no compile-time checking, breaks on renames, and modules restrict deep access. `MethodHandle` is the faster modern tool.

### Dynamic proxies
`Proxy.newProxyInstance` creates an implementation of an interface at run time, the trick behind many framework features.
