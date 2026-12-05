# Java Constructors & Memory Management



## 1. Constructors — Core Definition & Rules

A **Constructor** is a special block/member in a class with three defining properties:

- **Purpose:** Used to create an instance and **initialize instance variables**.
- **Signature Rules:** Has the **exact same name as the class**, and **no explicit return type**.
- **Modifier Restrictions:** A constructor **cannot** be `static`, `final`, `abstract`, or `synchronized`.

---

## 2. Why Constructors Have These Rules

![Constructor Rules and Modifier Restrictions](01_constructor_rules_why.svg)

### Q1. Why is the constructor name the same as the class name?
Consider creating an object:

```java
class Emp {
    int empId;
    // constructor
    Emp() { }
}

// Object creation:
Emp obj = new Emp();
```

- The `new` keyword tells Java at runtime: *"allocate memory and call the constructor"*.
- Giving the constructor the **exact same name as the class** makes it unambiguous and easy for the compiler/JVM to identify.
- **Note:** It is completely valid syntax in Java to write a **method** whose name is the same as the class name (e.g., `int Emp() { return 1; }`), though it is discouraged as poor practice.

### Q2. Why does a constructor have no return type?
- A constructor does not declare a return type because Java **implicitly** returns the newly created class instance itself.
- Having **no return type** is how Java distinguishes a constructor from a regular method:

```java
class Emp {
    Emp() { }       // No return type -> Constructor (easy to identify)

    Emp Emp() {     // Has a return type (Emp) -> Method, NOT a constructor!
        return new Emp();
    }
}
```

- For regular methods that return nothing, you must explicitly put `void`; omitting the return type on a member named after the class marks it as a constructor.

### Q3. Why can't a constructor be `final`?
- In Java, marking a method `final` means **subclasses cannot override that method**.
- Now consider inheritance:

```java
class Emp {
    Emp() { }
}

class Manager extends Emp {
    // Manager inherits methods and variables from Emp.
    // Does Manager inherit Emp()? NO!
}
```

- Suppose hypothetically `Manager` *did* inherit `Emp()`. Inside `class Manager`, the class name is `Manager`, which does **not** match `Emp()`. Therefore, `Manager` would treat `Emp()` as a regular method (requiring a return type), **not** as a constructor.
- Because a constructor **cannot be inherited**, it **cannot be overridden**. Since overriding a constructor is already impossible, declaring it `final` serves no purpose and is disallowed.

### Q4. Why can't a constructor be `abstract`?
- An `abstract` method has no body (it is only declared, not defined), and the **child class** provides its implementation.
- Because constructors are **not inherited**, a child class can never override or provide an implementation for a parent's constructor. Therefore, a constructor cannot be `abstract`.

### Q5. Why can't a constructor be `static`?
- A constructor's primary job is to initialize **instance variables** for a specific object.
- If a constructor were `static`, it would belong to the class rather than an instance — meaning it could access **only `static` variables** and could **not** access instance variables.
- Additionally, a `static` constructor could not call `super()` to initialize the parent part of an instance.

### Q6. Can we define a constructor inside an `interface`?
- **No.** In an `interface`, we only provide method declarations (contracts); the implementing class (e.g., `class Manager implements Emp`) provides the implementations and state.
- Because we **cannot instantiate an interface** (`new Emp()` is illegal), there is no object creation and no instance state to initialize — hence no need for a constructor.

---

## 3. Types of Constructors

![Types of Constructors in Java](02_constructor_types_overview.svg)

1. **Default Constructor:**
   - When you do **not** define any constructor in a class, the Java compiler automatically inserts a default no-argument constructor.
   - It initializes instance variables to their default values (`0`, `false`, `null`, etc.).
2. **No-Arg Constructor:**
   - Same signature as the default constructor, except **written manually** by the programmer:

   ```java
   class Emp {
       Emp() {
           // manually defined no-arg constructor
       }
   }
   ```

3. **Parameterized Constructor:**
   - Accepts parameters to initialize instance variables with caller-supplied values:

   ```java
   class Emp {
       int id;
       String name;

       Emp(int id, String name) {
           this.id = id;
           this.name = name;
       }
   }
   ```

   - **Important Rule:** Once you manually define **any** constructor (such as a parameterized one), the compiler does **not** add the default constructor automatically.

   Rest 3 see down.
4. **Constructor Overloading**
5. **Private Constructor**
6. **Constructor Chaining (`this()` and `super()`)**

