
# 📚 Java Streams Mastery: 48 Essential Interview Coding Problems (With Dry Runs & Deep-Dive Explanations)

> **Context Setup**:  
> - For **Problems 1–32**: Assume `employees` is a `List<Employee>`. The `Employee` class provides:  
>   `getId()`, `getName()`, `getSalary()`, `getDepartment()`, `getAge()`, `getGender()`, and `getSkills()` (returning `List<String>`).  
> - For **Problems 33–48**: Assume `numbers` is a `List<Integer>` and `words` is a `List<String>`.

---

## 🏢 Part 1: Employee Stream Operations (Problems 1 – 15)

---

### 1. Find the Average Salary of All Employees

```java
double avgSalary = employees.stream()
.mapToDouble(Employee::getSalary)
.average()
.orElse(0.0);
```

- **🧪 Dry Run**:
- **Input Salaries**: `[40000, 60000, 80000]`
- `mapToDouble` $\rightarrow$ `DoubleStream: [40000.0, 60000.0, 80000.0]`
- `average()` $\rightarrow$ `OptionalDouble[60000.0]`
- `orElse(0.0)` $\rightarrow$ `60000.0`
- **⚙️ How It Works**:
- `mapToDouble()` converts the object stream `Stream<Employee>` into a primitive `DoubleStream`, avoiding the memory and boxing overhead of `Double` wrapper objects.
- `average()` calculates the arithmetic mean across the primitive stream and returns an `OptionalDouble`.
- `orElse(0.0)` ensures that if the list is empty, a safe default of `0.0` is returned rather than throwing `NoSuchElementException`.
- **💡 Interview Insight**: Always favor primitive specializations (`mapToDouble`, `mapToInt`, `mapToLong`) for aggregate math. It is both more cache-friendly and eliminates boxing/unboxing penalties.

---

### 2. Find the Total Salary of All Employees

```java
double totalSalary = employees.stream()
.mapToDouble(Employee::getSalary)
.sum();
```

- **🧪 Dry Run**:
- **Input Salaries**: `[40000, 60000, 80000]`
- `mapToDouble` $\rightarrow$ `DoubleStream: [40000.0, 60000.0, 80000.0]`
- `sum()` $\rightarrow$ `180000.0`
- **⚙️ How It Works**:
- Maps each `Employee` to their primitive salary and invokes `DoubleStream.sum()`.
- For an empty stream, `sum()` returns `0.0` automatically by definition.
- **💡 Interview Insight**: `DoubleStream.sum()` is cleaner, more idiomatic, and faster than manually writing `.reduce(0.0, Double::sum)`.

---

### 3. Find the Highest-Paid Employee

```java
Optional<Employee> highestPaid = employees.stream()
.max(Comparator.comparingDouble(Employee::getSalary));
```

- **🧪 Dry Run**:
- **Input**: `[A: 40000, B: 80000, C: 60000]`
- `comparingDouble` compares salary fields
- `max` $\rightarrow$ `Optional[Employee(B: 80000)]`
- **⚙️ How It Works**:
- `max()` uses the provided `Comparator` to find the largest element according to natural salary ordering.
- It returns an `Optional<Employee>` because the input stream may be empty.
- **💡 Interview Insight**: Never call `.get()` directly on the returned `Optional` in production without checking `isPresent()`, using `.orElse(null)`, or using `.orElseThrow()`.

---

### 4. Find the Lowest-Paid Employee

```java
Optional<Employee> lowestPaid = employees.stream()
.min(Comparator.comparingDouble(Employee::getSalary));
```

- **🧪 Dry Run**:
- **Input**: `[A: 40000, B: 80000, C: 60000]`
- `comparingDouble` compares salary fields
- `min` $\rightarrow$ `Optional[Employee(A: 40000)]`
- **⚙️ How It Works**:
- `min()` evaluates all elements via the comparator and retains the element with the smallest salary.
- **💡 Interview Insight**: Note that `min()` returns the **entire Employee object**, preserving all employee attributes, not just the minimum salary value.

---

### 5. Find Employees Earning More Than 50,000

```java
List<Employee> result = employees.stream()
.filter(emp -> emp.getSalary() > 50_000)
.toList(); // or .collect(Collectors.toList())
```

- **🧪 Dry Run**:
- **Input**: `[A: 40000, B: 70000, C: 50000]`
- `filter(salary > 50000)` $\rightarrow$ `[B: 70000]` (Note: 50000 is excluded because condition is strict `>`)
- `toList()` $\rightarrow$ `[Employee(B)]`
- **⚙️ How It Works**:
- `filter()` is a stateless intermediate operation that retains only elements satisfying the given `Predicate`.
- `.toList()` (Java 16+) materializes the stream into an unmodifiable `List`.
- **💡 Interview Insight**: In modern Java (16+), prefer `Stream.toList()` over `Collectors.toList()` unless you explicitly require a mutable `ArrayList`.

---

