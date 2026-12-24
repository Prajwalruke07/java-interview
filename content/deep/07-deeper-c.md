## Stack and heap
### Reading a stack trace
The top line is where the problem happened; lines below show who called it. The last `Caused by` is usually the real reason.

### Follow-up questions
- **Which is faster to allocate?** The stack just moves a pointer. Heap allocation is also very cheap thanks to per-thread buffers (TLABs), but costs collection later.
- **Where do string literals live?** In the heap's string pool.
- **What is OutOfMemoryError: Metaspace?** Too many classes loaded, often a class loader leak.

## Garbage collection
### A leak to recognise
```java
static final Map<String, Session> SESSIONS = new HashMap<>(); // never removed
```
Every entry stays reachable for ever. Use an eviction policy or a proper cache.

### Follow-up questions
- **What is stop-the-world?** All application threads pause while the collector does certain work.
- **What is promotion?** Moving a survivor to the old generation.
- **How does G1 choose what to collect?** It splits the heap into regions and collects those with most garbage first.
- **Should you call System.gc?** Almost never.

## Class loading
### Follow-up questions
- **What does Class.forName do?** Loads and, by default, initialises the class; `loader.loadClass` does not initialise.
- **When is a static block run?** Once, at first active use.
- **Why do application servers use many class loaders?** To isolate applications and allow redeploying them.
- **What is the context class loader?** A per-thread loader that lets framework code find application classes.

## File I/O and NIO
### Copy a file properly
```java
try (var in = Files.newInputStream(source); var out = Files.newOutputStream(target)) {
    in.transferTo(out);
}
```
Or simply `Files.copy(source, target)`.

### Follow-up questions
- **Stream or Reader?** Bytes for images and archives, characters for text.
- **What is a memory-mapped file?** The file appears as memory, fast for large random access.
- **Blocking and non-blocking I/O?** NIO selectors let one thread watch many connections; virtual threads make blocking code scale too.

## Serialization
### Protecting secrets and versions
```java
class User implements Serializable {
    private static final long serialVersionUID = 1L;
    String name;
    transient String password;   // never written
}
```

### Follow-up questions
- **What happens if the parent is not serializable?** It needs a no-argument constructor, and its fields are not saved.
- **Can you serialize a lambda or a thread?** Threads no; lambdas only with a special cast and it is fragile.

## Annotations and reflection
### Writing a tiny framework
```java
for (Method m : service.getClass().getDeclaredMethods()) {
    if (m.isAnnotationPresent(Job.class)) m.invoke(service);
}
```
That is the heart of how test runners find tests.

### Follow-up questions
- **What does @Retention(SOURCE) do?** The annotation is discarded by the compiler.
- **Are annotations inherited?** Only class annotations marked `@Inherited`.
- **Why can Spring not intercept private methods?** Proxies work by overriding or implementing methods.

## Lambdas and functional interfaces (Java 8)
### Your own functional interface
```java
@FunctionalInterface
interface Discount { long apply(long price); }
Discount festive = p -> p * 90 / 100;
```

### Follow-up questions
- **Can a functional interface have default methods?** Yes, any number.
- **Why must captured variables be effectively final?** The lambda copies the value; changes would not be shared.
- **Is Comparator functional?** Yes, although it also declares equals, which every object already has.

## Streams (Java 8)
### Practical queries
```java
var top = emps.stream()
    .filter(e -> e.salary() > 50_000)
    .sorted(Comparator.comparing(Emp::salary).reversed())
    .limit(3).map(Emp::name).toList();

var total = emps.stream().mapToLong(Emp::salary).sum();
```

### Follow-up questions
- **map or flatMap?** One-to-one versus one-to-many flattened.
- **Is Stream.toList mutable?** No.
- **What makes sorted and distinct special?** They are stateful and may need to see everything first.

