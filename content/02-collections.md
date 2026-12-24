# Collections and generics

## The collections family
~ Different toy boxes: a row, a bag with no twins, a queue, and a dictionary.
* Collection splits into List (ordered, duplicates), Set (unique) and Queue or Deque.
* Map is separate: it stores key to value pairs.
@boxes List | Set | Queue | Map
> A List keeps order and allows twins. :: *List: a, b, a
> A Set refuses twins. :: *Set: a, b
> A Queue serves first come first. :: *Queue: 1st, 2nd
> A Map finds a value by its key. :: *Map: cat → meow
```java run
import java.util.*;
public class Main {
    public static void main(String[] args) {
        System.out.println(new ArrayList<>(List.of("a", "b", "a")));
        System.out.println(new LinkedHashSet<>(List.of("a", "b", "a")));
        System.out.println(new ArrayDeque<>(List.of(1, 2)).poll());
        System.out.println(Map.of("cat", "meow").get("cat"));
    }
}
```
Q: Is Map part of Collection?
A: No. It is part of the collections framework but does not extend Collection.
! Pick the box by the question you will ask it.

## ArrayList and LinkedList
~ ArrayList is numbered seats in a cinema. LinkedList is children holding hands.
* ArrayList: array inside, fast get by index, grows by about half when full.
* LinkedList: nodes with links, cheap insert at the ends, slow get by index.
* In practice ArrayList is usually faster.
@boxes Array of seats | Bigger array
> Seats 0 to 2 fill up. :: *Array of seats: A, B, C
> Seat D arrives but there is no room. :: *Array of seats: A, B, C ; *Bigger array: empty
> Everyone moves to a bigger row. :: *Array of seats: ; *Bigger array: A, B, C
> D sits down. :: *Bigger array: A, B, C, D
```java run
import java.util.*;
public class Main {
    public static void main(String[] args) {
        List<Integer> list = new ArrayList<>(2);  // starting capacity
        for (int i = 0; i < 5; i++) list.add(i);  // grows by itself
        System.out.println(list.get(3));          // O(1)
    }
}
```
Q: Cost of add at the end of an ArrayList?
A: Amortised O(1); a single add that resizes is O(n).
! Index reads favour ArrayList.

## HashMap internals
~ A wall of lockers: the key's hash says which locker to open.
* An array of buckets; the index comes from the hash.
* Colliding keys chain in a list, which becomes a tree after 8 entries when the table has at least 64 buckets.
* It resizes when size passes capacity times 0.75.
@flow Key | hash | Bucket 1 | Bucket 2
> Put Ravi. :: *Key: Ravi
> Hash the key. :: *hash: bucket 2
> Drop it in bucket 2. :: Key: ; *Bucket 2: Ravi
> Put Asha; she goes to bucket 1. :: *Key: Asha ; *hash: bucket 1 ; *Bucket 1: Asha
> Sam also hashes to bucket 2: a collision, so he joins the chain. :: *Key: Sam ; *hash: bucket 2 ; *Bucket 2: Ravi, Sam
```java run
import java.util.*;
public class Main {
    public static void main(String[] args) {
        Map<String, Integer> marks = new HashMap<>();
        marks.put("Ravi", 80);
        marks.merge("Ravi", 5, Integer::sum);      // add to existing
        marks.putIfAbsent("Asha", 90);
        System.out.println(marks.get("Ravi") + " " + marks.getOrDefault("Sam", 0));
    }
}
```
Q: Why are mutable keys dangerous?
A: If the hash changes after insertion, the map looks in the wrong bucket.
Q: How many null keys?
A: One in HashMap. ConcurrentHashMap allows none.
! Hash picks the bucket, equals picks the entry.

