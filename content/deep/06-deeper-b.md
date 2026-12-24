## The collections family
### Cost table to remember
- ArrayList: get O(1), search O(n).
- HashSet and HashMap: average O(1).
- TreeSet and TreeMap: O(log n).
- ArrayDeque: O(1) at both ends.
- PriorityQueue: O(log n) add and remove, O(1) peek.

### Follow-up questions
- **Array or ArrayList?** Arrays are fixed size, can hold primitives and are covariant; lists grow and are type safe.
- **Why is EnumMap special?** It is backed by an array indexed by the enum ordinal, very fast and ordered.
- **How do you make a collection thread safe?** Prefer concurrent classes to synchronized wrappers.

## ArrayList and LinkedList
### Worked example
```java
var list = new ArrayList<Integer>(1_000_000);  // no resizing
list.ensureCapacity(2_000_000);
list.trimToSize();                              // give back spare room
```

### Follow-up questions
- **What does `subList` return?** A view; changing the original structurally breaks it.
- **How to remove while iterating?** `iterator.remove()` or `removeIf`.
- **Is ArrayList synchronized?** No. `Vector` is, but it is legacy.

## HashSet, LinkedHashMap and TreeMap
### Worked example
```java
var prices = new TreeMap<Integer, String>();
prices.put(10, "pen"); prices.put(50, "book");
prices.floorEntry(30);   // 10=pen: largest key not above 30
```

### Follow-up questions
- **Which keeps order of first insertion on re-put?** LinkedHashMap keeps the original position (unless access ordered).
- **Range queries?** `subMap(from, true, to, false)`.
- **Why can a TreeSet refuse a "different" object?** compareTo returned 0.

## ConcurrentHashMap
### Word counting, thread safe
```java
var counts = new ConcurrentHashMap<String, LongAdder>();
counts.computeIfAbsent(word, w -> new LongAdder()).increment();
```

### Follow-up questions
- **ConcurrentHashMap or Hashtable?** Hashtable locks everything and is legacy.
- **Can a thread-safe map make my code thread safe?** Only single operations; a sequence of calls still needs an atomic method.
- **What happens during resize?** Readers continue; moved bins are marked so lookups follow to the new table.

## Iterators and fail-fast
### Writing your own
```java
class Count implements Iterable<Integer> {
    public Iterator<Integer> iterator() {
        return new Iterator<>() {
            int i = 0;
            public boolean hasNext() { return i < 3; }
            public Integer next() { if (!hasNext()) throw new NoSuchElementException(); return i++; }
        };
    }
}
```
Now it works in a for-each loop.

### Follow-up questions
- **Iterator versus Enumeration?** Enumeration is the old form without remove.
- **What is a Spliterator?** A splittable iterator used by parallel streams.

## Comparable and Comparator
### Sorting by several keys
```java
emps.sort(Comparator.comparing(Emp::dept)
    .thenComparing(Emp::salary, Comparator.reverseOrder()));
```

### Follow-up questions
- **What is a stable sort and why care?** Equal items keep their order, so you can sort by one key then another.
- **Sorting a Map by value?** Sort its entry set with `Map.Entry.comparingByValue()`.
- **Can you sort an immutable list?** No; use `stream().sorted().toList()`.

## PriorityQueue
### K largest example
```java
var heap = new PriorityQueue<Integer>();
for (int n : nums) {
    heap.offer(n);
    if (heap.size() > k) heap.poll();
}
// heap.peek() is the k-th largest
```

### Follow-up questions
- **How fast is building from a collection?** The collection constructor heapifies in O(n).
- **How do you keep equal priorities in arrival order?** Add a sequence number as a tie-breaker.

## Generics and type erasure
### PECS in one method
```java
static <T> void copy(List<? extends T> source, List<? super T> target) {
    for (T item : source) target.add(item);
}
```

### Follow-up questions
- **Why are arrays covariant but generics not?** Arrays check types at run time (`ArrayStoreException`); generics cannot after erasure.
- **What is a bounded type?** `<T extends Number>` lets you call Number methods.
- **What does `<?>` mean?** Some unknown type: you can read Objects and add only null.

## Checked and unchecked exceptions
### Wrapping at a boundary
```java
try {
    return Files.readString(path);
} catch (IOException e) {
    throw new UncheckedIOException("cannot read " + path, e);
}
```

