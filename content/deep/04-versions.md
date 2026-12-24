## Lambdas and functional interfaces (Java 8)
### The idea
A lambda is a short piece of behaviour you can pass as a value: `(a, b) -> a + b`. It implements a **functional interface**, one with a single abstract method.

### The standard shapes
- `Function<T,R>`: value in, value out.
- `Predicate<T>`: test, true or false.
- `Consumer<T>`: use a value.
- `Supplier<T>`: produce a value.
- `UnaryOperator`, `BinaryOperator`, and `Bi...` forms; `IntFunction` and friends avoid boxing.

### Method references
`Integer::parseInt` (static), `System.out::println` (bound), `String::length` (on the parameter), `ArrayList::new` (constructor).

### Capture
Only effectively final locals. `this` inside a lambda means the enclosing object, unlike in an anonymous class.

### Under the hood
Compiled using `invokedynamic`, not as one class file per lambda.

### Composing
`predicate.negate().and(other)`, `f.andThen(g)`, `Comparator.comparing(...)`.

### Say this in an interview
"Lambdas let me pass behaviour, which makes strategies, callbacks and streams concise."

## Streams (Java 8)
### What a stream is
A pipeline over data, not a data structure. Source → intermediate operations → one terminal operation.

### Laziness
Nothing happens until the terminal step, and elements flow one at a time, so `findFirst` can stop early.

### Operations
- Intermediate: `filter`, `map`, `flatMap`, `distinct`, `sorted`, `limit`, `peek`, `takeWhile`.
- Terminal: `collect`, `reduce`, `toList`, `count`, `anyMatch`, `findFirst`, `forEach`.

### Collectors
```java
Map<String, List<Emp>> byDept = emps.stream().collect(Collectors.groupingBy(Emp::dept));
Map<Boolean, Long> counts = nums.stream().collect(Collectors.partitioningBy(n -> n > 0, Collectors.counting()));
```
`toMap` throws on duplicate keys unless you give a merge function.

### Parallel streams
They split work on the common ForkJoinPool. Worth it only for large, CPU-bound, independent work on easily split sources.

### Rules
No reuse, no changing the source, no side effects in the middle.

## Optional (Java 8)
### Purpose
To make "there may be no result" visible in a method's signature, so callers cannot forget it.

### Creating
`Optional.of(x)` (x not null), `ofNullable(x)`, `empty()`.

### Using
`map`, `flatMap`, `filter`, `orElse`, `orElseGet`, `orElseThrow`, `ifPresent`, `ifPresentOrElse`, `stream`.

```java
String city = find(id).map(User::address).map(Address::city).orElse("unknown");
```

### Good habits
Use it for return values. Avoid it for fields, parameters and collections (return an empty list instead). Never return `null` where an Optional is expected. Calling `get()` without checking brings back the problem it was meant to solve.

### Cost
It is an extra object, so avoid it in very hot inner loops; `OptionalInt` avoids boxing.

## Default methods and Date Time API (Java 8)
### Default methods
An interface method with a body. It lets an API evolve: implementers inherit it and may override.

### java.time
- `LocalDate`, `LocalTime`, `LocalDateTime`: no time zone.
- `Instant`: a point on the UTC timeline, ideal for storage.
- `ZonedDateTime`, `OffsetDateTime`: with zone or offset.
- `Duration` (hours, seconds) and `Period` (years, months, days).
- `DateTimeFormatter`: immutable, safe to share, unlike `SimpleDateFormat`.

### Good practice
Store instants in UTC and convert to the user's zone only for display. Inject a `Clock` so tests can control "now".

```java
Instant now = Instant.now();
ZonedDateTime india = now.atZone(ZoneId.of("Asia/Kolkata"));
```

### Trap
Adding one day across a daylight-saving change is not always 24 hours.

## Modules, List.of and JShell (Java 9)
### The module system
A module groups packages and declares what it `requires` and `exports`. Public classes in unexported packages stay hidden. Benefits: reliable dependencies, real encapsulation, smaller runtimes with `jlink`.

Most applications still run on the classpath, which is allowed; the JDK itself is modular.

### Collection factories
`List.of(1, 2)`, `Set.of`, `Map.of`, `Map.ofEntries`: compact, unmodifiable, no nulls, and `Set.of` rejects duplicates.

### JShell
An interactive prompt for experiments, without a class or main.

### Also in 9
Private interface methods, `Stream.takeWhile` and `dropWhile`, `Optional.ifPresentOrElse`, G1 as default collector, `ProcessHandle`.

## var (Java 10 and 11)
### What it does
The compiler works out the type from the initialiser. The bytecode is identical to writing the type.

### Allowed
Local variables with initialisers, for-loop variables, try-with-resources, lambda parameters (Java 11, useful for annotations).

### Not allowed
Fields, method parameters, return types, `var x = null`, `var x;`, array initialiser shorthand.

