# Abstract Classes & Interfaces in Java

## 1. What Is an Interface?

An **interface** is a contract that allows two systems to interact with each other without either system needing to know the internal implementation details of the other. In short, it achieves **abstraction**.

* **Example:** If `System 1` needs to work with `System 2`, `System 2` exposes an interface. When `System 1` invokes `obj.fly()`, `System 1` relies solely on the contract and never needs to know how `fly()` is implemented inside `System 2`.

![Interface System Abstraction and Declaration Syntax](diagrams/01_interface_system_abstraction_and_syntax.svg)

### Anatomy of an Interface Declaration

Every interface definition consists of five parts:

1. **Access Modifiers:** Top-level interfaces can only be `public` or package-private (default). They **cannot** be `protected` or `private`.
2. **The `interface` Keyword.**
3. **Interface Name** (by convention `PascalCase`, e.g., `Bird`).
4. **Comma-Separated `extends` Clause (Optional):** An interface can extend one or more parent interfaces (`interface NonFlyingBirds extends Bird, LivingThings`). An interface can **only** `extends` other interfaces—never classes.
5. **Interface Body** `{ ... }`.

```java
public interface Bird {
    public void fly();
}

interface NonFlyingBirds extends Bird, LivingThings {
    public void walk();
    public void breathe();
}
```

---

## 2. Why Do We Need Interfaces?

### 1. 100% Abstraction (Contract Without Implementation)

Interfaces define **what** a class must do without dictating **how** to do it. Each implementing class provides its own concrete execution details:

```java
public interface Bird {
    public void fly(); // Pure contract: no implementation body
}

public class Eagle implements Bird {
    @Override
    public void fly() {
        System.out.println("Eagle fly");
    }
}
```

### 2. Runtime Polymorphism

Multiple classes can implement the same interface with different behaviors. Through a single interface reference type, the JVM dynamically dispatches the concrete method at runtime:

```java
public class Hen implements Bird {
    @Override
    public void fly() {
        System.out.println("Hen fly");
    }
}

public class Main {
    public static void main(String[] args) {
        Bird obj1 = new Eagle();
        Bird obj2 = new Hen();

        obj1.fly(); // Dynamically invokes Eagle.fly() -> "Eagle fly"
        obj2.fly(); // Dynamically invokes Hen.fly()   -> "Hen fly"
    }
}
```

### 3. Multiple Inheritance (Solving the Diamond Problem)

Java forbids a class from extending multiple parent classes because of the **Diamond Problem**: if `class A` and `class B` both inherit from `Animal` and both define `void sound()` (or `void m1()`), then `class C extends A, B` creates compiler ambiguity over which `m1()` implementation to invoke.

Interfaces eliminate this ambiguity because abstract interface declarations carry no conflicting method implementations—the implementing class `C` provides a single explicit body:

![Animated Runtime Polymorphism and Solving the Diamond Problem](diagrams/02_polymorphism_and_diamond_problem_animated.svg)

```java
public interface A {
    void m1();
}

public interface B {
    void m1();
}

public class C implements A, B {
    @Override
    public void m1() {
        System.out.println("Resolved cleanly by C");
    }
}
```

### 4. Shared Behavior Across Unrelated Classes

Unrelated classes that do not belong to a common parent hierarchy can still share a uniform capability contract:

```java
interface Flyable {
    void fly();
}

class Bird     implements Flyable { public void fly() { System.out.println("Bird flies");     } }
class Airplane implements Flyable { public void fly() { System.out.println("Airplane flies"); } }
class Superman implements Flyable { public void fly() { System.out.println("Superman flies"); } }
```

All three can then be handled polymorphically via `List<Flyable>` even though `Bird`, `Airplane`, and `Superman` share no class lineage.

### 5. Pure Contract Without State Baggage

Unlike abstract classes, an interface forces zero inherited instance fields or unrelated helper methods onto implementers—it defines strictly the required contract.

---

## 3. Interface Rules: Methods, Constants, Access & Nested Interfaces

![Interface Internals: Methods, Constants, Implementation & Nested Interfaces](diagrams/03_interface_rules_methods_fields_nested.svg)

### Methods Inside an Interface

* All standard method declarations inside an interface are implicitly **`public` and `abstract`**, whether written explicitly or omitted (`void m1();` is identical to `public abstract void m1();`).
* Interface methods **cannot be declared `final`**, because implementers are required to override them and `final` forbids overriding.
* *(Java 8+ added `default` and `static` methods with bodies for backward compatibility; Java 9 added `private` helper methods inside interfaces.)*

### Fields Inside an Interface

