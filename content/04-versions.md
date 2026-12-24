# Java 8

## Lambdas and functional interfaces (Java 8)
~ Instead of hiring a whole person to do one trick, hand over a note with the trick.
* A functional interface has exactly one abstract method.
* Common ones: Function, Predicate, Consumer, Supplier.
* Lambdas can use local variables that are effectively final.
@flow Input | Lambda | Output
> A number goes in. :: *Input: 4
> The note says: double it. :: Input: ; *Lambda: x → x × 2
> Out comes the answer. :: *Output: 8
```java run
import java.util.function.*;
public class Main {
    public static void main(String[] args) {
        Function<Integer, Integer> twice = x -> x * 2;
        Predicate<String> empty = String::isEmpty;   // method reference
        Supplier<String> hi = () -> "hi";
        System.out.println(twice.apply(4) + " " + empty.test("") + " " + hi.get());
    }
}
```
Q: Lambda or anonymous class?
A: A lambda has no new scope for this and needs a functional interface.
! One method, one arrow.

## Streams (Java 8)
~ A toy factory belt: filter, paint, pack.
* Intermediate steps are lazy; a terminal operation starts the belt.
* A stream can be used once.
* map changes each item; flatMap flattens nested streams.
@flow Source | filter even | map ×10 | toList
> Numbers wait on the belt. :: *Source: 1, 2, 3, 4
> Only even ones pass. :: Source: ; *filter even: 2, 4
> Each is multiplied by ten. :: filter even: ; *map ×10: 20, 40
> The box is packed. :: map ×10: ; *toList: 20, 40
```java run
import java.util.*;
import java.util.stream.*;
public class Main {
    public static void main(String[] args) {
        System.out.println(Stream.of(1, 2, 3, 4).filter(n -> n % 2 == 0).map(n -> n * 10).toList());
        System.out.println(Stream.of("aa", "b", "cc").collect(Collectors.groupingBy(String::length)));
        System.out.println(Stream.of(List.of(1), List.of(2, 3)).flatMap(List::stream).reduce(0, Integer::sum));
    }
}
```
Q: When are parallel streams a bad idea?
A: Small data, blocking calls or shared mutable state.
! Nothing moves until a terminal step.

## Optional (Java 8)
~ A gift box that may be empty; check before you play.
* Use as a return type to say "maybe nothing".
* Prefer map and orElse over isPresent and get.
@flow Find | Optional | Use
> Look for user 7. :: *Find: user 7
> Nobody is there, so the box is empty. :: *Optional: empty
> orElse gives a fallback instead of a crash. :: *Use: Guest
```java run
import java.util.Optional;
public class Main {
    static Optional<String> find(int id) { return id == 1 ? Optional.of("Asha") : Optional.empty(); }
    public static void main(String[] args) {
        System.out.println(find(7).map(String::toUpperCase).orElse("Guest"));
    }
}
```
Q: orElse or orElseGet?
A: orElse always evaluates its argument; orElseGet only when empty.
! An empty box is better than a surprise null.

## Default methods and Date Time API (Java 8)
~ Old promises got new tricks, and the clock became something you cannot accidentally bend.
* default methods let interfaces grow without breaking classes.
* java.time types are immutable and thread safe: LocalDate, Instant, ZonedDateTime, Duration.
@boxes Today | plusDays(7) | Original
> Take today's date. :: *Today: 24 Dec
> Add a week: a new date appears. :: *plusDays(7): 31 Dec
> The original is untouched. :: *Original: 24 Dec
```java run
import java.time.*;
public class Main {
    public static void main(String[] args) {
        LocalDate d = LocalDate.of(2026, 12, 24);
        System.out.println(d.plusDays(7) + " " + d);
        System.out.println(Duration.ofMinutes(90).toHours());
    }
}
```
Q: Why replace java.util.Date?
A: It was mutable, confusing and not thread safe with its formatter.
! New value, old one unchanged.

# Java 9 to 17

## Modules, List.of and JShell (Java 9)
~ Each room of the house now has a door with a list of what you may borrow.
* module-info.java declares requires and exports.
* List.of, Set.of and Map.of make unmodifiable collections.
* JShell tries code line by line; interfaces may have private methods.
@boxes Module shop | Exported | Hidden
> The shop module has two packages. :: *Module shop: api, internal
> Only api is exported. :: *Exported: api
> internal stays locked even if classes are public. :: *Hidden: internal
```java
module shop {
    requires java.sql;       // what I need
    exports com.shop.api;    // what others may use
}
```
Q: What happens if you add to List.of?
A: UnsupportedOperationException.
! Export on purpose.