---

## Constructor Overloading, Private Constructor & Chaining (`this()` / `super()`)

### Constructor Overloading
Defining **multiple constructors in the same class** with different parameter lists.
*(Note: There is **nothing** like "constructor overriding" in Java because constructors cannot be inherited.)*

```java
class Emp {
    int id;
    String name;

    Emp() { }

    Emp(String name) {
        this.id = -123;
        this.name = name;
    }

    Emp(int id, String name) {
        this.id = id;
        this.name = name;
    }
}
```

### Private Constructor (Controlled Instantiation)
Marking a constructor `private` prevents any code **outside the class** from instantiating it directly (`new Emp()` fails outside `Emp`). Only the class itself can create instances, typically exposed through a `public static` factory method:

```java
class Emp {
    private Emp() { }

    public static Emp createInstance() {
        return new Emp();
    }
}

// Usage from outside:
Emp obj = Emp.createInstance();
```

- **Why must `createInstance()` be `static`?** Before calling this method, **no `Emp` object exists** outside the class. Because you cannot invoke an instance method without an object, the factory method **must** be `static` so it can be called directly via the class name (`Emp.createInstance()`).

### Constructor Chaining (`this(...)`) & Parent Initialization (`super(...)`)

![Constructor Chaining and Super Flow](03_constructor_chaining_this_super.svg)

#### Same-Class Chaining using `this(...)`
One constructor invokes another constructor in the **same class**:

```java
class Emp {
    int id;
    String name;

    Emp() {                    // 1
        this(10);
    }

    Emp(int id) {              // 2
        this("MK", id);
    }

    Emp(String name, int id) { // 3
        this.name = name;
        this.id = id;
    }
}
```

- Calling `new Emp()` triggers Constructor 1 → delegates to Constructor 2 (`this(10)`) → delegates to Constructor 3 (`this("MK", 10)`), which assigns `name` and `id`.

#### Inheritance & `super(...)` (Parent Constructor Runs First)
When a subclass extends a superclass:

```java
public class Person {
    int id;

    Person(int id) {
        this.id = id;
    }
}

public class Manager extends Person {
    int age;

    Manager(int id, int age) {
        super(id);       // note: lowercase 's' in super
        this.age = age;
    }
}
```

- Whenever a child object is created, **the parent class constructor executes first**, and **then** the child class constructor body executes.
- If you write an empty child constructor `Manager() { }`, the compiler implicitly inserts `super();` as its first line to call the parent's no-arg constructor.
- **Explicit `super(...)` rule:** If the parent class defines a parameterized constructor (and has no no-arg constructor), the child class **must explicitly call `super(args)`** as its first constructor statement.

---

## 5. JVM Memory Management: Stack vs Heap

The JVM manages two primary regions of RAM during execution: **Stack** and **Heap** (plus Non-Heap **Metaspace**).

![Stack vs Heap Overview and Comparison](04_stack_vs_heap_overview.svg)

### Stack Memory Key Rules
- Stores **temporary local variables** and creates a separate **stack frame** (memory block) for every method invocation.
- Stores **primitive data types** directly (e.g., `int var = 10`).
- Stores **object references** (the memory address pointing to the actual object in the Heap).
- **Thread-Private:** Every thread gets its own Stack; all threads share **one single Heap**.
- **Scope-Bound:** Variables are visible only within their scope; as soon as a variable or method goes out of scope, its stack memory is **immediately deleted** (LIFO order).
- **Overflow:** When the Stack gets completely full (e.g., infinite recursion), the JVM throws **`java.lang.StackOverflowError`**.

---

## 6. Memory Dry Run (`Mem` Class Execution Trace)

Trace the exact state of Stack, Heap, and String Pool for the following program:

```java
1.  public class Mem {
2.      public static void main(String args[]) {
3.          int var = 10;
4.          Person obj = new Person();
5.          String str = "abc";
6.          Mem obj1 = new Mem();
7.          obj1.test(obj);
8.      }
9.      private void test(Person obj) {
10.         Person obj1 = obj;
11.         String str = "24";
12.         String s1 = new String("24");
13.     }
14. }
```

### Animated Build-Up Before Step 1 (Lines 2–6): How Addresses & Links Are Created

Before reaching Line 7 (`obj1.test(obj);`), watch how each line allocates objects in Heap/String Pool, writes their memory addresses into Stack slots, and draws reference links:

![Animated Dry Run Before Step 1](05a_memory_animated_before_step1.svg)

