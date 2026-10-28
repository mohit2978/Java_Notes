# Java 16: Pattern Matching for instanceof operator

We already covered the `instanceof` operator (operators in Java, relational operators):

![operators in java](images/operators-in-java.png)

With the old way, there is an extra overhead of doing the typecasting:

![instanceof old way](images/instanceof-old-way.png)

This is now resolved through the Java 16 pattern matching feature:

```java
// 1. first comparison happens
// 2. if true, then s is automatically type cast and initialized
if (obj instanceof String s) {
    System.out.println(s.toUpperCase());
}
```

![instanceof pattern matching](images/instanceof-pattern-matching.png)

- `s` only exists inside the block.
- The compiler ensures type safety.

![pattern variable scope](images/pattern-variable-scope.png)

- It can be used in an `else if` chain; the variable can further be passed to different methods and is valid as long as it's within its scope.

![pattern matching with else if](images/pattern-matching-else-if.png)

- We can combine it with the `&&` operator.

![pattern matching with &&](images/pattern-matching-and-operator.png)

- But pattern matching does **not** work in combination with the `||` operator.
  `i` or `s` is not initialized because `obj` could be either Integer or String, there is no guarantee.

![pattern matching with ||](images/pattern-matching-or-operator.png)

- Pattern matching also works with **interfaces**.

```java
public interface Vehicle {
    public void drive();
}
```

![Vehicle interface](images/vehicle-interface.png)

![FourWheeler class](images/four-wheeler-class.png)

![TwoWheeler class](images/two-wheeler-class.png)

Without Pattern Matching:

![without pattern matching](images/interface-without-pattern-matching.png)

With Pattern Matching:

![with pattern matching](images/interface-with-pattern-matching.png)

Output for both:

![output](images/interface-output.png)
