## The collections family
### The big picture
The framework gives ready-made data structures behind common interfaces, so your code depends on behaviour, not on one implementation.

- `Iterable` → `Collection` → `List`, `Set`, `Queue` (with `Deque`).
- `Map` stands apart: `HashMap`, `LinkedHashMap`, `TreeMap`, `ConcurrentHashMap`, `EnumMap`.

### Choosing
- Need order and index access: `ArrayList`.
- Need uniqueness: `HashSet`; sorted: `TreeSet`; insertion order: `LinkedHashSet`.
- Stack or queue: `ArrayDeque` (prefer it to `Stack` and `LinkedList`).
- Always smallest first: `PriorityQueue`.
- Lookup by key: `HashMap`.

### Unmodifiable factories
`List.of`, `Set.of`, `Map.of` reject nulls and changes. `Arrays.asList` is fixed-size but writes through to the array.

### Utility classes
`Collections` offers sort, reverse, shuffle, `synchronizedList`, `unmodifiableList`. `Arrays` does the same job for arrays.

### Program to the interface
Write `List<String> names = new ArrayList<>();` so you can change the implementation in one place.

## ArrayList and LinkedList
### Inside ArrayList
A plain array plus a size. The default capacity of 10 is allocated on first add. When full, a new array about 1.5 times bigger is created and elements are copied.

- get/set by index: O(1).
- add at end: amortised O(1).
- add or remove in the middle: O(n) because elements shift.

### Inside LinkedList
A doubly linked list of nodes, each holding previous, item and next. Adding or removing at either end is O(1); reaching index i needs walking, O(n). Inserting in the middle is O(1) only if you already hold an iterator there.

### Why ArrayList usually wins
Array elements sit side by side, so the CPU cache loads many at once. Linked nodes are scattered and each carries extra memory.

### Tips
Pre-size when you know the count. For queue or stack use `ArrayDeque`. Removing while looping with index skips elements; use `removeIf`.

### Say this in an interview
"ArrayList by default; ArrayDeque for ends; LinkedList is rarely the right choice in practice."

## HashMap internals
### Structure
An array (the table) of bins. Its length is always a power of two, default 16, created lazily.

### put, step by step
- Compute `h = key.hashCode()`, then spread the high bits with `h ^ (h >>> 16)`.
- Index is `(n - 1) & h`.
- Empty bin: place the node.
- Otherwise compare hash, then `equals`. Match: replace the value. No match: append to the chain.

### Treeification
When a chain reaches 8 entries **and** the table has at least 64 slots, it becomes a red-black tree, so the worst case drops from O(n) to O(log n). It returns to a list when the bin shrinks to about 6.

### Resizing
When size exceeds capacity × load factor (0.75), the table doubles. Each entry either stays at its index or moves by the old capacity, decided by one bit of the hash.

### Thread safety
None. Concurrent writes can lose entries (and, in very old versions, loop forever). Use `ConcurrentHashMap`.

### Good keys
Immutable, with consistent `equals` and `hashCode`: strings, wrappers, records.

### Costs
Average O(1) get and put. Iteration costs capacity plus size, so do not oversize wildly. To hold n items without resizing use `HashMap.newHashMap(n)` (Java 19+).

## HashSet, LinkedHashMap and TreeMap
### HashSet
Internally a `HashMap` whose values are a dummy object. `add` returns false for a duplicate. All HashMap rules about `equals` and `hashCode` apply.

### LinkedHashMap
A HashMap whose entries are also linked in a list, so iteration follows insertion order. With the constructor flag `accessOrder = true`, every read moves the entry to the end, which gives an LRU cache:

```java
var lru = new LinkedHashMap<Integer, Integer>(16, 0.75f, true) {
    protected boolean removeEldestEntry(Map.Entry<Integer, Integer> e) { return size() > 100; }
};
```

### TreeMap
A red-black tree sorted by the keys' natural order or a `Comparator`. get, put and remove are O(log n). Navigation methods: `floorKey`, `ceilingKey`, `headMap`, `tailMap`, `firstKey`.

### Subtle point
TreeMap decides equality with `compareTo`, not `equals`. If they disagree, the set behaves oddly; `BigDecimal` "1.0" and "1.00" are a famous example.

### Nulls
HashMap allows one null key; TreeMap with natural order does not.

## ConcurrentHashMap
### Why not synchronize a HashMap
`Collections.synchronizedMap` puts one lock around everything, so all threads queue.

### How it works (Java 8 and later)
- Empty bin: insert with a lock-free CAS.
- Occupied bin: `synchronized` on that bin's first node only.
- Reads use volatile access and do not lock.
- Resizing is shared: other threads help move bins.
- The size is kept in several counters to avoid contention, so `size()` is an estimate under writes.

(The older design used 16 segments; mention it only as history.)

### Atomic compound operations
`putIfAbsent`, `computeIfAbsent`, `compute`, `merge`. Keep the function short and never modify the same map inside it.

```java
cache.computeIfAbsent(id, this::load);
```

### Iteration
Weakly consistent: it never throws ConcurrentModificationException and may or may not show recent changes.

### No nulls
A null return would be ambiguous: missing, or mapped to null?