* All variables declared inside an interface are implicitly **`public static final` constants** (`int MAX_HEIGHT = 2000;` becomes `public static final int MAX_HEIGHT = 2000;`).
* Interface fields cannot be `private` or `protected`, must be initialized at declaration, and cannot be reassigned afterward.

### Overriding Access Modifiers & Implementation Rules

* **Visibility Strictness Ladder** (most restrictive to most accessible):
  `private` (class only) $\to$ `default` / package-private (same package) $\to$ `protected` (same package + subclasses everywhere) $\to$ `public` (everywhere).
* An overriding method **cannot reduce visibility** (cannot use a stricter access specifier). Because interface methods are always `public`, implementing classes **must** declare those overridden methods `public`.
* A **concrete** class implementing an interface must implement **every** unimplemented method in that interface hierarchy.
* An **`abstract`** class implementing an interface is allowed to implement only **partial** methods and leave the rest for its concrete subclass:

```java
public interface A {
    void m1();
    void m2();
}

public abstract class B implements A {
    @Override
    public void m1() {
        System.out.println("Hi");
    }

    public abstract void m3();
}

public class C extends B {
    @Override
    public void m2() { } // Remaining method from interface A

    @Override
    public void m3() { } // Abstract method from parent class B
}
```

* Note: An **abstract class can implement an interface**, whereas an **interface cannot extend or implement a class**.

### Nested Interfaces

An interface can be declared inside another interface or inside a class to group logically related contracts:

1. **Nested inside an interface:** Must be `public` (implicitly `public` if omitted).
2. **Nested inside a class:** May use **any** access modifier (`public`, `protected`, package-private, or `private`).
3. **Independent implementation:** Implementing the outer interface does **not** require implementing the inner interface (and vice versa), though a class may choose to implement both.

```java
// 1. Nested interface inside an interface
public interface Bird {
    void canFly();

    public interface NonFlyingBird {
        void canRun();
    }
}

public class Eagle implements Bird {
    @Override
    public void canFly() { }
}

public class Ostrich implements Bird.NonFlyingBird {
    @Override
    public void canRun() { }
}

// Implementing both outer and nested interfaces independently:
public class SomeBird implements Bird, Bird.NonFlyingBird {
    @Override
    public void canFly() { }

    @Override
    public void canRun() { }
}

// Usage in main():
Bird.NonFlyingBird obj = new Ostrich();
obj.canRun();
```

```java
// 2. Nested interface inside a class (supports protected / private / default / public)
public class BirdHolder {
    protected interface NonFlyingBird {
        void canRun();
    }
}

public class Penguin implements BirdHolder.NonFlyingBird {
    @Override
    public void canRun() { }
}
```

---

## 4. Abstract Classes: Purpose & Capabilities

> An **abstract class** is used when a concept is **real enough to serve as a common parent** (sharing state, constructors, and partial logic), yet **too incomplete to be instantiated directly** (`new Shape()` makes no sense).

![Why Abstract Classes Exist: State, Partial Sharing & IS-A vs CAN-DO](diagrams/04_abstract_class_concepts_and_http_example.svg)

### Why Regular Classes Fall Short

```java
abstract class Shape {
    abstract double area(); // No default body; subclasses are forced to implement

    void display() {        // Shared logic written once for all subclasses
        System.out.println("Area is: " + area());
    }
}

class Circle extends Shape {
    double radius;
    Circle(double r) { this.radius = r; }

    @Override
    double area() { return Math.PI * radius * radius; }
}

class Rectangle extends Shape {
    double l, b;
    Rectangle(double l, double b) { this.l = l; this.b = b; }

    @Override
    double area() { return l * b; }
}
```

Calling `new Shape()` fails at compile time, while `Shape s1 = new Circle(5); s1.display();` reuses `display()` cleanly.

### Four Capabilities Interfaces Cannot Provide

1. **Constructors for Common State Initialization:**
   ```java
   abstract class Animal {
       String name;
       int age;

       Animal(String name, int age) {
           this.name = name;
           this.age = age;
       }
   }

   class Dog extends Animal {
       Dog(String name, int age) {
           super(name, age); // Reuses parent initialization cleanly
       }
   }
   ```
   Interfaces cannot have constructors.

2. **Mutable Instance Variables (Per-Object State):**
   Each `Animal` or `HttpRequest` instance holds its own mutable `name`, `age`, `url`, or `token`. Interface fields are always `static final` constants shared globally across all implementations.

