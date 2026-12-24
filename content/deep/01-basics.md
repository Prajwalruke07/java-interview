## JDK, JRE and JVM
### The problem Java solves
A C program is compiled straight into instructions for one processor and operating system, so you rebuild it for every target. Java adds a middle language called **bytecode**. You compile once, and each platform provides its own virtual machine that understands bytecode.

### The three names
- **JVM** (Java Virtual Machine): loads `.class` files, verifies them, runs them, and manages memory and threads.
- **JRE** (Java Runtime Environment): the JVM plus the standard libraries. Enough to run programs. Since Java 11 Oracle no longer ships a separate JRE; you use a JDK or build a trimmed runtime with `jlink`.
- **JDK** (Java Development Kit): the runtime plus tools: `javac`, `java`, `jar`, `jshell`, `javadoc`, `jdb`, `jcmd`, `jlink`.

### What happens when you run a program
- `javac` checks types and syntax and writes bytecode.
- The class loader brings in classes only when they are first needed.
- The verifier checks the bytecode cannot break the JVM.
- The interpreter starts running at once.
- The **JIT compiler** counts hot methods and loops, then compiles them to native code, inlining small methods. That is why Java programs get faster after warming up.

```bash
javac Hello.java      # makes Hello.class
javap -c Hello        # shows the bytecode
java Hello            # runs it
```

### Common mistakes
Saying "Java is interpreted" or "Java is compiled": it is both. Saying the JVM is platform independent: bytecode is portable, the JVM is not.

### Say this in an interview
"javac turns source into platform-neutral bytecode. A platform-specific JVM loads and verifies it, interprets it first, and JIT-compiles the hot paths. The JDK adds development tools on top of the runtime."

## Primitives and references
### Two kinds of values
Java has eight **primitive** types that hold the value itself, and **reference** types (classes, arrays, interfaces, enums, records) that hold a pointer to an object on the heap.

- `byte` 8 bits, `short` 16, `int` 32, `long` 64 (write `100L`).
- `float` 32 and `double` 64 bits, both IEEE 754. `char` is a 16-bit UTF-16 code unit. `boolean` is true or false.

### Defaults and conversions
Fields get defaults (`0`, `false`, `null`); local variables do not and must be assigned before use. Widening (`int` to `long`) is automatic. Narrowing needs a cast and can lose data: `(byte) 200` is `-56`.

### Pass by value, always
When you call a method, Java copies the variable's value. For a reference type the value is the address, so the method can **change the object** but cannot make your variable point to a different object.

### Traps
- `int` overflow wraps silently: `Integer.MAX_VALUE + 1` is negative. Use `long` or `Math.addExact`.
- Floating point is binary: `0.1 + 0.2 != 0.3`. For money use `BigDecimal` with a String constructor.
- `==` on references compares identity, not content.
- A `null` reference throws `NullPointerException` when you use it.

### Say this in an interview
"Primitives store values, references store addresses of heap objects. Java passes both by value, which for objects means a copy of the reference."

## Wrapper classes and autoboxing
### Why wrappers exist
Collections and generics work only with objects, and sometimes you need "no value" (`null`) or utility methods such as `Integer.parseInt`. Each primitive has a wrapper: `Byte`, `Short`, `Integer`, `Long`, `Float`, `Double`, `Character`, `Boolean`.

### What the compiler does for you
`Integer x = 5` becomes `Integer.valueOf(5)` (boxing). `int y = x` becomes `x.intValue()` (unboxing). Wrappers are immutable, like strings.

### The cache
`Integer.valueOf` must return the same object for -128 to 127, so `==` happens to work there and fails outside. The upper limit can be raised with a JVM option, which is one more reason never to rely on it.

### Where bugs come from
- **Null unboxing:** `Integer count = map.get("x"); int c = count;` throws when the key is missing. Use `getOrDefault`.
- **Performance:** `Long sum = 0L; for (...) sum += i;` creates a new object each turn. Use `long`.
- **List removal:** `list.remove(1)` removes by index; `list.remove(Integer.valueOf(1))` removes the value.

### Say this in an interview
"Autoboxing is compiler-inserted valueOf and xxxValue calls. I compare wrappers with equals, watch for null unboxing, and avoid boxing in hot loops."

## static, final and this
### static: belongs to the class
A static field exists once, shared by every instance. A static method can be called without an object, so it cannot touch instance fields. A static block runs once when the class is initialised. A **static nested class** has no hidden link to an outer object.

### final: cannot be changed
- A final variable or field is assigned exactly once. A final field must be set by the end of the constructor, and the memory model guarantees other threads see it correctly.
- A final method cannot be overridden.
- A final class cannot be extended, for example `String`.
- final does **not** make an object immutable: `final List<String> l` can still have items added.

A local variable that is never reassigned is **effectively final**, which lambdas and inner classes require for capture.

### this and super
`this` is the current object: it separates a field from a parameter with the same name, calls another constructor with `this(...)`, or passes the object to someone else. `super` reaches the parent's members and constructor.