### 6. Extract All Employee Names

```java
List<String> names = employees.stream()
.map(Employee::getName)
.toList();
```

- **🧪 Dry Run**:
- **Input**: `[Employee(A), Employee(B)]`
- `map(getName)` $\rightarrow$ `["A", "B"]`
- `toList()` $\rightarrow$ `["A", "B"]`
- **⚙️ How It Works**:
- `map()` performs a 1-to-1 transformation from an `Employee` instance to a `String` representing the name, preserving sequence and stream size.
- **💡 Interview Insight**: Use `map()` whenever every single input element produces exactly one corresponding output element.

---

### 7. Find Distinct Departments

```java
List<String> departments = employees.stream()
.map(Employee::getDepartment)
.distinct()
.toList();
```

- **🧪 Dry Run**:
- **Input Departments**: `["IT", "HR", "IT", "Finance"]`
- `map(getDepartment)` $\rightarrow$ `["IT", "HR", "IT", "Finance"]`
- `distinct()` $\rightarrow$ `["IT", "HR", "Finance"]`
- **⚙️ How It Works**:
- Extracts department names, and `distinct()` eliminates duplicates using `Object.equals()` and `Object.hashCode()`.
- **💡 Interview Insight**: `distinct()` is a **stateful intermediate operation**. It maintains an internal `HashSet` of seen elements, requiring $O(N)$ memory.

---

### 8. Sort Employees by Salary Descending

```java
List<Employee> sorted = employees.stream()
.sorted(Comparator.comparingDouble(Employee::getSalary).reversed())
.toList();
```

- **🧪 Dry Run**:
- **Input**: `[A: 50000, B: 80000, C: 60000]`
- `comparingDouble` $\rightarrow$ ascending order
- `.reversed()` $\rightarrow$ descending order
- `sorted()` $\rightarrow$ `[B: 80000, C: 60000, A: 50000]`
- **⚙️ How It Works**:
- `sorted()` is a stateful operation that buffers all elements in the stream and sorts them according to the specified comparator.
- **💡 Interview Insight**: Streams do not modify the original source list; they always return a brand-new sorted list.

---

### 9. Sort by Salary Descending, Then by Name Alphabetically

```java
List<Employee> sorted = employees.stream()
.sorted(Comparator.comparingDouble(Employee::getSalary).reversed()
.thenComparing(Employee::getName))
.toList();
```

- **🧪 Dry Run**:
- **Input**: `[Zara: 60000, Amit: 60000, Bob: 80000]`
- Salary Descending $\rightarrow$ `[Bob: 80000, (Zara: 60000, Amit: 60000)]`
- `thenComparing(name)` $\rightarrow$ `[Bob: 80000, Amit: 60000, Zara: 60000]`
- **⚙️ How It Works**:
- `Comparator.thenComparing()` provides secondary tie-breaking logic whenever the primary comparator evaluates two elements as equal.
- **💡 Interview Insight**: Chaining comparators using `thenComparing()` is the industry standard for multi-level sorting.

---

### 10. Group Employees by Department

```java
Map<String, List<Employee>> result = employees.stream()
.collect(Collectors.groupingBy(Employee::getDepartment));
```

- **🧪 Dry Run**:
- **Input**: `[A: IT, B: HR, C: IT]`
- `groupingBy(department)` $\rightarrow$ `{"IT": [A, C], "HR": [B]}`
- **⚙️ How It Works**:
- `Collectors.groupingBy()` partitions elements into a `Map<K, List<V>>` where the key is the department name and the value is a list of all matching employees.
- **💡 Interview Insight**: The default underlying map is a `HashMap` (unordered). If key insertion order is needed, pass a supplier: `Collectors.groupingBy(Employee::getDepartment, LinkedHashMap::new, Collectors.toList())`.

---

### 11. Count Employees in Every Department

```java
Map<String, Long> result = employees.stream()
.collect(Collectors.groupingBy(
Employee::getDepartment,
Collectors.counting()
));
```

- **🧪 Dry Run**:
- **Input**: `[A: IT, B: HR, C: IT]`
- `groupingBy` $\rightarrow$ `IT group (2), HR group (1)`
- `counting()` $\rightarrow$ `{"IT": 2L, "HR": 1L}`
- **⚙️ How It Works**:
- `Collectors.counting()` is supplied as a **downstream collector** to `groupingBy()`. Instead of storing the list of employees, it counts the occurrences in each group.
- **💡 Interview Insight**: The count values in the resulting map are of type `Long`, not `Integer`.

---

### 12. Find Average Salary by Department

```java
Map<String, Double> result = employees.stream()
.collect(Collectors.groupingBy(
Employee::getDepartment,
Collectors.averagingDouble(Employee::getSalary)
));
```

