# 🗂️ Streams: groupingBy, Downstream Collectors & toMap (Q&A Walkthrough)

> A question-by-question walkthrough built on one dataset, `tmpObj` with fields `id, product_id, cust_id, campaign_id`. It covers extracting fields, `groupingBy` with every kind of downstream collector, `toMap` merge functions, and six practice problems, including the mistakes made along the way and their fixes.

All diagrams live in [`images/`](images/). Each one is an `.svg` (shown below) plus an editable `.excalidraw` source you can open at [excalidraw.com](https://excalidraw.com) or in the VS Code Excalidraw extension.

## 📑 Table of Contents
- [1. Extracting specific fields into a new list](#1-extracting-specific-fields-into-a-new-list)
- [2. Alternative: using a custom class / record](#2-alternative-using-a-custom-class--record)
- [3. Customer with max product count](#3-customer-with-max-product-count)
- [4. Knowing what each Stream method returns](#4-knowing-what-each-stream-method-returns)
- [5. Memorizing return types for interviews](#5-memorizing-return-types-for-interviews)
- [6. Confusion points: groupingBy+counting, groupingBy+mapping, max/min with comparator, sum/average with mapToInt](#6-confusion-points-groupingbycounting-groupingbymapping-maxmin-with-comparator-sumaverage-with-maptoint)
- [7. groupingBy sometimes returning `Map<K, List<T>>`, sometimes `Map<K,V>`](#7-groupingby-sometimes-returning-mapk-listt-sometimes-mapkv)
- [8. The 3-argument groupingBy (with mapFactory)](#8-the-3-argument-groupingby-with-mapfactory)
- [9. What is a downstream collector?](#9-what-is-a-downstream-collector)
- [10. Getting a single max value after grouping](#10-getting-a-single-max-value-after-grouping)
- [11. Wanting only TmpObj, no Optional wrapping](#11-wanting-only-tmpobj-no-optional-wrapping)
- [12. Practice problems offered](#12-practice-problems-offered)
- [13. Problem 1 — Count per campaign](#13-problem-1--count-per-campaign)
- [14. Problem 2 — Distinct products per customer](#14-problem-2--distinct-products-per-customer)
- [15. Follow-up: does the map+mapping version work?](#15-follow-up-does-the-mapmapping-version-work)
- [16. Problem 3 — Customer with most distinct campaigns](#16-problem-3--customer-with-most-distinct-campaigns)
- [17. Problem 4 setup — explaining the question](#17-problem-4-setup--explaining-the-question)
- [18. Explaining the merge function](#18-explaining-the-merge-function)
- [19. mapFactory then merge (4-arg toMap)](#19-mapfactory-then-merge-4-arg-tomap)
- [20. Problem 5 — Average product_id per campaign](#20-problem-5--average-product_id-per-campaign)
- [21. Problem 6 — Nested grouping (asked to explain only, no code)](#21-problem-6--nested-grouping-asked-to-explain-only-no-code)
- [22. Problem 6 — my code answer](#22-problem-6--my-code-answer)
- [Final Recap Table](#final-recap-table)

---

## 1. Extracting specific fields into a new list

![Extracting fields](images/01_extract_fields.svg)

**Question:** From a list `tmp_obj` with fields `id, product_id, cust_id, campaign_id`, get a new list with only `product_id, cust_id`.

**Discussion:** In Java, without a custom class, use `Map<String, Object>` per entry:

```java
List<Map<String, Object>> newList = tmpObj.stream()
    .map(o -> {
        Map<String, Object> m = new HashMap<>();
        m.put("product_id", o.getProductId());
        m.put("cust_id", o.getCustId());
        return m;
    })
    .collect(Collectors.toList());
```

**Explanation:**
- `.map(...)` runs once per object in `tmpObj`, creating a brand new `HashMap` each time.
- `.collect(Collectors.toList())` gathers all those individual maps into one `List`.
- Result is `List<Map<String, Object>>` — each element is its own separate map with just `product_id` and `cust_id`.

---

## 2. Alternative: using a custom class / record

**Question:** What does this do?
```java
List<ProductCust> newList = tmpObj.stream()
    .map(o -> new ProductCust(o.getProductId(), o.getCustId()))
    .collect(Collectors.toList());
```

**Explanation:**
- For each `o`, creates a new `ProductCust` object using `getProductId()` and `getCustId()`.
- Collects all into `newList`.
- Requires a `ProductCust` class (or a `record ProductCust(Long productId, Long custId) {}` for a shorter, type-safe alternative to a full class).
- Pros over `Map<String,Object>`: type-safe, cleaner access (`pc.getProductId()` vs `m.get("product_id")`), better for larger codebases.

> 📝 **Note:** the examples below use `Map<Object, ...>` keys because the rows are untyped. With a real class or record, the keys get proper types, e.g. `Map<Long, Long> countByCustomer`, so the compiler catches mistakes.

---

## 3. Customer with max product count

![Customer with max product count](images/02_customer_max_products.svg)

**Question:** Get customer id which has max product count.

**Answer given:**
```java
Map<Object, Long> countByCustomer = newList.stream()
    .collect(Collectors.groupingBy(m -> m.get("cust_id"), Collectors.counting()));

Object custIdWithMaxProducts = countByCustomer.entrySet().stream()
    .max(Map.Entry.comparingByValue())
    .map(Map.Entry::getKey)
    .orElse(null);
```

**Explanation:**
1. `groupingBy(cust_id, counting())` → builds a map like `{5001=3, 5002=1, 5003=5}` (cust_id → count of rows).
2. `.max(Map.Entry.comparingByValue())` → finds the entry with the highest count.
3. `.map(Map.Entry::getKey)` → extracts just the `cust_id`.

Note: this counts **rows**, not distinct products — a caveat raised in case duplicate products per customer should not be double-counted.

---

## 4. Knowing what each Stream method returns

**Question:** How do I know which method returns what?

**Explanation — key patterns:**

| Method | Input | Output |
|---|---|---|
| `list.stream()` | `List<T>` | `Stream<T>` |
| `.map(x -> y)` | `Stream<T>` | `Stream<R>` |
| `.collect(Collectors.toList())` | `Stream<T>` | `List<T>` |
| `.collect(Collectors.groupingBy(...))` | `Stream<T>` | `Map<K, List<T>>` or `Map<K,V>` with downstream |
| `.filter(x -> bool)` | `Stream<T>` | `Stream<T>` |
| `.max(comparator)` | `Stream<T>` | `Optional<T>` |
| `.findFirst()` | `Stream<T>` | `Optional<T>` |

- `groupingBy(classifier)` → `Map<K, List<T>>`
- `groupingBy(classifier, downstream)` → `Map<K, D>`
- `groupingBy(classifier, counting())` → `Map<K, Long>`
- Optional-returning methods (`max`, `min`, `findFirst`, `findAny`, `reduce`) need unwrapping (e.g. `.orElse(null)`).
- Recommended habit: read the Java Stream Javadoc once for commonly used methods.

---

## 5. Memorizing return types for interviews

![Stream shape-change buckets](images/03_stream_shape_buckets.svg)

**Question:** So I need to remember every method's return type for interviews?

**Explanation — think in "shape change" buckets:**
- **Stays a Stream** → `filter`, `map`, `sorted`, `distinct`, `peek`, `limit`, `skip`
- **Stream → Optional** → `max`, `min`, `findFirst`, `findAny`, `reduce` (no identity)
- **Stream → terminal value** → `collect`, `count`, `sum`, `reduce` (with identity), `toArray`
- **Stream → nothing (side-effect)** → `forEach`

**Core 8 methods to anchor on:** `map`, `filter`, `collect(toList())`, `groupingBy`, `counting`, `reduce`, `sorted`, `max`/`min`

**Naming hints:**
- `find/max/min/reduce` → likely `Optional`
- `-ing` collectors (`counting`, `summing`, `averaging`, `groupingBy`, `partitioningBy`) → used *inside* `collect()`
- `to___` (`toList`, `toSet`, `toMap`) → produces that exact collection

**Practice patterns to drill:** filter+collect, map+collect, groupingBy+counting, groupingBy+mapping, max/min with comparator, sum/average with mapToInt.

---

## 6. Confusion points: groupingBy+counting, groupingBy+mapping, max/min with comparator, sum/average with mapToInt

![Four confusing patterns](images/04_four_confusing_patterns.svg)

**Question:** Majorly confused in these four patterns.

**Explanation:**

**GroupingBy + counting** — "how many per group?"
```java
Map<Object, Long> countByCustomer = tmpObj.stream()
    .collect(Collectors.groupingBy(o -> o.getCustId(), Collectors.counting()));
```
Result: `{5001=3, 5002=1, 5003=5}`.

**GroupingBy + mapping** — "group, but transform what goes in the bucket"
```java
Map<Object, List<Object>> productsByCustomer = tmpObj.stream()
    .collect(Collectors.groupingBy(
        o -> o.getCustId(),
        Collectors.mapping(o -> o.getProductId(), Collectors.toList())
    ));
```
Result: `{5001=[101,102,103], 5002=[104], ...}`. Difference from counting: `mapping` reshapes the bucket contents rather than reducing to a number.

**Max/min with comparator** — "find the single best item"
```java
Map.Entry<Object, Long> maxEntry = countByCustomer.entrySet().stream()
    .max(Map.Entry.comparingByValue())
    .orElse(null);
```
Returns `Optional<T>` — one item or empty, not a list.

**Sum/average with mapToInt** — "convert to numbers, then math"
```java
int totalQty = tmpObj.stream().mapToInt(o -> o.getQuantity()).sum();
double avgQty = tmpObj.stream().mapToInt(o -> o.getQuantity()).average().orElse(0);
```
`mapToInt` converts `Stream<T>` → `IntStream`, unlocking `.sum()`, `.average()`. `average()` returns `OptionalDouble`.

**Core mental model:**
- `groupingBy` = make buckets by key
- Bucket contents = list (default), count (`counting()`), or transformed values (`mapping()`)
- `max`/`min` = pick one winner, always `Optional`
- `mapToInt`/`mapToDouble` = switch to numeric stream for math methods

---

## 7. groupingBy sometimes returning Map<K, List<T>>, sometimes Map<K,V>

![groupingBy return types](images/05_groupingby_return_types.svg)

**Question:** Sometimes I see groupingBy giving `Map<K, List<T>>`, sometimes `Map<K,V>` (e.g. with `counting()`).

**Explanation:**

Two main overloads:

**1-arg (classifier only):**
```java
Map<K, List<T>> result = stream.collect(Collectors.groupingBy(classifier));
```
No downstream collector → defaults to `List<T>`.

**2-arg (classifier + downstream):**
```java
Map<K, D> result = stream.collect(Collectors.groupingBy(classifier, downstreamCollector));
```
The value type `D` becomes whatever the downstream collector produces.

**Rule table:**
```
groupingBy(classifier)                          → Map<K, List<T>>
groupingBy(classifier, counting())               → Map<K, Long>
groupingBy(classifier, mapping(fn, toList()))    → Map<K, List<R>>
groupingBy(classifier, summingInt(fn))           → Map<K, Integer>
groupingBy(classifier, averagingDouble(fn))      → Map<K, Double>
groupingBy(classifier, toSet())                  → Map<K, Set<T>>
```

---

## 8. The 3-argument groupingBy (with mapFactory)

**Question:** There is one more `groupingBy(classifier, mapFactory, downstream)` — what does it do?

**Explanation:**
```java
Map<K, D> result = stream.collect(
    Collectors.groupingBy(classifier, mapFactory, downstream)
);
```
- **classifier** — decides the bucket key
- **mapFactory** — a `Supplier` deciding the actual `Map` implementation (`HashMap::new`, `TreeMap::new`, `LinkedHashMap::new`, `ConcurrentHashMap::new`)
- **downstream** — decides what happens inside each bucket

Example (sorted by cust_id, count per customer):
```java
Map<Object, Long> countByCustomerSorted = tmpObj.stream()
    .collect(Collectors.groupingBy(
        o -> o.getCustId(),
        TreeMap::new,
        Collectors.counting()
    ));
```

**Comparison table:**

| Overload | Returns | Map type |
|---|---|---|
| `groupingBy(classifier)` | `Map<K, List<T>>` | `HashMap` |
| `groupingBy(classifier, downstream)` | `Map<K, D>` | `HashMap` |
| `groupingBy(classifier, mapFactory, downstream)` | `Map<K, D>` | whatever `mapFactory` creates |

---

## 9. What is a downstream collector?

![Downstream collector](images/06_downstream_collector.svg)

**Question:** What is actually a downstream collector?

**Explanation:**
- A **collector** = instructions for how to pack stream elements into a result (List, Map, sum, count, etc.).
- A **downstream collector** = a collector applied *inside each bucket*, after `groupingBy` has split the stream into groups — a "collector passed as an argument to another collector."

**Visualized:**
```java
Collectors.groupingBy(
    classifier,   // STEP 1: decide the bucket (key)
    downstream    // STEP 2: what to do with each bucket's contents
)
```

**Table of downstream collectors:**

| Downstream collector | What it does to each bucket |
|---|---|
| *(none, default)* | leave as `List<T>` |
| `Collectors.counting()` | count items → `Long` |
| `Collectors.toSet()` | convert to `Set<T>` |
| `Collectors.summingInt(fn)` | sum a field → `Integer` |
| `Collectors.averagingDouble(fn)` | average a field → `Double` |
| `Collectors.mapping(fn, toList())` | transform each item, collect → `List<R>` |
| `Collectors.joining(", ")` | concatenate Strings → `String` |
| `Collectors.groupingBy(...)` | group again → nested `Map` |

**Nested example (2-level grouping):**
```java
Map<Object, Map<Object, Long>> countByCustomerThenCampaign = tmpObj.stream()
    .collect(Collectors.groupingBy(
        o -> o.getCustId(),
        Collectors.groupingBy(
            o -> o.getCampaignId(),
            Collectors.counting()
        )
    ));
```
Result: `{5001={campaignA=2, campaignB=1}, 5002={campaignA=1}}`

**One-line mental model:** `groupingBy` alone only makes buckets; the downstream collector decides what to do with bucket contents — count, sum, transform, or group again.

---

## 10. Getting a single max value after grouping

![maxBy vs toMap](images/09_maxby_vs_tomap.svg)

**Question:** After grouping by, can we get a single value? If I need group by, but in that group the max value?

**Answer:** Use `Collectors.maxBy(comparator)` as the downstream collector.

```java
Map<Object, Optional<TmpObj>> maxProductPerCustomer = tmpObj.stream()
    .collect(Collectors.groupingBy(
        o -> o.getCustId(),
        Collectors.maxBy(Comparator.comparing(o -> o.getProductId()))
    ));
```

**Explanation:**
- `maxBy` internally works like `stream.max(comparator)`, so it always returns `Optional<T>` (per bucket).
- To unwrap the `Optional`, use `Collectors.collectingAndThen`:
```java
Map<Object, TmpObj> maxProductPerCustomer = tmpObj.stream()
    .collect(Collectors.groupingBy(
        o -> o.getCustId(),
        Collectors.collectingAndThen(
            Collectors.maxBy(Comparator.comparing(o -> o.getProductId())),
            Optional::get
        )
    ));
```

**Pattern table:**

| Goal | Downstream collector |
|---|---|
| Count per group | `Collectors.counting()` |
| Max per group | `Collectors.maxBy(comparator)` |
| Min per group | `Collectors.minBy(comparator)` |
| Sum per group | `Collectors.summingInt(fn)` |
| Unwrap Optional | `Collectors.collectingAndThen(collector, Optional::get)` |

> 📝 **Note:** `Optional::get` is **safe here**. `groupingBy` only creates a bucket when at least one element maps to it, so `maxBy` never sees an empty group. This differs from `partitioningBy`, where a partition can be empty and `Optional::get` would throw `NoSuchElementException`.

---

## 11. Wanting only TmpObj, no Optional wrapping

**Question:** No, I need only TmpObj.

**Answer:** Skip `groupingBy` and use `Collectors.toMap()` with a merge function instead.

```java
Map<Object, TmpObj> maxProductPerCustomer = tmpObj.stream()
    .collect(Collectors.toMap(
        o -> o.getCustId(),
        o -> o,
        (existing, replacement) ->
            existing.getProductId() > replacement.getProductId() ? existing : replacement
    ));
```

**Explanation:**
1. Key mapper: `o -> o.getCustId()`
2. Value mapper: `o -> o` (keep whole object)
3. Merge function: when two objects share a key, decide which survives — here, keep the one with the bigger `product_id`.

**Rule of thumb:** need the *whole list*/aggregation per group → `groupingBy`. Need *exactly one item* per key → `toMap` with a merge function.

> 📝 **Note:** if two rows tie on `product_id`, this merge function keeps the `replacement` (the later row). Use `>=` to keep the first one instead.

---

## 12. Practice problems offered

**Question:** Yes (to the offer of practice problems).

**The 6 problems given (using fields `id, product_id, cust_id, campaign_id`):**
1. Count per campaign — `Map<Object, Long>` of entries per `campaign_id`.
2. List of distinct products per customer — `Map<Object, Set<Object>>` of unique `product_id`s per `cust_id`.
3. Customer with the most (distinct) campaigns.
4. One row per customer — the one with the highest `id` — `Map<Object, TmpObj>`.
5. Average `product_id` per `campaign_id` — `Map<Object, Double>`.
6. Nested grouping — campaign → customer → count — `Map<Object, Map<Object, Long>>`.

---

## 13. Problem 1 — Count per campaign

**My answer:**
```java
list.stream().collect(Collectors.groupingBy(campaign_id, Collectors.countin())
```

**Correction / Explanation:**
```java
Map<Object, Long> countByCampaign = tmpObj.stream()
    .collect(Collectors.groupingBy(o -> o.getCampaignId(), Collectors.counting()));
```
Issues fixed:
1. `campaign_id` must be a lambda: `o -> o.getCampaignId()`, not a bare field name.
2. `Collectors.countin()` was a typo — should be `Collectors.counting()`.
3. `list.stream()` should be `tmpObj.stream()`.

**Checklist:** classifier is always a lambda; double-check collector method spelling (`counting`, `mapping`, `summingInt`, etc.).

---

## 14. Problem 2 — Distinct products per customer

![map vs mapping trap](images/07_map_vs_mapping_trap.svg)

**My answer:**
```java
list.stream()
    .map(e -> new tmpObj(e.getCustId(), e.getProductID()))
    .collect(Collectors.groupingBy(o -> o.getCustId(), Collectors.toSet()))
```

**Explanation of the bug:**
Even after `.map()`, each bucket's `toSet()` collects the **new `tmpObj` objects themselves**, not just `product_id`. Result would be `Map<Object, Set<TmpObj>>`, not `Map<Object, Set<Object>>`. `toSet()` doesn't reach into an object to extract a field — it just collects whatever's in the stream.

**Fix — use `Collectors.mapping()` as downstream collector instead of pre-mapping:**
```java
Map<Object, Set<Object>> productsByCustomer = tmpObj.stream()
    .collect(Collectors.groupingBy(
        o -> o.getCustId(),
        Collectors.mapping(o -> o.getProductId(), Collectors.toSet())
    ));
```

**Detailed trace (requested separately) — why the map+toSet version fails:**

Sample data:
```
id=1, product_id=101, cust_id=5001, campaign_id=A
id=2, product_id=102, cust_id=5001, campaign_id=B
id=3, product_id=101, cust_id=5002, campaign_id=A
```

After `.map(e -> new tmpObj(e.getCustId(), e.getProductID()))`:
```
tmpObj{custId=5001, productId=101}
tmpObj{custId=5001, productId=102}
tmpObj{custId=5002, productId=101}
```
Still full objects — `product_id` is still trapped inside an object, not extracted.

After `groupingBy(o -> o.getCustId(), Collectors.toSet())`:
```
5001 → { tmpObj{5001,101}, tmpObj{5001,102} }   // Set of OBJECTS
5002 → { tmpObj{5002,101} }
```
This is `Map<Object, Set<tmpObj>>`, not `Map<Object, Set<Object>>` of raw product_id values.

Why `mapping()` fixes it: it works *inside the bucket*, item by item — takes each original object, applies `o -> o.getProductId()` to pull out just the value, discards the rest, then feeds it to `toSet()`.

**Core misunderstanding:** `.map()` before `groupingBy` changes *what kind of object* flows through the stream, but `toSet()` still collects objects. `Collectors.mapping()` changes *what value* goes into the set — what's actually needed.

---

## 15. Follow-up: does the map+mapping version work?

**My question:**
```java
list.stream().map(e -> new tmpObj(e.getCustId(), e.getProductID()))
    .collect(Collectors.groupingBy(o -> o.getCustId(),
        Collectors.mapping(o -> o.getProductId(), Collectors.toSet())))
```

**Explanation:** This one **does work** — traced through, it correctly produces `{5001 = {101, 102}, 5002 = {101}}`. However, the initial `.map()` step is now **redundant**: `mapping()` already extracts the field directly from the original full objects, so you don't need to pre-transform into smaller objects first.

**Simplified version (no `.map()` needed):**
```java
Map<Object, Set<Object>> productsByCustomer = tmpObj.stream()
    .collect(Collectors.groupingBy(
        o -> o.getCustId(),
        Collectors.mapping(o -> o.getProductId(), Collectors.toSet())
    ));
```

**Rule of thumb:** if you write `.map()` right before `.collect(groupingBy(...))`, ask whether `Collectors.mapping()` could do it instead as the downstream collector — almost always yes, and cleaner.

---

## 16. Problem 3 — Customer with most distinct campaigns

![Two-stage extreme group](images/10_two_stage_extreme_group.svg)

**My response:** "cant get it"

**Explanation — built in two stages:**

**Stage 1 — distinct campaigns per customer:**
```java
Map<Object, Set<Object>> campaignsByCustomer = tmpObj.stream()
    .collect(Collectors.groupingBy(
        o -> o.getCustId(),
        Collectors.mapping(o -> o.getCampaignId(), Collectors.toSet())
    ));
```
Result: `{5001={A,B}, 5002={A}, 5003={A,B,C}}`

**Stage 2 — find customer with the biggest set:**
```java
Object custWithMostCampaigns = campaignsByCustomer.entrySet().stream()
    .max(Comparator.comparingInt(entry -> entry.getValue().size()))
    .map(Map.Entry::getKey)
    .orElse(null);
```

**Why two steps are necessary:** you cannot do "distinct count per customer, then find max" in a single `groupingBy` chain, because `groupingBy` only builds the map — comparing across keys needs a separate stream operation on `entrySet()`.

**General pattern — "find the group with the extreme property" is always two stages:**
1. `groupingBy(...)` → build per-group data
2. `.entrySet().stream().max(...)` → compare across groups, pick winner

---

## 17. Problem 4 setup — explaining the question

**My question:** Explain the question with an example.

**Explanation with sample data:**
```
id=1, product_id=101, cust_id=5001, campaign_id=A
id=5, product_id=102, cust_id=5001, campaign_id=B
id=3, product_id=103, cust_id=5001, campaign_id=A
id=2, product_id=101, cust_id=5002, campaign_id=A
id=7, product_id=104, cust_id=5002, campaign_id=C
```
Customer 5001 has 3 rows (id=1,5,3); customer 5002 has 2 rows (id=2,7). Goal: keep only the row with the highest `id` per customer.

Expected output:
```
{
  5001 -> row where id=5
  5002 -> row where id=7
}
```

**Why `toMap` + merge, not `groupingBy`:** `groupingBy(cust_id)` alone gives all 3 rows as a `List`; the goal is to collapse to one winning row per customer, which is exactly what `toMap`'s merge function does.

---

## 18. Explaining the merge function

![toMap merge referee](images/08_tomap_merge_referee.svg)

**My question:** Explain merge first.

**Explanation:**

`Collectors.toMap(keyMapper, valueMapper)` (2-arg) does, per item:
```java
map.put(keyMapper.apply(item), valueMapper.apply(item));
```

**Problem:** duplicate keys. Tracing:
```
id=1, cust_id=5001 → map.put(5001, obj_id1)     // map: {5001: obj_id1}
id=5, cust_id=5001 → map.put(5001, obj_id5)     // ⚠️ duplicate key!
id=3, cust_id=5001 → map.put(5001, obj_id3)     // ⚠️ duplicate key again!
```
2-arg `toMap` **throws** `IllegalStateException: Duplicate key 5001` on collision — Java won't guess what to do.

**Solution — 3-arg `toMap` with merge function:**
```java
Collectors.toMap(keyMapper, valueMapper, mergeFunction)
```
`mergeFunction` is a `BiFunction<V,V,V>` — takes the existing value and the incoming (colliding) value, returns which one stays.

**Trace with merge = "keep bigger id":**
```
id=1, cust_id=5001 → no collision → map: {5001: obj_id1}
id=5, cust_id=5001 → collision → merge(obj_id1, obj_id5) → obj_id5 wins (5>1) → map: {5001: obj_id5}
id=3, cust_id=5001 → collision → merge(obj_id5, obj_id3) → obj_id5 stays (5>3) → map: {5001: obj_id5}
```
Final: `{5001: obj_id5}` ✅ — correct max.

**Mental model:** merge function = referee, only called on key collision; picks the winner that stays in the map.

---

## 19. mapFactory then merge (4-arg toMap)

**My question:** Explain mapFactory and then merge.

**Explanation — 4-arg `toMap`:**
```java
Collectors.toMap(keyMapper, valueMapper, mergeFunction, mapFactory)
```
`mapFactory` decides what kind of `Map` is built (same idea as 3-arg `groupingBy`'s `mapFactory`):
- Sorted by key → `TreeMap::new`
- Insertion order preserved → `LinkedHashMap::new`
- Thread-safe → `ConcurrentHashMap::new`

**Example (problem 4, sorted by cust_id):**
```java
Map<Object, TmpObj> maxIdPerCustomer = tmpObj.stream()
    .collect(Collectors.toMap(
        o -> o.getCustId(),
        o -> o,
        (existing, incoming) -> existing.getId() > incoming.getId() ? existing : incoming,
        TreeMap::new
    ));
```

**Argument order as a sentence:**
```
toMap(
  "how to get the KEY",
  "how to get the VALUE",
  "what to do if keys COLLIDE",
  "what kind of MAP to build"
)
```

**When needed:** rarely — most of the time plain `HashMap` (no 4th arg) is fine; use `mapFactory` only when order matters.

**Comparison table:**

| Overload | Args | Duplicate keys | Map type |
|---|---|---|---|
| `toMap(key, value)` | 2 | throws exception | `HashMap` |
| `toMap(key, value, merge)` | 3 | you decide via merge | `HashMap` |
| `toMap(key, value, merge, mapFactory)` | 4 | you decide via merge | whatever you choose |

---

## 20. Problem 5 — Average product_id per campaign

**My answer:**
```java
tmpObj.stream()
    .collect(Collectors.groupingBy(o -> o.getCampaignId(), Collectors.averagingDouble(TmpObj::getProductId)));
```

**Result: Correct! ✅**

**Explanation:**
- `groupingBy(o -> o.getCampaignId(), ...)` buckets rows by `campaign_id`.
- `Collectors.averagingDouble(...)` extracts `product_id` from each item, converts to `double`, averages.
- Result: `Map<Object, Double>` as required.
- Note: `TmpObj::getProductId` (method reference) is equivalent to `o -> o.getProductId()` (lambda) — shorthand when the lambda body is only a single method call.

**Averaging vs summing family:**
```java
Collectors.averagingInt(fn)     // → always Double
Collectors.averagingLong(fn)    // → always Double
Collectors.averagingDouble(fn)  // → always Double

Collectors.summingInt(fn)     // → Integer
Collectors.summingLong(fn)    // → Long
Collectors.summingDouble(fn)  // → Double
```
Averages always return `Double` (decimals possible); sums preserve the input type.

---

## 21. Problem 6 — Nested grouping (asked to explain only, no code)

![Nested grouping campaign to customer](images/11_nested_campaign_customer.svg)

**My question:** Explain it.

**Explanation with sample data:**
```
id=1, product_id=101, cust_id=5001, campaign_id=A
id=2, product_id=102, cust_id=5001, campaign_id=A
id=3, product_id=103, cust_id=5002, campaign_id=A
id=4, product_id=104, cust_id=5001, campaign_id=B
id=5, product_id=105, cust_id=5003, campaign_id=B
id=6, product_id=106, cust_id=5003, campaign_id=B
```

**Level 1 — group by campaign_id:**
```
Campaign A: [row1, row2, row3]
Campaign B: [row4, row5, row6]
```

**Level 2 — inside each campaign, group by cust_id and count:**
```
Campaign A: cust 5001 → 2 rows; cust 5002 → 1 row
Campaign B: cust 5001 → 1 row; cust 5003 → 2 rows
```

**Expected output:**
```
{
  A = { 5001=2, 5002=1 },
  B = { 5001=1, 5003=2 }
}
```

**Why "nested":** it's a map inside a map — answering "for this campaign, broken down by customer, how many rows each?"

**Connection to earlier example** (cust_id → campaign_id → count) — same shape, fields swapped. Core idea: the downstream collector for the outer `groupingBy` can be *another whole `groupingBy` call*, nesting as deep as needed.

---

## 22. Problem 6 — my code answer

**My answer:**
```java
Collectors.groupingBy(
    o -> o.getCampaignId(),
    Collectors.groupingBy(
        o -> o.getCustId(),
        Collectors.counting()
    )
)
```

**Result: Correct! ✅** Just needed the stream + collect wrapper:
```java
Map<Object, Map<Object, Long>> countByCampaignThenCustomer = tmpObj.stream()
    .collect(Collectors.groupingBy(
        o -> o.getCampaignId(),
        Collectors.groupingBy(
            o -> o.getCustId(),
            Collectors.counting()
        )
    ));
```

**Trace against example data → matches:**
```
{
  A = {5001=2, 5002=1},
  B = {5001=1, 5003=2}
}
```

---

## Final Recap Table

| # | Pattern |
|---|---|
| 1 | `groupingBy` + `counting()` |
| 2 | `groupingBy` + `mapping()` + `toSet()` |
| 3 | `groupingBy` (build data) → `entrySet().stream().max()` (pick winner) |
| 4 | `toMap` + merge function (collapse to one winner per key) |
| 5 | `groupingBy` + `averagingDouble()` |
| 6 | `groupingBy` + nested `groupingBy` (downstream can be another collector chain) |

**Recurring theme:** `groupingBy`'s second argument (downstream collector) is the flexible part — swap in `counting()`, `mapping()`, `averagingDouble()`, `maxBy()`, or even another `groupingBy()` to get a totally different shape of result from the same basic skeleton.