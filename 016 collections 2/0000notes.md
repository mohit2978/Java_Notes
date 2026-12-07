# Java Collections Framework — Part 2 (Maps & Sets)

> **Scope of this page:** `Map`, `Map.Entry`, `HashMap` internals, `equals()`/`hashCode()`, `LinkedHashMap` & LRU cache, `TreeMap` / `NavigableMap`, `Hashtable`, `ConcurrentHashMap`, `EnumMap`, `IdentityHashMap`, `WeakHashMap`, `Set`, `HashSet`, `LinkedHashSet`, `TreeSet`, `EnumSet`.
> Lists, queues, iterators and `Comparable`/`Comparator` are covered in **`015 colllections1`**.

### Contents
1. [Why `Map` is not a `Collection`](#1-why-map-is-not-a-collection)
2. [Hierarchy](#2-map--set-hierarchy)
3. [`Map` methods, views & iteration](#3-map-methods-views--iteration)
4. [`HashMap` internals](#4-hashmap-internals)
5. [The `equals()` / `hashCode()` contract](#5-the-equals--hashcode-contract)
6. [`LinkedHashMap` & LRU cache](#6-linkedhashmap--lru-cache)
7. [`TreeMap`, `SortedMap`, `NavigableMap`](#7-treemap-sortedmap-navigablemap)
   - [7.3 `HashMap` vs `LinkedHashMap` vs `TreeMap` (animated dry run)](#73-hashmap-vs-linkedhashmap-vs-treemap-animated-dry-run)
8. [Other maps: `Hashtable`, `EnumMap`, `IdentityHashMap`, `WeakHashMap`](#8-other-maps)
9. [`ConcurrentHashMap` & thread safety](#9-concurrenthashmap--thread-safety)
10. [`Set` & `HashSet` internals](#10-set--hashset-internals)
11. [`LinkedHashSet`, `TreeSet`, `EnumSet`](#11-linkedhashset-treeset-enumset)
12. [How `HashSet` guarantees uniqueness (interview walkthrough)](#12-how-hashset-guarantees-uniqueness)
13. [Coding question: implement your own `HashSet`](#13-coding-question-implement-your-own-hashset)
14. [Master summary & complexity cheat sheet](#14-master-summary--complexity-cheat-sheet)
15. [Which one should I pick?](#15-which-one-should-i-pick)
16. [Interview questions (by collection)](#16-interview-questions-by-collection)
17. [Predict-the-output drills](#17-predict-the-output-drills)

---

## 1. Why `Map` is NOT a `Collection`

> **Classic interview question:** *Why doesn't `Map` extend `Collection` or `Iterable`?*

* **Different contracts.** A `Collection<E>` is a bag of **single elements** (`add(E)`, `contains(Object)`). A `Map<K, V>` is a set of **key → value pairs** (`put(K, V)`, `get(Object key)`).
* **Methods don't fit.** What would `add(e)` mean for a map: add a key, a value, or a pair? Keys are unique, values may repeat; `Collection` has no way to express that.
* **Iteration is ambiguous.** Iterate keys, values, or pairs? Instead of picking one, `Map` exposes three **views** that *are* collections:
  1. `keySet()` gives a `Set<K>`
  2. `values()` gives a `Collection<V>`
  3. `entrySet()` gives a `Set<Map.Entry<K, V>>`

So `for (var x : map)` does not compile, but `for (var e : map.entrySet())` does.

---

## 2. Map & Set Hierarchy

![Map and Set hierarchy](map_set_hierarchy.svg)

| Implementation | Backed by | Order | `null` key / value | Thread-safe |
| :--- | :--- | :--- | :--- | :--- |
| `HashMap` | Bucket array + list/tree | None | 1 null key, many null values | No |
| `LinkedHashMap` | `HashMap` + doubly linked list | Insertion or access | Yes / Yes | No |
| `TreeMap` | Red-black tree | Sorted by key | **No** / Yes | No |
| `Hashtable` (legacy) | Synchronized bucket array | None | **No / No** | Yes (one lock) |
| `ConcurrentHashMap` | Bucket array + CAS / per-bucket locks | None | **No / No** | Yes (fine-grained) |
| `EnumMap` | Array indexed by `ordinal()` | Enum declaration order | No / Yes | No |

Every `Set` is a thin wrapper around a `Map`: `HashSet` uses a `HashMap`, `LinkedHashSet` uses a `LinkedHashMap`, `TreeSet` uses a `TreeMap`. Learn the maps and you know the sets.

---

## 3. `Map` Methods, Views & Iteration

### 3.1 Core methods

| Method | Returns | Notes |
| :--- | :--- | :--- |
| `put(K, V)` | `V` | Returns the **previous** value, or `null` if the key was new |
| `get(Object key)` | `V` | `null` if absent **or** if the value is `null` |
| `getOrDefault(key, def)` | `V` | `def` only if the key is **absent** (a key mapped to `null` returns `null`) |
| `containsKey(key)` / `containsValue(v)` | `boolean` | `containsValue` is O(n) |
| `remove(key)` | `V` | Removed value or `null` |
| `remove(key, value)` | `boolean` | Removes only if currently mapped to `value` |
| `replace(key, value)` / `replace(key, old, new)` | `V` / `boolean` | Only if the key exists (and matches `old`) |
| `putAll(map)`, `clear()`, `size()`, `isEmpty()` | | |
| `keySet()`, `values()`, `entrySet()` | views | Live; removing through a view removes from the map |

### 3.2 Java 8+ methods (frequently asked)

| Method | Behaviour |
| :--- | :--- |
| `putIfAbsent(k, v)` | Put only if absent (or mapped to `null`); returns the existing value |
| `computeIfAbsent(k, fn)` | If absent, compute a value, store it, return it. Ideal for "map of lists" |
| `computeIfPresent(k, fn)` | If present, recompute; returning `null` **removes** the key |
| `compute(k, fn)` | Always recompute (`fn` gets `null` if absent) |
| `merge(k, v, fn)` | Absent: store `v`. Present: store `fn(old, v)`. `null` result removes. Ideal for counters |
| `forEach((k, v) -> ...)` | Iterate pairs |
| `replaceAll((k, v) -> newV)` | Transform every value |

```java
import java.util.HashMap;
import java.util.Map;
import java.util.TreeMap;

public class Java8MapMethods {
    public static void main(String[] args) {
        Map<String, Integer> stock = new HashMap<>();
        stock.put("apple", 10);

        System.out.println(stock.putIfAbsent("apple", 99));          // 10   (kept, returns existing)
        stock.putIfAbsent("banana", 5);                              // added
        System.out.println(stock.computeIfAbsent("cherry", k -> k.length())); // 6
        stock.computeIfPresent("banana", (k, v) -> v + 1);           // 5 -> 6
        stock.computeIfPresent("mango", (k, v) -> v + 1);            // absent: no-op
        stock.compute("apple", (k, v) -> v == null ? 1 : v * 2);     // 10 -> 20
        stock.merge("apple", 5, Integer::sum);                       // 20 + 5 = 25
        stock.merge("kiwi", 1, Integer::sum);                        // absent: kiwi=1
        System.out.println(new TreeMap<>(stock));                    // sorted print

        stock.computeIfPresent("kiwi", (k, v) -> null);              // null result removes the key
        System.out.println(stock.containsKey("kiwi"));               // false
        System.out.println(stock.remove("banana", 999));             // false (value doesn't match)
        System.out.println(stock.replace("cherry", 6, 7));           // true
        stock.replaceAll((k, v) -> v * 10);
        System.out.println(new TreeMap<>(stock));
        System.out.println(stock.getOrDefault("grape", 0));          // 0
    }
}
```

**Output**
```text
10
6
{apple=25, banana=6, cherry=6, kiwi=1}
false
false
true
{apple=250, banana=60, cherry=70}
0
```

**Two patterns you will write constantly**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

public class MapPatterns {
    public static void main(String[] args) {
        // 1. Counting with merge
        String text = "the cat and the hat and the bat";
        Map<String, Integer> freq = new TreeMap<>();
        for (String w : text.split(" ")) {
            freq.merge(w, 1, Integer::sum);
        }
        System.out.println(freq);     // {and=2, bat=1, cat=1, hat=1, the=3}

        // 2. Grouping with computeIfAbsent ("multimap")
        Map<Integer, List<String>> byLength = new TreeMap<>();
        for (String w : List.of("go", "java", "c", "rust", "kotlin", "js")) {
            byLength.computeIfAbsent(w.length(), k -> new ArrayList<>()).add(w);
        }
        System.out.println(byLength); // {1=[c], 2=[go, js], 4=[java, rust], 6=[kotlin]}
    }
}
```

> With a `HashMap` instead of `TreeMap` the same counts print as `{the=3, bat=1, and=2, cat=1, hat=1}`: same data, bucket order.

### 3.3 Immutable maps (Java 9+)

```java
import java.util.Map;

public class ImmutableMaps {
    public static void main(String[] args) {
        Map<String, Integer> codes = Map.of("IN", 91, "US", 1);     // up to 10 pairs
        System.out.println(codes.get("IN"));                         // 91
        try { codes.put("UK", 44); }
        catch (UnsupportedOperationException e) { System.out.println("UOE"); }
        try { Map.of("A", 1, "A", 2); }
        catch (IllegalArgumentException e) { System.out.println("IAE " + e.getMessage()); }
        try { Map.of("A", null); }
        catch (NullPointerException e) { System.out.println("NPE"); }

        Map<String, Integer> many = Map.ofEntries(Map.entry("x", 1), Map.entry("y", 2)); // any size
        System.out.println(many.size());                             // 2
    }
}
```

**Output**
```text
91
UOE
IAE duplicate key: A
NPE
2
```

`Map.of` iteration order is deliberately **unspecified** (it changes between JVM runs), so never rely on it.

### 3.4 `Map.Entry<K, V>` and the three views

![Map views](map_views.svg)

`Map.Entry` is one key/value pair: `getKey()`, `getValue()`, `setValue(v)` (writes through to the map), plus helpers `Map.Entry.comparingByKey()` / `comparingByValue()` for sorting.

```java
import java.util.HashMap;
import java.util.Iterator;
import java.util.Map;

public class MapIterationExample {
    public static void main(String[] args) {
        Map<Integer, String> students = new HashMap<>();
        students.put(101, "Alice");
        students.put(102, "Bob");
        students.put(103, "Charlie");
        students.put(104, "Daniel");

        // 1. entrySet(): key and value in one step (preferred)
        for (Map.Entry<Integer, String> e : students.entrySet()) {
            System.out.println(e.getKey() + " -> " + e.getValue());
        }

        // 2. entrySet() iterator: modify or remove safely
        Iterator<Map.Entry<Integer, String>> it = students.entrySet().iterator();
        while (it.hasNext()) {
            Map.Entry<Integer, String> e = it.next();
            if (e.getKey() == 102) e.setValue("Robert");   // write-through
        }

        // 3. forEach (Java 8)
        students.forEach((k, v) -> System.out.println(k + " : " + v));

        // 4. keySet() + get(): works, but does a second lookup per key
        for (Integer k : students.keySet()) {
            System.out.println("key " + k + " value " + students.get(k));
        }

        // Views are live
        students.entrySet().removeIf(e -> e.getValue().startsWith("C"));
        students.keySet().remove(104);
        students.values().remove("Robert");
        System.out.println(students);
    }
}
```

**Output**
```text
101 -> Alice
102 -> Bob
103 -> Charlie
104 -> Daniel
101 : Alice
102 : Robert
103 : Charlie
104 : Daniel
key 101 value Alice
key 102 value Robert
key 103 value Charlie
key 104 value Daniel
{101=Alice}
```

> **Why prefer `entrySet()`?** `keySet()` + `get(k)` hashes every key twice. `entrySet()` hands you the node directly.
> **Removing while looping:** `map.remove(k)` inside a `keySet()` for-each throws `ConcurrentModificationException`. Use `iterator.remove()` or `entrySet().removeIf(...)`.

---

## 4. `HashMap` Internals

### 4.1 Structure

![HashMap internal architecture](hashmap_internal_architecture.svg)

```java
transient Node<K,V>[] table;              // the bucket array

static class Node<K,V> implements Map.Entry<K,V> {
    final int hash;                       // cached, spread hash of the key
    final K key;
    V value;
    Node<K,V> next;                       // next node in the same bucket
}
```

| Constant | Value | Meaning |
| :--- | :--- | :--- |
| `DEFAULT_INITIAL_CAPACITY` | 16 | Buckets in a new table (allocated lazily on the first `put`) |
| `MAXIMUM_CAPACITY` | 2^30 | Upper bound |
| `DEFAULT_LOAD_FACTOR` | 0.75 | Resize when `size > capacity × 0.75` |
| `TREEIFY_THRESHOLD` | 8 | Chain length that turns a bucket into a red-black tree |
| `UNTREEIFY_THRESHOLD` | 6 | Tree size at which it turns back into a list |
| `MIN_TREEIFY_CAPACITY` | 64 | Below this table size, a long chain triggers a **resize** instead of a tree |

* Capacity is **always a power of two**. `new HashMap<>(10)` actually gets 16 buckets, `new HashMap<>(17)` gets 32 (`tableSizeFor` rounds up).
* `null` key is allowed once and always lives in bucket 0 (its hash is 0).

### 4.2 From key to bucket

![Hash to index](hash_index_calc.svg)

```java
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);   // spread high bits down
}
int index = (n - 1) & hash;                                          // same as hash % n when n is 2^k
```

* The index only uses the **low bits** (4 bits when n = 16). XOR-ing in the high 16 bits means keys that differ only in high bits still spread out.
* **Collisions are normal**: `"FB"` and `"Ea"` both have `hashCode() == 2236`, so they share bucket 12. `equals()` then tells them apart.

```java
Map<String, Integer> m = new HashMap<>();
System.out.println("FB".hashCode() + " " + "Ea".hashCode());   // 2236 2236
m.put("FB", 1);
m.put("Ea", 2);
System.out.println(m.size() + " " + m.get("FB") + " " + m.get("Ea")); // 2 1 2
```

### 4.3 What `put()` does, step by step

![HashMap put flow](hashmap_put_flow.svg)

1. Compute `hash(key)` and `index = (n - 1) & hash`. (Allocate the table on the first put.)
2. **Empty bucket:** place a new `Node` there.
3. **Non-empty bucket:** walk the chain (or tree). For each node check
   `p.hash == hash && (p.key == key || (key != null && key.equals(p.key)))`.
   * Match: **replace the value and return the old one**.
   * No match: append a new node at the tail; if the chain reaches 8, treeify (or resize if the table is under 64).
4. `++size > threshold`? **resize**. Return `null`.

`get(key)` follows the same path: compute the index, check the first node, then walk the list or search the tree. Average **O(1)**; worst case O(log n) with treeified buckets (O(n) before Java 8).

### 4.4 Resizing

![HashMap resize](hashmap_resize.svg)

* Triggered when `size > capacity × loadFactor` (16 × 0.75 = 12, so the **13th** entry triggers it).
* The table doubles. Since Java 8, nodes are **not re-hashed**: each node checks one bit, `hash & oldCap`. If it is 0 the node stays at index `i`; otherwise it moves to `i + oldCap`. Relative order inside each half is preserved.
* Resizing is O(n), so `put` is **amortized O(1)**. If you know the size up front, pre-size: `new HashMap<>((int) (expected / 0.75f) + 1)` (or `HashMap.newHashMap(expected)` in Java 19+).

### 4.5 Putting it together

```java
import java.util.HashMap;
import java.util.Map;

public class HashMapCompleteExample {
    public static void main(String[] args) {
        Map<Integer, String> roll = new HashMap<>();

        roll.put(null, "TEST");          // null key allowed (bucket 0)
        roll.put(0, null);               // null value allowed
        roll.put(1, "A");
        roll.put(2, "B");

        roll.putIfAbsent(null, "test");  // ignored: null key already has a value
        roll.putIfAbsent(0, "ZERO");     // replaces: key 0 was mapped to null
        roll.putIfAbsent(3, "C");        // added

        System.out.println(roll);
        System.out.println("size: " + roll.size());                       // 5
        System.out.println("containsKey(3): " + roll.containsKey(3));     // true
        System.out.println("get(1): " + roll.get(1));                     // A
        System.out.println("getOrDefault(9): " + roll.getOrDefault(9, "default")); // default

        roll.remove(null);
        System.out.println(roll);
        System.out.println("keys: " + roll.keySet());
        System.out.println("values: " + roll.values());
    }
}
```

**Output**
```text
{null=TEST, 0=ZERO, 1=A, 2=B, 3=C}
size: 5
containsKey(3): true
get(1): A
getOrDefault(9): default
{0=ZERO, 1=A, 2=B, 3=C}
keys: [0, 1, 2, 3]
values: [ZERO, A, B, C]
```

> Small `Integer` keys print "sorted" only because `Integer.hashCode()` is the value itself, so 0, 1, 2, 3 land in buckets 0, 1, 2, 3. Insert 100, 33, 17, 3 and you get `[33, 17, 3, 100]` (buckets 1, 1, 3, 4).

### 4.6 The mutable-key trap

![Mutable key trap](mutable_key_trap.svg)

```java
import java.util.HashMap;
import java.util.Map;

public class MutableKeyTrap {
    static class MutableKey {
        int id;
        MutableKey(int id) { this.id = id; }
        @Override public boolean equals(Object o) { return o instanceof MutableKey m && m.id == id; }
        @Override public int hashCode() { return Integer.hashCode(id); }
    }

    public static void main(String[] args) {
        Map<MutableKey, String> map = new HashMap<>();
        MutableKey key = new MutableKey(1);
        map.put(key, "A");

        key.id = 2;                                         // mutate AFTER inserting

        System.out.println(map.get(key));                   // null  (looks in the wrong bucket)
        System.out.println(map.get(new MutableKey(1)));     // null  (right bucket, equals fails)
        System.out.println(map.size());                     // 1     (entry is still there...)
        System.out.println(map.containsValue("A"));         // true  (...but unreachable by key)
    }
}
```

The same thing happens with a `List` used as a key and then modified. **Keys should be immutable**: `String`, boxed numbers, enums, records with immutable fields.

---

## 5. The `equals()` / `hashCode()` Contract

![equals and hashCode contract](equals_hashcode_contract.svg)

**The rules (from `Object`'s Javadoc)**
1. If `a.equals(b)` then `a.hashCode() == b.hashCode()`. **Required.**
2. Equal hash codes do **not** imply equality (collisions are allowed).
3. `hashCode()` must stay the same while the fields used by `equals()` don't change.
4. `equals()` must be reflexive, symmetric, transitive, consistent, and `x.equals(null)` must be `false`.

| You override | What breaks in `HashMap` / `HashSet` |
| :--- | :--- |
| only `equals()` | Equal objects get different identity hash codes, land in different buckets, `equals()` never runs, so duplicates are stored |
| only `hashCode()` | Same bucket, but `Object.equals()` is `==`, so duplicates are stored |
| both, correctly | Same bucket and `equals()` is true, so the duplicate is rejected |

```java
import java.util.HashSet;
import java.util.Objects;
import java.util.Set;

public class EqualsHashCodeDemo {
    static class OnlyEquals {
        final int id;
        OnlyEquals(int id) { this.id = id; }
        @Override public boolean equals(Object o) { return o instanceof OnlyEquals x && x.id == id; }
    }

    static class OnlyHash {
        final int id;
        OnlyHash(int id) { this.id = id; }
        @Override public int hashCode() { return id; }
    }

    static final class Student {                         // the correct way
        private final int id;
        private final String name;
        Student(int id, String name) { this.id = id; this.name = name; }

        @Override public boolean equals(Object o) {
            if (this == o) return true;
            if (!(o instanceof Student s)) return false;
            return id == s.id && Objects.equals(name, s.name);
        }
        @Override public int hashCode() { return Objects.hash(id, name); }
    }

    record StudentRecord(int id, String name) {}          // records generate both for you

    public static void main(String[] args) {
        Set<OnlyEquals> a = new HashSet<>();
        a.add(new OnlyEquals(101));
        a.add(new OnlyEquals(101));

        Set<OnlyHash> b = new HashSet<>();
        b.add(new OnlyHash(101));
        b.add(new OnlyHash(101));

        Set<Student> c = new HashSet<>();
        System.out.println(c.add(new Student(101, "Alice")));      // true
        System.out.println(c.add(new Student(101, "Alice")));      // false

        Set<StudentRecord> d = new HashSet<>();
        d.add(new StudentRecord(101, "Alice"));
        d.add(new StudentRecord(101, "Alice"));

        System.out.println(a.size() + " " + b.size() + " " + c.size() + " " + d.size()); // 2 2 1 1
    }
}
```

> **Tips:** use `Objects.hash(...)` / `Objects.equals(...)`, base both methods on the **same immutable fields**, or just use a `record`.

---

## 6. `LinkedHashMap` & LRU Cache

![HashMap order vs LinkedHashMap order](linkedhashmap_access_order.svg)

`LinkedHashMap extends HashMap` and threads a **doubly linked list** (`before` / `after` pointers) through all entries. Iteration walks that list instead of the bucket array.

| Mode | Constructor | Iteration order |
| :--- | :--- | :--- |
| Insertion order (default) | `new LinkedHashMap<>()` | Order keys were **first** inserted (re-putting a key does not move it) |
| Access order | `new LinkedHashMap<>(16, 0.75f, true)` | Every `get`/`put` of a key moves it to the **tail**; head = least recently used |

```java
import java.util.HashMap;
import java.util.LinkedHashMap;
import java.util.Map;

public class LinkedHashMapDemo {
    public static void main(String[] args) {
        int[] keys = {1, 21, 23, 141, 25};

        Map<Integer, String> hash = new HashMap<>();
        Map<Integer, String> linked = new LinkedHashMap<>();
        LinkedHashMap<Integer, String> access = new LinkedHashMap<>(16, 0.75f, true);
        for (int k : keys) {
            hash.put(k, "v" + k);
            linked.put(k, "v" + k);
            access.put(k, "v" + k);
        }
        access.get(23);                                   // 23 becomes most recently used

        System.out.println("HashMap:       " + hash.keySet());   // bucket order
        System.out.println("LinkedHashMap: " + linked.keySet()); // insertion order
        System.out.println("access order:  " + access.keySet()); // 23 moved to the end

        LinkedHashMap<String, Integer> io = new LinkedHashMap<>();
        io.put("a", 1); io.put("b", 2); io.put("c", 3);
        io.put("a", 10);                                  // update: position unchanged
        System.out.println(io);                           // {a=10, b=2, c=3}
    }
}
```

**Output**
```text
HashMap:       [1, 21, 23, 25, 141]
LinkedHashMap: [1, 21, 23, 141, 25]
access order:  [1, 21, 141, 25, 23]
{a=10, b=2, c=3}
```

> `HashMap` printed 25 before 141 because `25 & 15 = 9` and `141 & 15 = 13`: it simply walks buckets 0 to 15.

**Access order, animated** (the real output is in section 7.3's demo: `[kiwi, banana, peach, mango, apple]`, and after `put("grape")` with capacity 5, `kiwi` is evicted):

![LinkedHashMap access order and LRU eviction, animated](linkedhashmap_access_order_animated.svg)

### 6.1 LRU cache in 10 lines (very common interview task)

![LRU cache](lru_cache.svg)

```java
import java.util.LinkedHashMap;
import java.util.Map;

class LRUCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;

    LRUCache(int capacity) {
        super(16, 0.75f, true);                       // accessOrder = true
        this.capacity = capacity;
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;                     // called after every put
    }
}

public class LRUDemo {
    public static void main(String[] args) {
        LRUCache<Integer, String> cache = new LRUCache<>(3);
        cache.put(1, "one");
        cache.put(2, "two");
        cache.put(3, "three");
        cache.get(1);                                 // 1 is now most recent
        cache.put(4, "four");                         // evicts 2 (least recent)

        System.out.println(cache.keySet());           // [3, 1, 4]
        System.out.println(cache.get(2));             // null
        System.out.println(cache);                    // {3=three, 1=one, 4=four}
    }
}
```

Not thread-safe. For a shared cache wrap it (`Collections.synchronizedMap`) or use a library such as Caffeine. If the interviewer forbids `LinkedHashMap`, build it from a `HashMap<K, Node>` plus your own doubly linked list; both operations stay O(1).

### 6.2 `HashMap` vs `LinkedHashMap`

| | `HashMap` | `LinkedHashMap` |
| :--- | :--- | :--- |
| Structure | Buckets + list/tree | Same + doubly linked list over all entries |
| Iteration order | Bucket order (looks random) | Insertion or access order |
| Memory per entry | `hash, key, value, next` | + `before`, `after` |
| `put`/`remove` | Slightly faster | Slightly slower (relinking) |
| Iteration cost | O(capacity + size) (scans empty buckets) | O(size) |
| Typical use | General lookups | Predictable output, LRU caches |

---

## 7. `TreeMap`, `SortedMap`, `NavigableMap`

![TreeMap red-black tree](treemap_red_black.svg)

* **Red-black tree** (self-balancing BST). Keys are kept **sorted** by `compareTo()` or by the `Comparator` you pass.
* `get`, `put`, `remove`, `containsKey`, `floorKey`, `ceilingKey`, ...: **O(log n)**.
* **`null` keys are not allowed** with natural ordering (NPE). Null values are fine.
* Uniqueness is decided by the comparator (`compare == 0`), **not** by `equals()`.

### 7.1 Navigation methods

![NavigableMap methods](navigable_map_methods.svg)

| Method | Returns |
| :--- | :--- |
| `firstKey()` / `lastKey()`, `firstEntry()` / `lastEntry()` | Smallest / largest |
| `lowerKey(k)` | Greatest key **< k** |
| `floorKey(k)` | Greatest key **≤ k** |
| `ceilingKey(k)` | Smallest key **≥ k** |
| `higherKey(k)` | Smallest key **> k** |
| `headMap(k)` / `headMap(k, true)` | Keys < k / ≤ k (live view) |
| `tailMap(k)` / `tailMap(k, false)` | Keys ≥ k / > k (live view) |
| `subMap(from, to)` | from ≤ key < to |
| `pollFirstEntry()` / `pollLastEntry()` | Remove and return smallest / largest |
| `descendingMap()`, `navigableKeySet()`, `descendingKeySet()` | Reverse / key views |

All the `xxxKey` methods also exist as `xxxEntry` and return `null` when nothing qualifies.

```java
import java.util.NavigableMap;
import java.util.TreeMap;

public class TreeMapDemo {
    public static void main(String[] args) {
        NavigableMap<Integer, String> map = new TreeMap<>();
        map.put(1, "A");
        map.put(21, "B");
        map.put(23, "C");
        map.put(25, "E");
        map.put(141, "D");

        System.out.println(map);                                   // sorted by key
        System.out.println("lowerEntry(23): " + map.lowerEntry(23));
        System.out.println("floorEntry(24): " + map.floorEntry(24));
        System.out.println("ceilingEntry(24): " + map.ceilingEntry(24));
        System.out.println("higherEntry(23): " + map.higherEntry(23));
        System.out.println("higherKey(141): " + map.higherKey(141));
        System.out.println("first/last: " + map.firstEntry() + " " + map.lastEntry());

        System.out.println("pollFirstEntry(): " + map.pollFirstEntry());
        System.out.println("pollLastEntry(): " + map.pollLastEntry());
        System.out.println("after polling: " + map);

        System.out.println("headMap(23, true): " + map.headMap(23, true));
        System.out.println("tailMap(23, false): " + map.tailMap(23, false));
        System.out.println("descendingMap(): " + map.descendingMap());
    }
}
```

**Output**
```text
{1=A, 21=B, 23=C, 25=E, 141=D}
lowerEntry(23): 21=B
floorEntry(24): 23=C
ceilingEntry(24): 25=E
higherEntry(23): 25=E
higherKey(141): null
first/last: 1=A 141=D
pollFirstEntry(): 1=A
pollLastEntry(): 141=D
after polling: {21=B, 23=C, 25=E}
headMap(23, true): {21=B, 23=C}
tailMap(23, false): {25=E}
descendingMap(): {25=E, 23=C, 21=B}
```

### 7.2 Real use cases: range lookup and custom ordering

```java
import java.util.Comparator;
import java.util.Map;
import java.util.TreeMap;

public class TreeMapUseCases {
    public static void main(String[] args) {
        // 1. Range lookup: score -> grade with floorEntry
        TreeMap<Integer, String> grades = new TreeMap<>(Map.of(0, "F", 40, "D", 60, "C", 75, "B", 90, "A"));
        for (int score : new int[]{82, 40, 39, 100}) {
            System.out.println(score + " -> " + grades.floorEntry(score).getValue());
        }

        // 2. Custom comparator: case-insensitive keys
        TreeMap<String, Integer> ci = new TreeMap<>(String.CASE_INSENSITIVE_ORDER);
        ci.put("apple", 1);
        ci.put("Apple", 2);        // compare == 0 -> same key, value replaced, key stays "apple"
        ci.put("BANANA", 3);
        System.out.println(ci + " size=" + ci.size() + " get(APPLE)=" + ci.get("APPLE"));

        // 3. Descending keys
        TreeMap<Integer, String> rev = new TreeMap<>(Comparator.reverseOrder());
        rev.put(1, "a"); rev.put(3, "c"); rev.put(2, "b");
        System.out.println(rev);

        // 4. null key
        try {
            new TreeMap<String, Integer>().put(null, 1);
        } catch (NullPointerException e) {
            System.out.println("TreeMap rejects null keys");
        }
    }
}
```

**Output**
```text
82 -> B
40 -> D
39 -> F
100 -> A
{apple=2, BANANA=3} size=2 get(APPLE)=2
{3=c, 2=b, 1=a}
TreeMap rejects null keys
```

Other classic `TreeMap` uses: event timelines (`floorKey(timestamp)`), interval booking (check `floorEntry`/`ceilingEntry` for overlap), leaderboards, IP-range lookup.

### 7.3 `HashMap` vs `LinkedHashMap` vs `TreeMap` (animated dry run)

All three implement `Map` and accept the same `put`/`get` calls. What differs is **how they store entries**, and therefore **the order you get back**, **how fast they are**, and **what the key must provide**.

#### Dry run: the same 5 puts into all three

`put("mango")`, `put("apple")`, `put("kiwi")`, `put("banana")`, `put("peach")`. The bucket indices and tree shapes below come from the real JDK objects (read with reflection), not from a guess.

![Same 5 puts into HashMap, LinkedHashMap and TreeMap, animated](three_maps_insert_animated.svg)

| key | `hashCode()` | bucket `(h ^ h>>>16) & 15` | where it lands in the TreeMap |
|---|---|---|---|
| mango | 103662530 | 15 | first key → black root |
| apple | 93029210 | 1 | `apple < mango` → left child, red |
| kiwi | 3292336 | 2 | `< mango`, `> apple` → right of apple. **Red under red**, so a **rotation** makes kiwi the root (apple and mango become its children) |
| banana | -1396355227 | 0 | `< kiwi`, `> apple` → right of apple. Red under red with a **red uncle** (mango), so **recolor**: apple and mango turn black |
| peach | 106539633 | 8 | `> kiwi`, `> mango` → right of mango, red. Nothing to fix |

* **HashMap**: each key goes to `table[index]`. Iteration **scans the buckets 0 → 15**, so the order is whatever the hashes give: `banana, apple, kiwi, peach, mango`. Add more keys and it can change completely after a resize.
* **LinkedHashMap**: exactly the same buckets, **plus** every entry gets `before`/`after` pointers forming a doubly linked list in insertion order. Iteration walks that list: `mango, apple, kiwi, banana, peach`.
* **TreeMap**: no array and no hashing. Each key walks down from the root using `compareTo` and is placed as a leaf, then the red-black rules (rotate/recolor) keep the tree balanced. Iteration is an **in-order walk** (left → node → right), so it is always sorted: `apple, banana, kiwi, mango, peach`.

#### Dry run: `get("banana")`

![get() in HashMap, LinkedHashMap and TreeMap, animated](three_maps_get_animated.svg)

* HashMap and LinkedHashMap: hash → bucket 0 → `equals()` → found. **One bucket, regardless of size: O(1) on average.** LinkedHashMap does **not** use its list for lookups; the list only matters for iteration order.
* TreeMap: `banana < kiwi` → left, `banana > apple` → right, `banana == banana`. That's **3 comparisons, and about 20 with 1,000,000 keys: O(log n)**.

#### Real run

```java
import java.util.*;

public class ThreeMapsDemo {
    public static void main(String[] args) {
        String[] keys = {"mango", "apple", "kiwi", "banana", "peach"};
        Map<String, Integer> hash = new HashMap<>();
        Map<String, Integer> linked = new LinkedHashMap<>();
        TreeMap<String, Integer> tree = new TreeMap<>();
        for (String k : keys) {
            hash.put(k, k.length());
            linked.put(k, k.length());
            tree.put(k, k.length());
        }
        System.out.println("inserted      : " + String.join(", ", keys));
        System.out.println("HashMap       : " + hash.keySet() + "   <- bucket order");
        System.out.println("LinkedHashMap : " + linked.keySet() + "   <- insertion order");
        System.out.println("TreeMap       : " + tree.keySet() + "   <- sorted order");

        // re-putting an existing key does not change insertion order
        linked.put("mango", 99);
        System.out.println("LinkedHashMap after put(mango, 99): " + linked.keySet());

        // access order: get() moves the entry to the end
        Map<String, Integer> access = new LinkedHashMap<>(16, 0.75f, true);
        for (String k : keys) access.put(k, 1);
        access.get("mango");
        access.get("apple");
        System.out.println("access-order LinkedHashMap after get(mango), get(apple): " + access.keySet());

        // LRU cache: capacity 5, evict the eldest (head) on overflow
        Map<String, Integer> lru = new LinkedHashMap<>(16, 0.75f, true) {
            @Override protected boolean removeEldestEntry(Map.Entry<String, Integer> eldest) { return size() > 5; }
        };
        for (String k : keys) lru.put(k, 1);
        lru.get("mango");
        lru.get("apple");
        lru.put("grape", 1);
        System.out.println("LRU(5) after get(mango), get(apple), put(grape): " + lru.keySet());

        // TreeMap navigation that the other two cannot do
        System.out.println("firstKey=" + tree.firstKey() + ", lastKey=" + tree.lastKey()
                + ", ceilingKey(c)=" + tree.ceilingKey("c") + ", headMap(kiwi)=" + tree.headMap("kiwi").keySet());

        // custom order: a Comparator decides
        TreeMap<String, Integer> byLength = new TreeMap<>(Comparator.comparing(String::length).thenComparing(Comparator.reverseOrder()));
        byLength.putAll(hash);
        System.out.println("TreeMap by length, then reverse: " + byLength.keySet());

        // null keys
        hash.put(null, 0);
        linked.put(null, 0);
        System.out.println("HashMap null key ok: " + hash.containsKey(null) + ", LinkedHashMap null key ok: " + linked.containsKey(null));
        try {
            tree.put(null, 0);
        } catch (NullPointerException e) {
            System.out.println("TreeMap.put(null) -> NullPointerException (compareTo on null)");
        }

        // a TreeMap uses compareTo, not equals: "Apple" and "apple" are one key here
        TreeMap<String, Integer> ci = new TreeMap<>(String.CASE_INSENSITIVE_ORDER);
        ci.put("apple", 1);
        ci.put("Apple", 2);
        System.out.println("case-insensitive TreeMap: " + ci + "  size=" + ci.size());
    }
}
```

Output:

```
inserted      : mango, apple, kiwi, banana, peach
HashMap       : [banana, apple, kiwi, peach, mango]   <- bucket order
LinkedHashMap : [mango, apple, kiwi, banana, peach]   <- insertion order
TreeMap       : [apple, banana, kiwi, mango, peach]   <- sorted order
LinkedHashMap after put(mango, 99): [mango, apple, kiwi, banana, peach]
access-order LinkedHashMap after get(mango), get(apple): [kiwi, banana, peach, mango, apple]
LRU(5) after get(mango), get(apple), put(grape): [banana, peach, mango, apple, grape]
firstKey=apple, lastKey=peach, ceilingKey(c)=kiwi, headMap(kiwi)=[apple, banana]
TreeMap by length, then reverse: [kiwi, peach, mango, apple, banana]
HashMap null key ok: true, LinkedHashMap null key ok: true
TreeMap.put(null) -> NullPointerException (compareTo on null)
case-insensitive TreeMap: {apple=2}  size=1
```

Things to notice:
* `put(mango, 99)` on an existing key **keeps mango's original position** in an insertion-order LinkedHashMap. Only access order moves entries.
* The case-insensitive TreeMap kept **one** entry: TreeMap decides "same key" with `compareTo(...) == 0`, **not** `equals`. The key keeps the first spelling (`apple`), and the value was replaced by 2.
* With a `Comparator`, TreeMap can sort by anything. Here it sorts by length, then reverse alphabetically.

**Rough speed** (1M random `Integer` keys, put + get + iterate, after warm-up; your numbers will differ, but the ranking won't):

```
HashMap        393 ms
LinkedHashMap  585 ms
TreeMap       2628 ms
```

#### Summary

![HashMap vs LinkedHashMap vs TreeMap comparison](three_maps_comparison.svg)

**How to choose:**
* You only need fast lookups → **HashMap** (the default choice).
* You need a predictable order (insertion order, JSON-like output, "first seen"), or an LRU cache → **LinkedHashMap**.
* You need sorted keys, ranges (`subMap`, `headMap`), or nearest-key lookups (`floorKey`, `ceilingKey`) → **TreeMap**.
* You need thread safety → `ConcurrentHashMap` (hash, unordered) or `ConcurrentSkipListMap` (sorted). None of these three are thread-safe.

**Interview one-liners:**
* *"Why is HashMap iteration order unpredictable?"* It follows bucket indices, which depend on the hashes and the table size. A resize reshuffles them.
* *"Does LinkedHashMap lookup use the linked list?"* No. Lookup is the same hashing as HashMap; the list exists only for iteration order and LRU.
* *"Why does TreeMap reject a null key?"* It has to call `compareTo` on the key (a `Comparator` that handles null would allow it).
* *"Which one uses `hashCode`?"* HashMap and LinkedHashMap. TreeMap never calls `hashCode`. It needs `Comparable` or a `Comparator`, and that comparison should agree with `equals`.

---

## 8. Other Maps

| Map | Key idea | When to use |
| :--- | :--- | :--- |
| `Hashtable` | Legacy (Java 1.0), every method `synchronized`, **no null key or value** | Never in new code; use `ConcurrentHashMap` |
| `EnumMap<K extends Enum>` | Array indexed by `ordinal()`; iteration in enum order; very fast and compact | Keys are enum constants |
| `IdentityHashMap` | Compares keys with `==` and `System.identityHashCode`, not `equals` | Object graphs, serialization, tracking visited objects |
| `WeakHashMap` | Keys held by **weak references**; an entry disappears after its key is garbage collected | Metadata caches keyed by objects you don't own |

```java
import java.util.EnumMap;
import java.util.HashMap;
import java.util.Hashtable;
import java.util.IdentityHashMap;
import java.util.Map;

public class OtherMapsDemo {
    enum Day { MON, TUE, WED, THU, FRI, SAT, SUN }

    public static void main(String[] args) {
        EnumMap<Day, String> plan = new EnumMap<>(Day.class);
        plan.put(Day.FRI, "deploy");
        plan.put(Day.MON, "standup");
        plan.put(Day.WED, "review");
        System.out.println(plan);                     // {MON=standup, WED=review, FRI=deploy}

        Map<String, Integer> identity = new IdentityHashMap<>();
        identity.put(new String("key"), 1);
        identity.put(new String("key"), 2);           // different object -> different key
        Map<String, Integer> normal = new HashMap<>();
        normal.put(new String("key"), 1);
        normal.put(new String("key"), 2);             // equals() -> same key
        System.out.println(identity.size() + " " + normal.size());   // 2 1

        Hashtable<String, Integer> table = new Hashtable<>();
        try { table.put(null, 1); }
        catch (NullPointerException e) { System.out.println("Hashtable: null key -> NPE"); }
        try { table.put("a", null); }
        catch (NullPointerException e) { System.out.println("Hashtable: null value -> NPE"); }
    }
}
```

---

## 9. `ConcurrentHashMap` & Thread Safety

![Hashtable vs ConcurrentHashMap](concurrent_hashmap.svg)

**Why plain `HashMap` breaks under threads:** two threads that `put` at once can lose updates, corrupt a bucket during resize (Java 7 could even form an infinite loop), and iterators throw CME. It is simply not designed for it.

**`ConcurrentHashMap` (Java 8+):**
* **Reads are lock-free** (`volatile` reads of nodes).
* Writing to an **empty bucket** uses a single **CAS**.
* Writing to a non-empty bucket **locks only that bucket's head node**, so threads working on different buckets don't block each other. (Java 7 used 16 "segments" instead.)
* Resizing is done cooperatively by several threads.
* **No `null` keys or values.** Otherwise `get(k) == null` would be ambiguous (absent, or null?), and you cannot fix that with `containsKey` because another thread may change the map in between.
* Iterators are **weakly consistent** (never throw CME, may or may not see concurrent updates). `size()` is an estimate under concurrent writes.
* **Compound actions must use the atomic methods**: `putIfAbsent`, `computeIfAbsent`, `compute`, `merge`. `if (!map.containsKey(k)) map.put(k, v)` is still a race.

```java
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

public class ConcurrentHashMapDemo {
    public static void main(String[] args) throws InterruptedException {
        ConcurrentHashMap<String, Integer> hits = new ConcurrentHashMap<>();
        ExecutorService pool = Executors.newFixedThreadPool(4);
        for (int i = 0; i < 1000; i++) {
            pool.submit(() -> hits.merge("home", 1, Integer::sum));   // atomic increment
        }
        pool.shutdown();
        pool.awaitTermination(5, TimeUnit.SECONDS);
        System.out.println(hits);                                     // {home=1000}

        try { hits.put("x", null); }
        catch (NullPointerException e) { System.out.println("CHM: null value -> NPE"); }

        Set<String> concurrentSet = ConcurrentHashMap.newKeySet();     // thread-safe Set
        concurrentSet.add("a");
        System.out.println(concurrentSet);                            // [a]
    }
}
```

With a plain `HashMap` and the same code, the count would usually come out below 1000.

### Thread-safe options

| Need | Wrapper (one lock) | Concurrent (scalable) |
| :--- | :--- | :--- |
| `HashMap` | `Collections.synchronizedMap(map)` | **`ConcurrentHashMap`** |
| `TreeMap` | `Collections.synchronizedSortedMap(map)` | **`ConcurrentSkipListMap`** |
| `LinkedHashMap` | `Collections.synchronizedMap(new LinkedHashMap<>())` | (none in JDK; use a cache library) |
| `HashSet` | `Collections.synchronizedSet(set)` | **`ConcurrentHashMap.newKeySet()`** |
| `TreeSet` | `Collections.synchronizedSortedSet(set)` | **`ConcurrentSkipListSet`** |

> With `synchronizedMap`, you must still hold the lock while iterating: `synchronized (map) { for (...) }`.

---

## 10. `Set` & `HashSet` Internals

![HashSet internals](hashset_internals.svg)

**`Set` properties:** no duplicates (decided by `equals`/`hashCode`, or by the comparator for `TreeSet`), no index access, at most one `null` in `HashSet`/`LinkedHashSet`, none in `TreeSet`.

**`HashSet` is a `HashMap` with dummy values:**
```java
private transient HashMap<E, Object> map;
private static final Object PRESENT = new Object();

public boolean add(E e)          { return map.put(e, PRESENT) == null; }
public boolean remove(Object o)  { return map.remove(o) == PRESENT; }
public boolean contains(Object o){ return map.containsKey(o); }
```

```java
import java.util.HashSet;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;
import java.util.TreeSet;

public class SetBasics {
    public static void main(String[] args) {
        Set<String> s = new HashSet<>();
        System.out.println(s.add("java"));   // true
        System.out.println(s.add("java"));   // false (duplicate)
        System.out.println(s.add(null));     // true
        System.out.println(s.add(null));     // false
        System.out.println(s.size());        // 2

        try { Set.of("a", "a"); }
        catch (IllegalArgumentException e) { System.out.println("Set.of rejects duplicates"); }

        // Removing duplicates from a list: pick the order you need
        List<Integer> withDups = List.of(5, 3, 5, 1, 3, 9);
        System.out.println(new LinkedHashSet<>(withDups)); // [5, 3, 1, 9]  first-seen order
        System.out.println(new TreeSet<>(withDups));       // [1, 3, 5, 9]  sorted
        System.out.println(new HashSet<>(withDups));       // [1, 3, 5, 9]  bucket order (happens to look sorted)
    }
}
```

### 10.1 Set operations

![Set operations](set_operations.svg)

| Operation | Code | Meaning |
| :--- | :--- | :--- |
| Union | `a.addAll(b)` | Everything in either |
| Intersection | `a.retainAll(b)` | Only what is in both |
| Difference | `a.removeAll(b)` | In `a` but not in `b` |
| Subset test | `a.containsAll(b)` | Is `b` ⊆ `a`? |
| Symmetric difference | union minus intersection | In exactly one |

All of these **mutate** the receiver, so copy first.

```java
import java.util.HashSet;
import java.util.Set;

public class SetOperations {
    public static void main(String[] args) {
        Set<Integer> a = Set.of(12, 11, 33, 4);
        Set<Integer> b = Set.of(11, 9, 88, 10, 5, 12);

        Set<Integer> union = new HashSet<>(a);
        union.addAll(b);
        Set<Integer> inter = new HashSet<>(a);
        inter.retainAll(b);
        Set<Integer> diff = new HashSet<>(a);
        diff.removeAll(b);
        Set<Integer> symDiff = new HashSet<>(union);
        symDiff.removeAll(inter);

        System.out.println("union:        " + union);
        System.out.println("intersection: " + inter);
        System.out.println("difference:   " + diff);
        System.out.println("symmetric:    " + symDiff);
        System.out.println("a ⊆ union?    " + union.containsAll(a));
    }
}
```

**Output**
```text
union:        [33, 4, 5, 88, 9, 10, 11, 12]
intersection: [11, 12]
difference:   [33, 4]
symmetric:    [33, 4, 5, 88, 9, 10]
a ⊆ union?    true
```

---

## 11. `LinkedHashSet`, `TreeSet`, `EnumSet`

### 11.1 `LinkedHashSet`
* Backed by a `LinkedHashMap`. Iterates in **insertion order** (re-adding an element does not move it). No access-order mode.
* Perfect for "remove duplicates but keep the original order".

```java
Set<Integer> set = new LinkedHashSet<>();
set.add(2); set.add(77); set.add(82); set.add(63); set.add(5); set.add(2);
System.out.println(set);   // [2, 77, 82, 63, 5]
```

### 11.2 `TreeSet` (`NavigableSet`)
* Backed by a `TreeMap`. Sorted, O(log n) operations, no `null`.
* Same navigation family as `TreeMap`: `first`, `last`, `floor`, `ceiling`, `lower`, `higher`, `headSet`, `tailSet`, `subSet`, `descendingSet`, `pollFirst`, `pollLast`.

```java
import java.util.List;
import java.util.TreeSet;

public class TreeSetDemo {
    public static void main(String[] args) {
        TreeSet<Integer> ts = new TreeSet<>(List.of(50, 10, 40, 20, 30));
        System.out.println(ts);                                          // [10, 20, 30, 40, 50]
        System.out.println(ts.first() + " " + ts.last());                // 10 50
        System.out.println(ts.floor(35) + " " + ts.ceiling(35));         // 30 40
        System.out.println(ts.lower(30) + " " + ts.higher(30));          // 20 40
        System.out.println(ts.headSet(30) + " " + ts.tailSet(30));       // [10, 20] [30, 40, 50]
        System.out.println(ts.subSet(20, 40));                           // [20, 30]
        System.out.println(ts.descendingSet());                          // [50, 40, 30, 20, 10]
        System.out.println(ts.pollFirst() + " " + ts.pollLast() + " " + ts); // 10 50 [20, 30, 40]
    }
}
```

> **Comparator decides duplicates:** `new TreeSet<>(String.CASE_INSENSITIVE_ORDER)` with `"b", "A", "a", "B", "c"` gives `[A, b, c]`. The first spelling wins and later "equal" ones are dropped.

### 11.3 `EnumSet`
* Stored as a **bit vector** (one `long` for up to 64 constants). Extremely fast and compact; iterates in declaration order.
* Created with factories, not constructors.

```java
enum Day { MON, TUE, WED, THU, FRI, SAT, SUN }

EnumSet<Day> weekend = EnumSet.of(Day.SAT, Day.SUN);
System.out.println(weekend);                            // [SAT, SUN]
System.out.println(EnumSet.complementOf(weekend));      // [MON, TUE, WED, THU, FRI]
System.out.println(EnumSet.range(Day.TUE, Day.THU));    // [TUE, WED, THU]
```

| | `HashSet` | `LinkedHashSet` | `TreeSet` | `EnumSet` |
| :--- | :---: | :---: | :---: | :---: |
| Backed by | `HashMap` | `LinkedHashMap` | `TreeMap` | bit vector |
| Order | none | insertion | sorted | enum order |
| `add`/`contains` | O(1) | O(1) | O(log n) | O(1) |
| `null` | 1 | 1 | no | no |

---

## 12. How `HashSet` Guarantees Uniqueness

> *"What happens behind the scenes when you call `set.add(element)`, and how are duplicates rejected?"*

**Short answer:** `HashSet` has no deduplication logic of its own. `add(e)` calls `map.put(e, PRESENT)` on an internal `HashMap`. The map finds the bucket with `hashCode()`, compares keys with `hash ==` and then `==` / `equals()`. If an equal key exists, `put` returns the old value (`PRESENT`), so `add` returns `false`.

The full path is the same as `HashMap.put` (see the flowchart in [section 4.3](#43-what-put-does-step-by-step)):

1. `hash = h ^ (h >>> 16)`, `index = (n - 1) & hash`.
2. Empty bucket: new node, `put` returns `null`, so `add` returns **true**.
3. Otherwise compare each node: `p.hash == hash && (p.key == key || key.equals(p.key))`.
   * The cheap `int` comparison of hashes filters out almost everything.
   * `==` short-circuits identical references (and handles `null`).
   * `equals()` runs only when hashes match.
4. Match: value overwritten with `PRESENT`, `put` returns `PRESENT`, so `add` returns **false**.
5. No match: node appended (treeify if needed), `put` returns `null`, so `add` returns **true**.

**Checklist**
* Element = key, `PRESENT` = shared dummy value.
* Uniqueness = same hash **and** (`==` or `equals`).
* Only one `null` (hash 0, bucket 0).
* Broken or missing `equals`/`hashCode`, or mutating an element after adding it, breaks uniqueness.

---

## 13. Coding Question: Implement Your Own `HashSet`

> *"Implement a HashSet from scratch. Explain collision handling, resizing and uniqueness."*

What the interviewer is looking for: bucket array + chaining, hash spreading and masking, `hash` + `equals` comparison with null safety, resize at a load factor, and complexity analysis.

### Approach 1: from scratch (separate chaining + resizing)

```java
import java.util.Arrays;
import java.util.Objects;

public class CustomHashSet<E> {

    private static class Node<E> {
        final int hash;
        final E data;
        Node<E> next;

        Node(int hash, E data, Node<E> next) {
            this.hash = hash;
            this.data = data;
            this.next = next;
        }
    }

    private static final int DEFAULT_CAPACITY = 16;          // must stay a power of 2
    private static final float LOAD_FACTOR = 0.75f;

    @SuppressWarnings("unchecked")
    private Node<E>[] buckets = (Node<E>[]) new Node[DEFAULT_CAPACITY];
    private int size;

    private static int hash(Object key) {
        if (key == null) return 0;
        int h = key.hashCode();
        return h ^ (h >>> 16);
    }

    private int indexFor(int hash, int length) {
        return (length - 1) & hash;
    }

    public boolean add(E element) {
        int h = hash(element);
        int i = indexFor(h, buckets.length);
        for (Node<E> cur = buckets[i]; cur != null; cur = cur.next) {
            if (cur.hash == h && Objects.equals(cur.data, element)) {
                return false;                                  // duplicate
            }
        }
        buckets[i] = new Node<>(h, element, buckets[i]);       // insert at head, O(1)
        if (++size > buckets.length * LOAD_FACTOR) {
            resize();
        }
        return true;
    }

    public boolean contains(Object element) {
        int h = hash(element);
        for (Node<E> cur = buckets[indexFor(h, buckets.length)]; cur != null; cur = cur.next) {
            if (cur.hash == h && Objects.equals(cur.data, element)) return true;
        }
        return false;
    }

    public boolean remove(Object element) {
        int h = hash(element);
        int i = indexFor(h, buckets.length);
        Node<E> prev = null;
        for (Node<E> cur = buckets[i]; cur != null; prev = cur, cur = cur.next) {
            if (cur.hash == h && Objects.equals(cur.data, element)) {
                if (prev == null) buckets[i] = cur.next;
                else prev.next = cur.next;
                size--;
                return true;
            }
        }
        return false;
    }

    public int size()        { return size; }
    public boolean isEmpty() { return size == 0; }

    public void clear() {
        Arrays.fill(buckets, null);
        size = 0;
    }

    @SuppressWarnings("unchecked")
    private void resize() {
        Node<E>[] old = buckets;
        Node<E>[] fresh = (Node<E>[]) new Node[old.length * 2];
        for (Node<E> head : old) {
            Node<E> cur = head;
            while (cur != null) {
                Node<E> next = cur.next;
                int j = indexFor(cur.hash, fresh.length);       // reuse the cached hash
                cur.next = fresh[j];
                fresh[j] = cur;
                cur = next;
            }
        }
        buckets = fresh;
    }

    @Override
    public String toString() {
        StringBuilder sb = new StringBuilder("[");
        for (Node<E> head : buckets) {
            for (Node<E> cur = head; cur != null; cur = cur.next) {
                if (sb.length() > 1) sb.append(", ");
                sb.append(cur.data);
            }
        }
        return sb.append(']').toString();
    }
}
```

```java
public class CustomHashSetDemo {
    public static void main(String[] args) {
        CustomHashSet<String> set = new CustomHashSet<>();

        System.out.println("Add 'Java': " + set.add("Java"));
        System.out.println("Add 'Python': " + set.add("Python"));
        System.out.println("Add 'C++': " + set.add("C++"));
        System.out.println("Add 'Java' (Duplicate): " + set.add("Java"));
        System.out.println("Set content: " + set);
        System.out.println("Size: " + set.size());

        System.out.println("\nAdd null: " + set.add(null));
        System.out.println("Add null (Duplicate): " + set.add(null));
        System.out.println("Contains null? " + set.contains(null));
        System.out.println("Set with null: " + set);

        System.out.println("\nContains 'Python': " + set.contains("Python"));
        System.out.println("Contains 'Ruby': " + set.contains("Ruby"));

        System.out.println("\nRemove 'Python': " + set.remove("Python"));
        System.out.println("Remove 'Ruby' (Absent): " + set.remove("Ruby"));
        System.out.println("Set after remove: " + set);
        System.out.println("Size after remove: " + set.size());

        for (int i = 1; i <= 20; i++) set.add("Element_" + i);   // forces a resize
        System.out.println("\nSize after batch insert: " + set.size());
        System.out.println("Contains 'Element_15': " + set.contains("Element_15"));
    }
}
```

**Output**
```text
Add 'Java': true
Add 'Python': true
Add 'C++': true
Add 'Java' (Duplicate): false
Set content: [Java, C++, Python]
Size: 3

Add null: true
Add null (Duplicate): false
Contains null? true
Set with null: [null, Java, C++, Python]

Contains 'Python': true
Contains 'Ruby': false

Remove 'Python': true
Remove 'Ruby' (Absent): false
Set after remove: [null, Java, C++]
Size after remove: 3

Size after batch insert: 23
Contains 'Element_15': true
```

**Follow-ups to be ready for:** add an `Iterator` (walk buckets, track the current node), make it generic over load factor, treeify long chains, make it thread-safe (lock striping), and explain why the capacity must be a power of two (so `&` can replace `%`).

### Approach 2: the JDK way (wrap a `HashMap`)

```java
import java.util.HashMap;
import java.util.Iterator;
import java.util.Map;

public class JdkStyleHashSet<E> implements Iterable<E> {
    private static final Object PRESENT = new Object();
    private final Map<E, Object> map = new HashMap<>();

    public boolean add(E e)           { return map.put(e, PRESENT) == null; }
    public boolean remove(Object o)   { return map.remove(o) == PRESENT; }
    public boolean contains(Object o) { return map.containsKey(o); }
    public int size()                 { return map.size(); }
    public boolean isEmpty()          { return map.isEmpty(); }
    public void clear()               { map.clear(); }

    @Override
    public Iterator<E> iterator()     { return map.keySet().iterator(); }
}
```

| Operation | Average | Worst (all keys collide) |
| :--- | :---: | :---: |
| `add` / `contains` / `remove` | O(1) | O(n) with chaining (O(log n) if treeified like the JDK) |
| `resize` | O(n), amortized O(1) per add | O(n) |
| Space | O(n + capacity) | |

---

## 14. Master Summary & Complexity Cheat Sheet

| Structure | Backed by | Order | Null key | Null value | Thread-safe | get/put/contains |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| `HashMap` | Buckets + list / RB tree | none | 1 | yes | no | O(1) avg |
| `LinkedHashMap` | `HashMap` + doubly linked list | insertion / access | 1 | yes | no | O(1) avg |
| `TreeMap` | Red-black tree | sorted | no | yes | no | O(log n) |
| `Hashtable` | Synchronized buckets | none | no | no | yes (1 lock) | O(1) avg |
| `ConcurrentHashMap` | Buckets + CAS / bucket locks | none | no | no | yes | O(1) avg |
| `ConcurrentSkipListMap` | Skip list | sorted | no | no | yes | O(log n) |
| `EnumMap` | Array by ordinal | enum order | no | yes | no | O(1) |
| `HashSet` | `HashMap` | none | 1 | n/a | no | O(1) avg |
| `LinkedHashSet` | `LinkedHashMap` | insertion | 1 | n/a | no | O(1) avg |
| `TreeSet` | `TreeMap` | sorted | no | n/a | no | O(log n) |
| `EnumSet` | Bit vector | enum order | no | n/a | no | O(1) |

---

## 15. Which One Should I Pick?

![Which Map or Set to choose](choose_map_set.svg)

* Default: **`HashMap`** / **`HashSet`**.
* Need sorted keys, min/max, or "closest key": **`TreeMap`** / **`TreeSet`**.
* Need predictable insertion order, or an LRU cache: **`LinkedHashMap`** / **`LinkedHashSet`**.
* Enum keys: **`EnumMap`** / **`EnumSet`**.
* Shared between threads: **`ConcurrentHashMap`**, `ConcurrentSkipListMap`, `ConcurrentHashMap.newKeySet()`. Never `Hashtable`.
* Fixed constant data: `Map.of` / `Set.of`.

---

## 16. Interview Questions (by collection)

### 16.1 `Map` basics

**Q1. Why doesn't `Map` extend `Collection`?**
A collection holds single elements, a map holds key-value pairs. `add(E)` and `iterator()` have no single meaning for pairs, so the map exposes `keySet()`, `values()` and `entrySet()` views instead.

**Q2. What does `put()` return?**
The previous value for that key, or `null` if the key was absent (or was mapped to `null`).

**Q3. `get(k)` returned `null`. Is the key absent?**
Not necessarily: the key may be mapped to `null`. Use `containsKey(k)`. Likewise `getOrDefault(k, d)` returns `null`, not `d`, when the key exists with a `null` value.

**Q4. `entrySet()` vs `keySet()` for iteration?**
`entrySet()` gives key and value together. `keySet()` + `get()` performs an extra hash lookup per key.

**Q5. How do you remove entries while iterating?**
`iterator.remove()`, or `map.entrySet().removeIf(...)` / `map.values().removeIf(...)`. Calling `map.remove()` inside a for-each throws `ConcurrentModificationException`.

**Q6. `putIfAbsent` vs `computeIfAbsent`?**
`putIfAbsent(k, v)` always evaluates `v` (even if unused). `computeIfAbsent(k, fn)` calls `fn` only when needed, so it is the right choice for expensive values or "map of lists".

**Q7. How do you count frequencies in one line?**
`map.merge(word, 1, Integer::sum)`, or with streams `Collectors.groupingBy(w -> w, Collectors.counting())`.

**Q8. How do you sort a map by value?**
`map.entrySet().stream().sorted(Map.Entry.comparingByValue()).toList()`, or collect into a `LinkedHashMap` to keep the sorted order. A `TreeMap` only sorts by key.

### 16.2 `HashMap` internals

**Q9. Explain how `HashMap` works internally.**
An array of buckets. `put` computes `hash = h ^ (h >>> 16)`, index `(n - 1) & hash`, then either places a node in an empty bucket or walks the chain comparing `hash` and `equals`: replace on match, append otherwise. When `size > capacity × 0.75` the table doubles. Chains of 8+ become red-black trees once capacity ≥ 64.

**Q10. Why is the capacity always a power of two?**
So `index = (n - 1) & hash` works as a fast replacement for `hash % n`, and so resizing can split each bucket by checking a single bit (`hash & oldCap`).

**Q11. Why `h ^ (h >>> 16)`?**
The index only uses the low bits. Mixing the high half into the low half spreads keys whose hash codes differ only in high bits (common for some `hashCode` implementations).

**Q12. What is the load factor, and what if you change it?**
`0.75` balances space and time. Lower means fewer collisions but more memory and more frequent resizes; higher means less memory but longer chains.

**Q13. When does a bucket become a tree, and why both 8 and 6?**
At 8 nodes (and table ≥ 64; otherwise it resizes instead). It turns back into a list at 6. The gap avoids flipping back and forth when the size hovers around one value. Treeification protects against bad hash codes and hash-flooding attacks: O(log n) instead of O(n).

**Q14. What happens during resize?**
A table twice as large is allocated. Each node goes to either the same index or `index + oldCap`, based on `hash & oldCap`. No `hashCode()` calls are repeated (the hash is cached in the node).

**Q15. Time complexity of `get`/`put`?**
O(1) average; O(log n) worst case with treeified buckets in Java 8+ (O(n) in Java 7 and earlier). Resize makes `put` amortized O(1).

**Q16. Can `HashMap` have a `null` key?**
Yes, exactly one, stored in bucket 0 with hash 0. Any number of `null` values.

**Q17. What happens if you use a mutable object as a key and change it?**
Its hash changes, but the node stays in the old bucket. `get` looks in the new bucket and returns `null`; the entry is effectively lost (a memory leak). Use immutable keys.

**Q18. Why is `String` a good `HashMap` key?**
It is immutable, its `hashCode()` is cached after the first call, and `equals`/`hashCode` are correctly implemented.

**Q19. Is `HashMap` iteration order stable?**
No guarantee. It depends on hash codes and capacity and can change after a resize or between Java versions. Use `LinkedHashMap` or `TreeMap` when order matters.

**Q20. What does `new HashMap<>(10)` allocate?**
Nothing until the first `put`; then 16 buckets (10 rounded up to a power of two) with threshold 12.

### 16.3 `equals` / `hashCode`

**Q21. State the contract.**
Equal objects must have equal hash codes. Equal hash codes do not imply equal objects. Hash codes must be stable while the relevant fields don't change.

**Q22. What breaks if you override only `equals()`?**
Logically equal objects get different identity hash codes, land in different buckets, and `HashSet`/`HashMap` store duplicates. Overriding only `hashCode()` breaks too: same bucket, but `==` comparison.

**Q23. Can two unequal objects have the same hash code?**
Yes, that is a collision (`"FB"` and `"Ea"`). It only costs performance, not correctness.

**Q24. What does a constant `hashCode()` (say `return 1;`) do?**
It is legal but every key goes to one bucket: O(n) lists in Java 7, a single O(log n) tree in Java 8+ (if keys are `Comparable`; otherwise it is still slow).

### 16.4 `LinkedHashMap` & `TreeMap`

**Q25. How does `LinkedHashMap` keep order?**
Every entry also has `before`/`after` pointers forming a doubly linked list. Iteration walks the list, not the buckets.

**Q26. How do you build an LRU cache with the JDK?**
Extend `LinkedHashMap` with `accessOrder = true` and override `removeEldestEntry` to return `size() > capacity` (section 6.1).

**Q27. `HashMap` vs `TreeMap`?**
`HashMap`: O(1) average, no order, one null key allowed, needs `equals`/`hashCode`. `TreeMap`: O(log n), sorted, navigation methods, no null keys, needs `Comparable` or a `Comparator`.

**Q28. Does `TreeMap` use `equals()`?**
No. It uses `compareTo`/`compare`. If the comparator says two keys are equal (returns 0) they are the same key, even if `equals()` disagrees. Keep comparators consistent with `equals`.

**Q29. `floorKey` vs `lowerKey`, `ceilingKey` vs `higherKey`?**
Floor ≤, lower <, ceiling ≥, higher >. All return `null` if no such key exists.

**Q30. Which data structure is behind `TreeMap`, and why not a plain BST?**
A red-black tree. A plain BST degrades to a linked list (O(n)) on sorted input; red-black balancing keeps the height O(log n).

### 16.5 Concurrency

**Q31. `HashMap` vs `Hashtable` vs `ConcurrentHashMap`?**

| | `HashMap` | `Hashtable` | `ConcurrentHashMap` |
| :--- | :--- | :--- | :--- |
| Thread-safe | No | Yes, one lock | Yes, CAS + per-bucket locks |
| Null key/value | 1 / many | No / No | No / No |
| Iterator | Fail-fast | Fail-fast (Enumeration is not) | Weakly consistent |
| Performance under contention | n/a | Poor | Excellent |

**Q32. Why does `ConcurrentHashMap` forbid `null`?**
In a concurrent map you cannot tell "absent" from "mapped to null" by calling `containsKey` afterwards, because another thread may change the map in between. Banning `null` makes `get() == null` mean "absent".

**Q33. Is `map.get(k) + 1` then `map.put(k, ...)` safe on a `ConcurrentHashMap`?**
No. Each call is atomic but the pair is not; updates can be lost. Use `merge`, `compute` or `computeIfAbsent`.

**Q34. How did `ConcurrentHashMap` change in Java 8?**
Java 7 used 16 `Segment` locks (each a mini hash table). Java 8 removed segments: CAS for empty buckets, `synchronized` on the bucket's first node otherwise, red-black trees for long chains, and cooperative resizing.

**Q35. `Collections.synchronizedMap` vs `ConcurrentHashMap`?**
The wrapper locks the whole map on every call and requires manual locking while iterating. `ConcurrentHashMap` allows concurrent reads and writes to different buckets and its iterators never throw CME.

### 16.6 Sets

**Q36. How does `HashSet` prevent duplicates?**
It stores elements as keys of an internal `HashMap` with a dummy value. `add` returns `map.put(e, PRESENT) == null` (section 12).

**Q37. `HashSet` vs `LinkedHashSet` vs `TreeSet`?**
No order with O(1); insertion order with O(1) and a little more memory; sorted with O(log n), no null, navigation methods.

**Q38. Why can't `TreeSet` contain `null`?**
It must compare elements; `null.compareTo(...)` throws NPE. (A custom comparator that handles nulls can allow it, but that is unusual.)

**Q39. How do you remove duplicates from a list but keep the order?**
`new ArrayList<>(new LinkedHashSet<>(list))` or `list.stream().distinct().toList()`.

**Q40. What happens if you modify an object after adding it to a `HashSet`?**
Same as the mutable-key problem: `contains` and `remove` may fail and a duplicate can be added.

**Q41. What is special about `EnumSet` and `EnumMap`?**
They use the enum's ordinal: `EnumSet` is a bit vector, `EnumMap` is an array. Both are much faster and smaller than the hash-based versions and iterate in declaration order.

**Q42. `Set.of` vs `new HashSet<>(...)`?**
`Set.of` is immutable, rejects `null` and **throws `IllegalArgumentException` on duplicate arguments**, and its iteration order varies between runs.

---

## 17. Predict-the-Output Drills

Try each one before reading the answer.

**Drill 1**
```java
Map<String, Integer> m = new HashMap<>();
System.out.println(m.put("a", 1));
System.out.println(m.put("a", 2));
System.out.println(m);
```
**Answer:** `null`, `1`, `{a=2}`. `put` returns the previous value.

**Drill 2**
```java
Set<int[]> arrays = new HashSet<>();
arrays.add(new int[]{1});
arrays.add(new int[]{1});
Set<List<Integer>> lists = new HashSet<>();
lists.add(List.of(1));
lists.add(List.of(1));
System.out.println(arrays.size() + " " + lists.size());
```
**Answer:** `2 1`. Arrays use identity `equals`/`hashCode`; lists compare contents.

**Drill 3**
```java
Set<Short> s = new HashSet<>();
for (short i = 0; i < 100; i++) {
    s.add(i);
    s.remove(i - 1);
}
System.out.println(s.size());
```
**Answer:** `100`. `i - 1` is an `int`, boxed to `Integer`, which never equals a `Short`, so nothing is removed.

**Drill 4**
```java
Map<String, Integer> m = Map.of("1", 1);
System.out.println(m.get(1));
```
**Answer:** `null`. `get(Object)` compiles with an `Integer`, which never equals the `String` key `"1"`.

**Drill 5**
```java
TreeSet<String> ts = new TreeSet<>(String.CASE_INSENSITIVE_ORDER);
ts.addAll(List.of("b", "A", "a", "B", "c"));
System.out.println(ts);
```
**Answer:** `[A, b, c]`. The comparator treats `a`/`A` and `b`/`B` as equal; the first one added stays.

**Drill 6**
```java
List<Integer> key = new ArrayList<>(List.of(1));
Map<List<Integer>, String> map = new HashMap<>();
map.put(key, "v");
key.add(2);
System.out.println(map.get(key) + " " + map.get(List.of(1)));
```
**Answer:** `null null`. The key's hash changed, so lookups miss (mutable-key trap).

**Drill 7**
```java
Map<String, Integer> m = new HashMap<>();
m.put("k", null);
System.out.println(m.get("k") + " " + m.containsKey("k") + " " + m.getOrDefault("k", 5));
```
**Answer:** `null true null`. The key exists, so `getOrDefault` returns the stored `null`, not 5.

**Drill 8**
```java
Map<Integer, String> m = new HashMap<>();
for (int x : new int[]{100, 33, 17, 3}) m.put(x, "v");
System.out.println(m.keySet());
```
**Answer:** `[33, 17, 3, 100]`. Buckets: 33 → 1, 17 → 1 (chained after 33), 3 → 3, 100 → 4.

**Drill 9**
```java
LinkedHashMap<String, Integer> lru = new LinkedHashMap<>(16, 0.75f, true);
lru.put("a", 1); lru.put("b", 2); lru.put("c", 3);
lru.put("a", 10);
System.out.println(lru);
```
**Answer:** `{b=2, c=3, a=10}`. In access-order mode a `put` on an existing key counts as an access. (With the default insertion order it would print `{a=10, b=2, c=3}`.)

**Drill 10**
```java
Map<String, Integer> id = new IdentityHashMap<>();
id.put(new String("key"), 1);
id.put(new String("key"), 2);
System.out.println(id.size());
```
**Answer:** `2`. `IdentityHashMap` compares keys with `==`.

**Drill 11**
```java
Map<Integer, String> m = new HashMap<>(Map.of(1, "a", 2, "b", 3, "c"));
for (Integer k : m.keySet()) {
    if (k == 1) m.remove(k);
}
```
**Answer:** `ConcurrentModificationException`. Use `m.keySet().removeIf(k -> k == 1)`.

**Drill 12**
```java
Set<String> s = Set.of("a", "a");
```
**Answer:** `IllegalArgumentException: duplicate element: a`. `Set.of` / `Map.of` reject duplicates instead of silently ignoring them.
