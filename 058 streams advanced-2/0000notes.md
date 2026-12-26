
## 📌 Parallel Streams — Architecture & ForkJoinPool

![Parallel Stream Execution](07_parallel_stream_execution.svg)



### ✅ When to USE parallel:
- Large data sets (> 10,000 elements typically)
- CPU-intensive operations
- No shared mutable state

### ❌ When NOT to use parallel:
- Small data sets (overhead > benefit)
- IO-bound operations
- Operations with side effects / shared state

```java
// ❌ WRONG — race condition!
List<Integer> result = new ArrayList<>();
List.of(1,2,3,4,5).parallelStream()
    .forEach(result::add); // ArrayList is NOT thread-safe!

// ✅ CORRECT
List<Integer> result = List.of(1,2,3,4,5).parallelStream()
    .collect(Collectors.toList()); // collect() is thread-safe
```

> 🔑 **forEach** order is NOT guaranteed in parallel. Use **forEachOrdered** if order matters.

---

## 📌  Stream.of() vs Arrays.stream() vs Collection.stream()

```java
// Stream.of() — varargs, creates stream from values
Stream<Integer> s1 = Stream.of(1, 2, 3);
Stream<int[]> s2 = Stream.of(new int[]{1,2,3}); // ⚠️ Stream of array, not ints!

// Arrays.stream() — proper array handling
IntStream s3 = Arrays.stream(new int[]{1,2,3}); // IntStream!
Stream<Integer> s4 = Arrays.stream(new Integer[]{1,2,3}); // Stream<Integer>

// Collection.stream()
List<String> list = List.of("a","b","c");
Stream<String> s5 = list.stream();
```

---


## 📌 findFirst() vs findAny()

```java
Optional<String> first = list.stream().filter(...).findFirst();
// Always returns FIRST element in encounter order

Optional<String> any = list.parallelStream().filter(...).findAny();
// Returns ANY element — faster in parallel, non-deterministic
// In sequential stream, usually returns first (but not guaranteed!)
```

---

## 📌  Stream.generate() and Stream.iterate()

```java
// generate() — supplier, infinite stream
Stream.generate(Math::random).limit(5).forEach(System.out::println);
Stream.generate(() -> "hello").limit(3); // hello, hello, hello

// iterate() — seed + UnaryOperator (Java 8)
Stream.iterate(0, n -> n + 2).limit(5); // 0, 2, 4, 6, 8

// iterate() with predicate (Java 9+)
Stream.iterate(0, n -> n < 10, n -> n + 2)
      .forEach(System.out::print); // 0 2 4 6 8
```

## 📌 Java Stream vs Optional: Architecture & Mechanics

![Stream vs Optional](08_stream_vs_optional_pipeline.svg)

Both `Stream` and `Optional` share similar monadic-style functional methods (`map()`, `filter()`, `flatMap()`), but they solve entirely different problems:

### 📊 Stream vs Optional Comparison Matrix

| Feature | `Stream<T>` | `Optional<T>` |
|---|---|---|
| **Cardinality** | $0, 1, \dots, N$ elements (bulk collection) | $0$ or $1$ element container |
| **Primary Goal** | Efficient sequence data processing pipelines | Eliminating `null` references & `NullPointerExceptions` |
| **Pipeline State** | Lazy execution; consumed **only once** | Eager wrapper; immutable and reusable |
| **Terminal / Unwrapping** | `.collect()`, `.count()`, `.findFirst()`, `.reduce()` | `.orElse()`, `.orElseGet()`, `.orElseThrow()`, `.ifPresent()` |
| **Reusability** | ❌ Cannot be reused (throws `IllegalStateException`) | ✅ Can be queried and reused safely |

### 💡 `orElse()` vs `orElseGet()`: The Evaluation Trap
```java
// ❌ orElse(T other) — EAGER: always executes the argument even if value is present!
String val1 = opt.orElse(expensiveDBCall()); // expensiveDBCall() ALWAYS runs

// ✅ orElseGet(Supplier s) — LAZY: executes Supplier ONLY IF opt is empty!
String val2 = opt.orElseGet(this::expensiveDBCall); // Zero unnecessary calls
```

---

## 📌 Java 9+ Stream `count()` Optimization & `peek()` Trap

![Stream count() Optimization](09_java9_stream_count_optimization.svg)

### ❓ Tricky Interview Question
```java
IntStream.range(1, 4)
    .map(n -> n * 2)
    .peek(System.out::println)
    .count();
```

**Output in Java 8**:
```
2
4
6
```

**Output in Java 9+**:
```
(Nothing is printed!)
```

