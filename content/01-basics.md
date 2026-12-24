# Java basics

## JDK, JRE and JVM
~ A chef writes a recipe in a secret kitchen language. Any kitchen with the right robot cook can follow it.
* You write `.java` files; the compiler `javac` turns them into bytecode in `.class` files.
* The JVM runs bytecode. There is a different JVM for each operating system, but the bytecode is the same.
* JRE = JVM + standard libraries. JDK = JRE + developer tools such as javac, jar and jshell.
@flow Your file | javac | Bytecode | JVM | Computer
> You write a recipe in Java. :: *Your file: Hello.java
> The compiler reads it and checks for mistakes. :: *javac: Hello.java ; Your file
> It comes out as bytecode, the same on every computer. :: javac: ; *Bytecode: Hello.class
> The JVM loads the bytecode. :: Bytecode: ; *JVM: Hello.class
> The JVM turns it into instructions this machine understands. :: *Computer: Hello!
```java run
public class Main {
    public static void main(String[] args) {
        // Which JVM is cooking right now?
        System.out.println(System.getProperty("java.version"));
    }
}
```
Q: Why is Java called platform independent?
A: Source compiles to bytecode, which any platform's JVM can run. The JVM itself is platform dependent.
Q: What does the JIT compiler do?
A: It watches for code that runs often and compiles that bytecode into fast native code while the program runs.
! Write once, the JVM runs it anywhere.

## Primitives and references
~ A primitive is a coin in your pocket. A reference is a paper with the address of a toy box.
* Eight primitives: byte, short, int, long, float, double, char, boolean.
* A reference variable holds the location of an object, not the object.
* Java always passes by value. For objects, the value copied is the reference.
@boxes Stack | Heap
> int a = 5 puts the number itself on the stack. :: *Stack: a = 5
> new Toy() builds an object on the heap. :: *Heap: Toy(red)
> The variable t only holds the address. :: *Stack: a = 5, t → Toy
> Toy u = t copies the address, not the toy. :: *Stack: a = 5, t → Toy, u → Toy
> Paint the toy through u and t sees it too. :: *Heap: Toy(blue)
```java run
public class Main {
    static class Toy { String colour = "red"; }
    static void paint(Toy x) { x.colour = "blue"; x = new Toy(); } // the new Toy stays local
    public static void main(String[] args) {
        Toy t = new Toy();
        paint(t);
        System.out.println(t.colour); // blue
    }
}
```
Q: Is Java pass by reference?
A: No. It is pass by value; for objects the reference is copied, so you can change the object but not the caller's variable.
! You copy the address, never the house.

## Wrapper classes and autoboxing
~ Some shelves only accept gift boxes, so Java wraps your coin in a box for you.
* Integer, Long, Double and friends wrap primitives so they can live in collections.
* Autoboxing wraps; unboxing unwraps. Unboxing null throws NullPointerException.
* Integer values from -128 to 127 are cached, so == can fool you.
@flow int | box it | Integer cache | New object
> A small number like 100 is asked for. :: *int: 100
> Java boxes it. :: int: ; *box it: 100
> It is in the cache, so everyone shares one box. :: box it: ; *Integer cache: 100
> 1000 is outside the cache. :: *int: 1000
> A new box can be made each time, so == may be false. :: int: ; *New object: 1000 (A), 1000 (B)
```java run
public class Main {
    public static void main(String[] args) {
        Integer a = 100, b = 100, c = 1000, d = 1000;
        System.out.println(a == b);      // true: same cached box
        System.out.println(c == d);      // false with default settings
        System.out.println(c.equals(d)); // true: compares the value
    }
}
```
Q: Why did c == d print false?
A: == compares references, and values outside the cache are boxed into different objects. Use equals.
! Compare boxes with equals, not ==.