- **🧪 Dry Run**:
- **Input**: `[IT: 40k, IT: 60k, HR: 30k]`
- `groupingBy` $\rightarrow$ `IT: [40k, 60k], HR: [30k]`
- `averagingDouble` $\rightarrow$ `{"IT": 50000.0, "HR": 30000.0}`
- **⚙️ How It Works**:
- Uses downstream collector `averagingDouble()` to compute the arithmetic average of salaries within each department group.
- **💡 Interview Insight**: This is the Java Streams equivalent of the SQL query:  
`SELECT department, AVG(salary) FROM employees GROUP BY department;`

---

### 13. Find Total Salary Expenditure by Department

```java
Map<String, Double> result = employees.stream()
.collect(Collectors.groupingBy(
Employee::getDepartment,
Collectors.summingDouble(Employee::getSalary)
));
```

- **🧪 Dry Run**:
- **Input**: `[IT: 40k, IT: 60k, HR: 30k]`
- `groupingBy` $\rightarrow$ `IT: [40k, 60k], HR: [30k]`
- `summingDouble` $\rightarrow$ `{"IT": 100000.0, "HR": 30000.0}`
- **⚙️ How It Works**:
- Computes the aggregate sum of salaries for each department bucket.
- **💡 Interview Insight**: If you need multiple statistical measures (count, sum, min, average, max) in a single pass, use `Collectors.summarizingDouble(Employee::getSalary)`.

---

### 14. Find Highest-Paid Employee in Each Department

```java
Map<String, Optional<Employee>> result = employees.stream()
.collect(Collectors.groupingBy(
Employee::getDepartment,
Collectors.maxBy(Comparator.comparingDouble(Employee::getSalary))
));
```

- **🧪 Dry Run**:
- **Input**: `[A: IT/40k, B: IT/70k, C: HR/50k]`
- `groupingBy` $\rightarrow$ `IT: [A, B], HR: [C]`
- `maxBy(salary)` $\rightarrow$ `{"IT": Optional[B], "HR": Optional[C]}`
- **⚙️ How It Works**:
- `Collectors.maxBy()` selects the maximum element in each department partition.
- **💡 Interview Insight**: To unwrap the `Optional` directly into an `Employee` in the map values, use `Collectors.collectingAndThen()`:  
`Collectors.groupingBy(Employee::getDepartment, Collectors.collectingAndThen(Collectors.maxBy(Comparator.comparingDouble(Employee::getSalary)), Optional::get))`

---

### 15. Group Only Employee Names by Department

```java
Map<String, List<String>> result = employees.stream()
.collect(Collectors.groupingBy(
Employee::getDepartment,
Collectors.mapping(Employee::getName, Collectors.toList())
));
```

- **🧪 Dry Run**:
- **Input**: `[Employee("Alice", "IT"), Employee("Bob", "HR"), Employee("Charlie", "IT")]`
- `mapping(getName, toList())` $\rightarrow$ `{"IT": ["Alice", "Charlie"], "HR": ["Bob"]}`
- **⚙️ How It Works**:
- `Collectors.mapping()` transforms each element before feeding it into the downstream collector (`toList()`), avoiding storing full `Employee` objects.

---

## 🏢 Part 2: Advanced Employee Operations (Problems 16 – 32)

---

### 16. Find the Department with the Highest Average Salary

```java
Map<String, Double> averages = employees.stream()
.collect(Collectors.groupingBy(
Employee::getDepartment,
Collectors.averagingDouble(Employee::getSalary)
));

Optional<Map.Entry<String, Double>> result = averages.entrySet().stream()
.max(Map.Entry.comparingByValue());
```

- **🧪 Dry Run**:
- Salaries: `IT: [40k, 80k] (avg = 60k)`, `HR: [50k, 60k] (avg = 55k)`
- `entrySet().stream().max(comparingByValue())` $\rightarrow$ `Optional[IT=60000.0]`
- **⚙️ How It Works**:
- Phase 1: Groups by department and calculates the average salary map.
- Phase 2: Streams the `entrySet()` of the map to find the entry with the maximum value.
- **💡 Interview Insight**: Splitting complex aggregations into two distinct, readable stream pipelines is cleaner and more maintainable than packing everything into a single nested one-liner.

---

### 17. Find the Department with the Most Employees

```java
Map<String, Long> counts = employees.stream()
.collect(Collectors.groupingBy(
Employee::getDepartment,
Collectors.counting()
));

Optional<Map.Entry<String, Long>> result = counts.entrySet().stream()
.max(Map.Entry.comparingByValue());
```

- **🧪 Dry Run**:
- Departments: `[IT, IT, HR]`
- `counts` $\rightarrow$ `{"IT": 2L, "HR": 1L}`
- `max(comparingByValue)` $\rightarrow$ `Optional[IT=2L]`
- **⚙️ How It Works**:
- Pipeline 1 groups and counts employees per department.
- Pipeline 2 finds the department entry having the maximum headcount.

---

### 18. Find Employees Earning Above Their Department Average

