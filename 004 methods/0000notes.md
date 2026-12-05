

## 1. Method Declaration Anatomy & Access Specifiers

```java
public int sum(int a, int b) throws Exception {
    // method body
}
```

![Method Declaration Anatomy and Access Specifiers](01_method_anatomy_and_access_modifiers.svg)

### Components of a Method Declaration
1. **Access Specifier:** Controls visibility across classes and packages:
   - **`public`:** Accessible from any class in any package.
   - **`private`:** Accessible only by methods inside the **same class**.
   - **`protected`:** Accessible by other classes in the **same package**, or by **subclasses** in a different package.
   - **`default` (package-private):** Applied when no specifier is written; accessible only by classes in the **same package**.
   - *What is a package?* A logical grouping of related classes (for example, a `Sales` package containing all sales-related classes).

   ```java
   package SaleDebt;

   public class Invoice {
       protected void setInvoice() { }
   }
   ```
   - Inside the `SaleDebt` package, `setInvoice()` can be accessed anywhere.
   - Outside `SaleDebt`, regular classes cannot access it — **except a subclass** of `Invoice`, which can still access `protected` methods across packages.

2. **Return Type:** Specifies the data type returned by the method (or `void` if it returns nothing).
3. **Method Name:** Should be a **verb**, start with a lowercase letter, and use **camelCase** for multiple words (e.g., `sum`, `setInvoice`).
4. **Parameters:** Input variables declared inside parentheses `(int a, int b)` for use inside the method body.
5. **Exception Declaration (`throws Exception`):** Indicates whether the method may throw checked exceptions:

   ```java
   void m() throws Exception { }
   ```
   - Any method calling `m()` must handle the exception (using `try-catch`) or propagate it with `throws`.

---

## 2. Types of Methods

![7 Types of Methods in Java](02_method_types_overview.svg)

1. **System-Defined Method:** Built-in methods shipped with JRE libraries (e.g., `Math.abs()`).
2. **User-Defined Method:** Custom methods written by the programmer.
3. **Overloaded Method:** Multiple methods sharing the same name within the same class.
4. **Overridden Method:** Subclass redefining a method inherited from its parent class.
5. **Static Method:** Class-level method shared across all instances.
6. **Final Method:** Method locked against overriding in subclasses.
7. **Abstract Method:** Bodyless method declared in an `abstract` class to be implemented by subclasses.

---

## 3. Overloaded vs Overridden Methods

- **Overloading (Static / Compile-Time Polymorphism):**
  - Multiple methods with the **same name** in the **same class**.
  - Overloaded methods are differentiated **on the basis of their parameter/argument list ONLY** (number, type, or order of parameters — never return type alone).
- **Overriding (Dynamic / Runtime Polymorphism):**
  - Subclass provides its own implementation for a method defined in its parent class.
  - Using `@Override` is optional, but it is a strong best practice so the compiler verifies the signature matches.

![Animated Dispatch: Overriding vs Static Method Hiding](03_overriding_dynamic_dispatch_animated.svg)

### Runtime Resolution (Right-to-Left Lookup)
```java
Person doc = new Doctor();
doc.setName();
```
- The JVM resolves `doc.setName()` **right to left** (`new Doctor()` → runtime object type):
  - If `setName()` is defined inside `Doctor`, `Doctor`'s implementation runs.
  - Otherwise, it executes the parent `Person`'s implementation.

---

## 4. `static` Methods — Rules, Method Hiding & When to Use Them

Just as a `static` variable belongs to the class rather than an individual object, a `static` method is associated with the **class itself**.

```java
class A {
    void m1() { }
    static void m2() { }
}

A obj1 = new A();
A obj2 = new A();
A.m2(); // invoked directly via class name
```

![Animated Guide: How static Methods Work and When to Use Them](04_static_method_memory_and_rules_animated.svg)

### 4 Core Rules of `static` Methods
1. **Associated with the class**, not with individual objects.
2. **Can be called directly by class name** (`A.m2()`).
3. **Cannot access non-static (instance) variables or methods directly:**
   - Instance variables and methods belong to individual objects, whereas `static` belongs only to the class. Without an object reference, a `static` method has no way to know *which* object's instance method or variable to use.

   ```java
   public class Calculation {
       int stkPrice = 20;

       public static int getPrice() {
           // print();  // ✕ Compile error: cannot call non-static print() directly

           Calculation obj = new Calculation();
           obj.print(); // ✓ Valid: called through an explicit object
           return 0;
       }

       public void print() {
           System.out.println("Hi");
       }
   }
   ```

4. **Cannot be overridden:**
   - Method overriding relies on **Dynamic Binding** (resolving the object at runtime).
   - `static` methods use **Compile-Time Binding** (bound directly to the class).

   ```java
   public class Person {
       static void profession() {
           System.out.println("CSE");
       }
   }

   public class Doctor extends Person {
       static void profession() {
           System.out.println("doc");
       }
   }

   public class Main {
       public static void main(String[] args) {
           Person.profession(); // "CSE"
           Doctor.profession(); // "doc"
       }
   }
   ```
   - `Doctor.profession()` simply **hides** `Person.profession()` within `Doctor` (**Method Hiding**) — no dynamic overriding occurs.

### When Should a Method Be Declared `static`?
1. Methods that **do not modify object state**.
2. **Utility methods** that use no instance variables and compute **only on their arguments** (e.g., Factory design pattern helpers).

```java
public class Calculation {
    static int cost = 20;
    int price = 40;

    // ✓ Can be static: computes only on parameters, touches no instance state
    public static int sum(int a, int b) {
        return a + b;
    }

    // ✕ CANNOT be static: modifies instance variable `price`
    public int sum2(int a, int b) {
        price = a + b;
        cost = price;
        return price;
    }
}
```
- **Why must `sum2()` stay non-static?** Even if two separate objects (`obj1.sum2(3, 4)` and `obj2.sum2(5, 6)`) ran, sharing `static` state would overwrite `cost` across objects. Never declare a method `static` when it reads or modifies instance variables.

---

## 5. `final` & `abstract` Methods

![Final Method vs Abstract Method](05_final_and_abstract_methods.svg)

- **`final` Method:** A method whose implementation **cannot be changed in a child class** — meaning it **cannot be overridden**.
- **`abstract` Method:** Declared without a body inside an **`abstract` class**, and **implemented in the child class**:

```java
public abstract class Person {
    public abstract int compute();
}

public class Doctor extends Person {
    @Override
    public int compute() {
        return 10 * 10;
    }
}
```

---

## 6. Variable Arguments (`Varargs`)

When you do not know in advance how many arguments a caller will pass — and writing overloaded versions for every possible argument count is impractical — use **Variable Arguments (`...`)**, which accepts arguments as a list/array.

![Variable Arguments Syntax and Rules](06_varargs_syntax_and_rules.svg)

```java
public int sum(int ... var) {
    int res = 0;
    for (int v : var) {
        res += v;
    }
    return res;
}

// Valid calls:
sum(3);          // 3
sum(3, 4, 5);    // 12
```

### Strict Rules for Varargs
1. **Only 1 varargs parameter** may be present in a method signature.
2. **It must be the last parameter** in the parameter list — preventing ambiguity about which passed argument belongs to which parameter.