## static, final and this
~ static is the classroom clock shared by all; final is permanent ink; this means "me".
* static members belong to the class, not to each object.
* final variable: assigned once. final method: cannot be overridden. final class: cannot be extended.
* this refers to the current object.
@boxes Class Student | Object Asha | Object Ravi
> The class keeps one shared counter. :: *Class Student: count = 0
> Create Asha and the shared counter goes up. :: *Object Asha: name = Asha ; *Class Student: count = 1
> Create Ravi and the same counter goes up again. :: *Object Ravi: name = Ravi ; *Class Student: count = 2
> Each object has its own name but they share one count. :: *Class Student
```java run
public class Main {
    static class Student {
        static int count;          // one for the whole class
        final String name;         // set once
        Student(String name) { this.name = name; count++; }
    }
    public static void main(String[] args) {
        new Student("Asha");
        new Student("Ravi");
        System.out.println(Student.count);
    }
}
```
Q: Can a static method use this?
A: No. It is not called on any object.
Q: Is a final list unchangeable?
A: The variable cannot point elsewhere, but the list contents can still change.
! static is shared, final is fixed, this is me.

## Access modifiers
~ Your diary, your house, your family and the whole street can each see different things.
* private: same class only. No keyword: same package.
* protected: same package and subclasses. public: everyone.
@boxes Same class | Same package | Subclass elsewhere | Everyone
> private is your diary. :: *Same class: private
> No keyword is shared inside your house. :: *Same class: private, package ; *Same package: package
> protected also reaches your children who moved out. :: *Same class: private, package, protected ; *Same package: package, protected ; *Subclass elsewhere: protected
> public is a signboard on the street. :: *Same class: private, package, protected, public ; *Same package: package, protected, public ; *Subclass elsewhere: protected, public ; *Everyone: public
```java run
public class Main {
    static class Bank {
        private int balance;                       // hidden
        public void deposit(int x) { balance += x; }
        public int balance() { return balance; }
    }
    public static void main(String[] args) {
        Bank b = new Bank();
        b.deposit(50);
        System.out.println(b.balance());
    }
}
```
Q: Can a top-level class be private?
A: No. It is either public or package-private.
! Show only what others need.

# Strings

## String immutability and the string pool
~ A string is written in stone. To change a word you carve a new stone.
* String objects never change after creation.
* Literals are shared in the string pool.
* Immutability makes strings safe as map keys and safe between threads.
@boxes Variables | String pool | Heap
> a = "cat" puts cat in the pool. :: *String pool: cat ; *Variables: a → cat
> b = "cat" reuses the same stone. :: *Variables: a → cat, b → cat
> new String("cat") forces a separate copy on the heap. :: *Heap: cat copy ; Variables: a → cat, b → cat, c → copy
> a = a + "s" carves a new stone; cat stays. :: *Heap: cat copy, cats ; Variables: a → cats, b → cat, c → copy
```java run
public class Main {
    public static void main(String[] args) {
        String a = "cat", b = "cat", c = new String("cat");
        System.out.println(a == b);          // true
        System.out.println(a == c);          // false
        System.out.println(a == c.intern()); // true: the pooled one
    }
}
```
Q: Why is String immutable?
A: For pooling, security of file names and URLs, thread safety and a cached hash code.
! Strings never change; variables do.

## StringBuilder and StringBuffer
~ Instead of carving a new stone for every letter, use a whiteboard.
* StringBuilder is a changeable character buffer; fast, not thread safe.
* StringBuffer is the same with synchronized methods.
* Using + inside a loop creates many temporary strings.
@boxes Loop | Whiteboard | Result
> Start with an empty whiteboard. :: *Whiteboard: empty
> Write a. :: *Loop: a ; *Whiteboard: a
> Write b on the same board. :: *Loop: b ; *Whiteboard: a, b
> Write c. :: *Loop: c ; *Whiteboard: a, b, c
> Take one photo of the board: that is the final String. :: Loop: ; *Result: abc
```java run
public class Main {
    public static void main(String[] args) {
        StringBuilder sb = new StringBuilder();
        for (char ch = 'a'; ch <= 'c'; ch++) sb.append(ch);
        System.out.println(sb.reverse());
    }
}
```
Q: StringBuilder or StringBuffer?
A: StringBuilder normally. StringBuffer only if one buffer is truly shared by threads.
! Many edits need a builder.

