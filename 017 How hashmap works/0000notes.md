# 🗺️ How HashMap Works Internally (Deep Dive)

> HashMap is the most-used data structure in Java codebases and one of the most-asked interview topics.
> Behind one line of `map.put(key, value)` there is a **bucket array**, a **hash spread**, a **bitmask** trick, a **linked list**, a **red-black tree**, and a **resize** that quietly doubles the map. Let's open it up, piece by piece.

All diagrams live in [`images/`](images/). Each one is an `.svg` (shown below) plus an editable `.excalidraw` source you can open at [excalidraw.com](https://excalidraw.com) or in the VS Code Excalidraw extension.

---

## 📑 Table of Contents
1. [The Foundation: an Array of Buckets](#1-the-foundation-an-array-of-buckets)
2. [The Hash Spread: HashMap Doesn't Trust Your hashCode](#2-the-hash-spread-hashmap-doesnt-trust-your-hashcode)
3. [The Indexing Trick: (n - 1) & hash](#3-the-indexing-trick-n---1--hash)
4. [Collisions: Chains of Nodes](#4-collisions-chains-of-nodes)
   - [hashCode, spread hash, node hash and bucket: a worked example](#hashcode-spread-hash-node-hash-and-bucket-a-worked-example)
5. [Java 8 Treeification: Chains Become Red-Black Trees](#5-java-8-treeification-chains-become-red-black-trees)
6. [Resize: Doubling and the lo/hi Split](#6-resize-doubling-and-the-lohi-split)
7. [Putting It Together: the Full put() Path](#7-putting-it-together-the-full-put-path)
8. [equals, hashCode and the Mutable-Key Trap](#8-equals-hashcode-and-the-mutable-key-trap)
   - [Default behaviour of Object.equals / Object.hashCode](#default-behaviour-what-objectequals-and-objecthashcode-do)
   - [The contract HashMap relies on](#the-contract-hashmap-relies-on)
   - [Overriding only ONE of equals / hashCode](#overriding-only-one-of-equals--hashcode-what-actually-happens)
9. [Thread Safety: HashMap vs ConcurrentHashMap](#9-thread-safety-hashmap-vs-concurrenthashmap)
10. [More Interview Facts](#10-more-interview-facts)
11. [Rapid-Fire Interview Questions](#rapid-fire-interview-questions)

---

## 1. The Foundation: an Array of Buckets

![HashMap bucket array](images/01_bucket_array.svg)

At its core, a HashMap is just an **array of buckets** (`Node<K,V>[] table`). Every key-value pair lives in exactly one bucket, and the bucket is chosen from the key's hash. Everything else in this file follows from two rules:

1. The array length (the **capacity**) is **always a power of 2**: 16, 32, 64, ...
2. The array is **created lazily**, on the first `put()`.

```java
// Constants from java.util.HashMap
static final int   DEFAULT_INITIAL_CAPACITY = 1 << 4;   // 16
static final int   MAXIMUM_CAPACITY         = 1 << 30;  // ~1 billion buckets
static final float DEFAULT_LOAD_FACTOR      = 0.75f;

// The important fields
transient Node<K,V>[] table;   // the bucket array (null until first put)
transient int size;            // number of key-value mappings
transient int modCount;        // structural changes, used by fail-fast iterators
int threshold;                 // resize when size exceeds this (= capacity * loadFactor)
final float loadFactor;
```

| Concept | What happens |
|---|---|
| **Lazy init** | `new HashMap<>()` does **not** allocate the array. The first `put()` calls `resize()`, which allocates 16 buckets. Empty maps cost almost nothing. |
| **`tableSizeFor()`** | `new HashMap<>(100)` gets a capacity of **128**, because the requested size is rounded **up** to the next power of 2. |
| **Threshold** | `16 × 0.75 = 12`. The **13th** entry triggers a resize to 32. |

> ⚠️ Common misconception: `new HashMap<>(16)` does **not** hold 16 entries without resizing. It holds 12. See [section 6](#6-resize-doubling-and-the-lohi-split) for correct pre-sizing.

> 💡 **Why a power of 2?** It lets HashMap replace the slow `%` (modulo) with a single bitwise AND. Section 3 explains how.

---

## 2. The Hash Spread: HashMap Doesn't Trust Your hashCode

![Hash spreading](images/02_hash_spread.svg)

`hashCode()` returns a 32-bit `int`, but with 16 buckets only the **lowest 4 bits** pick the bucket. If your hash codes differ only in their upper bits, every key lands in the same bucket. Keys with common prefixes or patterned IDs often produce exactly that kind of hash code. So HashMap **spreads** the hash by XOR-ing it with its own upper half:

```java
// java.util.HashMap
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```

```text
h = hashCode()   10110100 01011101 11001010 10010111
h >>> 16         00000000 00000000 10110100 01011101
h ^ (h >>> 16)   10110100 01011101 01111110 11001010
                 └── unchanged ──┘ └─ mixed with upper half ─┘
```

* The **upper 16 bits** stay the same.
* The **lower 16 bits**, which are the ones used for the bucket index, now also carry information from the upper half.
* Cost: one shift plus one XOR. That is cheap enough to run on every `put` and `get`.
* A **`null` key** always hashes to `0`, so it always goes to **bucket 0**. HashMap allows exactly one null key.

> Java 7 used a heavier mixing function (several shifts and XORs). Java 8 simplified it because tree bins (section 5) now cap the damage from bad hashes.

---

## 3. The Indexing Trick: (n - 1) & hash

![Index by bitmask](images/03_index_mask.svg)

To map the spread hash to a bucket index from `0` to `n-1`, the obvious choice is `hash % n`. But division is slow, and `%` returns negative numbers for negative hashes. When `n` is a power of 2, `n - 1` is a mask of all 1s (`15 = 0b1111`). AND-ing with that mask keeps exactly the low bits. The result is the same as `%`, much faster, and never negative.

```java
int index = (n - 1) & hash;     // n = 16  ->  keeps the lowest 4 bits
```

```text
spread hash   10110100 01011101 01111110 11001010
n - 1 = 15    00000000 00000000 00000000 00001111
AND           00000000 00000000 00000000 00001010   ->  1010 = bucket 10
```

**Why n *must* be a power of 2:**
* **n = 16** gives `n-1 = 0b1111`. Every low-bit pattern is possible, so all 16 buckets are reachable.
* **n = 15** gives `n-1 = 0b1110`. The lowest bit is always 0, so **odd buckets are never used**. Half the table would be wasted and collisions would double.

---

## 4. Collisions: Chains of Nodes

![Collision chain](images/04_collision_chain.svg)

With a few dozen buckets and potentially millions of keys, collisions are inevitable. HashMap handles them with **separate chaining**: every bucket holds a singly-linked list of `Node`s.

```java
static class Node<K,V> implements Map.Entry<K,V> {
    final int hash;     // cached spread hash: never recomputed, compared first
    final K key;
    V value;
    Node<K,V> next;     // next node in the same bucket
}
```

### How `get()` walks a bucket (simplified JDK source)
```java
final Node<K,V> getNode(Object key) {
    Node<K,V>[] tab; Node<K,V> first, e; int n, hash; K k;
    if ((tab = table) != null && (n = tab.length) > 0 &&
        (first = tab[(n - 1) & (hash = hash(key))]) != null) {
        if (first.hash == hash && ((k = first.key) == key || (key != null && key.equals(k))))
            return first;                                       // hit on the first node
        if ((e = first.next) != null) {
            if (first instanceof TreeNode)                      // bucket is a tree: O(log n)
                return ((TreeNode<K,V>) first).getTreeNode(hash, key);
            do {                                                // bucket is a list: walk it
                if (e.hash == hash && ((k = e.key) == key || (key != null && key.equals(k))))
                    return e;
            } while ((e = e.next) != null);
        }
    }
    return null;
}
```

The comparison order is deliberate:
1. **`hash ==`**: an int comparison is nearly free and rejects most non-matches.
2. **`==` reference check**: same object, so it's a match without calling `equals`.
3. **`equals()`**: only called when the hashes match.

> **The cost of collisions:** a lookup in an empty or single-node bucket is O(1). A bucket with k nodes costs up to k `equals()` calls. A good `hashCode()` keeps chains at 0 to 2 nodes.

### hashCode, spread hash, node hash and bucket: a worked example

Four different numbers are involved when you call `map.put(key, value)`. People often mix them up:

| Term | What it is | Who computes it | Where it lives |
|---|---|---|---|
| **hashCode** | `key.hashCode()`, any 32-bit `int` | **your key's class** (`String`, `Integer`, your `equals`/`hashCode` pair) | nowhere, it's just returned |
| **spread hash** | `h ^ (h >>> 16)`: hashCode with its upper 16 bits XOR-ed into the lower 16 | `HashMap.hash(key)` | passed around inside `put`/`get` |
| **node hash** | the spread hash, **saved** in the entry | `newNode(hash, key, value, next)` | `Node.hash` (a `final int`) |
| **bucket index** | `(n - 1) & spreadHash`: the low bits only | `putVal` / `getNode` | the slot in `table[]` |

So **node hash = spread hash**. It's simply the spread hash, computed once at `put()` and cached in the node.

![hashCode to spread hash to node hash to bucket](images/14_hash_pipeline_spread_node_hash.svg)

#### Step by step for `map.put("apple", 10)` (n = 16)
```java
static final int hash(Object key) {               // java.util.HashMap
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```
```text
1. hashCode     "apple".hashCode()  = 93029210   = 00000101 10001011 10000011 01011010
2. h >>> 16                                       = 00000000 00000000 00000101 10001011
   spread hash  h ^ (h >>> 16)      = 93030097   = 00000101 10001011 10000110 11010001
3. index        (16 - 1) & 93030097              = ...0000 1111 & ...1101 0001 = 0001 = bucket 1
4. node         new Node(hash = 93030097, key = "apple", value = 10, next = null)  -> table[1]
```
(`String.hashCode()` is `s[0]*31^(n-1) + s[1]*31^(n-2) + ... + s[n-1]`, computed with int overflow.)

#### Why keep the node hash at all?
`Node.hash` is reused, so HashMap never calls your `hashCode()` again for that entry:
1. **Fast rejection during lookups**: `if (e.hash == hash && (e.key == key || key.equals(e.key)))`. An `int` comparison filters out almost every non-matching node **before** the expensive `equals()`.
2. **Resizing**: the new position comes from `(e.hash & oldCap) == 0` (stay) or not (move to `index + oldCap`), with no rehashing (section 6).
3. **Tree bins**: red-black tree nodes are ordered by `hash` first.
4. **Stability**: since the hash is cached, a key that's mutated after insertion is looked up under its *new* hash but stored under its *old* one. That's the mutable-key trap in section 8.

#### How can two different keys end up in the same bucket?
The bucket index uses only the **lowest bits** of the spread hash (4 bits when n = 16). Two keys share a bucket whenever those bits match. There are two very different ways that can happen.

**Type 1: identical hashCode (a "true" hash collision)**

![Same hashCode collision](images/15_same_hashcode_collision.svg)

```text
"Aa".hashCode() = 31*'A' + 'a' = 31*65 + 97 = 2112
"BB".hashCode() = 31*'B' + 'B' = 31*66 + 66 = 2112      <- different strings, same hashCode

spread:  2112 ^ (2112 >>> 16) = 2112 ^ 0 = 2112          (both)
index:   2112 = 0x840 = ...1000 0100 0000  -> (16-1) & 2112 = 0   -> bucket 0 for both
node.hash = 2112 for both
```
- Same hashCode means the **same spread hash** and the **same node hash**, so they share a bucket in **every** table size. Resizing can never separate them.
- During `get("BB")`, the cheap `hash ==` check passes for both nodes, so HashMap has to call **`equals()`** to find the right one.
- Many keys like this (or a bad `hashCode()` that returns a constant) create long chains, which is exactly why Java 8 turns long chains into **tree bins**.

**Type 2: different hashCode, same low bits (an "index collision")**

![Different hash same bucket](images/16_different_hash_same_bucket.svg)

```text
                hashCode        spread hash (node.hash)            low byte    index n=16   index n=32
"apple"         93029210        93030097   (0x058B86D1)            1101 0001       1           17
"cherry"     -1361513063     -1361552575   (0xAED85B41)            0100 0001       1            1
```
- The spread hashes are **completely different**, but their last 4 bits are both `0001`, so both land in **bucket 1** of a 16-bucket table and form a chain.
- During `get("cherry")`, the node for `"apple"` is rejected by `93030097 != -1361552575`. **`equals()` is never called** for it, so this kind of collision is cheap.
- On the next **resize** (16 → 32), HashMap checks the bit worth 16 (`hash & oldCap`):
  - `"apple"` has it set, so it moves to bucket **1 + 16 = 17**.
  - `"cherry"` has it clear, so it stays in bucket **1**.
  - The collision disappears.

#### Where the spread step helps
Without the spread, the index would use only the lowest 4 bits of the raw `hashCode()`. Keys whose hash codes differ only in their **upper** bits (common with numeric IDs, or hashes that are multiples of a power of two) would all pile into the same bucket. XOR-ing the upper half into the lower half makes those upper bits influence the bucket choice too, at the cost of a single shift and XOR (section 2).

#### Quick recap
- `hashCode()` comes from the **key**. It's a property of the object.
- **Spread hash** = `hashCode ^ (hashCode >>> 16)`, computed by **HashMap**.
- **Node hash** = that spread hash, **stored** in the `Node` and reused for comparisons, resizing and tree ordering.
- **Bucket** = `(table.length - 1) & spreadHash`: only the low bits matter.
- **Same bucket** happens if either:
  - the hashCodes are identical: same node hash, so `equals()` decides, and no resize helps; or
  - only the low bits match: different node hashes, so a cheap `int` check rejects the wrong node, and a resize will likely separate them.

---

## 5. Java 8 Treeification: Chains Become Red-Black Trees

![Treeification](images/05_treeify.svg)

Before Java 8, a bad `hashCode()` (or an attacker sending crafted keys, a **hash-flooding DoS**) could put thousands of keys in one bucket and turn lookups into O(n). Java 8 added a safety net: long chains are converted into **red-black trees** (`TreeNode` bins), so lookups in that bucket become **O(log n)**.

```java
static final int TREEIFY_THRESHOLD    = 8;   // list -> tree when a chain grows past 8 nodes
static final int UNTREEIFY_THRESHOLD  = 6;   // tree -> list when a resize split leaves <= 6
static final int MIN_TREEIFY_CAPACITY = 64;  // never treeify while the table is smaller than this
```

### Exact rules
* During `putVal`, HashMap counts nodes while walking the chain. When appending makes the chain **longer than 8** (the 9th node), it calls `treeifyBin()`.
* `treeifyBin()` first checks the table size. If `table.length < 64`, it **resizes instead**: in a small table, collisions are more likely caused by too few buckets than by a bad hash.
* Inside a tree bin, nodes are ordered by **hash**. Equal hashes are ordered by `compareTo()` if the keys are `Comparable`, and otherwise by a tie-break on `System.identityHashCode`.
* Going back: when a resize split leaves a tree half with **≤ 6** nodes it becomes a list again, and removals can also untreeify a very small tree. The gap between 8 and 6 provides **hysteresis**, so a bucket doesn't flip back and forth at the boundary.

### Why not use trees always?
A `TreeNode` is about **twice the size** of a `Node`, because it holds parent, left, right, prev and a red flag. With a decent hash function, the chance of a bucket reaching 8 nodes is tiny (the JDK comments put it at about 0.00000006 under random hashes). Trees are a fallback, not the normal case.

> 💡 Make keys `Comparable` (String, Integer, and records of comparables). Then even a pathological bucket gives true O(log n). With non-comparable keys that share the same hash, the tree may still have to search both subtrees.

---

## 6. Resize: Doubling and the lo/hi Split

![Resize split](images/06_resize_split.svg)

When `++size > threshold`, HashMap calls `resize()`: it allocates an array **twice as large** and moves every node into it. This is O(n) and happens inside whichever `put()` crosses the threshold.

| Capacity | Threshold (× 0.75) | Resize happens on |
|---|---|---|
| 16 | 12 | the 13th entry |
| 32 | 24 | the 25th entry |
| 64 | 48 | the 49th entry |
| ... | ... | ... up to 2³⁰ buckets |

### The Java 8 trick: no rehashing needed
The new index uses **one more bit** of the (already cached) hash. That bit is `hash & oldCap`:
* `(hash & oldCap) == 0` means the node stays at the **same index** j (the **lo** list).
* `(hash & oldCap) != 0` means the node moves to **j + oldCap** (the **hi** list).

```java
// inside resize(), for each old bucket j
if ((e.hash & oldCap) == 0) { /* append to lo list */ }
else                        { /* append to hi list */ }
...
newTab[j]          = loHead;
newTab[j + oldCap] = hiHead;
```

No `hashCode()` calls and no modulo: each old bucket simply splits into two new ones, **keeping the node order**.

#### What is `j` in that snippet?

`j` is simply the **loop counter over the OLD table**: the index of the old bucket currently being moved. `resize()` visits every old bucket once, from `0` to `oldCap - 1`, and for each one splits its chain into at most two new buckets: **`j`** and **`j + oldCap`**.

![resize loop over j](images/17_resize_loop_j.svg)

The surrounding JDK code (simplified from `HashMap.resize()`):
```java
Node<K,V>[] newTab = new Node[newCap];             // newCap = oldCap * 2
for (int j = 0; j < oldCap; ++j) {                 // j = 0, 1, 2, ... oldCap-1  (one OLD bucket at a time)
    Node<K,V> e = oldTab[j];
    if (e == null) continue;                       // empty bucket: nothing to move
    oldTab[j] = null;                              // help GC
    if (e.next == null)                            // a single node: compute its new index directly
        newTab[e.hash & (newCap - 1)] = e;
    else if (e instanceof TreeNode)                // tree bin: split the tree the same lo/hi way
        ((TreeNode<K,V>) e).split(this, newTab, j, oldCap);
    else {                                         // a chain: split it into two lists, keeping order
        Node<K,V> loHead = null, loTail = null, hiHead = null, hiTail = null;
        do {
            if ((e.hash & oldCap) == 0) { /* append e to the lo list */ }
            else                        { /* append e to the hi list */ }
        } while ((e = e.next) != null);
        if (loTail != null) { loTail.next = null; newTab[j]          = loHead; }  // lo -> SAME index j
        if (hiTail != null) { hiTail.next = null; newTab[j + oldCap] = hiHead; }  // hi -> index j + oldCap
    }
}
```

**Why only `j` or `j + oldCap`?** Every node in old bucket `j` has the same **low bits**. With `oldCap = 16`, that's the lowest 4 bits of its hash, and they equal `j`. The new table has 32 buckets, so the index now uses **5 bits**. The only new information is the **5th bit**, whose value is exactly `oldCap` (16):

```text
oldCap = 16 = 1 0000   newCap = 32  -> index mask 31 = 1 1111

node in old bucket j = 5:   hash = ...? 0101       (low 4 bits = 0101 = 5 = j)
  if the 5th bit is 0:  new index = 0 0101 = 5  = j            -> (hash & 16) == 0  -> lo list
  if the 5th bit is 1:  new index = 1 0101 = 21 = j + oldCap   -> (hash & 16) != 0  -> hi list
```

Real example from earlier: `"apple"` and `"cherry"` both sit in old bucket **`j = 1`** (low bits `0001`).
- `"apple"` hash `...1 0001` has the 16-bit set, so it goes to the hi list and lands in `newTab[1 + 16] = newTab[17]`.
- `"cherry"` hash `...0 0001` has it clear, so it goes to the lo list and stays in `newTab[1]`.

**Key takeaways about `j`**
- `j` = old bucket index, `oldCap` = old table length. They're the only two numbers needed to place every node.
- Nothing ever moves to any bucket other than `j` or `j + oldCap`, so different old buckets never mix, and each old chain is split in **one pass**.
- No `hashCode()` calls and no `%`. Just one AND with the cached `node.hash` per node.
- The lo and hi lists keep the original **relative order** (tail insertion). That's the Java 8 fix for the Java 7 infinite-loop bug described below.

> **Java 7 history:** Java 7 moved nodes with **head insertion**, which reversed each chain. If two threads resized at the same time, this could create a **cycle** in a chain, and the next `get()` would spin at 100% CPU forever. Java 8's order-preserving tail insertion removed that specific bug, but HashMap is still **not** thread-safe (section 9).

### Pre-sizing: avoid resizes entirely
Growing from empty to 1,000,000 entries with defaults triggers **17 resizes** (16 → 2²¹), and each one copies every entry moved so far.

```java
int expected = 1_000_000;
Map<String, User> m1 = new HashMap<>((int) (expected / 0.75f) + 1);  // Java 8+
Map<String, User> m2 = HashMap.newHashMap(expected);                  // Java 19+, does the math for you
```

---

## 7. Putting It Together: the Full put() Path

![put() flow](images/07_put_flow.svg)

```java
map.put("Alice", 30);
```

| Step | What happens |
|---|---|
| **1. Hash** | `h = "Alice".hashCode()`, then `hash = h ^ (h >>> 16)` |
| **2. Lazy init** | If `table` is null or empty, `resize()` allocates 16 buckets |
| **3. Index** | `i = (n - 1) & hash` |
| **4. Empty bucket?** | If `tab[i] == null`, place a new `Node` there. This is the fast path. |
| **5. Existing key?** | Walk the bucket (list or tree). If a node has the same `hash` and `equals()` returns true, it's an existing key... |
| **6. Replace** | ...so **overwrite the value and return the old one**. `size` and `modCount` don't change. |
| **7. Append** | Otherwise append at the chain's **tail** (or `putTreeVal` in a tree bin). If the chain grows past 8, call `treeifyBin` (which resizes instead if `n < 64`). |
| **8. Size check** | `++modCount`. If `++size > threshold`, `resize()`. Return `null`. |

**Return value:** `put` returns the **previous value**, or `null` if there wasn't one (or if the previous value was itself `null`). Use `containsKey` to tell those last two cases apart.

**`get(key)`** follows steps 1, 3, 4 and 5 only: no insert, no resize, no modCount change.

### Complexity
| Case | `get` / `put` |
|---|---|
| Good `hashCode()` (normal case) | **O(1)** average, 1–2 comparisons |
| Many collisions, Comparable keys | **O(log n)** (tree bin) |
| Many collisions, non-comparable keys with identical hashes | can degrade toward O(n) |
| The `put` that triggers a resize | O(n) for that call, **amortized O(1)** overall |

---

## 8. equals, hashCode and the Mutable-Key Trap

![Mutable key trap](images/08_mutable_key_trap.svg)

### Default behaviour: what `Object.equals()` and `Object.hashCode()` do

Every class inherits both methods from `java.lang.Object`. Unless a class (or a superclass) overrides them, **both are based on object identity**, not on the object's data.

![Default equals and hashCode](images/13_object_default_equals_hashcode.svg)

#### `Object.equals()` is reference equality
```java
public boolean equals(Object obj) {
    return (this == obj);          // the actual JDK implementation
}
```
Two objects are "equal" only if they are **the very same object in memory**. Two separately created objects with identical fields are **not** equal:
```java
Emp e1 = new Emp(1, "Ann");
Emp e2 = new Emp(1, "Ann");
e1.equals(e2);   // false: different objects
e1.equals(e1);   // true:  same reference
Emp e3 = e1;
e1.equals(e3);   // true:  e3 points to the same object
```

#### `Object.hashCode()` is the identity hash code
```java
@IntrinsicCandidate
public native int hashCode();      // implemented inside the JVM
```
- It returns an **identity hash code**: a number tied to *this object*, not to its fields. The same value is also available via `System.identityHashCode(obj)`, even when a class overrides `hashCode()`.
- In HotSpot (JDK 8+), it's **not the memory address**, despite the popular myth. On the first call, the JVM generates a pseudo-random number (a thread-local xor-shift generator) and stores it in the object's **header (mark word)**. Every later call returns that stored value, even after the GC moves the object to another address.
- Two different objects **usually** get different identity hashes, but uniqueness is **not guaranteed**, so collisions are possible.
- The default `toString()` uses it: `getClass().getName() + "@" + Integer.toHexString(hashCode())`, which is where output like `Emp@1b6d3586` comes from.

#### The defaults are consistent with each other
Identity `equals` plus identity `hashCode` **satisfies the contract below**: if `a.equals(b)` then `a == b`, so they're the same object and the same hash. Using such objects as `HashMap` keys works fine. It just means **only the exact same instance** can find the entry again (useful for identity-based caches, such as the JDK's `IdentityHashMap` semantics).

The problems start when you override **one** of them to use field values and leave the other on identity. See below.

#### Which common classes already override them?
| Type | `equals` / `hashCode` based on | Safe as a `HashMap` key? |
|---|---|---|
| `String`, `Integer`, `Long`, other wrappers, `BigDecimal`*, `LocalDate`, `UUID` | value | ✅ (immutable) |
| `record` classes | all components (generated) | ✅ if the components are immutable |
| `List`, `Set`, `Map` implementations | contents | ⚠️ only if never modified while used as a key |
| `enum` | identity (`equals`/`hashCode` are `final`) | ✅ (each constant is a singleton) |
| **arrays** (`int[]`, `String[]`) | **identity: NOT overridden** | ❌ use `Arrays.equals` / `Arrays.hashCode`, or wrap in a `List` / record |
| your own classes | identity, until you override both | ⚠️ override both, or use a record |

\* `BigDecimal.equals` also compares **scale**: `new BigDecimal("1.0").equals(new BigDecimal("1.00"))` is `false`, so they're different keys.

```java
Map<int[], String> m = new HashMap<>();
m.put(new int[]{1, 2}, "x");
m.get(new int[]{1, 2});    // null: arrays use identity equals/hashCode
```

### The contract HashMap relies on
1. If `a.equals(b)`, then `a.hashCode() == b.hashCode()` **must** hold.
2. Unequal objects *may* share a hash code. That's a collision: legal, but slower.
3. `hashCode()` must return the same value **as long as the fields used by `equals` don't change**.

**Override `equals` without `hashCode`** and two "equal" keys land in different buckets: `map.get(new Point(1, 2))` returns `null` even though an equal key is in the map.

**Override `hashCode` without `equals`** and keys are compared by identity, so a lookup with a new but logically-equal instance fails.

### Overriding only ONE of `equals` / `hashCode`: what actually happens

To see why both methods matter, remember the order in which `HashMap` checks a key (section 4):

```text
key.hashCode() -> spread -> bucket index -> walk that bucket only:
    node.hash == hash ?   (cheap int check, skips most nodes)
    node.key  == key  ?   (same reference? done)
    key.equals(node.key)? (only reached if the hashes are equal)
```
**`hashCode()` decides WHERE to look. `equals()` decides WHAT matches once you're there.** If either one disagrees with your idea of "the same key", lookups fail.

All three cases use the same class and two **logically identical** objects:
```java
Emp e1 = new Emp(1, "Ann");
Emp e2 = new Emp(1, "Ann");   // same data, different object
Map<Emp, String> map = new HashMap<>();
```

#### Case 1: override only `equals()` ❌ (breaks the contract)

![Only equals overridden](images/10_only_equals_overridden.svg)

```java
class Emp {
    final int id; final String name;
    Emp(int id, String name) { this.id = id; this.name = name; }

    @Override public boolean equals(Object o) {
        return o instanceof Emp other && id == other.id;      // equal by id
    }
    // hashCode() NOT overridden -> Object.hashCode(): an identity-based number, different for e1 and e2
}

e1.equals(e2);           // true
e1.hashCode() == e2.hashCode();   // false (e.g. 0x1b6d3586 vs 0x4554617c)

map.put(e1, "Dev");
map.get(e2);             // null   <- e2's hash points to a DIFFERENT bucket; your equals() is never called
map.put(e2, "QA");       // new entry in another bucket
map.size();              // 2      <- the "same" employee is stored twice

Set<Emp> set = new HashSet<>(List.of(e1, e2));
set.size();              // 2      <- HashSet (backed by HashMap) doesn't de-duplicate either
new ArrayList<>(List.of(e1)).contains(e2);   // true <- ArrayList uses ONLY equals(), so it "works"
```
**Why:** the contract says *equal objects must have equal hash codes*. Here they don't, so HashMap searches the wrong bucket (or, by rare luck, the same bucket but with a different cached hash) and gives up **before** it ever calls `equals()`. The result is silent bugs: duplicate keys, `get()` returning `null`, `remove()` doing nothing, and `containsKey()` returning false.

#### Case 2: override only `hashCode()` ⚠️ (legal, but useless)

![Only hashCode overridden](images/11_only_hashcode_overridden.svg)

```java
class Emp {
    final int id; final String name;
    Emp(int id, String name) { this.id = id; this.name = name; }

    @Override public int hashCode() { return Integer.hashCode(id); }   // both e1 and e2 -> 1
    // equals() NOT overridden -> Object.equals(): this == o (reference identity)
}

e1.hashCode() == e2.hashCode();   // true (both 1)
e1.equals(e2);           // false  (different objects)

map.put(e1, "Dev");
map.get(e2);             // null   <- right bucket, hash matches, but equals() says "not the same object"
map.put(e2, "QA");       // appended to the SAME bucket's chain
map.size();              // 2      <- both entries sit in bucket 1: e1 -> e2
map.get(e1);             // "Dev"  <- only the exact same reference can ever be found
```
**Why:** this **doesn't** violate the contract (identity-equal objects trivially have equal hashes), so nothing "breaks". But the map still behaves as if keys were compared by **identity**. Logically equal keys are still different keys. As a side effect, every `Emp` with the same `id` piles into **one bucket**, so you get longer chains and slower lookups (and, with enough of them, treeification).

#### Case 3: override both ✅ (or use a `record`)

![Both overridden](images/12_both_overridden.svg)

```java
class Emp {
    final int id; final String name;
    Emp(int id, String name) { this.id = id; this.name = name; }

    @Override public boolean equals(Object o) {
        return this == o || (o instanceof Emp other && id == other.id);
    }
    @Override public int hashCode() { return Integer.hashCode(id); }   // SAME field(s) as equals()
}
// or simply:  record Emp(int id, String name) {}   -> equals/hashCode generated from ALL components

map.put(e1, "Dev");
map.get(e2);             // "Dev"
map.put(e2, "QA");       // replaces the value, returns "Dev"
map.size();              // 1
```

#### Summary

| Overridden | `e1.equals(e2)` | Same hash? | `map.get(e2)` after `put(e1)` | `put(e2)` gives `size()` | Contract |
|---|---|---|---|---|---|
| neither | false | no (identity) | `null` | 2 | ✅ ok (identity semantics) |
| **only `equals`** | **true** | **no** | **`null`**: wrong bucket, `equals` never called | **2** (duplicate logical key) | ❌ **violated** |
| **only `hashCode`** | false | yes | `null`: right bucket, `equals` says no | 2 (same bucket, longer chain) | ✅ ok, but useless |
| both | true | yes | `"Dev"` | 1 (value replaced) | ✅ correct |

**Rules of thumb**
- Always override **both together**, using the **same fields** (`Objects.equals(...)` / `Objects.hash(...)`, an IDE generator, Lombok `@EqualsAndHashCode`, or a `record`).
- Only use fields that **don't change** while the object is a key (see the mutable-key trap below).
- `equals` must be reflexive, symmetric, transitive, consistent, and return `false` for `null`. A `hashCode` that returns a constant is *legal* (every key collides), but it turns the map into one long list.

### The mutable-key trap
```java
Person bob = new Person("Bob");          // hashCode() uses name
map.put(bob, "x");                       // stored in bucket 3
bob.setName("Robert");                   // hashCode changes
map.get(bob);                            // looks in bucket 11 -> null!
map.containsKey(bob);                    // false
map.put(bob, "y");                       // a second entry for the "same" key
```
The original node still sits in bucket 3 under its **cached old hash**, and nothing can reach it any more. The result is a memory leak plus silent data loss.

✅ **Use immutable keys**: `String`, `Integer`, `UUID`, enums, or **records** with immutable fields. `String` is ideal because it is immutable *and* caches its `hashCode`.

```java
record Point(int x, int y) {}   // equals + hashCode generated, fields final: a perfect key
```

---

## 9. Thread Safety: HashMap vs ConcurrentHashMap

![HashMap vs ConcurrentHashMap](images/09_hashmap_vs_concurrenthashmap.svg)

HashMap is fast partly because it does **no synchronization at all**. With concurrent writers you can get:
* **Lost updates**: two threads both see `tab[7] == null`, both write, and one node disappears.
* A **wrong `size`**, because `size++` is not atomic.
* **Lost entries during resize**: one thread moves nodes into the new table while another writes to the old one.
* In Java 7, an **infinite loop** (a chain cycle from concurrent resize).
* `ConcurrentModificationException` from iterators. This is **best-effort** detection, not a guarantee.

### Your options
| Option | How it works | Verdict |
|---|---|---|
| `Hashtable` | Every method `synchronized` on the whole table; no null keys or values | Legacy, avoid |
| `Collections.synchronizedMap(new HashMap<>())` | One lock around every call | **Correct** but a single bottleneck; compound actions and iteration need manual `synchronized (map)` |
| **`ConcurrentHashMap`** | Lock-free reads, CAS on empty bins, `synchronized` on the **bin's head node** for writes | ✅ Default choice for shared maps |

### How ConcurrentHashMap (Java 8+) scales
* **`get()` takes no lock.** Nodes have `volatile` value and next fields, so readers always see a consistent snapshot.
* **Insert into an empty bin** uses a single **CAS**, with no lock at all.
* **Insert into a non-empty bin** takes `synchronized(headNode)`. Only threads hitting the **same bin** wait.
* **`size()`** uses striped counter cells (like `LongAdder`), so increments don't contend.
* **Resize** is cooperative: threads that arrive during a resize **help move bins** (`ForwardingNode` marks bins already moved).
* **No `null` keys or values**, because `get()` returning `null` must unambiguously mean "absent".

### Use the atomic methods, not check-then-act
```java
// ❌ race: two threads can both see "absent" and both put
if (!map.containsKey(k)) map.put(k, 1);

// ✅ atomic alternatives
map.putIfAbsent(k, 1);
map.merge(k, 1, Integer::sum);                         // counters
map.compute(k, (key, v) -> v == null ? 1 : v + 1);     // arbitrary update, bin locked
map.computeIfAbsent(k, key -> new ArrayList<>()).add(item);  // multimap pattern
```

> **Rule of thumb:** use `HashMap` when the map is single-threaded or confined to one thread, and `ConcurrentHashMap` when it is shared and mutated across threads. Keep the lambdas passed to `compute` and `merge` short, because they run while the bin is locked.

---

## 10. More Interview Facts

### Nulls
* `HashMap`: **one null key** (it lives in bucket 0) and any number of null values.
* `ConcurrentHashMap` and `Hashtable`: **no nulls** at all. `TreeMap`: no null keys with natural ordering.

### Iteration order
* `HashMap` has **no guaranteed order**, and the order can change after a resize.
* `LinkedHashMap` keeps **insertion order**, or **access order** with `accessOrder=true`, which is the basis of a simple **LRU cache** via `removeEldestEntry`.
* `TreeMap` keeps keys **sorted** (red-black tree, O(log n) for everything).

### Fail-fast iterators
Iterators remember `modCount`. If the map is structurally modified outside the iterator, the next `next()` throws `ConcurrentModificationException`.
```java
for (String k : map.keySet()) if (k.isEmpty()) map.remove(k);   // ❌ CME
map.keySet().removeIf(String::isEmpty);                           // ✅
map.entrySet().removeIf(e -> e.getValue() == null);               // ✅
```

### Java 7 vs Java 8 HashMap
| | Java 7 | Java 8+ |
|---|---|---|
| Bucket structure | Linked list only | List, or **red-black tree** past 8 nodes |
| Worst-case lookup | O(n) | O(log n) with Comparable keys |
| Insert position | **Head** of chain | **Tail** of chain |
| Resize | Recompute index per node, reverses chains | **lo/hi split** by one bit, keeps order |
| `hash()` | Several shifts and XORs | `h ^ (h >>> 16)` |

### Map family at a glance
| | HashMap | LinkedHashMap | TreeMap | ConcurrentHashMap | Hashtable |
|---|---|---|---|---|---|
| Order | none | insertion / access | sorted | none | none |
| get/put | O(1) | O(1) | O(log n) | O(1) | O(1) |
| Null key | 1 allowed | 1 allowed | ❌ (natural order) | ❌ | ❌ |
| Thread-safe | ❌ | ❌ | ❌ | ✅ fine-grained | ✅ one lock |

---

## Rapid-Fire Interview Questions

1. **What's the default capacity and load factor?** 16 and 0.75, so the first resize happens on the 13th entry.
2. **Why is the capacity always a power of 2?** So that `(n - 1) & hash` can replace `hash % n` while keeping every bucket reachable.
3. **Why `h ^ (h >>> 16)`?** Only the low bits choose the bucket. Mixing in the high bits stops hash codes that differ only in their upper bits from colliding.
4. **When does a bucket become a tree?** When its chain grows past 8 nodes **and** the table has at least 64 buckets. Otherwise HashMap resizes.
5. **When does it turn back into a list?** When a resize split leaves 6 or fewer nodes (and possibly after removals).
6. **What does resize cost, and how does Java 8 make it cheaper?** O(n), but nodes are split into lo/hi lists using `hash & oldCap`, with no rehashing.
7. **What does `put` return?** The previous value, or `null`.
8. **Can a HashMap key be null?** Yes, one null key in bucket 0. Not in `ConcurrentHashMap`.
9. **What if you override `equals` but not `hashCode`?** Equal keys land in different buckets, so lookups fail and duplicates appear.
10. **Why should keys be immutable?** The hash is cached in the node. Mutating a key strands its entry in the wrong bucket.
11. **Is HashMap thread-safe?** No. Use `ConcurrentHashMap`, which has lock-free reads, CAS for empty bins and per-bin locking for writes.
12. **What was the Java 7 infinite-loop bug?** A concurrent resize with head insertion could create a cycle in a chain.
13. **How do you pre-size for N entries?** `new HashMap<>((int) (N / 0.75f) + 1)`, or `HashMap.newHashMap(N)` in Java 19+.
14. **What's the worst-case `get`?** O(log n) with tree bins and Comparable keys, and potentially O(n) for non-comparable keys that share the same hash.