## Optional (Java 8)
### Before and after
```java
// before
if (user != null && user.getAddress() != null) city = user.getAddress().getCity();
// after
city = Optional.ofNullable(user).map(User::getAddress).map(Address::getCity).orElse("unknown");
```

### Follow-up questions
- **map or flatMap on Optional?** flatMap when the function already returns an Optional.
- **Why not serialize Optional fields?** It is not Serializable and was designed for returns.

## Default methods and Date Time API (Java 8)
### Common tasks
```java
long days = ChronoUnit.DAYS.between(start, end);
var parsed = LocalDate.parse("2026-12-24");
var text = parsed.format(DateTimeFormatter.ofPattern("dd MMM yyyy"));
```

### Follow-up questions
- **Which type for a birthday?** LocalDate. **For a log timestamp?** Instant.
- **How do you test time-based code?** Pass `Clock.fixed(...)`.

## Modules, List.of and JShell (Java 9)
### Follow-up questions
- **What is `requires transitive`?** Whoever requires you also gets that dependency.
- **What is `opens`?** Allows reflection into a package, used by frameworks.
- **What is the unnamed module?** Everything on the classpath.
- **What is jlink?** It builds a custom runtime containing only the modules you need, which shrinks container images.

## var (Java 10 and 11)
### Good and bad use
```java
var users = new HashMap<String, List<Order>>();   // good: type is visible
var result = service.process();                    // unclear: what is it?
```

### Follow-up questions
- **Can var hold a lambda?** No, the lambda needs a target type.
- **Does var change performance?** Not at all.
- **Can it infer an anonymous class type?** Yes, so its extra members can be used locally.

## New String methods and HttpClient (Java 11)
### Async request
```java
client.sendAsync(request, HttpResponse.BodyHandlers.ofString())
      .thenApply(HttpResponse::body)
      .thenAccept(System.out::println);
```

### Follow-up questions
- **What should you set in production?** Connect and request timeouts.
- **Should you create a client per request?** No, reuse one so connections are pooled.
- **isEmpty or isBlank?** isBlank is also true for only spaces.

## Switch expressions and text blocks (Java 14 and 15)
### With enums
```java
int fee = switch (plan) {
    case FREE -> 0;
    case PRO -> 500;
    case TEAM -> { int seats = 5; yield seats * 400; }
};
```
No default is needed when every enum constant is listed, and adding a constant makes this fail to compile.

### Follow-up questions
- **Can you mix arrows and colons?** Not in one switch.
- **How are text block line endings stored?** Always as `\n`.

## Records and pattern matching for instanceof (Java 16)
### Records as map keys
```java
record Cell(int row, int col) {}
var seen = new HashSet<Cell>();
seen.add(new Cell(1, 2));
seen.contains(new Cell(1, 2));  // true with no extra code
```

### Follow-up questions
- **Can you override an accessor?** Yes, keeping the meaning.
- **Are records good for JPA entities?** No: entities need a no-argument constructor and mutability. Records suit projections and DTOs.

## Sealed classes (Java 17 LTS)
### Exhaustive switch
```java
String show(Result r) {
    return switch (r) {
        case Ok o -> o.value();
        case Fail f -> "failed: " + f.reason();
    };
}
```

### Follow-up questions
- **What does non-sealed do?** Reopens that branch to any subclass.
- **Sealed or enum?** Enum for fixed constants; sealed when each variant carries different data.

## UTF-8 by default and simple web server (Java 18)
### Being explicit still helps
```java
Files.readString(path, StandardCharsets.UTF_8);
```

### Follow-up questions
- **What is Unicode versus UTF-8?** Unicode gives each character a number; UTF-8 is one way to store that number as bytes.
- **Why is `"😀".length()` 2?** Java strings count UTF-16 units; use `codePointCount` for characters.

