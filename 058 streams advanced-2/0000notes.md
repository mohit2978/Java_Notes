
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