```java
Map<String, Double> deptAverages = employees.stream()
.collect(Collectors.groupingBy(
Employee::getDepartment,
Collectors.averagingDouble(Employee::getSalary)
));

List<Employee> result = employees.stream()
.filter(e -> e.getSalary() > deptAverages.get(e.getDepartment()))
.toList();
```

- **🧪 Dry Run**:
- `deptAverages` $\rightarrow$ `{"IT": 60k, "HR": 50k}`
- Employees: `A(IT, 40k)`, `B(IT, 80k)`, `C(HR, 50k)`
- Filter check:
- A: `40k > 60k` $\rightarrow$ false
- B: `80k > 60k` $\rightarrow$ true (selected)
- C: `50k > 50k` $\rightarrow$ false
- `result` $\rightarrow$ `[Employee(B)]`
- **⚙️ How It Works**:
- First pass computes the department averages in $O(N)$ time.
- Second pass filters employees against the precomputed average map in $O(1)$ lookup time per employee. Overall complexity: $O(N)$.

---

### 19. Find the Second-Highest Distinct Salary

```java
Optional<Double> secondHighest = employees.stream()
.map(Employee::getSalary)
.distinct()
.sorted(Comparator.reverseOrder())
.skip(1)
.findFirst();
```

- **🧪 Dry Run**:
- **Input Salaries**: `[100k, 100k, 80k, 70k]`
- `map` $\rightarrow$ `[100k, 100k, 80k, 70k]`
- `distinct` $\rightarrow$ `[100k, 80k, 70k]`
- `sorted(desc)` $\rightarrow$ `[100k, 80k, 70k]`
- `skip(1)` $\rightarrow$ `[80k, 70k]`
- `findFirst()` $\rightarrow$ `Optional[80000.0]`
- **⚙️ How It Works**:
- `.distinct()` is critical here to ensure duplicate top salaries do not occupy both 1st and 2nd positions.
- `.skip(1)` bypasses the highest value, and `.findFirst()` picks the immediate next highest.
- **💡 Interview Insight**: Always clarify with the interviewer whether they want the **2nd distinct salary value** or the **2nd employee after sorting**.

---

### 20. Find the Second Employee After Sorting by Salary

```java
Optional<Employee> result = employees.stream()
.sorted(Comparator.comparingDouble(Employee::getSalary).reversed())
.skip(1)
.findFirst();
```

- **🧪 Dry Run**:
- **Input**: `[A: 100k, B: 100k, C: 80k]`
- `sorted(desc)` $\rightarrow$ `[A: 100k, B: 100k, C: 80k]`
- `skip(1)` $\rightarrow$ `[B: 100k, C: 80k]`
- `findFirst()` $\rightarrow$ `Optional[Employee(B: 100k)]`
- **⚙️ How It Works**:
- Sorts full employee objects by salary in descending order and picks index 1.
- Notice that if employees A and B share the highest salary, employee B is returned.

---

### 21. Find the Top 3 Highest-Paid Employees

```java
List<Employee> top3 = employees.stream()
.sorted(Comparator.comparingDouble(Employee::getSalary).reversed())
.limit(3)
.toList();
```

- **🧪 Dry Run**:
- **Input**: `[A: 50k, B: 90k, C: 70k, D: 80k]`
- `sorted(desc)` $\rightarrow$ `[B: 90k, D: 80k, C: 70k, A: 50k]`
- `limit(3)` $\rightarrow$ `[B: 90k, D: 80k, C: 70k]`
- **⚙️ How It Works**:
- `limit(3)` truncates the stream to at most 3 elements after sorting.
- **💡 Interview Insight**: While `sorted().limit(k)` takes $O(N \log N)$ time, for massive datasets with very small $k$, an explicit min-heap priority queue ($O(N \log k)$) can be mentioned as a scalable alternative.

---

### 22. Find Employees Having Duplicate Salaries

```java
List<Employee> duplicates = employees.stream()
.collect(Collectors.groupingBy(Employee::getSalary))
.values().stream()
.filter(group -> group.size() > 1)
.flatMap(Collection::stream)
.toList();
```

- **🧪 Dry Run**:
- **Input**: `[A: 50k, B: 70k, C: 50k]`
- `groupingBy(salary)` $\rightarrow$ `{50k: [A, C], 70k: [B]}`
- `filter(size > 1)` $\rightarrow$ `[[A, C]]`
- `flatMap` $\rightarrow$ `[A, C]`
- **⚙️ How It Works**:
- Groups employees into lists by salary, retains groups with $>1$ employee, and flattens the resulting lists back into a single stream.
- **💡 Interview Insight**: Floating-point salaries can suffer from precision issues when used as map keys. In production, monetary salaries should use `BigDecimal` or integer cents.

---

### 23. Partition Employees by Salary Threshold (> 50,000)

```java
Map<Boolean, List<Employee>> partitioned = employees.stream()
.collect(Collectors.partitioningBy(e -> e.getSalary() > 50_000));

List<Employee> highEarners = partitioned.get(true);
List<Employee> lowEarners  = partitioned.get(false);
```

