# Java Variables, Data Types & Immutability

## 1. Variables, Naming Rules & Type System

A **variable** is a named container in memory used to store data values (for example, `int var = 32;`).

* **Statically Typed:** Every variable must have a declared type fixed at compile time (`int`, `String`, `Emp`, etc.).
* **Strongly Typed:** Java enforces strict type compatibility on assignments and expressions (incompatible conversions fail to compile unless explicitly cast).

### Variable Naming Rules & Conventions

1. Must start with a letter (`A–Z`, `a–z`), underscore (`_`), or dollar sign (`$`).
2. After the first character, names can contain Unicode letters and digits.
3. Cannot be a Java reserved keyword (`class`, `int`, `static`, `final`, etc.).
4. Identifiers are **case-sensitive** (`count` and `Count` are distinct variables).
5. **Constants (`static final`)** use `UPPER_SNAKE_CASE`: e.g., `static final int JAIPUR = 2;`.
6. **Variables & fields** use `camelCase`: e.g., `boolean jaipurCity = true;`.

---

## 2. Data Types: 8 Primitives vs Reference Types

Java classifies every variable into one of **8 primitive types** or **4 reference types** (`Class`, `String`, `Interface`, `Array`).

![Variable Types and 8 Primitives Table](diagrams/01_variable_types_and_primitives.svg)

### Important Primitive Details

* **Signed Two's Complement Range ($-2^{n-1}$ to $2^{n-1} - 1$):**
  * Integer primitives (`byte`, `short`, `int`, `long`) use the most significant bit as the sign bit (`0` for non-negative, `1` for negative).
  * Why is the maximum positive value $2^{n-1} - 1$ instead of $2^{n-1}$? Because `0` occupies one pattern on the non-negative side (e.g., for 4-bit signed numbers: `0000` is `0`, `0011` is `+3`, while `1101` is `-3` because $-8 + 4 + 1 = -3$; for `byte`, range is `-128` to `+127`).
* **`char` (2 bytes, unsigned UTF-16):**
  * Range is `0` to `65535` (no negative `char` values).
  * Assigning an integer literal maps to its Unicode/ASCII code point: `char upper = 65;` yields `'A'`, and `char lower = 97;` yields `'a'`.
* **Default Values Rule:**
  * Default values (`0`, `0L`, `0.0f`, `0.0d`, `\u0000`, `false`, `null`) are assigned **only to class/instance member variables** (`static` or instance fields).
  * Uninitialized **local variables** inside methods have no default value and trigger a compile-time error if read before assignment.
* **Literals & Precision:**
  * `long` literals use an `L` suffix: `long count = 100L;`.
  * `float` literals require an `f`/`F` suffix: `float price = 63.20f;` (`63.20` without `f` defaults to `double`).
  * `boolean` represents a logical true/false state (`1` bit of information, JVM-dependent memory alignment; defaults to `false`).
  * Binary floating-point types (`float`/`double`) cannot represent certain base-10 fractions accurately (for example, `0.3f - 0.2f` does not equal exact `0.1f`); use `BigDecimal` for exact decimal or monetary calculations.

---

## 3. Type Conversion, Promotion & Four Kinds of Variables

![Type Conversion, Promotion, and 4 Kinds of Variables](diagrams/02_type_conversion_and_kinds_of_vars.svg)

### Widening (Automatic / Implicit)

Converting a smaller type to a larger compatible type happens automatically with no cast (`byte` $\to$ `short` $\to$ `int` $\to$ `long` $\to$ `float` $\to$ `double`, and `char` $\to$ `int`):

```java
byte x = 10;
int intVar = x;       // Automatic widening: byte -> int

int var = 10;
long varLong = var;   // Automatic widening: int -> long
```

### Downcasting (Explicit Narrowing)

Converting a larger type to a smaller type can lose data or overflow, so Java requires an explicit cast:

```java
long big = 100L;
// int small = big;          // Compile error: possible lossy conversion from long to int
int small = (int) big;       // Explicit cast works

int val = 128;
byte b = (byte) val;         // Overflow wrap-around (128 exceeds byte max 127) -> -128
```

### Automatic Type Promotion in Expressions

* Byte/short/char arithmetic operands are automatically promoted to `int`:
  ```java
  byte a = 127;
  byte b = 1;
  // byte sum = a + b;         // Compile error: a + b produces int
  byte sum = (byte) (a + b);   // Explicit cast wraps around to -128
  ```