## HashSet, LinkedHashMap and TreeMap
~ Three notebooks: messy but quick, in the order you wrote, and in ABC order.
* HashSet is a HashMap that only cares about keys.
* LinkedHashMap keeps insertion or access order.
* TreeMap keeps keys sorted using a red-black tree, O(log n).
@boxes Inserted | HashMap | LinkedHashMap | TreeMap
> Insert zoo, ant, cat. :: *Inserted: zoo, ant, cat
> HashMap promises no order. :: *HashMap: cat, zoo, ant
> LinkedHashMap remembers your order. :: *LinkedHashMap: zoo, ant, cat
> TreeMap sorts them. :: *TreeMap: ant, cat, zoo
```java run
import java.util.*;
public class Main {
    public static void main(String[] args) {
        TreeMap<Integer, String> t = new TreeMap<>(Map.of(30, "c", 10, "a", 20, "b"));
        System.out.println(t);
        System.out.println(t.ceilingKey(15)); // next key >= 15
    }
}
```
Q: How would you build an LRU cache quickly?
A: A LinkedHashMap in access order, overriding removeEldestEntry.
! Hash for speed, Linked for order, Tree for sorting.

## ConcurrentHashMap
~ Many cashiers, each with their own counter, instead of one long queue.
* Thread safe without locking the whole map: it uses CAS and locks single buckets.
* Reads do not block.
* Use compute and merge for atomic updates.
@boxes Thread A | Thread B | Bucket 1 | Bucket 2
> A writes to bucket 1 and locks only that. :: *Thread A: writing ; *Bucket 1: locked
> B writes to bucket 2 at the same time. :: *Thread B: writing ; *Bucket 2: locked
> Both finish; nobody waited. :: Thread A: done ; Thread B: done ; *Bucket 1: x ; *Bucket 2: y
```java run
import java.util.concurrent.*;
public class Main {
    public static void main(String[] args) throws Exception {
        var map = new ConcurrentHashMap<String, Integer>();
        try (var pool = Executors.newFixedThreadPool(4)) {
            for (int i = 0; i < 1000; i++) pool.submit(() -> map.merge("hits", 1, Integer::sum));
        }
        System.out.println(map.get("hits")); // 1000
    }
}
```
Q: Is get then put safe?
A: No, another thread can slip between them. Use merge or compute.
! Lock the drawer, not the whole cupboard.

## Iterators and fail-fast
~ You are counting sweets and someone adds one; you shout "start again!"
* java.util iterators throw ConcurrentModificationException if the list changes underneath.
* Use iterator.remove or removeIf.
* Concurrent collections give weakly consistent iterators that do not throw.
@boxes Iterator | List
> The iterator starts counting. :: *Iterator: at 0 ; *List: 1, 2, 3
> Someone removes through the list itself. :: *List: 1, 3
> The iterator notices and throws. :: *Iterator: exception!
> removeIf does it safely. :: *Iterator: safe ; *List: 1, 3
```java run
import java.util.*;
public class Main {
    public static void main(String[] args) {
        List<Integer> n = new ArrayList<>(List.of(1, 2, 3, 4));
        n.removeIf(x -> x % 2 == 0);
        System.out.println(n);
    }
}
```
Q: Is fail-fast guaranteed?
A: No, it is best effort and meant for finding bugs.
! Change through the iterator, not behind it.

## Comparable and Comparator
~ Children line up by height; the teacher may choose by name instead.
* Comparable: the class's own natural order with compareTo.
* Comparator: a separate, swappable order.
@boxes Line | By age | By name
> Three children arrive. :: *Line: Zoya 7, Amit 9, Meera 8
> Sort by age. :: *By age: Zoya 7, Meera 8, Amit 9
> A different rule, sort by name. :: *By name: Amit 9, Meera 8, Zoya 7
```java run
import java.util.*;
public class Main {
    record Kid(String name, int age) {}
    public static void main(String[] args) {
        var kids = new ArrayList<>(List.of(new Kid("Zoya", 7), new Kid("Amit", 9)));
        kids.sort(Comparator.comparingInt(Kid::age).thenComparing(Kid::name));
        System.out.println(kids);
    }
}
```
Q: Why not return a - b in compare?
A: It can overflow. Use Integer.compare.
! Comparable is built in, Comparator is chosen.