# OOP in Java

## Class and object
~ A class is a cookie cutter; objects are the cookies.
* A class describes fields and methods.
* new creates an object and calls a constructor.
@flow Cookie cutter | new | Cookies
> One cutter is designed. :: *Cookie cutter: Dog
> new presses it into dough. :: *new: Dog()
> Out comes a cookie with its own name. :: new: ; *Cookies: Tommy
> Press again for another, separate cookie. :: *Cookies: Tommy, Bruno
```java run
public class Main {
    static class Dog {
        String name;
        Dog(String name) { this.name = name; }  // constructor
        void bark() { System.out.println(name + " says woof"); }
    }
    public static void main(String[] args) {
        new Dog("Tommy").bark();
        new Dog("Bruno").bark();
    }
}
```
Q: What if you write no constructor?
A: The compiler adds a default no-argument one. Writing any constructor removes it.
! Class is the plan, object is the thing.

## Encapsulation
~ A piggy bank: you use the slot, you never reach inside.
* Keep fields private and expose methods that protect the rules.
@flow You | deposit() | balance
> You want to add money. :: *You: 100
> You may only use the slot. :: You: ; *deposit(): 100
> The method checks it is positive, then stores it. :: deposit(): ; *balance: 100
> You try to add -50. :: *You: -50
> The guard says no and the balance is safe. :: You: ; *deposit(): rejected
```java run
public class Main {
    static class Piggy {
        private int money;
        void deposit(int x) {
            if (x <= 0) throw new IllegalArgumentException("positive only");
            money += x;
        }
    }
    public static void main(String[] args) {
        Piggy p = new Piggy();
        p.deposit(100);
        System.out.println(p.money);
    }
}
```
Q: Are getters and setters enough for encapsulation?
A: Not by themselves. The point is keeping rules inside the class; blind setters leak the state.
! Hide data, share behaviour.

## Inheritance
~ A puppy gets eyes and a tail from its parents, and learns new tricks of its own.
* extends gives a subclass the parent's non-private members.
* Java allows one parent class but many interfaces.
* The parent constructor runs first.
@flow Animal | Dog | Puppy
> Animals can eat. :: *Animal: eat()
> Dog extends Animal: it gets eat and adds bark. :: *Dog: eat(), bark()
> Puppy extends Dog and adds play. :: *Puppy: eat(), bark(), play()
```java run
public class Main {
    static class Animal { Animal() { System.out.println("animal"); } void eat() { System.out.println("munch"); } }
    static class Dog extends Animal { Dog() { super(); System.out.println("dog"); } }
    public static void main(String[] args) {
        new Dog().eat();
    }
}
```
Q: Why no multiple class inheritance?
A: To avoid the diamond problem, where two parents give different versions of the same method.
! "is a" means extends.

## Polymorphism: overloading and overriding
~ Say "speak" and the cat meows while the dog barks.
* Overloading: same name, different parameters, chosen at compile time.
* Overriding: subclass replaces a parent method, chosen at run time by the real object.
@boxes Variable type | Real object | What runs
> The label on the box says Animal. :: *Variable type: Animal
> Inside is a Dog. :: *Real object: Dog
> speak() looks at the real object. :: *What runs: Woof
> Swap in a Cat with the same label. :: *Real object: Cat ; *What runs: Meow
```java run
public class Main {
    static class Animal { String speak() { return "..."; } }
    static class Dog extends Animal { @Override String speak() { return "Woof"; } }
    static class Cat extends Animal { @Override String speak() { return "Meow"; } }
    public static void main(String[] args) {
        for (Animal a : new Animal[] { new Dog(), new Cat() }) System.out.println(a.speak());
    }
}
```
Q: Can static methods be overridden?
A: No. A static method with the same signature only hides the parent's.
! Overload at compile time, override at run time.