### Order of initialisation
Parent static, child static (once per class), then for each object: parent fields and blocks, parent constructor, child fields and blocks, child constructor.

### Say this in an interview
"static means one per class, final means assigned or overridden only once, this refers to the current instance. Overusing mutable static state hurts testing and thread safety."

## Access modifiers
### Four levels, from tight to open
- `private`: only inside the top-level class that declares it (including its nested classes).
- no keyword (**package-private**): any class in the same package.
- `protected`: same package, plus subclasses elsewhere, and only through a reference of the subclass type.
- `public`: everywhere (with modules, only if the package is exported).

### How to choose
Start with `private`. Open up only when a real caller needs it. Every public member is a promise you must keep. Fields should almost never be public, except true constants (`public static final` of immutable values).

### Overriding rule
A subclass cannot reduce visibility. A `public` method cannot be overridden as `protected`, because code holding the parent type expects to call it. Private methods are not inherited, so a same-named method in a child is simply new.

### Interfaces
Interface methods are public by default. Java 9 added `private` interface methods to share code between default methods.

### Say this in an interview
"I keep fields private, use package-private for helpers that collaborate inside one package, and treat public as an API contract."

## String immutability and the string pool
### What immutable means
Once a `String` is created, its characters never change. `toUpperCase`, `replace` and `concat` all return **new** strings.

### Why Java designed it this way
- **Pool sharing:** identical literals can safely be one object.
- **Security:** a file path or URL cannot be altered after it has been checked.
- **Thread safety:** no synchronisation needed.
- **Hashing:** the hash is calculated once and cached, making strings excellent map keys.

### The pool
Literals and compile-time constants are placed in the string pool (kept on the heap). `new String("cat")` forces a separate object. `intern()` returns the pooled instance. `"ca" + "t"` is folded at compile time and therefore pooled; concatenating with a variable creates a new object.

### Useful internals
Since Java 9, strings store a `byte[]` and use one byte per character when all characters are Latin-1 (**compact strings**), saving memory.

### Security note
Because strings cannot be wiped and may linger in memory, password APIs prefer `char[]`.

### Say this in an interview
"Strings are immutable for pooling, security, thread safety and hash caching. I compare with equals, not ==."

## StringBuilder and StringBuffer
### The problem
`s = s + x` inside a loop creates a new string each time and copies everything so far: the total work grows with the square of the length.

### The solution
`StringBuilder` keeps a resizable array and appends into it. When full it grows (roughly doubling), so appends are amortised O(1). `toString()` produces the final immutable string.

### Builder versus Buffer
`StringBuffer` is the older class with `synchronized` methods. That costs a little and rarely helps, because a sequence of calls still is not atomic. Use `StringBuilder` by default.

### Useful methods
`append`, `insert`, `reverse`, `setCharAt`, `deleteCharAt`, `indexOf`, `length`. If you know the size, pass it to the constructor to avoid resizing.

### About the + operator
A single expression such as `"Hi " + name + "!"` is already optimised by the compiler. The problem is only repeated concatenation across loop turns. For joining collections use `String.join` or `Collectors.joining`.

### A gotcha
`StringBuilder` does not override `equals`, so two builders with the same text are not equal. Compare `a.toString()`.

## Class and object
### Definitions
A **class** is a blueprint describing state (fields) and behaviour (methods). An **object** is one instance, with its own copy of the instance fields, living on the heap.

### Creating an object, step by step
- The class is loaded and initialised if this is the first use.
- Memory is allocated on the heap and fields get default values.
- Field initialisers and instance blocks run.
- The constructor runs, after its parent's constructor.
- The reference is returned.

### Constructors
Same name as the class, no return type. They can be overloaded and chained with `this(...)`. If you write none, the compiler adds a no-argument one.

### Identity, state, behaviour
Two objects with identical state are still different objects (`==` is false) unless `equals` says they are logically equal.

### Other ways an object appears
Reflection, `clone()`, deserialisation, and factory methods such as `List.of`. Factory methods can return cached or subtype instances, which constructors cannot.

### When it dies
There is no `delete`. When no live reference reaches it, the garbage collector may reclaim it. Do not rely on `finalize`; it is deprecated.

## Encapsulation
### The idea
Bundle data with the operations that keep it correct, and stop outside code from putting it into a bad state. A class should own its **invariants**, for example "balance is never negative".

### How to do it well
- Make fields private.
- Offer behaviour (`withdraw(amount)`) rather than raw setters (`setBalance`).
- Validate inputs in one place.
- Do not return internal mutable collections; return a copy or an unmodifiable view.

### Why it matters
You can change the internal representation later, for instance storing money in paise, without touching callers. Debugging is easier because only a few methods can change the state.

### Anti-pattern
A class with private fields and a public getter and setter for each is really a public struct. The rules then spread across the services that use it (an "anemic model").

### Say this in an interview
"Encapsulation is not just private fields; it is putting the rules next to the data so invalid states cannot be created from outside."

