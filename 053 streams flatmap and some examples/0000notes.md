# `flatMap()` Code Examples (10 Common Scenarios)

#### 1. Flatten Nested List (`List<List<Integer>>` $\rightarrow$ `List<Integer>`)
```java
List<List<Integer>> list = Arrays.asList(
    Arrays.asList(1, 2),
    Arrays.asList(3, 4),
    Arrays.asList(5)
);

List<Integer> result = list.stream()
    .flatMap(List::stream)
    .collect(Collectors.toList());

// Output: [1, 2, 3, 4, 5]
// Explanation: Each inner list is converted to a stream and all are merged into one.
```

#### 2. Comma-Separated Strings $\rightarrow$ All Individual Words
```java
List<String> data = Arrays.asList("one, two", "three, four", "five");

List<String> words = data.stream()
    .flatMap(s -> Arrays.stream(s.split(",\\s*")))
    .collect(Collectors.toList());

// Output: [one, two, three, four, five]
// Explanation: Each comma-separated string is split into an array, converted to a stream, and flattened.
```

#### 3. List of Sentences $\rightarrow$ All Characters
```java
List<String> sentences = Arrays.asList("hi", "bye");

List<String> chars = sentences.stream()
    .flatMap(s -> s.chars() // returns IntStream
        .mapToObj(c -> String.valueOf((char) c)))
    .collect(Collectors.toList());

// Output: [h, i, b, y, e]
// Explanation: Each string is converted to an IntStream of characters, mapped to String objects, and merged.
```

#### 4. List of Numbers $\rightarrow$ All Their Factors
```java
List<Integer> numbers = Arrays.asList(4, 6, 8);

List<Integer> factors = numbers.stream()
    .flatMap(n -> IntStream.rangeClosed(1, n)
        .filter(i -> n % i == 0)
        .boxed())
    .collect(Collectors.toList());

// Output: [1, 2, 4, 1, 2, 3, 6, 1, 2, 4, 8]
// Explanation: For each number, a stream of its divisors is generated and merged.
```

#### 5. List of Words $\rightarrow$ All Character Permutations
```java
List<String> words = Arrays.asList("ab", "cd");

List<String> perms = words.stream()
    .flatMap(w -> permutation(w).stream())
    .collect(Collectors.toList());

// Output: [ab, ba, cd, dc]
// Explanation: permutation(String s) returns List<String> of all character permutations; flatMap merges them.
```

#### 6. Nested Objects (`List<Employee>` $\rightarrow$ All Email Addresses)
```java
class Employee {
    String name;
    List<String> emails;
    Employee(String name, List<String> emails) { this.name = name; this.emails = emails; }
}

List<Employee> emps = Arrays.asList(
    new Employee("A", Arrays.asList("a1@gmail.com", "a2@gmail.com")),
    new Employee("B", Arrays.asList("b1@gmail.com"))
);

List<String> emails = emps.stream()
    .flatMap(e -> e.emails.stream())
    .collect(Collectors.toList());

// Output: [a1@gmail.com, a2@gmail.com, b1@gmail.com]
// Explanation: Extracts each employee's list of emails and merges them into a single list.
```

#### 7. File Paths $\rightarrow$ Extract All File Names
```java
List<String> paths = Arrays.asList("C:/a/b.txt", "D:/c/d.txt", "E:/e/f.txt");

List<String> files = paths.stream()
    .flatMap(p -> Stream.of(p.split("/")))
    .filter(s -> s.contains("."))
    .collect(Collectors.toList());

// Output: [b.txt, d.txt, f.txt]
// Explanation: Splits each path by "/", flattens parts, and filters items containing a dot.
```

#### 8. Flatten Nested Lists $\rightarrow$ Unique Distinct Words
```java
List<List<String>> data = Arrays.asList(
    Arrays.asList("apple", "banana"),
    Arrays.asList("banana", "cherry"),
    Arrays.asList("apple", "date")
);

List<String> unique = data.stream()
    .flatMap(List::stream)
    .distinct()
    .collect(Collectors.toList());

// Output: [apple, banana, cherry, date]
// Explanation: Flattens all sublists into a single stream and eliminates duplicates via distinct().
```

#### 9. List of Numbers $\rightarrow$ Digits of Each Number
```java
List<Integer> numbers = Arrays.asList(12, 345, 6);

List<Integer> digits = numbers.stream()
    .flatMap(n -> String.valueOf(n).chars()
        .map(c -> c - '0')
        .boxed())
    .collect(Collectors.toList());

// Output: [1, 2, 3, 4, 5, 6]
// Explanation: Converts each number into characters, converts ASCII to numeric digits, and flattens.
```

#### 10. `List<Order>` $\rightarrow$ All Product Names
```java
class Product { String name; Product(String name) { this.name = name; } }
class Order { String orderId; List<Product> products; Order(String id, List<Product> p) { this.orderId = id; this.products = p; } }

List<Order> orders = Arrays.asList(
    new Order("01", Arrays.asList(new Product("Pen"), new Product("Book"))),
    new Order("02", Arrays.asList(new Product("Pencil")))
);

List<String> productNames = orders.stream()
    .flatMap(o -> o.products.stream())
    .map(p -> p.name)
    .collect(Collectors.toList());

// Output: [Pen, Book, Pencil]
// Explanation: Extracts product streams from each order, flattens, then maps to product name.
```


---
##  Top 10 Common Stream Coding Patterns (Interview Quick-Lookup)

1. **Find 2nd Highest Number / Salary**:
   ```java
   list.stream().distinct().sorted(Comparator.reverseOrder()).skip(1).findFirst();
   ```
2. **Frequency of Characters in String**:
   ```java
   str.chars().mapToObj(c -> (char) c)
      .collect(Collectors.groupingBy(c -> c, Collectors.counting()));
   ```
3. **Find Duplicate Elements in a List**:
   ```java
   Set<Integer> seen = new HashSet<>();
   list.stream().filter(n -> !seen.add(n)).distinct().toList();
   ```
4. **Group by Department & Find Max Salary**:
   ```java
   employees.stream().collect(Collectors.groupingBy(
       Employee::getDept,
       Collectors.maxBy(Comparator.comparing(Employee::getSalary))
   ));
   ```
5. **Flatten a List of Lists**:
   ```java
   listOfLists.stream().flatMap(Collection::stream).toList();
   ```
6. **Partition Numbers into Even and Odd**:
   ```java
   numbers.stream().collect(Collectors.partitioningBy(n -> n % 2 == 0));
   ```
7. **Check Conditions across All Elements**:
   ```java
   boolean allAdults = users.stream().allMatch(u -> u.getAge() >= 18);
   ```
8. **Convert `List<String>` to `Map<String, Integer>` (Word $\rightarrow$ Length)**:
   ```java
   words.stream().collect(Collectors.toMap(s -> s, String::length));
   ```
9. **Sum / Average of Filtered Objects**:
   ```java
   employees.stream().filter(e -> "IT".equals(e.getDept())).mapToDouble(Employee::getSalary).average();
   ```
10. **Sort a Map by Value**:
    ```java
    map.entrySet().stream()
       .sorted(Map.Entry.<String, Integer>comparingByValue().reversed())
       .collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue, (e, n) -> e, LinkedHashMap::new));
    ```

