# Java Collections Framework — Part 1

> **Scope of this page:** `Iterable`, `Iterator`, `Collection`, `Collections`, `Queue`, `PriorityQueue`, `Comparable` / `Comparator`, `Deque`, `ArrayDeque`, `List`, `ArrayList`, `LinkedList`, `Vector`, `Stack`, `CopyOnWriteArrayList`.
> Sets and Maps (`HashSet`, `TreeSet`, `HashMap`, …) are covered in **`016 collections 2`**.

### Contents
1. [What is JCF and why it exists](#1-what-is-the-java-collections-framework-jcf)
2. [Hierarchy](#2-jcf-hierarchy)
3. [`Iterable`, `Iterator` & 3 ways to iterate](#3-iterable-iterator--3-ways-to-iterate)
4. [Fail-Fast vs Fail-Safe iterators](#4-fail-fast-vs-fail-safe-iterators)
5. [`Collection` interface methods](#5-collection-interface-methods)
6. [`Collection` vs `Collections`](#6-collection-vs-collections)
7. [`Queue` interface](#7-queue-interface)
8. [`PriorityQueue`](#8-priorityqueue)
9. [`Comparable` vs `Comparator`](#9-comparable-vs-comparator)
10. [`Deque` & `ArrayDeque`](#10-deque--arraydeque)
11. [`List` & `ArrayList`](#11-list--arraylist)
12. [`LinkedList`](#12-linkedlist)
13. [`Vector`](#13-vector-legacy)
14. [`Stack`](#14-stack-legacy)
15. [Master summary & complexity cheat sheet](#15-master-summary--complexity-cheat-sheet)
16. [Deep dive: `ArrayList` vs `LinkedList`](#16-deep-dive-arraylist-vs-linkedlist)
17. [Deep dive: `ArrayDeque` vs `LinkedList`](#17-deep-dive-arraydeque-vs-linkedlist)
18. [Which one should I pick?](#18-which-one-should-i-pick)
19. [Interview questions (by collection)](#19-interview-questions-by-collection)
20. [Predict-the-output drills](#20-predict-the-output-drills)

---

## 1. What is the Java Collections Framework (JCF)?

* **Added in Java 1.2**, lives in `java.util`.
* A **collection** is a group of individual objects treated as a single unit. JCF gives one unified architecture to **store, insert, update, delete, search and sort** data.
* **Why it exists:** before 1.2 Java only had `Array`, `Vector` and `Hashtable`, each with its own unrelated API (`arr[0] = 1`, `vector.addElement(1)`, `hashtable.put(k, v)`). There was no common parent type, so code could not be written against "any container".
* **What JCF fixed:** standard interfaces (`Collection`, `List`, `Queue`, `Set`, `Map`) where the **same method names** (`add`, `remove`, `contains`, `size`) work on every implementation. You program to the interface and swap the implementation freely.

```java
// Before JCF: every container had its own API
int[] arr = new int[4];
arr[0] = 1;

Vector<Integer> vector = new Vector<>();
vector.addElement(1);

// With JCF: one API, implementation is swappable
Collection<Integer> col = new ArrayList<>();   // could be ArrayDeque, HashSet, ...
col.add(1);
System.out.println(col.contains(1) + " " + col.size());   // true 1
```

---

## 2. JCF Hierarchy

![Java Collections Framework Hierarchy](jcf_hierarchy.svg)

**Key points**
1. **`Iterable<T>`** (`java.lang`, Java 1.5) is the root. It gives `iterator()`, `forEach()` (Java 8) and `spliterator()`. Anything `Iterable` works in a for-each loop.
2. **`Collection<E>`** (Java 1.2) extends `Iterable`. It is the parent of `List`, `Queue` and `Set`.
3. **`Map<K, V>` is a separate tree.** It is **not** a `Collection` and **not** `Iterable`, because it stores key-value pairs, not single elements. You iterate a map through its views: `keySet()`, `values()`, `entrySet()`.
4. **`LinkedList` sits in two branches**: it implements both `List` and `Deque`.
5. Java 21 inserted `SequencedCollection` between `Collection` and `List`/`Deque` (see `032 java 21 sequencedCollection`).

---

## 3. `Iterable`, `Iterator` & 3 Ways to Iterate

![How an Iterator walks a List](iterator_cursor.svg)

| `Iterator<E>` method | What it does |
| :--- | :--- |
| `boolean hasNext()` | Is there an element after the cursor? |
| `E next()` | Moves the cursor over one element and returns it (`NoSuchElementException` if none) |
| `void remove()` | Removes the element **last returned by `next()`**. Calling it twice in a row, or before `next()`, throws `IllegalStateException` |
| `forEachRemaining(Consumer)` | Java 8: run an action on all remaining elements |

```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

public class IterationDemo {
    public static void main(String[] args) {
        List<Integer> values = new ArrayList<>(List.of(1, 2, 3, 4));

        // 1. Iterator: the ONLY way that allows safe removal while looping
        System.out.println("--- Iterator ---");
        Iterator<Integer> it = values.iterator();
        while (it.hasNext()) {
            int val = it.next();
            System.out.println(val);
            if (val == 3) {
                it.remove();               // removes 3 safely
            }
        }

        // 2. Enhanced for-each (compiler turns it into an Iterator loop)
        System.out.println("--- for-each ---");
        for (int val : values) {
            System.out.println(val);
        }

        // 3. forEach + lambda (Java 8+)
        System.out.println("--- forEach(lambda) ---");
        values.forEach(val -> System.out.println(val));

        // Bonus: removeIf is the modern one-liner for "remove while iterating"
        values.removeIf(v -> v % 2 == 0);
        System.out.println("after removeIf(even): " + values);
    }
}
```

**Output**
```text
--- Iterator ---
1
2
3
4
--- for-each ---
1
2
4
--- forEach(lambda) ---
1
2
4
after removeIf(even): [1]
```

> **`Map` is not `Iterable`.** `for (var x : map)` does not compile. Use `for (Map.Entry<K, V> e : map.entrySet())`, `map.keySet()`, `map.values()` or `map.forEach((k, v) -> ...)`.

---

## 4. Fail-Fast vs Fail-Safe Iterators

![Fail-Fast vs Fail-Safe Iterators](fail_fast_vs_fail_safe.svg)

Changing a collection while you iterate over it can corrupt the traversal. Java's iterators handle this in one of two ways.

### 4.1 Fail-Fast (all of `java.util`: `ArrayList`, `LinkedList`, `HashMap`, `HashSet`, `TreeMap`, …)

* Works **directly on the live collection**.
* The collection keeps an `int modCount` that increases on every **structural** change (add/remove, not `set`).
* The iterator copies it as `expectedModCount` when created. Every `next()` checks `modCount == expectedModCount`. If they differ, it throws **`ConcurrentModificationException` (CME)**.
* `it.remove()` is safe because it updates `expectedModCount` itself.
* **Best-effort only.** CME is a bug detector, not a guarantee; never write logic that depends on it.

```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

public class FailFastExample {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>(List.of("Apple", "Banana", "Cherry"));

        Iterator<String> iterator = list.iterator();
        while (iterator.hasNext()) {
            String fruit = iterator.next();
            System.out.println("Processing: " + fruit);
            if (fruit.equals("Banana")) {
                list.add("Dragonfruit");      // structural change, modCount 3 -> 4
            }
        }
    }
}
```

**Output**
```text
Processing: Apple
Processing: Banana
Exception in thread "main" java.util.ConcurrentModificationException
    at java.base/java.util.ArrayList$Itr.checkForComodification(ArrayList.java)
    at java.base/java.util.ArrayList$Itr.next(ArrayList.java)
    at FailFastExample.main(FailFastExample.java:11)
```

**Safe ways to remove while iterating**
```java
// a) Iterator.remove()
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    if (it.next().equals("Banana")) it.remove();
}

// b) removeIf (Java 8+) - simplest
list.removeIf(f -> f.equals("Banana"));

// c) Loop backwards by index (no iterator involved)
for (int i = list.size() - 1; i >= 0; i--) {
    if (list.get(i).equals("Banana")) list.remove(i);
}
```

> **The famous quirk:** removing the **second-to-last** element inside a for-each does **not** throw.
> ```java
> List<String> l = new ArrayList<>(List.of("A", "B", "C"));
> for (String s : l) { if (s.equals("B")) l.remove(s); }
> System.out.println(l);   // [A, C]   no exception!
> ```
> After removing `B`, `size` drops to 2 and the cursor is already at 2, so `hasNext()` returns `false` and `next()` (which does the check) is never called. Removing `"A"` instead **does** throw CME.

### 4.2 Fail-Safe / Weakly Consistent (`java.util.concurrent`)

* **Snapshot iterators** (`CopyOnWriteArrayList`, `CopyOnWriteArraySet`): every write copies the whole internal array. The iterator keeps reading the old array, so it never sees the change and never throws.
* **Weakly consistent iterators** (`ConcurrentHashMap`, `ConcurrentLinkedQueue`, `ConcurrentLinkedDeque`): no copy; they traverse the live structure and **may or may not** show changes made after the iterator was created. Still no CME.

```java
import java.util.Iterator;
import java.util.concurrent.CopyOnWriteArrayList;

public class FailSafeExample {
    public static void main(String[] args) {
        CopyOnWriteArrayList<String> list =
                new CopyOnWriteArrayList<>(new String[]{"Apple", "Banana", "Cherry"});

        Iterator<String> iterator = list.iterator();
        while (iterator.hasNext()) {
            String fruit = iterator.next();
            System.out.println("Processing: " + fruit);
            if (fruit.equals("Banana")) {
                list.add("Dragonfruit");      // goes into a NEW array
            }
        }
        System.out.println("Final list: " + list);

        try {
            list.iterator().remove();         // snapshot iterators are read-only
        } catch (UnsupportedOperationException e) {
            System.out.println("COW iterator.remove() -> UnsupportedOperationException");
        }
    }
}
```

**Output**
```text
Processing: Apple
Processing: Banana
Processing: Cherry
Final list: [Apple, Banana, Cherry, Dragonfruit]
COW iterator.remove() -> UnsupportedOperationException
```

### 4.3 Comparison

| Feature | Fail-Fast | Fail-Safe / Weakly Consistent |
| :--- | :--- | :--- |
| Throws CME? | Yes (best-effort) | **Never** |
| Traverses | Live collection | Snapshot (COW) or live structure without checks |
| Detection | `modCount != expectedModCount` | None needed |
| Memory | No extra copy | COW copies the array on **every write** |
| Sees new elements? | N/A (fails) | COW: no · CHM: maybe |
| `iterator.remove()` | Supported | COW: `UnsupportedOperationException` · CHM: supported |
| Package | `java.util` | `java.util.concurrent` |
| Examples | `ArrayList`, `HashMap`, `HashSet` | `CopyOnWriteArrayList`, `ConcurrentHashMap` |

---

## 5. `Collection` Interface Methods

| Method | Since | Description |
| :--- | :--- | :--- |
| `int size()` | 1.2 | Number of elements |
| `boolean isEmpty()` | 1.2 | `true` if size is 0 |
| `boolean contains(Object o)` | 1.2 | Uses `equals()` (linear scan for lists) |
| `boolean containsAll(Collection<?> c)` | 1.2 | `true` if every element of `c` is present |
| `boolean add(E e)` | 1.2 | Adds; returns `false` if not changed (e.g. duplicate in a `Set`) |
| `boolean addAll(Collection<? extends E> c)` | 1.2 | Adds every element of `c` |
| `boolean remove(Object o)` | 1.2 | Removes **one** matching element |
| `boolean removeAll(Collection<?> c)` | 1.2 | Removes every element that is in `c` |
| `boolean retainAll(Collection<?> c)` | 1.2 | Keeps only elements that are in `c` (intersection) |
| `boolean removeIf(Predicate<? super E> p)` | 8 | Removes elements matching the predicate |
| `void clear()` | 1.2 | Removes everything |
| `Object[] toArray()` / `T[] toArray(T[] a)` | 1.2 | Copy into an array |
| `T[] toArray(IntFunction<T[]> gen)` | 11 | `list.toArray(String[]::new)` |
| `Iterator<E> iterator()` | 1.2 | From `Iterable` |
| `Stream<E> stream()` / `parallelStream()` | 8 | Stream pipeline |
| `boolean equals(Object o)` / `int hashCode()` | 1.2 | Contract defined by `List` / `Set` |

### The `remove(int)` vs `remove(Object)` trap in `List<Integer>`

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Stack;

public class CollectionMethodsDemo {
    public static void main(String[] args) {
        List<Integer> values = new ArrayList<>(List.of(2, 3, 4));

        System.out.println("size: " + values.size());              // 3
        System.out.println("isEmpty: " + values.isEmpty());        // false
        System.out.println("contains 5: " + values.contains(5));   // false

        values.add(5);                                             // [2, 3, 4, 5]

        // remove(int) -> treats the argument as an INDEX
        values.remove(3);                                          // removes index 3 (value 5)
        System.out.println("after remove(3): " + values);          // [2, 3, 4]

        // remove(Object) -> treats the argument as a VALUE
        values.remove(Integer.valueOf(3));                         // removes value 3
        System.out.println("after remove(Integer 3): " + values);  // [2, 4]

        Stack<Integer> other = new Stack<>();
        other.push(6); other.push(7); other.push(8);
        values.addAll(other);
        System.out.println("addAll: " + values);                   // [2, 4, 6, 7, 8]
        System.out.println("containsAll: " + values.containsAll(other)); // true

        values.retainAll(List.of(4, 6, 99));
        System.out.println("retainAll(4,6,99): " + values);        // [4, 6]

        values.removeAll(List.of(6));
        System.out.println("removeAll(6): " + values);             // [4]

        Integer[] arr = values.toArray(Integer[]::new);
        System.out.println("toArray length: " + arr.length);       // 1

        values.clear();
        System.out.println("clear -> isEmpty: " + values.isEmpty()); // true
    }
}
```

> **Why?** Overload resolution prefers an exact primitive match (`remove(int)`) over boxing (`remove(Object)`). Pass `Integer.valueOf(x)` or `(Integer) x` to remove by value.

---

## 6. `Collection` vs `Collections`

| | `Collection` | `Collections` |
| :--- | :--- | :--- |
| What | **Interface** `java.util.Collection` | **Utility class** `java.util.Collections` |
| Role | Parent of `List`, `Set`, `Queue` | Static helper algorithms and wrappers |
| Instantiable? | No (interface) | No (private constructor) |
| Typical methods | `add`, `remove`, `size`, `contains` | `sort`, `reverse`, `shuffle`, `max`, `min`, `frequency`, `binarySearch`, `unmodifiableList`, `synchronizedList`, `emptyList`, `nCopies` |

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class CollectionsUtilDemo {
    public static void main(String[] args) {
        List<Integer> values = new ArrayList<>(List.of(1, 3, 2, 4, 3));

        System.out.println("max: " + Collections.max(values));              // 4
        System.out.println("min: " + Collections.min(values));              // 1
        System.out.println("frequency(3): " + Collections.frequency(values, 3)); // 2

        Collections.sort(values);
        System.out.println("sorted: " + values);                            // [1, 2, 3, 3, 4]

        // binarySearch REQUIRES a sorted list
        System.out.println("binarySearch(4): " + Collections.binarySearch(values, 4)); // 4

        Collections.reverse(values);
        System.out.println("reversed: " + values);                          // [4, 3, 3, 2, 1]

        Collections.swap(values, 0, 4);
        System.out.println("swap(0,4): " + values);                         // [1, 3, 3, 2, 4]

        System.out.println("nCopies: " + Collections.nCopies(3, "hi"));     // [hi, hi, hi]

        List<Integer> readOnly = Collections.unmodifiableList(values);
        values.add(9);                         // change the backing list...
        System.out.println("view sees it: " + readOnly);                    // [1, 3, 3, 2, 4, 9]
        try {
            readOnly.add(10);
        } catch (UnsupportedOperationException e) {
            System.out.println("readOnly.add -> UnsupportedOperationException");
        }
    }
}
```

> **Unmodifiable ≠ immutable.** `Collections.unmodifiableList(x)` is a read-only *view*; changes to `x` still show through it. `List.of(...)` / `List.copyOf(...)` are truly immutable.

---

## 7. `Queue` Interface

![Queue vs Deque](queue_vs_deque.svg)

A `Queue` holds elements for processing, usually **FIFO**: insert at the **tail**, remove from the **head**. (`PriorityQueue` is the exception: it removes by priority.)

### The 6 core methods (2 flavours × 3 operations)

| Operation | Throws exception | Returns special value |
| :--- | :--- | :--- |
| **Insert** | `add(e)`: `IllegalStateException` if a bounded queue is full | `offer(e)`: returns `false` if full |
| **Remove head** | `remove()`: `NoSuchElementException` if empty | `poll()`: returns `null` if empty |
| **Examine head** | `element()`: `NoSuchElementException` if empty | `peek()`: returns `null` if empty |

```java
import java.util.ArrayDeque;
import java.util.NoSuchElementException;
import java.util.Queue;
import java.util.concurrent.ArrayBlockingQueue;

public class QueueDemo {
    public static void main(String[] args) {
        Queue<String> q = new ArrayDeque<>();
        q.offer("A");
        q.offer("B");
        q.offer("C");
        System.out.println(q);            // [A, B, C]
        System.out.println(q.peek());     // A   (not removed)
        System.out.println(q.poll());     // A   (removed)
        System.out.println(q);            // [B, C]

        q.clear();
        System.out.println(q.poll());     // null
        System.out.println(q.peek());     // null
        try {
            q.remove();
        } catch (NoSuchElementException e) {
            System.out.println("remove() on empty -> NoSuchElementException");
        }

        // add vs offer only differ on a BOUNDED queue
        Queue<Integer> bounded = new ArrayBlockingQueue<>(2);
        bounded.offer(1);
        bounded.offer(2);
        System.out.println("offer(3): " + bounded.offer(3));   // false
        try {
            bounded.add(3);
        } catch (IllegalStateException e) {
            System.out.println("add(3) -> " + e.getMessage());  // Queue full
        }
    }
}
```

**Implementations at a glance:** `ArrayDeque` (default choice), `LinkedList`, `PriorityQueue`, and in `java.util.concurrent`: `ArrayBlockingQueue`, `LinkedBlockingQueue`, `PriorityBlockingQueue`, `ConcurrentLinkedQueue`, `DelayQueue`.

---

## 8. `PriorityQueue`

![PriorityQueue as a binary min-heap](priority_queue_heap.svg)

* **Structure:** a **binary min-heap** stored in an `Object[]`. The smallest element (by natural order or a `Comparator`) is always at index 0.
* **Order guarantee:** only the **head** is guaranteed. `toString()` and iteration show **heap order, not sorted order**.
* **`null` not allowed** (`NullPointerException`).
* Elements must be `Comparable` **or** you pass a `Comparator`. Otherwise you get `ClassCastException` on insertion.
* **Not stable:** equal-priority elements come out in no guaranteed order.
* **Not thread-safe:** use `PriorityBlockingQueue`.

| Operation | Time |
| :--- | :--- |
| `offer` / `add` | O(log n) (sift up) |
| `poll` / `remove()` | O(log n) (sift down) |
| `peek` / `element` | O(1) |
| `remove(Object)` / `contains` | O(n) |
| `new PriorityQueue<>(collection)` | O(n) (heapify) |

### 8.1 Min-heap (default) and why printing is not sorted

```java
import java.util.PriorityQueue;

public class MinHeapDemo {
    public static void main(String[] args) {
        PriorityQueue<Integer> minPQ = new PriorityQueue<>();
        minPQ.add(5);
        minPQ.add(2);
        minPQ.add(8);
        minPQ.add(1);

        System.out.println("toString: " + minPQ);     // [1, 2, 8, 5]  heap order!
        System.out.println("peek: " + minPQ.peek());  // 1

        StringBuilder sb = new StringBuilder("poll order:");
        while (!minPQ.isEmpty()) {
            sb.append(' ').append(minPQ.poll());
        }
        System.out.println(sb);                       // poll order: 1 2 5 8
    }
}
```

### 8.2 Max-heap and the overflow trap

```java
import java.util.Collections;
import java.util.Comparator;
import java.util.PriorityQueue;

public class MaxHeapDemo {
    public static void main(String[] args) {
        // Correct ways
        PriorityQueue<Integer> maxPQ = new PriorityQueue<>(Comparator.reverseOrder());
        // also fine: new PriorityQueue<>(Collections.reverseOrder());
        // also fine: new PriorityQueue<>((a, b) -> Integer.compare(b, a));
        maxPQ.add(5); maxPQ.add(2); maxPQ.add(8); maxPQ.add(1);

        StringBuilder sb = new StringBuilder("max poll order:");
        while (!maxPQ.isEmpty()) sb.append(' ').append(maxPQ.poll());
        System.out.println(sb);                                  // max poll order: 8 5 2 1

        // Broken: subtraction overflows for extreme values
        PriorityQueue<Integer> bad = new PriorityQueue<>((a, b) -> b - a);
        bad.add(Integer.MIN_VALUE);
        bad.add(1);
        System.out.println("bad.peek(): " + bad.peek());          // -2147483648  (should be 1!)
    }
}
```

> `1 - Integer.MIN_VALUE` overflows to a **positive** number, so the comparator wrongly says `MIN_VALUE` is "bigger". Always use `Integer.compare` / `Comparator.reverseOrder()` in real code.

### 8.3 Custom objects with `Comparable`

```java
import java.util.PriorityQueue;

class Student implements Comparable<Student> {
    final String name;
    final int rank;

    Student(String name, int rank) { this.name = name; this.rank = rank; }

    @Override
    public int compareTo(Student other) {          // natural order: by name A-Z
        return this.name.compareTo(other.name);
    }

    @Override
    public String toString() { return name + "(" + rank + ")"; }
}

public class PQComparableDemo {
    public static void main(String[] args) {
        PriorityQueue<Student> pq = new PriorityQueue<>();
        pq.add(new Student("Charlie", 3));
        pq.add(new Student("Alice", 1));
        pq.add(new Student("Bob", 2));
        pq.add(new Student("Daniel", 4));

        while (!pq.isEmpty()) System.out.print(pq.poll() + " ");
        // Alice(1) Bob(2) Charlie(3) Daniel(4)
    }
}
```

### 8.4 Custom objects with a `Comparator` (several strategies)

```java
import java.util.Comparator;
import java.util.PriorityQueue;

class Employee {
    final String name;
    final String dept;

    Employee(String name, String dept) { this.name = name; this.dept = dept; }

    @Override
    public String toString() { return name + "/" + dept; }
}

public class PQComparatorDemo {
    public static void main(String[] args) {
        // Strategy 1: name Z -> A
        PriorityQueue<Employee> byNameDesc =
                new PriorityQueue<>(Comparator.comparing((Employee e) -> e.name).reversed());
        byNameDesc.add(new Employee("Zara", "IT"));
        byNameDesc.add(new Employee("John", "HR"));
        byNameDesc.add(new Employee("Alex", "Finance"));
        byNameDesc.add(new Employee("Mohit", "Engineering"));
        while (!byNameDesc.isEmpty()) System.out.print(byNameDesc.poll() + "  ");
        System.out.println();
        // Zara/IT  Mohit/Engineering  John/HR  Alex/Finance

        // Strategy 2: dept A -> Z, then shorter name first
        PriorityQueue<Employee> byDeptThenLen = new PriorityQueue<>(
                Comparator.comparing((Employee e) -> e.dept)
                          .thenComparingInt(e -> e.name.length()));
        byDeptThenLen.add(new Employee("Alexander", "IT"));
        byDeptThenLen.add(new Employee("Bob", "IT"));
        byDeptThenLen.add(new Employee("Charlie", "Finance"));
        while (!byDeptThenLen.isEmpty()) System.out.print(byDeptThenLen.poll() + "  ");
        // Charlie/Finance  Bob/IT  Alexander/IT
    }
}
```

### 8.5 Real use case: Top-K largest elements (classic interview problem)

Keep a **min-heap of size k**. The head is the smallest of the k largest seen so far, so anything smaller than it can be thrown away. Time **O(n log k)**, space **O(k)**.

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.PriorityQueue;

public class TopK {
    public static void main(String[] args) {
        int[] nums = {7, 2, 9, 4, 11, 5};
        int k = 3;

        PriorityQueue<Integer> minHeap = new PriorityQueue<>();
        for (int n : nums) {
            minHeap.offer(n);
            if (minHeap.size() > k) minHeap.poll();   // drop the smallest
        }

        System.out.println("k-th largest: " + minHeap.peek());   // 7
        List<Integer> top = new ArrayList<>(minHeap);
        top.sort(Comparator.reverseOrder());
        System.out.println("top " + k + ": " + top);             // top 3: [11, 9, 7]
    }
}
```

### 8.6 Real use case: task scheduler with a stable tie-break

```java
import java.util.Comparator;
import java.util.PriorityQueue;

public class TaskScheduler {
    record Task(String name, int priority, long seq) {}

    public static void main(String[] args) {
        long[] counter = {0};
        PriorityQueue<Task> tasks = new PriorityQueue<>(
                Comparator.comparingInt(Task::priority)      // 1 = most urgent
                          .thenComparingLong(Task::seq));    // FIFO among equals

        tasks.add(new Task("send-email", 2, counter[0]++));
        tasks.add(new Task("charge-card", 1, counter[0]++));
        tasks.add(new Task("write-log", 2, counter[0]++));
        tasks.add(new Task("fraud-check", 1, counter[0]++));

        while (!tasks.isEmpty()) System.out.println(tasks.poll().name());
        // charge-card
        // fraud-check
        // send-email
        // write-log
    }
}
```

---

## 9. `Comparable` vs `Comparator`

![Comparable vs Comparator](comparable_vs_comparator.svg)

### 9.1 How Java sorts
* `Arrays.sort(int[])` (primitives): **Dual-Pivot Quicksort**, O(n log n) average, not stable (stability is meaningless for primitives).
* `Arrays.sort(Object[])`, `Collections.sort(list)`, `list.sort(cmp)`: **TimSort** (merge sort + insertion sort), **stable**, O(n log n).
* Sorting objects that are neither `Comparable` nor given a `Comparator` throws `ClassCastException: X cannot be cast to java.lang.Comparable`.

### 9.2 The contract

| `compare(a, b)` returns | Meaning | Result |
| :--- | :--- | :--- |
| negative | a < b | `a` placed **before** `b` |
| zero | a == b | order kept (stable sort) |
| positive | a > b | `a` placed **after** `b` |

* Ascending: `(a, b) -> Integer.compare(a, b)`. Descending: `(a, b) -> Integer.compare(b, a)`.
* Must be **consistent**: `sgn(compare(a,b)) == -sgn(compare(b,a))` and transitive. Breaking this can make TimSort throw `IllegalArgumentException: Comparison method violates its general contract!`.

### 9.3 `Comparable<T>`: one natural order, inside the class

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

class Car implements Comparable<Car> {
    final String carName;
    final String carType;

    Car(String carName, String carType) { this.carName = carName; this.carType = carType; }

    @Override
    public int compareTo(Car other) {               // natural order: name A-Z
        return this.carName.compareTo(other.carName);
    }

    @Override
    public String toString() { return carName + ".." + carType; }
}

public class ComparableDemo {
    public static void main(String[] args) {
        List<Car> cars = new ArrayList<>(List.of(
                new Car("suv", "petrol"),
                new Car("sedan", "diesel"),
                new Car("hatchback", "cng")));

        Collections.sort(cars);                     // uses compareTo
        System.out.println(cars);                   // [hatchback..cng, sedan..diesel, suv..petrol]
    }
}
```

### 9.4 `Comparator<T>`: many orders, outside the class

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class ComparatorDemo {
    public static void main(String[] args) {
        List<Car> cars = new ArrayList<>(List.of(
                new Car("suv", "petrol"),
                new Car("sedan", "diesel"),
                new Car("hatchback", "cng")));

        cars.sort((a, b) -> b.carName.compareTo(a.carName));          // name Z-A
        System.out.println(cars);  // [suv..petrol, sedan..diesel, hatchback..cng]

        cars.sort(Comparator.comparing(c -> c.carType));               // type A-Z
        System.out.println(cars);  // [hatchback..cng, sedan..diesel, suv..petrol]

        cars.sort(Comparator.comparingInt((Car c) -> c.carName.length())
                            .reversed());                              // longest name first
        System.out.println(cars);  // [hatchback..cng, sedan..diesel, suv..petrol]
    }
}
```

### 9.5 Comparator building blocks (Java 8+)

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Comparator;
import java.util.List;

public class ComparatorChaining {
    record Emp(String name, String dept, int salary) {}

    public static void main(String[] args) {
        List<Emp> emps = new ArrayList<>(List.of(
                new Emp("Riya", "IT", 90_000),
                new Emp("Aman", "HR", 60_000),
                new Emp("Kabir", "IT", 120_000),
                new Emp("Zoya", "HR", 60_000)));

        // dept A-Z, then salary high-low, then name A-Z
        emps.sort(Comparator.comparing(Emp::dept)
                .thenComparing(Comparator.comparingInt(Emp::salary).reversed())
                .thenComparing(Emp::name));
        emps.forEach(System.out::println);
        // Emp[name=Aman, dept=HR, salary=60000]
        // Emp[name=Zoya, dept=HR, salary=60000]
        // Emp[name=Kabir, dept=IT, salary=120000]
        // Emp[name=Riya, dept=IT, salary=90000]

        // Handling nulls
        List<String> names = new ArrayList<>(Arrays.asList("bob", null, "amy"));
        names.sort(Comparator.nullsFirst(Comparator.naturalOrder()));
        System.out.println(names);   // [null, amy, bob]
    }
}
```

### 9.6 Multi-field `compareTo` written by hand

```java
import java.util.Arrays;

class Pair implements Comparable<Pair> {
    final String firstName;
    final String lastName;

    Pair(String f, String l) { this.firstName = f; this.lastName = l; }

    @Override
    public int compareTo(Pair other) {
        int byFirst = this.firstName.compareTo(other.firstName);
        return byFirst != 0 ? byFirst : this.lastName.compareTo(other.lastName);
    }

    @Override
    public String toString() { return "(" + firstName + ", " + lastName + ")"; }
}

public class PairDemo {
    public static void main(String[] args) {
        Pair[] arr = {
            new Pair("raj", "kashup"), new Pair("rahul", "singh"),
            new Pair("reshmi", "dubey"), new Pair("rahul", "jetli")
        };
        Arrays.sort(arr);
        System.out.println(Arrays.toString(arr));
        // [(rahul, jetli), (rahul, singh), (raj, kashup), (reshmi, dubey)]
    }
}
```

### 9.7 Differences

| | `Comparable` | `Comparator` |
| :--- | :--- | :--- |
| Package | `java.lang` | `java.util` |
| Method | `int compareTo(T o)` | `int compare(T o1, T o2)` |
| Where | Inside the class | Outside (lambda / separate class) |
| How many orders | One (natural order) | As many as you like |
| Need source access? | Yes | No (works on library classes) |
| Used by | `Collections.sort(list)`, `TreeSet`, `PriorityQueue()` | `list.sort(cmp)`, `new TreeSet<>(cmp)`, `new PriorityQueue<>(cmp)` |
| Examples in JDK | `String`, `Integer`, `LocalDate` | `String.CASE_INSENSITIVE_ORDER`, `Comparator.reverseOrder()` |

---

## 10. `Deque` & `ArrayDeque`

![ArrayDeque circular array](arraydeque_circular.svg)

* **Deque** = **D**ouble-**E**nded **Que**ue: insert, remove and examine at **both** ends.
* One interface, three roles: **Queue** (FIFO), **Stack** (LIFO) and Deque.
* **`ArrayDeque`** is a **circular resizable array** with `head` and `tail` indices. No node objects, no shifting.
  * Default capacity 16. When full it grows (**doubles while small**, **+50% once large** in Java 9+; Java 8 always doubled and kept power-of-two sizes).
  * **No `null` elements** (`NullPointerException`), because `poll()`/`peek()` use `null` to mean "empty".
  * Not thread-safe (use `ConcurrentLinkedDeque` / `LinkedBlockingDeque`).
  * No index access (`get(i)` does not exist).

### 10.1 Method table

| Operation | Head: throws | Head: special value | Tail: throws | Tail: special value |
| :--- | :--- | :--- | :--- | :--- |
| Insert | `addFirst(e)` | `offerFirst(e)` | `addLast(e)` | `offerLast(e)` |
| Remove | `removeFirst()` | `pollFirst()` | `removeLast()` | `pollLast()` |
| Examine | `getFirst()` | `peekFirst()` | `getLast()` | `peekLast()` |

| Queue method | Deque equivalent | | Stack method | Deque equivalent |
| :--- | :--- | :--- | :--- | :--- |
| `offer(e)` / `add(e)` | `offerLast` / `addLast` | | `push(e)` | `addFirst(e)` |
| `poll()` / `remove()` | `pollFirst` / `removeFirst` | | `pop()` | `removeFirst()` |
| `peek()` / `element()` | `peekFirst` / `getFirst` | | `peek()` | `peekFirst()` |

### 10.2 Using both ends

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class ArrayDequeDemo {
    public static void main(String[] args) {
        Deque<Integer> dq = new ArrayDeque<>();
        dq.offerLast(10);
        dq.offerLast(20);
        dq.offerFirst(5);
        System.out.println(dq);               // [5, 10, 20]
        System.out.println(dq.peekFirst());   // 5
        System.out.println(dq.peekLast());    // 20
        System.out.println(dq.pollLast());    // 20
        System.out.println(dq);               // [5, 10]

        dq.push(1);                           // same as addFirst
        System.out.println(dq);               // [1, 5, 10]
        System.out.println(dq.pop());         // 1

        // As a FIFO queue
        Deque<String> queue = new ArrayDeque<>();
        queue.offer("first"); queue.offer("second"); queue.offer("third");
        System.out.println(queue.poll());     // first

        // As a LIFO stack
        Deque<String> stack = new ArrayDeque<>();
        stack.push("first"); stack.push("second"); stack.push("third");
        System.out.println(stack.pop());      // third
        System.out.println(stack);            // [second, first]   top is printed FIRST

        try {
            stack.push(null);
        } catch (NullPointerException e) {
            System.out.println("ArrayDeque rejects null");
        }
    }
}
```

### 10.3 Real use case: balanced brackets (stack)

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class BalancedBrackets {
    static boolean isBalanced(String s) {
        Deque<Character> stack = new ArrayDeque<>();
        for (char c : s.toCharArray()) {
            switch (c) {
                case '(', '[', '{' -> stack.push(c);
                case ')' -> { if (stack.isEmpty() || stack.pop() != '(') return false; }
                case ']' -> { if (stack.isEmpty() || stack.pop() != '[') return false; }
                case '}' -> { if (stack.isEmpty() || stack.pop() != '{') return false; }
                default -> { }
            }
        }
        return stack.isEmpty();
    }

    public static void main(String[] args) {
        System.out.println(isBalanced("{[()]}"));   // true
        System.out.println(isBalanced("([)]"));     // false
        System.out.println(isBalanced("(("));       // false
    }
}
```

### 10.4 Real use case: sliding-window maximum (monotonic deque)

For every window of size `k`, print its max in **O(n)** total. The deque stores **indices** whose values are in decreasing order; the front is always the max of the current window.

```java
import java.util.ArrayDeque;
import java.util.Arrays;
import java.util.Deque;

public class SlidingWindowMax {
    static int[] maxSlidingWindow(int[] nums, int k) {
        int[] result = new int[nums.length - k + 1];
        Deque<Integer> dq = new ArrayDeque<>();          // holds indices
        for (int i = 0; i < nums.length; i++) {
            if (!dq.isEmpty() && dq.peekFirst() <= i - k) dq.pollFirst();     // out of window
            while (!dq.isEmpty() && nums[dq.peekLast()] < nums[i]) dq.pollLast(); // smaller = useless
            dq.offerLast(i);
            if (i >= k - 1) result[i - k + 1] = nums[dq.peekFirst()];
        }
        return result;
    }

    public static void main(String[] args) {
        int[] nums = {1, 3, -1, -3, 5, 3, 6, 7};
        System.out.println(Arrays.toString(maxSlidingWindow(nums, 3)));
        // [3, 3, 5, 5, 6, 7]
    }
}
```

### 10.5 Complexity

| Operation | `ArrayDeque` |
| :--- | :--- |
| add / remove / peek at either end | O(1) amortized |
| `contains`, `remove(Object)` | O(n) |
| Space | O(n) |

---

## 11. `List` & `ArrayList`

A `List` is an **ordered** collection with **index access** (0 to n-1) that **allows duplicates and nulls**.
Unlike a `Queue`, you can insert, read, replace and delete **anywhere** by index: `add(i, e)`, `get(i)`, `set(i, e)`, `remove(i)`, `indexOf(o)`, `lastIndexOf(o)`, `subList(a, b)`, `listIterator()`, `sort(cmp)`, `replaceAll(op)`.

### 11.1 How `ArrayList` grows

![ArrayList growth](arraylist_growth.svg)

* Backed by `Object[] elementData`. **Size** = elements stored; **capacity** = array length.
* `new ArrayList<>()` starts with an **empty shared array**. The first `add()` allocates capacity **10** (lazy, since Java 8).
* When full: `newCapacity = old + (old >> 1)` (about **1.5×**), then `Arrays.copyOf` (O(n)). So `add()` is **amortized O(1)**.
* `new ArrayList<>(n)` pre-sizes the array; `ensureCapacity(n)` grows it ahead of time; `trimToSize()` shrinks it to `size`.
* Implements `RandomAccess` (O(1) `get`).

### 11.2 `add()` vs `set()`

![add vs set](arraylist_add_vs_set.svg)

| | `add(e)` | `add(i, e)` | `set(i, e)` |
| :--- | :--- | :--- | :--- |
| Does | Appends at end | Inserts at `i`, shifts right | Overwrites at `i` |
| Size | +1 | +1 | unchanged |
| Returns | `true` | `void` | the **old** element |
| Time | amortized O(1) | O(n) | O(1) |
| Valid index | n/a | `0 <= i <= size` | `0 <= i < size` |

```java
import java.util.ArrayList;
import java.util.List;

public class AddVsSetExample {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        list.add("Apple");
        list.add("Banana");
        list.add("Cherry");
        System.out.println(list + " size=" + list.size());   // [Apple, Banana, Cherry] size=3

        list.add(1, "Blueberry");                             // shifts Banana, Cherry right
        System.out.println(list + " size=" + list.size());   // [Apple, Blueberry, Banana, Cherry] size=4

        String old = list.set(2, "Blackberry");               // overwrite, no shift
        System.out.println("replaced: " + old);               // replaced: Banana
        System.out.println(list + " size=" + list.size());   // [Apple, Blueberry, Blackberry, Cherry] size=4

        // Capacity is NOT size
        List<String> preSized = new ArrayList<>(10);           // capacity 10, size 0
        try {
            preSized.set(0, "Mango");                         // needs 0 <= i < size (0)
        } catch (IndexOutOfBoundsException e) {
            System.out.println("set(0) -> " + e.getMessage()); // Index 0 out of bounds for length 0
        }
        preSized.add(0, "Mango");                             // allowed: 0 <= i <= size
        System.out.println(preSized);                         // [Mango]
    }
}
```

### 11.3 Other everyday `List` operations

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class ListOpsDemo {
    public static void main(String[] args) {
        List<String> langs = new ArrayList<>(List.of("java", "go", "rust", "go", "kotlin"));

        System.out.println(langs.get(2));               // rust
        System.out.println(langs.indexOf("go"));        // 1
        System.out.println(langs.lastIndexOf("go"));    // 3
        System.out.println(langs.remove(0));            // java  (remove by index returns element)
        System.out.println(langs.remove("go"));         // true  (removes FIRST "go" only)
        System.out.println(langs);                      // [rust, go, kotlin]

        langs.replaceAll(String::toUpperCase);
        System.out.println(langs);                      // [RUST, GO, KOTLIN]

        langs.sort(Comparator.naturalOrder());
        System.out.println(langs);                      // [GO, KOTLIN, RUST]

        List<String> copy = new ArrayList<>(langs);     // independent shallow copy
        copy.add("SCALA");
        System.out.println(langs.size() + " vs " + copy.size()); // 3 vs 4
    }
}
```

### 11.4 Ways to create a list (and their traps)

| Created with | Size changeable? | `set()` allowed? | `null`? | Notes |
| :--- | :---: | :---: | :---: | :--- |
| `new ArrayList<>(...)` | yes | yes | yes | Normal mutable list |
| `Arrays.asList(a, b)` | **no** | yes | yes | Fixed size, **writes through** to the array |
| `List.of(a, b)` (Java 9) | no | no | **no** (NPE, even `contains(null)`) | Truly immutable |
| `List.copyOf(c)` (Java 10) | no | no | no | Immutable copy |
| `Collections.unmodifiableList(l)` | no | no | yes | Read-only **view**, reflects changes to `l` |
| `stream().toList()` (Java 16) | no | no | yes | Unmodifiable |

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class ListCreationTraps {
    public static void main(String[] args) {
        String[] arr = {"a", "b", "c"};
        List<String> fixed = Arrays.asList(arr);
        fixed.set(0, "z");
        System.out.println(arr[0]);                     // z  (write-through!)
        try {
            fixed.add("d");
        } catch (UnsupportedOperationException e) {
            System.out.println("Arrays.asList: cannot add/remove");
        }

        List<String> imm = List.of("a", "b");
        try {
            imm.set(0, "z");
        } catch (UnsupportedOperationException e) {
            System.out.println("List.of: immutable");
        }
        try {
            List.of("a", null);
        } catch (NullPointerException e) {
            System.out.println("List.of: no nulls");
        }

        // Primitive array trap
        int[] nums = {1, 2, 3};
        System.out.println(Arrays.asList(nums).size());        // 1  (a List<int[]>!)
        Integer[] boxed = {1, 2, 3};
        System.out.println(Arrays.asList(boxed).size());       // 3

        // Mutable copy - the usual fix
        List<String> mutable = new ArrayList<>(List.of("x", "y"));
        mutable.add("z");
        System.out.println(mutable);                           // [x, y, z]
    }
}
```

### 11.5 `ListIterator` and `subList`

![ListIterator and subList](list_iterator_traversal.svg)

`ListIterator<E>` extends `Iterator<E>` and adds:
* **backward traversal**: `hasPrevious()`, `previous()`
* **positions**: `nextIndex()`, `previousIndex()`
* **in-place edits**: `set(e)` (replace last returned), `add(e)` (insert at cursor)

```java
import java.util.ArrayList;
import java.util.List;
import java.util.ListIterator;

public class ListIteratorDemo {
    public static void main(String[] args) {
        List<Integer> list = new ArrayList<>(List.of(100, 200, 300));

        ListIterator<Integer> it = list.listIterator(list.size());  // cursor after last
        while (it.hasPrevious()) {
            int idx = it.previousIndex();
            int val = it.previous();
            System.out.println("index " + idx + " -> " + val);
            if (val == 200) it.set(-200);
        }
        System.out.println(list);

        ListIterator<Integer> fwd = list.listIterator();
        fwd.next();                 // 100
        fwd.add(150);               // inserted at cursor
        System.out.println(list);
    }
}
```

**Output**
```text
index 2 -> 300
index 1 -> 200
index 0 -> 100
[100, -200, 300]
[100, 150, -200, 300]
```

**`subList(from, to)` is a view of `[from, to)`, not a copy**

```java
import java.util.ArrayList;
import java.util.List;

public class SubListDemo {
    public static void main(String[] args) {
        List<Integer> master = new ArrayList<>(List.of(10, 20, 30, 40, 50));
        List<Integer> sub = master.subList(1, 4);    // [20, 30, 40]

        sub.set(0, 999);
        System.out.println(master);                 // [10, 999, 30, 40, 50]

        sub.clear();                                // handy: delete a range from master
        System.out.println(master);                 // [10, 50]

        List<Integer> sub2 = master.subList(0, 1);
        master.add(60);                             // structural change on the parent
        try {
            System.out.println(sub2);
        } catch (java.util.ConcurrentModificationException e) {
            System.out.println("sub2 is invalid after master changed -> CME");
        }

        List<Integer> safeCopy = new ArrayList<>(master.subList(0, 2));  // detach it
        System.out.println(safeCopy);               // [10, 50]
    }
}
```

---

## 12. `LinkedList`

![LinkedList nodes](linkedlist_nodes.svg)

* **Doubly linked list** of `Node<E>` objects (`prev`, `item`, `next`). The list keeps `first`, `last` and `size`.
* Implements **`List` and `Deque`**, so it is a list, queue and stack at once.
* **Fast:** add/remove at either end, O(1). Insert/remove **through an iterator that is already positioned**, O(1).
* **Slow:** `get(i)` / `set(i)` / `add(i, e)` are O(n) (walks from whichever end is closer).
* Allows `null`. Not thread-safe. Does **not** implement `RandomAccess`.

| Category | Methods |
| :--- | :--- |
| List | `add(e)`, `add(i, e)`, `get(i)`, `set(i, e)`, `remove(i)`, `remove(o)`, `indexOf`, `lastIndexOf` |
| Deque: head | `addFirst`, `offerFirst`, `getFirst`, `peekFirst`, `removeFirst`, `pollFirst` |
| Deque: tail | `addLast`, `offerLast`, `getLast`, `peekLast`, `removeLast`, `pollLast` |
| Queue | `offer`, `poll`, `peek`, `element`, `remove()` |
| Stack | `push(e)` = `addFirst`, `pop()` = `removeFirst` |
| Extras | `removeFirstOccurrence(o)`, `removeLastOccurrence(o)`, `descendingIterator()` |

> On an unbounded `LinkedList`, `offerFirst`/`offerLast` always return `true`. The `false` return only matters for capacity-bounded deques.

```java
import java.util.Iterator;
import java.util.LinkedList;

public class LinkedListDemo {
    public static void main(String[] args) {
        LinkedList<String> list = new LinkedList<>();
        list.add("Java");
        list.add("Python");
        list.add("C++");
        list.add(1, "Go");
        System.out.println("initial: " + list);                    // [Java, Go, Python, C++]

        list.addFirst("Rust");
        list.addLast("Kotlin");
        System.out.println("ends added: " + list);                 // [Rust, Java, Go, Python, C++, Kotlin]
        System.out.println(list.getFirst() + " " + list.getLast()); // Rust Kotlin

        System.out.println("removeFirst: " + list.removeFirst());  // Rust
        System.out.println("removeLast: " + list.removeLast());    // Kotlin

        System.out.println("get(2): " + list.get(2));              // Python  (O(n) walk)
        list.set(2, "TypeScript");
        System.out.println(list);                                  // [Java, Go, TypeScript, C++]

        list.push("Swift");                                        // stack push = addFirst
        System.out.println("pop: " + list.pop());                  // Swift

        list.add("Java");
        list.removeFirstOccurrence("Java");
        System.out.println(list);                                  // [Go, TypeScript, C++, Java]

        StringBuilder rev = new StringBuilder();
        Iterator<String> desc = list.descendingIterator();
        while (desc.hasNext()) rev.append(desc.next()).append(' ');
        System.out.println("reverse: " + rev.toString().trim());   // reverse: Java C++ TypeScript Go

        list.add(null);                                            // nulls are fine
        System.out.println(list.peekLast());                       // null  (ambiguous! value or empty?)
    }
}
```

**Where `LinkedList` actually shines: editing while iterating**

```java
import java.util.LinkedList;
import java.util.ListIterator;

public class LinkedListIteratorEdit {
    public static void main(String[] args) {
        LinkedList<Integer> nums = new LinkedList<>(java.util.List.of(1, 2, 3, 4, 5));
        ListIterator<Integer> it = nums.listIterator();
        while (it.hasNext()) {
            int n = it.next();
            if (n % 2 == 0) it.remove();       // O(1): just relinks neighbours
            else it.add(n * 10);               // O(1): inserts after n
        }
        System.out.println(nums);              // [1, 10, 3, 30, 5, 50]
    }
}
```

---

## 13. `Vector` (legacy)

* Same resizable-array idea as `ArrayList`, but **every method is `synchronized`**.
* Grows by **2×** by default, or by a fixed `capacityIncrement` if you pass one.
* Has a `capacity()` method (`ArrayList` does not) and legacy methods like `addElement`, `elementAt`, `elements()` (an `Enumeration`).
* Synchronizing each call does **not** make compound actions safe ("check then act" still races). Prefer `ArrayList`, or `CopyOnWriteArrayList` / `Collections.synchronizedList` when you need thread safety.

```java
import java.util.Enumeration;
import java.util.Vector;

public class VectorDemo {
    public static void main(String[] args) {
        Vector<Integer> v = new Vector<>();            // capacity 10
        for (int i = 0; i < 11; i++) v.add(i);
        System.out.println("capacity: " + v.capacity()); // 20  (doubled)

        Vector<Integer> stepped = new Vector<>(4, 3);  // initial 4, grow by 3
        for (int i = 0; i < 5; i++) stepped.add(i);
        System.out.println("capacity: " + stepped.capacity()); // 7

        Enumeration<Integer> e = stepped.elements();   // legacy iterator (no remove)
        StringBuilder sb = new StringBuilder();
        while (e.hasMoreElements()) sb.append(e.nextElement()).append(' ');
        System.out.println(sb.toString().trim());      // 0 1 2 3 4
    }
}
```

---

## 14. `Stack` (legacy)

![Stack LIFO](stack_lifo.svg)

* **LIFO**. `Stack extends Vector`, so it is synchronized **and** exposes index methods (`get(i)`, `insertElementAt`, `remove(i)`) that break the LIFO idea.
* The JDK docs recommend **`Deque<T> stack = new ArrayDeque<>()`** instead.

| Method | Returns | Notes |
| :--- | :--- | :--- |
| `push(E item)` | `E` | Adds on top |
| `pop()` | `E` | Removes top; `EmptyStackException` if empty |
| `peek()` | `E` | Reads top; `EmptyStackException` if empty |
| `empty()` | `boolean` | `true` if no elements (also `isEmpty()` from `Vector`) |
| `search(Object o)` | `int` | **1-based** distance from the top; `-1` if absent |

```java
import java.util.EmptyStackException;
import java.util.Stack;

public class StackDemo {
    public static void main(String[] args) {
        Stack<String> stack = new Stack<>();
        System.out.println("empty? " + stack.empty());          // true

        stack.push("Bottom Plate (1)");
        stack.push("Middle Plate (2)");
        stack.push("Top Plate (3)");
        System.out.println(stack);  // [Bottom Plate (1), Middle Plate (2), Top Plate (3)]  bottom printed first
        System.out.println("peek: " + stack.peek());            // Top Plate (3)

        System.out.println(stack.search("Top Plate (3)"));      // 1
        System.out.println(stack.search("Bottom Plate (1)"));   // 3
        System.out.println(stack.search("Unknown"));            // -1

        System.out.println("get(0): " + stack.get(0));          // Bottom Plate (1)  (Vector index)

        while (!stack.empty()) System.out.println("popped: " + stack.pop());
        // popped: Top Plate (3)
        // popped: Middle Plate (2)
        // popped: Bottom Plate (1)

        try {
            stack.pop();
        } catch (EmptyStackException e) {
            System.out.println("pop on empty -> EmptyStackException");
        }
    }
}
```

**Modern replacement**

| `Stack` | `ArrayDeque` |
| :--- | :--- |
| `push(x)` | `push(x)` |
| `pop()` (throws `EmptyStackException`) | `pop()` (throws `NoSuchElementException`) |
| `peek()` (throws when empty) | `peek()` (returns `null` when empty) |
| `empty()` | `isEmpty()` |
| `toString()` prints bottom to top | `toString()` prints **top to bottom** |
| synchronized | not synchronized (faster) |

---

## 15. Master Summary & Complexity Cheat Sheet

| Collection | Backing structure | Order | `null`? | Duplicates? | Thread-safe? | Concurrent alternative |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| `ArrayList` | Resizable array | Insertion | Yes | Yes | No | `CopyOnWriteArrayList`, `Collections.synchronizedList` |
| `LinkedList` | Doubly linked list | Insertion | Yes | Yes | No | `ConcurrentLinkedDeque` |
| `Vector` | Resizable array | Insertion | Yes | Yes | **Yes** | (is itself synchronized) |
| `Stack` | Resizable array (`Vector`) | LIFO | Yes | Yes | **Yes** | `ConcurrentLinkedDeque` |
| `ArrayDeque` | Circular array | Insertion (both ends) | **No** | Yes | No | `ConcurrentLinkedDeque`, `LinkedBlockingDeque` |
| `PriorityQueue` | Binary heap (array) | Priority (head only) | **No** | Yes | No | `PriorityBlockingQueue` |
| `CopyOnWriteArrayList` | Array copied on write | Insertion | Yes | Yes | **Yes** | (is itself concurrent) |

| Operation | `ArrayList` | `LinkedList` | `ArrayDeque` | `PriorityQueue` |
| :--- | :---: | :---: | :---: | :---: |
| `get(i)` | O(1) | O(n) | n/a | n/a |
| add at end | O(1)* | O(1) | O(1)* | O(log n) |
| add at front | O(n) | O(1) | O(1)* | n/a |
| add / remove in middle by index | O(n) | O(n) | n/a | n/a |
| remove head | O(n) | O(1) | O(1) | O(log n) |
| peek head | O(1) | O(1) | O(1) | O(1) |
| `contains` | O(n) | O(n) | O(n) | O(n) |

\* amortized (an occasional resize costs O(n)).

---

## 16. Deep Dive: `ArrayList` vs `LinkedList`

### 16.1 Memory layout

![ArrayList vs LinkedList memory](arraylist_vs_linkedlist_memory.svg)

* **`ArrayList`:** one contiguous `Object[]`. Sequential addresses mean the CPU prefetches the next cache line, so iteration is very fast.
* **`LinkedList`:** every element lives in its own `Node` at an arbitrary heap address. Walking the list is **pointer chasing** with frequent cache misses.

### 16.2 Time complexity

| Operation | `ArrayList` | `LinkedList` | Why |
| :--- | :---: | :---: | :--- |
| `get(i)` | **O(1)** | O(n) | address = base + i × refSize vs node-by-node walk |
| add / remove at end | O(1) amortized | O(1) | resize is rare (1.5× growth) |
| add / remove at index 0 | O(n) | **O(1)** | `System.arraycopy` shift vs pointer update |
| add / remove at index k | O(n) | O(n) | **trap:** LinkedList must first walk to k |
| `contains` | O(n) | O(n) | linear scan in both |
| iterate all | O(n), fast | O(n), slow | cache locality |

### 16.3 The myth: "LinkedList is faster for middle inserts"

1. **Finding the spot costs O(n).** Total = O(n) walk + O(1) relink = **O(n)**, the same big-O as `ArrayList`.
2. **Constants matter.** `ArrayList` jumps to `k` instantly and shifts with `System.arraycopy`, a bulk memory move the CPU is very good at. `LinkedList` takes a cache miss on almost every hop.
3. **Verdict:** in real benchmarks `ArrayList` usually wins even for middle inserts. `LinkedList` only wins when you are **already positioned** with a `ListIterator` and do many inserts/removes there (see section 12).

### 16.4 Memory footprint and GC

* **`ArrayList`:** overhead = unused slots × 4 or 8 bytes. One array object for the GC to track.
* **`LinkedList`:** each `Node` = object header (12–16 B) + 3 references (`item`, `prev`, `next`) = about **24–40 bytes extra per element**. A million elements means a million extra objects for the GC.

### 16.5 Interfaces

| | `ArrayList` | `LinkedList` |
| :--- | :---: | :---: |
| `RandomAccess` | Yes | No |
| `Deque` / `Queue` | No | Yes |
| `Cloneable`, `Serializable` | Yes | Yes |

---

## 17. Deep Dive: `ArrayDeque` vs `LinkedList`

> *"Both implement `Deque`. Why do the JDK docs say `ArrayDeque` is likely faster than `Stack` as a stack and faster than `LinkedList` as a queue?"*

| | `ArrayDeque` | `LinkedList` |
| :--- | :---: | :---: |
| Backing structure | Circular array | Doubly linked nodes |
| Allocation per insert | **None** (except on resize) | **1 `Node`** per element |
| Cache locality | Excellent | Poor |
| Memory overhead | Empty slots only | ~24–40 B per element |
| `null` elements | **Rejected (NPE)** | Allowed |
| Implements `List` (`get(i)`) | No | Yes |
| End operations | O(1) amortized | O(1) |
| Typical speed | Faster | Slower (allocation + GC churn) |
| Thread-safe | No | No |

**Why `ArrayDeque` forbids `null`:** `poll()`, `peek()`, `pollFirst()`, `peekLast()` return `null` to mean **"empty"**. If `null` could also be an element, a `null` result would be ambiguous. `LinkedList` allows it and inherits that ambiguity.

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.LinkedList;

public class NullInDeques {
    public static void main(String[] args) {
        Deque<String> ll = new LinkedList<>();
        ll.add(null);
        System.out.println(ll.poll() + ", size now " + ll.size());   // null, size now 0
        System.out.println(ll.poll() + ", size now " + ll.size());   // null, size now 0  <- which null was "empty"?

        Deque<String> ad = new ArrayDeque<>();
        try {
            ad.add(null);
        } catch (NullPointerException e) {
            System.out.println("ArrayDeque: NullPointerException");
        }
    }
}
```

---

## 18. Which One Should I Pick?

![Which collection to choose](choose_collection.svg)

**Rules of thumb**
* General list: **`ArrayList`**.
* Queue, stack or deque: **`ArrayDeque`**.
* "Always give me the smallest / most urgent": **`PriorityQueue`**.
* `LinkedList` only when you need nulls in a deque, one object that is both `List` and `Deque`, or heavy edits through a positioned `ListIterator`.
* Never `Vector` or `Stack` in new code.
* Shared between threads: `CopyOnWriteArrayList` (many reads, few writes), `ConcurrentLinkedDeque`, `ArrayBlockingQueue` / `LinkedBlockingQueue` (producer–consumer), `PriorityBlockingQueue`.

---

## 19. Interview Questions (by collection)

### 19.1 Framework, `Iterable` & `Iterator`

**Q1. Why doesn't `Map` extend `Collection`?**
`Collection` is about single elements (`add(E)`), while a map stores pairs (`put(K, V)`). Methods like `add(E)` or `iterator()` have no single obvious meaning for a map, so it gets its own interface and exposes `keySet()`, `values()` and `entrySet()` as collection views.

**Q2. How does the enhanced for-loop work internally?**
For an `Iterable`, the compiler rewrites it as `for (Iterator<T> it = x.iterator(); it.hasNext(); ) { T v = it.next(); ... }`. For arrays it becomes a plain index loop. That is why `list.remove()` inside a for-each causes CME: the hidden iterator detects it.

**Q3. `Iterator` vs `ListIterator` vs `Enumeration`?**

| | `Enumeration` | `Iterator` | `ListIterator` |
| :--- | :--- | :--- | :--- |
| Since | 1.0 (legacy) | 1.2 | 1.2 |
| Works on | `Vector`, `Hashtable` | any `Collection` | `List` only |
| Direction | forward | forward | forward **and** backward |
| Remove | no | `remove()` | `remove()`, `set()`, `add()` |
| Fail-fast | no | yes | yes |

**Q4. What is the difference between `Iterator.remove()` and `Collection.remove()` during iteration?**
`Iterator.remove()` removes the last returned element **and updates `expectedModCount`**, so iteration continues safely. `Collection.remove()` changes `modCount` behind the iterator's back, and the next `next()` throws CME.

**Q5. Can CME happen in a single-threaded program?**
Yes, and that is the most common case: modifying a list inside its own for-each loop. CME means "modified during iteration", not "modified by another thread".

**Q6. Is fail-fast behaviour guaranteed?**
No. The docs call it best-effort (the second-to-last removal quirk in section 4.1 is an example). Use it to find bugs, never as program logic.

**Q7. Fail-fast vs fail-safe in one line each?**
Fail-fast: iterates the live collection and throws CME on structural change (`ArrayList`, `HashMap`). Fail-safe: iterates a snapshot or tolerates change, never throws (`CopyOnWriteArrayList`, `ConcurrentHashMap`), at the cost of extra memory or possibly stale data.

### 19.2 `Collection` / `Collections`

**Q8. `Collection` vs `Collections`?**
`Collection` is the root interface for lists, sets and queues. `Collections` is a final utility class of static methods (`sort`, `reverse`, `max`, `unmodifiableList`, `synchronizedList`).

**Q9. Unmodifiable vs immutable?**
`Collections.unmodifiableList(list)` is a read-only **view**: you cannot change it through the view, but changes to the original list still show. `List.of()` / `List.copyOf()` are **immutable**: nobody can change them.

**Q10. Why does `list.remove(1)` on a `List<Integer>` remove the element at index 1 and not the value 1?**
Overload resolution picks `remove(int index)` (exact primitive match) before `remove(Object)` (needs boxing). Use `list.remove(Integer.valueOf(1))`.

**Q11. How do you make an `ArrayList` thread-safe?**
* `Collections.synchronizedList(list)`: one lock on every call. You must still wrap iteration in `synchronized (list) { ... }`.
* `CopyOnWriteArrayList`: lock-free reads and snapshot iteration; every write copies the array. Best for many reads and few writes (listeners, config).
* `Vector`: legacy, avoid.

### 19.3 `Queue` & `PriorityQueue`

**Q12. `add` vs `offer`, `remove` vs `poll`, `element` vs `peek`?**
Same operation; the first of each pair **throws** on failure (full / empty), the second returns a **special value** (`false` / `null`). `add` vs `offer` only differs on capacity-bounded queues.

**Q13. What data structure is a `PriorityQueue`, and what are its complexities?**
A binary min-heap in an array. `offer`/`poll` O(log n), `peek` O(1), `remove(Object)`/`contains` O(n), building from a collection O(n).

**Q14. Why does printing a `PriorityQueue` not show sorted output?**
`toString()` and the iterator walk the internal heap array in index order. A heap only guarantees `parent <= children`, not a fully sorted array. Only repeated `poll()` gives sorted order.

**Q15. How do you create a max-heap?**
`new PriorityQueue<>(Comparator.reverseOrder())` or `(a, b) -> Integer.compare(b, a)`. Avoid `(a, b) -> b - a`: it overflows for large negative or positive values.

**Q16. Can a `PriorityQueue` hold `null`? Custom objects without `Comparable`?**
No `null` (NPE). Custom objects need either `Comparable` or a `Comparator` passed to the constructor; otherwise the first comparison throws `ClassCastException`.

**Q17. Is `PriorityQueue` stable (FIFO among equal priorities)?**
No. Add a sequence number as a tie-breaker (section 8.6).

**Q18. How do you find the k largest elements of a huge stream?**
Min-heap of size k: offer each element; if size exceeds k, poll. O(n log k) time, O(k) memory (section 8.5). For the k smallest, use a max-heap of size k.

**Q19. Is `PriorityQueue` thread-safe?**
No. Use `PriorityBlockingQueue` (unbounded, blocking `take()`).

### 19.4 `Comparable` & `Comparator`

**Q20. `Comparable` vs `Comparator`?**
`Comparable.compareTo` lives inside the class and defines one natural order. `Comparator.compare` lives outside and you can have as many as you want, even for classes you cannot edit.

**Q21. If a class is `Comparable` and you also pass a `Comparator`, which wins?**
The `Comparator`. Natural order is only used when no comparator is supplied.

**Q22. What does "consistent with equals" mean, and why should you care?**
`compareTo(a, b) == 0` should hold exactly when `a.equals(b)`. Sorted collections (`TreeSet`, `TreeMap`) use the comparator **instead of** `equals()` to detect duplicates:
```java
Set<String> set = new TreeSet<>(Comparator.comparingInt(String::length));
set.add("cat");
set.add("dog");             // same length -> treated as a duplicate
System.out.println(set);    // [cat]
```

**Q23. What does "Comparison method violates its general contract!" mean?**
TimSort detected an inconsistent comparator (not antisymmetric or not transitive), for example one that uses random values or an overflowing subtraction.

**Q24. Which sort algorithm does Java use?**
Primitives: Dual-Pivot Quicksort (not stable). Objects: TimSort (stable, O(n log n), very fast on partly sorted data).

### 19.5 `Deque` & `ArrayDeque`

**Q25. Why is `ArrayDeque` preferred over `Stack`?**
`Stack` extends `Vector`: every call is synchronized (needless cost) and it exposes index methods (`get`, `insertElementAt`) that break LIFO. `ArrayDeque` is unsynchronized, faster and has a clean stack API.

**Q26. Why is `ArrayDeque` usually faster than `LinkedList` as a queue?**
No node allocation per insert, no GC churn, contiguous memory with good cache locality.

**Q27. Why can't `ArrayDeque` store `null`?**
`poll()`/`peek()` return `null` to signal "empty"; allowing `null` elements would make that ambiguous.

**Q28. How does `ArrayDeque` grow?**
When `head` meets `tail` after an insert, the array is full. Java 9+ grows it (doubling while small, +50% once large) and copies elements so they are contiguous again. Java 8 always doubled and kept the length a power of two so it could wrap with a bit mask.

**Q29. How do you iterate a deque from the tail?**
`deque.descendingIterator()`.

### 19.6 `ArrayList`

**Q30. Default capacity and growth?**
`new ArrayList<>()` starts with an empty array; the first `add` allocates **10**. When full, new capacity = `old + old/2` (1.5×), copied with `Arrays.copyOf`.

**Q31. Size vs capacity?**
Size is the number of elements; capacity is the backing array length. `new ArrayList<>(100)` has capacity 100 but size 0, so `set(0, x)` throws `IndexOutOfBoundsException`.

**Q32. What is `RandomAccess` and who uses it?**
A marker interface (no methods) meaning `get(i)` is fast. Algorithms like `Collections.binarySearch`, `shuffle` and `reverse` check `list instanceof RandomAccess` and choose an index loop or an iterator walk accordingly.

**Q33. `Arrays.asList` vs `List.of`?**
`Arrays.asList`: fixed size, `set` allowed, writes through to the array, allows nulls. `List.of`: fully immutable, rejects nulls (even `contains(null)` throws NPE).

**Q34. What does `Arrays.asList(new int[]{1, 2, 3}).size()` return?**
`1`. Generics cannot hold primitives, so `T` becomes `int[]` and you get a `List<int[]>` with one element. Use `Integer[]` or `IntStream.of(arr).boxed().toList()`.

**Q35. Is `subList` a copy?**
No, it is a view. Writes go to the parent. Structurally changing the parent afterwards makes the sublist throw CME. Wrap it in `new ArrayList<>(...)` to detach.

**Q36. Array vs `ArrayList`?**
Arrays have fixed length, can hold primitives, and are covariant (`Object[] o = new String[1]` compiles, then fails at runtime with `ArrayStoreException`). `ArrayList` resizes, holds only objects (boxing cost), is type-safe through generics, and has a rich API.

### 19.7 `LinkedList`

**Q37. Time complexity of `LinkedList.get(i)`?**
O(n). It walks from `first` if `i < size/2`, otherwise from `last`, so at most n/2 hops.

**Q38. When would you actually choose `LinkedList`?**
Many inserts/removes **through a `ListIterator`** that is already positioned; needing `null` in a deque; or one object that must be both `List` and `Deque`. Otherwise use `ArrayList` or `ArrayDeque`.

**Q39. Why is `LinkedList` memory-heavy?**
Every element is wrapped in a `Node` with a header and three references, so roughly 24–40 extra bytes per element plus extra GC work.

### 19.8 `Vector` & `Stack`

**Q40. `ArrayList` vs `Vector`?**
`Vector` is synchronized on every method, grows 2× (vs 1.5×), has `capacity()` and legacy `Enumeration`. `ArrayList` is unsynchronized and faster. Both are fail-fast.

**Q41. Does `Vector`'s synchronization make it thread-safe for real use?**
Only per call. `if (!v.contains(x)) v.add(x);` is two calls and can still race. You need external locking for compound actions, just like with `synchronizedList`.

**Q42. What does `Stack.search()` return?**
The 1-based distance from the top (top = 1), or `-1` if the element is absent.

**Q43. A `Stack` and an `ArrayDeque` both get `push(1), push(2), push(3)`. What does each print?**
`Stack`: `[1, 2, 3]` (bottom first, `Vector` order). `ArrayDeque`: `[3, 2, 1]` (head = top first).

---

## 20. Predict-the-Output Drills

Try each one before reading the answer.

**Drill 1**
```java
List<Integer> list = new ArrayList<>(List.of(10, 20, 30));
list.remove(1);
list.remove(Integer.valueOf(10));
System.out.println(list);
```
**Answer:** `[30]`. `remove(1)` removes index 1 (20); `remove(Integer.valueOf(10))` removes the value 10.

**Drill 2**
```java
PriorityQueue<Integer> pq = new PriorityQueue<>();
pq.add(3); pq.add(1); pq.add(2);
System.out.println(pq + " " + pq.poll() + " " + pq);
```
**Answer:** `[1, 3, 2] 1 [2, 3]`. The heap array is `[1, 3, 2]`; after `poll()` the last element (2) moves to the root and sifts down, leaving `[2, 3]`.

**Drill 3**
```java
List<String> l = new ArrayList<>(List.of("A", "B", "C"));
for (String s : l) {
    if (s.equals("A")) l.remove(s);
}
```
**Answer:** `ConcurrentModificationException`. After removing `A`, `hasNext()` is still true (cursor 1, size 2), and the next `next()` sees the changed `modCount`. (Removing `"B"` would not throw; see section 4.1.)

**Drill 4**
```java
Stack<Integer> s = new Stack<>();
Deque<Integer> d = new ArrayDeque<>();
for (int i = 1; i <= 3; i++) { s.push(i); d.push(i); }
System.out.println(s + " " + d + " " + s.peek() + " " + d.peek());
```
**Answer:** `[1, 2, 3] [3, 2, 1] 3 3`. Both have 3 on top; they only print in different orders.

**Drill 5**
```java
System.out.println(Arrays.asList(new int[]{1, 2, 3}).size());
System.out.println(Arrays.asList(1, 2, 3).size());
```
**Answer:** `1` then `3`. The first is a `List<int[]>`.

**Drill 6**
```java
List<Integer> master = new ArrayList<>(List.of(1, 2, 3, 4));
List<Integer> sub = master.subList(0, 2);
sub.add(99);
System.out.println(master);
master.add(5);
System.out.println(sub);
```
**Answer:** `[1, 2, 99, 3, 4]`, then `ConcurrentModificationException`. Adding through the view is fine and inserts into the parent; changing the parent directly invalidates the view.

**Drill 7**
```java
List<String> imm = List.of("a", "b");
System.out.println(imm.contains(null));
```
**Answer:** `NullPointerException`. Immutable `List.of` lists reject `null` even in queries.

**Drill 8**
```java
Deque<Integer> dq = new ArrayDeque<>();
dq.offerFirst(1); dq.offerLast(2); dq.offerFirst(3); dq.offerLast(4);
System.out.println(dq.pollLast() + " " + dq.pop() + " " + dq);
```
**Answer:** `4 3 [1, 2]`. The deque is `[3, 1, 2, 4]`; `pollLast()` takes 4, `pop()` takes the head 3.

**Drill 9**
```java
PriorityQueue<Integer> bad = new PriorityQueue<>((a, b) -> b - a);
bad.add(Integer.MIN_VALUE);
bad.add(1);
System.out.println(bad.peek());
```
**Answer:** `-2147483648`. `1 - Integer.MIN_VALUE` overflows to a positive number, so the "max-heap" thinks `MIN_VALUE` is bigger.

**Drill 10**
```java
Set<String> set = new TreeSet<>(Comparator.comparingInt(String::length));
set.addAll(List.of("cat", "dog", "horse", "cow"));
System.out.println(set);
```
**Answer:** `[cat, horse]`. The comparator says all 3-letter words are equal, so `dog` and `cow` are dropped as duplicates.