## var (Java 10 and 11)
~ You see a puppy, you do not need a sign saying "puppy".
* var infers a local variable's type at compile time; Java stays statically typed.
* Only for local variables with an initialiser. Java 11 allows it in lambda parameters.
@flow var x = "hi" | Compiler | Type
> You write var. :: *var x = "hi": x
> The compiler looks at the right side. :: *Compiler: "hi"
> x is a String for ever. :: *Type: String
```java run
import java.util.*;
public class Main {
    public static void main(String[] args) {
        var ages = new HashMap<String, Integer>();
        ages.put("Asha", 7);
        for (var e : ages.entrySet()) System.out.println(e.getKey() + " " + e.getValue());
    }
}
```
Q: Is var dynamic typing?
A: No. The type is fixed when compiled.
! Less typing, same types.

## New String methods and HttpClient (Java 11)
~ New little tools in the pencil box, and a modern postman.
* isBlank, strip, lines, repeat.
* java.net.http.HttpClient supports HTTP/2 and async calls.
* java Hello.java runs a single source file directly. Java 11 is an LTS.
@boxes Input | repeat | strip
> Start with a short text. :: *Input: ha
> repeat(3). :: *repeat: hahaha
> strip removes outer spaces, Unicode aware. :: *strip: hi
```java run
public class Main {
    public static void main(String[] args) {
        System.out.println("ha".repeat(3));
        System.out.println("  hi  ".strip() + "|" + "   ".isBlank());
        System.out.println("a\nb".lines().count());
    }
}
```
Q: strip or trim?
A: strip understands Unicode white space; trim only removes characters up to the space code.
! Small tools, less boilerplate.

## Switch expressions and text blocks (Java 14 and 15)
~ A vending machine that hands you the snack directly, and a note you can write on many lines.
* Arrow cases do not fall through, and switch can return a value.
* Text blocks use triple quotes. ZGC became production ready in Java 15.
@flow Day | switch | Answer
> SAT goes in. :: *Day: SAT
> Matching arrow is chosen. :: Day: ; *switch: SAT, SUN
> The value comes straight out. :: *Answer: play
```java run
public class Main {
    public static void main(String[] args) {
        String day = "SAT";
        String plan = switch (day) {
            case "SAT", "SUN" -> "play";
            default -> "school";
        };
        String json = """
            {"plan": "%s"}""".formatted(plan);
        System.out.println(json);
    }
}
```
Q: What is yield for?
A: It returns a value from a block inside a switch expression.
! Arrows never fall.

## Records and pattern matching for instanceof (Java 16)
~ A ready-made name tag, and a guess that hands you the toy when you are right.
* A record gives constructor, accessors, equals, hashCode and toString.
* instanceof can declare a variable. Stream.toList arrived too.
@boxes You write | Compiler adds
> One line declares a record. :: *You write: record Pet(name)
> The compiler fills in the rest. :: *Compiler adds: constructor, name(), equals, hashCode, toString
> instanceof checks the type and hands you the variable p. :: *You write: o instanceof Pet p
```java run
public class Main {
    record Pet(String name) {}
    public static void main(String[] args) {
        Object o = new Pet("Tommy");
        if (o instanceof Pet p && !p.name().isBlank()) System.out.println(p);
    }
}
```
Q: Can a record extend a class?
A: No. It already extends Record; it can implement interfaces.
! Data carriers in one line.

## Sealed classes (Java 17 LTS)
~ A club with a guest list: only these children may join.
* sealed with permits limits who can extend.
* Each child must be final, sealed or non-sealed.
@boxes Shape permits | Circle | Square | Triangle
> Only two names are on the list. :: *Shape permits: Circle, Square
> Circle and Square join. :: *Circle: final ; *Square: final
> Triangle is turned away by the compiler. :: *Triangle: compile error
```java run
public class Main {
    sealed interface Shape permits Circle, Square {}
    record Circle(int r) implements Shape {}
    record Square(int s) implements Shape {}
    public static void main(String[] args) {
        Shape s = new Circle(2);
        System.out.println(s);
    }
}
```
Q: Why seal a type?
A: The compiler knows every subtype, so a switch can be checked as complete.
! Know all your children.

