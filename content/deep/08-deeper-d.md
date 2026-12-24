## Iterators and fail-fast
### When each iterator style fits
Use a fail-fast collection for single-threaded code, where a change during iteration is a bug you want to hear about. Use `CopyOnWriteArrayList` for listener lists that rarely change. Use `ConcurrentHashMap` when many threads update while others read, and accept that a traversal is not a perfect snapshot.

## Comparable and Comparator
### Sorting with missing values
```java
people.sort(Comparator.comparing(Person::city,
        Comparator.nullsLast(Comparator.naturalOrder())));
```
Here people without a city go to the end instead of causing a NullPointerException. To check your comparator, compare a with b and b with a: the signs must be opposite.

## CompletableFuture
### Error handling choices
`exceptionally` supplies a fallback only when something failed. `handle` runs in both cases and can transform either. `whenComplete` only observes, so the failure still travels on. Put the handler where you know what a sensible fallback is, and log the cause before hiding it.

## File I/O and NIO
### Walking a directory
```java
try (var paths = Files.walk(root)) {
    paths.filter(p -> p.toString().endsWith(".java")).forEach(System.out::println);
}
```
Never build a path from user input without normalising it and checking it stays inside the allowed folder, or a name like `../../secret` escapes (path traversal).

## Serialization
### What to use instead
For web APIs use JSON with a mapping library and explicit DTO classes. For compact, versioned messages between services use Protocol Buffers or Avro, where the schema says which fields may be added safely. Keep the internal class model separate from the wire format so you can refactor freely.

## Annotations and reflection
### Compile-time or run-time
Compile-time processing generates real code: it is fast, checked by the compiler and easy to debug. Run-time reflection is flexible but pays at startup, which is why newer frameworks move scanning to build time, especially for native images that must know reflective access in advance.

## Streams (Java 8)
### When a loop is better
Use a loop when you need to break with complex conditions, update several variables, throw checked exceptions or debug step by step. Use a stream when the code reads as "filter, transform, collect". Keep lambdas short and name longer ones as methods, so the pipeline stays readable.

## Optional (Java 8)
### Failing with a useful message
```java
User user = repo.findById(id)
        .orElseThrow(() -> new UserNotFound(id));
```
This is the usual pattern at a service boundary: the repository says "maybe", and the service decides that absence is an error. Never use Optional merely to avoid one simple null check inside a method, where an `if` is clearer.

## Default methods and Date Time API (Java 8)
### Immutability in practice
Every "change" returns a new value, so this common bug does nothing: `date.plusDays(1);`. Assign the result. Database mapping: LocalDate to DATE, LocalDateTime to TIMESTAMP, and Instant or OffsetDateTime to TIMESTAMP WITH TIME ZONE. Agree the zone rules before storing anything.

## Modules, List.of and JShell (Java 9)
### A two-module picture
The `shop` module exports `com.shop.api` and requires `java.sql`. An `app` module writes `requires shop;` and can use the API package. If it tries to import `com.shop.internal`, compilation fails even though those classes are public. Missing modules are reported at startup rather than halfway through a run.

## var (Java 10 and 11)
### Team guidelines
Choose good variable names, because the name now carries more meaning. Prefer var with constructors and factory calls where the type is visible. Avoid it with method chains whose result is unclear, and with numeric literals where int, long and double matter.

## New String methods and HttpClient (Java 11)
### Handling the response
```java
if (response.statusCode() == 200) parse(response.body());
else throw new IllegalStateException("HTTP " + response.statusCode());
```
`send` does not throw for 404 or 500, only for network failures, so always check the status. Retry only safe requests, with a short backoff, and set `.timeout(Duration.ofSeconds(3))` on each request.

## Switch expressions and text blocks (Java 14 and 15)
### A query that stays readable
```java
String sql = """
        SELECT name, age
        FROM kid
        WHERE age > ?
        """;
```
The closing quotes decide how much indentation is removed. A text block is an ordinary String at run time, with no interpolation: use `formatted` for templates and placeholders for SQL values.