## Inheritance
### What you get
A subclass `extends` one parent, inheriting accessible fields and methods, and can add or override. Constructors are not inherited, and private members are not visible.

### Why one parent only
With two parents offering different implementations of the same method, which one would run? Java avoids this for state, and for interface default methods it forces you to override and choose, using `InterfaceName.super.method()`.

### Constructor chaining
Every constructor starts by calling another: `this(...)` or `super(...)`. If you write neither, `super()` is inserted, so a parent without a no-argument constructor forces you to call it explicitly.

### The danger
Calling an overridable method from a constructor runs the child's version before the child's fields are set.

### When not to inherit
Inheritance ties the child to the parent's implementation. If you only want to reuse some code, hold an object and delegate instead. Use inheritance when the child can stand in for the parent everywhere.

## Polymorphism: overloading and overriding
### Overloading: compile time
Several methods share a name but differ in parameter count or types. The compiler picks using the **declared** types. Return type alone cannot distinguish them. The preference order is exact or widening, then boxing, then varargs.

### Overriding: run time
A subclass gives a new body for an inherited instance method with the same signature. The JVM picks using the **actual object**, which is called dynamic dispatch.

### Rules of overriding
- Same parameters; return type the same or a subtype (covariant).
- Visibility cannot shrink.
- No new or broader checked exceptions.
- `static`, `private` and `final` methods are not overridden.

Use `@Override` so the compiler catches a typo that would silently create an overload.

### Fields are not polymorphic
A field access uses the declared type. Only instance methods dispatch dynamically.

### Why it is powerful
Code written against `Animal` works with animals invented later, without edits. This replaces long `if/else` chains on types.

## Abstraction: abstract classes and interfaces
### Abstract class
Declared `abstract`; may mix implemented and unimplemented methods, hold fields and constructors, and use any access level. You can extend only one.

### Interface
A contract. Fields are implicitly `public static final`. Methods are abstract unless marked `default`, `static` (Java 8) or `private` (Java 9). A class can implement many.

### Choosing
- Unrelated classes sharing a capability (`Comparable`, `AutoCloseable`): interface.
- Closely related classes sharing state and partial behaviour: abstract class.
- Want lambdas: a **functional interface**.

### Why default methods exist
So libraries could add `forEach` or `stream` to existing interfaces without breaking every implementation.

### Conflict rule
Class methods beat interface defaults. Between two interfaces, the more specific one wins; otherwise you must override.

### Say this in an interview
"Both hide implementation. An interface says what something can do; an abstract class is a partly built something."

## Composition over inheritance
### The idea
Build behaviour by holding other objects and calling them, instead of extending a class.

### Why
- Inheritance is fixed at compile time; a composed part can be swapped at run time.
- A parent's internal change can break children (**fragile base class**).
- Combining features by subclassing explodes: LoggingCachingRetryingClient and every other mix. With wrappers you stack them.
- Tests can pass in a fake part.

### A classic failure
`java.util.Stack extends Vector`, so you can insert into the middle of a stack. Composition would have exposed only push and pop.

### The cost
You write forwarding methods. That small cost buys a narrow, deliberate API.

### Say this in an interview
"I use inheritance for a true is-a relationship designed for extension; otherwise I inject collaborators, which is also how strategy and decorator work."

## Object class: equals and hashCode
### The defaults
`equals` compares identity, `hashCode` is identity based, `toString` prints the class name and hash. Override them when two different objects should count as the same value.

### The equals contract
Reflexive, symmetric, transitive, consistent, and `x.equals(null)` is false.

### The hashCode contract
Equal objects must return equal hashes. Unequal objects may collide, but good spreading keeps maps fast.

### Writing them
```java
@Override public boolean equals(Object o) {
    return o instanceof Point p && x == p.x && y == p.y;
}
@Override public int hashCode() { return Objects.hash(x, y); }
```

### Traps
- Writing `equals(Point p)` overloads instead of overriding.
- Using mutable fields in the hash and changing them while the object sits in a set.
- Mixing subclasses can break symmetry.

Records generate all three from their components, which is often the best answer. Other `Object` methods: `getClass`, `wait`, `notify`, `notifyAll`, `clone`.

## Immutable classes
### Recipe
- Declare the class `final` (or a record).
- Make all fields `private final`.
- No setters or mutating methods.
- Copy mutable arguments in, and copy or wrap on the way out.
- Do not let `this` escape during construction.

### Benefits
Safe to share between threads without locks, safe as map keys, easy to reason about, free to cache.

### Cost
A change means a new object. For many small edits use a builder, then freeze the result.

### Copy versus view
`List.copyOf` takes a snapshot. `Collections.unmodifiableList` is only a window: if the original list changes, the view changes too.

### Wither methods
Offer changes by returning a modified copy:

```java
record Money(long paise) {
    Money plus(Money o) { return new Money(paise + o.paise); }
}
```

### Say this in an interview
"Immutability is about the whole object graph. final fields alone do not protect a mutable list inside."
