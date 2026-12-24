# Concurrency

## Threads and their life cycle
~ A thread is a helper who can do a job while you do another.
* States: NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED.
* start() makes a new thread; calling run() directly does not.
@flow NEW | RUNNABLE | WAITING | TERMINATED
> The helper is hired but not started. :: *NEW: helper
> start() sends them to work. :: NEW: ; *RUNNABLE: helper
> They wait for something. :: RUNNABLE: ; *WAITING: helper
> Woken up, they work again. :: WAITING: ; *RUNNABLE: helper
> The job is done. :: RUNNABLE: ; *TERMINATED: helper
```java run
public class Main {
    public static void main(String[] args) throws InterruptedException {
        Thread t = new Thread(() -> System.out.println("working"));
        System.out.println(t.getState()); // NEW
        t.start();
        t.join();                          // wait for it
        System.out.println(t.getState()); // TERMINATED
    }
}
```
Q: sleep or wait?
A: sleep pauses and keeps any locks; wait releases the object's monitor and must be called while holding it.
! start() for a new worker, run() is just a call.

## Race conditions and synchronized
~ Two children write on one scoreboard at once and one point vanishes.
* count++ is read, add, write: three steps.
* synchronized lets one thread at a time into the critical section.
@boxes Thread A | Thread B | count
> count is 0. :: *count: 0
> A reads 0 and B also reads 0. :: *Thread A: read 0 ; *Thread B: read 0
> Both write 1; one update is lost. :: Thread A: write 1 ; Thread B: write 1 ; *count: 1
> With a lock A goes first while B waits. :: *Thread A: has lock ; *Thread B: waiting ; count: 1
> Then B adds safely. :: Thread A: done ; *Thread B: has lock ; *count: 2
```java run
public class Main {
    static int count;
    static synchronized void add() { count++; }   // one at a time
    public static void main(String[] args) throws InterruptedException {
        Thread[] ts = new Thread[4];
        for (int i = 0; i < 4; i++) (ts[i] = new Thread(() -> { for (int j = 0; j < 1000; j++) add(); })).start();
        for (Thread t : ts) t.join();
        System.out.println(count); // 4000
    }
}
```
Q: What does a static synchronized method lock?
A: The Class object.
! Shared and changing needs protection.

## volatile and atomic classes
~ volatile is a public noticeboard; everyone reads the newest note, not their own copy.
* volatile gives visibility and ordering, not atomic compound updates.
* AtomicInteger uses compare-and-swap to update without locks.
@boxes Writer | Main memory | Reader
> The writer sets stop to true. :: *Writer: stop = true
> volatile pushes it where everyone can see. :: *Main memory: stop = true
> The reader sees it and stops. :: *Reader: stops
```java run
import java.util.concurrent.atomic.AtomicInteger;
public class Main {
    static volatile boolean stop;
    public static void main(String[] args) throws InterruptedException {
        AtomicInteger hits = new AtomicInteger();
        Thread t = new Thread(() -> { while (!stop) hits.incrementAndGet(); });
        t.start();
        Thread.sleep(10);
        stop = true;
        t.join();
        System.out.println("stopped after " + (hits.get() >= 0));
    }
}
```
Q: Is volatile count++ safe?
A: No. Use AtomicInteger or a lock.
! volatile sees, atomic changes.

## Locks and deadlock
~ Each child holds one crayon and waits forever for the other's.
* Deadlock needs: mutual exclusion, hold and wait, no preemption, circular wait.
* Break the circle by locking in a fixed order, or use tryLock with a timeout.
@boxes Thread A | Thread B | Red lock | Blue lock
> A takes red. :: *Thread A: red ; *Red lock: held by A
> B takes blue. :: *Thread B: blue ; *Blue lock: held by B
> Each wants the other. Nobody moves. :: *Thread A: red, wants blue ; *Thread B: blue, wants red
> Rule: everyone takes red first. B waits and A finishes. :: *Thread A: red, blue ; *Thread B: waits for red ; Blue lock: held by A
```java run
import java.util.concurrent.locks.ReentrantLock;
public class Main {
    public static void main(String[] args) {
        ReentrantLock lock = new ReentrantLock();
        if (lock.tryLock()) {
            try { System.out.println("got it"); }
            finally { lock.unlock(); }   // always unlock in finally
        }
    }
}
```
Q: ReentrantLock or synchronized?
A: ReentrantLock adds tryLock, timeouts, interruptible locking and several conditions; synchronized is simpler.
! Same order, no deadlock.