# Java 18 to 21

## UTF-8 by default and simple web server (Java 18)
~ Everyone agrees on one alphabet, and you get a tiny shop to serve files.
* UTF-8 is the default charset for standard APIs.
* The jwebserver tool serves static files for testing.
@flow File | UTF-8 | Text
> Bytes on disk. :: *File: e0 a4 85
> Read with the same alphabet everywhere. :: *UTF-8: decode
> The same letter appears on every computer. :: *Text: अ
```java run
import java.nio.charset.Charset;
public class Main {
    public static void main(String[] args) {
        System.out.println(Charset.defaultCharset());
    }
}
```
Q: What problem did this fix?
A: Programs behaving differently on Windows and Linux because of platform default encodings.
! One alphabet everywhere.

## Pattern matching for switch and record patterns (Java 21)
~ Open the parcel and take out what is inside in one move.
* switch can test types, with when guards.
* Record patterns unpack components, even nested ones.
* With sealed types no default is needed.
@flow Parcel | switch | Contents
> A Point arrives in a parcel. :: *Parcel: Point(3 and 4)
> The switch recognises the shape. :: Parcel: ; *switch: case Point
> x and y fall out ready to use. :: *Contents: x = 3, y = 4
```java run
public class Main {
    sealed interface S permits P, T {}
    record P(int x, int y) implements S {}
    record T(String text) implements S {}
    static String show(S s) {
        return switch (s) {
            case P(int x, int y) when x == y -> "diagonal";
            case P(int x, int y) -> "sum " + (x + y);
            case T(var text) -> text;
        };
    }
    public static void main(String[] args) { System.out.println(show(new P(3, 4))); }
}
```
Q: How is null handled?
A: A switch throws NullPointerException unless you write case null.
! Match the shape, get the pieces.

## Sequenced collections (Java 21 LTS)
~ Every ordered row now has a clear front and back.
* SequencedCollection, SequencedSet and SequencedMap.
* getFirst, getLast, addFirst and reversed.
@boxes Row | getFirst | getLast | reversed
> A row of three. :: *Row: a, b, c
> Ask for the first. :: *getFirst: a
> Ask for the last. :: *getLast: c
> Look at it backwards. :: *reversed: c, b, a
```java run
import java.util.*;
public class Main {
    public static void main(String[] args) {
        var row = new ArrayList<>(List.of("a", "b", "c"));
        System.out.println(row.getFirst() + row.getLast() + row.reversed());
    }
}
```
Q: Why was it added?
A: Getting the last element differed between List, Deque and LinkedHashSet.
! Front, back and reverse, the same everywhere.

# Java 22 to 27

## Foreign memory, unnamed variables (Java 22)
~ A safe glove for touching things outside the toy room, and a "don't care" sign.
* The Foreign Function and Memory API replaces most JNI use.
* _ marks a variable you must declare but never use.
* The launcher can run multi-file source programs.
@boxes Java heap | Arena off heap
> Java lives in its heap. :: *Java heap: objects
> An Arena lends memory outside it. :: *Arena off heap: 100 bytes
> Closing the arena frees it at once. :: *Arena off heap:
```java new
try (Arena arena = Arena.ofConfined()) {
    MemorySegment s = arena.allocateFrom("hello");
}   // memory freed here
for (var _ : list) count++;   // _ means "I do not need it"
```
Q: Why is FFM better than JNI?
A: No C glue code, and memory access is bounds and lifetime checked.
! Borrow, use, close.

## Markdown comments and generational ZGC (Java 23)
~ Write notes with stars and lists, and let the cleaner check new toys first.
* Javadoc comments can be written in Markdown using ///.
* Generational mode became the default for ZGC.
@boxes Young | Old
> ZGC now splits the heap by age. :: *Young: new objects ; Old: survivors
> It sweeps the young side more often. :: *Young:
> Survivors are checked less often. :: *Old: survivors
```java new
/// Adds two numbers.
///
/// - `a` the first
/// - `b` the second
static int add(int a, int b) { return a + b; }
```
Q: Does ZGC stop the world for long?
A: No. It does most work while the program runs.
! Young toys first.

