# 🗂️ ConcurrentHashMap: Internals, Methods & Comparisons (Deep Dive)

> `ConcurrentHashMap` (CHM) is the default thread-safe `Map` in modern Java. **Reads never lock, writes lock only one bin, empty bins are filled with a lock-free CAS, and resizing is shared between threads.** That's why it scales where `Hashtable` and `Collections.synchronizedMap` choke.

> 🖼️ **Diagrams** live in [`images/`](images/). Each one is an `.svg` (embedded below) plus an editable `.excalidraw` source you can open at [excalidraw.com](https://excalidraw.com) or in the VS Code Excalidraw extension.

## 📑 Table of Contents
   - [⭐ What to say in the interview](#what-to-say-in-the-interview)
   - [📝 ConcurrentHashMap in Java](#-concurrenthashmap-in-java)
      - [1. What is ConcurrentHashMap?](#1-what-is-concurrenthashmap)
      - [2. How it works? (Internal Mechanism)](#2-how-it-works-internal-mechanism)
      - [2.1 Java 8+ Internals Deep Dive](#21-java-8-internals-deep-dive)
      - [3. Constructors](#3-constructors)
      - [4. Important Methods](#4-important-methods)
      - [5. HashMap vs ConcurrentHashMap](#5-hashmap-vs-concurrenthashmap)
      - [6. Iterator (Weakly Consistent)](#6-iterator-weakly-consistent)
      - [7. Example](#7-example)
      - [8. Important Points](#8-important-points)
      - [9. Summary](#9-summary)
   - [Why ConcurrentHashMap Exists at All](#why-concurrenthashmap-exists-at-all)
   - [Key Differences: ConcurrentHashMap vs synchronizedMap](#key-differences-concurrenthashmap-vs-synchronizedmap)
      - [1. Locking Granularity → Performance](#1-locking-granularity--performance)
      - [2. Iterator Behavior](#2-iterator-behavior)
      - [3. Null Handling](#3-null-handling)
   - [Constructors](#constructors)
      - [1. No-arg constructor](#1-no-arg-constructor)
      - [2. Constructor with initial capacity](#2-constructor-with-initial-capacity)
      - [3. Constructor with initial capacity + load factor](#3-constructor-with-initial-capacity--load-factor)
      - [4. Constructor taking another Map](#4-constructor-taking-another-map)
      - [5. Constructor with capacity, load factor, and concurrency level](#5-constructor-with-capacity-load-factor-and-concurrency-level)
   - [Inserting into a ConcurrentHashMap](#inserting-into-a-concurrenthashmap)
      - [1. put(K key, V value)](#1-putk-key-v-value)
      - [2. putIfAbsent(K key, V value)](#2-putifabsentk-key-v-value)
      - [3. putAll(Map<? extends K, ? extends V> m)](#3-putallmap-extends-k--extends-v-m)
   - [Quick Comparison Table](#quick-comparison-table)
   - [The Bigger Picture](#the-bigger-picture)
- [SynchronizedMap — How It's Built Internally](#synchronizedmap--how-its-built-internally)
   - [How You Create One](#how-you-create-one)
   - [The Internal Implementation](#the-internal-implementation)
   - [Key Structural Points](#key-structural-points)
      - [1. It's a Decorator/Wrapper, not a new data structure](#1-its-a-decoratorwrapper-not-a-new-data-structure)
      - [2. One single lock (mutex) for the entire map](#2-one-single-lock-mutex-for-the-entire-map)
      - [3. Optional custom mutex](#3-optional-custom-mutex)
   - [Why Manual Synchronization Is Still Needed for Iteration](#why-manual-synchronization-is-still-needed-for-iteration)
   - [Visual Summary](#visual-summary)
   - [Comparison: What Each Method Actually Locks](#comparison-what-each-method-actually-locks)
   - [Why It's Considered "Worse" for High Concurrency](#why-its-considered-worse-for-high-concurrency)
- [🎯 Interview Quick Reference](#-interview-quick-reference)

---


## What to say in the interview

**Question: "What is `ConcurrentHashMap`, and how is it different from `HashMap` and a synchronized `HashMap`?"**

### The 30-second answer

> "`ConcurrentHashMap` is a thread-safe hash map built for many threads using it at once.
>
> A plain **`HashMap`** has no locking, so concurrent writes can lose entries or corrupt it.
>
> **`Collections.synchronizedMap`** fixes that with **one lock for the whole map**. It is safe, but only one thread can use the map at a time, and even reads wait.
>
> **`ConcurrentHashMap`** locks only the **one bucket** being written, and **reads take no lock**. So threads working on different buckets don't block each other. It also lets me change the map while iterating, gives me atomic methods like `merge` and `computeIfAbsent`, and doesn't allow nulls."

Stop there and let the interviewer pick what to dig into.

### The comparison to remember

| | `HashMap` | `synchronizedMap(new HashMap<>())` | `ConcurrentHashMap` |
|---|---|---|---|
| Thread-safe? | no | yes | yes |
| What a write locks | nothing | the **whole map** | **one bucket** (an empty bucket uses CAS, no lock) |
| Does `get()` lock? | no | **yes**, the same lock | **no** (volatile read) |
| Two threads, different keys | unsafe | one waits for the other | usually run in parallel |
| Change the map while iterating | `ConcurrentModificationException` | `ConcurrentModificationException` | allowed (weakly consistent) |
| Iterating while others write | unsafe | you must wrap the loop in `synchronized (map)` | safe, no extra lock |
| `merge`, `computeIfAbsent` atomic? | no | yes, holding the whole map | yes, holding one bucket |
| `null` key / value | one null key, many null values | same as the map inside it | neither (`NullPointerException`) |
| Use it when | one thread, or a local variable | low contention, or you need nulls or a wrapped `LinkedHashMap`/`TreeMap` | many threads share the map |

![One map lock vs one lock per bin, animated](images/chm_vs_synchronizedmap_lock_animated.svg)

### Proof you can run

```java
import java.util.*;
import java.util.concurrent.ConcurrentHashMap;

public class ThreeMapsInterview {
    public static void main(String[] args) throws InterruptedException {
        test("HashMap          ", new HashMap<>());
        test("synchronizedMap  ", Collections.synchronizedMap(new HashMap<>()));
        test("ConcurrentHashMap", new ConcurrentHashMap<>());
    }

    static void test(String name, Map<Integer, Integer> map) throws InterruptedException {
        // 1. 4 threads insert 50,000 different keys each -> 200,000 expected
        Thread[] threads = new Thread[4];
        for (int t = 0; t < 4; t++) {
            int base = t * 50_000;
            threads[t] = new Thread(() -> { for (int i = 0; i < 50_000; i++) map.put(base + i, i); });
            threads[t].start();
        }
        for (Thread t : threads) t.join();
        int size = map.size();

        // 2. change the map while looping over it
        String loop = "ok";
        try {
            for (Integer k : map.keySet()) map.remove(k + 1);
        } catch (ConcurrentModificationException e) { loop = "ConcurrentModificationException"; }

        // 3. null key
        String nullKey = "allowed";
        try { map.put(null, 1); } catch (NullPointerException e) { nullKey = "NullPointerException"; }

        System.out.println(name + " size=" + size + "  modify-in-loop=" + loop + "  null key=" + nullKey);
    }
}
```

Output (the `HashMap` size changes on every run):

```
HashMap           size=149050  modify-in-loop=ConcurrentModificationException  null key=allowed
synchronizedMap   size=200000  modify-in-loop=ConcurrentModificationException  null key=allowed
ConcurrentHashMap size=200000  modify-in-loop=ok  null key=NullPointerException
```

200,000 different keys were inserted. `HashMap` silently lost about 50,000 of them, with no exception.

### Likely follow-ups

**"How does it work internally?"**
"Since Java 8 it is an array of buckets, like `HashMap`. To insert into an empty bucket it uses CAS, with no lock. If the bucket already has nodes, it does `synchronized` on the first node, so only that bucket is locked. Reads use volatile access. Java 7 was different: it split the map into 16 segments, each with its own lock."

**"If `synchronizedMap` is also thread-safe, why not just use it?"**
"Every call takes the same lock, so threads queue up even when they only read. Iterating also needs a manual `synchronized (map)` block around the whole loop, which blocks everyone else until it ends."

**"Is this code safe with a `ConcurrentHashMap`?"** `map.put(k, map.get(k) + 1)`
"No. Each call is safe, but the two together are not atomic, so another thread can update the value in between and one update is lost. I'd use `map.merge(k, 1, Integer::sum)`."

**"Why doesn't it allow null?"**
"Because `get()` returning null would be ambiguous: key missing, or value null? In a `HashMap` I can check with `containsKey`, but here another thread could change the map between the two calls."

**"Does its iterator throw `ConcurrentModificationException`?"**
"No. It is weakly consistent: it never throws, but it may or may not show changes made after the iteration started."

**"Is `size()` exact?"**
"Not while other threads are writing. It's an estimate at that moment."

### Mistakes to avoid

| Don't say | Say instead |
|---|---|
| "It locks segments" | That was Java 7. Since Java 8 it locks a single bucket |
| "It never locks" | Reads never lock. Writes to a non-empty bucket do |
| "Different keys never block each other" | Different **buckets** don't. Two keys in the same bucket do |
| "Using it makes my code thread-safe" | Only single calls are atomic. Use `merge`/`compute` for read-then-write |
| "`HashMap` throws an exception when threads clash" | It usually fails **silently** with lost data. The exception is only best effort, during iteration |

---

## 📝 `ConcurrentHashMap` in Java

### 1. What is `ConcurrentHashMap`?
- `ConcurrentHashMap` is a thread-safe implementation of the `Map` interface.
- It allows multiple threads to read and write concurrently without explicit synchronization.
- Introduced in **Java 5** (`java.util.concurrent` package).
- It **does not allow null keys or null values**.
- It is highly scalable and provides better performance than `Hashtable` in concurrent environments.

---

### 2. How it works? (Internal Mechanism)
- Internally it uses an array of `Node` (or `TreeBin`) similar to `HashMap`.
- Uses **fine-grained locking** (synchronization on individual bucket) instead of locking the entire map.
- **Reads are mostly non-blocking.**
- If multiple threads try to write in the same bucket, only that bucket is locked.
- **From Java 8**, uses **CAS (Compare-And-Swap) + synchronized** for better concurrency.
- If the number of nodes in a bucket **> 8**, it converts the linked list to a **Red-Black Tree** for better performance.
  > 📝 Precisely: a bin is treeified when it grows past 8 nodes **and** the table has at least **64** bins. In a smaller table, CHM resizes instead. A tree bin turns back into a list when a resize split leaves **≤ 6** nodes.

#### Structure (Java 8+)
![ConcurrentHashMap Internal Structure](images/02_chm_internal_structure.svg)

### 2.1 Java 8+ Internals Deep Dive

#### The key fields
```java
transient volatile Node<K,V>[] table;      // the bins (lazily created on first insert)
private transient volatile Node<K,V>[] nextTable;   // non-null only while resizing
private transient volatile int sizeCtl;    // -1: initializing | < -1: resize in progress (stamp + helpers)
                                           //  0: default | > 0: initial capacity or next resize threshold
private transient volatile long baseCount; // element count when uncontended
private transient volatile CounterCell[] counterCells;  // striped counters under contention

static class Node<K,V> implements Map.Entry<K,V> {
    final int hash;
    final K key;
    volatile V val;            // volatile -> lock-free readers see the latest value
    volatile Node<K,V> next;   // volatile -> lock-free readers can walk the list safely
}
```
Special node types reuse the `hash` field as a tag: **`ForwardingNode` (`MOVED = -1`)** marks a bin already moved during a resize, **`TreeBin` (`TREEBIN = -2`)** wraps a red-black tree, and **`ReservationNode` (`RESERVED = -3`)** is a placeholder used by `computeIfAbsent`/`compute`. Normal hashes are forced non-negative by `spread()`: `(h ^ (h >>> 16)) & 0x7fffffff`.

#### `put()` step by step

![putVal flow](images/03_putval_flow.svg)

```java
final V putVal(K key, V value, boolean onlyIfAbsent) {          // simplified JDK source
    if (key == null || value == null) throw new NullPointerException();
    int hash = spread(key.hashCode());
    int binCount = 0;
    for (Node<K,V>[] tab = table;;) {                            // retry loop
        Node<K,V> f; int n, i, fh;
        if (tab == null || (n = tab.length) == 0)
            tab = initTable();                                   // CAS sizeCtl to -1, one thread allocates
        else if ((f = tabAt(tab, i = (n - 1) & hash)) == null) {
            if (casTabAt(tab, i, null, new Node<>(hash, key, value)))
                break;                                           // empty bin: lock-free insert
        }
        else if ((fh = f.hash) == MOVED)
            tab = helpTransfer(tab, f);                          // a resize is running: help, then retry
        else {
            V oldVal = null;
            synchronized (f) {                                   // lock ONLY this bin's head node
                if (tabAt(tab, i) == f) {                        // re-check the head didn't change
                    // fh >= 0: walk the list, replace the value or append a Node at the tail
                    // f instanceof TreeBin: putTreeVal(...)
                }
            }
            if (binCount != 0) {
                if (binCount >= TREEIFY_THRESHOLD) treeifyBin(tab, i);
                if (oldVal != null) return oldVal;
                break;
            }
        }
    }
    addCount(1L, binCount);                                      // update size, maybe trigger resize
    return null;
}
```
JDK 9+ also adds a lock-free shortcut for `putIfAbsent`: if the bin's **head** already holds the key, it returns the existing value without locking.

#### Where exactly the lock happens (animated)

![Where ConcurrentHashMap locks, animated](images/chm_where_lock_happens_animated.svg)

What the animation walks through:
1. **T1 `put(cat)`**: its bin is **empty**, so a single `casTabAt(null → node)` stores the node. There is **no lock** at all.
2. **T2 `put(dog)`**: its bin already has nodes, so it runs `synchronized (f)`, where `f` is the **first node of that bin** ("ant"). Only this one bin is locked.
3. **T3 `put(eel)`**: same bin, so it **blocks** until T2 leaves the `synchronized` block.
4. **T4 `get(ant)`**: reads the **same locked bin** without blocking. The table slots and `Node.val`/`next` are `volatile`, so it sees a consistent chain.
5. **T5 `put(fox)`**: a different bin with a different lock object, so it runs **in parallel** with T2.
6. **`size()`**: adds up `baseCount` + `CounterCell[]`. No lock.
7. **Resize**: `transfer()` locks **one bin at a time** while moving it, then leaves a `ForwardingNode` (MOVED). A thread whose `put` hits MOVED helps with the resize.

**Lock map for every method** (JDK 9+):

| Operation | Empty bin | Bin has nodes |
|---|---|---|
| `get`, `containsKey`, `getOrDefault`, iteration | no lock | no lock (volatile reads) |
| `put` | CAS | `synchronized(first node)` |
| `putIfAbsent` | CAS | key is the first node → returns, **no lock**; otherwise bin lock |
| `computeIfAbsent` | locks a **`ReservationNode`** placeholder while the function runs | key is the first node → returns, **no lock**; otherwise bin lock |
| `computeIfPresent` | nothing to do, no lock | bin lock |
| `compute` | `ReservationNode` lock | bin lock |
| `merge` | CAS the given value (the function isn't needed) | bin lock |
| `remove`, `replace` | nothing to do | bin lock |
| `size`, `mappingCount`, `isEmpty` | no lock | no lock |
| `clear` | — | locks bins **one by one**, never the whole map |
| resize (`transfer`) | CAS a ForwardingNode | locks each bin while moving it |

#### `get()`: completely lock-free

![Lock-free get](images/04_get_lock_free.svg)

```java
public V get(Object key) {                                       // simplified JDK source
    Node<K,V>[] tab; Node<K,V> e, p; int n, eh; K ek;
    int h = spread(key.hashCode());
    if ((tab = table) != null && (n = tab.length) > 0 &&
        (e = tabAt(tab, (n - 1) & h)) != null) {                 // volatile read of the bin
        if ((eh = e.hash) == h) {
            if ((ek = e.key) == key || (ek != null && key.equals(ek)))
                return e.val;                                    // hit on the head
        }
        else if (eh < 0)                                         // TreeBin or ForwardingNode
            return (p = e.find(h, key)) != null ? p.val : null;
        while ((e = e.next) != null) {                           // walk volatile next pointers
            if (e.hash == h && ((ek = e.key) == key || (ek != null && key.equals(ek))))
                return e.val;
        }
    }
    return null;
}
```
No `synchronized`, no CAS. Correctness comes from **volatile reads** of the table slot, `val` and `next`, and from writers only **publishing fully constructed nodes**. A `get()` that overlaps a `put()` may return the old or the new value, and both are valid.

#### The role of `volatile` in ConcurrentHashMap

`get()` takes **no lock**, yet it never sees a half-built entry or a "lost" update. The tool that makes that possible is **`volatile`** (plus its array-slot equivalents), working together with CAS and `synchronized`.

##### What `volatile` guarantees (Java Memory Model)

![volatile visibility](images/14_volatile_visibility.svg)

Each CPU core has its own caches, and both the compiler and the CPU may **reorder** instructions. With a plain field, a write made by one thread may stay invisible to another thread for an arbitrarily long time, or become visible in a different order than it was written. Declaring a field `volatile` gives two guarantees:

1. **Visibility.** A write to a volatile field is visible to every later read of that field by other threads. No thread keeps using a stale cached copy.
2. **Ordering (happens-before).** Everything a thread wrote **before** a volatile write is visible to another thread **after** it reads that volatile field. This is called *safe publication*: build an object completely, then publish it through a volatile write, and readers see it fully initialized.

What `volatile` does **not** give you: **atomicity of compound actions**. `count++` on a volatile `int` is still read, add, write, and two threads can still lose an update. That's why CHM also uses **CAS** (atomic compare-and-swap) and **`synchronized`** for writes.

| Tool | Gives | CHM uses it for |
|---|---|---|
| `volatile` read/write | visibility + ordering | lock-free `get()`, publishing nodes and tables, control fields |
| CAS (`compareAndSet`) | atomic single-field update without a lock | inserting into an empty bin, `sizeCtl`, `baseCount`, `transferIndex` |
| `synchronized (head)` | mutual exclusion for a block of code | modifying a non-empty bin (walk the chain, append, replace, treeify) |

##### Where CHM uses `volatile`

![volatile fields in CHM](images/15_volatile_fields_in_chm.svg)

```java
// java.util.concurrent.ConcurrentHashMap (JDK 8+)
transient volatile Node<K,V>[] table;               // current bin array
private transient volatile Node<K,V>[] nextTable;   // non-null only during a resize
private transient volatile long baseCount;          // element count (uncontended path)
private transient volatile int sizeCtl;             // -1 = initializing, < -1 = resizing, > 0 = next threshold
private transient volatile int transferIndex;       // next bin index to hand out during a resize
private transient volatile int cellsBusy;           // spin-lock for creating/resizing counterCells
private transient volatile CounterCell[] counterCells;

static class Node<K,V> implements Map.Entry<K,V> {
    final int hash;              // final: safely visible once the node is published
    final K key;                 // final
    volatile V val;              // volatile: a value replaced by put() is seen by lock-free get()
    volatile Node<K,V> next;     // volatile: a node appended to the chain is seen by lock-free get()
}
```

**Why each one matters:**
- **`table` / `nextTable`**: initialization and resizing *replace* the array. A reader must see the new array reference (and its contents) as soon as it's published, and must never keep using a stale one.
- **`Node.val`**: `put("k", newValue)` on an existing key just assigns `e.val = value` inside the bin lock. Because `val` is volatile, a concurrent `get("k")`, which takes no lock, sees either the old or the new value, and never garbage.
- **`Node.next`**: appending to a chain sets `last.next = newNode`. The volatile write publishes the fully constructed node, so a reader walking the chain sees it with its `hash`, `key` and `val` already set.
- **`hash` and `key` are `final`**: the JMM guarantees that final fields of a properly published object are visible, so readers never see a node with a missing key.
- **`sizeCtl`, `baseCount`, `transferIndex`, `cellsBusy`**: control and counter fields that many threads read and **CAS**. They're volatile so every thread sees the latest value before attempting its CAS.

##### Array slots: "volatile" without the keyword
A Java array element can't be declared volatile: `volatile Node[] table` only makes the **reference to the array** volatile, not `table[i]`. A plain `table[i]` read could see a stale `null`. CHM therefore reads and writes slots through `Unsafe` methods with explicit memory semantics:

```java
static final <K,V> Node<K,V> tabAt(Node<K,V>[] tab, int i) {                 // volatile-style read
    return (Node<K,V>) U.getReferenceAcquire(tab, ((long) i << ASHIFT) + ABASE);
}
static final <K,V> boolean casTabAt(Node<K,V>[] tab, int i, Node<K,V> c, Node<K,V> v) {  // CAS
    return U.compareAndSetReference(tab, ((long) i << ASHIFT) + ABASE, c, v);
}
static final <K,V> void setTabAt(Node<K,V>[] tab, int i, Node<K,V> v) {      // volatile-style write
    U.putReferenceRelease(tab, ((long) i << ASHIFT) + ABASE, v);
}
// (JDK 8 used getObjectVolatile / compareAndSwapObject / putObjectVolatile; same idea)
```
- **`tabAt`** is used by `get()` and at the start of `putVal`, to read the current head of bin *i*.
- **`casTabAt`** makes the first insert into an empty bin atomic **and** visible, with no lock.
- **`setTabAt`** publishes a new bin head, e.g. a `ForwardingNode` or `TreeBin` during resize and treeify.

##### Putting it together: why lock-free `get()` is safe
1. `get()` reads `table` (volatile), so it sees the latest array.
2. `tabAt(tab, i)` (acquire read) sees the latest head node of the bin.
3. `final hash/key` are visible, so comparing keys is safe.
4. It follows `next` (volatile), so it sees nodes appended by writers.
5. It returns `val` (volatile), so it sees the latest value written by a completed `put()`.

A write that is **still in progress** may or may not be seen, but whatever `get()` returns is a **consistent, fully-written** value. That's exactly the guarantee in the Javadoc: retrievals reflect the results of the most recently **completed** updates.

##### Java 7 used it too
The segment-based Java 7 version followed the same idea. `HashEntry.value` and `HashEntry.next` were volatile, the segment `table` was volatile, and `get()` usually ran without taking the segment lock. Java 8 kept the volatile-read design and replaced segment locks with per-bin `synchronized` plus CAS.

> 🧠 **Interview one-liner:** CHM reads are lock-free because the table, `Node.val` and `Node.next` are volatile (and array slots are read with acquire semantics). That gives visibility and safe publication. Writers get atomicity from CAS (empty bins, counters, resize control) and `synchronized` on the bin head (non-empty bins).

#### Resizing: many threads share the work

![Cooperative resize](images/05_cooperative_resize.svg)

- When the element count passes `sizeCtl` (0.75 × capacity), `addCount()` starts a resize: it allocates `nextTable` (2× size) and sets `sizeCtl` to a negative "resize stamp".
- Bins are transferred **from the end of the table** in **strides** (at least 16 bins per thread). Each finished bin is replaced by a **`ForwardingNode`**.
- Any writer that hits a `ForwardingNode` calls **`helpTransfer()`** and takes a stride itself. That is why a resize under load finishes faster instead of blocking everyone.
- Readers never wait. `get()` on a moved bin follows the `ForwardingNode` into `nextTable`.
- Each old bin *i* splits into new bins *i* and *i + n* (the same lo/hi trick as `HashMap`).

#### Counting without a hot spot: `size()` and `mappingCount()`

![Striped counters](images/06_size_counter_cells.svg)

A single `AtomicLong` counter would become the most contended field in the map. Instead, CHM CASes `baseCount`, and when that CAS fails it spreads increments over **`CounterCell[]`** (the same idea as `LongAdder`). `size()` / `mappingCount()` return `baseCount + Σ cells`: a **moment-in-time estimate** while other threads are writing. Prefer **`mappingCount()`**: it returns a `long`, while `size()` is capped at `Integer.MAX_VALUE`.

#### Atomic compound operations: the real reason to use CHM

![Atomic compound operations](images/10_atomic_compound_ops.svg)

Every single method is thread-safe, but **a sequence of calls is not**. Use the atomic methods, which run under the bin lock:

```java
// ❌ lost updates: two threads both read 5 and both write 6
Integer c = counts.get(word);
counts.put(word, c == null ? 1 : c + 1);

// ✅ atomic
counts.merge(word, 1, Integer::sum);                       // word count
counts.compute(word, (k, v) -> v == null ? 1 : v + 1);      // same, more general

// ✅ thread-safe multimap / cache
Map<String, List<Order>> byCustomer = new ConcurrentHashMap<>();
byCustomer.computeIfAbsent(customerId, k -> new CopyOnWriteArrayList<>()).add(order);

// ✅ hot counters: avoid boxing churn with LongAdder values
ConcurrentHashMap<String, LongAdder> hits = new ConcurrentHashMap<>();
hits.computeIfAbsent(url, k -> new LongAdder()).increment();
```
Rules: keep the lambdas **short** (the bin stays locked while they run). **Never modify the same map** from inside `compute*` (Java 9+ throws `IllegalStateException: Recursive update`). Returning `null` from `compute`/`computeIfPresent` **removes** the mapping.

#### Are these methods missing from a normal `Map`? No: the difference is atomicity

A common misunderstanding: `putIfAbsent`, `computeIfAbsent`, `computeIfPresent`, `compute`, `merge`, `replace(k, old, new)` and `remove(k, v)` are **not** exclusive to `ConcurrentHashMap`. Since **Java 8** they are all **default methods on `java.util.Map`**, so `HashMap`, `TreeMap`, `LinkedHashMap` and every other map has them. (`ConcurrentMap` introduced `putIfAbsent`, `remove(k, v)` and `replace` back in Java 5. Java 8 added them to `Map` for everyone.)

What differs is the **guarantee** behind the same method name:

![Same methods, different guarantees](images/12_same_methods_different_guarantees.svg)

**1. `Map`'s default implementation is plain check-then-act.** Simplified from the JDK:
```java
// java.util.Map (default method)
default V merge(K key, V value, BiFunction<? super V, ? super V, ? extends V> fn) {
    V oldValue = get(key);                                   // step 1: read
    V newValue = (oldValue == null) ? value : fn.apply(oldValue, value);  // step 2: compute
    if (newValue == null) remove(key); else put(key, newValue);           // step 3: write
    return newValue;
}
```
Another thread can run between steps 1 and 3. `HashMap` overrides these methods (to avoid hashing twice), but adds **no locking**. They are convenient single-threaded shortcuts, **not** thread-safe operations.

**2. The same code on several threads (animated + real run):**

![merge race: HashMap vs ConcurrentHashMap, animated](images/chm_merge_race_hashmap_vs_chm_animated.svg)

```java
import java.util.*;
import java.util.concurrent.*;

public class LostUpdateDemo {
    static int run(Map<String, Integer> map, boolean useMerge) throws InterruptedException {
        ExecutorService pool = Executors.newFixedThreadPool(8);
        for (int i = 0; i < 100_000; i++) {
            pool.execute(() -> {
                if (useMerge) {
                    map.merge("home", 1, Integer::sum);                 // one atomic call (on CHM)
                } else {
                    Integer old = map.get("home");                      // check ...
                    map.put("home", old == null ? 1 : old + 1);         // ... then act: NOT atomic anywhere
                }
            });
        }
        pool.shutdown();
        pool.awaitTermination(1, TimeUnit.MINUTES);
        return map.get("home");
    }

    public static void main(String[] args) throws InterruptedException {
        System.out.println("expected                         : 100000");
        System.out.println("HashMap           merge          : " + run(new HashMap<>(), true));
        System.out.println("ConcurrentHashMap get + put      : " + run(new ConcurrentHashMap<>(), false));
        System.out.println("ConcurrentHashMap merge          : " + run(new ConcurrentHashMap<>(), true));
    }
}
```

Output (the wrong numbers change from run to run):

```
expected                         : 100000
HashMap           merge          : 96845
ConcurrentHashMap get + put      : 95799
ConcurrentHashMap merge          : 100000
```

The middle line is the important one: **using a ConcurrentHashMap does not make your code atomic**. Each call is thread-safe, but `get` followed by `put` is two calls, and other threads can run in between.

**3. Who guarantees what:**

| Implementation | Has `compute`/`merge`/`putIfAbsent`? | Atomic? | How |
|---|---|---|---|
| `Map` default method | ✅ | ❌ | `get` → function → `put`, separate steps |
| `HashMap`, `LinkedHashMap`, `TreeMap` | ✅ | ❌ | optimized single-threaded code, no locks |
| `Collections.synchronizedMap(...)`, `Hashtable` | ✅ | ✅ | the **whole map** is locked for the call (correct, but everything else waits) |
| `ConcurrentMap` default method | ✅ | ✅ | lock-free **retry loop** with `putIfAbsent`/`replace`; the function **may run more than once** |
| **`ConcurrentHashMap`** | ✅ | ✅ | only **that key's bin** is locked; `computeIfAbsent`/`compute` apply the function **at most once** |
| `ConcurrentSkipListMap` | ✅ | ⚠️ | `putIfAbsent`/`replace`/`remove` are atomic, but the Javadoc says `compute*` functions are **not guaranteed** to be applied once atomically |

**So the real reason to use CHM** isn't that it *has* these methods. It's that CHM makes them **atomic per key without locking the whole map**, so different keys still proceed in parallel. That combination of correct read-modify-write, scalable concurrency and a function applied at most once is what neither `HashMap` (not safe) nor `synchronizedMap` (one global lock) gives you.

> 💡 The "at most once" guarantee matters when the function is expensive or has side effects, e.g. `cache.computeIfAbsent(key, k -> loadFromDatabase(k))`. With CHM, two threads asking for the same missing key trigger **one** database load; the second thread waits and reuses the result. A `ConcurrentMap` default implementation could load twice and discard one result.

![computeIfAbsent at most once, animated](images/chm_compute_if_absent_at_most_once_animated.svg)

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

public class AtMostOnceDemo {
    static String run(Map<String, String> cache) throws InterruptedException {
        AtomicInteger loads = new AtomicInteger();
        CountDownLatch go = new CountDownLatch(1);
        Callable<String> request = () -> {
            go.await();                                          // both threads start together
            return cache.computeIfAbsent("user:42", k -> {
                loads.incrementAndGet();
                sleep(200);                                      // slow DB call
                return "Alice";
            });
        };
        ExecutorService pool = Executors.newFixedThreadPool(2);
        try {
            List<Future<String>> results = List.of(pool.submit(request), pool.submit(request));
            go.countDown();
            StringBuilder out = new StringBuilder();
            for (Future<String> f : results) {
                try { out.append(f.get()); }
                catch (ExecutionException e) { out.append(e.getCause().getClass().getSimpleName()); }
                out.append("  ");
            }
            return out + "DB loads: " + loads.get();
        } finally {
            pool.shutdown();                                     // always, or the JVM never exits
        }
    }

    public static void main(String[] args) throws InterruptedException {
        for (int i = 1; i <= 3; i++) {
            System.out.println("run " + i + "  HashMap           -> " + run(new HashMap<>()));
            System.out.println("run " + i + "  ConcurrentHashMap -> " + run(new ConcurrentHashMap<>()));
        }
    }

    static void sleep(long ms) { try { Thread.sleep(ms); } catch (InterruptedException e) { } }
}
```

Output (one real run; the HashMap lines vary):

```
run 1  HashMap           -> ConcurrentModificationException  Alice  DB loads: 2
run 1  ConcurrentHashMap -> Alice  Alice  DB loads: 1
run 2  HashMap           -> Alice  ConcurrentModificationException  DB loads: 2
run 2  ConcurrentHashMap -> Alice  Alice  DB loads: 1
run 3  HashMap           -> Alice  Alice  DB loads: 2
run 3  ConcurrentHashMap -> Alice  Alice  DB loads: 1
```

* **HashMap:** both threads see the key as missing, so the loader **always runs twice**. In most runs one thread also gets a `ConcurrentModificationException`: since Java 9, `HashMap.computeIfAbsent` checks whether `modCount` changed while your function was running (the other thread's insert changed it).
* **ConcurrentHashMap:** one load, and both threads get `"Alice"`, every time.
* Note the `finally { pool.shutdown(); }`. Without it, a single exception from `get()` ends `main` while the pool's non-daemon threads keep the JVM running forever. (That is exactly how the first version of this demo hung.)

How CHM does it: the bin is empty, so T1 CASes a **`ReservationNode`** into it and holds its lock while the loader runs. T2 finds the reservation, blocks on that lock, then finds `"Alice"` and returns it **without running the loader**. The downside: anything else that hashes to the same bin also waits for the whole 200 ms, so keep loaders reasonably fast.

#### What `computeIfAbsent`, `computeIfPresent`, `compute` and `merge` actually do

All four do a **read-modify-write on one key in one call**: look up the current value, run your function, then store, replace or remove the result. They differ in **when your function is called** and **what it receives**.

![compute family](images/13_compute_family.svg)

**The golden rule for all four:** if your function returns **`null`**, the mapping is **removed** (or simply not created). That's also why `ConcurrentHashMap` can't store `null` values: `null` means "no mapping".

Starting state for the examples:
```java
ConcurrentHashMap<String, Integer> stock = new ConcurrentHashMap<>(Map.of("apple", 2));   // {apple=2}
```

##### 1. `computeIfAbsent(key, k -> newValue)`: create a value only if the key is missing
- **Key absent:** calls `fn(key)`. A non-null result is stored and returned. A `null` result stores nothing and returns `null`.
- **Key present:** `fn` is **not called**, and the existing value is returned.
```java
stock.computeIfAbsent("kiwi",  k -> 10);    // kiwi missing -> fn runs -> {apple=2, kiwi=10}, returns 10
stock.computeIfAbsent("apple", k -> 99);    // apple present -> fn NOT called -> returns 2, unchanged

// Most common use: lazy cache, and "multimap" (map of lists)
Map<String, List<String>> byDept = new ConcurrentHashMap<>();
byDept.computeIfAbsent("IT", d -> new CopyOnWriteArrayList<>()).add("Alice");  // creates the list once
byDept.computeIfAbsent("IT", d -> new CopyOnWriteArrayList<>()).add("Bob");    // reuses the same list

Map<Long, User> cache = new ConcurrentHashMap<>();
User u = cache.computeIfAbsent(id, this::loadUserFromDb);   // CHM: at most ONE db load per missing id
```
> **`putIfAbsent` vs `computeIfAbsent`:** `putIfAbsent(k, new ExpensiveObject())` **always builds the object**, even when the key already exists, and it returns the **previous** value (`null` if newly added). `computeIfAbsent` builds it **only when needed** (lazily) and returns the **current** value, which makes it ideal for chaining like `.add(...)` above.

##### 2. `computeIfPresent(key, (k, old) -> newValue)`: update only if the key exists
- **Key present:** `newValue = fn(key, old)`. A non-null result replaces the value, and `null` **removes** the key.
- **Key absent:** `fn` is **not called**. Nothing happens and it returns `null`.
```java
stock.computeIfPresent("apple", (k, v) -> v - 1);                // {apple=1}
stock.computeIfPresent("apple", (k, v) -> v > 1 ? v - 1 : null); // 1 -> null -> apple REMOVED
stock.computeIfPresent("mango", (k, v) -> v - 1);                // mango absent -> no-op, returns null
```
Typical use: decrement a counter or stock level and drop the entry when it reaches zero, or refresh an existing session without creating new ones.

##### 3. `compute(key, (k, oldOrNull) -> newValue)`: always runs, handles both cases
- `fn` is **always called**. It gets the current value, or `null` if the key is absent.
- A non-null result is stored (inserted or replaced). A `null` result removes the key (or does nothing if it was absent).
```java
stock.compute("apple", (k, v) -> v == null ? 1 : v + 1);   // works whether apple exists or not
stock.compute("banana", (k, v) -> v == null ? 1 : v + 1);  // banana absent -> v is null -> {banana=1}
stock.compute("banana", (k, v) -> null);                   // returns null -> banana REMOVED
```
It's the most general of the four; the other three are special cases of it. Use it when the logic needs to look at the old value **and** handle absence itself (e.g. "increment, but cap at 100", or "append to a string, creating it if missing").

##### 4. `merge(key, value, (old, value) -> newValue)`: combine a new value with the existing one
- **Key absent:** stores `value` **as-is**. `fn` is **not called**.
- **Key present:** `newValue = fn(old, value)`. A non-null result replaces the value, and `null` **removes** the key.
- `value` must not be `null` (`NullPointerException`).
```java
ConcurrentHashMap<String, Integer> counts = new ConcurrentHashMap<>();
for (String w : List.of("a", "b", "a", "a")) {
    counts.merge(w, 1, Integer::sum);       // word count: {a=3, b=1}
}
counts.merge("a", 5, Math::max);            // keep the larger value -> a=5
counts.merge("b", 0, (old, v) -> null);     // returning null -> b REMOVED

ConcurrentHashMap<String, String> tags = new ConcurrentHashMap<>();
tags.merge("post1", "java", (old, v) -> old + "," + v);   // {post1=java}
tags.merge("post1", "sql",  (old, v) -> old + "," + v);   // {post1=java,sql}
```
`merge` is the shortest way to write **counters and accumulators**: `counts.merge(key, 1, Integer::sum)` replaces the whole `get → null check → +1 → put` dance.

##### Side-by-side cheat sheet

| Method | Function called when | Function receives | Key absent | Key present | Function returns `null` | Returns |
|---|---|---|---|---|---|---|
| `putIfAbsent(k, v)` | (no function) | – | store `v` | no change | – | **previous** value (or `null`) |
| `computeIfAbsent(k, fn)` | key absent | `k` | store `fn(k)` | no change | nothing stored | **current** value |
| `computeIfPresent(k, fn)` | key present | `k, old` | no-op | replace | **remove** | new value (or `null`) |
| `compute(k, fn)` | **always** | `k, old or null` | store result | replace | remove / nothing | new value (or `null`) |
| `merge(k, v, fn)` | key present | `old, v` | store `v` | replace with `fn(old, v)` | **remove** | new value (or `null`) |

The same table, animated: each cell is checked on both `HashMap` and `ConcurrentHashMap`, and the last column shows what CHM locks for that method.

![compute family on HashMap vs ConcurrentHashMap, animated](images/chm_compute_family_animated.svg)

##### HashMap vs ConcurrentHashMap: the same methods side by side (real run)

```java
import java.util.*;
import java.util.concurrent.ConcurrentHashMap;

public class MethodsDemo {
    static void show(String label, Map<String, Integer> m, java.util.function.Function<Map<String, Integer>, Object> op) {
        try {
            Object r = op.apply(m);
            System.out.printf("%-34s returns %-5s map=%s%n", label, r, m);
        } catch (Exception e) {
            System.out.printf("%-34s throws  %s%n", label, e.getClass().getSimpleName());
        }
    }

    public static void main(String[] args) {
        for (Map<String, Integer> m : List.<Map<String, Integer>>of(new HashMap<>(), new ConcurrentHashMap<>())) {
            System.out.println("== " + m.getClass().getSimpleName() + " starting with {apple=2}");
            m.put("apple", 2);
            show("putIfAbsent(apple, 9)", m, x -> x.putIfAbsent("apple", 9));
            show("putIfAbsent(kiwi, 9)", m, x -> x.putIfAbsent("kiwi", 9));
            show("computeIfAbsent(apple, k->99)", m, x -> x.computeIfAbsent("apple", k -> 99));
            show("computeIfAbsent(fig, k->null)", m, x -> x.computeIfAbsent("fig", k -> null));
            show("computeIfPresent(apple, v-1)", m, x -> x.computeIfPresent("apple", (k, v) -> v - 1));
            show("computeIfPresent(mango, v-1)", m, x -> x.computeIfPresent("mango", (k, v) -> v - 1));
            show("compute(pear, v==null?1:v+1)", m, x -> x.compute("pear", (k, v) -> v == null ? 1 : v + 1));
            show("compute(pear, ->null)", m, x -> x.compute("pear", (k, v) -> null));
            show("merge(kiwi, 1, sum)", m, x -> x.merge("kiwi", 1, Integer::sum));
            show("merge(plum, 1, sum)", m, x -> x.merge("plum", 1, Integer::sum));
            show("merge(plum, 1, ->null)", m, x -> x.merge("plum", 1, (a, b) -> null));
            show("put(nul, null)", m, x -> x.put("nul", null));
            show("putIfAbsent(nul, 5)", m, x -> x.putIfAbsent("nul", 5));
            show("get(missing) vs containsKey", m, x -> x.get("missing") + "/" + x.containsKey("missing"));
            show("computeIfAbsent nested put", m, x -> x.computeIfAbsent("a", k -> { x.put("b", 1); return 1; }));
        }
    }
}
```

Output:

```
== HashMap starting with {apple=2}
putIfAbsent(apple, 9)              returns 2     map={apple=2}
putIfAbsent(kiwi, 9)               returns null  map={apple=2, kiwi=9}
computeIfAbsent(apple, k->99)      returns 2     map={apple=2, kiwi=9}
computeIfAbsent(fig, k->null)      returns null  map={apple=2, kiwi=9}
computeIfPresent(apple, v-1)       returns 1     map={apple=1, kiwi=9}
computeIfPresent(mango, v-1)       returns null  map={apple=1, kiwi=9}
compute(pear, v==null?1:v+1)       returns 1     map={apple=1, pear=1, kiwi=9}
compute(pear, ->null)              returns null  map={apple=1, kiwi=9}
merge(kiwi, 1, sum)                returns 10    map={apple=1, kiwi=10}
merge(plum, 1, sum)                returns 1     map={plum=1, apple=1, kiwi=10}
merge(plum, 1, ->null)             returns null  map={apple=1, kiwi=10}
put(nul, null)                     returns null  map={apple=1, kiwi=10, nul=null}
putIfAbsent(nul, 5)                returns null  map={apple=1, kiwi=10, nul=5}
get(missing) vs containsKey        returns null/false map={apple=1, kiwi=10, nul=5}
computeIfAbsent nested put         throws  ConcurrentModificationException
== ConcurrentHashMap starting with {apple=2}
putIfAbsent(apple, 9)              returns 2     map={apple=2}
putIfAbsent(kiwi, 9)               returns null  map={apple=2, kiwi=9}
computeIfAbsent(apple, k->99)      returns 2     map={apple=2, kiwi=9}
computeIfAbsent(fig, k->null)      returns null  map={apple=2, kiwi=9}
computeIfPresent(apple, v-1)       returns 1     map={apple=1, kiwi=9}
computeIfPresent(mango, v-1)       returns null  map={apple=1, kiwi=9}
compute(pear, v==null?1:v+1)       returns 1     map={apple=1, kiwi=9, pear=1}
compute(pear, ->null)              returns null  map={apple=1, kiwi=9}
merge(kiwi, 1, sum)                returns 10    map={apple=1, kiwi=10}
merge(plum, 1, sum)                returns 1     map={plum=1, apple=1, kiwi=10}
merge(plum, 1, ->null)             returns null  map={apple=1, kiwi=10}
put(nul, null)                     throws  NullPointerException
putIfAbsent(nul, 5)                returns null  map={apple=1, kiwi=10, nul=5}
get(missing) vs containsKey        returns null/false map={apple=1, kiwi=10, nul=5}
computeIfAbsent nested put         returns 1     map={apple=1, a=1, kiwi=10, b=1, nul=5}
```

Single-threaded, the results are **identical**. The differences are:

| | `HashMap` | `ConcurrentHashMap` |
|---|---|---|
| results of all 5 methods (one thread) | same | same |
| atomic when several threads call them | ❌ get → fn → put; updates get lost | ✅ the whole call runs under one bin lock |
| function runs for the same missing key from 2 threads | possibly twice | **at most once** (`computeIfAbsent`, `compute`) |
| `null` values | allowed: `put(k, null)` works, and `putIfAbsent` treats a key mapped to `null` as absent (`nul=null` became `nul=5`) | `NullPointerException` for null keys/values, and `null` from the function always means "no mapping" |
| modifying the map inside the function | `ConcurrentModificationException` (Java 9+ checks `modCount`) | same bin: `IllegalStateException: Recursive update`; a different bin happens to work (above), but the javadoc forbids it |
| who else is blocked while the function runs | nobody (and nothing is protected) | only writers to **that bin** |

```java
// same bin (same key) inside compute → CHM detects it
ConcurrentHashMap<String, Integer> m = new ConcurrentHashMap<>();
m.computeIfAbsent("a", k -> m.computeIfAbsent("a", k2 -> 1) + 1);
// java.lang.IllegalStateException: Recursive update
```

##### Rules when using them on `ConcurrentHashMap`
1. **Atomic per key:** the whole read-compute-write happens while that key's bin is locked, so no update is lost (see the previous subsection).
2. **Keep the function short and fast.** Other writers to the same bin wait while it runs, so avoid slow I/O inside `compute`/`merge`. `computeIfAbsent` for a one-time cache load is the accepted exception.
3. **Never modify the same map inside the function** (e.g. calling `map.put` from inside `computeIfAbsent`). Java 9+ throws `IllegalStateException: Recursive update`, and older versions could even hang.
4. **No side effects that must happen exactly once**, except with CHM's `computeIfAbsent`/`compute`. Other `ConcurrentMap`s may retry the function.
5. **Mutable values need their own thread safety.** `computeIfAbsent(k, ...).add(x)` only makes the *creation* atomic. The later `.add(...)` runs outside the lock, so use a concurrent value type (`CopyOnWriteArrayList`, `ConcurrentLinkedQueue`, `LongAdder`), or do the add inside `compute`.

#### Extra Java 8 APIs
- **Concurrent set:** `ConcurrentHashMap.newKeySet()` or `map.keySet(defaultValue)`.
- **Parallel bulk operations:** `forEach(parallelismThreshold, action)`, `search(...)`, `reduceValues(...)` run on the common ForkJoinPool once the map is larger than the threshold:
  ```java
  long total = prices.reduceValuesToLong(1_000, Long::longValue, 0L, Long::sum);
  String firstExpensive = prices.search(1_000, (k, v) -> v > 100 ? k : null);
  ```


---

### 3. Constructors
- `ConcurrentHashMap()`
  - Default initial capacity (`16`) and load factor (`0.75`).
- `ConcurrentHashMap(int initialCapacity)`
  - Creates with given initial capacity.
- `ConcurrentHashMap(int initialCapacity, float loadFactor)`
  - Creates with given initial capacity and load factor.
- `ConcurrentHashMap(int initialCapacity, float loadFactor, int concurrencyLevel)`
  - `concurrencyLevel` is used as a hint for the estimated number of concurrently updating threads.

---

### 4. Important Methods

| Method | Description |
|---|---|
| `put(K key, V value)` | Associates key with value. If key exists, updates value. |
| `putIfAbsent(K key, V value)` | Adds entry only if key is not already associated with a value. |
| `get(Object key)` | Returns value mapped to key, or `null` if key is not present. |
| `remove(Object key)` | Removes entry for key if present. |
| `remove(Object key, Object value)` | Removes entry only if key is currently mapped to given value. |
| `replace(K key, V value)` | Replaces old value with new value only if key exists. |
| `replace(K key, V oldValue, V newValue)` | Replaces only if current value is equal to `oldValue`. |
| `size()` | Returns number of key-value pairs. |
| `isEmpty()` | Checks if map is empty. |
| `containsKey(Object key)` | Checks if key exists. |
| `containsValue(Object value)` | Checks if value exists. |
| `clear()` | Removes all mappings. |
| `keySet()` | Returns set of keys. |
| `values()` | Returns collection of values. |
| `entrySet()` | Returns set of `Map.Entry`. |
| `forEach(BiConsumer<? super K, ? super V> action)` | Performs iterator action for each entry (Java 8). |
| `compute(K key, BiFunction<? super K, ? super V, ? extends V> remappingFunction)` | Computes new value for key using remapping function. |
| `computeIfAbsent(K key, Function<? super K, ? extends V> f)` | Computes value if key is absent. |
| `computeIfPresent(K key, BiFunction<? super K, ? super V, ? extends V> f)` | Computes value if key is present. |
| `merge(K key, V value, BiFunction<? super V, ? super V, ? extends V> remappingFunction)` | If key is present, merges old and new value using function. |

---

### 5. `HashMap` vs `ConcurrentHashMap`

| Feature | `HashMap` | `ConcurrentHashMap` |
|---|---|---|
| **Thread Safety** | Not synchronized. Not thread-safe. | Thread-safe. Allows concurrent access. |
| **Null Keys/Values** | Allows one `null` key and multiple `null` values. | Does not allow `null` keys or `null` values. |
| **Synchronization** | No internal synchronization. External sync needed. | Internal fine-grained locking (bucket-level). |
| **Performance** | Poor / unsafe in multi-threaded environment. | High concurrency and better performance. |
| **Iterator** | Fail-Fast (throws `ConcurrentModificationException`). | Weakly Consistent (never throws `ConcurrentModificationException`). |
| **Modification during Iteration** | Not allowed (throws exception). | Allowed; iterator reflects some updated data. |
| **Implementation** | Array of buckets, no locking at all. | Segmented locking (pre-Java 8) / CAS + `synchronized` (Java 8+). |
| **Best for** | Single-threaded or non-concurrent use cases. | Highly concurrent applications. |

---

### 6. Iterator (Weakly Consistent)
- Iterators of `ConcurrentHashMap` are **weakly consistent**.
- They reflect some (but not necessarily all) modifications made after creation.
- They **never throw `ConcurrentModificationException`** during iteration.

![Iterator Weakly Consistent Diagram](images/07_iterator_weakly_consistent.svg)

#### ConcurrentModificationException: HashMap vs ConcurrentHashMap (animated + real run)

![fail-fast HashMap vs weakly consistent CHM, animated](images/chm_vs_hashmap_cme_animated.svg)

**Why HashMap throws:** every structural change (add or remove a key) does `modCount++`. The iterator copies it into `expectedModCount` when it is created, and every `next()` checks `modCount == expectedModCount`. If they differ, it throws `ConcurrentModificationException`. **Despite the name, a single thread is enough to trigger it.**
**Why CHM never throws:** it has no `modCount` at all. Its iterator (a `Traverser`) walks the table bin by bin using volatile reads. It is always safe, but it may or may not see changes made after it started.

```java
import java.util.*;
import java.util.concurrent.ConcurrentHashMap;

public class CmeDemo {
    static Map<String, Integer> fill(Map<String, Integer> m) {
        m.put("a", 1); m.put("b", 2); m.put("c", 3);
        return m;
    }

    public static void main(String[] args) throws Exception {
        // 1. HashMap: modify the map directly inside a for-each -> fail-fast
        Map<String, Integer> hm = fill(new HashMap<>());
        try {
            for (String k : hm.keySet()) {
                System.out.println("HashMap visiting " + k);
                if (k.equals("a")) hm.remove("b");                 // structural change: modCount++
            }
        } catch (ConcurrentModificationException e) {
            System.out.println("HashMap -> ConcurrentModificationException");
        }

        // 2. HashMap: the safe ways
        Map<String, Integer> hm2 = fill(new HashMap<>());
        Iterator<String> it = hm2.keySet().iterator();
        while (it.hasNext()) if (it.next().equals("b")) it.remove();   // iterator keeps expectedModCount in sync
        hm2.keySet().removeIf(k -> k.equals("c"));
        System.out.println("HashMap after iterator.remove + removeIf: " + hm2);

        // 3. ConcurrentHashMap: modify freely while iterating
        Map<String, Integer> chm = fill(new ConcurrentHashMap<>());
        for (String k : chm.keySet()) {
            System.out.println("CHM visiting " + k);
            if (k.equals("a")) { chm.remove("b"); chm.put("z", 26); }
        }
        System.out.println("CHM after loop: " + chm + "  (no exception)");

        // 4. another thread writes while we iterate
        for (Map<String, Integer> m : List.<Map<String, Integer>>of(new HashMap<>(), new ConcurrentHashMap<>())) {
            for (int i = 0; i < 100_000; i++) m.put("k" + i, i);
            Thread writer = new Thread(() -> { for (int i = 0; i < 100_000; i++) m.put("new" + i, i); });
            writer.start();
            String result;
            try {
                long sum = 0;
                for (int v : m.values()) sum += v;
                result = "finished iterating";
            } catch (ConcurrentModificationException e) {
                result = "ConcurrentModificationException";
            }
            writer.join();
            System.out.println(m.getClass().getSimpleName() + " + writer thread -> " + result);
        }
    }
}
```

Output:

```
HashMap visiting a
HashMap -> ConcurrentModificationException
HashMap after iterator.remove + removeIf: {a=1}
CHM visiting a
CHM visiting b
CHM visiting c
CHM visiting z
CHM after loop: {a=1, c=3, z=26}  (no exception)
HashMap + writer thread -> ConcurrentModificationException
ConcurrentHashMap + writer thread -> finished iterating
```

Notice **`CHM visiting b`**: `b` was removed before the iterator reached it, but the iterator had already read ahead to that node, so it still returned it. And `z`, added during the loop, *was* visited because it landed in a bin the iterator hadn't reached yet. That is what "weakly consistent" means: no exception and no corruption, but no promise about seeing (or not seeing) concurrent changes.

| | `HashMap` | `ConcurrentHashMap` |
|---|---|---|
| change detection | `modCount` vs `expectedModCount` | none |
| `map.remove/put` inside a for-each | `ConcurrentModificationException` | allowed |
| `iterator.remove()`, `removeIf` | safe | safe |
| another thread writes during iteration | CME **at best**. It is detected only on a best-effort basis, and the real danger is silent corruption | safe; may or may not see the new entries |
| `synchronizedMap` | the same fail-fast iterator. You must hold `synchronized (map)` for the whole loop | — |

---

### 7. Example

```java
ConcurrentHashMap<Integer, String> map = new ConcurrentHashMap<>();
map.put(1, "One");
map.put(2, "Two");
map.putIfAbsent(3, "Three"); // adds only if absent
map.replace(1, "ONE");       // replaces value for key 1
map.remove(2);               // removes key 2
System.out.println(map);     // {1=ONE, 3=Three}

// Iterating (weakly consistent)
map.forEach((k, v) -> System.out.println(k + " -> " + v));
// No ConcurrentModificationException even if map is modified during iteration.
```

---

### 8. Important Points
- **Does not allow `null` keys or `null` values.**
- **Highly concurrent** — reads don't block writes.
- Writes to different buckets can happen in parallel.
- `size()` is not guaranteed to be an exact constant in the presence of concurrent updates.
- Not fail-fast; it is **weakly consistent**.
- Preferred over `Hashtable` and `Collections.synchronizedMap` in modern Java.

---

### 9. Summary
- 🌟 **`ConcurrentHashMap` is thread-safe and high-performance.**
- 🔒 **Uses fine-grained locking / CAS for concurrency.**
- 🚫 **`null` keys and `null` values are NOT allowed.**
- 🔄 **Iterator is weakly consistent, never throws `ConcurrentModificationException`.**
- 🏆 **Best choice for concurrent applications.**

---

Let's break down what your document covers: how `ConcurrentHashMap` differs from a `synchronizedMap`, how to construct one, and how to insert into it.

## Why `ConcurrentHashMap` Exists at All

You *could* just wrap a regular `HashMap` like this:
```java
Map<String, Integer> map = Collections.synchronizedMap(new HashMap<>());
```
This works, but it's a blunt instrument — and `ConcurrentHashMap` was built specifically to fix its weaknesses.

## Key Differences: `ConcurrentHashMap` vs `synchronizedMap`

### 1. Locking Granularity → Performance

![synchronizedMap vs ConcurrentHashMap locking](images/01_syncmap_vs_chm_locking.svg)

![One map lock vs one lock per bin, animated](images/chm_vs_synchronizedmap_lock_animated.svg)

| | `synchronizedMap` | `ConcurrentHashMap` |
|---|---|---|
| Lock scope | **Entire map** locked on every operation | Only a **portion/segment/bucket** locked |
| Concurrent access | Two threads accessing *different* keys still block each other | Two threads on *different* segments run in parallel |
| Result | Slower under contention | Much better throughput under concurrent load |

Think of `synchronizedMap` like a single-door office — everyone waits in one line no matter which department they need. `ConcurrentHashMap` is like an office with separate doors per department — as long as two people want different departments, they walk right in simultaneously.

> Note: pre-Java 8, this was literally implemented via **segment locking** (16 segments by default, controlled by the old "concurrency level" parameter). Since Java 8, the internals changed to lock at the level of individual **bins (buckets)** in the hash table using synchronized blocks + CAS operations, which is even finer-grained — but the conceptual takeaway ("not one giant lock") still holds.

![Java 7 segments vs Java 8 bins](images/11_java7_segments_vs_java8_bins.svg)

### 2. Iterator Behavior

- `synchronizedMap`'s iterator is **fail-fast** — if the map is structurally modified while iterating (and you didn't manually synchronize the iteration block), it throws `ConcurrentModificationException`.
- `ConcurrentHashMap`'s iterator is **weakly consistent** — it will **never** throw `ConcurrentModificationException`, even if another thread modifies the map mid-iteration. It reflects the state of the map at some point during (or since) the iteration began, but not necessarily every single change.

This is conceptually similar to what you saw with `CopyOnWriteArrayList`'s snapshot iterator — except `ConcurrentHashMap` doesn't fully snapshot the whole structure; it just guarantees the traversal won't throw and won't corrupt, even though it may or may not observe concurrent updates.

### 3. Null Handling

![Null ambiguity](images/08_null_ambiguity.svg)

- `ConcurrentHashMap` **disallows** null keys and null values entirely — attempting `map.put(null, 1)` or `map.put("a", null)` throws `NullPointerException`.
- `synchronizedMap` (backed by `HashMap`) allows **one null key** and multiple null values.

**Why the restriction in `ConcurrentHashMap`?** In a concurrent context, `map.get(key)` returning `null` is ambiguous — does it mean "key not present" or "key present with null value"? In a single-threaded `HashMap` you can disambiguate with `containsKey()`. But in a concurrent map, between your `get()` and your `containsKey()` call, another thread could have changed the map — so that check-then-act pattern isn't reliable. Disallowing null values sidesteps this ambiguity entirely.

## Constructors

### 1. No-arg constructor
```java
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();
```
- Initial capacity: **16**
- Load factor: **0.75**

### 2. Constructor with initial capacity
```java
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>(50);
```
- Useful when you know roughly how many entries you'll store upfront — avoids repeated internal resizing (which involves rehashing all entries into a bigger table).
- Load factor still defaults to 0.75.

### 3. Constructor with initial capacity + load factor
```java
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>(50, 0.9f);
```
- Load factor controls **when resizing is triggered**: `resize threshold = capacity × loadFactor`.
- A higher load factor (closer to 1.0) means the table fills up more before resizing — fewer resizes, but potentially more hash collisions per bucket (slightly slower lookups on average).
- A lower load factor means more frequent resizing but shallower buckets (faster average lookups), at the cost of more memory and copy overhead.

### 4. Constructor taking another `Map`
```java
Map<String, Integer> existing = Map.of("a", 1, "b", 2);
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>(existing);
```
- Copies all entries from `existing` into the new map.
- Resulting capacity is sized to match the passed map's size; load factor defaults to 0.75.

### 5. Constructor with capacity, load factor, and concurrency level
```java
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>(50, 0.75f, 16);
```
- The third parameter, **concurrency level**, was meaningful *before Java 8* — it hinted at the number of internal segments (i.e., expected number of concurrently updating threads), directly controlling lock striping.
- **Since Java 8**, the internal implementation abandoned the fixed-segment design in favor of a more granular, per-bin locking scheme (plus `synchronized` + CAS on individual nodes). So this parameter is now essentially a **legacy/no-op hint** — kept only so old code compiles and runs, not because it meaningfully changes behavior anymore.

## Inserting into a `ConcurrentHashMap`

### 1. `put(K key, V value)`
```java
map.put("apple", 10);
map.put("apple", 20); // updates existing value to 20
```
- If `key` doesn't exist → inserts a new key-value pair.
- If `key` already exists → **overwrites** the existing value.
- Returns the **previous value** associated with the key, or `null` if there was none.

### 2. `putIfAbsent(K key, V value)`
```java
map.putIfAbsent("apple", 10);   // inserted, since absent
map.putIfAbsent("apple", 999);  // ignored, "apple" already present — stays 10
```
- Inserts only if the key is **not already present** (or is mapped to `null`, though that can't normally happen here since nulls are disallowed).
- If already present, the **existing value is left untouched** and returned.
- This is atomic — crucial in concurrent settings. Doing the equivalent manually:
  ```java
  if (!map.containsKey(key)) {
      map.put(key, value);
  }
  ```
  is **not** thread-safe (another thread could insert between the `containsKey` check and the `put` call — a classic check-then-act race). `putIfAbsent` avoids this by performing the check-and-insert as a single atomic operation.

### 3. `putAll(Map<? extends K, ? extends V> m)`
```java
Map<String, Integer> extra = Map.of("banana", 5, "cherry", 7);
map.putAll(extra);
```
- Copies every mapping from `m` into the current map.
- For any key in `m` that **already exists** in the current map, its value is **replaced** — same overwrite semantics as repeated `put()` calls.
- Note: this operation is **not atomic as a whole** — it's essentially a loop of individual `put()` calls internally, so another thread could observe a partially-completed `putAll()` in progress (some new entries visible, others not yet).

## Quick Comparison Table

| Method | Behavior if key exists | Behavior if key absent | Atomic? |
|---|---|---|---|
| `put(k, v)` | Overwrites value | Inserts | Yes (single entry) |
| `putIfAbsent(k, v)` | No change, returns existing value | Inserts | Yes |
| `putAll(m)` | Overwrites for matching keys | Inserts | No (whole-operation) — but individual puts are atomic |

## The Bigger Picture

`ConcurrentHashMap`'s design philosophy mirrors something you already saw in `CopyOnWriteArrayList`: **avoid a single global lock so that unrelated operations don't block each other**. The mechanism differs — `CopyOnWriteArrayList` uses "replace the whole array" for writes and lock-free snapshot reads; `ConcurrentHashMap` uses fine-grained locking (per-bucket, essentially) plus CAS operations so unrelated keys/buckets never contend with each other. Both achieve the same goal from different angles: **enable safe concurrent access without serializing all threads through one lock**, just optimized for different access patterns (map lookups by key vs. list iteration).

# `SynchronizedMap` — How It's Built Internally

Let's look at how `Collections.synchronizedMap()` actually works under the hood, since that's the counterpart you've been comparing `ConcurrentHashMap` against.

## How You Create One

```java
Map<String, Integer> map = new HashMap<>();
Map<String, Integer> syncMap = Collections.synchronizedMap(map);
```

`Collections.synchronizedMap()` doesn't create a new *kind* of map from scratch — it **wraps** an existing map (any `Map` implementation — `HashMap`, `TreeMap`, `LinkedHashMap`, etc.) inside a wrapper class that adds synchronization around every method call.

## The Internal Implementation

Here's roughly what `Collections.synchronizedMap()` returns (simplified from the actual JDK source):

```java
public static <K,V> Map<K,V> synchronizedMap(Map<K,V> m) {
    return new SynchronizedMap<>(m);
}

private static class SynchronizedMap<K,V> implements Map<K,V>, Serializable {
    private final Map<K,V> m;     // the backing map you passed in
    final Object mutex;           // the lock object

    SynchronizedMap(Map<K,V> m) {
        this.m = Objects.requireNonNull(m);
        mutex = this;              // lock on "this" (the wrapper itself)
    }

    SynchronizedMap(Map<K,V> m, Object mutex) {
        this.m = m;
        this.mutex = mutex;
    }

    public int size() {
        synchronized (mutex) { return m.size(); }
    }

    public V get(Object key) {
        synchronized (mutex) { return m.get(key); }
    }

    public V put(K key, V value) {
        synchronized (mutex) { return m.put(key, value); }
    }

    public V remove(Object key) {
        synchronized (mutex) { return m.remove(key); }
    }

    public boolean containsKey(Object key) {
        synchronized (mutex) { return m.containsKey(key); }
    }

    // ... every single method wraps the call to `m` in synchronized(mutex)

    public Set<K> keySet() {
        synchronized (mutex) {
            // returns a view, but iterating it still needs external synchronization!
            return new SynchronizedSet<>(m.keySet(), mutex);
        }
    }

    public Collection<V> values() {
        synchronized (mutex) {
            return new SynchronizedCollection<>(m.values(), mutex);
        }
    }
}
```

## Key Structural Points

### 1. It's a Decorator/Wrapper, not a new data structure
`SynchronizedMap` holds a **reference** to your original map (`m`) and simply delegates every method call to it — but wraps that call inside a `synchronized` block first. The actual data storage, hashing, resizing — all of that is still whatever your original map's implementation does (e.g., `HashMap`'s bucket array). `SynchronizedMap` adds **zero new storage logic**; it's purely a synchronization layer bolted on top.

### 2. One single lock (`mutex`) for the entire map
```java
mutex = this;
```
By default, the mutex is the wrapper object itself. Every method — `get`, `put`, `remove`, `size`, `containsKey`, everything — synchronizes on this **same single object**.

This means:
- If Thread A is inside `put()`, Thread B calling `get()` on a completely unrelated key **must wait** until Thread A finishes. There's no partitioning like `ConcurrentHashMap`'s bucket-level locking — it's **one lock for the whole map**, regardless of which key/entry is involved.

### 3. Optional custom mutex
```java
Map<String,Integer> syncMap = Collections.synchronizedMap(map, someLockObject);
```
There's an overload (used internally, e.g., by `synchronizedSortedMap`) that lets you supply your own lock object instead of using `this`. This is mainly used so that a map and its derived views (like `keySet()` or `entrySet()`) can all share **the same lock**, keeping them consistent with each other.

## Why Manual Synchronization Is Still Needed for Iteration

This is the most important — and most commonly misunderstood — part of `SynchronizedMap`.

Even though every individual method (`get`, `put`, `size`, etc.) is internally synchronized, **iterating over the map is not automatically safe**:

```java
Map<String, Integer> syncMap = Collections.synchronizedMap(new HashMap<>());
// ... populate it ...

// UNSAFE — even though syncMap itself is "synchronized"!
for (String key : syncMap.keySet()) {
    System.out.println(key);
}
```

Why is this unsafe? Because:
- `keySet()` internally synchronizes just long enough to **return a `Set` view**.
- But then the **iteration itself** (`hasNext()`, `next()`) happens **outside** that synchronized block, in your own calling code.
- If another thread calls `syncMap.put(...)` or `.remove(...)` while you're mid-iteration, the underlying `HashMap` structure changes — and since `HashMap`'s iterator is **fail-fast**, this throws `ConcurrentModificationException`.

**The correct, documented way to iterate** is to manually synchronize on the same mutex yourself:

```java
Map<String, Integer> syncMap = Collections.synchronizedMap(new HashMap<>());

synchronized (syncMap) {          // must be the SAME lock object the map uses internally
    for (String key : syncMap.keySet()) {
        System.out.println(key);
    }
}
```

This works because `mutex = this` — meaning the wrapper object *is* the lock, so `synchronized(syncMap)` from your code acquires the exact same lock that `put()`, `get()`, etc. use internally. This blocks any other thread from mutating the map for the entire duration of your loop.

## Visual Summary

![SynchronizedMap wrapper](images/09_synchronized_map_wrapper.svg)

## Comparison: What Each Method Actually Locks

| Aspect | `SynchronizedMap` | `ConcurrentHashMap` |
|---|---|---|
| Underlying structure | Wraps *any* existing `Map` (delegation) | Its own custom internal hash table implementation |
| Lock granularity | **One lock** for the whole map, all methods | Per-bucket / per-bin locking (Java 8+), far more parallelism |
| Iteration safety | **Not safe** unless you manually `synchronized(map) {...}` around the loop | Safe by default — weakly consistent iterator, never throws `ConcurrentModificationException` |
| Null keys/values | Allowed (inherits from backing map, e.g. `HashMap` allows 1 null key + null values) | Disallowed entirely |
| Extra allocation | None — just a thin wrapper object | Internal table + bin nodes, same as `HashMap`, but with additional concurrency control fields |

## Why It's Considered "Worse" for High Concurrency

Since **every operation, on every key, goes through the exact same lock**, `SynchronizedMap` behaves like a single-lane bridge — no matter how many threads want to cross, only one can be on the bridge at any moment, even if they're headed to completely different destinations (keys). Under light concurrent load this is fine, but under heavy contention with many threads, this becomes a serious bottleneck — which is exactly the problem `ConcurrentHashMap`'s finer-grained locking was designed to solve.


---

# 🎯 Interview Quick Reference

| Question | Answer |
|---|---|
| How does CHM achieve thread safety in Java 8+? | CAS for empty bins, `synchronized` on the head node of a non-empty bin, volatile reads for `get()`, cooperative resizing |
| What was different in Java 7? | 16 `Segment`s (each a `ReentrantLock` guarding a sub-table), so at most `concurrencyLevel` concurrent writers |
| Does `get()` lock? | Never, not even during a resize (it follows `ForwardingNode`s) |
| Why are null keys and values forbidden? | A `null` from `get()` must unambiguously mean "absent". `get()` followed by `containsKey()` is racy in a concurrent map |
| Is `size()` exact? | Only when no writes are in flight. It sums `baseCount` + counter cells. Use `mappingCount()` |
| Fail-fast or fail-safe iterator? | Weakly consistent: never throws CME, may or may not show concurrent updates, supports `remove()` |
| How do you increment a counter safely? | `merge(k, 1, Integer::sum)`, `compute(...)`, or `LongAdder` values via `computeIfAbsent` |
| When does a bin become a tree? | More than 8 nodes and a table of at least 64 bins; it turns back into a list at ≤ 6 |
| What does `concurrencyLevel` do now? | Only a sizing hint (the table is at least that large); there are no segments anymore |
| CHM vs `Collections.synchronizedMap`? | CHM: per-bin locking, lock-free reads, safe iteration. syncMap: one lock for everything, and iteration needs manual `synchronized(map)` |
| Can `putAll` be observed half-done? | Yes. It's a loop of individual atomic `put`s, not one atomic operation |