## Executors and thread pools
~ A few delivery riders take orders from one queue instead of hiring a rider per pizza.
* ExecutorService reuses threads.
* ThreadPoolExecutor: core size, max size, queue, rejection policy.
* shutdown, or use try-with-resources since Java 19.
@flow Orders | Queue | Riders
> Four orders arrive. :: *Orders: 1, 2, 3, 4
> They wait in the queue. :: Orders: ; *Queue: 1, 2, 3, 4
> Two riders take two. :: Queue: 3, 4 ; *Riders: 1, 2
> As riders finish, they take the next. :: Queue: ; *Riders: 3, 4
```java run
import java.util.concurrent.*;
public class Main {
    public static void main(String[] args) throws Exception {
        try (ExecutorService pool = Executors.newFixedThreadPool(2)) {
            Future<Integer> f = pool.submit(() -> 6 * 7);
            System.out.println(f.get()); // waits for the result
        }
    }
}
```
Q: Risk of newFixedThreadPool?
A: Its queue is unbounded, so overload can fill memory. Use a bounded ThreadPoolExecutor.
! Reuse riders, bound the queue.

## CompletableFuture
~ Order food, and say what to do when it arrives, without standing at the door.
* Chain work with thenApply, thenCompose and thenCombine.
* Handle errors with exceptionally or handle.
@flow Fetch price | Add tax | Print
> Start fetching in the background. :: *Fetch price: 100
> When it arrives, add tax. :: Fetch price: ; *Add tax: 118
> Then print. :: Add tax: ; *Print: 118
```java run
import java.util.concurrent.CompletableFuture;
public class Main {
    public static void main(String[] args) {
        CompletableFuture.supplyAsync(() -> 100)
            .thenApply(p -> p + 18)
            .thenCombine(CompletableFuture.supplyAsync(() -> 2), Integer::sum)
            .exceptionally(e -> -1)
            .thenAccept(System.out::println)
            .join();
    }
}
```
Q: thenApply or thenCompose?
A: thenApply maps a value; thenCompose flattens when the function returns another future.
! Say what comes next, do not wait.

## Virtual threads
~ Thousands of light helpers share a few real chairs; a waiting helper gives up the chair.
* Final in Java 21. Cheap threads scheduled by the JVM on carrier threads.
* Great for blocking I/O, no benefit for pure CPU work.
* Do not pool them; make one per task. From Java 24, synchronized no longer pins them.
@boxes Virtual threads | Carrier threads | Waiting on network
> Three tasks, two real threads. :: *Virtual threads: V1, V2, V3 ; *Carrier threads: C1, C2
> V1 and V2 get mounted. :: Virtual threads: V3 ; *Carrier threads: C1 runs V1, C2 runs V2
> V1 waits for the network and steps off. :: *Waiting on network: V1 ; Carrier threads: C1 free, C2 runs V2
> V3 uses the free carrier. :: Virtual threads: ; *Carrier threads: C1 runs V3, C2 runs V2
```java run
import java.util.concurrent.Executors;
import java.util.stream.IntStream;
public class Main {
    public static void main(String[] args) {
        try (var ex = Executors.newVirtualThreadPerTaskExecutor()) {
            IntStream.range(0, 10_000).forEach(i -> ex.submit(() -> { Thread.sleep(10); return i; }));
        }
        System.out.println("10,000 tasks done");
    }
}
```
Q: Do virtual threads make code faster?
A: They raise throughput for waiting-heavy work; a single task is not faster.
! Cheap to create, so never pool.

# JVM and memory

## Stack and heap
~ The stack is your desk for today's sum; the heap is the big toy room.
* Each thread has its own stack of frames with local variables.
* Objects live in the shared heap.
* Deep recursion gives StackOverflowError; too many live objects give OutOfMemoryError.
@boxes Stack | Heap
> main starts. :: *Stack: main()
> main calls make(). :: *Stack: main(), make()
> make creates an object in the heap. :: *Heap: Car
> make returns; its frame is popped, the object stays. :: *Stack: main() ; Heap: Car
```java run
public class Main {
    static int down(int n) { return n == 0 ? 0 : down(n - 1); }
    public static void main(String[] args) {
        try { down(100_000_000); }
        catch (StackOverflowError e) { System.out.println("stack full"); }
    }
}
```
Q: Where are static variables?
A: With their class in the heap; class metadata lives in Metaspace, outside the heap.
! Frames on the stack, objects in the heap.