* Mixed-type expressions promote to the widest operand's type:
  ```java
  int a = 34;
  double d = 20d;
  double result = a + d;       // int + double promotes to double (54.0)
  int truncated = (int) (a + d); // Explicit cast yields 54
  ```

### Four Kinds of Variables

```java
public class Emp {
    int v1;                 // 1. Instance / Member variable (each object gets its own copy)
    static int v2 = 100;    // 2. Static / Class variable (shared once by class Emp.v2)

    public void compute(int a, int b) { // 4. Parameters (a, b) scoped to compute()
        int v3 = 100;                   // 3. Local variable (must be initialized before use)
        System.out.println(v1 + v2 + v3 + a + b);
    }

    public static void main(String[] args) {
        Emp e1 = new Emp();
        Emp e2 = new Emp();
        e1.v1 = 50;         // Updates only e1's instance field; e2.v1 stays 0
        Emp.v2 = 200;       // Shared across both e1 and e2
    }
}
```

---

## 4. IEEE 754 Floating-Point Storage & Precision Loss

Why does `(double) 0.7f` print `0.699999988079071` instead of `0.7`? Java stores `float` and `double` using the **IEEE 754 binary floating-point standard**.

![Animated IEEE 754 32-Bit Float Encoding](diagrams/03_ieee754_float_animated.svg)

* **32-bit `float` layout:** `1` Sign bit (`0` = positive, `1` = negative) + `8` Exponent bits (Bias = `127`, mapping signed exponents `[-127..128]` into unsigned `[0..255]`) + `23` Mantissa (fractional) bits with an implicit leading `1.`.
* **64-bit `double` layout:** `1` Sign bit + `11` Exponent bits (Bias = `1023`) + `52` Mantissa bits.
* **Exact binary fraction (`4.125f`):**
  1. Convert to binary: $4.125_{10} = 100.001_2 = 1.00001 \times 2^2$.
  2. Biased exponent: $127 + 2 = 129 = \text{10000001}_2$.
  3. Mantissa (after implicit `1.`): `00001000000000000000000`.
  4. Reverse decoding: $(-1)^0 \times (1 + 2^{-5}) \times 2^2 = 1.03125 \times 4 = 4.125$ (exact).
* **Repeating binary fraction (`0.7f`):**
  1. Convert to binary: $0.7_{10} = 0.10110011001100110\dots_2 = 1.011001100110\dots \times 2^{-1}$.
  2. Biased exponent: $127 + (-1) = 126 = \text{01111110}_2$.
  3. Because the fraction repeats infinitely in base 2, rounding to 23 mantissa bits introduces a tiny error. Widening to `double` reveals the stored value: `0.699999988079071`.

> [!TIP]
> **Exact Decimal Arithmetic:**
> Never use `float` or `double` for money or exact decimal precision checks. Always construct `new BigDecimal("0.7")` (passing a `String`, not a `double` literal) or `BigDecimal.valueOf(0.7)`.

---

## 5. Reference Variables & Pass-by-Value

Variables of reference types (`Class`, `String`, `Interface`, `Array`) do **not** store the object's fields directly in the Stack slot — they store a **reference (memory address handle)** pointing to the object allocated on the Heap.

![Animated Reference Variables and Pass-by-Value](diagrams/04_reference_pass_by_value_animated.svg)

```java
class Emp {
    int id;
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }
}

public class PassByValueDemo {
    public static void main(String[] args) {
        Emp e = new Emp();
        e.setId(10);

        modify(e);
        System.out.println(e.getId()); // Prints 20!

        Emp obj = e;                   // Copies reference address to obj (points to same Heap object)
        System.out.println(obj.getId()); // Prints 20
    }

    static void modify(Emp emp) {
        emp.setId(20); // Mutates the shared Heap object at the copied address
        // Reassigning emp = new Emp(); here would ONLY retarget local parameter emp, not caller's e!
    }
}
```

* **Java is strictly pass-by-value:** Passing `e` to `modify(Emp emp)` copies the Stack address value (e.g., `@123`) into the parameter `emp`.
* Through that copied handle, `emp.setId(20)` mutates the shared Heap object, whereas reassigning `emp = new Emp()` only changes `modify`'s local variable without affecting `e` in `main()`.

---