## Stream gatherers (Java 24)
~ A new machine on the factory belt that you can design yourself.
* Stream.gather adds custom intermediate steps.
* Built-ins: windowFixed, windowSliding, fold, scan, mapConcurrent.
* Java 24 also added the Class-File API, AOT class loading and ended virtual-thread pinning on synchronized.
@flow Source | windowFixed 2 | Result
> Five items roll in. :: *Source: 1, 2, 3, 4, 5
> The gatherer groups them in pairs. :: Source: ; *windowFixed 2: [1 2], [3 4], [5]
> They leave as small boxes. :: windowFixed 2: ; *Result: [1 2], [3 4], [5]
```java new
var pairs = Stream.of(1, 2, 3, 4, 5)
    .gather(Gatherers.windowFixed(2))
    .toList();   // [[1, 2], [3, 4], [5]]
```
Q: Gatherer or Collector?
A: A gatherer is an intermediate step; a collector ends the stream.
! Build your own belt step.

## Scoped values and simpler programs (Java 25 LTS)
~ A badge that is visible only while you are inside the room, and a shorter way to say hello.
* ScopedValue shares immutable data with called code and child threads.
* Compact source files and instance main methods; import module.
* Flexible constructor bodies: statements before super(). Compact object headers became a product option.
@boxes Outside | Room (scope) | Deeper method
> Outside there is no badge. :: *Outside: none
> Enter the scope wearing one. :: *Room (scope): user = Asha
> Methods called from here can read it. :: *Deeper method: sees Asha
> Leaving the room removes it. :: Room (scope): ; Deeper method: ; *Outside: none
```java new
static final ScopedValue<String> USER = ScopedValue.newInstance();

void main() {                      // a whole program
    ScopedValue.where(USER, "Asha").run(() -> IO.println(USER.get()));
}
```
Q: ScopedValue or ThreadLocal?
A: ScopedValue is immutable, has a clear lifetime and is cheap with many virtual threads.
! Visible inside, gone outside.

## HTTP/3 and faster startup (Java 26)
~ The postman gets a faster scooter and the shop opens with shelves already filled.
* HttpClient supports HTTP/3.
* Ahead-of-time object caching works with any garbage collector.
* G1 throughput improved; the Applet API was removed; changing final fields by reflection now warns.
@boxes HttpClient | Network | Server
> The client may now speak HTTP/3. :: *HttpClient: HTTP/3
> It travels over QUIC, built on UDP. :: *Network: QUIC
> One lost packet no longer stalls every request. :: *Server: replies flow
```java new
HttpClient client = HttpClient.newBuilder()
    .version(HttpClient.Version.HTTP_3)
    .build();
```
Q: What is head-of-line blocking?
A: One delayed packet holding back unrelated requests; QUIC streams avoid it.
! Faster roads, quicker start.

## Safer and leaner defaults (Java 27)
~ Smaller name tags save room, and the locks are ready for future computers.
* Compact object headers are on by default, and G1 is the default collector everywhere.
* TLS 1.3 gets hybrid post-quantum key exchange; Flight Recorder redacts secrets.
* Preview, not final: lazy constants, primitive patterns, structured concurrency and PEM encodings. Java 27 is not LTS.
@boxes Old header | New header | TLS
> Every object carried a bigger header. :: *Old header: larger
> Now it is compact, so the heap shrinks. :: *New header: 8 bytes
> Connections mix a classic and a quantum-safe key. :: *TLS: X25519, ML-KEM
```java new
// No code change needed: run on JDK 27 and these defaults apply.
```
Q: Which LTS should a team use today?
A: Java 25 is the newest LTS; 21 and 17 are still common.
! Upgrade and get it free.

## Which version added what
~ A growth chart on the wall: each mark is a new skill.
* LTS releases: 8, 11, 17, 21, 25. A release comes every six months.
* Preview features need --enable-preview and can change.
@flow Java 8 | Java 11 | Java 17 | Java 21 | Java 25
> Java 8 brought lambdas and streams. :: *Java 8: lambdas, streams
> 11 tidied up with var and HttpClient. :: *Java 11: var, HttpClient
> 17 added records and sealed types. :: *Java 17: records, sealed
> 21 brought virtual threads. :: *Java 21: virtual threads, patterns
> 25 added scoped values and compact programs. :: *Java 25: scoped values
```java run
public class Main {
    public static void main(String[] args) {
        System.out.println("Running on Java " + Runtime.version().feature());
    }
}
```
Q: Preview versus incubator?
A: Preview is a finished design awaiting feedback; incubator is an experimental API in its own module.
! Every six months, LTS every two years.
