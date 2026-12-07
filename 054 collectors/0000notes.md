# 🧺 `collect()` and Collectors: Complete Guide

> `stream.collect(collector)` is the terminal operation that turns a stream into a **List, Set, Map, String or statistics object**. The `Collectors` class gives you ready-made recipes. Combine them (e.g. `groupingBy` + a *downstream* collector) and you can answer most "group / count / summarize" interview questions in one pipeline.

All diagrams live in [`images/`](images/). Each one is an `.svg` (shown below) plus an editable `.excalidraw` source you can open at [excalidraw.com](https://excalidraw.com) or in the VS Code Excalidraw extension.

![collect overview](images/01_collect_overview.svg)

---

## 📑 Table of Contents
1. [Collectors Cheat Sheet](#-collectors-cheat-sheet)
2. [Essential Stream Collectors (Quick Reference and Examples)](#-essential-stream-collectors-quick-reference--examples)
   1. [To List](#1-to-list)
   2. [To Set](#2-to-set)
   3. [To Map (and Duplicate Key Pitfalls)](#3-to-map-and-duplicate-key-pitfalls)
   4. [Grouping](#4-grouping)
   5. [Grouping with Count](#5-grouping-with-count)
   6. [Grouping with Average](#6-grouping-with-average)
   7. [Partitioning (Boolean split)](#7-partitioning-boolean-split)
   8. [Joining Strings](#8-joining-strings)
   9. [Summarizing Statistics](#9-summarizing-statistics)
3. [Collectors.groupingBy() Master Guide](#-collectorsgroupingby-master-guide)
   - [Downstream Collectors Work Upstream Too](#downstream-collectors-work-upstream-too)
   - [groupingBy + mapping() vs groupingBy + toMap()](#groupingby--mapping-vs-groupingby--tomap)
   - [mapping() vs toMap() as Upstream (Standalone) Collectors](#mapping-vs-tomap-as-upstream-standalone-collectors)
4. [Top 10 Most Common Stream Interview Coding Problems](#-top-10-most-common-stream-interview-coding-problems-quick-reference)
5. [Collectors.partitioningBy() Master Reference and Deep-Dive](#-collectorspartitioningby-master-reference--deep-dive)

---

# 📋 Collectors Cheat Sheet

### Common Collectors
- **To List**: `Collectors.toList()`, `Collectors.toUnmodifiableList()`, or `.toList()` (Java 16+)
- **To Set**: `Collectors.toSet()`
- **To Map**: `Collectors.toMap(keyMapper, valueMapper)`
- **Grouping**: `Collectors.groupingBy(classifier)` → `Map<K, List<V>>`
- **Grouping with Count**: `Collectors.groupingBy(classifier, Collectors.counting())`
- **Grouping with Average**: `Collectors.groupingBy(classifier, Collectors.averagingInt(mapper))`
- **Partitioning (Boolean split)**: `Collectors.partitioningBy(predicate)` → `Map<Boolean, List<T>>`
- **Joining Strings**: `Collectors.joining(delimiter, prefix, suffix)`
- **Summarizing Statistics**: `Collectors.summarizingInt()` / `summarizingDouble()` (count, sum, min, average, max)

---

# 📌 Essential Stream Collectors (Quick Reference & Examples)

## 1. To List
`Collectors.toList()`, `Collectors.toUnmodifiableList()`, or `.toList()` (Java 16+)

![Three ways to get a List](images/02_tolist_variants.svg)

* **`Collectors.toList()`** (Java 8): Returns a mutable `List` (typically `ArrayList`).
* **`Collectors.toUnmodifiableList()`** (Java 10): Returns an immutable list; rejects `null` elements (throws `NullPointerException`).
* **`.toList()`** (Java 16+): Stream terminal method; returns an unmodifiable list, allows `null`s, and is cleaner & faster.

```java
List<String> names = List.of("Alice", "Bob", "Charlie");

// 1. Collectors.toList() — mutable List
List<String> list1 = names.stream()
    .filter(n -> n.length() > 3)
    .collect(Collectors.toList());
// Output: [Alice, Charlie] (mutable)

// 2. Collectors.toUnmodifiableList() — immutable List (Java 10+)
List<String> list2 = names.stream()
    .filter(n -> n.length() > 3)
    .collect(Collectors.toUnmodifiableList());
// Output: [Alice, Charlie] (cannot modify)

// 3. .toList() — terminal operation, unmodifiable (Java 16+)
List<String> list3 = names.stream()
    .filter(n -> n.length() > 3)
    .toList();
// Output: [Alice, Charlie]
```

> 📝 **Note:** the Javadoc of `Collectors.toList()` makes **no guarantee** about the type, mutability or thread-safety of the returned list (today it is an `ArrayList`). If you *need* a mutable list, use `Collectors.toCollection(ArrayList::new)`.

---

## 2. To Set
`Collectors.toSet()` collects elements into a `Set` (usually `HashSet`), automatically removing duplicates.

![toSet removes duplicates](images/03_toset_dedupe.svg)

```java
List<Integer> numbers = List.of(1, 2, 2, 3, 4, 4, 5);

Set<Integer> uniqueNumbers = numbers.stream()
    .collect(Collectors.toSet());

System.out.println(uniqueNumbers);
// Output: [1, 2, 3, 4, 5]
```

> 📝 **Note:** a `HashSet` has no guaranteed order (small `Integer`s just happen to print sorted). For insertion order use `Collectors.toCollection(LinkedHashSet::new)`, and for sorted order `Collectors.toCollection(TreeSet::new)`.

---

## 3. To Map (and Duplicate Key Pitfalls)
`Collectors.toMap(keyMapper, valueMapper)` converts stream elements into key-value pairs. Always provide a merge function when keys might duplicate.

![toMap duplicate keys](images/04_tomap_duplicate_keys.svg)

```java
List<String> words = List.of("apple", "banana", "cherry");

// Basic: word -> length
Map<String, Integer> wordLengthMap = words.stream()
    .collect(Collectors.toMap(
        w -> w,              // Key mapper
        String::length       // Value mapper
    ));
// Output: {apple=5, banana=6, cherry=6}

// With merge function to handle duplicate keys:
List<String> items = List.of("apple", "banana", "avocado");
Map<Character, String> safeMap = items.stream()
    .collect(Collectors.toMap(
        s -> s.charAt(0),
        s -> s,
        (existing, replacement) -> existing // On duplicate key 'a', keep existing ("apple")
    ));
// Output: {a=apple, b=banana}
```

### `toMap()`: Duplicate Key Pitfalls & Resolution

```java
List<String> words = List.of("apple", "banana", "avocado");

// ❌ Throws IllegalStateException: Duplicate key 'a'
// words.stream().collect(Collectors.toMap(w -> w.charAt(0), w -> w));

// ✅ Provide a Merge Function (resolve duplicates)
Map<Character, String> mapWithMerge = words.stream()
    .collect(Collectors.toMap(
        w -> w.charAt(0),
        w -> w,
        (existing, newVal) -> existing + ", " + newVal // {a=apple, avocado, b=banana}
    ));

// ✅ Maintain Insertion Order (with LinkedHashMap supplier)
Map<Character, String> orderedMap = words.stream()
    .collect(Collectors.toMap(
        w -> w.charAt(0),
        w -> w,
        (existing, newVal) -> existing,
        LinkedHashMap::new
    ));
```

| `toMap` overload | Duplicate key behaviour | Map type |
|---|---|---|
| `toMap(keyMapper, valueMapper)` | ❌ `IllegalStateException` | `HashMap` |
| `toMap(keyMapper, valueMapper, mergeFunction)` | ✅ `mergeFunction(existing, new)` decides | `HashMap` |
| `toMap(keyMapper, valueMapper, mergeFunction, mapFactory)` | ✅ merge | your choice (`LinkedHashMap::new`, `TreeMap::new`) |

> 📝 **Note:** `toMap` also throws a `NullPointerException` if a **value** is `null`, because it uses `HashMap.merge` internally. If values can be null, collect with `groupingBy` or a plain loop instead.

---

## 4. Grouping
`Collectors.groupingBy(classifier)` → `Map<K, List<V>>` groups stream elements by a classification function into a `Map` where values are `List<T>`.

![groupingBy flow](images/05_groupingby_flow.svg)

```java
List<String> words = List.of("ant", "bat", "cat", "apple", "banana");

// Group words by their length
Map<Integer, List<String>> groupedByLength = words.stream()
    .collect(Collectors.groupingBy(String::length));

System.out.println(groupedByLength);
// Output: {3=[ant, bat, cat], 5=[apple], 6=[banana]}
```

---

## 5. Grouping with Count
`Collectors.groupingBy(classifier, Collectors.counting())` combines grouping with the `counting()` downstream collector to count elements in each bucket.

```java
List<String> fruits = List.of("apple", "banana", "apple", "orange", "banana", "apple");

// Frequency count of each fruit
Map<String, Long> fruitCounts = fruits.stream()
    .collect(Collectors.groupingBy(
        fruit -> fruit,
        Collectors.counting()
    ));

System.out.println(fruitCounts);
// Output: {orange=1, banana=2, apple=3}
```

> 📝 **Note:** the printed order depends on `HashMap` hashing, not on input order. Pass `LinkedHashMap::new` or `TreeMap::new` as the map factory (section [groupingBy Master Guide](#-collectorsgroupingby-master-guide)) when order matters. `fruit -> fruit` can also be written `Function.identity()`.

---

## 6. Grouping with Average
`Collectors.groupingBy(classifier, Collectors.averagingInt(mapper))` calculates the average numeric value for each group.

```java
record Employee(String name, String department, int salary) {}

List<Employee> employees = List.of(
    new Employee("Alice", "IT", 90000),
    new Employee("Bob", "IT", 70000),
    new Employee("Charlie", "HR", 60000),
    new Employee("David", "HR", 50000)
);

// Average salary per department
Map<String, Double> avgSalaryByDept = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::department,
        Collectors.averagingInt(Employee::salary)
    ));

System.out.println(avgSalaryByDept);
// Output: {IT=80000.0, HR=55000.0}
```

> `averagingInt` always returns a `Double`, even though the input is `int`.

---

## 7. Partitioning (Boolean split)
`Collectors.partitioningBy(predicate)` → `Map<Boolean, List<T>>` splits elements into exactly two groups based on a `Predicate`: `true` and `false`.
> 💡 Unlike `groupingBy`, `partitioningBy` **always** contains both `true` and `false` keys, even if one partition has 0 elements.

```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6, 7, 8);

// Partition numbers into even and odd
Map<Boolean, List<Integer>> evenOddMap = numbers.stream()
    .collect(Collectors.partitioningBy(n -> n % 2 == 0));

System.out.println("Even: " + evenOddMap.get(true));  // [2, 4, 6, 8]
System.out.println("Odd:  " + evenOddMap.get(false)); // [1, 3, 5, 7]
```

➡️ Full deep-dive: [partitioningBy Master Reference](#-collectorspartitioningby-master-reference--deep-dive).

---

## 8. Joining Strings
`Collectors.joining(delimiter, prefix, suffix)` concatenates stream elements into a single formatted `String`.

```java
List<String> frameworks = List.of("Spring", "Hibernate", "Kafka", "Docker");

// 1. Delimiter, prefix, and suffix
String formatted = frameworks.stream()
    .collect(Collectors.joining(", ", "[", "]"));
System.out.println(formatted);
// Output: [Spring, Hibernate, Kafka, Docker]

// 2. Delimiter only
String arrowJoined = frameworks.stream()
    .collect(Collectors.joining(" -> "));
System.out.println(arrowJoined);
// Output: Spring -> Hibernate -> Kafka -> Docker
```

| Overload | Example result |
|---|---|
| `joining()` | `SpringHibernateKafkaDocker` |
| `joining(", ")` | `Spring, Hibernate, Kafka, Docker` |
| `joining(", ", "[", "]")` | `[Spring, Hibernate, Kafka, Docker]` |

> `joining` only accepts `CharSequence` elements. For other types, `map(String::valueOf)` first. It uses a `StringBuilder` internally, so it's efficient.

---

## 9. Summarizing Statistics
`Collectors.summarizingInt()` / `summarizingDouble()` calculates all five core statistics (`count`, `sum`, `min`, `average`, `max`) in a single pass.

```java
List<Integer> scores = List.of(75, 90, 82, 95, 68);

IntSummaryStatistics stats = scores.stream()
    .collect(Collectors.summarizingInt(n -> n));

System.out.println("Count:   " + stats.getCount());   // 5
System.out.println("Sum:     " + stats.getSum());     // 410
System.out.println("Min:     " + stats.getMin());     // 68
System.out.println("Average: " + stats.getAverage()); // 82.0
System.out.println("Max:     " + stats.getMax());     // 95
```

> For an empty stream: `count = 0`, `sum = 0`, `average = 0.0`, `min = Integer.MAX_VALUE`, `max = Integer.MIN_VALUE`. Check `getCount()` before trusting `min` or `max`.

---

# 📌 `Collectors.groupingBy()` Master Guide

`Collectors.groupingBy()` organizes stream elements into a `Map<K, V>` based on a **classifier function**, with optional **downstream reduction** and **custom map factories**.

### 🔹 3 Overloads of `groupingBy()`

![groupingBy overloads](images/06_groupingby_overloads.svg)

1. **`groupingBy(classifier)`** → `Map<K, List<T>>`
   ```java
   Map<String, List<Employee>> byDept = employees.stream()
       .collect(Collectors.groupingBy(Employee::getDepartment));
   ```

2. **`groupingBy(classifier, downstream)`** → `Map<K, D>`
   ```java
   Map<String, Long> countByDept = employees.stream()
       .collect(Collectors.groupingBy(Employee::getDepartment, Collectors.counting()));
   ```

3. **`groupingBy(classifier, mapFactory, downstream)`** → `M<K, D>`
   ```java
   Map<String, Set<String>> sortedDeptSkills = employees.stream()
       .collect(Collectors.groupingBy(
           Employee::getDepartment,
           TreeMap::new, // Sorted keys Map
           Collectors.flatMapping(e -> e.getSkills().stream(), Collectors.toSet())
       ));
   ```

> 📝 **Note:** `flatMapping` (used above) and `filtering` were added in **Java 9**. The classifier must not return `null`, or you get `NullPointerException: element cannot be mapped to a null key`. A key with no elements is **absent** from the map (`map.get(k)` returns `null`).

### 📊 Common Downstream Collectors Playbook

![Downstream collectors on sample data](images/07_downstream_playbook.svg)

| Downstream Collector | Description | Example Inside `groupingBy` | Resulting Type |
|---|---|---|---|
| `toList()` *(default)* | Collects items into a List | `groupingBy(Employee::dept, toList())` | `Map<String, List<Employee>>` |
| `toSet()` | Collects items into a Set | `groupingBy(Employee::dept, toSet())` | `Map<String, Set<Employee>>` |
| `counting()` | Counts elements per group | `groupingBy(Employee::dept, counting())` | `Map<String, Long>` |
| `summingDouble()` | Sums numeric field | `groupingBy(Employee::dept, summingDouble(Employee::salary))` | `Map<String, Double>` |
| `averagingDouble()` | Averages numeric field | `groupingBy(Employee::dept, averagingDouble(Employee::salary))` | `Map<String, Double>` |
| `minBy(Comparator)` | Finds minimum element | `groupingBy(Employee::dept, minBy(comparing(Employee::salary)))` | `Map<String, Optional<Employee>>` |
| `maxBy(Comparator)` | Finds highest element | `groupingBy(Employee::dept, maxBy(comparing(Employee::salary)))` | `Map<String, Optional<Employee>>` |
| `summarizingInt()` | Computes count, sum, min, avg, max (`int`) | `groupingBy(Employee::dept, summarizingInt(Employee::age))` | `Map<String, IntSummaryStatistics>` |
| `summarizingDouble()` | Computes count, sum, min, avg, max (`double`) | `groupingBy(Employee::dept, summarizingDouble(Employee::salary))` | `Map<String, DoubleSummaryStatistics>` |
| `mapping()` | Transforms items before collecting | `groupingBy(Employee::dept, mapping(Employee::name, toList()))` | `Map<String, List<String>>` |
| `teeing()` *(Java 12+)* | Combines two downstream collectors | `groupingBy(Employee::dept, teeing(counting(), toList(), DeptSummary::new))` | `Map<String, DeptSummary>` |

#### 🧱 Sample Dataset

```java
public record Employee(String name, String dept, double salary, int age) {}

List<Employee> employees = List.of(
    new Employee("Alice",   "IT",    90000.0, 30),
    new Employee("Bob",     "IT",    80000.0, 25),
    new Employee("Charlie", "HR",    60000.0, 35),
    new Employee("Diana",   "HR",    70000.0, 28),
    new Employee("Evan",    "Sales", 75000.0, 32)
);
```

#### 💻 Applied Examples with Output

```java
// 1. toList() (default) -> Map<String, List<Employee>>
Map<String, List<Employee>> byDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept, Collectors.toList()));
// Output:
// {
//   HR=[Employee[name=Charlie, ...], Employee[name=Diana, ...]],
//   IT=[Employee[name=Alice, ...], Employee[name=Bob, ...]],
//   Sales=[Employee[name=Evan, ...]]
// }

// 2. toSet() -> Map<String, Set<Employee>>
Map<String, Set<Employee>> byDeptSet = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept, Collectors.toSet()));

// 3. counting() -> Map<String, Long>
Map<String, Long> countByDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept, Collectors.counting()));
// Output: {HR=2, IT=2, Sales=1}

// 4. summingDouble() -> Map<String, Double>
Map<String, Double> totalSalaryByDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept, Collectors.summingDouble(Employee::salary)));
// Output: {HR=130000.0, IT=170000.0, Sales=75000.0}

// 5. averagingDouble() -> Map<String, Double>
Map<String, Double> avgSalaryByDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept, Collectors.averagingDouble(Employee::salary)));
// Output: {HR=65000.0, IT=85000.0, Sales=75000.0}

// 6. minBy() -> Map<String, Optional<Employee>>
Map<String, Optional<Employee>> lowestPaidByDept = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::dept,
        Collectors.minBy(Comparator.comparingDouble(Employee::salary))
    ));
// Output: {HR=Optional[Charlie (60000.0)], IT=Optional[Bob (80000.0)], Sales=Optional[Evan (75000.0)]}

// 7. maxBy() -> Map<String, Optional<Employee>>
Map<String, Optional<Employee>> highestPaidByDept = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::dept,
        Collectors.maxBy(Comparator.comparingDouble(Employee::salary))
    ));
// Output: {HR=Optional[Diana (70000.0)], IT=Optional[Alice (90000.0)], Sales=Optional[Evan (75000.0)]}

// 8. summarizingInt() -> Map<String, IntSummaryStatistics>
Map<String, IntSummaryStatistics> ageStatsByDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept, Collectors.summarizingInt(Employee::age)));
// Output:
// {
//   HR=IntSummaryStatistics{count=2, sum=63, min=28, average=31.500000, max=35},
//   IT=IntSummaryStatistics{count=2, sum=55, min=25, average=27.500000, max=30},
//   Sales=IntSummaryStatistics{count=1, sum=32, min=32, average=32.000000, max=32}
// }

// 9. summarizingDouble() -> Map<String, DoubleSummaryStatistics>
Map<String, DoubleSummaryStatistics> salaryStatsByDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept, Collectors.summarizingDouble(Employee::salary)));
// Output:
// {
//   HR=DoubleSummaryStatistics{count=2, sum=130000.000000, min=60000.000000, average=65000.000000, max=70000.000000},
//   IT=DoubleSummaryStatistics{count=2, sum=170000.000000, min=80000.000000, average=85000.000000, max=90000.000000},
//   Sales=DoubleSummaryStatistics{count=1, sum=75000.000000, min=75000.000000, average=75000.000000, max=75000.000000}
// }

// 10. mapping() -> Map<String, List<String>>
Map<String, List<String>> namesByDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept, Collectors.mapping(Employee::name, Collectors.toList())));
// Output: {HR=[Charlie, Diana], IT=[Alice, Bob], Sales=[Evan]}

// 11. teeing() (Java 12+) -> Map<String, DeptSummary>
record DeptSummary(long count, List<String> employeeNames) {}

Map<String, DeptSummary> deptSummary = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::dept,
        Collectors.teeing(
            Collectors.counting(),
            Collectors.mapping(Employee::name, Collectors.toList()),
            DeptSummary::new
        )
    ));
// Output:
// {
//   HR=DeptSummary[count=2, employeeNames=[Charlie, Diana]],
//   IT=DeptSummary[count=2, employeeNames=[Alice, Bob]],
//   Sales=DeptSummary[count=1, employeeNames=[Evan]]
// }
```

#### How `teeing()` works

![teeing collector](images/08_teeing_collector.svg)

`teeing(downstream1, downstream2, merger)` sends **every element to both** downstream collectors in a single pass. The `merger` function then combines the two results (here `count` and `names`) into one object (`DeptSummary::new`).

---

---

## Downstream Collectors Work Upstream Too

`counting()`, `mapping()`, `summingDouble()`, `maxBy()`, `joining()`, `toMap()`... none of these are special "downstream methods". They are **ordinary `Collector` objects**. A `Collector` is just a **recipe** for folding many elements into one result. You can use the same recipe in two places:

| Position | Code shape | The recipe runs on… | Result |
|---|---|---|---|
| **Upstream** (standalone, top-level) | `stream.collect(X)` | the **whole stream**, once | one value |
| **Downstream** (inside another collector) | `stream.collect(groupingBy(key, X))` | **each bucket**, once per key | `Map<K, result of X>` |

![One collector, upstream vs downstream](images/13_collector_upstream_vs_downstream.svg)

```java
// Same recipe: Collectors.counting()
long total = employees.stream()
    .collect(Collectors.counting());                              // UPSTREAM   -> 5

Map<String, Long> perDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept,
                                   Collectors.counting()));       // DOWNSTREAM -> {HR=2, IT=2, Sales=1}
```

`groupingBy` itself only decides **which bucket** an element goes to. It then hands each bucket to the downstream recipe. Any recipe you can run on a whole stream, you can also run per bucket.

### Every downstream collector, both ways (sample `employees` dataset)

![Upstream vs downstream catalog](images/14_upstream_downstream_catalog.svg)

```java
// 1. counting()
employees.stream().collect(counting());                                        // 5
employees.stream().collect(groupingBy(Employee::dept, counting()));            // {HR=2, IT=2, Sales=1}

// 2. summingDouble()
employees.stream().collect(summingDouble(Employee::salary));                   // 375000.0
employees.stream().collect(groupingBy(Employee::dept,
        summingDouble(Employee::salary)));                                     // {HR=130000.0, IT=170000.0, Sales=75000.0}

// 3. averagingDouble()
employees.stream().collect(averagingDouble(Employee::salary));                 // 75000.0
employees.stream().collect(groupingBy(Employee::dept,
        averagingDouble(Employee::salary)));                                   // {HR=65000.0, IT=85000.0, Sales=75000.0}

// 4. maxBy()
employees.stream().collect(maxBy(comparingDouble(Employee::salary)));          // Optional[Alice]
employees.stream().collect(groupingBy(Employee::dept,
        maxBy(comparingDouble(Employee::salary))));                            // {HR=Optional[Diana], IT=Optional[Alice], Sales=Optional[Evan]}

// 5. mapping()
employees.stream().collect(mapping(Employee::name, toList()));                 // [Alice, Bob, Charlie, Diana, Evan]
employees.stream().collect(groupingBy(Employee::dept,
        mapping(Employee::name, toList())));                                   // {HR=[Charlie, Diana], IT=[Alice, Bob], Sales=[Evan]}

// 6. filtering() (Java 9)
employees.stream().collect(filtering(e -> e.salary() > 72000,
        mapping(Employee::name, toList())));                                   // [Alice, Bob, Evan]
employees.stream().collect(groupingBy(Employee::dept,
        filtering(e -> e.salary() > 72000, mapping(Employee::name, toList())))); // {HR=[], IT=[Alice, Bob], Sales=[Evan]}

// 7. joining() (via mapping, because joining needs Strings)
employees.stream().collect(mapping(Employee::name, joining(", ")));            // "Alice, Bob, Charlie, Diana, Evan"
employees.stream().collect(groupingBy(Employee::dept,
        mapping(Employee::name, joining(", "))));                              // {HR=Charlie, Diana, IT=Alice, Bob, Sales=Evan}

// 8. summarizingInt()
employees.stream().collect(summarizingInt(Employee::age));
// IntSummaryStatistics{count=5, sum=150, min=25, average=30.000000, max=35}
employees.stream().collect(groupingBy(Employee::dept, summarizingInt(Employee::age)));
// {HR=IntSummaryStatistics{count=2, ...}, IT=..., Sales=...}

// 9. toMap() is a collector too
employees.stream().collect(toMap(Employee::name, Employee::salary));
// {Alice=90000.0, Bob=80000.0, Charlie=60000.0, Diana=70000.0, Evan=75000.0}
employees.stream().collect(groupingBy(Employee::dept, toMap(Employee::name, Employee::salary)));
// {HR={Charlie=60000.0, Diana=70000.0}, IT={Alice=90000.0, Bob=80000.0}, Sales={Evan=75000.0}}

// 10. teeing() (Java 12)
employees.stream().collect(teeing(counting(), averagingDouble(Employee::salary),
        (n, avg) -> n + " employees, avg " + avg));                            // "5 employees, avg 75000.0"
employees.stream().collect(groupingBy(Employee::dept, teeing(counting(),
        averagingDouble(Employee::salary), (n, avg) -> n + " employees, avg " + avg)));
// {HR=2 employees, avg 65000.0, IT=2 employees, avg 85000.0, Sales=1 employees, avg 75000.0}
```
*(Static imports from `java.util.stream.Collectors.*` and `java.util.Comparator.comparingDouble` are assumed. HashMap key order may vary.)*

### Upstream versions vs `Stream` shortcuts
Upstream, most of these have a simpler `Stream` method that does the same thing:

| Upstream collector | Simpler `Stream` equivalent |
|---|---|
| `collect(counting())` | `.count()` |
| `collect(summingDouble(f))` | `.mapToDouble(f).sum()` |
| `collect(averagingDouble(f))` | `.mapToDouble(f).average()` (returns `OptionalDouble`) |
| `collect(maxBy(cmp))` | `.max(cmp)` |
| `collect(mapping(f, toList()))` | `.map(f).toList()` |
| `collect(filtering(p, toList()))` | `.filter(p).toList()` |

**So why do the collector versions exist?** A `groupingBy` bucket is not a `Stream`, so you can't call `.map()` or `.count()` on it. The **only** way to say "map / filter / count *inside each group*" is to pass a collector. Upstream use still matters when:
- you combine two results in **one pass** with `teeing(...)`, or
- you pass the recipe around as a **parameter**:

```java
static <T> Map<String, T> perDept(List<Employee> emps, Collector<Employee, ?, T> recipe) {
    return emps.stream().collect(Collectors.groupingBy(Employee::dept, recipe));
}

perDept(employees, Collectors.counting());                          // {HR=2, IT=2, Sales=1}
perDept(employees, Collectors.mapping(Employee::name, toList()));   // {HR=[Charlie, Diana], ...}
perDept(employees, Collectors.averagingDouble(Employee::salary));   // {HR=65000.0, ...}
```

---

## groupingBy + mapping() vs groupingBy + toMap()

**Question:** *Inside `groupingBy`, why use `mapping(...)` as the downstream rather than `toMap(...)`?*

Both are legal downstream collectors, but they build **completely different shapes**:

![mapping vs toMap as downstream](images/15_mapping_vs_tomap_downstream.svg)

```java
// mapping(): each bucket becomes a COLLECTION of extracted values
Map<String, List<String>> namesByDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept,
             Collectors.mapping(Employee::name, Collectors.toList())));
// {HR=[Charlie, Diana], IT=[Alice, Bob], Sales=[Evan]}

// toMap(): each bucket becomes ANOTHER MAP (key -> value) = a nested lookup table
Map<String, Map<String, Double>> salaryByNameByDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept,
             Collectors.toMap(Employee::name, Employee::salary)));
// {HR={Charlie=60000.0, Diana=70000.0}, IT={Alice=90000.0, Bob=80000.0}, Sales={Evan=75000.0}}
```

### What `mapping()` actually is
`Collectors.mapping(fn, downstream)` is **not** "make a map". It is the **collector version of `Stream.map()`**: *apply `fn` to each element of the bucket, then pass the result to another collector* (`toList()`, `toSet()`, `joining()`, `counting()`...). It needs **one** function, the value to keep.

### What `toMap()` actually is
`Collectors.toMap(keyFn, valueFn)` turns every element into a **key-value pair**, and expects **one element per key**. Inside `groupingBy`, it builds a **separate `HashMap` for every bucket**. It needs **two** functions, so you must invent a second key even if you only wanted the values.

### Side-by-side

| | `groupingBy(dept, mapping(name, toList()))` | `groupingBy(dept, toMap(name, salary))` |
|---|---|---|
| Result | `Map<String, List<String>>` | `Map<String, Map<String, Double>>` |
| Each bucket becomes | a **list of values** | a **map** (lookup table) |
| Functions needed | 1 (value) | 2 (key **and** value) |
| Duplicates inside a bucket | fine: `IT=[Alice, Bob, Alice]` | two "Alice" in IT → **`IllegalStateException: Duplicate key Alice`** |
| `null` values | allowed by `toList()` | **`NullPointerException`** (`toMap` uses `HashMap.merge`) |
| Order of values | encounter order kept | `HashMap`: no order |
| Cost per bucket | one `ArrayList` | one `HashMap` (hashing, more memory) |
| Read it back | `namesByDept.get("IT")` → `[Alice, Bob]` | `salaryByNameByDept.get("IT").get("Alice")` → `90000.0` |

```java
// The duplicate trap: a second "Alice" joins IT
// mapping:  IT=[Alice, Bob, Alice]                                 ✅ works
// toMap:    IllegalStateException: Duplicate key Alice (attempted merging values 90000.0 and 95000.0)  ❌
// toMap needs a merge function to survive: toMap(Employee::name, Employee::salary, Double::max)
```

### Rule of thumb
- You want **the values of each group** (names, ids, salaries, distinct skills, a joined string) → **`groupingBy + mapping()`** (with `toList()`, `toSet()`, `joining()`...).
- You want to **look things up by a second key inside each group** (dept → name → salary) and that second key is unique within the group → **`groupingBy + toMap()`**.

---

## mapping() vs toMap() as Upstream (Standalone) Collectors

Used directly in `collect(...)`, with no `groupingBy` around them:

![mapping vs toMap upstream](images/16_mapping_vs_tomap_upstream.svg)

```java
// mapping() upstream: a flat collection of values, no keys
List<String> names = employees.stream()
    .collect(Collectors.mapping(Employee::name, Collectors.toList()));
// [Alice, Bob, Charlie, Diana, Evan]     (same as employees.stream().map(Employee::name).toList())

// toMap() upstream: a lookup index, ONE entry per element
Map<String, Double> salaryByName = employees.stream()
    .collect(Collectors.toMap(Employee::name, Employee::salary));
// {Alice=90000.0, Bob=80000.0, Charlie=60000.0, Diana=70000.0, Evan=75000.0}

// toMap() with a NON-unique key blows up
employees.stream().collect(Collectors.toMap(Employee::dept, Employee::name));
// IllegalStateException: Duplicate key IT (attempted merging values Alice and Bob)

// ...you could force it with a merge function, but that's just groupingBy + joining in disguise:
employees.stream().collect(Collectors.toMap(Employee::dept, Employee::name, (a, b) -> a + ", " + b));
// {HR=Charlie, Diana, IT=Alice, Bob, Sales=Evan}
```

| | `mapping()` upstream | `toMap()` upstream |
|---|---|---|
| Result | `List` / `Set` / `String` / count (whatever its downstream builds) | `Map<K, V>` |
| Keys | none, just values | one entry per element |
| Duplicate keys | not applicable | `IllegalStateException` unless you give a merge function |
| `null` values | allowed (`toList`) | `NullPointerException` |
| Real-world use | rare upstream (prefer `Stream.map`); **its real job is being a downstream** | very common: `id → entity` indexes, lookup tables |

### Which collector? One value per key vs many values per key

![Which collector to choose](images/17_which_collector_decision.svg)

| You want each key to map to… | Use | Result |
|---|---|---|
| exactly **one** element (key is unique: id, email) | `toMap(key, value)` | `Map<K, V>` |
| **one winner / combined value** (max salary, latest row, sum) | `toMap(key, v, merge)`, or `groupingBy` + `maxBy` / `summing...` | `Map<K, V>` |
| **many** values (a collection) | `groupingBy(key, mapping(v, toList()))` | `Map<K, List<V>>` |
| a **lookup table** per key | `groupingBy(key, toMap(k2, v))` | `Map<K, Map<K2, V>>` |

**Equivalences worth knowing for interviews:**
```java
// counting per key
groupingBy(Employee::dept, counting())
    == toMap(Employee::dept, e -> 1L, Long::sum)                     // {HR=2, IT=2, Sales=1}

// list of values per key: groupingBy + mapping is the clean version
groupingBy(Employee::dept, mapping(Employee::name, toList()))
   ~= toMap(Employee::dept,
            e -> new ArrayList<>(List.of(e.name())),
            (a, b) -> { a.addAll(b); return a; })                    // verbose, mutable lists, one list per element

// one winner per key: toMap avoids the Optional wrapper
groupingBy(Employee::dept, maxBy(comparingDouble(Employee::salary)))  // Map<String, Optional<Employee>>
toMap(Employee::dept, Function.identity(),
      BinaryOperator.maxBy(comparingDouble(Employee::salary)))       // Map<String, Employee>  {HR=Diana, IT=Alice, Sales=Evan}
```

> **One-line summary:** `toMap` = *one element → one entry* (collisions are an error you must resolve). `groupingBy` = *many elements per key are expected*, and its downstream collector (`mapping`, `counting`, `toMap`, ...) decides what each bucket becomes.


# 📌 Top 10 Most Common Stream Interview Coding Problems (Quick Reference)

![Second highest salary pipeline](images/12_second_highest_salary.svg)

```java
// 1. Find 2nd Highest Salary
Optional<Integer> secondHighest = employees.stream()
    .map(Employee::getSalary)
    .distinct()
    .sorted(Comparator.reverseOrder())
    .skip(1)
    .findFirst();

// 2. Count Frequency of Characters in a String
Map<Character, Long> charFreq = "hello world".chars()
    .mapToObj(c -> (char) c)
    .collect(Collectors.groupingBy(c -> c, Collectors.counting()));

// 3. Find Duplicate Elements in a List
Set<Integer> seen = new HashSet<>();
List<Integer> duplicates = List.of(1, 2, 3, 2, 4, 3, 5).stream()
    .filter(n -> !seen.add(n))
    .distinct()
    .collect(Collectors.toList()); // [2, 3]

// 4. Group Employees by Department and Find Max Salary in Each
Map<String, Optional<Employee>> maxByDept = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.maxBy(Comparator.comparing(Employee::getSalary))
    ));

// 5. Flatten List of Lists and Return Distinct Sorted Numbers
List<Integer> flatSorted = List.of(List.of(3, 1, 2), List.of(5, 4, 2)).stream()
    .flatMap(Collection::stream)
    .distinct()
    .sorted()
    .collect(Collectors.toList()); // [1, 2, 3, 4, 5]

// 6. Partition List into Chunks of Size N
int chunkSize = 3;
List<Integer> list = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9);
List<List<Integer>> chunks = IntStream.range(0, (list.size() + chunkSize - 1) / chunkSize)
    .mapToObj(i -> list.subList(i * chunkSize, Math.min((i + 1) * chunkSize, list.size())))
    .collect(Collectors.toList());

// 7. Check if All Numbers are Even
boolean allEven = numbers.stream().allMatch(n -> n % 2 == 0);

// 8. Convert List<String> to Map<String, Integer> (word -> length)
Map<String, Integer> wordLengthMap = List.of("java", "stream", "api").stream()
    .collect(Collectors.toMap(s -> s, String::length));

// 9. Sum of All Salaries in "IT" Department
double itSalarySum = employees.stream()
    .filter(e -> "IT".equals(e.getDepartment()))
    .mapToDouble(Employee::getSalary)
    .sum();

// 10. Sort a Map by Value
Map<String, Integer> sortedByValue = scores.entrySet().stream()
    .sorted(Map.Entry.comparingByValue(Comparator.reverseOrder()))
    .collect(Collectors.toMap(
        Map.Entry::getKey,
        Map.Entry::getValue,
        (oldVal, newVal) -> oldVal,
        LinkedHashMap::new
    ));
```

> 📝 **Notes on the problems above**
> * **#1:** `distinct()` matters. Without it, two employees on the top salary would make the top salary also the "second highest".
> * **#3:** the lambda mutates an external `HashSet`, so it is **not safe for parallel streams**. A side-effect-free alternative: `groupingBy(Function.identity(), counting())`, then keep the entries with `count > 1`.
> * **#6:** `subList` returns **views** of the original list. Copy them (`new ArrayList<>(...)`) if the source can change. Java 24's `Gatherers.windowFixed(3)` does the same job directly.
> * **#10:** `LinkedHashMap::new` is essential. A plain `HashMap` would lose the sorted order.

---

# 🧠 `Collectors.partitioningBy()` Master Reference & Deep-Dive

> `Collectors.partitioningBy()` is a specialized, high-performance variant of grouping that classifies stream elements into a binary split based on a `Predicate<T>`. The resulting structure is always a `Map<Boolean, D>` containing exactly two keys: `true` and `false`.

![partitioningBy vs filter](images/09_partitioningby_vs_filter.svg)

### 💡 Why `partitioningBy()` Exists (vs `groupingBy` & `filter`)
1. **Single-Pass Efficiency**: If you need to separate elements into two groups (e.g. passing vs failing students), running two `filter()` passes traverses the collection twice (O(2N)). `partitioningBy()` splits them in a **single pass** (O(N)).
2. **Dedicated Two-Slot Map Implementation**: Unlike `groupingBy()`, which constructs a general-purpose `HashMap`, `partitioningBy()` uses an internal lightweight class named `java.util.stream.Collectors.Partition<T>` that implements `Map<Boolean, D>`. It holds only two fields (`forTrue` and `forFalse`), making it significantly faster with minimal memory footprint.

---

## 📌 The 2 Overloads of `Collectors.partitioningBy()`

Notice that `partitioningBy()` only has **two** overloads, whereas `groupingBy()` has three:

```java
// Overload 1: 1 Parameter (Predicate only)
Collector<T, ?, Map<Boolean, List<T>>>
partitioningBy(Predicate<? super T> predicate)

// Overload 2: 2 Parameters (Predicate + Downstream Collector)
Collector<T, ?, Map<Boolean, D>>
partitioningBy(Predicate<? super T> predicate,
               Collector<? super T, A, D> downstream)
```

> ❓ **Why is there NO 3rd overload with a `mapFactory`?**
> Because the keys of a partitioned map are strictly `Boolean` (`true` and `false`). Concepts like sorted keys (`TreeMap`) or custom hash sizes make no sense for two fixed boolean states. The JDK hardcodes an optimized 2-element `Partition` map.

---

### 1️⃣ Overload 1: `partitioningBy(predicate)`
- **Parameters**:
  - `predicate`: A `Predicate<? super T>` returning `true` or `false` for each element.
- **Default Downstream**: `Collectors.toList()`.
- **Return Type**: `Map<Boolean, List<T>>`.

```java
// Partition numbers into even and odd
List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

Map<Boolean, List<Integer>> evenOddMap = numbers.stream()
    .collect(Collectors.partitioningBy(n -> n % 2 == 0));

System.out.println("Evens: " + evenOddMap.get(true));  // [2, 4, 6, 8, 10]
System.out.println("Odds:  " + evenOddMap.get(false)); // [1, 3, 5, 7, 9]
```

---

### 2️⃣ Overload 2: `partitioningBy(predicate, downstream)`
- **Parameters**:
  - `predicate`: A `Predicate<? super T>`.
  - `downstream`: A `Collector` that processes elements accumulated into `true` and `false` partitions.
- **Return Type**: `Map<Boolean, D>`.

```java
// Count how many employees earn > 60000 vs <= 60000
Map<Boolean, Long> salaryHeadCount = employees.stream()
    .collect(Collectors.partitioningBy(
        e -> e.getSalary() > 60000,
        Collectors.counting() // Downstream reduction
    ));

System.out.println("High Earners Count: " + salaryHeadCount.get(true));
System.out.println("Standard Earners:   " + salaryHeadCount.get(false));
```

---

## 🔑 The #1 Interview Rule: Empty Partitions NEVER Return Null

![Empty partitions are never null](images/10_partition_always_two_keys.svg)

In `groupingBy()`, if no elements match a key, that key is **absent** from the Map:
```java
// groupingBy with empty match:
map.get("NonExistentDept"); // Returns null!
```

In `partitioningBy()`, **both `true` and `false` keys are ALWAYS present in the map**, even if one partition has 0 elements:
```java
List<Integer> evensOnly = List.of(2, 4, 6, 8);

Map<Boolean, List<Integer>> partitioned = evensOnly.stream()
    .collect(Collectors.partitioningBy(n -> n % 2 == 0));

System.out.println(partitioned.get(true));  // [2, 4, 6, 8]
System.out.println(partitioned.get(false)); // []  (Empty List, NEVER null!)
```

> ⚠️ **Interview Trap**: Never write `if (map.containsKey(true))`. It is **always** `true`. Instead, write `if (!map.get(true).isEmpty())`.

---

## 🧩 Complete Downstream Collectors Playbook for `partitioningBy`

| # | Downstream | Result type |
|---|---|---|
| 1 | `counting()` | `Map<Boolean, Long>` |
| 2 | `mapping(fn, toList())` | `Map<Boolean, List<R>>` |
| 3 | `toSet()` / `flatMapping(..., toSet())` | `Map<Boolean, Set<T>>` |
| 4 | `averagingDouble()` / `summingDouble()` | `Map<Boolean, Double>` |
| 5 | `collectingAndThen(maxBy(...), opt -> opt.orElse(null))` | `Map<Boolean, Optional<T>>` or `Map<Boolean, T>` |
| 6 | `mapping(fn, joining(...))` | `Map<Boolean, String>` |
| 7 | `summarizingDouble()` | `Map<Boolean, DoubleSummaryStatistics>` |

### 1. Count Elements: `Collectors.counting()`
* **Result Type**: `Map<Boolean, Long>`
```java
// Count passing (grade >= 50) vs failing students
Map<Boolean, Long> passFailCounts = students.stream()
    .collect(Collectors.partitioningBy(
        s -> s.getScore() >= 50,
        Collectors.counting()
    ));
```

### 2. Extract Specific Field: `Collectors.mapping()`
* **Result Type**: `Map<Boolean, List<R>>`
```java
// Partition into adult vs minor names only
Map<Boolean, List<String>> namesByAge = employees.stream()
    .collect(Collectors.partitioningBy(
        e -> e.getAge() >= 18,
        Collectors.mapping(Employee::getName, Collectors.toList())
    ));
```

### 3. Deduplicate Partition Elements: `Collectors.toSet()`
* **Result Type**: `Map<Boolean, Set<T>>`
```java
// Partition unique skills into senior vs junior employees
Map<Boolean, Set<String>> skillsByExperience = employees.stream()
    .collect(Collectors.partitioningBy(
        e -> e.getAge() > 30,
        Collectors.flatMapping(e -> e.getSkills().stream(), Collectors.toSet())
    ));
```

### 4. Average and Sum per Partition: `averagingDouble()` / `summingDouble()`
* **Result Type**: `Map<Boolean, Double>`
```java
// Average salary of male vs female employees
Map<Boolean, Double> avgSalaryByGender = employees.stream()
    .collect(Collectors.partitioningBy(
        e -> "Male".equalsIgnoreCase(e.getGender()),
        Collectors.averagingDouble(Employee::getSalary)
    ));

System.out.println("Male Avg Salary:   " + avgSalaryByGender.get(true));
System.out.println("Female Avg Salary: " + avgSalaryByGender.get(false));
```

### 5. Extremes (Max/Min) per Partition: `collectingAndThen(maxBy(...), opt -> opt.orElse(null))`
* **Result Type**: `Map<Boolean, Optional<T>>` or `Map<Boolean, T>`
```java
// Highest paid employee among senior (age >= 30) vs junior (age < 30)
Map<Boolean, Employee> topEarnerPerCategory = employees.stream()
    .collect(Collectors.partitioningBy(
        e -> e.getAge() >= 30,
        Collectors.collectingAndThen(
            Collectors.maxBy(Comparator.comparingDouble(Employee::getSalary)),
            opt -> opt.orElse(null) // Safe unwrap in case a partition is empty!
        )
    ));
```

### 6. Joining Strings per Partition: `Collectors.mapping()` + `Collectors.joining()`
* **Result Type**: `Map<Boolean, String>`
```java
// Formatted names: active vs inactive users
Map<Boolean, String> userNamesReport = users.stream()
    .collect(Collectors.partitioningBy(
        User::isActive,
        Collectors.mapping(User::getName, Collectors.joining(", ", "[", "]"))
    ));
// Output: {true=[Alice, Bob], false=[Charlie]}
```

### 7. Statistical Summary: `Collectors.summarizingDouble()`
* **Result Type**: `Map<Boolean, DoubleSummaryStatistics>`
```java
Map<Boolean, DoubleSummaryStatistics> salaryStats = employees.stream()
    .collect(Collectors.partitioningBy(
        e -> "IT".equals(e.getDepartment()),
        Collectors.summarizingDouble(Employee::getSalary)
    ));

System.out.println("IT Dept Mean:     " + salaryStats.get(true).getAverage());
System.out.println("Non-IT Dept Mean: " + salaryStats.get(false).getAverage());
```

---

## 🎯 Advanced Partitioning Patterns

![Nested partitioning and grouping](images/11_nested_partition_group.svg)

### 1. Nested Partitioning (Multi-Predicate Split)
Partitions by one condition, and then sub-partitions each group by a second condition:
```java
// Partition 1: Salary > 60000
// Partition 2: Age > 30
Map<Boolean, Map<Boolean, List<Employee>>> multiPartition = employees.stream()
    .collect(Collectors.partitioningBy(
        e -> e.getSalary() > 60000,
        Collectors.partitioningBy(e -> e.getAge() > 30)
    ));

// Accessing:
// High salary AND older than 30:
List<Employee> highEarnersSenior = multiPartition.get(true).get(true);
// High salary AND 30 or younger:
List<Employee> highEarnersJunior = multiPartition.get(true).get(false);
```

### 2. Grouping Combined with Partitioning
Group by a general field (Department), then partition each department into categories (Senior vs Junior):
```java
// Department -> (isSenior -> List<Employee>)
Map<String, Map<Boolean, List<Employee>>> deptPartitionedByAge = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.partitioningBy(e -> e.getAge() >= 30)
    ));

// Access IT department's senior staff:
List<Employee> itSeniors = deptPartitionedByAge.get("IT").get(true);
```

### 3. Partitioning Combined with Grouping
Partition into passing vs failing students, then group the passing students by letter grade:
```java
// Passing/Failing -> Grade Category -> List<Student>
Map<Boolean, Map<String, List<Student>>> passGroupedByGrade = students.stream()
    .collect(Collectors.partitioningBy(
        s -> s.getScore() >= 50,
        Collectors.groupingBy(Student::getGradeLetter)
    ));
```

---

## ⚠️ Common Pitfalls & Interview Traps

1. **Traversing Twice with `filter()`**:
   ```java
   // ❌ Anti-pattern: Iterates the stream/collection TWICE
   List<Employee> adults = list.stream().filter(e -> e.getAge() >= 18).toList();
   List<Employee> minors = list.stream().filter(e -> e.getAge() < 18).toList();

   // ✅ Best Practice: Iterates ONCE in O(N) time
   Map<Boolean, List<Employee>> split = list.stream()
       .collect(Collectors.partitioningBy(e -> e.getAge() >= 18));
   ```
2. **Unwrapping `Optional` with `maxBy` on an Empty Partition**:
   - If one partition is empty (e.g., 0 employees with `age < 18`), `maxBy` returns `Optional.empty()`.
   - Calling `Optional::get` in `collectingAndThen` throws `NoSuchElementException`!
   - **Fix**: Use `opt -> opt.orElse(null)` instead of `Optional::get`.
3. **Map Mutability**:
   - The returned `Map<Boolean, ...>` does **not** support `put()`, `putIfAbsent()`, or `remove()` (calling these will throw `UnsupportedOperationException` on the partition map).
   - However, the list values inside (e.g. `map.get(true)`) are mutable `ArrayList` instances by default.

---

## 🏁 groupingBy vs partitioningBy at a Glance

| | `groupingBy` | `partitioningBy` |
|---|---|---|
| Classifier | `Function<T, K>`: any key | `Predicate<T>`: `true` / `false` |
| Keys in result | only keys that occurred | **always** both `true` and `false` |
| Missing group | `get(k)` returns `null` | empty collection, never `null` |
| Overloads | 3 (with `mapFactory`) | 2 (no `mapFactory`) |
| Map implementation | `HashMap` by default | internal 2-field `Partition` |
| Typical use | count / sum / list per category | pass/fail, active/inactive, even/odd |
