# 🧾 CopyOnWriteArrayList: Internals, Methods & Trade-offs (Deep Dive)

> `CopyOnWriteArrayList` (COWAL) is the `java.util.concurrent` answer to *"I need a list that many threads read and iterate, and only occasionally modify."* Its trick: **readers never lock and never see a half-modified list**, because every write builds a **brand-new copy** of the backing array and atomically swaps it in.

> 🖼️ **Diagrams** live in [`images/`](images/). Each one is an `.svg` (embedded below) plus an editable `.excalidraw` source you can open at [excalidraw.com](https://excalidraw.com) or in the VS Code Excalidraw extension.

## 📑 Table of Contents
   - [🧱 Internal Structure at a Glance](#-internal-structure-at-a-glance)
   - [📊 Complete Methods Time Complexity Reference](#-complete-methods-time-complexity-reference)
   - [⚖️ CopyOnWriteArrayList vs ArrayList Comparison](#-copyonwritearraylist-vs-arraylist-comparison)
   - [Creating from an Existing Collection](#creating-from-an-existing-collection)
   - [Inserting Elements](#inserting-elements)
   - [Quick Comparison Table](#quick-comparison-table)
   - [Key Takeaway](#key-takeaway)
   - [Removing Elements from a CopyOnWriteArrayList](#removing-elements-from-a-copyonwritearraylist)
   - [Quick Comparison Table](#quick-comparison-table-1)
   - [Demo: Snapshot Behavior During Concurrent Modification](#demo-snapshot-behavior-during-concurrent-modification)
- [How add(E e) Actually Works Internally — The Full Locking Mechanism](#how-adde-e-actually-works-internally--the-full-locking-mechanism)
   - [The Actual Source Code (OpenJDK)](#the-actual-source-code-openjdk)
   - [Step-by-Step Breakdown](#step-by-step-breakdown)
   - [Why volatile Matters Alongside the Lock](#why-volatile-matters-alongside-the-lock)
   - [Visual Summary](#visual-summary)
   - [Why This Design Makes Sense](#why-this-design-makes-sense)
- [remove(), set(), and the COWIterator — Internal Mechanics](#remove-set-and-the-cowiterator--internal-mechanics)
   - [1. remove(int index) — Removing by Position](#1-removeint-index--removing-by-position)
   - [2. set(int index, E element) — Replacing an Element](#2-setint-index-e-element--replacing-an-element)
   - [3. COWIterator — How Iterators Get Their Snapshot](#3-cowiterator--how-iterators-get-their-snapshot)
   - [Summary Table](#summary-table)
- [⚙️ Write Cost, Memory & Batching](#-write-cost-memory--batching)
- [🧭 When to Use It (and When Not To)](#-when-to-use-it-and-when-not-to)
- [🧩 More Methods, Gotchas & Edge Cases](#-more-methods-gotchas--edge-cases)
- [🎯 Interview Quick Reference](#-interview-quick-reference)

---


The `ArrayList` and `LinkedList` data structures are not thread-safe. This means that if we are working in an environment where multiple threads are simultaneously adding or removing elements from a list, it may not work as intended. If a thread is iterating over a list and, in the meantime, another thread tries to add an element to the list, then `ConcurrentModificationException` will be thrown.

Now, if we want to use a list in a multi-threaded environment, we have a few options:
1. **`Vector`**: Legacy class where all methods are `synchronized`. Since every operation locks the entire list, it is slow and largely obsolete.
2. **`Collections.synchronizedList()`**: Wraps an existing list with synchronization blocks. Still locks the entire list for each operation, offering no concurrent read performance benefits.
3. **`CopyOnWriteArrayList`**: A specialized thread-safe list in `java.util.concurrent` designed for **read-heavy, write-light** concurrent scenarios with high performance.

![Thread-safe list options](images/01_why_cowal_options.svg)

### Why the classic options fall short
- **`ArrayList`**: no synchronization at all. Concurrent `add()` calls can lose elements or corrupt the internal array, and an iterator running while another thread modifies the list throws `ConcurrentModificationException` (fail-fast `modCount` check).
- **`Vector` / `Collections.synchronizedList(list)`**: every method grabs **one lock**, so even two *readers* block each other. Worse, **iteration is not atomic**: you must lock the list yourself for the whole loop, or you still get `ConcurrentModificationException`:
  ```java
  List<String> sync = Collections.synchronizedList(new ArrayList<>());
  synchronized (sync) {                 // REQUIRED for safe iteration
      for (String s : sync) { ... }     // every writer now waits for this whole loop
  }
  ```
- **`CopyOnWriteArrayList`**: readers take **no lock at all** and iterate over an immutable snapshot. Writers serialize on a lock and pay an **O(n) copy** per mutation. That's a great trade when reads vastly outnumber writes.


---

## 🧱 Internal Structure at a Glance

![Inside CopyOnWriteArrayList](images/02_internal_structure.svg)

```java
public class CopyOnWriteArrayList<E> implements List<E>, RandomAccess, Cloneable, Serializable {
    final transient Object lock = new Object();      // JDK 9+  (JDK 8: final transient ReentrantLock lock)
    private transient volatile Object[] array;       // the ONLY state: an array that is never modified once published

    final Object[] getArray()          { return array; }
    final void setArray(Object[] a)    { array = a; }

    public E get(int index)            { return elementAt(getArray(), index); }   // no lock
    public int size()                  { return getArray().length; }              // no lock, array is always exactly full
}
```

Key ideas:
1. **There is no `size` field and no spare capacity.** The array length *is* the size. Unlike `ArrayList`, there's no `elementData` with empty slots, which is why every `add` must allocate a new array.
2. **Published arrays are effectively immutable.** Once an array has been assigned to `array`, nobody ever writes into it again. Readers can therefore use it without any lock.
3. **Readers** (`get`, `size`, `contains`, `indexOf`, `iterator`, `forEach`, `stream`) simply read the `volatile` reference once and work on that array.
4. **Writers** (`add`, `set`, `remove`, `addIfAbsent`, `removeIf`, `clear`, …) all follow **lock → copy → modify the copy → `setArray(copy)` → unlock**.
5. **The copy is shallow.** The *array* is copied, but the element objects are shared. COWAL makes the *list structure* thread-safe, not the objects inside it. Prefer immutable elements.


## 📊 Complete Methods Time Complexity Reference

| Method | Description | Time Complexity |
|---|---|:---:|
| `add(E e)` | Append element at end (clones array with size + 1) | **$O(n)$** |
| `add(int index, E e)` | Insert element at specific index | **$O(n)$** |
| `set(int index, E e)` | Replace element at index (clones array) | **$O(n)$** |
| `remove(int index)` | Remove element at index | **$O(n)$** |
| `remove(Object o)` | Remove first occurrence matching `equals()` | **$O(n)$** |
| `clear()` | Clear all elements (sets array to empty `Object[0]`) | **$O(1)$** |
| `addAll(Collection<? extends E> c)` | Append all elements from collection | **$O(n + m)$** |
| `removeAll(Collection<?> c)` | Remove all matching elements | **$O(n \times m)$** |
| `retainAll(Collection<?> c)` | Retain only matching elements | **$O(n \times m)$** |
| `get(int index)` | Direct array index access (lock-free) | **$O(1)$** |
| `size()` | Returns array length (lock-free) | **$O(1)$** |
| `isEmpty()` | Checks if length is 0 (lock-free) | **$O(1)$** |
| `contains(Object o)` | Linear scan for matching element | **$O(n)$** |
| `indexOf(Object o)` | First index of element | **$O(n)$** |
| `lastIndexOf(Object o)` | Last index of element | **$O(n)$** |
| `iterator()` | Returns `COWIterator` over current snapshot reference | **$O(1)$** |
| `toArray()` | Returns copy of array | **$O(n)$** |
| `toString()` | String representation of list elements | **$O(n)$** |

---

## ⚖️ `CopyOnWriteArrayList` vs `ArrayList` Comparison

| Feature | `ArrayList` | `CopyOnWriteArrayList` |
|---|---|---|
| **Thread Safety** | ❌ Not thread-safe | ✅ Thread-safe |
| **Read Operations** | Needs external synchronization in concurrent setups | Fast, lock-free, concurrent reads |
| **Write Operations** | Fast in-place mutation / amortized $O(1)$ appends | Slower (clones backing array on every write) |
| **Internal Backing** | Resizable `Object[]` array | `volatile Object[] array` with copy-on-write |
| **Iterator Behavior** | **Fail-Fast** (throws `ConcurrentModificationException`) | **Fail-Safe** (operates on immutable snapshot) |
| **Iterator Mutation** | `it.remove()` supported | `it.remove()`, `it.set()`, `it.add()` throw `UnsupportedOperationException` |
| **Best Use Case** | Single-threaded or write-heavy applications | Read-heavy, write-light concurrent environments (e.g., Listeners/Observers) |
| **Memory Overhead** | Low | Higher (transient arrays during modifications) |

---

`CopyOnWriteArrayList` is a thread-safe variant of `ArrayList` found in `java.util.concurrent`. Its defining trait: **every mutation (add, set, remove) creates a fresh copy of the underlying array** instead of modifying the existing one in place. This makes iteration completely safe from `ConcurrentModificationException`, at the cost of extra memory/time on writes. Let's go through what you described.

## Creating from an Existing Collection

```java
Collection<String> source = Arrays.asList("A", "B", "C");
CopyOnWriteArrayList<String> list = new CopyOnWriteArrayList<>(source);
```

Internally, the constructor does roughly this:
```java
public CopyOnWriteArrayList(Collection<? extends E> c) {
    Object[] elements;
    if (c.getClass() == CopyOnWriteArrayList.class)
        elements = ((CopyOnWriteArrayList<?>)c).getArray();
    else {
        elements = c.toArray();
        // defensive copy handling for toArray() quirks
    }
    setArray(elements);
}
```
So the passed collection's elements are extracted into a plain `Object[]`, and that array becomes the initial backing store (`array` field) of the list. No copy-on-write behavior is triggered here — this is just initialization.

## Inserting Elements

### 1. `add(E e)`
```java
list.add("D");
```
- Appends `e` at the end.
- Internally: acquires a lock, copies the current array into a new array of size `len+1`, places `e` at the last index, and swaps the reference.
- **Safe during iteration** — any iterator already in progress keeps working on its own snapshot (the old array), so no `ConcurrentModificationException` is thrown. It simply won't see the new element.

### 2. `add(int index, E element)`
```java
list.add(2, "X");
```
- Inserts `element` at position `index`.
- Valid range: `0 <= index <= size()`. Outside that → `IndexOutOfBoundsException`.
- The element previously at `index`, and everything after it, shifts one position right.
- Implementation: copy elements before `index`, insert new element, copy elements from `index` to end shifted by one — into a new array.

### 3. `addAll(Collection<? extends E> c)`
```java
list.addAll(Arrays.asList("E", "F", "G"));
```
- Appends all elements of `c` to the end of `list`, in the order `c`'s iterator produces them.
- One new array is built containing the old elements + all new elements (single copy operation, not one-per-element).

### 4. `addIfAbsent(E e)`
```java
boolean added = list.addIfAbsent("A"); // false if "A" already exists
```
- Checks whether `e` already exists in the list (via `equals()`).
- If **not** present → appended at the end, returns `true`.
- If already present → list unchanged, returns `false`.
- Useful for maintaining set-like uniqueness while keeping list semantics (ordering, indexing).

### 5. `addAllAbsent(Collection<? extends E> c)`
```java
int numAdded = list.addAllAbsent(Arrays.asList("A", "H", "I"));
```
- Iterates over `c`, and appends only those elements **not already present** in `list`.
- Order preserved as per `c`'s iterator.
- Returns the **count** of elements actually added (an `int`), unlike `addAll` which returns `boolean`.
- Example: if `list` = `[A, B, C]` and `c` = `[A, H, I]`, only `H` and `I` get added → returns `2`.

## Quick Comparison Table

| Method | Adds where | Duplicate check | Return type |
|---|---|---|---|
| `add(E e)` | End | No | `boolean` |
| `add(int index, E e)` | Specific index | No | `void` |
| `addAll(Collection c)` | End | No | `boolean` |
| `addIfAbsent(E e)` | End | Yes (single element) | `boolean` |
| `addAllAbsent(Collection c)` | End | Yes (per element) | `int` (count added) |

## Key Takeaway
All these mutating operations follow the **copy-on-write** pattern: allocate a new array reflecting the desired end state, then atomically swap the internal reference. This is why:
- Iterators never throw `ConcurrentModificationException`.
- Iterators reflect a **snapshot** of the list at the time they were created — they won't see later additions.
- Writes are relatively expensive (O(n) copy each time), so this structure is best suited for **read-heavy, write-light** concurrent scenarios (e.g., listener lists, configuration data).




## Removing Elements from a CopyOnWriteArrayList

### 1. `remove(int index)`
```java
list.remove(2); // removes element at index 2
```
- Removes the element at the specified index and returns it.
- Elements after that index shift left by one.
- Internally: builds a new array of size `len-1`, copying everything except the removed index.
- Throws `IndexOutOfBoundsException` if index is invalid.

### 2. `remove(Object o)`
```java
list.remove("B"); // removes first occurrence of "B"
```
- Removes the **first occurrence** of `o` (matched via `equals()`).
- Returns `true` if an element was removed, `false` otherwise.

### 3. `removeAll(Collection c)`
```java
list.removeAll(Arrays.asList("A", "C"));
```
- Removes all elements from `list` that are also present in `c`.
- Returns `true` if the list changed as a result.

### 4. `removeIf(Predicate condition)`
```java
list.removeIf(s -> s.startsWith("A"));
```
- Removes all elements matching the given predicate.
- Introduced in Java 8; internally does the same copy-and-swap under a lock.

### 5. `retainAll(Collection c)`
```java
list.retainAll(Arrays.asList("A", "B"));
```
- Keeps only elements that are **also** in `c`; removes everything else.
- Opposite of `removeAll`.

All these follow the same rule: **lock → build new array reflecting the result → swap reference**. None of them throw `ConcurrentModificationException` even if another thread is mid-iteration.

## Quick Comparison Table

| Method | Removes | Return type |
|---|---|---|
| `remove(int index)` | By position | Removed element (`E`) |
| `remove(Object o)` | First match by `equals()` | `boolean` |
| `removeAll(Collection c)` | All elements found in `c` | `boolean` |
| `removeIf(Predicate p)` | All elements matching predicate | `boolean` |
| `retainAll(Collection c)` | All elements **not** found in `c` | `boolean` |

## Demo: Snapshot Behavior During Concurrent Modification

![Demo timeline](images/06_reader_writer_demo_timeline.svg)

This example shows the key property — an iterator keeps working off the array snapshot taken when the iterator was created, even while another thread mutates the list.

```java
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.Iterator;

public class CowListDemo {
    public static void main(String[] args) throws InterruptedException {
        CopyOnWriteArrayList<String> list = new CopyOnWriteArrayList<>();
        list.add("A");
        list.add("B");
        list.add("C");

        // Thread 1: iterates slowly over the list
        Thread reader = new Thread(() -> {
            Iterator<String> it = list.iterator();
            System.out.println("Reader started iterating...");
            while (it.hasNext()) {
                String val = it.next();
                System.out.println("Reader sees: " + val);
                try { Thread.sleep(200); } catch (InterruptedException ignored) {}
            }
            System.out.println("Reader finished. Snapshot size was fixed at start.");
        });

        // Thread 2: modifies the list while thread 1 is iterating
        Thread writer = new Thread(() -> {
            try { Thread.sleep(100); } catch (InterruptedException ignored) {}
            list.add("D"); // added after iterator snapshot was taken
            System.out.println("Writer added D. Current list: " + list);
            list.remove("A");
            System.out.println("Writer removed A. Current list: " + list);
        });

        reader.start();
        writer.start();
        reader.join();
        writer.join();

        System.out.println("Final list state: " + list);
    }
}
```

**Expected behavior:**
- The reader thread will only print `A`, `B`, `C` — it never sees `D`, even though `D` was added mid-iteration.
- It also won't throw an exception even though `A` gets removed while it's iterating — it operates on its own private snapshot array.
- The final list (`list` printed at the end) reflects all mutations: `D` added, `A` removed.

This is the core trade-off of `CopyOnWriteArrayList`:
- ✅ **Read operations (iteration) are fast, lock-free, and always consistent** (no exceptions, no torn reads).
- ⚠️ **Write operations are expensive** (O(n) array copy each time) and iterators may show **stale** data relative to the very latest state.

That's why it's recommended for situations with **many reads, few writes** — e.g., observer/listener lists, caches of rarely-changing config, or event subscriber lists — rather than for lists that are frequently updated.


# How `add(E e)` Actually Works Internally — The Full Locking Mechanism

You've got the core sequence right. Let's walk through it in detail, tying it to the real OpenJDK source, and explain *why* each step matters.

## The Actual Source Code (OpenJDK)

```java
public boolean add(E e) {
    final ReentrantLock lock = this.lock;
    lock.lock();
    try {
        Object[] elements = getArray();
        int len = elements.length;
        Object[] newElements = Arrays.copyOf(elements, len + 1);
        newElements[len] = e;
        setArray(newElements);
        return true;
    } finally {
        lock.unlock();
    }
}
```

> 📝 **JDK 9+ note:** the snippet above is the JDK 8 version. Since JDK 9, `CopyOnWriteArrayList` uses an intrinsic lock instead of a `ReentrantLock` (`final transient Object lock = new Object();`). The algorithm is identical:
> ```java
> public boolean add(E e) {
>     synchronized (lock) {
>         Object[] es = getArray();
>         int len = es.length;
>         es = Arrays.copyOf(es, len + 1);
>         es[len] = e;
>         setArray(es);
>         return true;
>     }
> }
> ```
> `synchronized` releases the monitor automatically even when an exception is thrown, so no `try/finally` is needed. Everything below about "the lock" applies to both versions.


## Step-by-Step Breakdown

### Step 1 — Acquire the lock
```java
final ReentrantLock lock = this.lock;
lock.lock();
```
- This is a **local copy of the field reference** (`final ReentrantLock lock = this.lock;`) — a minor JIT-friendly optimization, not a new lock.
- `lock.lock()` blocks the calling thread until it can acquire the lock. Since this is the *same* lock instance shared across `add`, `remove`, `set`, etc., **only one mutation can happen at a time** across the entire list, regardless of which mutator method is called.
- Other threads calling `add()`, `remove()`, `addIfAbsent()`, etc. all contend for this **same lock object** — so mutations are fully serialized.

### Step 2 — Read the current array
```java
Object[] elements = getArray();
int len = elements.length;
```
- `getArray()` returns the current backing array reference (the `volatile Object[] array` field).
- Note: this read happens *after* acquiring the lock, guaranteeing the thread sees the most recent array — no stale reads among writers.

### Step 3 — Copy into a new, larger array
```java
Object[] newElements = Arrays.copyOf(elements, len + 1);
```
- `Arrays.copyOf` allocates a brand-new array of size `len + 1` and copies all `len` existing elements into it.
- This is the **"copy-on-write"** in action — the original `elements` array is left completely untouched. Any thread currently iterating over `elements` (via an iterator created earlier) keeps using it safely, unaware that a copy is being made.

### Step 4 — Insert the new element
```java
newElements[len] = e;
```
- Since the new array has one more slot than needed for the original elements, index `len` (the last index) is empty — perfect for appending `e`.

### Step 5 — Publish the new array
```java
setArray(newElements);
```
- This sets the `volatile array` field to point to `newElements`.
- Because `array` is `volatile`, this write is immediately visible to all other threads (readers and writers) — this is the **actual moment the addition "takes effect"** for anyone calling `size()`, creating a new iterator, or calling `get()` afterward.

### Step 6 — Release the lock
```java
} finally {
    lock.unlock();
}
```
- Using `finally` guarantees the lock is released even if an exception occurs mid-operation (e.g., `OutOfMemoryError` during the copy) — preventing a permanent deadlock on that list.

## Why `volatile` Matters Alongside the Lock

![Lock plus volatile](images/07_lock_plus_volatile.svg)

You might wonder: if writes are already serialized by the lock, why does `array` need to be `volatile`?

- The **lock** only guarantees **mutual exclusion among writers** (only one thread can be inside `add`/`remove`/etc. at a time).
- It does **not** by itself guarantee that a **reader thread** (which never touches the lock) immediately sees the latest array reference.
- Declaring `array` as `volatile` ensures **visibility**: as soon as `setArray()` executes, any thread — reader or writer — that subsequently reads `array` sees the updated reference, without needing synchronization on their end.

This is a classic pattern:
> **Lock for mutual exclusion among writers + `volatile` for visibility to readers**, avoiding the need for readers to acquire any lock at all.

## Visual Summary

![add copy and swap](images/03_add_copy_and_swap.svg)

## Why This Design Makes Sense

| Concern | How it's handled |
|---|---|
| Two threads adding simultaneously | `ReentrantLock` serializes them — no lost updates, no corrupted array |
| A reader iterating during a write | Reads the **old** array reference — never sees a partially-built array, never throws `ConcurrentModificationException` |
| Visibility of the new array to future readers | `volatile` field ensures the update is seen immediately, without extra locking on the read side |
| Exception during array copy | `finally` block ensures lock is always released |

This combination — **exclusive lock for writers + volatile reference for readers** — is exactly what makes `CopyOnWriteArrayList` safe for concurrent iteration without ever needing readers to synchronize, at the cost of an O(n) allocation+copy on every mutation.




# `remove()`, `set()`, and the `COWIterator` — Internal Mechanics

## 1. `remove(int index)` — Removing by Position

![add/remove by index](images/04_index_ops_arraycopy.svg)

```java
public E remove(int index) {
    final ReentrantLock lock = this.lock;
    lock.lock();
    try {
        Object[] elements = getArray();
        int len = elements.length;
        E oldValue = elementAt(elements, index);
        int numMoved = len - index - 1;
        if (numMoved == 0)
            setArray(Arrays.copyOf(elements, len - 1));
        else {
            Object[] newElements = new Object[len - 1];
            System.arraycopy(elements, 0, newElements, 0, index);
            System.arraycopy(elements, index + 1, newElements, index,
                              numMoved);
            setArray(newElements);
        }
        return oldValue;
    } finally {
        lock.unlock();
    }
}
```

### Step-by-step

1. **Lock acquired** — same shared `ReentrantLock`, so this contends with `add`, `set`, and every other mutator.
2. **Read current array & capture old value**
   ```java
   Object[] elements = getArray();
   E oldValue = elementAt(elements, index);
   ```
   The element being removed is saved so it can be returned to the caller.
3. **Calculate how many elements are to the right of `index`**
   ```java
   int numMoved = len - index - 1;
   ```
4. **Two cases:**
   - **Removing the last element** (`numMoved == 0`): just copy everything *except* the last slot.
     ```java
     setArray(Arrays.copyOf(elements, len - 1));
     ```
   - **Removing from the middle**: build a new array of size `len - 1`, then do **two block copies**:
     ```java
     System.arraycopy(elements, 0, newElements, 0, index);          // left part, unchanged
     System.arraycopy(elements, index + 1, newElements, index, numMoved); // right part, shifted left by 1
     ```
     This is why elements after the removed index appear "shifted left" — they're literally copied into the array at `index`, `index+1`, ... instead of their original positions.
5. **Publish & unlock** — same as `add()`: `setArray(newElements)` triggers the `volatile` write making it visible to all readers, then `lock.unlock()` in `finally`.

### Key insight
Every removal is still O(n) — even though logically you're just "deleting one slot," the entire array (minus the target) gets rebuilt and copied. There's no in-place shifting like a normal `ArrayList` does; it's a wholesale reconstruction.

---

## 2. `set(int index, E element)` — Replacing an Element

```java
public E set(int index, E element) {
    final ReentrantLock lock = this.lock;
    lock.lock();
    try {
        Object[] elements = getArray();
        E oldValue = elementAt(elements, index);

        if (oldValue != element) {
            int len = elements.length;
            Object[] newElements = Arrays.copyOf(elements, len);
            newElements[index] = element;
            setArray(newElements);
        } else {
            // even if same reference, re-set the array to preserve
            // volatile write ordering / memory semantics for callers
            setArray(elements);
        }
        return oldValue;
    } finally {
        lock.unlock();
    }
}
```

### Step-by-step
1. Lock acquired.
2. Read current array, grab `oldValue` at `index` (this will be the return value).
3. **Optimization check**: `if (oldValue != element)` — compares by reference.
   - If genuinely different, copy the **entire array** (`Arrays.copyOf`, size unchanged), overwrite just the one index, and publish it.
   - If the same object is being "set" again (`oldValue == element`), it still calls `setArray(elements)` — re-publishing the same array reference. This looks redundant, but it enforces a `volatile` write, which has a memory-ordering purpose (a happens-before edge for other threads), even though the content didn't change.
4. Publish & unlock.

### Key insight
Unlike `remove`, there's no shifting logic needed — just a straight full-array copy with a single index overwritten. Still O(n) per call.

---

## 3. `COWIterator` — How Iterators Get Their Snapshot

```java
static final class COWIterator<E> implements ListIterator<E> {
    private final Object[] snapshot;
    private int cursor;

    private COWIterator(Object[] elements, int initialCursor) {
        cursor = initialCursor;
        snapshot = elements;
    }

    public boolean hasNext() {
        return cursor < snapshot.length;
    }

    public E next() {
        if (!hasNext())
            throw new NoSuchElementException();
        return (E) snapshot[cursor++];
    }

    // set(), add(), remove() all throw UnsupportedOperationException
    public void remove() {
        throw new UnsupportedOperationException();
    }
    public void set(E e) {
        throw new UnsupportedOperationException();
    }
    public void add(E e) {
        throw new UnsupportedOperationException();
    }
    ...
}
```

And how the list hands out this iterator:

```java
public Iterator<E> iterator() {
    return new COWIterator<E>(getArray(), 0);
}
```

### What actually happens

1. When you call `list.iterator()`, it calls `getArray()` **once**, at that exact moment, and stores that array reference inside the new `COWIterator` object as `snapshot`.
2. From that point on, **the iterator never looks at `list.array` again**. It only ever reads from its private `snapshot` field.
3. So even if ten `add()`/`remove()` calls happen on the list afterward — each one swaps in a brand-new array via `setArray()` — the iterator's `snapshot` reference still points to the **old** array object, which is untouched garbage-collectible memory once no one else references it (but the iterator keeps it alive as long as the iterator itself is alive).
4. This is precisely why:
   - **No `ConcurrentModificationException`** is ever thrown — there's no modification counter (`modCount`) check at all, unlike `ArrayList`'s iterator.
   - **No new elements are seen** by an iterator created before they were added.
   - **Mutation via the iterator is disallowed** — `remove()`, `set()`, `add()` on `COWIterator` all throw `UnsupportedOperationException`, since mutating a private snapshot array wouldn't make sense (it wouldn't affect the real list, and would violate the immutability of that snapshot).

### Visual Walkthrough

![Iterator snapshot](images/05_iterator_snapshot.svg)

## Summary Table

| Operation | Array rebuild strategy | Locking | Iterator impact |
|---|---|---|---|
| `add(e)` | copy old + append 1 slot | `lock` → copy → `setArray` → `unlock` | Existing iterators unaffected |
| `remove(index)` | copy left part + copy right part shifted | same pattern | Existing iterators unaffected |
| `set(index, e)` | full copy, overwrite 1 slot (or republish same array) | same pattern | Existing iterators unaffected |
| `iterator()` | *no copy* — just grabs current `array` reference as `snapshot` | no lock needed (read-only) | Fixed for its lifetime; mutation methods throw `UnsupportedOperationException` |

The elegant part of this design: **the iterator doesn't need to know or care about locks at all**. It's handed an immutable array reference and just walks it — the "safety" comes entirely from the fact that mutators *replace* the array rather than *modify* it in place, so any array a reader is holding is guaranteed to remain untouched forever, no matter what other threads do afterward.


---

# ⚙️ Write Cost, Memory & Batching

![Write cost and batching](images/08_write_cost_batching.svg)

Every mutation allocates a new array of size *n ± k* and copies *n* references:

| Scenario | Work done |
|---|---|
| 1 × `add(x)` on a list of size *n* | allocate `n+1` slots, copy *n* refs → **O(n)** time, **O(n)** garbage |
| *k* × `add(x)` in a loop | *k* arrays allocated, ≈ *k·n* copies → **O(k·n)**, *k−1* arrays become garbage immediately |
| 1 × `addAll(batchOfK)` | **one** array of `n+k`, one copy, one publication → **O(n+k)** |
| `removeIf(pred)` / `replaceAll(op)` / `sort(cmp)` | one pass, **one** new array, one publication |
| `clear()` | just `setArray(new Object[0])` → **O(1)** |

**Memory peak:** during a write, the old array and the new array exist at the same time. Any old arrays still held by running iterators stay alive until those iterators finish. For a big list this means **2×+ memory** and GC churn.

```java
// ❌ 1,000 copies of a growing array
for (Listener l : newListeners) listeners.add(l);

// ✅ one copy, and readers see the whole batch appear atomically
listeners.addAll(newListeners);

// ✅ bulk removal in one copy
listeners.removeIf(Listener::isClosed);
```

---

# 🧭 When to Use It (and When Not To)

![When to use CopyOnWriteArrayList](images/09_when_to_use.svg)

**Great fits (reads ≫ writes, small to medium size):**
- **Listener / observer / subscriber lists**: events fire constantly (iteration), listeners register rarely. Callbacks can even unregister themselves during iteration without a `ConcurrentModificationException`.
- **Configuration snapshots, routing / blacklist tables, feature-flag lists** that refresh every few minutes.
- **Caches of rarely changing reference data** that are scanned often.

**Poor fits:**
- Write-heavy workloads (queues, logs, counters): use `ConcurrentLinkedQueue`, `LinkedBlockingQueue`, `ConcurrentHashMap`, `LongAdder`…
- Very large lists (tens of thousands of elements and up) that change regularly: every write copies everything.
- Code that needs iterators to see the **latest** data, or that relies on `iterator.remove()`.

### `CopyOnWriteArraySet`
A thread-safe `Set` built **on top of** a `CopyOnWriteArrayList`: `add(e)` is implemented with `addIfAbsent(e)`, and `addAll` with `addAllAbsent`. It has the same snapshot iterators and the same read-heavy profile, but `contains`/`add` are **O(n)** linear scans (no hashing). Fine for small sets of listeners. For large concurrent sets, use `ConcurrentHashMap.newKeySet()`.

---

# 🧩 More Methods, Gotchas & Edge Cases

1. **Check-then-act is still a race.** Each method is atomic, but a *sequence* of calls is not:
   ```java
   if (!list.contains(x)) list.add(x);   // ❌ two threads can both add x
   list.addIfAbsent(x);                  // ✅ atomic check + add under the lock
   ```
2. **Index loops can fail; for-each cannot.**
   ```java
   for (int i = 0; i < list.size(); i++) list.get(i);   // ❌ size may shrink between calls -> IndexOutOfBoundsException
   for (String s : list) { ... }                        // ✅ iterates one consistent snapshot
   ```
3. **`subList()` is the one place COWAL throws `ConcurrentModificationException`.** A `COWSubList` remembers the array it was created from. If the backing list is modified by anything other than that sub-list, later use of the sub-list throws CME.
4. **`iterator()` / `listIterator()` are read-only snapshots.** `remove`, `set` and `add` on them throw `UnsupportedOperationException`. Use `list.removeIf(...)`, `list.replaceAll(...)` or index methods instead.
5. **`toArray()` returns a copy** of the current snapshot, so modifying it doesn't affect the list.
6. **Bulk default methods are atomic here.** `removeIf`, `replaceAll`, `sort` and `forEach` are overridden to work on a single snapshot or a single copy under the lock.
7. **Java 21 `SequencedCollection`** methods (`getFirst`, `getLast`, `addFirst`, `addLast`, `removeFirst`, `removeLast`, `reversed`) are available. The mutating ones follow the same copy-on-write rule.
8. **Elements are shared, not cloned.** Mutating an element object (`list.get(0).setName(...)`) is *not* made thread-safe by COWAL.
9. **`null` elements are allowed** (unlike `ConcurrentHashMap` keys and values).

---

# 🎯 Interview Quick Reference

| Question | Answer |
|---|---|
| How does COWAL achieve thread safety? | Writers take one lock, copy the array, modify the copy and publish it through a `volatile` field. Readers never lock |
| Why is `array` volatile if writers already lock? | The lock only coordinates writers. `volatile` gives lock-free readers a happens-before edge, so they see the newly published array and its contents |
| Fail-fast or fail-safe iterator? | Snapshot ("fail-safe" / weakly consistent). It never throws CME and never sees later changes |
| Can you remove through its iterator? | No: `UnsupportedOperationException`. Use `removeIf` |
| Time complexity of `get` / `add`? | `get`: O(1), lock-free. `add` / `set` / `remove`: O(n) copy |
| Why no spare capacity like `ArrayList`? | Arrays must be immutable once published. Writing into a spare slot would mutate an array readers hold |
| Best real-world use case? | Event-listener lists and other read-mostly, rarely-updated collections |
| `CopyOnWriteArrayList` vs `synchronizedList`? | COWAL: lock-free reads and snapshot iteration, expensive writes. `synchronizedList`: cheap writes, but every read locks and iteration needs manual `synchronized(list)` |
| What changed in JDK 9? | `ReentrantLock` was replaced by a `synchronized (lock)` monitor. Same algorithm and guarantees |
| Does it ever throw `ConcurrentModificationException`? | Only from a `subList` view whose backing list was modified elsewhere |