- **🧪 Dry Run**:
- **Input**: `[A: 40k, B: 70k, C: 50k]`
- Predicate: `salary > 50k` $\rightarrow$ `[false, true, false]`
- `partitioningBy` $\rightarrow$ `{true: [B], false: [A, C]}`
- **⚙️ How It Works**:
- `Collectors.partitioningBy()` always splits elements into exactly two lists keyed by `true` and `false`.
- **💡 Interview Insight**: Unlike `groupingBy()`, `partitioningBy()` always returns both `true` and `false` entries in the map, even if one list is completely empty.

---

### 24. Find the Youngest Employee in Each Department

```java
Map<String, Optional<Employee>> youngestByDept = employees.stream()
.collect(Collectors.groupingBy(
Employee::getDepartment,
Collectors.minBy(Comparator.comparingInt(Employee::getAge))
));
```

- **🧪 Dry Run**:
- **Input**: `[A: IT/30, B: IT/25, C: HR/28]`
- `groupingBy(department)` $\rightarrow$ `IT: [A, B], HR: [C]`
- `minBy(age)` $\rightarrow$ `{"IT": Optional[B], "HR": Optional[C]}`
- **⚙️ How It Works**:
- Groups by department and applies downstream `minBy` comparing integer age.

---

### 25. Group First by Department and Then by Gender (Nested Grouping)

```java
Map<String, Map<String, List<Employee>>> result = employees.stream()
.collect(Collectors.groupingBy(
Employee::getDepartment,
Collectors.groupingBy(Employee::getGender)
));
```

- **🧪 Dry Run**:
- **Input**: `[A: IT/M, B: IT/F, C: HR/F]`
- Outer grouping (Department): `IT: [A, B], HR: [C]`
- Inner grouping (Gender):
- `IT` $\rightarrow$ `{"M": [A], "F": [B]}`
- `HR` $\rightarrow$ `{"F": [C]}`
- **⚙️ How It Works**:
- Nests a second `groupingBy` collector as the downstream collector of the outer `groupingBy`, producing a 2-level nested map `Map<String, Map<String, List<Employee>>>`.

---

### 26. Convert Employee List to Map Using Employee ID as Key

```java
Map<Integer, Employee> empMap = employees.stream()
.collect(Collectors.toMap(
Employee::getId,
Function.identity()
));
```

- **🧪 Dry Run**:
- **Input**: `[Emp(id=1, name="A"), Emp(id=2, name="B")]`
- `keyMapper` = `Employee::getId` $\rightarrow$ `1, 2`
- `valueMapper` = `Function.identity()` $\rightarrow$ `Emp(1, "A"), Emp(2, "B")`
- `result` $\rightarrow$ `{1: Emp(1, "A"), 2: Emp(2, "B")}`
- **⚙️ How It Works**:
- `Function.identity()` returns the employee object itself as the map value.
- **💡 Interview Insight**: If the source collection contains duplicate IDs, this 2-argument `toMap()` throws `IllegalStateException: Duplicate key`.

---

### 27. Handle Duplicate Names While Converting to Map (Merge Function)

```java
Map<String, Employee> empMap = employees.stream()
.collect(Collectors.toMap(
Employee::getName,
Function.identity(),
(existing, replacement) -> existing // keep first on collision
));
```

- **🧪 Dry Run**:
- **Input**: `[Emp("A", 50k), Emp("A", 70k), Emp("B", 60k)]`
- Duplicate key `"A"` detected
- Merge function `(existing, replacement) -> existing` retains `Emp("A", 50k)`
- `result` $\rightarrow$ `{"A": Emp("A", 50k), "B": Emp("B", 60k)}`
- **⚙️ How It Works**:
- The 3rd argument to `toMap()` is a `BinaryOperator` merge function that resolves collisions when two elements produce the same key.

---

### 28. Find the Employee Whose Salary is Closest to the Average

```java
double avgSalary = employees.stream()
.mapToDouble(Employee::getSalary)
.average()
.orElse(0.0);

Optional<Employee> closest = employees.stream()
.min(Comparator.comparingDouble(e -> Math.abs(e.getSalary() - avgSalary)));
```

- **🧪 Dry Run**:
- **Salaries**: `[40k, 60k, 90k]`
- `avgSalary` = `63.33k`
- Absolute differences:
- 40k: $|40 - 63.33| = 23.33k$
- 60k: $|60 - 63.33| = 3.33k$ (minimum)
- 90k: $|90 - 63.33| = 26.67k$
- `min` $\rightarrow$ `Optional[Employee(60k)]`
- **⚙️ How It Works**:
- Calculates the overall average, then finds the minimum element based on absolute distance $|salary - avgSalary|$.

---

### 29. Create a Distinct List of All Employee Skills

```java
List<String> distinctSkills = employees.stream()
.flatMap(emp -> emp.getSkills().stream())
.distinct()
.toList();
```