## 6. String Constant Pool (SCP) & `==` vs `.equals()`

Because `String` is immutable and heavily reused, the JVM maintains a dedicated **String Constant Pool (SCP)** inside the Heap to intern string literals.

![Animated String Constant Pool and == vs .equals()](diagrams/05_string_pool_equals_vs_double_eq_animated.svg)

```java
String s1 = "hello";             // Literal placed in String Constant Pool (@123)
String s2 = "hello";             // Literal reused from SCP (@123)
String s3 = new String("hello"); // Forces a distinct String object on general Heap (@456)

System.out.println(s1 == s2);      // true  (both references hold @123)
System.out.println(s1.equals(s2)); // true  (same characters)

System.out.println(s1 == s3);      // false (@123 != @456)
System.out.println(s1.equals(s3)); // true  (String overrides equals() for character content)
```

---

## 7. `equals()` and `hashCode()` Contract

### Default Behavior in `java.lang.Object`

Before overriding `equals()` and `hashCode()`, consider how both behave by default if a class does **not** override them:

1. **Default `equals(Object obj)`**
   ```java
   public boolean equals(Object obj) {
       return (this == obj);
   }
   ```
   * Pure **reference equality** (memory address check using `==`).
   * Returns `true` **only if** both references point to the exact same heap object (`this == obj`). Two distinct `new` instances with identical field values return `false`.

2. **Default `hashCode()`**
   ```java
   public native int hashCode();
   ```
   * **Identity hash code** generated natively by the JVM (`native`), typically derived independently of the object's mutable fields and retrievable via `System.identityHashCode(obj)`.
   * Distinct instances receive different identity hashes by default.

![Object equals/hashCode Default Behavior and Official Contract](diagrams/06_equals_hashcode_contract_table.svg)

> **Key Takeaway:**
> By default, the Java contract is **not** broken: `o1.equals(o2)` is `true` only when `o1 == o2` (same instance), which guarantees `o1.hashCode() == o2.hashCode()`. The contract breaks only when you override `equals()` to check field values without overriding `hashCode()`.

---

### How Hash-Based Collections Work Internally (`HashMap` / `HashSet`)

A `HashMap` stores key-value pairs inside an internal array of buckets (`Node<K,V>[] table`). When you call `map.get(key)` or `map.put(key, value)`, Java executes a **2-Step Lookup**:

1. **Step 1 — Bucket Selection (Fast $O(1)$ via `hashCode`):**
   ```java
   int hash = key.hashCode() ^ (key.hashCode() >>> 16);
   int bucketIndex = hash & (table.length - 1);
   ```
   Java jumps directly to `table[bucketIndex]`.
2. **Step 2 — Exact Match (Traverse bucket via `equals`):**
   Inside that bucket (a linked list or balanced tree), Java compares the target key against existing node keys:
   ```java
   if (e.hash == hash && (e.key == key || key.equals(e.key))) {
       return e.value;
   }
   ```

![Animated HashMap 2-Step Lookup: Broken vs Fixed Contract](diagrams/07_hashmap_lookup_and_broken_contract_animated.svg)

### What Happens When the Contract Is Broken?

#### Scenario A: Overriding `equals()`, but FORGETTING `hashCode()`

* Default `Object.hashCode()` produces hashes based on object identity, so two logically equal instances compute **different hash codes** and land in **different buckets**.
* `HashMap.get(s2)` checks the wrong bucket and returns `null`, even though an equal key is already in the map.
* `HashSet` stores duplicate logical elements.

```java
import java.util.HashMap;
import java.util.Map;

class BrokenStudent {
    int id;
    String name;

    BrokenStudent(int id, String name) {
        this.id = id;
        this.name = name;
    }

    // Overrode equals() ONLY:
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof BrokenStudent)) return false;
        BrokenStudent other = (BrokenStudent) o;
        return this.id == other.id && this.name.equals(other.name);
    }
    // Did NOT override hashCode()!
}

public class HashCodeBugDemo {
    public static void main(String[] args) {
        Map<BrokenStudent, String> map = new HashMap<>();

        BrokenStudent s1 = new BrokenStudent(101, "Mohit");
        BrokenStudent s2 = new BrokenStudent(101, "Mohit");

        map.put(s1, "Passed");

        System.out.println("Are s1 and s2 equal? " + s1.equals(s2)); // true
        System.out.println("s1 hashCode: " + s1.hashCode());         // e.g. 1933863327
        System.out.println("s2 hashCode: " + s2.hashCode());         // e.g. 112810359 (DIFFERENT!)

        // SILENT BUG:
        System.out.println("map.get(s2): " + map.get(s2));           // null! (FAILED!)
    }
}
```