### 🔍 Why did this change?
In Java 9+, the stream implementation was optimized to recognize when a stream source has a known, fixed size (like `IntStream.range(1, 4)` where size is $4 - 1 = 3$), and the subsequent intermediate operations (`map()`, `peek()`) are **size-preserving** (they cannot alter the element count). 

Because `count()` only asks *"how many elements are there?"*, the JVM skips the entire traversal and intermediate lambda invocations, returning `3` in $O(1)$ constant time.

> ⚠️ **Key Rule**: Never rely on `peek()` to perform business logic or database writes. `peek()` is purely designed for debugging support, and stream engines are explicitly permitted to elide/skip it.

---

## ⚡ Concurrent Variant: `Collectors.groupingByConcurrent()`

For multi-threaded pipelines (`parallelStream()`), standard `groupingBy()` requires accumulating intermediate maps in each thread and merging them together (high merge overhead).  
`Collectors.groupingByConcurrent()` eliminates map merging by writing concurrently into a single shared `ConcurrentMap` (typically `ConcurrentHashMap`).

### The 3 Overloads of `groupingByConcurrent()`:
```java
// 1. Classifier only -> ConcurrentMap<K, List<T>>
Collector<T, ?, ConcurrentMap<K, List<T>>>
groupingByConcurrent(Function<? super T, ? extends K> classifier)

// 2. Classifier + Downstream -> ConcurrentMap<K, D>
Collector<T, ?, ConcurrentMap<K, D>>
groupingByConcurrent(Function<? super T, ? extends K> classifier,
                     Collector<? super T, A, D> downstream)

// 3. Classifier + ConcurrentMap Factory + Downstream -> M
Collector<T, ?, M>
groupingByConcurrent(Function<? super T, ? extends K> classifier,
                     Supplier<M> mapFactory,
                     Collector<? super T, A, D> downstream)
```

### Concurrent Grouping Example:
```java
ConcurrentMap<String, Long> concurrentCounts = employees.parallelStream()
    .unordered() // Crucial: removes order constraints to maximize concurrent throughput
    .collect(Collectors.groupingByConcurrent(
        Employee::getDepartment,
        ConcurrentHashMap::new,
        Collectors.counting()
    ));
```

> 💡 **Interview Tip**: `groupingByConcurrent()` is only beneficial when:
> 1. The stream is parallel (`parallelStream()`).
> 2. The downstream collector or stream is **unordered** (`.unordered()`).
> 3. Dataset is large enough that concurrent map contention is less expensive than merging thousands of hash maps.

---


## 2089. Find Target Indices After Sorting Array

Given a zero-indexed integer array `nums` and an integer `target`, return all the **indices** where `target` appears after `nums` is sorted in non-decreasing order (smallest to largest). Return the indices in increasing order. If the target is absent, return an empty list `[]`.

### Example 1
```text
Input: nums = [1,2,5,2,3], target = 2
Output: [1,2]
```
After sorting:
```text
Index:   0  1  2  3  4
Array:  [1, 2, 2, 3, 5]
```
The value `2` occurs at indices `1` and `2`. These are its positions in the sorted array, not the original array.

### Example 2
```text
Input: nums = [1,2,5,2,3], target = 3
Output: [3]
```
The sorted array is `[1,2,2,3,5]`, and `3` is at index `3`.

### Example 3
```text
Input: nums = [1,2,5,2,3], target = 5
Output: [4]
```
The sorted array is `[1,2,2,3,5]`, and `5` is at index `4`.

### Constraints
- `1 <= nums.length <= 100`
- `1 <= nums[i], target <= 100`



Solution

```java
class Solution {
    public List<Integer> targetIndices(int[] nums, int target) {
        int left = (int) Arrays.stream(nums).filter(x -> x < target).count(); // bisect_left: the values that come before the targets
        int right = (int) Arrays.stream(nums).filter(x -> x <= target).count(); // bisect_right: the values up to the last target
        return IntStream.range(left, right).boxed().toList();
    }
}
```

---

## Count FAILED Attempts per Job ID (Streams)

Given job attempts, return the number of `FAILED` attempts for each job ID.

- Ignore `SUCCESS` and `PENDING`.
- Keep the IDs in the order in which they **first appear among FAILED attempts**.
- Return an **empty map** for `null` or empty input.
- **Do not mutate** the input.
- Assume every element, ID and status is non-null.

```java
import java.util.*;

enum Status { SUCCESS, FAILED, PENDING }

class Attempt {
    private final String jobId;
    private final Status status;

    Attempt(String jobId, Status status) {
        this.jobId = jobId;
        this.status = status;
    }

    String getJobId() { return jobId; }
    Status getStatus() { return status; }
}
```