- **🧪 Dry Run**:
- **Input Skills**:
- Emp A: `["Java", "SQL"]`
- Emp B: `["Java", "Kafka"]`
- `flatMap` $\rightarrow$ `["Java", "SQL", "Java", "Kafka"]`
- `distinct()` $\rightarrow$ `["Java", "SQL", "Kafka"]`
- **⚙️ How It Works**:
- `flatMap()` flattens each employee's `List<String>` of skills into a single continuous stream of strings, and `distinct()` removes duplicates.

---

### 30. Find the Frequency Count of Every Skill Across All Employees

```java
Map<String, Long> skillCount = employees.stream()
.flatMap(emp -> emp.getSkills().stream())
.collect(Collectors.groupingBy(
Function.identity(),
Collectors.counting()
));
```

- **🧪 Dry Run**:
- `flatMap` $\rightarrow$ `["Java", "SQL", "Java", "Kafka"]`
- `groupingBy(identity, counting())` $\rightarrow$ `{"Java": 2L, "SQL": 1L, "Kafka": 1L}`
- **⚙️ How It Works**:
- Flattens all skills and groups identical skill strings using `Function.identity()`, counting occurrences with `Collectors.counting()`.

---

### 31. Find the Most Common Skill

```java
Optional<Map.Entry<String, Long>> topSkill = employees.stream()
.flatMap(emp -> emp.getSkills().stream())
.collect(Collectors.groupingBy(Function.identity(), Collectors.counting()))
.entrySet().stream()
.max(Map.Entry.comparingByValue());
```

- **🧪 Dry Run**:
- Skill counts: `{"Java": 2L, "SQL": 1L, "Kafka": 1L}`
- `max(comparingByValue())` $\rightarrow$ `Optional[Java=2L]`
- **⚙️ How It Works**:
- Generates the skill frequency map and selects the entry having the maximum count.

---

### 32. Find Employees Who Possess Both "Java" and "Spring Boot" Skills

```java
List<Employee> javaDevs = employees.stream()
.filter(emp -> emp.getSkills().contains("Java") 
&& emp.getSkills().contains("Spring Boot"))
.toList();
```

- **🧪 Dry Run**:
- Emp A: `["Java", "Spring Boot"]` $\rightarrow$ true (both present)
- Emp B: `["Java"]` $\rightarrow$ false (missing Spring Boot)
- Emp C: `["Spring Boot"]` $\rightarrow$ false (missing Java)
- `result` $\rightarrow$ `[Employee(A)]`
- **⚙️ How It Works**:
- Filters employees whose skill collection contains both required target strings.
- **💡 Interview Insight**: If skills list is large, converting employee skills to a `Set<String>` provides $O(1)$ lookup time per skill check instead of $O(K)$ list scanning.

---

## 🔢 Part 3: General Stream Examples & Algorithms (Problems 33 – 48)

---

### 33. Find the Average of a List of Integers

```java
double avg = numbers.stream()
.mapToInt(Integer::intValue)
.average()
.orElse(0.0);
```

- **🧪 Dry Run**:
- **Input**: `[10, 20, 30]`
- `mapToInt` $\rightarrow$ `IntStream: [10, 20, 30]`
- `average()` $\rightarrow$ `OptionalDouble[20.0]`
- `orElse(0.0)` $\rightarrow$ `20.0`
- **⚙️ How It Works**:
- `mapToInt()` unboxes `Integer` wrapper objects into a primitive `IntStream`, providing the `average()` terminal method.

---

### 34. Find the Sum of Even Numbers

```java
int evenSum = numbers.stream()
    .filter(n -> n % 2 == 0)
    .mapToInt(Integer::intValue)
    .sum();
```

- **🧪 Dry Run**:
  - **Input**: `[1, 2, 3, 4, 6]`
  - `filter(even)` $\rightarrow$ `[2, 4, 6]`
  - `mapToInt` $\rightarrow$ `IntStream: [2, 4, 6]`
  - `sum()` $\rightarrow$ `12`
- **⚙️ How It Works**:
  - Placing `filter()` before `mapToInt()` avoids unboxing numbers that will be discarded.

---

### 35. Find the Sum of Squares of Odd Numbers

```java
int oddSquaresSum = numbers.stream()
    .filter(n -> n % 2 != 0)
    .mapToInt(n -> n * n)
    .sum();
```

- **🧪 Dry Run**:
  - **Input**: `[1, 2, 3, 4, 5]`
  - `filter(odd)` $\rightarrow$ `[1, 3, 5]`
  - `mapToInt(n * n)` $\rightarrow$ `[1, 9, 25]`
  - `sum()` $\rightarrow$ `35`
- **⚙️ How It Works**:
  - Filters odd integers, squares each value, and sums them. For large values that may exceed $2^{31}-1$, use `mapToLong(n -> (long) n * n).sum()`.

---