### Follow-up questions
- **Is it ever right to catch Error?** Very rarely, at the top of a framework, to log.
- **Why do lambdas and checked exceptions clash?** Standard functional interfaces do not declare them.
- **What is exception chaining?** Keeping the original as the cause.

## try, finally and try-with-resources
### Puzzle
```java
static int f() {
    int x = 1;
    try { return x; }
    finally { x = 2; }
}
```
Returns 1: the value was saved before finally ran.

### Follow-up questions
- **Can you have try without catch?** Yes, with finally or resources.
- **What if close throws and the body does not?** That exception propagates.
- **Can an existing variable be used as a resource?** Yes if it is effectively final (Java 9).

## Threads and their life cycle
### Returning a result
```java
try (var pool = Executors.newSingleThreadExecutor()) {
    Future<Integer> f = pool.submit(() -> 42);
    System.out.println(f.get(1, TimeUnit.SECONDS));
}
```

### Follow-up questions
- **Runnable or Callable?** Callable returns a value and may throw checked exceptions.
- **What does join do?** Waits for another thread to finish.
- **What does yield do?** A hint to the scheduler; never rely on it.
- **What is context switching?** Saving one thread's state and loading another's, which has a cost.

## Race conditions and synchronized
### Check-then-act, the other common race
```java
if (!map.containsKey(k)) map.put(k, create());  // two threads can both pass
map.computeIfAbsent(k, key -> create());         // atomic on ConcurrentHashMap
```

### Follow-up questions
- **What does reentrant mean?** A thread holding a lock can acquire it again.
- **Do two synchronized methods of one object run together?** No, they share the monitor. A non-synchronized method can.
- **What is thread confinement?** Keeping data used by only one thread.

## volatile and atomic classes
### Safe lazy singleton
```java
private static volatile Config instance;
static Config get() {
    Config local = instance;
    if (local == null) {
        synchronized (Config.class) {
            if (instance == null) instance = new Config();
            local = instance;
        }
    }
    return local;
}
```

### Follow-up questions
- **Why volatile there?** Without it another thread might see a half-constructed object.
- **Are long and double writes atomic?** Not guaranteed unless volatile.
- **Lock-free or wait-free?** Lock-free: the system progresses. Wait-free: every thread progresses in bounded steps.

## Locks and deadlock
### Ordered locking
```java
Account first = a.id() < b.id() ? a : b;
Account second = first == a ? b : a;
synchronized (first) {
    synchronized (second) { transfer(a, b); }
}
```

### Follow-up questions
- **What is a fair lock?** Longest waiter goes first; fairer but slower.
- **What is a Condition?** Like wait and notify, but several waiting sets per lock.
- **Can a database deadlock too?** Yes; it detects and aborts one transaction, which you retry.

## Executors and thread pools
### A bounded pool
```java
var pool = new ThreadPoolExecutor(4, 8, 60, TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(100),
        new ThreadPoolExecutor.CallerRunsPolicy());
```
CallerRuns slows the producer down when the system is full (back pressure).

### Follow-up questions
- **execute or submit?** execute reports an exception to the thread's handler; submit hides it in the Future.
- **What is a scheduled executor for?** Delayed and periodic tasks, replacing Timer.

## CompletableFuture
### Calling two services at once
```java
var user = CompletableFuture.supplyAsync(() -> users.get(id), io);
var orders = CompletableFuture.supplyAsync(() -> shop.orders(id), io);
var page = user.thenCombine(orders, Page::new).orTimeout(2, TimeUnit.SECONDS).join();
```
Total time is the slower call, not the sum.

### Follow-up questions
- **How do you get all results from allOf?** It returns Void, so join each future afterwards.
- **Does cancel stop the running code?** No, it only completes the future as cancelled.

## Virtual threads
### Limiting load on a database
```java
var permits = new Semaphore(10);
permits.acquire();
try { query(); } finally { permits.release(); }
```

### Follow-up questions
- **Do virtual threads replace reactive programming?** For most request handling, yes: simple blocking code with similar scalability. Reactive still helps with streaming and back pressure.
- **Are they pre-empted like OS threads?** The scheduler switches mainly at blocking points, so long CPU loops can hog a carrier.