## Records and pattern matching for instanceof (Java 16)
### Where records fit in an application
Request and response bodies, configuration properties, events on a message queue, keys made of several fields, and returning two values from a method. Add validation in the compact constructor so an invalid record can never exist. Copy any list component, because a record is only shallowly immutable.

## Sealed classes (Java 17 LTS)
### Modelling a payment
A payment is a card, a bank transfer or a wallet, each with different fields. Seal a `Payment` interface over three records, and every switch must handle all three. When a fourth method is added, compilation points to each place needing work, which a `default` branch would have hidden.

## UTF-8 by default and simple web server (Java 18)
### Upgrading old applications
If you read files written in an older Windows encoding, name it explicitly, for example `Charset.forName("windows-1252")`. The same advice covers database connections, HTTP responses and CSV exports: state the encoding at every boundary instead of relying on the machine.

## Sequenced collections (Java 21 LTS)
### Reading a reversed view
```java
var history = new ArrayList<>(List.of("open", "edit", "save"));
for (String action : history.reversed()) System.out.println(action);
```
This prints save, edit, open without copying or changing the list, which replaces index loops counting down from size minus one.

## Foreign memory, unnamed variables (Java 22)
### When you would really need FFM
Calling an existing C library for compression, graphics or hardware, or handling gigabytes of data that would strain the collector. Most business applications never call it directly, but the libraries they use increasingly do, so know what an arena and a segment are.

## Markdown comments and generational ZGC (Java 23)
### Tuning mindset
Start with the default collector and a sensible maximum heap. Collect GC logs, define a target such as 99th percentile latency, then change one setting at a time. Most memory problems are fixed by allocating less or releasing references, not by collector flags.

## Stream gatherers (Java 24)
### A batch job
```java
ids.stream().gather(Gatherers.windowFixed(500)).forEach(repo::deleteByIds);
```
This sends work to the database in groups of 500. Before gatherers you needed an index loop with `subList`, or a third-party library.

## Scoped values and simpler programs (Java 25 LTS)
### Declaring and naming
Keep the ScopedValue in a `static final` field and give access only to the code that needs it, because anyone holding the key can read the value. Use it for context that crosses many layers, such as a request id, not as a way to avoid ordinary method parameters.

## HTTP/3 and faster startup (Java 26)
### The final fields warning
Some older libraries rewrite final fields using deep reflection, often during deserialisation. Java 26 warns about it so that a later release can forbid it, which lets the JIT trust final fields. If you see the warning, update the library rather than silencing it.

## Safer and leaner defaults (Java 27)
### Interview-ready summary
Say that Java 27 mostly improves what you get without code changes: less memory per object, a consistent default collector and stronger TLS. Add that it is a short-support release, so you would test on it but run production on 25.

## Modules, List.of and JShell (Java 9)
### Trying an idea quickly
In `jshell`, type `List.of(3, 1, 2).stream().sorted().toList()` and the result prints at once. `/vars` lists variables and `/exit` leaves. It is the fastest way to check how an API behaves before writing it into a project.

## New String methods and HttpClient (Java 11)
### Cleaning user input
```java
String name = raw == null ? "" : raw.strip();
if (name.isBlank()) throw new IllegalArgumentException("name is required");
```
Strip once at the edge of the application, so the rest of the code can trust the value and comparisons do not fail because of a stray space or newline.

## UTF-8 by default and simple web server (Java 18)
### Spotting an encoding bug
Text such as `Ã©` where `é` was expected means UTF-8 bytes were read as a Windows encoding. A question mark or a box means a character could not be represented or the font lacks it. Fix the boundary that decoded wrongly instead of replacing characters afterwards.

## Sequenced collections (Java 21 LTS)
### Method parameters
Accept a `SequencedCollection<T>` when your method needs the first or last element but should work with both lists and deques. It documents that order matters, which a plain `Collection` parameter does not promise.

## Stream gatherers (Java 24)
### Moving average
`Gatherers.windowSliding(3)` turns 1, 2, 3, 4 into the windows 1-2-3 and 2-3-4. Map each window to its average and you have a moving average in two lines, which earlier needed manual index arithmetic and careful bounds checks.