### 36. Find Duplicate Numbers Without Side Effects (Thread-Safe)

```java
List<Integer> duplicates = numbers.stream()
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()))
    .entrySet().stream()
    .filter(e -> e.getValue() > 1)
    .map(Map.Entry::getKey)
    .toList();
```

- **🧪 Dry Run**:
  - **Input**: `[10, 20, 10, 30, 20]`
  - `groupingBy + counting` $\rightarrow$ `{10: 2, 20: 2, 30: 1}`
  - `filter(count > 1)` $\rightarrow$ `[10=2, 20=2]`
  - `map(getKey)` $\rightarrow$ `[10, 20]`
- **⚙️ How It Works**:
  - Builds a frequency map purely functionally without mutating any external state (unlike `filter(n -> !set.add(n))`).
- **💡 Interview Insight**: Using external state mutations inside `filter()` breaks thread safety when running on parallel streams. This grouping approach is 100% thread-safe.

---

### 37. Find the Frequency of Every Number in a List

```java
Map<Integer, Long> frequency = numbers.stream()
    .collect(Collectors.groupingBy(
        Function.identity(),
        Collectors.counting()
    ));
```

- **🧪 Dry Run**:
  - **Input**: `[10, 20, 10, 30]`
  - `groupingBy(identity)` creates buckets for `10`, `20`, `30`
  - `counting()` $\rightarrow$ `{10: 2L, 20: 1L, 30: 1L}`

---

### 38. Find the Second-Highest Distinct Number

```java
Optional<Integer> secondHighest = numbers.stream()
    .distinct()
    .sorted(Comparator.reverseOrder())
    .skip(1)
    .findFirst();
```

- **🧪 Dry Run**:
  - **Input**: `[50, 20, 10, 30, 50]`
  - `distinct()` $\rightarrow$ `[50, 20, 10, 30]`
  - `sorted(desc)` $\rightarrow$ `[50, 30, 20, 10]`
  - `skip(1)` $\rightarrow$ `[30, 20, 10]`
  - `findFirst()` $\rightarrow$ `Optional[30]`
- **⚙️ How It Works**:
  - Deduplicates elements, sorts descending, skips the first (highest) element, and retrieves the second.

---

### 39. Partition Numbers into Even and Odd

```java
Map<Boolean, List<Integer>> partitioned = numbers.stream()
    .collect(Collectors.partitioningBy(n -> n % 2 == 0));

List<Integer> evens = partitioned.get(true);
List<Integer> odds  = partitioned.get(false);
```

- **🧪 Dry Run**:
  - **Input**: `[1, 2, 3, 4, 5]`
  - Predicate evaluation $\rightarrow$ `[false, true, false, true, false]`
  - `result` $\rightarrow$ `{true: [2, 4], false: [1, 3, 5]}`

---

### 40. Remove Duplicates While Preserving Encounter Order

```java
List<Integer> uniqueOrdered = numbers.stream()
    .distinct()
    .toList();
```

- **🧪 Dry Run**:
  - **Input**: `[3, 1, 3, 2, 1]`
  - `distinct()` $\rightarrow$ `[3, 1, 2]`
- **⚙️ How It Works**:
  - For ordered streams (like lists), `distinct()` preserves the encounter order of first appearances.

---

### 41. Find Common Elements Between Two Lists

```java
Set<Integer> secondSet = new HashSet<>(secondList);

List<Integer> common = firstList.stream()
    .filter(secondSet::contains)
    .distinct()
    .toList();
```

- **🧪 Dry Run**:
  - `firstList` = `[1, 2, 3, 4]`
  - `secondList` = `[3, 4, 5]`
  - `secondSet` = `{3, 4, 5}`
  - `filter(secondSet::contains)` $\rightarrow$ `[3, 4]`
  - `result` $\rightarrow$ `[3, 4]`
- **⚙️ How It Works**:
  - Pre-converting the second list to a `HashSet` provides $O(1)$ lookups.
  - Overall time complexity is $O(N + M)$ instead of the quadratic $O(N \times M)$ if using `secondList.contains()`.

---

### 42. Flatten a Nested List of Integers (`List<List<Integer>>`)

```java
List<List<Integer>> nested = List.of(List.of(1, 2), List.of(3, 4));

List<Integer> flattened = nested.stream()
    .flatMap(Collection::stream)
    .toList();
```

- **🧪 Dry Run**:
  - `nested` = `[[1, 2], [3, 4]]`
  - `flatMap` $\rightarrow$ `[1, 2, 3, 4]`
- **⚙️ How It Works**:
  - `flatMap()` unpacks each inner `List` into an individual stream and merges all elements into a single top-level `Stream<Integer>`.

---

### 43. Find the Longest String in a List

```java
Optional<String> longest = words.stream()
    .max(Comparator.comparingInt(String::length));
```

- **🧪 Dry Run**:
  - **Input**: `["cat", "elephant", "tiger"]`
  - Lengths: `[3, 8, 5]`
  - `max(length)` $\rightarrow$ `Optional["elephant"]`
