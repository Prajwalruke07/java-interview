## JDK, JRE and JVM
### Follow-up questions
- **Why is Java slow at start and fast later?** At start the bytecode is interpreted and classes are still loading. The tiered JIT first compiles quickly (C1), gathers a profile, then recompiles the hottest code aggressively (C2). If an assumption turns out wrong, the JVM de-optimises and tries again.
- **What is a jar?** A zip of class files and resources with a manifest. An executable jar names its main class there, so `java -jar app.jar` works.
- **Classpath versus module path?** The classpath is a flat list of places to search. The module path reads module declarations and enforces what each may see.
- **What is UnsupportedClassVersionError?** You compiled with a newer JDK than the runtime. Compile with `--release 17` to target an older one safely.

## Primitives and references
### Worked example
```java
static void change(int n, int[] arr) {
    n = 99;          // local copy only
    arr[0] = 99;     // same array, caller sees it
    arr = new int[1]; // local variable now points elsewhere
}
```
After `change(a, data)`, `a` is unchanged and `data[0]` is 99.

### Follow-up questions
- **How is a ternary with mixed types risky?** `flag ? 1 : (Integer) null` unboxes and can throw.
- **What is integer division?** `7 / 2` is 3, and `-7 / 2` is -3 (towards zero). `%` keeps the sign of the left side.
- **Why can `char + char` be an int?** Arithmetic promotes byte, short and char to int.

## Wrapper classes and autoboxing
### Useful methods
`Integer.parseInt("42")` returns a primitive; `Integer.valueOf("42")` returns a wrapper. `Integer.compare(a, b)` avoids overflow. `Integer.MAX_VALUE`, `Integer.toBinaryString`, `Character.isDigit` are daily tools.

### Follow-up questions
- **What does parseInt do with bad text?** Throws `NumberFormatException`, so validate user input.
- **Is `Integer i = null; i == 0` safe?** No, comparing with a primitive unboxes and throws.
- **Why does `Long.valueOf(1).equals(1)` return false?** `equals` checks the type first, and 1 boxes to Integer.

## static, final and this
### Worked example
A utility class has only static methods, a private constructor and is final, so nobody can create or extend it.

```java
final class Maths {
    private Maths() {}
    static int square(int x) { return x * x; }
}
```

### Follow-up questions
- **Can you override a static method?** No, it is hidden; the reference type decides which runs.
- **Why is mutable static state a problem?** It is global: tests affect each other, threads race, and it can leak memory.
- **What is a blank final?** A final field assigned later, in every constructor.

## Access modifiers
### Follow-up questions
- **Can a constructor be private?** Yes: for singletons, utility classes and static factory methods.
- **Why can't a subclass in another package call `parentRef.protectedMethod()`?** protected access from a subclass must go through its own type or a subtype.
- **What do modules change?** A public type is visible outside its module only if the package is exported.
- **Is private safe from reflection?** Not fully: `setAccessible(true)` works within the same module or when the package is opened.

## String immutability and the string pool
### Worked example
```java
String s = "a";
s.concat("b");       // result thrown away
s = s.concat("b");   // now s is "ab"
```

### Follow-up questions
- **How many objects does `new String("x")` create?** Up to two: the pooled literal (if not already there) and the new heap object.
- **Can switch use strings?** Yes, since Java 7, using hashCode then equals.
- **equalsIgnoreCase or toLowerCase?** Prefer `equalsIgnoreCase`; `toLowerCase` without a Locale can surprise (the Turkish i).

## StringBuilder and StringBuffer
### Worked example
```java
var sb = new StringBuilder("level");
boolean palindrome = sb.reverse().toString().equals("level");
```

### Follow-up questions
- **What is the default capacity?** 16 characters; growth roughly doubles.
- **Why is `append(a + b)` wasteful?** It builds a temporary string first; call append twice.
- **How do you join with commas?** `String.join(",", list)` avoids the trailing comma problem.

