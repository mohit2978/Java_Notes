# Classes in Java — Part 1 (Class Types, Nested Classes, Generics)

> **Scope of this page:** concrete & abstract classes, superclass/subclass and `Object`, all four kinds of nested classes, and generic classes (generic methods, raw types, bounded types, wildcards, type erasure).
> POJO, enum, final, singleton, immutable and wrapper classes continue in **`007 classes2`**. Interfaces in depth: **`008`**. More on generics: **`037 generics and wildcard`**.

### Contents
1. [Types of classes](#1-types-of-classes)
2. [Concrete class](#2-concrete-class)
3. [Abstract class](#3-abstract-class)
4. [Superclass, subclass and `Object`](#4-superclass-subclass-and-object)
5. [Nested classes](#5-nested-classes)
6. [Generic classes](#6-generic-classes)
7. [Interview questions](#7-interview-questions)
8. [Predict-the-output drills](#8-predict-the-output-drills)

---

## 1. Types of Classes

![Types of classes](class_types.svg)

| # | Type | One-line meaning | Page |
| :--- | :--- | :--- | :--- |
| 1 | Concrete | Can be instantiated with `new`; every method has a body | 006 |
| 2 | Abstract | Declared `abstract`; may leave methods unimplemented; cannot `new` it | 006 |
| 3 | Super / sub | `class B extends A`: B is the subclass, A the superclass | 006 |
| 4 | `Object` | Root of every class hierarchy | 006 |
| 5 | Nested | Class inside a class: static nested, member inner, local inner, anonymous | 006 |
| 6 | Generic | Class with a type parameter, e.g. `Print<T>` | 006 |
| 7 | POJO | Plain fields + getters/setters, no framework baggage | 007 |
| 8 | Enum | Fixed set of named constants | 007 |
| 9 | Final | Cannot be extended | 007 |
| 10 | Singleton | Only one instance can exist | 007 |
| 11 | Immutable | State never changes after construction | 007 |
| 12 | Wrapper | Object versions of primitives (`Integer`, `Double`…) | 003 |

---

## 2. Concrete Class

A class you can create objects of with `new`.

* **All** its methods have implementations (it may inherit and implement abstract ones).
* It can extend a class and/or implement interfaces.
* A top-level class can only be `public` or package-private (no modifier).

```java
interface Shape {
    double area();
}

class Rectangle implements Shape {           // concrete: implements every abstract method
    private final double w, h;

    Rectangle(double w, double h) { this.w = w; this.h = h; }

    @Override
    public double area() { return w * h; }
}

public class ConcreteDemo {
    public static void main(String[] args) {
        Shape s = new Rectangle(3, 4);
        System.out.println(s.area());        // 12.0
    }
}
```

---

## 3. Abstract Class

![Concrete, abstract, interface](abstraction_spectrum.svg)

* Declared with the `abstract` keyword. It provides anywhere from **0% to 100% abstraction** (hiding *how* something works from the caller).
* Can contain **abstract methods** (no body) **and** normal methods, fields, constructors and static members.
* **Cannot be instantiated**, but you can hold a subclass object in an abstract-class reference.
* A subclass must implement every remaining abstract method, **or** be abstract itself (and pass the job down).
* Abstract classes are **extended** (`extends`); interfaces are **implemented** (`implements`).

```java
abstract class Car {
    int mileage;

    Car(int mileage) { this.mileage = mileage; }   // abstract classes can have constructors

    abstract void brake();
    abstract void clutch();

    void info() { System.out.println("mileage = " + mileage); }  // normal method
}

abstract class LuxuryCar extends Car {             // still abstract: adds more abstraction
    LuxuryCar(int mileage) { super(mileage); }

    abstract void dualBrakeSystem();

    @Override
    void clutch() { System.out.println("auto clutch"); }   // implements one of Car's methods
}

class Bmw extends LuxuryCar {                      // concrete: implements what's left
    Bmw() { super(12); }

    @Override void brake() { System.out.println("BMW brake"); }
    @Override void dualBrakeSystem() { System.out.println("BMW dual brakes"); }
}

public class AbstractDemo {
    public static void main(String[] args) {
        Car car = new Bmw();          // parent reference, child object
        car.brake();
        car.clutch();
        car.info();
        // Car c = new Car(5);        // compile error: Car is abstract
    }
}
```

**Output**
```text
BMW brake
auto clutch
mileage = 12
```

> **Abstract class vs interface (short version):** an abstract class can hold state (fields) and constructors and you can extend only one. An interface has no instance state and a class can implement many. Details in `008`.

---

## 4. Superclass, Subclass and `Object`

![Object is the root](object_root.svg)

* `class B extends A`: **A** is the superclass (parent), **B** the subclass (child).
* Every class ultimately extends **`java.lang.Object`**. If you don't write `extends`, the compiler adds `extends Object`.
* Therefore an `Object` reference can hold **any** object, and every object has `Object`'s methods:

| Method | Default behaviour | Usually overridden? |
| :--- | :--- | :--- |
| `toString()` | `ClassName@hexHash` | Yes |
| `equals(Object)` | Same reference (`==`) | Yes, together with `hashCode()` |
| `hashCode()` | Identity-based number | Yes, with `equals()` |
| `getClass()` | Runtime class (`final`, cannot override) | No |
| `clone()` | Shallow copy, needs `Cloneable` | Rarely |
| `wait()`, `notify()`, `notifyAll()` | Thread coordination (see `022`) | No (`final`) |
| `finalize()` | Deprecated since Java 9 | No |

```java
class Person { }
class Car { }

public class ObjectDemo {
    public static void main(String[] args) {
        Object o1 = new Person();               // allowed: Object is everyone's parent
        Object o2 = new Car();

        System.out.println(o1.getClass().getSimpleName());   // Person  (runtime type)
        System.out.println(o2.getClass().getSimpleName());   // Car
        System.out.println(o1 instanceof Person);            // true
        System.out.println(o1.equals(new Person()));         // false (default equals is ==)
    }
}
```

---

## 5. Nested Classes

![Nested class family](nested_classes.svg)

A **nested class** is a class declared inside another class.

* **Why:** if class B is only used by class A, putting B inside A groups related code, keeps B hidden (`private`), and gives B access to A's members.
* **Static nested class**: declared `static`. Belongs to the outer **class**, needs no outer object.
* **Inner class** (non-static nested): belongs to an outer **object**. Three kinds:
  * **Member inner**: declared at field level.
  * **Local inner**: declared inside a method or block.
  * **Anonymous inner**: no name; declared and instantiated in one expression.
* Unlike top-level classes, nested classes can be `private` or `protected`: they are **members** of the outer class.

| | Static nested | Member inner | Local inner | Anonymous |
| :--- | :--- | :--- | :--- | :--- |
| Where declared | Class body, `static` | Class body | Method / block | Inside an expression |
| Needs outer object? | No | Yes | Yes (if in an instance method) | Yes (if in an instance method) |
| Sees outer instance fields? | No (only static) | Yes | Yes | Yes |
| Sees local variables? | n/a | n/a | Effectively final ones | Effectively final ones |
| Access modifiers | Any | Any | **None** allowed | None |
| Created with | `new Outer.Nested()` | `outer.new Inner()` | `new Local()` inside the block | `new Type() { ... }` |
| Compiled name | `Outer$Nested` | `Outer$Inner` | `Outer$1Local` | `Outer$1` |

### 5.1 Static nested class

![Static nested vs inner](static_vs_inner.svg)

```java
class OuterClass {
    int variable = 10;            // belongs to each OuterClass object
    static int var2 = 20;         // belongs to the class

    static class NestedClass {
        public void print() {
            System.out.println("var2 = " + var2);      // ✔ static member
            // System.out.println(variable);           // ✘ compile error: no outer object
        }
    }

    private static class Secret {                      // private nested: only OuterClass can use it
        void print() { System.out.println("secret"); }
    }

    void display() {
        new Secret().print();                           // allowed inside OuterClass
    }
}

public class StaticNestedDemo {
    public static void main(String[] args) {
        OuterClass.NestedClass obj = new OuterClass.NestedClass();   // no OuterClass object needed
        obj.print();
        new OuterClass().display();
        // new OuterClass.Secret();   // ✘ compile error: Secret is private
    }
}
```

**Output**
```text
var2 = 20
secret
```

> Real-world use: builders (`Pizza.Builder`), `Map.Entry`, helper/holder classes such as the Bill Pugh singleton (`007`).

### 5.2 Member inner class

* Has access to **all** members of the outer class, including private ones.
* Each inner object is tied to one outer object (hidden `Outer.this` reference), so you need an outer object first: `outer.new Inner()`.

```java
class OuterClass {
    private int v1 = 10;
    static int v2 = 20;

    class InnerClass {
        int v1 = 99;                                   // shadows the outer v1

        public void print() {
            System.out.println(v1 + v2);                // 119 (inner v1 + v2)
            System.out.println(OuterClass.this.v1 + v2); // 30  (outer v1 + v2)
        }
    }
}

public class MemberInnerDemo {
    public static void main(String[] args) {
        OuterClass outer = new OuterClass();
        OuterClass.InnerClass inner = outer.new InnerClass();   // needs the outer object
        inner.print();
    }
}
```

**Output**
```text
119
30
```

> Since Java 16, inner classes may also declare `static` members (before that only `static final` constants were allowed).

### 5.3 Local inner class

![Local inner class scope](local_inner_scope.svg)

* Declared inside a method, constructor, `if`, loop or any block.
* **No access modifier** (`public`, `private`, `protected`, `static` are all compile errors); it may be `final` or `abstract`.
* Exists only inside that block; it cannot be used outside it.
* Can use the block's local variables only if they are **effectively final** (never reassigned).

```java
class OuterClass {
    int v1 = 1;
    static int v2 = 2;

    public void display() {
        int v3 = 3;                                    // effectively final

        class InnerClass {                             // local class: no modifier allowed
            int v4 = 4;

            void print() {
                System.out.println(v1 + v2 + v3 + v4); // 10
            }
        }

        InnerClass obj = new InnerClass();
        obj.print();
        // v3 = 5;   // ✘ would make v3 not effectively final → compile error above
    }
}

public class LocalInnerDemo {
    public static void main(String[] args) {
        new OuterClass().display();
    }
}
```

**Output**
```text
10
```

> **Why effectively final?** The local class may outlive the method call (e.g. returned as an object), so Java copies the variable's value into it. If the variable could change, the copy and the original would disagree.

### 5.4 Anonymous inner class

![Anonymous class](anonymous_class.svg)

* A class with **no name**, declared and instantiated in one expression.
* Used to override behaviour **once** without writing a named subclass.
* Behind the scenes the compiler (1) creates a subclass with a generated name like `Test$1`, and (2) creates one object of it and assigns it to the parent-type reference.
* Can extend a class (abstract or concrete) **or** implement **one** interface. It cannot have a constructor (use an instance initializer block instead).

```java
abstract class Car {
    public abstract void brake();
}

public class AnonymousDemo {
    public static void main(String[] args) {
        Car audi = new Car() {                         // anonymous subclass of Car
            @Override
            public void brake() {
                System.out.println("Audi brake");
            }
        };
        audi.brake();
        System.out.println(audi.getClass().getName());              // AnonymousDemo$1
        System.out.println(audi.getClass().getSuperclass().getSimpleName()); // Car

        // For a single-method (functional) interface, a lambda is shorter:
        Runnable r = () -> System.out.println("lambda run");
        r.run();
    }
}
```

**Output**
```text
Audi brake
AnonymousDemo$1
Car
lambda run
```

### 5.5 Inheritance with nested classes

```java
class OuterClass {
    int v1 = 1;
    static int v2 = 2;

    class InnerClass1 { int v3 = 3; }

    class InnerClass2 extends InnerClass1 {            // 1. inner extends inner (same outer)
        int v4 = 4;
        void display() { System.out.println(v1 + v2 + v3 + v4); }
    }

    static class NestedClass {
        public void display() { System.out.println("static nested display"); }
    }

    class Inner {
        public void display() { System.out.println("inner display"); }
    }
}

class ExtendsStaticNested extends OuterClass.NestedClass {   // 2. any class can extend a static nested class
    void display1() { display(); }
}

class ExtendsInner extends OuterClass.Inner {                // 3. extending an inner class
    ExtendsInner() {
        new OuterClass().super();     // an Inner needs an outer object: create it, then call super()
    }
    void display1() { display(); }
}

public class NestedInheritanceDemo {
    public static void main(String[] args) {
        OuterClass outer = new OuterClass();
        OuterClass.InnerClass2 obj = outer.new InnerClass2();
        obj.display();                                          // 10
        new ExtendsStaticNested().display1();
        new ExtendsInner().display1();
    }
}
```

**Output**
```text
10
static nested display
inner display
```

---

## 6. Generic Classes

### 6.1 The problem generics solve

```java
public class ObjectPrint {                     // before generics: store anything as Object
    private Object value;

    public Object getValue() { return value; }
    public void setValue(Object value) { this.value = value; }

    public static void main(String[] args) {
        ObjectPrint p = new ObjectPrint();
        p.setValue(1);

        Object v = p.getValue();
        if ((int) v == 1) System.out.println("cast needed");      // cast on every read

        p.setValue("hello");                                       // compiler can't stop this
        try {
            int n = (int) p.getValue();                            // fails at RUNTIME
        } catch (ClassCastException e) {
            System.out.println("ClassCastException at runtime");
        }
    }
}
```

**Output**
```text
cast needed
ClassCastException at runtime
```

### 6.2 `Print<T>`

![Generic class](generic_class.svg)

```java
class Print<T> {                               // T = type parameter
    private T value;

    public T getValue() { return value; }
    public void setValue(T value) { this.value = value; }
}

public class GenericDemo {
    public static void main(String[] args) {
        Print<Integer> p = new Print<>();      // diamond <> infers Integer
        p.setValue(1);
        Integer v = p.getValue();              // no cast
        if (v == 1) System.out.println("no cast needed");
        // p.setValue("hello");                // ✘ compile error: caught early
    }
}
```

* `T` can be replaced by any **reference** type, never a primitive (`Print<int>` is illegal; use `Print<Integer>`).
* Convention: `T` type, `E` element, `K` key, `V` value, `N` number.

### 6.3 Inheritance with generic classes

```java
class Print<T> {
    T value;
    void setValue(T value) { this.value = value; }
    T getValue() { return value; }
}

class ColorPrint extends Print<String> { }       // 1. non-generic subclass: fixes T = String

class FancyPrint<T> extends Print<T> { }         // 2. generic subclass: passes T through

public class GenericInheritanceDemo {
    public static void main(String[] args) {
        ColorPrint cp = new ColorPrint();
        cp.setValue("2");                        // only String allowed
        System.out.println(cp.getValue());

        FancyPrint<Integer> fp = new FancyPrint<>();
        fp.setValue(2);
        System.out.println(fp.getValue() + 1);
    }
}
```

**Output**
```text
2
3
```

### 6.4 More than one type parameter

```java
class Pair<K, V> {
    private K key;
    private V value;

    public void put(K key, V value) { this.key = key; this.value = value; }
    public K getKey() { return key; }
    public V getValue() { return value; }
}

public class PairDemo {
    public static void main(String[] args) {
        Pair<String, Integer> pair = new Pair<>();
        pair.put("abc", 123);
        System.out.println(pair.getKey() + " -> " + pair.getValue());   // abc -> 123

        Pair<Integer, Integer> p2 = new Pair<Integer, Integer>();      // explicit types also fine
        p2.put(1, 2);
        System.out.println(p2.getKey() + p2.getValue());               // 3
    }
}
```

### 6.5 Generic methods

* The type parameter is declared **before the return type**: `public <K, V> void m(...)`.
* Its scope is just that method; the class itself need not be generic.
* The compiler usually **infers** the type from the arguments.

```java
class Pair<K, V> {
    K key; V value;
    Pair(K key, V value) { this.key = key; this.value = value; }
    K getKey() { return key; }
}

public class GenericMethodDemo {
    public static <K, V> boolean sameKey(Pair<K, V> a, Pair<K, V> b) {   // <K, V> before return type
        return a.getKey().equals(b.getKey());
    }

    public static <T> T firstNonNull(T a, T b) {
        return a != null ? a : b;
    }

    public static void main(String[] args) {
        System.out.println(sameKey(new Pair<>("x", 1), new Pair<>("x", 2)));   // true
        String s = firstNonNull(null, "fallback");                            // T inferred as String
        System.out.println(s);                                                // fallback
        System.out.println(GenericMethodDemo.<Integer>firstNonNull(5, 6));    // explicit: 5
    }
}
```

### 6.6 Raw types

A **raw type** is a generic class used **without** a type argument: `Print p = new Print();`. It exists only for compatibility with pre-Java-5 code. The compiler treats `T` as `Object`, warns you ("unchecked"), and you lose all type safety. **Don't use raw types in new code.**

```java
import java.util.ArrayList;
import java.util.List;

public class RawTypeDemo {
    @SuppressWarnings({"rawtypes", "unchecked"})
    public static void main(String[] args) {
        List raw = new ArrayList();          // raw type
        raw.add(1);
        raw.add("hello");                    // anything goes
        System.out.println(raw);             // [1, hello]

        List<String> typed = raw;            // compiles with a warning...
        try {
            String first = typed.get(0);     // ...and explodes later
        } catch (ClassCastException e) {
            System.out.println("ClassCastException: raw types hide bugs");
        }
    }
}
```

**Output**
```text
[1, hello]
ClassCastException: raw types hide bugs
```

### 6.7 Bounded type parameters

![Bounded type parameters](bounded_generics.svg)

**Upper bound:** `<T extends Number>` means T must be `Number` or a subclass (`Integer`, `Double`, `BigDecimal`…). The bound may also be an interface; `extends` is used for both. Bonus: inside the class you can call the bound's methods.

```java
class Stats<T extends Number> {
    private final T[] nums;

    @SafeVarargs
    Stats(T... nums) { this.nums = nums; }

    double average() {
        double sum = 0;
        for (T n : nums) sum += n.doubleValue();       // allowed: T is a Number
        return sum / nums.length;
    }
}

public class BoundedDemo {
    public static void main(String[] args) {
        System.out.println(new Stats<>(1, 2, 3, 4).average());     // 2.5
        System.out.println(new Stats<>(1.5, 2.5).average());       // 2.0
        // new Stats<>("a", "b");   // ✘ compile error: String is not a Number
    }
}
```

**Multiple bounds:** `<T extends S & I1 & I2>`. At most **one class** and it must come **first**; the rest must be interfaces. T must satisfy all of them.

```java
class Animal { String name() { return "animal"; } }
interface Swimmer { default String swim() { return "swims"; } }
interface Flyer   { default String fly()  { return "flies"; } }

class Duck extends Animal implements Swimmer, Flyer {
    @Override String name() { return "duck"; }
}
class Fish extends Animal implements Swimmer { }

class Zoo<T extends Animal & Swimmer & Flyer> {
    String describe(T t) { return t.name() + " " + t.swim() + " and " + t.fly(); }
}

public class MultiBoundDemo {
    public static void main(String[] args) {
        System.out.println(new Zoo<Duck>().describe(new Duck()));   // duck swims and flies
        // new Zoo<Fish>();   // ✘ compile error: Fish is not a Flyer
    }
}
```

### 6.8 Wildcards

![Wildcards](wildcards.svg)

**The puzzle:** `Bus` is a `Vehicle`, so `Vehicle v = new Bus();` is fine. But **`List<Bus>` is not a `List<Vehicle>`**. If it were, you could add a `Car` into a list of buses through the `List<Vehicle>` reference. So generics are *invariant*:

```java
List<Vehicle> vehicles = new ArrayList<>();
List<Bus> buses = new ArrayList<>();
vehicles.add(new Bus());     // ✔ a Bus is a Vehicle
vehicles.add(new Car());     // ✔
// vehicles = buses;         // ✘ compile error
// buses = vehicles;         // ✘ compile error
```

Wildcards relax this for method parameters:

| Wildcard | Accepts | Inside the method | Mnemonic |
| :--- | :--- | :--- | :--- |
| `List<? extends Vehicle>` (upper bound) | `List<Vehicle>`, `List<Bus>`, `List<Car>` | **read** elements as `Vehicle`; cannot add (except `null`) | **P**roducer **E**xtends |
| `List<? super Bus>` (lower bound) | `List<Bus>`, `List<Vehicle>`, `List<Object>` | **add** `Bus` objects; read only as `Object` | **C**onsumer **S**uper |
| `List<?>` (unbounded) | any `List` | only `Object`-level operations: `size()`, `get()` as `Object`, `clear()` | type doesn't matter |

```java
import java.util.ArrayList;
import java.util.List;

class Vehicle { public String toString() { return "Vehicle"; } }
class Bus extends Vehicle { public String toString() { return "Bus"; } }
class Car extends Vehicle { public String toString() { return "Car"; } }

public class WildcardDemo {
    // Upper bound: READ from any list of Vehicles or subtypes
    static void printAll(List<? extends Vehicle> list) {
        for (Vehicle v : list) System.out.print(v + " ");
        System.out.println();
        // list.add(new Bus());   // ✘ compile error: might be a List<Car>
    }

    // Lower bound: ADD buses into a list of Bus or any supertype
    static void addBuses(List<? super Bus> list) {
        list.add(new Bus());
        list.add(new Bus());
    }

    // Unbounded: works for any list when the element type doesn't matter
    static int count(List<?> list) {
        return list.size();
    }

    public static void main(String[] args) {
        List<Bus> buses = new ArrayList<>(List.of(new Bus()));
        List<Car> cars = new ArrayList<>(List.of(new Car(), new Car()));
        List<Vehicle> vehicles = new ArrayList<>();
        List<Object> objects = new ArrayList<>();

        printAll(buses);                         // Bus
        printAll(cars);                          // Car Car

        addBuses(vehicles);                      // ✔ Vehicle is a supertype of Bus
        addBuses(objects);                       // ✔
        // addBuses(cars);                       // ✘ compile error
        System.out.println(vehicles + " " + objects);

        System.out.println(count(cars) + " " + count(List.of("a", "b", "c")));
    }
}
```

**Output**
```text
Bus 
Car Car 
[Bus, Bus] [Bus, Bus]
2 3
```

> **PECS** (Producer Extends, Consumer Super): if the parameter *produces* values you read, use `extends`; if it *consumes* values you write, use `super`. The JDK's `Collections.copy(List<? super T> dest, List<? extends T> src)` uses both.

### 6.9 Wildcard or type parameter?

```java
// M1: wildcards
public void computeList(List<? extends Number> src, List<? extends Number> dest) { }

// M2: type parameter
public <T extends Number> void computeList(List<T> src, List<T> dest) { }
```

* **M1** is more flexible: `src` may be `List<Integer>` while `dest` is `List<Double>`.
* **M2** forces both lists to have the **same** element type.
* Only wildcards support a **lower bound** (`? super X`); type parameters have no `super`.
* A type parameter can be **named and reused** (in other parameters or the return type); a wildcard cannot.
* Want independent types with names? Use two parameters: `<T, V> void computeList(List<T> src, List<V> dest)`.

**Rule of thumb:** use a type parameter when you need to relate types to each other (same type, return the same type); otherwise use a wildcard.

### 6.10 Type erasure

![Type erasure](type_erasure.svg)

Generics exist only at **compile time**. The compiler checks types, then **erases** them:

* `T` (unbounded) becomes `Object`.
* `T extends Number` becomes `Number`. With several bounds, the **first** one.
* Generic methods are erased the same way: `<T> void setValue(T v)` becomes `setValue(Object v)`; `<T extends Bus> void setValue(T v)` becomes `setValue(Bus v)`.
* Casts are inserted where you read a `T`.

**Consequences (classic interview list):**
* `new T()` and `new T[10]` are not allowed (the runtime doesn't know `T`).
* `obj instanceof List<String>` is not allowed (only `instanceof List<?>`).
* `List<String>.class` does not exist; `List<String>` and `List<Integer>` share one class at runtime.
* Two methods that differ only in generic parameter type clash: `void f(List<String>)` and `void f(List<Integer>)` → compile error ("same erasure").
* Static fields cannot use the class's type parameter (`static T x;` is illegal): there is only one static field for all `Print<…>`s.

```java
import java.util.ArrayList;
import java.util.List;

public class ErasureDemo {
    public static void main(String[] args) {
        List<String> strings = new ArrayList<>();
        List<Integer> ints = new ArrayList<>();
        System.out.println(strings.getClass() == ints.getClass());   // true: same runtime class
        System.out.println(strings.getClass().getName());            // java.util.ArrayList
    }
}
```

---

## 7. Interview Questions

### 7.1 Class types

**Q1. Can you create an object of an abstract class?**
No, not directly. You can create an object of a concrete subclass and store it in an abstract-class reference, or create an anonymous subclass (`new Car() { ... }`).

**Q2. Can an abstract class have a constructor? Why, if you can't instantiate it?**
Yes. It runs when a subclass is constructed (via `super(...)`) to initialise the abstract class's own fields.

**Q3. Can an abstract class have zero abstract methods?**
Yes. Declaring it `abstract` just prevents instantiation (e.g. a base class meant only for extension). Conversely, a class with even one abstract method **must** be declared abstract.

**Q4. Can a method be both `abstract` and `final` / `static` / `private`?**
No. `abstract` means "a subclass must override it"; `final`, `private` and `static` methods cannot be overridden.

**Q5. Why is `Object` the root of all classes?**
So every object shares a common API (`equals`, `hashCode`, `toString`, `getClass`, the monitor methods) and any object can be stored in an `Object` reference (used by pre-generics collections, reflection, etc.).

**Q6. Can a top-level class be `private` or `protected`?**
No. Only `public` or package-private. **Nested** classes can be `private`/`protected` because they are members of the outer class.

### 7.2 Nested classes

**Q7. Static nested vs inner class?**
A static nested class has no link to an outer object, is created with `new Outer.Nested()`, and sees only static outer members. An inner class holds a hidden reference to its outer object, is created with `outer.new Inner()`, and sees all outer members, including private ones.

**Q8. Why might an inner class cause a memory leak?**
Each inner object keeps its outer object alive through the hidden `Outer.this` reference. If the inner object lives long (a listener, a cached callback), the outer object can't be garbage collected. Prefer static nested classes when you don't need outer state.

**Q9. Why must local variables used in a local/anonymous class be effectively final?**
The class receives a **copy** of the value and may outlive the method. Allowing changes would make the copy and the original diverge, so Java forbids reassignment.

**Q10. Can a local inner class be `public` or `static`?**
No access modifier and no `static` is allowed; only `final` or `abstract`.

**Q11. What does the compiler do with an anonymous class?**
It generates a named subclass (e.g. `Test$1`) of the class or interface, overrides the given methods, creates one instance, and assigns it to the reference.

**Q12. Anonymous class vs lambda?**
A lambda only works for a functional interface (one abstract method), has no own `this` (it refers to the enclosing instance), and doesn't create a new class file per use. An anonymous class can extend classes, implement interfaces with several methods, hold state, and its `this` is itself.

**Q13. How do you access a shadowed outer field from an inner class?**
`OuterClass.this.field`.

### 7.3 Generics

**Q14. What are generics, and why use them?**
Type parameters on classes, interfaces and methods. They catch type errors at compile time, remove casts, and let one implementation work for many types.

**Q15. Why can't you use primitives as type arguments?**
After erasure `T` becomes `Object` (or its bound), and primitives are not objects. Use wrapper types; autoboxing converts automatically.

**Q16. What is a raw type, and why avoid it?**
A generic type used without type arguments (`List list`). It disables type checking: wrong types go in silently and fail later with `ClassCastException`.

**Q17. Is `List<Integer>` a subtype of `List<Number>`?**
No. Generics are invariant. Use `List<? extends Number>` to accept both.

**Q18. Explain `<? extends T>` vs `<? super T>` (PECS).**
`? extends T` accepts T and its subtypes; safe for **reading** as T, not for adding. `? super T` accepts T and its supertypes; safe for **adding** T, reads give `Object`. Producer Extends, Consumer Super.

**Q19. `<?>` vs `<Object>`?**
`List<?>` accepts a list of any type (read-only in practice). `List<Object>` accepts only a `List<Object>`, not a `List<String>`.

**Q20. What is type erasure, and what can't you do because of it?**
The compiler removes generic type information after checking, replacing `T` with its bound or `Object` and inserting casts. You can't `new T()`, create `T[]`, use `instanceof List<String>`, overload on generic parameter types, or declare `static T`.

**Q21. Wildcard vs type parameter in a method signature?**
Use a type parameter when types must be related or reused (same type for two arguments, return the same type). Use a wildcard when each argument is independent, or when you need a lower bound (`super`), which only wildcards support.

**Q22. In `<T extends A & B & C>`, what are the rules?**
At most one class, and it must be first; the others must be interfaces. T erases to the first bound.

---

## 8. Predict-the-Output Drills

**Drill 1**
```java
abstract class A {
    A() { System.out.print("A "); }
    abstract void hi();
}
class B extends A {
    B() { System.out.print("B "); }
    void hi() { System.out.println("hi"); }
}
new B().hi();
```
**Answer:** `A B hi`. The abstract class's constructor runs first.

**Drill 2**
```java
class Outer {
    int x = 1;
    class Inner {
        int x = 2;
        void show() { int x = 3; System.out.println(x + " " + this.x + " " + Outer.this.x); }
    }
}
new Outer().new Inner().show();
```
**Answer:** `3 2 1`. Local, then the inner field, then the outer field.

**Drill 3**
```java
Object o = new ArrayList<String>();
System.out.println(o.getClass().getSimpleName() + " " + (o instanceof List<?>));
```
**Answer:** `ArrayList true`. The runtime type, and an unbounded-wildcard `instanceof` is allowed.

**Drill 4**
```java
List<String> a = new ArrayList<>();
List<Integer> b = new ArrayList<>();
System.out.println(a.getClass() == b.getClass());
```
**Answer:** `true`. Erasure: both are plain `ArrayList` at runtime.

**Drill 5**
```java
Runnable r = new Runnable() {
    public void run() { System.out.println(getClass().getName()); }
};
r.run();      // inside class Main
```
**Answer:** `Main$1`. The compiler-generated name of the anonymous class.

**Drill 6** *(does it compile?)*
```java
void m() {
    int count = 0;
    Runnable r = () -> System.out.println(count);
    count++;
}
```
**Answer:** No. `count` is captured by the lambda, so it must be effectively final; `count++` breaks that.

**Drill 7** *(does it compile?)*
```java
List<? extends Number> nums = new ArrayList<Integer>();
nums.add(5);
```
**Answer:** No. The list could be a `List<Double>`, so the compiler forbids adding anything except `null`.

**Drill 8**
```java
static <T extends Comparable<T>> T max(T a, T b) { return a.compareTo(b) >= 0 ? a : b; }
System.out.println(max("apple", "banana") + " " + max(3, 7));
```
**Answer:** `banana 7`. One generic method works for `String` and `Integer` because both are `Comparable` to themselves.