### Example
```text
Input:
[0] A FAILED    [1] B SUCCESS   [2] C FAILED    [3] A FAILED
[4] B FAILED    [5] C PENDING   [6] A SUCCESS   [7] C FAILED

Output: {A=2, C=2, B=1}
```
`B` appears at index 1, but that attempt is a `SUCCESS`. B's **first FAILED** attempt is at index 4, after C's (index 2), so B comes **after** C.

### Solution

```java
import java.util.*;
import java.util.stream.Collectors;

class AttemptCounter {

    Map<String, Integer> countFailedAttempts(List<Attempt> attempts) {
        if (attempts == null || attempts.isEmpty()) {
            return new LinkedHashMap<>();                        // empty map, never null
        }
        return attempts.stream()                                 // reads the list, never changes it
                .filter(a -> a.getStatus() == Status.FAILED)     // drop SUCCESS and PENDING
                .collect(Collectors.groupingBy(
                        Attempt::getJobId,                       // key: the job id
                        LinkedHashMap::new,                      // keeps first-FAILED order
                        Collectors.summingInt(a -> 1)));         // value: count as Integer
    }
}
```

### Dry run

![countFailedAttempts stream dry run, animated](failed_attempts_dry_run_animated.svg)

| Index | Attempt | `filter` | Map after this element |
|---|---|---|---|
| 0 | A FAILED | pass | `{A=1}`, A is the first key |
| 1 | B SUCCESS | dropped | `{A=1}`, B is **not** added |
| 2 | C FAILED | pass | `{A=1, C=1}` |
| 3 | A FAILED | pass | `{A=2, C=1}`, the existing key is incremented |
| 4 | B FAILED | pass | `{A=2, C=1, B=1}`, B's first failure, so it goes last |
| 5 | C PENDING | dropped | unchanged |
| 6 | A SUCCESS | dropped | unchanged |
| 7 | C FAILED | pass | `{A=2, C=2, B=1}` |

### Why each piece is there

![Anatomy of the groupingBy collector, animated](failed_attempts_collector_animated.svg)

| Requirement | How the code meets it |
|---|---|
| ignore SUCCESS and PENDING | `filter(a -> a.getStatus() == Status.FAILED)`. Enums are singletons, so `==` is the right comparison |
| count per job ID | `groupingBy(Attempt::getJobId, …)` puts every attempt with the same ID in one group |
| `Map<String, Integer>` | `summingInt(a -> 1)` gives an `Integer`. `Collectors.counting()` would give a `Long`, which doesn't match the return type |
| order of first FAILED appearance | `LinkedHashMap::new`. Keys keep their insertion order, and a key is inserted only when its first FAILED attempt reaches the collector, because the filter runs first. The default `groupingBy` map is a `HashMap`, which has **no order guarantee** |
| empty map for null/empty | the guard clause. `attempts.stream()` on `null` would throw `NullPointerException` |
| don't mutate the input | a stream only **reads** its source; the result is a brand-new map |

### Real run (with a test harness)

```text
example        : {A=2, C=2, B=1}
null input     : {}
empty input    : {}
no FAILED      : {}
input unchanged: true
value type     : Integer
LinkedHashMap  : [zeta, alpha, mike, bravo, yankee, charlie]
plain HashMap  : [bravo, zeta, yankee, mike, alpha, charlie]
```

The last two lines insert 6 failing IDs in the order `zeta, alpha, mike, bravo, yankee, charlie`. Only `LinkedHashMap` keeps that order.

### Alternative: `toMap` with a merge function

```java
return attempts.stream()
        .filter(a -> a.getStatus() == Status.FAILED)
        .collect(Collectors.toMap(
                Attempt::getJobId,       // key
                a -> 1,                  // value for the first occurrence
                Integer::sum,            // key already present: old + 1
                LinkedHashMap::new));    // map type (keeps first-seen order)
```

Also gives `{A=2, C=2, B=1}`. You need all 4 arguments: the 2-argument `toMap(keyFn, valueFn)` throws `IllegalStateException: Duplicate key A (attempted merging values 1 and 1)`, and the 3-argument version returns a `HashMap` that loses the order.

### Interview follow-ups

- **Why not `Collectors.counting()`?** It returns `Long`, so the result would be `Map<String, Long>`. To use it, wrap it: `collectingAndThen(counting(), Long::intValue)`.
- **Why `LinkedHashMap` and not `TreeMap`?** `TreeMap` sorts by key (A, B, C), but the task asks for first-appearance order (A, C, B).
- **Complexity?** O(n) time: one pass, with O(1) average per map update. O(k) extra space for k distinct failing IDs.
- **Could you use `parallelStream()`?** `groupingBy` still respects encounter order on an ordered list, so the result would be correct. But for small inputs the parallel overhead isn't worth it. `groupingByConcurrent` is unordered, so it would **break** the ordering requirement.