## Class and object
### Kinds of nested class
- **Static nested:** no link to an outer instance.
- **Inner:** holds a hidden reference to the outer object (a classic leak source).
- **Local** and **anonymous:** declared inside a method.

### Follow-up questions
- **Shallow or deep copy?** A shallow copy shares referenced objects; a deep copy duplicates them. Prefer a copy constructor over `clone()`.
- **What is a singleton?** A class with exactly one instance; an enum is the safest way.

## Encapsulation
### Worked example
```java
final class Account {
    private long balance;
    void withdraw(long amount) {
        if (amount <= 0 || amount > balance) throw new IllegalStateException("not allowed");
        balance -= amount;
    }
}
```

### Follow-up questions
- **What is an invariant?** A condition that must always be true for the object.
- **What is tell-don't-ask?** Ask an object to do the work instead of pulling its data and deciding outside.
- **Why can a getter break encapsulation?** Returning a mutable list lets callers change internals.

## Inheritance
### Worked example of a trap
```java
class Base { Base() { hello(); } void hello() {} }
class Child extends Base {
    private String name = "x";
    @Override void hello() { System.out.println(name); }  // prints null
}
```

### Follow-up questions
- **Are private methods inherited?** They exist in the object but are not visible or overridable.
- **What is upcasting and downcasting?** Treating a child as its parent is always safe; the reverse needs a cast and may throw `ClassCastException`.
- **How do you stop inheritance?** `final` class, or `sealed` to allow only chosen types.

## Polymorphism: overloading and overriding
### Puzzle interviewers love
```java
void print(Object o) {}   void print(String s) {}
Object x = "hi";
print(x);                 // print(Object): overloads use the declared type
```

### Follow-up questions
- **What happens with `print(null)` when String and Integer overloads exist?** Compile error: ambiguous.
- **What is a covariant return?** An override returning a subtype of the parent's return type.
- **Why use @Override?** It turns a silent mistake into a compile error.

## Abstraction: abstract classes and interfaces
### Template method example
An abstract class fixes the order of steps and leaves one step open:

```java
abstract class Report {
    final void print() { header(); body(); }
    void header() { System.out.println("Report"); }
    abstract void body();
}
```

### Follow-up questions
- **Can an abstract class have a constructor?** Yes, called by subclasses.
- **Can an interface have state?** Only constants.
- **What is a marker interface?** One with no methods, such as `Serializable`.

## Composition over inheritance
### Decorator example
```java
interface Sender { void send(String m); }
record Logging(Sender next) implements Sender {
    public void send(String m) { System.out.println("sending"); next.send(m); }
}
```
Wrap any sender with logging without touching it, and stack retry or metrics the same way.

### Follow-up questions
- **Where does the JDK do this?** `java.io` streams and `Collections.unmodifiableList`.
- **How does Spring relate?** Dependency injection is composition wired for you.

## Object class: equals and hashCode
### What goes wrong without hashCode
Two equal points land in different buckets, so `set.contains` returns false even though `equals` would be true.

### Follow-up questions
- **instanceof or getClass in equals?** `getClass` is stricter; `instanceof` allows subclasses but then subclasses must not add state to equality.
- **Why use 31 in hand-written hashes?** An odd prime that spreads well and is cheap to compute.
- **How should JPA entities compare?** On a stable business key or id, carefully, since generated ids are null before saving.

## Immutable classes
### Full example
```java
public final class Order {
    private final List<String> items;
    public Order(List<String> items) { this.items = List.copyOf(items); }
    public List<String> items() { return items; }
}
```

### Follow-up questions
- **Which JDK classes are immutable?** String, wrappers, BigDecimal, BigInteger, java.time types.
- **Why is Date a problem field?** It is mutable, so copy it both ways, or use `Instant`.
- **Does immutability help the garbage collector?** Often: short-lived objects are cheap to collect.