#### Scenario B: Overriding `hashCode()`, but FORGETTING `equals()`

* Equal objects compute the same hash code and land in the same bucket, but default `Object.equals()` inside the bucket performs `this == obj`.
* `map.get(new Student(101, "Mohit"))` still returns `null` unless the caller passes the exact same instance reference.

### The Correct Implementation

Always override both methods using the **exact same set of business-critical fields**:

```java
import java.util.Objects;

class CorrectStudent {
    private final int id;
    private final String name;

    public CorrectStudent(int id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public boolean equals(Object o) {
        // 1. Reflexive check
        if (this == o) return true;
        // 2. Null and class type check
        if (o == null || getClass() != o.getClass()) return false;
        // 3. Field comparison
        CorrectStudent other = (CorrectStudent) o;
        return this.id == other.id && Objects.equals(this.name, other.name);
    }

    @Override
    public int hashCode() {
        // Must use the EXACT SAME fields used in equals()
        return Objects.hash(id, name);
    }
}
```

> [!TIP]
> **Modern Java 14+ Record Alternative:**
> Declaring `public record Student(int id, String name) {}` automatically generates a contract-compliant `equals()`, `hashCode()`, and `toString()`.

> [!WARNING]
> **The Mutable Key Trap:**
> Always keep `HashMap` keys **immutable**! Mutating a key field after insertion changes its `hashCode()`, stranding the entry in its old bucket so future lookups fail to find it.

---

## 8. `String` vs `StringBuilder` vs `StringBuffer`

### The Underlying Problem: String Immutability

In Java, `String` is **immutable**: once created in memory, its character sequence cannot be modified.

```java
String s = "Hello";
s = s + " World"; // Does NOT alter "Hello" in place!
```

1. `"Hello"` is placed in the **String Constant Pool (SCP)**.
2. `" World"` is placed in the **SCP**.
3. A brand new `String` object `"Hello World"` is allocated in the **Heap**, and `s` is updated to point to it while `"Hello"` remains untouched.

Inside loops, repeated concatenation creates thousands of throwaway `String` objects:

```java
String result = "";
for (int i = 0; i < 10000; i++) {
    result += i; // Creates 10,000 temporary String objects in Heap!
}
```

To eliminate that churn, Java provides **mutable** character sequence classes: `StringBuffer` (synchronized, thread-safe) and `StringBuilder` (unsynchronized, fastest).

![String vs StringBuilder vs StringBuffer Comparison and Decision Guide](diagrams/08_string_vs_builder_vs_buffer_table.svg)

### Internal Memory & Buffer Resizing

![String Immutability vs StringBuilder In-Place Buffer and Growth](diagrams/09_string_immutability_vs_builder.svg)

Both `StringBuilder` and `StringBuffer` store characters in an internal resizable array (`char[]` in Java 8, compact `byte[]` since Java 9):

* Default initial capacity: **16 characters**.
* When an `append()` overflows current capacity, the buffer allocates a larger array and copies existing data using:

$$\text{New Capacity} = (\text{Old Capacity} \times 2) + 2$$

* Pre-sizing avoids reallocation copies when total length is predictable: `new StringBuilder(1000);`.

### Major Gotcha: `StringBuilder` & `StringBuffer` Do NOT Override `equals()`

```java
StringBuilder sb1 = new StringBuilder("Java");
StringBuilder sb2 = new StringBuilder("Java");

System.out.println(sb1 == sb2);      // false (different references)
System.out.println(sb1.equals(sb2)); // false! (Uses Object.equals -> reference check ==)

String s1 = "Java";
String s2 = "Java";
System.out.println(s1.equals(s2));   // true (String compares character contents)
```

How to compare contents of two `StringBuilder` objects properly:

```java
// Option 1: Convert to String first
boolean isEqual = sb1.toString().equals(sb2.toString()); // true

// Option 2: Use compareTo (available since Java 11)
boolean isSame = sb1.compareTo(sb2) == 0; // true
```

---

## 9. Does the `final` Keyword Make an Object Immutable?