## Abstraction: abstract classes and interfaces
~ A TV remote: you press play without knowing the wires inside.
* An abstract class can hold state and constructors and cannot be created directly.
* An interface is a promise of behaviour; a class can implement many.
* Since Java 8 interfaces can have default and static methods.
@boxes Promise | Phone | Speaker
> The interface promises play(). :: *Promise: play()
> Phone signs the promise in its own way. :: *Phone: plays on screen
> Speaker signs it differently. :: *Speaker: plays out loud
> Your code only needs the promise, so either one works. :: *Promise: play() ; Phone: plays on screen
```java run
public class Main {
    interface Player { String play(); default String stop() { return "stopped"; } }
    static class Phone implements Player { public String play() { return "on screen"; } }
    public static void main(String[] args) {
        Player p = new Phone();
        System.out.println(p.play() + ", then " + p.stop());
    }
}
```
Q: Abstract class or interface?
A: Interface for a capability many unrelated classes share; abstract class to share state and code among close relatives.
! Depend on the promise, not the gadget.

## Composition over inheritance
~ A car is not an engine; a car has an engine.
* Composition builds a class from other objects and delegates to them.
* Parts can be swapped, unlike a parent class.
@boxes Garage | Car
> The car needs an engine. :: *Car: no engine ; *Garage: petrol, electric
> Fit the petrol engine. :: *Car: petrol ; Garage: electric
> Later swap to electric without rebuilding the car. :: *Car: electric ; *Garage: petrol
```java run
public class Main {
    interface Engine { String sound(); }
    record Car(Engine engine) { String start() { return engine.sound(); } }
    public static void main(String[] args) {
        System.out.println(new Car(() -> "vroom").start());
        System.out.println(new Car(() -> "hum").start());
    }
}
```
Q: When is inheritance right?
A: When the child truly is a kind of the parent and can replace it anywhere.
! "has a" beats "is a" for flexibility.

## Object class: equals and hashCode
~ Two identical tickets should open the same locker.
* Every class extends Object: equals, hashCode, toString.
* If two objects are equal they must have the same hash code.
* Break that and HashMap or HashSet cannot find your object.
@flow Key | hashCode | Locker | equals
> Look up the key P1. :: *Key: P1
> hashCode picks a locker number. :: *hashCode: 7
> Go to locker 7. :: *Locker: P1, P9
> equals finds the exact one inside. :: *equals: P1 ✓
```java run
import java.util.*;
public class Main {
    static final class Point {
        final int x;
        Point(int x) { this.x = x; }
        @Override public boolean equals(Object o) { return o instanceof Point p && p.x == x; }
        @Override public int hashCode() { return Integer.hashCode(x); }
    }
    public static void main(String[] args) {
        Set<Point> set = new HashSet<>();
        set.add(new Point(1));
        System.out.println(set.contains(new Point(1))); // true
    }
}
```
Q: Can unequal objects share a hash code?
A: Yes, that is a collision and it is allowed.
! Override both or neither.

## Immutable classes
~ A sealed letter: read it as often as you like, never edit it.
* Make the class final, fields private final, no setters.
* Copy mutable inputs in the constructor and do not hand out the originals.
@boxes Your list | Immutable Team | Caller
> You build a list of players. :: *Your list: Asha, Ravi
> Team keeps its own copy. :: *Immutable Team: copy of Asha and Ravi
> You change your list afterwards. :: *Your list: Asha, Ravi, Sam
> The team does not change. :: *Immutable Team
> A caller can look but not add. :: *Caller: read only
```java run
import java.util.*;
public class Main {
    record Team(List<String> players) { Team { players = List.copyOf(players); } }
    public static void main(String[] args) {
        List<String> mine = new ArrayList<>(List.of("Asha"));
        Team team = new Team(mine);
        mine.add("Sam");
        System.out.println(team.players()); // [Asha]
    }
}
```
Q: Are records automatically immutable?
A: Only shallowly. A mutable list inside a record can still change unless you copy it.
! Copy in, never leak out.