- **⚙️ How It Works**:
  - Compares string instances by length and returns the longest string wrapped in an `Optional`.

---

### 44. Group Strings by Their Length

```java
Map<Integer, List<String>> groupedByLength = words.stream()
    .collect(Collectors.groupingBy(String::length));
```

- **🧪 Dry Run**:
  - **Input**: `["cat", "dog", "tiger", "ant"]`
  - `groupingBy(length)` $\rightarrow$ `{3: ["cat", "dog", "ant"], 5: ["tiger"]}`

---

### 45. Group Strings by Their First Character

```java
Map<Character, List<String>> groupedByFirstChar = words.stream()
    .filter(w -> !w.isEmpty())
    .collect(Collectors.groupingBy(w -> w.charAt(0)));
```

- **🧪 Dry Run**:
  - **Input**: `["apple", "ant", "ball", ""]`
  - `filter(!isEmpty())` $\rightarrow$ `["apple", "ant", "ball"]`
  - `groupingBy(charAt(0))` $\rightarrow$ `{'a': ["apple", "ant"], 'b': ["ball"]}`
- **⚙️ How It Works**:
  - Pre-filtering empty strings prevents `StringIndexOutOfBoundsException`.

---

### 46. Join All Strings Using Commas

```java
String joined = words.stream()
    .collect(Collectors.joining(", "));
```

- **🧪 Dry Run**:
  - **Input**: `["Java", "Spring", "Kafka"]`
  - `joining(", ")` $\rightarrow$ `"Java, Spring, Kafka"`
- **⚙️ How It Works**:
  - Efficiently joins elements without trailing delimiters. Supports prefix and suffix overloads: `Collectors.joining(", ", "[", "]")` $\rightarrow$ `"[Java, Spring, Kafka]"`.

---

### 47. Sort Strings by Length, and Then Alphabetically (Tie-Breaker)

```java
List<String> sorted = words.stream()
    .sorted(Comparator.comparingInt(String::length)
                      .thenComparing(Function.identity()))
    .toList();
```

- **🧪 Dry Run**:
  - **Input**: `["pear", "fig", "apple", "cat"]`
  - Length sort: `[3: (fig, cat), 4: (pear), 5: (apple)]`
  - Alphabetical tie-breaker: `["cat", "fig", "pear", "apple"]`
- **⚙️ How It Works**:
  - `Comparator.comparingInt(String::length)` sorts by length; `thenComparing(Function.identity())` sorts same-length words alphabetically using `String`'s natural ordering.

---

### 48. Find Duplicate Words While Ignoring Case

```java
List<String> duplicates = words.stream()
    .map(w -> w.toLowerCase(Locale.ROOT))
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()))
    .entrySet().stream()
    .filter(e -> e.getValue() > 1)
    .map(Map.Entry::getKey)
    .toList();
```

- **🧪 Dry Run**:
  - **Input**: `["Java", "SQL", "java", "Kafka", "SQL"]`
  - `toLowerCase` $\rightarrow$ `["java", "sql", "java", "kafka", "sql"]`
  - Grouping counts $\rightarrow$ `{"java": 2, "sql": 2, "kafka": 1}`
  - `filter(count > 1)` $\rightarrow$ `["java", "sql"]`
- **⚙️ How It Works**:
  - Normalizes case across all words first, counts frequencies, and retains words that appear more than once.

---

## 🎯 Quick Interview Reminders & Golden Rules

1. **Lazy Execution**: Streams never do any work until a terminal operation (`collect`, `forEach`, `reduce`, `sum`, `findFirst`) is called.
2. **Single-Use Only**: A stream pipeline cannot be reused once operated upon or closed.
3. **`map()` vs `flatMap()`**:
   - `map()` $\rightarrow$ Transforms $1 \rightarrow 1$.
   - `flatMap()` $\rightarrow$ Transforms $1 \rightarrow \text{Many}$ and flattens nested streams.
4. **`groupingBy()` vs `partitioningBy()`**:
   - `groupingBy()` $\rightarrow$ Produces $N$ arbitrary categories.
   - `partitioningBy()` $\rightarrow$ Always produces exactly 2 boolean categories (`true` and `false`).
5. **Primitive Specializations**: Use `IntStream`, `LongStream`, and `DoubleStream` to avoid boxing overhead and get direct access to `.sum()`, `.average()`, `.min()`, `.max()`.
6. **Stateful Operations**: Operations like `sorted()`, `distinct()`, and grouping require buffering state in memory ($O(N)$ memory).
7. **Concurrency Safety**: Never mutate external collections (e.g., `list.add()`) inside stream intermediate operations. Always collect results using thread-safe collectors (`Collectors.toList()`).
8. **Interview Communication**: Always articulate edge cases upfront (e.g., empty streams, null values, duplicate keys, and tie-breaking criteria).
