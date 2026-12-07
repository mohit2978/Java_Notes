# 🚀 Java Streams: Advanced Topics (Deep Dive)

> **Mental model for this whole file**
> A stream is a **conveyor belt**: a *source* puts items on the belt, *intermediate operations* (robots along the belt) inspect or transform each item, and one *terminal operation* at the end packs the result.
> Three facts explain most of the advanced behaviour below:
> 1. **Lazy**: intermediate operations do nothing until a terminal operation is called.
> 2. **One element at a time**: each element travels the whole pipeline before the next one is read (loop fusion).
> 3. **Single-use**: once the terminal operation runs, that stream is consumed.

All diagrams live in [`images/`](images/). Each one is an `.svg` (shown below) plus an editable `.excalidraw` source. To edit one, open it at [excalidraw.com](https://excalidraw.com) or in the VS Code Excalidraw extension.

---

## 📑 Table of Contents
1. [takeWhile vs dropWhile vs filter](#1-takewhile-vs-dropwhile-vs-filter)
2. [Stream.ofNullable and Optional.stream](#2-streamofnullable-and-optionalstream)
3. [Custom Collectors](#3-custom-collectors)
4. [Short-Circuiting and Infinite Streams](#4-short-circuiting-and-infinite-streams)
5. [I/O Streams and AutoCloseable](#5-io-streams-and-autocloseable)
6. [Under the Hood: Lazy Evaluation, Loop Fusion and Sink](#6-under-the-hood-lazy-evaluation-loop-fusion-and-sink)
7. [Spliterator: How Parallel Streams Split Work](#7-spliterator-how-parallel-streams-split-work)
8. [Nested groupingBy](#8-nested-groupingby)
9. [Streams Are Single-Use](#9-streams-are-single-use)
10. [Non-Interference and Stateless Lambdas](#10-non-interference-and-stateless-lambdas)
11. [Stream.concat vs flatMap](#11-streamconcat-vs-flatmap)
12. [Stream.builder](#12-streambuilder)
13. [Stream Gatherers (Java 24)](#13-stream-gatherers-java-24)
14. [Cheat Sheet](#cheat-sheet)
15. [Rapid-Fire Interview Questions](#rapid-fire-interview-questions)

---

## 1. takeWhile vs dropWhile vs filter

> 🍫 **Analogy**: chocolates are followed by broccoli on the belt. `filter` inspects *every* item. `takeWhile` eats chocolates and walks away at the first broccoli. `dropWhile` throws broccoli away until the first chocolate, then lets *everything* through.

![takeWhile vs dropWhile vs filter](images/01_takewhile_dropwhile_filter.svg)

### What each one does

| Operation | Since | Keeps | Evaluates predicate on | Short-circuits? |
|---|---|---|---|---|
| `filter(p)` | 8 | every element where `p` is true | **all** elements | ❌ No |
| `takeWhile(p)` | 9 | the longest **prefix** where `p` is true | prefix + the first failing element | ✅ Yes, stops reading the source |
| `dropWhile(p)` | 9 | everything **after** the longest prefix where `p` is true | prefix + the first failing element | ❌ No (it still passes the rest through) |

The key difference: `filter` is a **per-element** decision. `takeWhile` and `dropWhile` are **positional** decisions. They flip state once and never look back.

```java
List<Integer> numbers = List.of(2, 4, 6, 7, 8, 10, 12);

numbers.stream().filter(n -> n % 2 == 0).toList();     // [2, 4, 6, 8, 10, 12]  (7 tests)
numbers.stream().takeWhile(n -> n % 2 == 0).toList();  // [2, 4, 6]             (4 tests, then stop)
numbers.stream().dropWhile(n -> n % 2 == 0).toList();  // [7, 8, 10, 12]        (4 tests, rest untested)
```

### Why takeWhile matters: sorted data
If the data is **sorted** on the field you test, `takeWhile` turns an O(N) scan into O(k), where k is the number of elements you actually want.

```java
// transactions sorted by timestamp DESC (newest first)
List<Txn> today = transactions.stream()
        .takeWhile(t -> t.timestamp().isAfter(startOfToday))
        .toList();          // stops at the first txn from yesterday, even with 10M rows
```

The same idea gives you a **finite** version of an infinite stream, much like a `for` loop:

```java
Stream.iterate(1, n -> n * 2).takeWhile(n -> n < 1000).toList(); // [1, 2, 4, ..., 512]
Stream.iterate(1, n -> n < 1000, n -> n * 2).toList();           // same, Java 9 3-arg iterate
```

### ⚠️ Gotchas
* **Unordered sources** (`HashSet`, `.unordered()`): "prefix" has no meaning. When only *some* elements match, the result is **nondeterministic**. Only use these operators on ordered streams.
* **Parallel + ordered**: `takeWhile` and `dropWhile` are *stateful*. They must buffer and coordinate between threads to respect encounter order, so they can be slower than sequential.
* `dropWhile` is **not** a filter. After the first failure, later elements pass even if they would fail the predicate. Example: in `[2, 7, 4]`, the `4` gets through.

---

## 2. Stream.ofNullable and Optional.stream

> 🎁 **Analogy**: some gift boxes are empty (`null`). Reaching into one blindly gives you a `NullPointerException`. These two tools look inside first: a toy becomes **1 item** on the belt, an empty box becomes **0 items**.

![ofNullable and Optional stream](images/02_ofnullable_optional_stream.svg)

### 2.1 `Stream.ofNullable(T t)` (Java 9)
It returns `Stream.of(t)` when `t` is not null, and `Stream.empty()` when it is. Its main use is inside `flatMap`, to skip null fields without an explicit `if`:

```java
// Old way
List<String> l1 = (gift == null) ? List.of() : List.of(gift);

// Java 9
List<String> l2 = Stream.ofNullable(gift).toList();      // [] or ["Lego"]

// Real use-case: collect all non-null emails
List<String> emails = users.stream()
        .flatMap(u -> Stream.ofNullable(u.getEmail()))   // null emails just disappear
        .toList();
```

> Note: `Stream.of((Object) null)` does **not** give an empty stream. It gives a stream containing one `null`.

### 2.2 `Optional.stream()` (Java 9)
`Optional.stream()` returns a stream of 1 element when a value is present, and 0 elements when it is empty. Combine it with `flatMap` to unwrap a `Stream<Optional<T>>`:

```java
List<Optional<String>> boxes = List.of(Optional.of("Teddy"), Optional.empty(), Optional.of("Car"));

// Java 8 style
boxes.stream().filter(Optional::isPresent).map(Optional::get).toList();

// Java 9 style
boxes.stream().flatMap(Optional::stream).toList();       // ["Teddy", "Car"]
```

Typical service-layer pattern:

```java
List<Customer> found = ids.stream()
        .map(customerRepository::findById)   // Stream<Optional<Customer>>
        .flatMap(Optional::stream)           // Stream<Customer>, missing ids dropped
        .toList();
```

---

## 3. Custom Collectors

> 🪣 **Analogy**: a collector is a machine with five buttons: *get an empty bucket*, *drop one item in*, *pour two buckets together*, *put a ribbon on it*, and *feature stickers*.

![Collector lifecycle](images/03_custom_collector_lifecycle.svg)

### The interface: `Collector<T, A, R>`
* `T`: type of the stream elements.
* `A`: the **mutable accumulation container** (an internal detail, e.g. `StringJoiner`, `ArrayList`).
* `R`: the final result type.

| Method | Type | Role |
|---|---|---|
| `supplier()` | `Supplier<A>` | Create a new, empty container. In parallel it is called **once per sub-task**. |
| `accumulator()` | `BiConsumer<A, T>` | Fold one element into a container. |
| `combiner()` | `BinaryOperator<A>` | Merge two partial containers. Used **only in parallel**, but it must always be correct. |
| `finisher()` | `Function<A, R>` | Convert the container into the final result (e.g. `StringJoiner → String`). |
| `characteristics()` | `Set<Characteristics>` | Optimisation hints, described below. |

### What `collect()` actually does

```java
// Sequential (simplified)
A container = collector.supplier().get();
for (T t : source) collector.accumulator().accept(container, t);
return collector.finisher().apply(container);

// Parallel (simplified)
A left  = supplier.get();  accumulate(left,  firstHalf);
A right = supplier.get();  accumulate(right, secondHalf);
return finisher.apply(combiner.apply(left, right));
```

### Characteristics: promises, not wishes
| Flag | Meaning | If you lie about it |
|---|---|---|
| `IDENTITY_FINISH` | `A` **is** `R`, so the finisher is skipped and `A` is cast to `R` | `ClassCastException` or a wrong type |
| `UNORDERED` | The result does not depend on encounter order (e.g. `toSet`) | Order-dependent results get scrambled |
| `CONCURRENT` | **One shared container**, with `accumulator` called from many threads at once | Race conditions and corrupted data unless `A` is thread-safe |

> ❗ A common mistake (it was in the previous version of these notes): marking a `StringJoiner` or `ArrayList` collector as `CONCURRENT`. Those classes are not thread-safe. In most cases you should pass **no characteristics at all**, and the framework will isolate containers per thread for you.

### Example 1: a joiner, built with `Collector.of()`

```java
public static Collector<String, StringJoiner, String> fancyJoin() {
    return Collector.of(
            () -> new StringJoiner(" | ", "[ ", " ]"),  // supplier
            StringJoiner::add,                          // accumulator
            StringJoiner::merge,                        // combiner
            StringJoiner::toString                      // finisher (no characteristics!)
    );
}

List.of("Alice", "Bob", "Charlie").stream().collect(fancyJoin());
// [ Alice | Bob | Charlie ]
```

### Example 2: a reusable **Top-N** collector (a frequent interview ask)
It keeps a min-heap of size N, so it uses O(N) memory instead of sorting the whole stream.

```java
public static <T> Collector<T, PriorityQueue<T>, List<T>> topN(int n, Comparator<? super T> cmp) {
    return Collector.of(
            () -> new PriorityQueue<T>(cmp),                 // smallest of the current top-N sits at the head
            (pq, t) -> { pq.offer(t); if (pq.size() > n) pq.poll(); },
            (left, right) -> {                               // merge two partial heaps
                for (T t : right) { left.offer(t); if (left.size() > n) left.poll(); }
                return left;
            },
            pq -> {                                          // finisher: biggest first
                List<T> out = new ArrayList<>(pq);
                out.sort(cmp.reversed());
                return out;
            });
}

List<Employee> top3 = employees.stream()
        .collect(topN(3, Comparator.comparingDouble(Employee::salary)));
```

> **When to write a custom collector?** Only when built-ins composed with `groupingBy`, `mapping`, `collectingAndThen`, `teeing` (Java 12) or `reducing` can't express what you need.

---

## 4. Short-Circuiting and Infinite Streams

> 🍪 **Analogy**: a cookie machine that never stops. Short-circuiting operations are the **red emergency button**: they stop the belt as soon as they have what they need.

![Short-circuiting](images/04_short_circuit_infinite.svg)

### Creating infinite streams
```java
Stream.iterate(1, n -> n + 1);              // 1, 2, 3, ...  (seed + next)
Stream.generate(Math::random);              // supplier called forever (unordered)
new Random().ints();                        // infinite IntStream
```

### The two kinds of short-circuit ops
| Kind | Operations | Effect |
|---|---|---|
| **Intermediate** | `limit(n)`, `takeWhile(p)` | Turn an infinite stream into a finite one |
| **Terminal** | `findFirst`, `findAny`, `anyMatch`, `allMatch`, `noneMatch` | Return as soon as the answer is known |

```java
Optional<Integer> first = Stream.iterate(1, n -> n + 1)
        .filter(n -> n % 7 == 0)
        .findFirst();                        // Optional[7], and 8, 9, 10... are never generated
```

Because of loop fusion (section 6), `findFirst` does not wait for `filter` to finish. The `7` travels straight to the terminal op, which then asks the source to stop via `cancellationRequested()`.

### ⚠️ Classic hangs (interview favourites)
```java
Stream.iterate(1, n -> n + 1).count();                          // ❌ never ends
Stream.iterate(1, n -> n + 1).sorted().limit(5).toList();       // ❌ sorted() must see ALL elements first
IntStream.iterate(0, i -> (i + 1) % 2).distinct().limit(10)     // ❌ only 2 distinct values exist, so
        .forEach(System.out::println);                          //    limit(10) waits forever for a 3rd
Stream.iterate(1, n -> n + 1).allMatch(n -> n > 0);             // ❌ every element matches, so it never stops
```
The rule: on an infinite stream, any operation that needs **all** elements (`sorted`, `count`, `collect`, `max`, `reduce`) hangs, unless an earlier `limit` or `takeWhile` makes the stream finite.

> 💡 `limit()` on an **ordered parallel** stream is expensive, because threads must agree on which elements are "the first n". Use `unordered()` if you only need *any* n elements.

---

## 5. I/O Streams and AutoCloseable

> 🚿 **Analogy**: toys in your room (a `List`) can be left lying around. A garden hose connected to the tap (a file handle) floods the house if you walk away without turning it off.

![File stream resources](images/05_file_stream_resources.svg)

`BaseStream` extends `AutoCloseable`, but **only streams backed by OS resources** need closing. `Files.lines()`, `Files.list()`, `Files.walk()` and `Files.find()` each hold an open **file descriptor** until `close()` is called. A server leaking these eventually fails with `IOException: Too many open files`.

```java
Path path = Path.of("app.log");

try (Stream<String> lines = Files.lines(path)) {     // lines are read lazily
    long errors = lines.filter(l -> l.contains("ERROR")).count();
    System.out.println(errors);
} catch (IOException e) {                            // thrown when OPENING the file
    throw new UncheckedIOException(e);
}                                                    // lines.close() runs here, always
```

### Details interviewers like
* **Opening** throws a checked `IOException`. A failure while **reading** the lines is wrapped in an `UncheckedIOException`, because lambdas can't throw checked exceptions.
* `Files.lines(path)` decodes as **UTF-8** by default. A file in another encoding throws `MalformedInputException` (wrapped). Use `Files.lines(path, charset)` for those.
* `onClose(Runnable)` registers cleanup hooks. `close()` runs all of them, and `Stream.concat` closes both inputs.
  ```java
  try (Stream<String> s = Files.lines(path).onClose(() -> log.info("file closed"))) { ... }
  ```
* **Spring Data JPA** repository methods returning `Stream<T>` keep a JDBC cursor/connection open. Call them inside `@Transactional` **and** use try-with-resources.
* Never `return Files.lines(path)` from a method without documenting that the **caller** must close it.

---

## 6. Under the Hood: Lazy Evaluation, Loop Fusion and Sink

> 🍎 **Analogy**: you don't pick all the red apples, *then* peel them all, *then* bake them all. You take one apple, check it, peel it and drop it in the pie, then take the next.

![Loop fusion and Sink chain](images/06_loop_fusion_sink_chain.svg)

### 6.1 Laziness: intermediate ops only *describe* work
```java
Stream<String> s = names.stream()
        .filter(n -> { System.out.println("filter " + n); return n.length() > 3; });
// prints NOTHING: no terminal op yet, so only a pipeline object has been built
```

### 6.2 Loop fusion: one pass, element by element ("vertical" execution)
```java
Stream.of("a1", "a2", "a3")
      .peek(s -> System.out.println("source:   " + s))
      .filter(s -> !s.equals("a2"))
      .peek(s -> System.out.println("filtered: " + s))
      .map(String::toUpperCase)
      .forEach(s -> System.out.println("forEach:  " + s));
```
```text
source:   a1
filtered: a1
forEach:  A1
source:   a2          <- rejected by filter; never reaches map
source:   a3
filtered: a3
forEach:  A3
```
No temporary lists are created. Memory stays O(1) for stateless pipelines, no matter how many operations you chain.

### 6.3 How the JDK does it: the `Sink` chain
* Every stage is an `AbstractPipeline` node linked to its upstream stage. Calling `filter` or `map` only creates a node.
* When the terminal op runs, the JDK walks the stages backwards and **wraps** sinks: `forEachSink` ← `mapSink` ← `filterSink` (via `opWrapSink`).
* Then the source spliterator pushes each element into the first sink: `spliterator.forEachRemaining(sink)`.
* The `Sink` protocol (`java.util.stream.Sink extends Consumer<T>`):
  * `begin(long size)`: about to receive data (size may be known)
  * `accept(T t)`: one element (called N times)
  * `end()`: no more data
  * `cancellationRequested()`: short-circuiting ops return `true`, and the source stops via a `tryAdvance` loop

### 6.4 Stateful operations are barriers
`sorted()` (and partly `distinct()`) can't emit anything until it has seen everything. In `accept()` it only **buffers**, and in `end()` it sorts and pushes everything downstream. Put a `sorted()` into the example above and all the `source:` lines print **before** any `forEach:` line.

> 💡 Ordering tip: **filter first, then map, then sort**. Each element you reject early is one less element for the later stages to process or buffer.

---

## 7. Spliterator: How Parallel Streams Split Work

> 🍰 **Analogy**: a cake slicer. `tryAdvance` = eat one bite. `trySplit` = cut the remaining cake in half and hand half to a friend.

![Spliterator trySplit](images/07_spliterator_trysplit.svg)

`Spliterator<T>` = **split** + **iterator**. Every stream source provides one.

| Method | Purpose |
|---|---|
| `tryAdvance(Consumer)` | Process **one** element; returns `false` when exhausted |
| `forEachRemaining(Consumer)` | Process all remaining elements (bulk, faster) |
| `trySplit()` | Hand off a **portion** of the elements as a new spliterator (or `null` if it can't split) |
| `estimateSize()` | How many elements are left (used for split decisions) |
| `characteristics()` | `ORDERED`, `DISTINCT`, `SORTED`, `SIZED`, `SUBSIZED`, `NONNULL`, `IMMUTABLE`, `CONCURRENT` |

### How a parallel stream uses it
1. The framework recursively calls `trySplit()` until the chunks are small enough.
2. Each chunk becomes a `ForkJoinTask` in **`ForkJoinPool.commonPool()`** (default parallelism = CPU cores − 1, plus the calling thread).
3. Each worker runs the fused Sink chain over its chunk, and partial results are combined (that's where `Collector.combiner()` runs).

### Split quality decides whether `parallel()` helps
| Source | Split cost | Parallel-friendly? |
|---|---|---|
| `ArrayList`, arrays, `IntStream.range` | O(1), index halving, exact sizes | ✅ Excellent |
| `HashSet`, `HashMap.keySet()` | Splits by bucket ranges, sizes estimated | 👍 OK |
| `LinkedList` | Must walk nodes to split | ❌ Poor |
| `Stream.iterate`, `BufferedReader.lines()`, I/O | Inherently sequential, splits by copying batches | ❌ Poor |

> Also, characteristics enable shortcuts. With a `SIZED` source and no filtering, `count()` can return `estimateSize()` without traversing anything (Java 9+). That is also why `peek()` sometimes "doesn't run".

---

## 8. Nested groupingBy

> 📦 **Analogy**: big bins labelled by **campaign**, smaller shoeboxes inside each bin labelled by **customer**, and you count the toys in each shoebox.

![Nested groupingBy](images/08_nested_groupingby.svg)

```java
record Order(String campaignId, int customerId, double amount) {}

Map<String, Map<Integer, Long>> ordersPerCustomerPerCampaign = orders.stream()
        .collect(Collectors.groupingBy(
                Order::campaignId,                           // 1. outer key
                Collectors.groupingBy(
                        Order::customerId,                   // 2. inner key
                        Collectors.counting())));            // 3. value = count

// {A={5001=2, 5002=1}, B={5001=1, 5003=2}}
```

### How to read it
`groupingBy(classifier, downstream)` means: split the elements into buckets by `classifier`, then **reduce each bucket with `downstream`**. Because `downstream` is itself a collector, you can nest as deep as you like. The result type follows the nesting: `Map<K1, Map<K2, V>>`.

### The three overloads
```java
groupingBy(classifier)                          // Map<K, List<T>>   (HashMap + toList)
groupingBy(classifier, downstream)              // Map<K, D>         (HashMap)
groupingBy(classifier, mapFactory, downstream)  // e.g. TreeMap::new for sorted keys
```

### Handy downstream collectors
```java
groupingBy(Order::campaignId, summingDouble(Order::amount))              // total per campaign
groupingBy(Order::campaignId, averagingDouble(Order::amount))            // average
groupingBy(Order::campaignId, mapping(Order::customerId, toSet()))       // distinct customers
groupingBy(Order::campaignId, filtering(o -> o.amount() > 100, toList()))// Java 9
groupingBy(Order::campaignId, maxBy(comparingDouble(Order::amount)))     // Optional<Order>
groupingBy(Order::campaignId,
        collectingAndThen(counting(), Long::intValue))                   // post-process
groupingBy(Order::campaignId, TreeMap::new, counting())                  // keys sorted
```

### ⚠️ Gotchas
* The classifier **must not return `null`**, or you get `NullPointerException: element cannot be mapped to a null key`.
* Default maps are `HashMap`, so **key order is not guaranteed**. Use `TreeMap::new` or `LinkedHashMap::new` when order matters.
* For a two-way split (true/false), `partitioningBy(predicate)` is clearer and always contains **both** keys.
* `groupingByConcurrent` builds a `ConcurrentMap` in parallel without merging maps, but loses encounter order.

---

## 9. Streams Are Single-Use

> 🪅 **Analogy**: a piñata. Once smashed (by a terminal operation), you can't smash it again. You need a **piñata factory** that hangs up a new one every time.

![Single-use streams](images/09_stream_single_use.svg)

```java
Stream<String> nameStream = names.stream();
nameStream.forEach(System.out::println);  // ✅
nameStream.count();                       // ❌ IllegalStateException:
                                          //    stream has already been operated upon or closed
```

### Why?
* A stream is not a data structure. It is a **one-shot traversal** of a source, and the source might be a network socket or a random generator that can't be replayed.
* Internally every pipeline stage has a `linkedOrConsumed` flag. Calling an intermediate op links the stage, and a terminal op consumes it. Touching a linked or consumed stage again throws. This also applies to intermediate ops:
  ```java
  Stream<String> s = names.stream();
  s.filter(n -> n.startsWith("A"));
  s.map(String::length);          // ❌ IllegalStateException: s is already linked
  ```

### Fixes
```java
// 1. Keep the recipe, not the stream
Supplier<Stream<String>> factory = names::stream;
factory.get().forEach(System.out::println);
long total = factory.get().count();          // fresh stream, no error

// 2. Materialise once if the pipeline is expensive, then reuse the List
List<String> filtered = names.stream().filter(...).toList();

// 3. Need two results from ONE pass? Use Collectors.teeing (Java 12)
var minMax = numbers.stream().collect(Collectors.teeing(
        Collectors.minBy(Integer::compare),
        Collectors.maxBy(Integer::compare),
        (min, max) -> List.of(min.orElseThrow(), max.orElseThrow())));
```

---

## 10. Non-Interference and Stateless Lambdas

> 🧱 **Analogy**: Jenga. While your friend is pulling a block out, you don't shove new blocks into the tower.

![Non-interference](images/10_non_interference.svg)

### Rule 1: Non-interference
Behavioural parameters (lambdas) **must not modify the stream's source** while the pipeline executes.

```java
List<Integer> numbers = new ArrayList<>(List.of(1, 2, 3, 4));

numbers.stream()
       .peek(n -> numbers.add(99))   // ❌ ConcurrentModificationException
       .toList();
```
For an `ArrayList`, the spliterator compares `modCount` against the value it expected and throws **at the end of traversal**. Other sources may silently give wrong results, or loop forever.

**A subtle, legal case** (from the Javadoc): most JDK spliterators are *late-binding*. They bind to the source when the terminal op **starts**, not when `stream()` is called:
```java
List<String> l = new ArrayList<>(List.of("one", "two"));
Stream<String> sl = l.stream();
l.add("three");                                     // before the terminal op: allowed
String s = sl.collect(Collectors.joining(" "));     // "one two three"
```

Need to mutate the collection? Use `removeIf`, `replaceAll`, or collect a **new** list:
```java
numbers.removeIf(n -> n % 2 == 0);                  // in-place, safe
List<Integer> x10 = numbers.stream().map(n -> n * 10).toList();  // new list
```

### Rule 2: Stateless lambdas
A lambda's result should not depend on mutable state that can change during execution. This matters most in **parallel** streams:
```java
List<Integer> out = new ArrayList<>();
IntStream.range(0, 1_000).parallel().forEach(out::add);   // ❌ race: lost elements / AIOOBE

List<Integer> ok = IntStream.range(0, 1_000).parallel().boxed().toList();  // ✅
```
Side-effects in `forEach` or `peek` are only safe when they are thread-safe and order-independent (e.g. logging, or `LongAdder`).

---

## 11. Stream.concat vs flatMap

> 🚂 **Analogy**: clicking two train tracks together is easy. Clicking 1,000 tracks into a long chain of joints makes a wobbly bridge.

![concat vs flatMap](images/11_concat_vs_flatmap.svg)

```java
Stream<String> a = Stream.of("Station 1", "Station 2");
Stream<String> b = Stream.of("Station 3", "Station 4");
Stream<String> route = Stream.concat(a, b);       // ✅ perfect for two streams
```

### The trap: repeated concat
Each `concat` wraps the previous result in a new node, so `N` streams build a tree that is `N-1` levels deep. Reading an element walks that whole chain. The Javadoc warns that this *"can result in deep call chains, or even `StackOverflowError`"*.

```java
Stream<String> all = Stream.empty();
for (Stream<String> s : manyStreams) all = Stream.concat(all, s);   // ❌ deep tree
```

### The fix: flatten in one level
```java
Stream<String> all = manyStreams.stream().flatMap(Function.identity());   // ✅ depth 1
Stream<String> all2 = Stream.of(t1, t2, t3, t4).flatMap(s -> s);          // same thing

// Merging collections? Skip the intermediate streams entirely:
Stream.of(list1, list2, list3).flatMap(List::stream).toList();
```

### More details
* `concat`: the result is **ordered** if both inputs are ordered, and **parallel** if either input is. Closing it closes both inputs.
* `flatMap` closes each sub-stream after its elements are consumed.
* Since **Java 10**, `flatMap` is fully lazy with short-circuiting (JDK-8075939). In Java 8, `flatMap(...).findFirst()` could still traverse the entire first sub-stream.

---

## 12. Stream.builder

> 🧩 **Analogy**: an empty Lego tray. You drop bricks in one at a time, then lock the tray and turn it into a conveyor belt.

![Stream.builder states](images/12_stream_builder_states.svg)

`Stream.Builder<T>` extends `Consumer<T>` and has **two states**:

| State | Allowed | Not allowed |
|---|---|---|
| **Building** | `accept(t)`, `add(t)` (returns the builder, so it's chainable) | – |
| **Built** (after `build()`) | – | `add`, `accept`, `build` all throw `IllegalStateException` |

```java
Stream.Builder<String> tray = Stream.builder();
tray.add("Toy Car").add("Doll");
if (isHolidaySeason) tray.accept("Free Candy Cane 🍭");

Stream<String> gifts = tray.build();    // tray is now locked
gifts.forEach(System.out::println);
// tray.add("Another Toy");             // ❌ IllegalStateException
```

### When to use it
* Elements arrive **conditionally** or one by one, and you want a stream without creating a throw-away `List` first.
* It has primitive versions: `IntStream.builder()`, `LongStream.builder()`, `DoubleStream.builder()`.
* Alternatives: `Stream.of(a, b, c)` when you know all elements up front, or `mapMulti` (Java 16) to emit 0..N elements per input inside a pipeline.

---

## 13. Stream Gatherers (Java 24)

> 🤖 **Analogy**: since Java 8 you could build any custom robot for the **end** of the belt (`Collector`). Gatherers finally let you build custom robots for the **middle** of the belt.

![Stream Gatherers](images/13_stream_gatherers.svg)

**Timeline:** JEP 461 (preview, JDK 22) → JEP 473 (second preview, JDK 23) → **JEP 485 (final, JDK 24)**. Use it via `stream.gather(gatherer)`.

### Why they exist
Before Java 24, operations like "group into chunks of 3", "sliding window", "distinct by key" or "running total" either didn't exist or needed awkward workarounds: collecting to a list and re-streaming, or mutable state captured in lambdas. A **Gatherer** is a user-defined **intermediate** operation, and it can be:
* **one-to-one** (like `map`), **one-to-many** (like `flatMap`), **many-to-one** (windows), or **many-to-many**
* **stateful** (it remembers things between elements)
* **short-circuiting** (it can stop the stream early)
* **parallel-capable** (if you provide a combiner)

### Built-in gatherers (`java.util.stream.Gatherers`)
```java
Stream.of(1, 2, 3, 4, 5, 6, 7).gather(Gatherers.windowFixed(3)).toList();
// [[1, 2, 3], [4, 5, 6], [7]]

Stream.of(1, 2, 3, 4).gather(Gatherers.windowSliding(2)).toList();
// [[1, 2], [2, 3], [3, 4]]

Stream.of(1, 2, 3, 4, 5).gather(Gatherers.scan(() -> 0, Integer::sum)).toList();
// [1, 3, 6, 10, 15]          running total

Stream.of(1, 2, 3, 4, 5).gather(Gatherers.fold(() -> 0, Integer::sum)).findFirst();
// Optional[15]               single result, but still an intermediate op

urls.stream().gather(Gatherers.mapConcurrent(10, this::fetch)).toList();
// up to 10 concurrent calls on virtual threads, results stay in order
```

Moving average of stock prices:
```java
List<Double> movingAvg = prices.stream()
        .gather(Gatherers.windowSliding(3))
        .map(w -> w.stream().mapToDouble(Double::doubleValue).average().orElse(0))
        .toList();
```

### Anatomy: `Gatherer<T, A, R>`
| Gatherer | ≈ Collector | Purpose |
|---|---|---|
| `initializer()` | `supplier()` | Create private state `A` |
| `integrator()` | `accumulator()` | Called per element. It can `push` 0..N results downstream and **returns `false` to stop** the stream |
| `combiner()` | `combiner()` | Merge states for parallel execution |
| `finisher()` | `finisher()` | Called at the end. It can push leftovers (e.g. the last partial window) |

### Writing your own: `distinctBy(key)`
```java
static <T, K> Gatherer<T, ?, T> distinctBy(Function<? super T, ? extends K> key) {
    return Gatherer.ofSequential(
            HashSet<K>::new,                                   // initializer: seen keys
            (seen, element, downstream) ->                     // integrator
                    seen.add(key.apply(element))
                            ? downstream.push(element)         // first time seeing this key, so emit it
                            : true);                           // duplicate: skip, but keep going
}

List<Person> onePerCity = people.stream().gather(distinctBy(Person::city)).toList();
```
`downstream.push(...)` returns `false` when downstream doesn't want more elements (e.g. after `limit`). Returning that value from the integrator propagates short-circuiting correctly.

---

## Cheat Sheet

| Feature | One-line analogy | What to say in the interview |
|---|---|---|
| `takeWhile` / `dropWhile` | Stop at the first broccoli / skip until the first chocolate | Positional, short-circuiting (takeWhile), use on **ordered** streams |
| `Stream.ofNullable` | Empty box → 0 items | Null-safe 0/1 element stream, great inside `flatMap` |
| `flatMap(Optional::stream)` | Open the boxes, drop the empty ones | Unwraps `Stream<Optional<T>>` (Java 9) |
| `Collector.of` | Build your own bucket machine | supplier / accumulator / combiner / finisher / characteristics; don't fake `CONCURRENT` |
| `limit`, `findFirst`, `anyMatch` | Emergency stop button | Short-circuiting; `sorted`/`count` still hang on infinite streams |
| `Files.lines` + try-with-resources | Turn off the tap | Holds a file descriptor; reading errors become `UncheckedIOException` |
| Loop fusion / `Sink` | One apple at a time | Lazy, vertical, single pass; `sorted` is a barrier |
| `Spliterator` | Cake slicer | `trySplit` feeds the ForkJoin common pool; `ArrayList` splits well, `LinkedList` badly |
| Nested `groupingBy` | Shoeboxes inside bins | `Map<K1, Map<K2, V>>`; null keys → NPE; `TreeMap::new` for order |
| Stream reuse | Smash the piñata once | `IllegalStateException`; use `Supplier<Stream<T>>` or `teeing` |
| Non-interference | Don't shove blocks into the Jenga tower | Don't mutate the source; late-binding spliterators; stateless lambdas |
| `concat` vs `flatMap` | Don't chain 1,000 tracks | Repeated concat → deep tree → `StackOverflowError` |
| `Stream.builder` | Lego tray | Building → built; any add after `build()` → `IllegalStateException` |
| Gatherers | Custom middle robots | JEP 485, final in **Java 24**; `windowFixed`, `windowSliding`, `scan`, `fold`, `mapConcurrent` |

---

## Rapid-Fire Interview Questions

1. **Difference between `filter` and `takeWhile`?** `filter` tests every element. `takeWhile` keeps the longest matching prefix and stops reading the source at the first failure.
2. **Why might `peek()` never print?** Either there is no terminal op (laziness), or the JDK skipped traversal (e.g. `count()` on a `SIZED` stream in Java 9+).
3. **Does `stream.map(...)` alone do anything?** No. It only builds a pipeline stage. Work starts at the terminal op.
4. **Can you reuse a stream?** No. You get `IllegalStateException`. Re-create it from the source or a `Supplier`.
5. **When is `combiner()` called?** Only for parallel streams, but it must always be implemented correctly.
6. **What does `CONCURRENT` mean on a collector?** One shared container that is updated from many threads, so the container must be thread-safe (e.g. `ConcurrentHashMap`).
7. **Why does `Stream.iterate(...).sorted().limit(5)` hang?** `sorted` is a stateful barrier that must consume the entire (infinite) input before emitting anything.
8. **Which streams must be closed?** I/O-backed ones: `Files.lines/list/walk/find`, and JPA `Stream<T>` results. Collection streams don't need closing.
9. **Why is `LinkedList.parallelStream()` slow?** Its spliterator can't split cheaply, so threads spend more time splitting than working.
10. **How do you merge 100 streams safely?** `Stream.of(streams...).flatMap(Function.identity())`, not repeated `concat`.
11. **What can a Gatherer do that a Collector can't?** It works in the **middle** of the pipeline, can emit many outputs per input, can short-circuit, and lets the stream continue afterwards.
