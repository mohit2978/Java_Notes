# Java 17: Sealed Classes and Interfaces

## The Problem: Lack of Control in Inheritance

Consider this hierarchy:

```
Shape
├── Circle
│   ├── ColouredCircle
│   │   ├── RedCircle
│   │   └── GreenCircle
│   └── RotatingCircle
├── Rectangle
└── Triangle
```

- It is **not possible to control the hierarchy**: any class can join it by implementing the interface or extending the class, even if we never planned for it.
- Example: say I never planned for a `RotatingCircle` class to be part of this hierarchy, but I cannot prevent someone from extending the parent class and adding it.

Because of this, code that handles the hierarchy needs a defensive fallback:

```java
void area(Shape shape) {
    if (shape instanceof Circle) {
        // do something
    } else if (shape instanceof Rectangle) {
        // do something
    } else {
        throw new IllegalArgumentException(); // unexpected subclass
    }
}
```

OR

```java
void area(Shape shape) {
    switch (shape.getType()) {
        case CIRCLE:
            // do something
            break;
        case RECTANGLE:
            // do something
            break;
        default:
            throw new IllegalArgumentException(); // unexpected subclass
    }
}
```

This `default` / `else` condition becomes important so that we can handle an unexpected subclass safely.

**So how do we bring control over who can extend a class or implement an interface?**

## Solution: Sealed Classes / Interfaces

We can achieve this through **sealed classes/interfaces** in Java.

- `sealed` + `permits` -> it can be subclassed, but **only by its own `permits` list**.

![sealed interface](images/sealed-interface.png)

- `final` -> it **cannot be subclassed further**.Allowed in the list

![final class](images/final-class.png)

- `non-sealed` -> **removes all restrictions**; it can be subclassed freely.Rectangle is aloowed to subclassed further.

![non-sealed class](images/non-sealed-class.png)

## Rules to Consider

- A `permits` type should be a **direct subclass** of the sealed interface or class.
- A `permits` type must be either `final`, `sealed` or `non-sealed`.
- All `permits` types must be present (future classes or interfaces are not considered).

## Example Hierarchy

Let's implement the hierarchy below:

- `Shape` (interface) - sealed, permits `Circle`, `Polygon`, `AbstractShape`
  - `Circle` (concrete) - `final`, no further subclass allowed
  - `Polygon` (interface) - `non-sealed`, further subclass allowed
    - `Hexagon` (concrete)
  - `AbstractShape` (abstract) - `sealed`, permits `Rectangle`, `Triangle`
    - `Rectangle` (concrete) - `final`
    - `Triangle` (concrete) - `non-sealed`, further subclass allowed
      - `EquilateralTriangle` (concrete)

![hierarchy example](images/hierarchy-example.png)
