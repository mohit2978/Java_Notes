# 📦 Wrapper Classes, Autoboxing & Unboxing (Deep Dive)

> Java is a hybrid language. It has 8 **primitive types** (fast, compact, not objects) and a full **object model** (collections, generics, `null`, methods). **Wrapper classes** are the bridge between those two worlds, and **autoboxing** is the compiler feature that walks you across the bridge without you noticing.
> That invisibility is exactly why this topic is full of interview traps: hidden allocations, hidden `NullPointerException`s, and `==` comparisons that only *accidentally* work.

All diagrams live in [`images/`](images/). Each one is an `.svg` (shown below) plus an editable `.excalidraw` source you can open at [excalidraw.com](https://excalidraw.com) or in the VS Code Excalidraw extension.

---

## 📑 Table of Contents
1. [The 8 Primitives and Their Wrappers](#1-the-8-primitives-and-their-wrappers)
2. [Why Wrapper Classes Exist](#2-why-wrapper-classes-exist)
3. [Memory: int vs Integer](#3-memory-int-vs-integer)
4. [Why List of int Fails: Generics and Type Erasure](#4-why-list-of-int-fails-generics-and-type-erasure)
5. [Autoboxing and Unboxing: a Compile-Time Rewrite](#5-autoboxing-and-unboxing-a-compile-time-rewrite)
6. [The Integer Cache: Interview Trap 1](#6-the-integer-cache-interview-trap-1)
7. [Unboxing null: Interview Trap 2](#7-unboxing-null-interview-trap-2)
8. [The Ternary Unboxing Trap](#8-the-ternary-unboxing-trap)
9. [Comparing Wrappers Correctly](#9-comparing-wrappers-correctly)
10. [Performance: Boxing in Hot Loops](#10-performance-boxing-in-hot-loops)
11. [Overload Resolution: Widening vs Boxing vs Varargs](#11-overload-resolution-widening-vs-boxing-vs-varargs)
12. [Immutability, Identity and Locking](#12-immutability-identity-and-locking)
13. [Conversion APIs and Useful Constants](#13-conversion-apis-and-useful-constants)
14. [Wrappers in Spring Boot and JPA](#14-wrappers-in-spring-boot-and-jpa)
15. [Gotchas Cheat Sheet](#15-gotchas-cheat-sheet)
16. [Rapid-Fire Interview Questions](#rapid-fire-interview-questions)

---

## 1. The 8 Primitives and Their Wrappers

![Wrapper class hierarchy](images/01_wrapper_hierarchy.svg)

| Primitive | Size | Default (as a field) | Wrapper | Superclass |
|---|---|---|---|---|
| `byte` | 8 bit | `0` | `Byte` | `Number` |
| `short` | 16 bit | `0` | `Short` | `Number` |
| `int` | 32 bit | `0` | `Integer` | `Number` |
| `long` | 64 bit | `0L` | `Long` | `Number` |
| `float` | 32 bit | `0.0f` | `Float` | `Number` |
| `double` | 64 bit | `0.0d` | `Double` | `Number` |
| `char` | 16 bit (unsigned) | `'\u0000'` (the NUL char, **not** a space) | `Character` | `Object` |
| `boolean` | JVM-defined | `false` | `Boolean` | `Object` |

Facts worth knowing:
* All eight live in `java.lang`, so no import is needed.
* All are **`final`** classes and **immutable**: once created, an `Integer`'s value never changes. All implement `Comparable` and `Serializable`.
* The six numeric wrappers extend the abstract class **`Number`**, which declares `intValue()`, `longValue()`, `floatValue()`, `doubleValue()` (plus `byteValue()` and `shortValue()`). That's why `Number n = 3.14; n.intValue()` works.
* A wrapper **field's** default value is `null`, not `0`. That one fact causes many NPEs (section 7).

---

## 2. Why Wrapper Classes Exist

Primitives are fast and compact, but they cannot do what the object model needs:

| Need | Why primitives can't | Example |
|---|---|---|
| **Collections & generics** | Type parameters must be reference types | `List<Integer>`, `Map<String, Long>` |
| **"No value" (`null`)** | An `int` is always *some* number | DB column `NULL`, optional request param, "not found" |
| **Utility methods & constants** | Primitives have no methods | `Integer.parseInt`, `Integer.MAX_VALUE`, `Character.isDigit` |
| **`Object`-based APIs** | Reflection, `Map<String, Object>`, serialization, JSON | `method.invoke(obj, 42)` boxes `42` |

---

## 3. Memory: int vs Integer

![int vs Integer memory layout](images/02_memory_layout.svg)

An `int` **is** its value: 4 bytes, stored directly in a local variable slot, a field or an array element.
An `Integer` is a **heap object** reached through a reference:

```text
Integer object (64-bit HotSpot, compressed oops - the default for heaps < 32 GB)
+--------------------------------------+
| mark word  : hash, GC age, lock bits |  8 bytes
| klass ptr  : -> Integer.class        |  4 bytes
| int value  : 42                      |  4 bytes
+--------------------------------------+
                                  total 16 bytes  (+ 4-8 byte reference to it)
```

**Consequences at scale (1 million numbers):**

| Representation | Approx. memory | Access pattern |
|---|---|---|
| `int[]` | ~4 MB | contiguous: CPU cache-friendly, prefetchable |
| `Integer[]` / `ArrayList<Integer>` | ~20 MB (16 MB of objects + 4 MB of refs) | pointer chasing: cache misses, more GC work |

> You can verify these numbers yourself with [JOL (Java Object Layout)](https://github.com/openjdk/jol): `ClassLayout.parseClass(Integer.class).toPrintable()`.

---

## 4. Why List of int Fails: Generics and Type Erasure

![Generics and type erasure](images/03_generics_type_erasure.svg)

A classic follow-up question: *"Why can't Java just allow `List<int>` like C++ or C#?"*

### 4.1 Type parameters must be reference types
`List<E>` means `List<E extends Object>`. `Integer` is an `Object`, but `int` is not, so `javac` rejects `List<int>` with *"type argument cannot be of primitive type"*.

### 4.2 Type erasure
Generics arrived in **Java 5** with a hard requirement of **binary compatibility** with older code. The solution was **erasure**: generic types exist only at compile time. In bytecode, `ArrayList<E>` is just an `ArrayList` whose storage is an `Object[]`:

```java
// What runs after erasure (simplified)
public class ArrayList {
    private Object[] elementData;            // an array of REFERENCES
    public boolean add(Object e) { elementData[size++] = e; return true; }
    public Object get(int i)     { return elementData[i]; }
}
```

An `Object[]` slot holds a reference. A raw 32-bit `int` value is not a reference, so it must be **boxed** into an `Integer` first. The compiler does that for you:

```java
list.add(42);            // compiled as: list.add(Integer.valueOf(42));
int v = list.get(0);     // compiled as: int v = ((Integer) list.get(0)).intValue();
```

### 4.3 How other languages differ
| Language | Approach | Trade-off |
|---|---|---|
| **C++** `vector<int>` | Templates: a separate compiled copy per type | Fast, but binary bloat |
| **C#** `List<int>` | Reified generics: the runtime specialises value types | Required a runtime break (.NET 1.1 → 2.0) |
| **Java** `List<Integer>` | Erasure + boxing | Old JARs kept working; boxing overhead |

### 4.4 Avoiding the overhead
* Primitive arrays (`int[]`) and primitive streams (`IntStream`, `mapToInt`).
* Primitive collections: **fastutil** (`IntArrayList`), **Eclipse Collections** (`IntList`), Trove.
* The future: **Project Valhalla** (value classes, and eventually generics over primitives) aims to give flat, unboxed layouts without giving up the object model.

---

## 5. Autoboxing and Unboxing: a Compile-Time Rewrite

![Compiler desugaring](images/04_compiler_desugaring.svg)

* **Autoboxing**: primitive → wrapper, compiled as `Wrapper.valueOf(x)`.
* **Unboxing**: wrapper → primitive, compiled as `w.xxxValue()`.

Both were introduced in **Java 5**. This is **purely a compiler feature**: `javac` inserts the method calls and the JVM knows nothing about "autoboxing". You can see the generated calls yourself:

```bash
javac Demo.java && javap -c Demo
#   invokestatic  java/lang/Integer.valueOf:(I)Ljava/lang/Integer;
#   invokevirtual java/lang/Integer.intValue:()I
```

### Where the compiler inserts conversions
```java
Integer i = 5;                    // assignment         -> Integer.valueOf(5)
int j = i;                        // assignment         -> i.intValue()
list.add(10);                     // method argument    -> Integer.valueOf(10)
int first = list.get(0);          // return value       -> .intValue()
int sum = a + b;                  // arithmetic on Integers: both unboxed
if (a < b) { }                    // relational ops (<, >, <=, >=): always unbox
Integer n = 5; n++;               // unbox, add, RE-BOX: n now points to a NEW object
Boolean ok = ...; if (ok) { }     // condition: ok.booleanValue()
switch (boxedInt) { ... }         // switch: unboxed (NPE if null)
```

> Note: `==` and `!=` are special. Between **two wrappers** they compare references and do **not** unbox (section 9).

---

## 6. The Integer Cache: Interview Trap 1

![Integer cache](images/05_integer_cache.svg)

Autoboxing calls `valueOf()`, **not** `new`. And `valueOf()` returns **pre-built, shared objects** for small values:

```java
// java.lang.Integer (simplified)
public static Integer valueOf(int i) {
    if (i >= IntegerCache.low && i <= IntegerCache.high)    // -128 .. 127 by default
        return IntegerCache.cache[i + (-IntegerCache.low)];  // shared cached object
    return new Integer(i);                                   // fresh allocation
}
```

```java
Integer a = 100, b = 100;
System.out.println(a == b);   // true:  both refer to the SAME cached object

Integer c = 200, d = 200;
System.out.println(c == d);   // false: two DIFFERENT objects

System.out.println(c.equals(d));   // true: value comparison
```

### Why it's dangerous
`==` between two wrapper objects compares **identity**. Tests with small IDs or prices pass, then production fails as soon as a value exceeds 127. Typical victims are entity IDs (`Long`), status codes and quantities.

### Cache table
| Wrapper | Cached values | Tunable? |
|---|---|---|
| `Byte` | all 256 values | – |
| `Short`, `Long` | -128 … 127 | ❌ |
| `Integer` | -128 … 127 (guaranteed by the JLS) | ✅ upper bound via `-XX:AutoBoxCacheMax=<n>` (or `-Djava.lang.Integer.IntegerCache.high`) |
| `Character` | 0 … 127 | ❌ |
| `Boolean` | `Boolean.TRUE` and `Boolean.FALSE` singletons | – |
| `Float`, `Double` | **never cached** | – |

### `new Integer(...)` bypasses the cache
```java
new Integer(5) == new Integer(5);   // false: always two objects
```
The wrapper constructors were **deprecated in Java 9** and marked **for removal in Java 16** (JEP 390, since wrappers are "value-based classes"). Always use `valueOf`, or simply let autoboxing do it.

---

## 7. Unboxing null: Interview Trap 2

![Unboxing null NPE](images/06_unboxing_npe.svg)

Unboxing calls a method (`intValue()`) on the wrapper. If the wrapper is `null`, you get a **`NullPointerException`** on a line that doesn't appear to call any method:

```java
Integer count = null;
int total = count;                         // NPE: hidden count.intValue()

Map<String, Integer> inventory = new HashMap<>();
int stock = inventory.get("widget");       // get() -> null for a missing key -> NPE
```

> Since Java 14, **helpful NullPointerException messages** (on by default since Java 15) at least tell you what happened: `Cannot invoke "java.lang.Integer.intValue()" because the return value of "java.util.Map.get(Object)" is null`.

### Hidden unboxing sites
```java
Boolean active = null;   if (active) { }             // NPE
Integer a = null;        long s = a + 1;              // NPE
Integer code = null;     switch (code) { ... }        // NPE (pattern switch can use 'case null' in Java 21)
Integer x = null;        if (x > 0) { }               // NPE
Integer limit = cfg.getLimit(); int[] arr = new int[limit];  // NPE if not configured
```

### Fixes
```java
int stock = inventory.getOrDefault("widget", 0);           // no null to begin with
int total = Objects.requireNonNullElse(count, 0);          // Java 9
int total2 = Optional.ofNullable(count).orElse(0);
int total3 = (count != null) ? count : 0;
```
**Design rule:** use the primitive when "no value" is impossible, and the wrapper only when `null` really means something.

---

## 8. The Ternary Unboxing Trap

![Ternary unboxing trap](images/07_ternary_unboxing_trap.svg)

This one catches senior developers too:

```java
Map<String, Integer> map = new HashMap<>();
Integer r = flag ? map.get("k") : 0;     // NPE when flag == true!
```

**Why?** The type of `cond ? x : y` is decided by **both** operands (JLS §15.25). When one operand is `Integer` and the other is `int`, the result type is **`int`**. So `javac` compiles it as:

```java
Integer r = Integer.valueOf(flag ? map.get("k").intValue() : 0);
```

`map.get("k")` returns `null`, so `.intValue()` throws. It doesn't matter that `r` is declared as `Integer`.

The mirror-image version:
```java
int x = flag ? 1 : null;   // type is Integer (int + null -> boxed); when flag is false -> unbox null -> NPE
```

**Fix:** make both branches the same boxed type, or remove the `null`:
```java
Integer r1 = flag ? map.get("k") : Integer.valueOf(0);  // both Integer: no unboxing
Integer r2 = flag ? map.getOrDefault("k", 0) : 0;       // never null
```

> Precise wording for interviews: the null branch is only unboxed **if it is selected at runtime**. But the *static* result type of the ternary is `int`, so whenever that branch is selected and holds `null`, it throws.

---

## 9. Comparing Wrappers Correctly

![Equality decision](images/08_equality_decision.svg)

| Expression | What happens | Result |
|---|---|---|
| `Integer == Integer` | Reference comparison | `true` only if it's the same object (cache: values -128..127 "work") |
| `Integer == int` | Wrapper is **unboxed**, then the values are compared | Correct value, but **NPE** if the wrapper is `null` |
| `Long == Integer` | Compile error: *incomparable types* | – |
| `a.equals(b)` | Same type **and** same value | Correct; NPE if `a` is null |
| `Objects.equals(a, b)` | Null-safe `equals` | ✅ Recommended |
| `a.compareTo(b)`, `Integer.compare(x, y)` | Ordering | For sorting and `<`/`>` logic |

### Cross-type `equals` is always `false`
```java
Long id = 1L;
id.equals(1);          // false: 1 is boxed to Integer, and Long.equals requires a Long
id.equals(1L);         // true

Map<Long, User> users = ...;
users.get(1);          // null! the key is boxed to Integer(1), never equal to Long(1)
users.get(1L);         // ✅
```

### Floating-point oddities
```java
Double.NaN == Double.NaN;                       // false (IEEE 754)
Double.valueOf(Double.NaN).equals(Double.NaN);  // true  (equals compares the bits)
0.0 == -0.0;                                    // true
Double.valueOf(0.0).equals(-0.0);               // false
```
Use `Double.compare(a, b)`, or a tolerance (`Math.abs(a - b) < 1e-9`), for business logic. Use `BigDecimal` for money.

---

## 10. Performance: Boxing in Hot Loops

![Boxing in loops](images/09_boxing_in_loops.svg)

```java
Long sum = 0L;                                   // ❌ wrapper accumulator
for (long i = 0; i < 10_000_000; i++) {
    sum += i;     // sum = Long.valueOf(sum.longValue() + i);  unbox + add + ALLOCATE
}
```
Outside the -128..127 cache, every iteration creates a new `Long` and throws the old one away. That's about 10 million short-lived objects for the GC. (The JIT's escape analysis can sometimes eliminate this, but don't rely on it.)

```java
long sum = 0L;                                   // ✅ primitive: no allocation at all
for (long i = 0; i < 10_000_000; i++) sum += i;
```

### Where boxing hides
| Code | Hidden cost | Better |
|---|---|---|
| `List<Integer> list; for (int x : list) total += x;` | unbox per element | `int[]`, or `list.stream().mapToInt(Integer::intValue).sum()` |
| `stream.map(x -> x * 2).reduce(0, Integer::sum)` | box per element | `mapToInt(...).sum()` |
| `Map<String, Integer> counts; counts.merge(k, 1, Integer::sum)` | a new `Integer` per increment above 127 | fine for most apps; use `Object2IntOpenHashMap` (fastutil) or `LongAdder` values for hot counters |
| `Stream.iterate(0, i -> i + 1)` | boxed stream | `IntStream.range(...)` |

---

## 11. Overload Resolution: Widening vs Boxing vs Varargs

![Overload resolution](images/10_overload_resolution.svg)

When several overloads could match, `javac` resolves in **three phases** and stops at the first phase that finds a match (JLS §15.12.2):

1. **Phase 1:** exact match or **widening** primitive conversion only (`int → long → float → double`). No boxing.
2. **Phase 2:** additionally allows **boxing/unboxing**.
3. **Phase 3:** additionally allows **varargs**.

```java
static void f(long x)    { System.out.println("long"); }
static void f(Integer x) { System.out.println("Integer"); }
static void f(int... x)  { System.out.println("varargs"); }

f(5);   // "long": widening (phase 1) beats boxing (phase 2), which beats varargs (phase 3)
```
This ordering exists so that code written **before Java 5** didn't silently change behaviour when boxing arrived.

### The `List.remove` trap
```java
List<Integer> list = new ArrayList<>(List.of(10, 20, 30));
list.remove(1);                     // remove(int index): exact match -> removes 20!
list.remove(Integer.valueOf(1));    // remove(Object o): removes the VALUE 1 (here: returns false)
list.remove((Integer) 30);          // removes the value 30
```

---

## 12. Immutability, Identity and Locking

```java
Integer x = 5;
Integer y = x;
x++;                     // x = Integer.valueOf(x.intValue() + 1): a NEW object
System.out.println(y);   // 5: the original object is untouched
```
* Like `String`, wrappers never change. Every "modification" creates or reuses another object and **rebinds** the variable.
* That makes them **safe `HashMap` keys**: their `hashCode()` never changes after insertion. (`Integer.hashCode()` is the value itself. For `Long` it's `(int) (value ^ (value >>> 32))`.)
* Passing an `Integer` to a method and "changing" it inside never affects the caller.

### ⚠️ Never synchronize on a wrapper
```java
private Integer lock = 0;
synchronized (lock) { ... }    // ❌
```
1. Cached values are **shared JVM-wide**, so an unrelated library locking on `Integer.valueOf(0)` contends with you.
2. `lock++` rebinds the field to a *different* object, so threads end up holding **different locks**.

Since Java 16, `javac` warns about this (`[synchronization] attempt to synchronize on an instance of a value-based class`). Use `private final Object lock = new Object();` instead.

---

## 13. Conversion APIs and Useful Constants

| Direction | API | Returns |
|---|---|---|
| primitive → wrapper | `Integer.valueOf(5)` | `Integer` (may be cached) |
| wrapper → primitive | `i.intValue()`, `d.doubleValue()`, any `Number.xxxValue()` | primitive |
| String → primitive | `Integer.parseInt("42")`, `Long.parseLong`, `Double.parseDouble`, `Boolean.parseBoolean` | primitive, **no allocation** |
| String → wrapper | `Integer.valueOf("42")` | `Integer` (parse + `valueOf`) |
| primitive → String | `Integer.toString(42)`, `String.valueOf(42)` | `String` |
| other bases | `Integer.parseInt("ff", 16)`, `Integer.toBinaryString(10)`, `Integer.toHexString(255)` | |

```java
Integer.parseInt("abc");         // NumberFormatException
Integer.parseInt(null);          // NumberFormatException (not NPE!)
Boolean.parseBoolean("yes");     // false: only "true" (case-insensitive) is true
```

**`parseInt` vs `valueOf`:** need an `int`? Use `parseInt`, which avoids creating an object. Need an `Integer` (e.g. to put in a collection)? Use `valueOf`.

```java
Integer.MAX_VALUE;               //  2147483647
Integer.MIN_VALUE;               // -2147483648
Integer.MAX_VALUE + 1;           // -2147483648 (silent overflow); use Math.addExact to throw instead
Integer.BYTES; Integer.SIZE;     // 4, 32
Integer.compare(3, 5);           // -1, no boxing
Integer.sum(a, b); Integer.max(a, b);   // handy as method refs: reduce(0, Integer::sum)
Character.isDigit('7'); Character.isLetterOrDigit('_'); Character.toUpperCase('a');
Double.isNaN(0.0 / 0.0); Double.isInfinite(1.0 / 0.0);
```

---

## 14. Wrappers in Spring Boot and JPA

**JPA entity IDs: use `Long`, not `long`.**
```java
@Entity
class Order {
    @Id @GeneratedValue
    private Long id;          // null = "not persisted yet". With long, a new entity would have id 0
}
```
Spring Data's `isNew()` check uses exactly this: a `null` ID means *insert*, a non-null ID means *merge*. With a primitive `long`, a `0` must be special-cased.

**Nullable DB columns map to wrappers.** If the column `discount` can be `NULL`, mapping it to a `double` field fails when loading the `null`. Use `Double` (or better, `BigDecimal` for money).

**Request parameters:**
```java
@GetMapping("/orders")
List<Order> list(@RequestParam(required = false) Integer page,       // null when absent ✅
                 @RequestParam(defaultValue = "20") int size) { ... } // primitive needs a default
```
An optional primitive parameter with no default fails when the parameter is missing: Spring can't assign `null` to an `int`.

**DTOs and JSON (Jackson):** `Integer age` tells you whether the field was missing (`null`). `int age` silently becomes `0`, so "not sent" and "sent as 0" look the same.

---

## 15. Gotchas Cheat Sheet

| Gotcha | Cause | Fix |
|---|---|---|
| `Integer == Integer` is `false` for 1000 | Reference compare outside the cache | `equals` / `Objects.equals` |
| `Integer == Integer` is `true` for 100 | Same cached object, so it "works" by accident | Still use `equals` |
| NPE on a plain assignment or arithmetic | Unboxing `null` (often from `Map.get`) | `getOrDefault`, null checks, primitives |
| NPE in `cond ? boxed : 0` | Mixed `Integer`/`int` ternary has type `int` | Same boxed type in both branches |
| `map.get(1)` returns null for a `Map<Long, …>` | `1` boxes to `Integer`, and `Long.equals(Integer)` is false | Use `1L` |
| `list.remove(1)` removes the wrong element | `remove(int index)` wins over `remove(Object)` | `remove(Integer.valueOf(1))` |
| Slow loop and GC churn | Wrapper accumulator re-boxes every iteration | Primitive locals, `IntStream`, primitive collections |
| `new Integer(5) == new Integer(5)` is `false` | `new` always allocates | `valueOf` / autoboxing; constructors are deprecated |
| Locks not working | `synchronized` on a shared or rebound wrapper | Dedicated `final Object` lock |
| `Double.NaN == Double.NaN` is `false` | IEEE 754 rules | `Double.isNaN`, `Double.compare` |

---

## Rapid-Fire Interview Questions

1. **What is autoboxing?** The compiler automatically converting a primitive to its wrapper via `valueOf()`, and back via `xxxValue()`, at compile time. It was added in Java 5.
2. **`Integer a = 127, b = 127; a == b`?** `true`, because both come from the cache. With `128`: `false`.
3. **Which wrappers have caches?** `Byte`, `Short`, `Integer`, `Long` (-128..127), `Character` (0..127) and `Boolean`. `Float` and `Double` have none.
4. **Can you change the Integer cache size?** Only its upper bound, with `-XX:AutoBoxCacheMax`.
5. **Why does `int x = map.get(k)` throw an NPE?** A missing key returns `null`, and unboxing calls `null.intValue()`.
6. **Why doesn't `List<int>` compile?** Type parameters must be reference types, and erasure stores elements in an `Object[]` of references.
7. **`Integer == int`: reference or value comparison?** Value. The wrapper is unboxed first, which throws an NPE if it's null.
8. **Is `Integer` mutable?** No. `i++` creates or rebinds to another object.
9. **`f(long)` vs `f(Integer)`, which one does `f(5)` call?** `f(long)`, because widening beats boxing.
10. **Why use `Long` instead of `long` for a JPA `@Id`?** `null` means "new entity". A primitive would default to `0`.
11. **`parseInt` vs `valueOf`?** `parseInt` returns an `int` with no allocation. `valueOf` returns an `Integer` (possibly cached).
12. **Why not `synchronized (someInteger)`?** Cached instances are shared JVM-wide, and reassignment swaps the lock object.
13. **Default value of an `Integer` field?** `null`, not `0`.
14. **How do you sum a `List<Integer>` without boxing overhead in the loop?** `list.stream().mapToInt(Integer::intValue).sum()`, or keep the data in an `int[]` from the start.
