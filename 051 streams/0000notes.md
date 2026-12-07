# Java Streams (Java 8+)

> **Scope of this page:** what a stream is, the three parts of a pipeline, creating streams, intermediate and terminal operations, laziness and execution order, primitive streams, `Collectors` (grouping, partitioning, toMap…), streams over maps, parallel streams, common pitfalls, interview questions and practice problems.
> Lambdas and method references: **`036 method reference`**. `Optional`: **`035`**. Fork-Join pool: **`028 other pools`**.

### Contents
1. [What is a stream?](#1-what-is-a-stream)
2. [The three parts of a stream](#2-the-three-parts-of-a-stream)
3. [Creating streams](#3-creating-streams)
4. [Intermediate operations](#4-intermediate-operations)
5. [Laziness and execution order](#5-laziness-and-execution-order)
6. [Terminal operations](#6-terminal-operations)
7. [A stream can be used only once](#7-a-stream-can-be-used-only-once)
8. [Primitive streams](#8-primitive-streams-intstream-longstream-doublestream)
9. [Collectors](#9-collectors)
10. [Streams and maps](#10-streams-and-maps)
11. [Parallel streams](#11-parallel-streams)
12. [Pitfalls](#12-pitfalls)
13. [Cheat sheet](#13-cheat-sheet)
14. [Interview questions](#14-interview-questions)
15. [Practice problems (with solutions)](#15-practice-problems-with-solutions)

---

## 1. What is a Stream?

* A stream is **not a data structure**: it stores nothing. It is a **pipeline of operations** that elements flow through, computed on demand.
* It **never modifies its source**; it produces a new result.
* It's ideal for **bulk processing** (filter, transform, sort, aggregate) and can run in **parallel**.

![Loop vs stream](loop_vs_stream.svg)

| | Traditional loop | Stream |
| :--- | :--- | :--- |
| Style | **Imperative**: you write HOW (index, condition, counter) | **Declarative**: you say WHAT (`filter`, `map`, `count`) |
| Iteration | **External**: your code pulls each element | **Internal**: the library drives traversal |
| Execution | Eager, statement by statement | **Lazy**: nothing runs until a terminal operation |
| State | Usually mutates variables (`count++`, `list.add`) | No shared mutable state; source untouched |
| Multiple steps | Several loops or temp collections | **Fused** into one pass, can short-circuit |
| Parallelism | Threads, locks by hand | `.parallelStream()` (with care, section 11) |

```java
import java.util.List;

public class LoopVsStream {
    public static void main(String[] args) {
        List<Integer> salaryList = List.of(3000, 4100, 9000, 1000, 3500);

        int count = 0;                                  // loop: how
        for (Integer salary : salaryList) {
            if (salary > 3000) count++;
        }
        System.out.println("loop:   " + count);

        long output = salaryList.stream()               // stream: what
                .filter(sal -> sal > 3000)
                .count();
        System.out.println("stream: " + output);
    }
}
```

**Output**
```text
loop:   3
stream: 3
```

---

## 2. The Three Parts of a Stream

![Stream pipeline](stream_pipeline.svg)

| Step | What | Examples | Notes |
| :--- | :--- | :--- | :--- |
| 1. **Source** | Create the stream | `list.stream()`, `Arrays.stream(arr)`, `Stream.of(...)` | |
| 2. **Intermediate** (0 or more) | Transform into another stream | `filter`, `map`, `sorted`, `distinct`, `limit` | **Lazy**; chainable |
| 3. **Terminal** (exactly 1) | Produce a result or side effect | `collect`, `toList`, `count`, `reduce`, `forEach` | **Triggers** the pipeline, then the stream is closed |

---

## 3. Creating Streams

![Stream sources](stream_sources.svg)

```java
import java.util.Arrays;
import java.util.List;
import java.util.stream.IntStream;
import java.util.stream.Stream;

public class CreateStreams {
    public static void main(String[] args) {
        List<Integer> salaryList = Arrays.asList(3000, 4100, 9000, 1000, 3500);
        Stream<Integer> s1 = salaryList.stream();                         // 1. collection

        Integer[] salaryArray = {3000, 4100, 9000, 1000, 3500};
        Stream<Integer> s2 = Arrays.stream(salaryArray);                  // 2. array

        Stream<Integer> s3 = Stream.of(1000, 3500, 4000, 9000);          // 3. values (varargs)

        Stream<Integer> s4 = Stream.<Integer>builder()                    // 4. builder
                .add(1000).add(9000).add(3500).build();

        Stream<Integer> s5 = Stream.iterate(1000, n -> n + 5000).limit(5); // 5. infinite iterate + limit

        Stream<Integer> s6 = Stream.iterate(1000, n -> n < 25000, n -> n + 5000); // 6. bounded iterate (Java 9)

        Stream<Double> s7 = Stream.generate(Math::random).limit(3);      // 7. generate (infinite) + limit

        IntStream s8 = IntStream.rangeClosed(1, 5);                       // 8. number range

        System.out.println(s1.toList());
        System.out.println(s2.toList());
        System.out.println(s3.toList());
        System.out.println(s4.toList());
        System.out.println(s5.toList());
        System.out.println(s6.toList());
        System.out.println(s7.count());
        System.out.println(s8.boxed().toList());
        System.out.println("abc".chars().boxed().toList());              // 9. String → code points
    }
}
```

**Output**
```text
[3000, 4100, 9000, 1000, 3500]
[3000, 4100, 9000, 1000, 3500]
[1000, 3500, 4000, 9000]
[1000, 9000, 3500]
[1000, 6000, 11000, 16000, 21000]
[1000, 6000, 11000, 16000, 21000]
3
[1, 2, 3, 4, 5]
[97, 98, 99]
```

**`Stream.iterate(seed, next)`** applies `next` repeatedly: 1000, 6000, 11000, … forever. It's safe to build because streams are lazy; `limit(5)` makes sure only five values are ever computed. The three-argument form (Java 9) stops on a **condition** instead of a fixed count, like a `for` loop.

> `Map` is not a `Collection`, so it has no `stream()`. Stream its views: `map.keySet()`, `map.values()`, `map.entrySet()` (section 10). Files: `Files.lines(path)` (close it with try-with-resources).

---

## 4. Intermediate Operations

![Intermediate operations](intermediate_ops.svg)

Each one returns a **new stream**, so they chain.

| Operation | Takes | Does | Kind |
| :--- | :--- | :--- | :--- |
| `filter(Predicate<T>)` | `T → boolean` | Keeps matching elements | stateless |
| `map(Function<T,R>)` | `T → R` | Transforms each element (type may change) | stateless |
| `flatMap(Function<T, Stream<R>>)` | `T → Stream<R>` | One-to-many, flattened into one stream | stateless |
| `distinct()` | | Removes duplicates (uses `equals`/`hashCode`) | stateful |
| `sorted()` / `sorted(Comparator)` | | Natural or custom order | stateful |
| `peek(Consumer<T>)` | `T → void` | Looks at elements as they pass (debugging) | stateless |
| `limit(n)` / `skip(n)` | | First n / all but first n | short-circuit / stateful |
| `takeWhile(p)` / `dropWhile(p)` (Java 9) | | Take / drop while the condition holds, then stop | short-circuit |
| `mapToInt/Long/Double`, `boxed()` | | Switch to / from primitive streams | stateless |

```java
import java.util.Arrays;
import java.util.Comparator;
import java.util.List;
import java.util.stream.Stream;

public class IntermediateOps {
    public static void main(String[] args) {
        List<String> names = List.of("HELLO", "EVERYBODY", "HOW", "ARE", "YOU", "DOING");

        System.out.println(names.stream().filter(n -> n.length() <= 3).toList());   // filter
        System.out.println(names.stream().map(String::toLowerCase).toList());       // map
        System.out.println(names.stream().map(String::length).toList());            // map changes type

        List<List<String>> sentences = List.of(
                List.of("I", "LOVE", "JAVA"),
                List.of("CONCEPTS", "ARE", "CLEAR"),
                List.of("ITS", "VERY", "EASY"));
        System.out.println(sentences.stream().flatMap(List::stream).toList());       // flatMap
        System.out.println(sentences.stream()
                .flatMap(s -> s.stream().map(String::toLowerCase)).toList());

        Integer[] arr = {1, 5, 2, 7, 4, 4, 2, 0, 9};
        System.out.println(Arrays.stream(arr).distinct().toList());                 // distinct keeps first-seen order
        System.out.println(Arrays.stream(arr).sorted().toList());                   // ascending
        System.out.println(Arrays.stream(arr).sorted(Comparator.reverseOrder()).toList()); // descending

        List<Integer> numbers = List.of(2, 1, 3, 4, 6);
        System.out.println(numbers.stream().limit(3).toList());                     // [2, 1, 3]
        System.out.println(numbers.stream().skip(3).toList());                      // [4, 6]
        System.out.println(numbers.stream().takeWhile(n -> n < 4).toList());        // [2, 1, 3] stops at 4
        System.out.println(numbers.stream().dropWhile(n -> n < 4).toList());        // [4, 6]

        List<Integer> negated = numbers.stream()
                .filter(v -> v > 2)
                .peek(v -> System.out.print("peek:" + v + " "))                     // debugging only
                .map(v -> -1 * v)
                .toList();
        System.out.println("-> " + negated);

        System.out.println(Stream.of("2", "1", "4", "7").mapToInt(Integer::parseInt).sum()); // 14
    }
}
```

**Output**
```text
[HOW, ARE, YOU]
[hello, everybody, how, are, you, doing]
[5, 9, 3, 3, 3, 5]
[I, LOVE, JAVA, CONCEPTS, ARE, CLEAR, ITS, VERY, EASY]
[i, love, java, concepts, are, clear, its, very, easy]
[1, 5, 2, 7, 4, 0, 9]
[0, 1, 2, 2, 4, 4, 5, 7, 9]
[9, 7, 5, 4, 4, 2, 2, 1, 0]
[2, 1, 3]
[4, 6]
[2, 1, 3]
[4, 6]
peek:3 peek:4 peek:6 -> [-3, -4, -6]
14
```

### 4.1 `map` vs `flatMap`

![map vs flatMap](map_vs_flatmap.svg)

* `map`: **one in, one out**. `List<List<String>>` mapped with `List::size` gives `[3, 3]`.
* `flatMap`: **one in, a stream out**, and all those streams are concatenated into one flat stream. Use it to flatten nested collections, split lines into words, or unwrap `Optional`s.

> `takeWhile` is not the same as `filter`: it **stops** at the first element that fails the test. `filter` checks every element.

---

## 5. Laziness and Execution Order

### 5.1 Nothing runs without a terminal operation

```java
import java.util.List;
import java.util.stream.Stream;

public class LazyDemo {
    public static void main(String[] args) {
        List<Integer> numbers = List.of(2, 1, 4, 7, 10);

        Stream<Integer> pipeline = numbers.stream()
                .filter(v -> v >= 3)
                .peek(v -> System.out.println("saw " + v));
        System.out.println("pipeline built, nothing printed yet");

        long n = pipeline.count();          // terminal operation: NOW it runs
        System.out.println("count = " + n);
    }
}
```

**Output**
```text
pipeline built, nothing printed yet
saw 4
saw 7
saw 10
count = 3
```

> Since Java 9, `count()` may **skip** the pipeline entirely if it can compute the size directly (e.g. `list.stream().peek(...).count()` with no `filter`), so `peek` may not run at all. Another reason not to put logic in `peek`.

### 5.2 Element by element, not stage by stage

![Execution order](lazy_order.svg)

```java
import java.util.List;

public class OrderDemo {
    public static void main(String[] args) {
        List<Integer> result = List.of(2, 1, 4, 7, 10).stream()
                .filter(v -> v >= 3)
                .peek(v -> System.out.println("after filter:  " + v))
                .map(v -> v * -1)
                .peek(v -> System.out.println("after negate:  " + v))
                .sorted()
                .peek(v -> System.out.println("after sorted:  " + v))
                .toList();
        System.out.println(result);
    }
}
```

**Output**
```text
after filter:  4
after negate:  -4
after filter:  7
after negate:  -7
after filter:  10
after negate:  -10
after sorted:  -10
after sorted:  -7
after sorted:  -4
[-10, -7, -4]
```

* Each element goes through **every** stage before the next element starts (`4` is filtered *and* negated before `7` is read). This is **loop fusion**: one pass, no intermediate lists.
* **Stateful** operations like `sorted()` (and `distinct()`) are barriers: they need **all** elements before emitting anything.
* **Short-circuit** operations stop early. `findFirst()` after `filter(v -> v > 3)` reads `2, 1, 4` and stops: `7` and `10` are never examined.

```java
int first = List.of(2, 1, 4, 7, 10).stream()
        .peek(v -> System.out.print("check " + v + " "))
        .filter(v -> v > 3)
        .findFirst()
        .orElse(-1);
System.out.println("-> " + first);        // check 2 check 1 check 4 -> 4
```

---

## 6. Terminal Operations

![Terminal operations](terminal_ops.svg)

| Operation | Returns | Notes |
| :--- | :--- | :--- |
| `forEach(Consumer)` | `void` | Order not guaranteed for parallel streams; `forEachOrdered` keeps it |
| `toList()` (Java 16) | unmodifiable `List` | Shortest way to collect |
| `collect(Collector)` | anything | `Collectors.toList()`, `toSet()`, `toMap()`, `groupingBy()`… (section 9) |
| `toArray()` / `toArray(Integer[]::new)` | `Object[]` / typed array | |
| `reduce(identity, op)` | `T` | Fold into one value |
| `reduce(op)` | `Optional<T>` | Empty stream → `Optional.empty()` |
| `count()` | `long` | |
| `min(cmp)` / `max(cmp)` | `Optional<T>` | |
| `findFirst()` / `findAny()` | `Optional<T>` | `findAny` may pick any element in parallel |
| `anyMatch` / `allMatch` / `noneMatch` | `boolean` | Short-circuit |

```java
import java.util.Arrays;
import java.util.Comparator;
import java.util.List;
import java.util.Optional;

public class TerminalOps {
    public static void main(String[] args) {
        List<Integer> numbers = List.of(2, 1, 4, 7, 10);

        numbers.stream().filter(v -> v >= 3).forEach(v -> System.out.print(v + " "));
        System.out.println();

        Object[] objs = numbers.stream().filter(v -> v >= 3).toArray();
        Integer[] typed = numbers.stream().filter(v -> v >= 3).toArray(Integer[]::new);
        System.out.println(objs.length + " " + Arrays.toString(typed));

        Optional<Integer> sumOpt = numbers.stream().reduce(Integer::sum);
        int sum = numbers.stream().reduce(0, Integer::sum);
        System.out.println(sumOpt.get() + " " + sum);

        System.out.println(numbers.stream().min(Comparator.naturalOrder()).get());   // 1
        System.out.println(numbers.stream().max(Comparator.naturalOrder()).get());   // 10
        System.out.println(numbers.stream().filter(v -> v >= 3).count());            // 3

        System.out.println(numbers.stream().anyMatch(v -> v > 3));                   // true
        System.out.println(numbers.stream().allMatch(v -> v > 0));                   // true
        System.out.println(numbers.stream().noneMatch(v -> v > 100));                // true

        System.out.println(numbers.stream().filter(v -> v >= 3).findFirst().get());  // 4
        System.out.println(numbers.stream().filter(v -> v > 100).findFirst().orElse(-1)); // -1

        List<Integer> empty = List.of();
        System.out.println(empty.stream().allMatch(v -> v > 100) + " " + empty.stream().anyMatch(v -> v > 0));
    }
}
```

**Output**
```text
4 7 10 
3 [4, 7, 10]
24 24
1
10
3
true
true
true
4
-1
true false
```

### 6.1 `reduce`

![reduce](reduce.svg)

`reduce(identity, accumulator)` starts from `identity` and folds each element in: `0+2 → 2, +1 → 3, +4 → 7, +7 → 14, +10 → 24`.

* The function must be **associative** and `identity` must really be neutral (`0` for `+`, `1` for `*`); otherwise parallel results are wrong.
* For sums, prefer `mapToInt(...).sum()`: clearer and avoids boxing.

### 6.2 `min`/`max` and the comparator

`min(cmp)` returns the element that comes **first** in the order defined by `cmp`; `max(cmp)` returns the one that comes **last**. So `min((a, b) -> b - a)` actually returns the **largest** value, because the comparator defines descending order. Write intent clearly instead: `max(Comparator.naturalOrder())`, or `min(Comparator.reverseOrder())` if you really mean it.

> Avoid `(a, b) -> a - b` comparators: subtraction overflows for large values. Use `Integer::compare` or `Comparator.naturalOrder()`.

---

## 7. A Stream Can Be Used Only Once

![Stream reuse](stream_reuse.svg)

```java
import java.util.List;
import java.util.function.Supplier;
import java.util.stream.Stream;

public class ReuseDemo {
    public static void main(String[] args) {
        List<Integer> numbers = List.of(2, 1, 4, 7, 10);
        Stream<Integer> filtered = numbers.stream().filter(v -> v >= 3);

        filtered.forEach(v -> System.out.print(v + " "));          // consumes the stream
        System.out.println();
        try {
            filtered.toList();                                       // second terminal op
        } catch (IllegalStateException e) {
            System.out.println(e.getMessage());
        }

        Supplier<Stream<Integer>> source = () -> numbers.stream().filter(v -> v >= 3);
        System.out.println(source.get().count() + " " + source.get().toList());   // fresh stream each time
    }
}
```

**Output**
```text
4 7 10 
stream has already been operated upon or closed
3 [4, 7, 10]
```

---

## 8. Primitive Streams (`IntStream`, `LongStream`, `DoubleStream`)

* `Stream<Integer>` boxes every value; `IntStream` works on raw `int`s: faster and with extra methods: `sum()`, `average()`, `min()`, `max()`, `summaryStatistics()`, `range()`.
* Convert with `mapToInt` / `mapToObj` / `boxed()`.

```java
import java.util.IntSummaryStatistics;
import java.util.List;
import java.util.stream.IntStream;

public class PrimitiveStreams {
    public static void main(String[] args) {
        List<String> nums = List.of("2", "1", "4", "7");
        int[] arr = nums.stream().mapToInt(Integer::parseInt).toArray();
        System.out.println(arr.length + " " + IntStream.of(arr).sum());              // 4 14

        IntStream.range(1, 6).forEach(i -> System.out.print(i + " "));               // 1 2 3 4 5 (end exclusive)
        System.out.println();
        System.out.println(IntStream.rangeClosed(1, 5).sum());                        // 15

        System.out.println(IntStream.of(2, 1, 4, 7).average().getAsDouble());         // 3.5
        System.out.println(IntStream.of(2, 1, 4, 7).max().getAsInt());                // 7

        IntSummaryStatistics stats = IntStream.of(2, 1, 4, 7, 10).summaryStatistics();
        System.out.println(stats);

        // Filtering an IntStream: the result is a NEW stream; assign/chain it
        int[] filtered = IntStream.of(2, 1, 4, 7).filter(v -> v > 2).toArray();
        System.out.println(filtered.length);                                          // 2

        System.out.println(IntStream.rangeClosed(1, 3).mapToObj(i -> "#" + i).toList()); // [#1, #2, #3]
    }
}
```

**Output**
```text
4 14
1 2 3 4 5 
15
3.5
7
IntSummaryStatistics{count=5, sum=24, min=1, average=4.800000, max=10}
2
[#1, #2, #3]
```

> **Common mistake:** `numbersStream.filter(v -> v > 2); numbersStream.toArray();`. The first call returns a *new* stream that is discarded, and the second call reuses an already-linked stream → `IllegalStateException`. Always chain.

---

## 9. Collectors

![Collectors](collectors.svg)

```java
import java.util.IntSummaryStatistics;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.TreeMap;
import java.util.stream.Collectors;

public class CollectorsDemo {
    record Person(String name, String dept, int age) {}

    public static void main(String[] args) {
        List<Person> people = List.of(
                new Person("Asha", "IT", 30), new Person("Ravi", "HR", 25),
                new Person("Zoya", "IT", 35), new Person("Kabir", "HR", 40));

        List<String> names = people.stream().map(Person::name).collect(Collectors.toList());
        Set<String> depts = people.stream().map(Person::dept).collect(Collectors.toSet());
        System.out.println(names + " " + depts);

        Map<String, Integer> ageByName = people.stream()
                .collect(Collectors.toMap(Person::name, Person::age));
        System.out.println(new TreeMap<>(ageByName));

        System.out.println(people.stream().map(Person::name)
                .collect(Collectors.joining(", ", "[", "]")));

        Map<String, List<String>> byDept = people.stream().collect(
                Collectors.groupingBy(Person::dept, TreeMap::new,
                        Collectors.mapping(Person::name, Collectors.toList())));
        System.out.println(byDept);

        Map<String, Long> countByDept = people.stream().collect(
                Collectors.groupingBy(Person::dept, TreeMap::new, Collectors.counting()));
        Map<String, Double> avgAgeByDept = people.stream().collect(
                Collectors.groupingBy(Person::dept, TreeMap::new, Collectors.averagingInt(Person::age)));
        System.out.println(countByDept);
        System.out.println(avgAgeByDept);

        Map<Boolean, List<String>> over30 = people.stream().collect(
                Collectors.partitioningBy(p -> p.age() > 30,
                        Collectors.mapping(Person::name, Collectors.toList())));
        System.out.println(over30);

        IntSummaryStatistics ages = people.stream().collect(Collectors.summarizingInt(Person::age));
        System.out.println(ages.getAverage() + " " + ages.getMax());

        // Duplicate keys in toMap: supply a merge function
        Map<String, String> firstNamePerDept = people.stream().collect(Collectors.toMap(
                Person::dept, Person::name, (a, b) -> a.compareTo(b) < 0 ? a : b, TreeMap::new));   // keep alphabetically first
        System.out.println(firstNamePerDept);
        try {
            people.stream().collect(Collectors.toMap(Person::dept, Person::name));
        } catch (IllegalStateException e) {
            System.out.println("toMap without merge: " + e.getMessage());
        }
    }
}
```

**Output**
```text
[Asha, Ravi, Zoya, Kabir] [HR, IT]
{Asha=30, Kabir=40, Ravi=25, Zoya=35}
[Asha, Ravi, Zoya, Kabir]
{HR=[Ravi, Kabir], IT=[Asha, Zoya]}
{HR=2, IT=2}
{HR=32.5, IT=32.5}
{false=[Asha, Ravi], true=[Zoya, Kabir]}
32.5 40
{HR=Kabir, IT=Asha}
toMap without merge: Duplicate key IT (attempted merging values Asha and Zoya)
```

| Collector | Result |
| :--- | :--- |
| `toList()`, `toSet()`, `toCollection(TreeSet::new)` | collection |
| `toMap(keyFn, valueFn[, merge[, mapSupplier]])` | `Map` (throws on duplicate keys without `merge`) |
| `joining(sep[, prefix, suffix])` | `String` |
| `groupingBy(classifier[, mapFactory][, downstream])` | `Map<K, List<T>>` or `Map<K, downstream result>` |
| `partitioningBy(predicate[, downstream])` | `Map<Boolean, …>` (always has both `true` and `false` keys) |
| `counting()`, `summingInt()`, `averagingInt()`, `minBy()`, `maxBy()` | used as downstream collectors |
| `mapping(fn, downstream)`, `filtering(p, downstream)` (9), `flatMapping` (9) | transform inside a group |
| `summarizingInt/Long/Double` | count, sum, min, avg, max at once |
| `teeing(c1, c2, merger)` (12) | combine two collectors |

> `Stream.toList()` (Java 16) returns an **unmodifiable** list; `Collectors.toList()` returns a mutable `ArrayList` in practice (not guaranteed by the spec).

---

## 10. Streams and Maps

```java
import java.util.Comparator;
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.TreeMap;
import java.util.stream.Collectors;

public class MapStreams {
    public static void main(String[] args) {
        Map<String, Integer> scores = new TreeMap<>(Map.of("Alice", 90, "Bob", 55, "Charlie", 92, "Dave", 48));

        System.out.println(scores.keySet().stream().toList());
        System.out.println(scores.values().stream().mapToInt(Integer::intValue).sum());

        scores.entrySet().stream()
                .filter(e -> e.getValue() >= 60)
                .forEach(e -> System.out.println(e.getKey() + " passed"));

        Map<String, Integer> passed = scores.entrySet().stream()
                .filter(e -> e.getValue() >= 60)
                .collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue));
        System.out.println(new TreeMap<>(passed));

        Map<String, Integer> byScoreDesc = scores.entrySet().stream()
                .sorted(Map.Entry.comparingByValue(Comparator.reverseOrder()))
                .collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue,
                        (a, b) -> a, LinkedHashMap::new));                   // keep sorted order
        System.out.println(byScoreDesc);
    }
}
```

**Output**
```text
[Alice, Bob, Charlie, Dave]
285
Alice passed
Charlie passed
{Alice=90, Charlie=92}
{Charlie=92, Alice=90, Bob=55, Dave=48}
```

> Collecting a sorted stream into a plain `HashMap` loses the order. Pass `LinkedHashMap::new` as the map supplier.

---

## 11. Parallel Streams

![Parallel stream](parallel_stream.svg)

* `collection.parallelStream()` or `stream.parallel()`.
* **Internally:** a `Spliterator` splits the source into chunks; the chunks run on **`ForkJoinPool.commonPool()`** (divide and conquer: fork into sub-tasks, process, join the results).
* `forEach` prints in whatever order threads finish; `forEachOrdered`, `collect` and `toList` keep encounter order.

```java
import java.util.List;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;
import java.util.stream.IntStream;

public class ParallelDemo {
    public static void main(String[] args) {
        List<Integer> numbers = List.of(11, 22, 33, 44, 55, 66, 77, 88, 99, 110);

        System.out.println(numbers.parallelStream().map(v -> v * v).toList());       // order kept
        numbers.parallelStream().map(v -> v * v).forEachOrdered(v -> System.out.print(v + " "));
        System.out.println();

        Set<String> threads = ConcurrentHashMap.newKeySet();
        long sum = IntStream.rangeClosed(1, 1_000_000).parallel()
                .peek(i -> threads.add(Thread.currentThread().getName().replaceAll("\\d+$", "N")))
                .asLongStream().sum();
        System.out.println(sum + " computed by " + threads);
    }
}
```

**Output** (thread names vary)
```text
[121, 484, 1089, 1936, 3025, 4356, 5929, 7744, 9801, 12100]
121 484 1089 1936 3025 4356 5929 7744 9801 12100 
500000500000 computed by [main, ForkJoinPool.commonPool-worker-N]
```

> The calling thread (`main`) also does part of the work. With `forEach` instead of `forEachOrdered`, the squares would print in a different order on every run.

**When parallel helps vs hurts**

| Helps | Hurts / wrong |
| :--- | :--- |
| Large data (100k+ elements) | Small lists: thread overhead dominates (a 10-element timing test proves nothing) |
| CPU-heavy, independent work per element | Blocking I/O (network, DB): starves the shared common pool |
| Splittable sources: `ArrayList`, arrays, `IntStream.range` | `LinkedList`, `Stream.iterate`: split poorly |
| Stateless, associative operations | Shared mutable state (`list.add` from a lambda), order-dependent logic, `limit`/`findFirst` on ordered streams |

```java
List<Integer> unsafe = new ArrayList<>();
IntStream.range(0, 10_000).parallel().forEach(unsafe::add);   // ✘ race: one run gave size 9956; can also throw ArrayIndexOutOfBoundsException
List<Integer> safe = IntStream.range(0, 10_000).parallel().boxed().toList();   // ✔ size 10000
```

---

## 12. Pitfalls

1. **No terminal operation → nothing happens.** A pipeline ending in `map`/`peek` does nothing.
2. **Reusing a stream** → `IllegalStateException`. Create a new one (or use a `Supplier<Stream<T>>`).
3. **Side effects in lambdas** (`list.add`, `counter++`): break with parallel streams and hide intent. Use collectors.
4. **Logic in `peek`:** it's for debugging; it may not even run (see 5.1).
5. **Infinite streams without `limit`/`takeWhile`** hang forever.
6. **`sorted()` / `distinct()` on huge or infinite streams:** they must buffer everything.
7. **Calling `Optional.get()` blindly** on `findFirst`/`min`/`max`/`reduce`: use `orElse`, `orElseThrow`, `ifPresent`.
8. **Modifying the source while streaming** → `ConcurrentModificationException`.
9. **`toMap` with duplicate keys** → `IllegalStateException`; add a merge function.
10. **Subtraction comparators** (`a - b`) overflow; use `Integer::compare`.
11. **Checked exceptions inside lambdas** don't compile with standard functional interfaces; wrap them in an unchecked exception or handle inside the lambda.
12. **Streams aren't always faster** than a simple loop; choose them for clarity.

---

## 13. Cheat Sheet

| I want to… | Use |
| :--- | :--- |
| Keep some elements | `filter` |
| Transform each element | `map` |
| Flatten nested lists | `flatMap` |
| Remove duplicates / sort | `distinct` / `sorted` |
| First n / skip n | `limit` / `skip` |
| Stop at the first failing element | `takeWhile` |
| Collect to a list | `toList()` |
| Count / sum / average | `count()` / `mapToInt(...).sum()` / `.average()` |
| Fold to one value | `reduce` |
| Any / all / none match | `anyMatch` / `allMatch` / `noneMatch` |
| First matching element | `filter(...).findFirst()` |
| Join strings | `Collectors.joining` |
| Group by a key | `groupingBy` (+ `counting`, `mapping`, `averagingInt`) |
| Split true/false | `partitioningBy` |
| Build a map | `toMap(k, v, merge, LinkedHashMap::new)` |
| Number ranges | `IntStream.range` / `rangeClosed` |

---

## 14. Interview Questions

**Q1. What is a stream? How is it different from a collection?**
A collection stores elements in memory and can be modified and iterated many times. A stream stores nothing: it's a lazy, one-shot pipeline that computes results from a source without modifying it.

**Q2. What are intermediate and terminal operations?**
Intermediate operations (`filter`, `map`, `sorted`…) return a new stream and are lazy. Terminal operations (`collect`, `count`, `forEach`, `reduce`…) trigger execution, produce a result and close the stream. A pipeline has exactly one terminal operation.

**Q3. Why are streams called lazy, and why does it matter?**
Intermediate operations only describe work; nothing runs until a terminal operation. This allows loop fusion (one pass), short-circuiting (`findFirst` stops early) and working with infinite sources (`iterate` + `limit`).

**Q4. In what order are operations executed?**
Element by element through the whole chain, except stateful operations such as `sorted` and `distinct`, which buffer elements first.

**Q5. `map` vs `flatMap`?**
`map` turns each element into exactly one element. `flatMap` turns each element into a stream and concatenates them all into a single stream.

**Q6. Can you reuse a stream?**
No. After a terminal operation it is closed; another operation throws `IllegalStateException: stream has already been operated upon or closed`.

**Q7. `findFirst` vs `findAny`?**
`findFirst` returns the first element in encounter order. `findAny` may return any element; in parallel streams it's cheaper because threads don't need to coordinate.

**Q8. `Collectors.toList()` vs `Stream.toList()`?**
`Stream.toList()` (Java 16) returns an unmodifiable list. `Collectors.toList()` returns a mutable list (an `ArrayList` in practice, not guaranteed).

**Q9. What does `reduce` do? Why must the operation be associative?**
It folds elements into one value. With an identity it returns `T`; without one, `Optional<T>`. Parallel streams combine partial results in arbitrary groupings, so the operation must be associative and the identity truly neutral.

**Q10. `groupingBy` vs `partitioningBy`?**
`groupingBy` groups by any key into a `Map<K, …>`. `partitioningBy` splits by a predicate into exactly two groups, `Map<Boolean, …>`, with both keys always present.

**Q11. What happens with duplicate keys in `Collectors.toMap`?**
`IllegalStateException: Duplicate key …`. Pass a merge function `(a, b) -> …` as the third argument.

**Q12. How does a parallel stream work? When should you avoid it?**
A `Spliterator` splits the data and the chunks run on the common `ForkJoinPool`; results are combined. Avoid it for small data, I/O-bound work, shared mutable state, order-sensitive logic, and sources that split poorly (`LinkedList`, `iterate`).

**Q13. `forEach` vs `forEachOrdered`?**
Both are terminal. In a parallel stream `forEach` runs in any order; `forEachOrdered` respects encounter order (at some cost to parallelism).

**Q14. What is `peek` for?**
Debugging: it observes elements as they pass without changing them. Don't rely on it for logic; the stream may optimise it away (e.g. `count()` on a sized source).

**Q15. Why use `IntStream` instead of `Stream<Integer>`?**
No boxing (faster, less memory), plus `sum`, `average`, `max`, `summaryStatistics` and `range`.

**Q16. Stateless vs stateful operations?**
Stateless (`filter`, `map`, `peek`) handle each element independently. Stateful (`sorted`, `distinct`, `limit`/`skip` in ordered parallel streams) need knowledge of other elements and may buffer, which limits parallelism and needs memory.

**Q17. What are short-circuiting operations?**
Operations that can finish without processing all elements: `findFirst`, `findAny`, `anyMatch`, `allMatch`, `noneMatch`, `limit`, `takeWhile`. They make infinite streams usable.

**Q18. Can a stream modify its source collection?**
It mustn't. Modifying the source during the pipeline causes `ConcurrentModificationException` or undefined results. Produce a new collection instead.

**Q19. Why can't lambdas in a stream modify a local variable?**
Captured locals must be effectively final. Use `count()`, `reduce` or a collector instead of an external counter.

**Q20. Are streams faster than loops?**
Not necessarily. For simple work a loop is often as fast or faster. Streams win on readability and composability, and parallel streams can win on large CPU-heavy workloads.

---

## 15. Practice Problems (with Solutions)

```java
import java.util.Arrays;
import java.util.Comparator;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.function.Function;
import java.util.stream.Collectors;
import java.util.stream.IntStream;

public class StreamPractice {
    record Employee(String name, String dept, double salary) {}

    public static void main(String[] args) {
        List<Integer> nums = List.of(5, 3, 8, 3, 1, 8, 9, 2);

        // 1. Even numbers, squared
        System.out.println("1. " + nums.stream().filter(n -> n % 2 == 0).map(n -> n * n).toList());

        // 2. Second highest distinct number
        System.out.println("2. " + nums.stream().distinct().sorted(Comparator.reverseOrder()).skip(1).findFirst().orElse(-1));

        // 3. Duplicates
        System.out.println("3. " + nums.stream()
                .collect(Collectors.groupingBy(Function.identity(), LinkedHashMap::new, Collectors.counting()))
                .entrySet().stream().filter(e -> e.getValue() > 1).map(Map.Entry::getKey).toList());

        // 4. Character frequency (insertion order)
        System.out.println("4. " + "banana".chars().mapToObj(c -> (char) c)
                .collect(Collectors.groupingBy(Function.identity(), LinkedHashMap::new, Collectors.counting())));

        // 5. First non-repeated character
        Optional<Character> firstUnique = "swiss".chars().mapToObj(c -> (char) c)
                .collect(Collectors.groupingBy(Function.identity(), LinkedHashMap::new, Collectors.counting()))
                .entrySet().stream().filter(e -> e.getValue() == 1).map(Map.Entry::getKey).findFirst();
        System.out.println("5. " + firstUnique.orElse('-'));

        // 6. Reverse each word of a sentence
        System.out.println("6. " + Arrays.stream("java streams are fun".split(" "))
                .map(w -> new StringBuilder(w).reverse().toString()).collect(Collectors.joining(" ")));

        // 7. Longest word
        System.out.println("7. " + Arrays.stream("java streams are fun".split(" "))
                .max(Comparator.comparingInt(String::length)).orElse(""));

        // 8. Sum of digits / factorial / primes
        System.out.println("8. " + String.valueOf(98765).chars().map(Character::getNumericValue).sum()
                + " " + IntStream.rangeClosed(1, 5).reduce(1, (a, b) -> a * b)
                + " " + IntStream.rangeClosed(2, 30).filter(n -> IntStream.rangeClosed(2, (int) Math.sqrt(n)).noneMatch(d -> n % d == 0)).boxed().toList());

        List<Employee> emps = List.of(
                new Employee("Asha", "IT", 90_000), new Employee("Ravi", "HR", 50_000),
                new Employee("Zoya", "IT", 120_000), new Employee("Kabir", "HR", 65_000),
                new Employee("Meera", "Sales", 70_000));

        // 9. Highest-paid employee per department
        Map<String, String> topPerDept = emps.stream().collect(Collectors.groupingBy(Employee::dept,
                java.util.TreeMap::new,
                Collectors.collectingAndThen(Collectors.maxBy(Comparator.comparingDouble(Employee::salary)),
                        e -> e.get().name())));
        System.out.println("9. " + topPerDept);

        // 10. Average salary per department, and names of those earning above it overall
        double avg = emps.stream().mapToDouble(Employee::salary).average().orElse(0);
        System.out.println("10. avg=" + avg + " above=" + emps.stream()
                .filter(e -> e.salary() > avg).map(Employee::name).sorted().toList());

        // 11. Top 2 salaries, names joined
        System.out.println("11. " + emps.stream().sorted(Comparator.comparingDouble(Employee::salary).reversed())
                .limit(2).map(Employee::name).collect(Collectors.joining(" & ")));

        // 12. Flatten and dedupe skills
        List<List<String>> skills = List.of(List.of("java", "sql"), List.of("java", "aws"), List.of("go"));
        System.out.println("12. " + skills.stream().flatMap(List::stream).distinct().sorted().toList());
    }
}
```

**Output**
```text
1. [64, 64, 4]
2. 8
3. [3, 8]
4. {b=1, a=3, n=2}
5. w
6. avaj smaerts era nuf
7. streams
8. 35 120 [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
9. {HR=Kabir, IT=Zoya, Sales=Meera}
10. avg=79000.0 above=[Asha, Zoya]
11. Zoya & Asha
12. [aws, go, java, sql]
```