### Surprises
`var list = new ArrayList<>();` infers `ArrayList<Object>`. `var x = 1;` is int, not long.

### Style
Use it when the right side makes the type obvious. Keep the explicit type when a reader would have to guess. `var` is not a keyword, so old code using it as a variable name still compiles.

## New String methods and HttpClient (Java 11)
### Strings
`isBlank()`, `strip()`, `stripLeading()`, `stripTrailing()`, `lines()`, `repeat(n)`. `Files.readString` and `writeString` arrived too, and `Predicate.not`.

### HttpClient
Replaces the clumsy `HttpURLConnection`. Immutable, reusable, HTTP/1.1 and HTTP/2, synchronous or asynchronous.

```java
var client = HttpClient.newHttpClient();
var request = HttpRequest.newBuilder(URI.create("https://example.com")).build();
var response = client.send(request, HttpResponse.BodyHandlers.ofString());
```

### Single-file programs
`java Hello.java` compiles in memory and runs.

### Why 11 mattered
The first LTS after 8. Several Java EE modules (JAXB and others) were removed from the JDK, so upgrades needed new dependencies.

## Switch expressions and text blocks (Java 14 and 15)
### Switch expressions
The old statement fell through without `break`. The arrow form runs only its own branch, accepts several labels and produces a value. As an expression it must be **exhaustive**.

```java
int days = switch (month) {
    case FEB -> 28;
    case APR, JUN, SEP, NOV -> 30;
    default -> 31;
};
```

For blocks use `yield value;`.

### Text blocks
Start with `"""` and a new line. Common indentation is removed, based on the closing delimiter. `\` joins lines, `\s` keeps trailing space. Great for JSON and SQL; still use parameters for SQL values.

### Also around here
Helpful NullPointerException messages (Java 14) name exactly what was null.

## Records and pattern matching for instanceof (Java 16)
### Records
A transparent carrier of data: the header declares the components, and you get private final fields, a canonical constructor, accessors (`name()`, not `getName()`), `equals`, `hashCode`, `toString`.

```java
record Range(int lo, int hi) {
    Range { if (lo > hi) throw new IllegalArgumentException(); }  // compact constructor
    int length() { return hi - lo; }
}
```

Records may implement interfaces and have static members, but cannot add instance fields or extend classes. Ideal for DTOs, keys and multiple return values; not for JPA entities.

### Pattern variables
`if (o instanceof String s && !s.isEmpty())` removes the cast. The variable exists only where the test is certainly true.

## Sealed classes (Java 17 LTS)
### The gap they fill
Before, a class was either open to anyone or final. Sealed lets you name exactly which types may extend it.

### Rules
Permitted subclasses must be in the same module (or same package without modules), directly extend the sealed type, and be `final`, `sealed` or `non-sealed`. Records are implicitly final, so they fit naturally.

### The payoff
Sealed types plus records model "one of these shapes" (algebraic data types). A switch over them needs no default, and adding a new variant makes the compiler point at every place to update.

```java
sealed interface Result permits Ok, Fail {}
record Ok(String value) implements Result {}
record Fail(String reason) implements Result {}
```

### Also in 17
Strong encapsulation of JDK internals, and `RandomGenerator`.

## UTF-8 by default and simple web server (Java 18)
### The old bug
`new FileReader("x.txt")` used the operating system's encoding. A file written on Linux could show garbage on Windows.

### Now
Standard APIs default to UTF-8 everywhere. Console output still follows the terminal's encoding.

### jwebserver
`jwebserver -p 8000` serves the current directory over HTTP for local testing. It is deliberately minimal and not for production.

### Also worth knowing
Javadoc gained the `@snippet` tag, and reflection was reimplemented on method handles.

## Pattern matching for switch and record patterns (Java 21)
### Type patterns in switch
Cases can test types and bind a variable. Order matters: a more general pattern before a specific one is a compile error (dominance).

### Guards
`case Integer i when i > 10 ->` adds a condition.

### Record patterns
Deconstruct values, even nested: `case Line(Point(var x1, var y1), Point p2)`.

### null and exhaustiveness
`case null, default ->` handles both. For sealed types the compiler verifies all variants are covered.

### Design effect
Where you once used the visitor pattern or chains of instanceof, a switch over a sealed type is shorter and checked. Use polymorphism when behaviour belongs to the types; use pattern matching when the operation lives outside them.

## Sequenced collections (Java 21 LTS)
### New interfaces
`SequencedCollection` (List, Deque, LinkedHashSet, SortedSet), `SequencedSet`, `SequencedMap` (LinkedHashMap, TreeMap).

### Methods
`getFirst`, `getLast`, `addFirst`, `addLast`, `removeFirst`, `removeLast`, `reversed`. Maps get `firstEntry`, `lastEntry`, `putFirst`, `putLast`, `pollFirstEntry`.

### reversed is a view
It does not copy; changes show through both ways.

### Limits
Sorted collections cannot choose a position, so `addFirst` throws `UnsupportedOperationException`. `getFirst` on an empty collection throws `NoSuchElementException`.

### Also in 21
Virtual threads, generational ZGC, pattern matching for switch: the most important LTS since 8.

## Foreign memory, unnamed variables (Java 22)
### The FFM API
Call native libraries and use memory outside the heap without writing JNI C code. An `Arena` controls the lifetime, a `MemorySegment` is a bounds-checked block, and a `Linker` gets handles to C functions.

Why off-heap: huge buffers, no garbage collection pressure, sharing with native code.

### Unnamed variables
Use `_` for a value you must receive but ignore: an unused catch parameter, a loop counter, or parts of a record pattern (`case Point(var x, _)`).

### Multi-file source launch
`java Main.java` can now find and compile other source files beside it, which is handy for learning and scripts.

## Markdown comments and generational ZGC (Java 23)
### Markdown in Javadoc
Lines starting with `///` are documentation in Markdown: lists, code fences and links written simply, instead of HTML tags.