- **Line 2 (`main()` starts):** `main()` stack frame is pushed onto the Stack.
- **Line 3 (`int var = 10;`):** Primitive value `10` is stored directly inside `main()` on the Stack (no Heap address needed).
- **Line 4 (`Person obj = new Person();`):** `Person` object is allocated in Heap at `@0x10A0`; `obj` stores `0x10A0` and links to `Person`.
- **Line 5 (`String str = "abc";`):** `"abc"` is placed inside the **String Pool** (inside Heap) at `@0x20B4`; `str` stores `0x20B4` and links to `"abc"`.
- **Line 6 (`Mem obj1 = new Mem();`):** `Mem` object is allocated in Heap at `@0x30C8`; `obj1` stores `0x30C8` and links to `Mem`.

### Step 1: State Before Line 7 (`obj1.test(obj);`)

![Memory Dry Run Step 1](05_memory_dry_run_step1.svg)

- `main()` stack frame holds:
  - `var = 10` (primitive value directly in Stack).
  - `obj` → points to the `Person` object in Heap (`@0x10A0`).
  - `str` → points to `"abc"` inside the **String Pool** (located inside Heap, `@0x20B4`).
  - `obj1` → points to the `Mem` object in Heap (`@0x30C8`).

### Step 2: State Before Line 13 (Inside `test()`, after Line 12) & Method Exit Cleanup

![Animated Dry Run Step 2 and Cleanup](06a_memory_animated_step2_cleanup.svg)

![Memory Dry Run Step 2](06_memory_dry_run_step2.svg)

- Calling `obj1.test(obj)` pushes a new **`test()` stack frame** on top of `main()`:
  - **Parameter `obj`** receives a copy of the reference address (`0x10A0`) pointing to the **same `Person` object**.
  - **`Person obj1 = obj;`** creates local reference `obj1` storing the same address (`0x10A0`) pointing to that same `Person` object.
  - **`String str = "24";`** creates `"24"` inside the **String Pool** (`@0x20D0`) and points `test.str` (`0x20D0`) to it.
  - **`String s1 = new String("24");`** explicitly allocates a **new `String` object outside the String Pool** in the regular Heap (`@0x40E2`, because of `new`), and points `s1` (`0x40E2`) to it.
- **Line 13 (`}` closing `test()`):** The `test()` stack frame is popped and all its references (`obj`, `obj1`, `str`, `s1`) are deleted.
- **Line 8 (`}` closing `main()`):** The `main()` stack frame is popped and all remaining stack references (`var`, `obj`, `str`, `obj1`) are deleted.
- **What about the Heap objects left behind?** The `"24"`, `"abc"`, `new String("24")`, `Mem`, and `Person` objects now have **no references** pointing to them — the **Garbage Collector (GC)** cleans them up.

---

## 7. Garbage Collector (GC) & Types of References

### Automatic Memory Management
- **Garbage Collector (GC)** deletes all unreferenced objects from the Heap to reclaim memory.
- GC runs **periodically** and is **controlled by the JVM**.
- Calling `System.gc()` sends a manual request to run GC, **but the JVM does NOT guarantee** that GC will run when requested.
- Thus, Java provides **Automatic Memory Management** driven by the JVM's GC.

### Types of References

![Strong, Weak, and Soft References](07_reference_types_comparison.svg)

1. **Strong Reference** *(Default)*:
   - `Person obj = new Person();` (`obj` is the reference in Stack; `new Person()` is the object in Heap).
   - Tells GC: *"Do not delete this object — someone is actively using it."* Collected only when no strong reference points to it.
2. **Weak Reference**:
   - `WeakReference<Person> weakObj = new WeakReference<>(new Person());` (uses the predefined `WeakReference` class).
   - As soon as **GC runs**, it collects the object **even if `weakObj` still references it** (assuming no strong reference exists). After collection, `weakObj.get()` returns `null`.
3. **Soft Reference**:
   - A special type of weak reference (`SoftReference<Person>`) where GC deletes the object **only if memory is urgently needed** (i.e., almost no space left on the Heap).
   - *(In everyday application code, Strong references are used almost everywhere; Weak and Soft references are specialized tools for caches/metadata.)*

---

## 8. Heap Divisions & Non-Heap Metaspace

![Heap Generations and Metaspace Architecture](08_heap_metaspace_architecture.svg)