## Garbage collection
~ A cleaner throws away toys that nobody is holding any more.
* Reachable from GC roots means alive.
* Generational idea: most objects die young, so clean the young area often.
* G1 is the general default; ZGC and Shenandoah aim at very short pauses.
@boxes Roots | Young | Old | Bin
> New objects are born young. :: *Roots: a ; *Young: A, B, C
> Nobody holds B or C. :: *Young: A, B, C
> Minor collection bins them. :: Young: A ; *Bin: B, C
> A keeps surviving and moves to old. :: Young: ; *Old: A
```java run
public class Main {
    public static void main(String[] args) {
        byte[] big = new byte[1_000_000];
        big = null;        // now unreachable, may be collected
        System.gc();       // only a hint
        System.out.println("asked politely");
    }
}
```
Q: Can Java leak memory?
A: Yes, when objects stay reachable by mistake, such as an ever growing static map or unremoved listeners.
! Reachable stays, unreachable goes.

## Class loading
~ The librarian asks the senior librarian first before fetching a book.
* Loaders: bootstrap, platform, application, with parent delegation.
* Phases: loading, linking (verify, prepare, resolve), initialisation.
@flow Application | Platform | Bootstrap
> Who has class String? Ask the application loader. :: *Application: String?
> It asks its parent. :: Application: ; *Platform: String?
> Which asks the top. :: Platform: ; *Bootstrap: String?
> Bootstrap has it, so nobody can fake String. :: *Bootstrap: found
```java run
public class Main {
    public static void main(String[] args) {
        System.out.println(String.class.getClassLoader());      // null means bootstrap
        System.out.println(Main.class.getClassLoader() != null); // our own loader
    }
}
```
Q: ClassNotFoundException or NoClassDefFoundError?
A: The first is a failed load by name; the second means a class present at compile time could not be loaded or initialised when needed.
! Parents first.

# Input, output and more

## File I/O and NIO
~ Read a book page by page, not by swallowing it whole.
* java.io is stream based; java.nio.file has Path and Files.
* Buffer large reads and writes.
@flow Disk | Buffer | Program
> A file sits on disk. :: *Disk: line 1, line 2, line 3
> Read a chunk into the buffer. :: Disk: line 3 ; *Buffer: line 1, line 2
> The program takes lines from memory. :: Buffer: ; *Program: line 1, line 2
```java run
import java.nio.file.*;
public class Main {
    public static void main(String[] args) throws Exception {
        Path p = Files.createTempFile("note", ".txt");
        Files.writeString(p, "one\ntwo\n");
        try (var lines = Files.lines(p)) { lines.forEach(System.out::println); }
        Files.delete(p);
    }
}
```
Q: Why close Files.lines?
A: The stream holds an open file handle.
! Stream big files, do not load them all.

## Serialization
~ Freeze a toy into a box, post it, and rebuild it at the other end.
* Serializable marks a class; transient fields are skipped.
* Never deserialize untrusted data with Java serialization.
@flow Object | Bytes | Object again
> We have a user object. :: *Object: name, password
> transient leaves the password out. :: Object: ; *Bytes: name
> Rebuilt, the password is empty. :: Bytes: ; *Object again: name, null
```java run
import java.io.*;
public class Main {
    record User(String name) implements Serializable {}
    public static void main(String[] args) throws Exception {
        var out = new ByteArrayOutputStream();
        try (var o = new ObjectOutputStream(out)) { o.writeObject(new User("Asha")); }
        try (var in = new ObjectInputStream(new ByteArrayInputStream(out.toByteArray()))) {
            System.out.println(in.readObject());
        }
    }
}
```
Q: What is serialVersionUID?
A: A version number checked while reading; a mismatch throws InvalidClassException.
! Send data as JSON where you can.

## Annotations and reflection
~ Sticky notes on your toys, and a mirror that lets the program read them.
* Annotations are metadata; RUNTIME retention makes them visible to reflection.
* Frameworks such as Spring use reflection to find and wire classes.
@flow Class | Sticky note | Framework
> You write a class. :: *Class: OrderService
> Stick a note on it. :: *Sticky note: @Service
> The framework reads the note. :: *Framework: found OrderService
> And creates the object for you. :: *Framework: new OrderService
```java run
import java.lang.annotation.*;
public class Main {
    @Retention(RetentionPolicy.RUNTIME) @interface Note { String value(); }
    @Note("handle with care") static class Vase {}
    public static void main(String[] args) {
        System.out.println(Vase.class.getAnnotation(Note.class).value());
    }
}
```
Q: Downside of reflection?
A: Slower, loses compile-time checks and can break encapsulation.
! Labels now, read later.