3. **Partial Implementation with Stateful Shared Helpers:**
   ```java
   abstract class HttpRequest {
       String url;
       String token;

       HttpRequest(String url, String token) {
           this.url = url;
           this.token = token;
       }

       void addAuthHeader() { System.out.println("Adding token: " + token); }
       void logRequest()    { System.out.println("Calling: " + url); }

       abstract void sendRequest(); // Varies per HTTP verb
   }

   class GetRequest extends HttpRequest {
       GetRequest(String url, String token) { super(url, token); }
       @Override void sendRequest() { System.out.println("GET " + url); }
   }

   class PostRequest extends HttpRequest {
       PostRequest(String url, String token) { super(url, token); }
       @Override void sendRequest() { System.out.println("POST " + url); }
   }
   ```

4. **Non-Public Access Control (`protected`, package-private, `private`):**
   Abstract classes can hide internal fields and helper methods using `protected` or `private`, whereas standard interface abstract methods are always `public`.

### The Real-World Distinction: `IS-A` vs `CAN-DO`

* **Abstract Class (`IS-A`):** Defines what an object **is** (`Dog extends Animal` — `Dog` *is an* `Animal`).
* **Interface (`CAN-DO`):** Defines what an object **can do** (`Bird implements Flyable`, `Plane implements Flyable`). Since a class can only extend one parent identity yet implement many capabilities, both tools complement each other.

---

## 5. Abstract Class vs Interface Comparison

![Abstract Class vs Interface Comparison and Decision Guide](diagrams/05_abstract_class_vs_interface_table.svg)

---

## 6. Case Study: Template Method Design Pattern (Behavioral)

In behavioral design patterns, objects collaborate cleanly while keeping responsibilities well distributed. The **Template Method Pattern** is the textbook showcase for using an **abstract class** instead of an interface:

* **Goal:** Require all subclasses to execute a **fixed sequence of steps**, while allowing each subclass to supply its **own custom logic** for individual steps.
* **Why an abstract class is required:** An abstract parent holds a `final` template method (concrete skeleton that child classes cannot override or reorder) alongside `abstract` hook methods (customized by each subclass). This requires partial implementation rather than 100% pure abstraction.

![Animated Template Method Pattern: PaymentFlow Dry Run](diagrams/06_template_method_pattern_animated.svg)

### Real-World Example: `PaymentFlow`

```java
public abstract class PaymentFlow {

    public abstract void validateRequest();
    public abstract void debitAmount();
    public abstract void calculateFees();
    public abstract void creditAmount();

    // Template Method: `final` guarantees subclasses follow the exact step order
    public final void sendMoney() {
        validateRequest(); // Step 1
        debitAmount();     // Step 2
        calculateFees();   // Step 3
        creditAmount();    // Step 4
    }
}

public class PayToFriend extends PaymentFlow {
    @Override
    public void validateRequest() {
        System.out.println("Validate logic of PayToFriend");
    }

    @Override
    public void debitAmount() {
        System.out.println("Debit the Amount logic of PayToFriend");
    }

    @Override
    public void calculateFees() {
        System.out.println("0% fees charged");
    }

    @Override
    public void creditAmount() {
        System.out.println("Credit the full amount");
    }
}

public class PayToMerchantFlow extends PaymentFlow {
    @Override
    public void validateRequest() {
        System.out.println("Validate logic of PayToMerchantFlow");
    }

    @Override
    public void debitAmount() {
        System.out.println("Debit the Amount logic of PayToMerchantFlow");
    }

    @Override
    public void calculateFees() {
        System.out.println("2% fees charged");
    }

    @Override
    public void creditAmount() {
        System.out.println("Credit the remaining amount");
    }
}

public class Client {
    public static void main(String[] args) {
        PaymentFlow obj = new PayToFriend();
        obj.sendMoney();
    }
}
```

### Data Pipeline Example: `DataProcessor`

```java
abstract class DataProcessor {

    // Template method: order is fixed
    final void process() {
        readData();
        processData(); // Subclass supplies custom parsing logic
        saveData();
    }

    void readData() { System.out.println("Reading data..."); }
    void saveData() { System.out.println("Saving data..."); }

    abstract void processData();
}

class CSVProcessor extends DataProcessor {
    @Override void processData() { System.out.println("Processing CSV..."); }
}

class JSONProcessor extends DataProcessor {
    @Override void processData() { System.out.println("Processing JSON..."); }
}
```

Calling `new CSVProcessor().process()` prints:
1. `Reading data...`
2. `Processing CSV...`
3. `Saving data...`

---

### Key Takeaway

> Use an **interface** when unrelated classes share a **capability (`CAN-DO`)**, require multiple inheritance, or need a 100% pure contract. Use an **abstract class** when related classes share **state, constructors, common helper methods, or a fixed Template Method execution skeleton (`IS-A`)**.