## Pattern matching for switch and record patterns (Java 21)
### A small expression evaluator
```java
sealed interface Expr {} record Num(int v) implements Expr {} record Add(Expr a, Expr b) implements Expr {}
static int eval(Expr e) {
    return switch (e) {
        case Num n -> n.v();
        case Add(var a, var b) -> eval(a) + eval(b);
    };
}
```

### Follow-up questions
- **What is dominance?** A case that can never be reached because an earlier one covers it.
- **Do guards count for exhaustiveness?** No, you still need an unguarded case.

## Sequenced collections (Java 21 LTS)
### Recent items
```java
var recent = new LinkedHashSet<String>();
recent.addLast("a"); recent.addLast("b"); recent.addLast("a"); // a moves to the end
recent.getFirst();                                              // b
```

### Follow-up questions
- **Why not just list.get(size - 1)?** getLast reads better and works across types.
- **Which maps are sequenced?** LinkedHashMap and the sorted maps, not HashMap.

## Foreign memory, unnamed variables (Java 22)
### Follow-up questions
- **What replaces sun.misc.Unsafe?** VarHandle for field access and the FFM API for off-heap memory.
- **What happens if you use a segment after its arena closes?** An exception, not a crash.
- **Which arena for sharing across threads?** `Arena.ofShared()`; `ofConfined()` is single threaded.
- **Why `_` instead of a named variable?** It tells readers, and the compiler, that it is deliberately unused.

## Markdown comments and generational ZGC (Java 23)
### Follow-up questions
- **How does ZGC move objects while code runs?** Load barriers and coloured pointers redirect references to the new location.
- **G1 or ZGC?** G1 balances throughput and pauses and is the default. Choose ZGC when pause time matters more than raw throughput.
- **What should you measure before switching?** Pause times, throughput, memory footprint and CPU, on your real load.

## Stream gatherers (Java 24)
### Running total
```java
Stream.of(1, 2, 3)
      .gather(Gatherers.scan(() -> 0, Integer::sum))
      .toList();   // [1, 3, 6]
```

### Follow-up questions
- **windowFixed or windowSliding?** Fixed windows do not overlap; sliding windows move by one.
- **Why mapConcurrent?** To call a service for many items with a limit on how many run at once, keeping order.

## Scoped values and simpler programs (Java 25 LTS)
### Nested rebinding
```java
where(USER, "Asha").run(() -> {
    where(USER, "Admin").run(() -> print(USER.get()));  // Admin
    print(USER.get());                                  // Asha again
});
```

### Follow-up questions
- **What happens if you call get when unbound?** It throws; check `isBound()`.
- **How does it fit structured concurrency?** Child tasks inherit the binding, though structured concurrency is still preview.

## HTTP/3 and faster startup (Java 26)
### Making an AOT cache
```bash
java -XX:AOTCacheOutput=app.aot -jar app.jar   # training run
java -XX:AOTCache=app.aot -jar app.jar         # faster start
```

### Follow-up questions
- **HTTP/1.1, 2 and 3?** One request at a time per connection; many multiplexed over TCP; many over QUIC without transport head-of-line blocking.
- **Why does startup matter?** Scaling and serverless platforms start instances often.

## Safer and leaner defaults (Java 27)
### What to check when upgrading
Run your tests on the new JDK, look for warnings about deprecated or removed options, confirm agents and bytecode libraries support the new class version, and compare memory and latency.

### Follow-up questions
- **What is in an object header?** A mark word (locking, hash, GC age) and a pointer to the class.
- **Why care about post-quantum now?** Attackers can record traffic today and decrypt it later.

## Which version added what
### Migration tips from 8 to a modern LTS
- Removed Java EE modules need libraries (JAXB and others).
- Internal `sun.*` APIs are encapsulated.
- Upgrade build tools and libraries first.
- Move in steps: 8 → 11 → 17 → 21 → 25 is safer than one jump.

### Follow-up questions
- **Which features have you used in production?** Answer with a real example: records for DTOs, switch expressions, virtual threads for I/O.
- **What would you not use yet?** Preview features.