> **Short Answer: NO.**
> The `final` keyword creates an **unmodifiable reference**, NOT an **immutable object**.

### Reference vs Object (Stack vs Heap)

![final Reference vs Immutable Object and Quick Summary](diagrams/10_final_reference_vs_immutability.svg)

* **`final` reference:** Locks the arrow on the Stack so the variable cannot be reassigned to a different Heap address.
* **Immutable object:** Locks the fields and internal data stored inside the Heap object itself so its state can never change after construction.

> [!NOTE]
> **Analogy:**
> A `final` reference is like a leash permanently tied to one dog's collar: you cannot swap it onto a different dog (reassignment is forbidden), yet that dog can still bark, eat, or change state freely.

#### Example 1: `final` with Collections

```java
final List<String> fruits = new ArrayList<>();

// Mutating the underlying list object is ALLOWED:
fruits.add("Apple");
fruits.add("Mango");
fruits.remove(0);

// Reassigning the variable is BLOCKED:
// fruits = new ArrayList<>(); // COMPILE ERROR: cannot assign a value to final variable fruits
```

#### Example 2: `final` with a Custom Class

```java
class Person {
    private String name;
    public Person(String name) { this.name = name; }
    public void setName(String name) { this.name = name; }
    public String getName() { return name; }
}

public class Main {
    public static void main(String[] args) {
        final Person p = new Person("Mohit");

        // Internal state can still mutate:
        p.setName("Rohit");

        // Reference reassignment fails:
        // p = new Person("Ankit"); // COMPILE ERROR: cannot assign a value to final variable p
    }
}
```

---

### What Actually Makes an Object Truly Immutable?

![5 Golden Rules of True Immutability and Record Shallow Trap](diagrams/11_five_rules_true_immutability.svg)

1. **Make the class `final`:** Prevents subclasses from overriding methods to leak or mutate state (or use `private` constructors with static factory methods).
2. **Make all fields `private` and `final`:** Prevents external direct access and allows only one-time initialization.
3. **Provide no setter/mutator methods:** Disallows post-construction state mutation.
4. **Defensive copy in constructors:** Never store caller-provided mutable objects (`Date`, `List`, arrays, custom objects) directly — copy them into internal storage.
5. **Defensive copy in getters:** Never expose internal mutable references — return copies or unmodifiable views (`Collections.unmodifiableList(...)`, `List.copyOf(...)`).

#### Flawed ("Fake") Immutability vs Truly Immutable Class

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

// FLAWED: Caller and getter both hold mutable List references!
public final class FakeImmutableEmployee {
    private final String name;
    private final List<String> skills;

    public FakeImmutableEmployee(String name, List<String> skills) {
        this.name = name;
        this.skills = skills; // BUG 1: Stores caller's mutable List directly
    }

    public String getName() { return name; }
    public List<String> getSkills() { return skills; } // BUG 2: Leaks internal mutable List
}
```

```java
// TRULY IMMUTABLE: Defensive copy on input + unmodifiable output
public final class TrulyImmutableEmployee {
    private final String name;
    private final List<String> skills;

    public TrulyImmutableEmployee(String name, List<String> skills) {
        this.name = name;
        this.skills = (skills == null)
                ? Collections.emptyList()
                : new ArrayList<>(skills); // Defensive copy on input
    }

    public String getName() {
        return name; // String is already immutable
    }

    public List<String> getSkills() {
        return Collections.unmodifiableList(skills); // Prevents mutation via getter
    }
}
```

### Shallow Immutability in Java 14+ `record`s

```java
public record Team(String teamName, List<String> members) {}
```

> [!WARNING]
> Java records guarantee **shallow immutability** only: `members` cannot be reassigned, yet calling `team.members().add("New User")` still mutates the underlying list unless defensively copied in a compact constructor:
> ```java
> public record Team(String teamName, List<String> members) {
>     public Team {
>         members = List.copyOf(members); // Deeply unmodifiable snapshot
>     }
> }
> ```

### Why `final` Fields Matter in Concurrency (Java Memory Model)

* When an object containing `final` fields finishes construction without leaking `this`, the **Java Memory Model (JMM)** enforces a freeze memory barrier at the end of the constructor.
* Other threads reading a reference to that object are guaranteed to observe properly initialized values for all `final` fields without requiring `synchronized` or `volatile`.