### ZGC modes
ZGC is a low-pause collector that does marking and compaction concurrently. The **generational** version collects young objects separately, which saves CPU and allows higher allocation rates. It became the default mode in 23, and the non-generational mode was removed in the following release.

### When to choose ZGC
Large heaps and latency-sensitive services, enabled with `-XX:+UseZGC`. It trades some throughput and memory for short pauses.

## Stream gatherers (Java 24)
### Why
The stream API had a fixed set of intermediate operations. Windows, running totals or "distinct by key" were awkward.

### A gatherer has
An optional initialiser (state), an integrator (handles each element and may push results), an optional combiner for parallel use, and a finisher.

### Built-ins
`Gatherers.windowFixed`, `windowSliding`, `fold`, `scan`, `mapConcurrent` (bounded concurrency on virtual threads).

### Also in Java 24
The Class-File API for reading and writing bytecode, ahead-of-time class loading and linking to start faster, virtual threads no longer pinned by `synchronized`, and the Security Manager permanently disabled.

## Scoped values and simpler programs (Java 25 LTS)
### ScopedValue
A value bound for the duration of a call: readable by everything called inside, never changeable there, and gone afterwards. Good for request context such as the current user.

Compared with ThreadLocal: no forgotten `remove()`, no surprise mutation, cheap to share with child threads.

### Easier first programs
A source file may contain just `void main()`, with `IO.println` available. `import module java.base;` imports all a module's exported packages.

### Flexible constructor bodies
Statements such as argument checks may now come before `super(...)`, as long as they do not use the object being built.

### Also
Compact object headers became a product option, and Shenandoah gained a generational mode. 25 is the newest LTS.

## HTTP/3 and faster startup (Java 26)
### HTTP/3
Runs over **QUIC** on UDP instead of TCP. Streams are independent, connection setup is faster and connections survive network changes. You opt in on `HttpClient`.

### Startup
The ahead-of-time cache records loaded classes and objects from a training run and reuses them; in 26 cached objects work with any collector, including ZGC.

### Other changes
G1 throughput improvements, the old Applet API removed, and warnings when reflection is used to change `final` fields, a first step towards making final truly final.

### Release rhythm
26 is a regular release, supported only until the next one.

## Safer and leaner defaults (Java 27)
### What became default
- **Compact object headers:** object headers shrink to 8 bytes, so programs with many small objects use less memory.
- **G1 everywhere:** small environments that used to fall back to Serial now get G1.
- **Post-quantum hybrid key exchange** in TLS 1.3, protecting recorded traffic against future quantum computers.
- **Flight Recorder redaction** of passwords and keys.

### Still preview or incubator
Lazy constants, primitive types in patterns, structured concurrency, PEM encodings, Vector API. Do not rely on them in production.

### How to talk about it
Java 27 is not LTS. Most teams move between LTS releases, currently 17, 21 and 25.

## Which version added what
### A timeline to memorise
- **8 (2014, LTS):** lambdas, streams, Optional, java.time, default methods.
- **9:** modules, JShell, List.of.
- **10, 11 (LTS):** var, HttpClient, single-file run.
- **14 to 16:** switch expressions, text blocks, records, pattern instanceof.
- **17 (LTS):** sealed classes.
- **21 (LTS):** virtual threads, record patterns, switch patterns, sequenced collections.
- **22 to 24:** FFM API, `_`, gatherers, no more pinning on synchronized.
- **25 (LTS):** scoped values, compact source files.
- **26, 27:** HTTP/3, compact headers by default.

### Release model
A feature release every March and September. LTS every two years since 17. Preview features need `--enable-preview` at compile and run time.

### How to answer "what is new in Java?"
Name three or four features and say what problem each solves, rather than listing everything.