- **Heap Memory** is split into **2 main generations**:
  1. **Young Generation** — further divided into **3 regions**:
     - **Eden:** Where all newly created objects are initially allocated.
     - **S0 & S1 (Survivor Spaces):** Hold objects that survive Young Gen GC cycles.
  2. **Old Generation (Tenured Generation)** — holds long-lived and large objects that have survived multiple GC cycles.
- **Non-Heap: Metaspace** *(outside the Heap)*:
  - Stores **class variables** (`static` variables/references).
  - Stores **class metadata** (class structure, method definitions).
  - Stores **constants** (`static final` variables).
  - **Java 7 vs Java 8+:** Before Java 8 (Java 7 and earlier), this area was called **Permanent Generation (`PermGen`)** and lived **inside the Heap**. From Java 8 onwards, it was replaced by **Metaspace** in **Non-Heap** native memory.

---

## 9. Minor GC & Promotion Dry Run

![Minor GC Aging and Promotion Dry Run](09_gc_minor_major_dry_run.svg)

### Step-by-Step Trace (Threshold Age = 3)
1. **Initial State:** 5 newly created objects (`O1, O2, O3, O4, O5`) are placed in **Eden**.
2. **1st Minor GC (Mark & Sweep):**
   - Suppose `O2` and `O5` have no references → GC marks and deletes them.
   - Surviving objects (`O1, O3, O4`) are moved to **S0 (Survivor Space 0)** with **age = 1**. This Young Gen collection is called **Minor GC**.
   - Next, `O6` and `O7` are created and placed in **Eden**.
3. **2nd Minor GC (Alternating `S0 ↔ S1`):**
   - Suppose `O7` (in Eden) and `O4` (in S0) lose their references → Mark & Sweep deletes them across Heap.
   - Previously `S0` was filled; now surviving objects move into **S1** (alternating survivor spaces): `O6` (age **1**), `O1` (age **2**), `O3` (age **2**).
   - **Key Rule:** At any time after GC runs, **Eden** and one of **`S0` or `S1`** are completely free!
4. **3rd Minor GC & Promotion to Old Generation:**
   - Suppose `O8` and `O9` are created in **Eden**, and references to `O8` and `O3` are deleted → GC marks and deletes `O8` and `O3`.
   - Remaining survivors move from `Eden` and `S1` back into **`S0`**: `O6` (age **2**), `O9` (age **1**), and `O1` (age **3**).
   - Since **`O1` reached Threshold Age = 3**, `O1` is **promoted to Old Generation**.

### Minor GC vs Major GC
- **Minor GC:** Runs in **Young Generation**; runs **more frequently**.
- **Major GC:** Runs in **Old Generation**; runs **less frequently** (Old Gen holds large/long-lived objects that stay alive for a long time).

---

## 10. GC Algorithms & Compaction

![Mark and Sweep vs Compaction](10_mark_sweep_compaction.svg)

1. **Mark & Sweep Algorithm:**
   - Marks unreachable objects and deletes them.
   - **Drawback:** Leaves **fragmented empty gaps** scattered between surviving objects (`O1`, `O3`, `O4`). A large incoming object may fail to find a contiguous block even when total free space is enough.
2. **Mark & Sweep with Compaction:**
   - After deleting unreferenced objects (`O2, O5, O6`), GC **compacts** surviving objects (`O1, O3, O4`) together side-by-side.
   - **Advantage:** All remaining free memory becomes one **contiguous linear block**, allowing large objects to be allocated cleanly.

---

## 11. Versions / Types of Garbage Collectors

![Garbage Collector Versions Comparison](11_gc_versions_comparison.svg)

1. **Serial GC:**
   - Uses only **1 GC thread**.
   - **Disadvantage:** Slow and expensive — when GC runs, **all application threads pause** (*Stop-the-World*), causing frequent pauses and degrading application speed.
2. **Parallel GC (`||el GC`):**
   - **Default GC in Java 8**.
   - Uses **multiple GC threads**, reducing pause time and making collection faster (still pauses application threads during GC).
3. **Concurrent Mark & Sweep (CMS):**
   - Designed so GC threads and application threads work **concurrently** to minimize pause time.
   - **Drawbacks:** The JVM tries its best to run concurrently, **but gives NO guarantee**, **and performs NO memory compaction**.
4. **G1 GC (Garbage-First):**
   - Application threads and GC threads run concurrently with predictable pause targets **and performs Memory Compaction**.
   - **Result:** **Throughput increases**, **pause time decreases**, and **latency decreases**.