## Iterators and fail-fast
### Iterator
`hasNext`, `next`, `remove`. The for-each loop is shorthand for using one. `ListIterator` can also move backwards, set and add.

### Fail-fast
Collections keep a modification counter (`modCount`). The iterator remembers it; if the collection changes by another route, the next step throws `ConcurrentModificationException`. It can happen with a single thread:

```java
for (String s : list) if (s.isEmpty()) list.remove(s);   // wrong
list.removeIf(String::isEmpty);                          // right
```

### Fail-safe or weakly consistent
`CopyOnWriteArrayList` iterates over a snapshot: great when reads vastly outnumber writes, expensive otherwise. `ConcurrentHashMap` iterators are weakly consistent.

### Not a guarantee
Detection is best effort, so never write logic that depends on catching the exception.

## Comparable and Comparator
### Comparable
The type itself defines its **natural order** with `compareTo(other)`: negative, zero, positive. `String`, `Integer` and `LocalDate` do this.

### Comparator
A separate object with `compare(a, b)`, so you can have many orders without changing the class.

```java
Comparator<Kid> order = Comparator.comparing(Kid::name)
    .thenComparingInt(Kid::age)
    .reversed();
```

Note that `reversed()` flips the whole chain so far.

### Contract
The order must be antisymmetric and transitive, or sorting can throw "Comparison method violates its general contract". Keep it consistent with `equals` when used in sorted sets.

### Nulls
`Comparator.nullsFirst(Comparator.naturalOrder())`.

### Sorting facts
Object sorting uses TimSort: stable, O(n log n). Primitive sorting uses a dual-pivot quicksort, which need not be stable.

## PriorityQueue
### Structure
A binary heap stored in an array. The parent of index i is (i−1)/2; children are 2i+1 and 2i+2. The only rule is that a parent is not larger than its children.

### Operations
- `offer`: add at the end and sift up, O(log n).
- `poll`: take the root, move the last to the top and sift down, O(log n).
- `peek`: O(1).
- `remove(object)`: O(n) to find it.

### Uses
Top K items, merging sorted lists, task scheduling, Dijkstra's shortest path, running median with two heaps.

### Top K trick
For the k largest, keep a **min** heap of size k and drop the smallest whenever it grows: O(n log k) time and O(k) space.

### Limits
No nulls, not thread safe (use `PriorityBlockingQueue`), no order among equal priorities, and changing an item's priority while inside does not reorder it.

## Generics and type erasure
### Purpose
Type safety at compile time and no casts: `List<String>` cannot accept an Integer.

### Generic classes and methods
```java
class Box<T> { private T value; }
static <T extends Comparable<? super T>> T max(List<? extends T> items) { ... }
```

### Invariance and wildcards
`List<Integer>` is **not** a `List<Number>`. Otherwise you could add a Double to it.

- `? extends T`: you can read T, you cannot add. (Producer)
- `? super T`: you can add T, reads give Object. (Consumer)

### Erasure
After compiling, `T` becomes its bound (usually Object) and casts are inserted. Bridge methods keep overriding working. Therefore you cannot write `new T()`, `new T[10]`, `instanceof List<String>`, use primitives as type arguments, or overload on `List<String>` versus `List<Integer>`.

### Raw types
`List` without a type exists for old code. It disables checks and can cause a ClassCastException far from the real mistake.

## Checked and unchecked exceptions
### Hierarchy
`Throwable` splits into `Error` (serious JVM problems, do not normally catch) and `Exception`. `RuntimeException` and its subclasses are **unchecked**; every other exception is **checked**.

### When to use which
- Checked: the caller can reasonably recover, such as a missing file or a failed payment.
- Unchecked: programming mistakes such as bad arguments or null.

Many modern frameworks, including Spring, favour unchecked exceptions to avoid clutter.

### Good practice
- Catch the most specific type, and only where you can act.
- Never leave a catch block empty.
- Keep the cause: `throw new ServiceException("saving failed", e);`
- Do not use exceptions for normal control flow; building the stack trace costs time.
- Multi-catch: `catch (IOException | SQLException e)`.

### Custom exceptions
Extend `Exception` or `RuntimeException`, name them for the problem, and provide message and cause constructors.

### Overriding
A child method may not throw broader checked exceptions than its parent declares.

## try, finally and try-with-resources
### Flow
If the try block throws, the first matching catch runs, then finally. If nothing matches, finally runs and the exception travels up.

### finally
Runs even after `return`. It does not run if the JVM exits or the thread is killed with the process. Avoid `return` or `throw` inside it: they silently discard the original exception.

### try-with-resources (Java 7)
Any `AutoCloseable` declared in the parentheses is closed automatically, in reverse order, before catch and finally run.

### Suppressed exceptions
If the body throws and `close()` also throws, the body's exception wins and the close failure is attached as **suppressed** (`getSuppressed()`). With hand-written finally blocks the original would have been lost.

```java
try (var in = Files.newBufferedReader(path)) {
    return in.readLine();
}
```

### final, finally, finalize
final restricts change; finally is cleanup code; finalize is a deprecated method the collector once called. A favourite trick question.