## PriorityQueue
~ A hospital queue: the sickest goes first, not the earliest.
* A binary heap: offer and poll are O(log n), peek is O(1).
* Min first by default.
@boxes Arrives | Heap | Served
> 5 arrives. :: *Arrives: 5 ; *Heap: 5
> 2 arrives and climbs to the top. :: *Arrives: 2 ; *Heap: 2, 5
> 8 arrives and waits. :: *Arrives: 8 ; *Heap: 2, 5, 8
> poll serves the smallest. :: Arrives: ; Heap: 5, 8 ; *Served: 2
```java run
import java.util.*;
public class Main {
    public static void main(String[] args) {
        var max = new PriorityQueue<Integer>(Comparator.reverseOrder());
        max.addAll(List.of(5, 2, 8));
        System.out.println(max.poll()); // 8
    }
}
```
Q: Is iterating a PriorityQueue sorted?
A: No. Only poll gives elements in order.
! Peek is free, poll reshuffles.

## Generics and type erasure
~ A label on the box: "cars only". The label is checked when packing, then peeled off.
* Generics catch wrong types at compile time.
* Types are erased at run time.
* PECS: producer extends, consumer super.
@flow Source code | Compiler | Run time
> You declare a list of String. :: *Source code: List<String>
> The compiler blocks a number. :: *Compiler: 42 rejected
> After compiling the label is gone. :: *Run time: just List
```java run
import java.util.*;
public class Main {
    static double sum(List<? extends Number> from) {   // producer
        double total = 0;
        for (Number n : from) total += n.doubleValue();
        return total;
    }
    public static void main(String[] args) {
        System.out.println(sum(List.of(1, 2.5)));
        System.out.println(new ArrayList<String>().getClass() == new ArrayList<Integer>().getClass()); // true
    }
}
```
Q: Why no new T()?
A: T is erased, so the JVM does not know which class to build. Pass a Supplier.
! Checked at compile time, forgotten at run time.

# Exceptions

## Checked and unchecked exceptions
~ Some accidents you must plan for before leaving home; others are your own silly mistakes.
* Throwable splits into Error and Exception.
* Checked: must be caught or declared, such as IOException.
* Unchecked: RuntimeException and its children, usually bugs.
@boxes Throwable | Error | Checked | Unchecked
> Everything throwable starts here. :: *Throwable: the parent
> Errors are serious JVM troubles. :: *Error: OutOfMemoryError
> Checked ones force you to plan. :: *Checked: IOException
> Unchecked ones point at bugs. :: *Unchecked: NullPointerException
```java run
public class Main {
    static class NoMoney extends Exception { NoMoney(String m) { super(m); } }  // checked
    static void pay(int x) throws NoMoney { if (x > 10) throw new NoMoney("only 10 rupees"); }
    public static void main(String[] args) {
        try { pay(20); } catch (NoMoney e) { System.out.println(e.getMessage()); }
    }
}
```
Q: throw or throws?
A: throw raises an exception now; throws announces that a method might.
! Recoverable: checked. Bug: unchecked.

## try, finally and try-with-resources
~ Whatever happens during play, you put the toys away.
* finally runs whether or not an exception happens.
* try-with-resources closes AutoCloseable objects in reverse order.
@flow try | catch | finally
> Open the box and start playing. :: *try: open
> Something breaks. :: try: ; *catch: handle it
> Tidy up no matter what. :: catch: ; *finally: close
```java run
public class Main {
    record Box(String n) implements AutoCloseable {
        public void close() { System.out.println("close " + n); }
    }
    public static void main(String[] args) {
        try (var a = new Box("a"); var b = new Box("b")) {
            throw new RuntimeException("boom");
        } catch (RuntimeException e) {
            System.out.println("caught " + e.getMessage()); // after b and a closed
        }
    }
}
```
Q: Does return skip finally?
A: No. finally still runs, and a return inside finally would override the earlier one, so avoid it.
! Open in try, and closing takes care of itself.
