# Java Control Flow Statements

Java organizes execution control into three categories: **Decision Making Statements**, **Iterative Statements (Loops)**, and **Branching Statements**.

![Java Control Flow Taxonomy and Decision Patterns](diagrams/01_control_flow_taxonomy_and_decisions.svg)

---

## 1. Decision Making Statements

### 1. Simple `if` (`if-then`)

Executes the `if` block only when the boolean condition evaluates to `true`. Any statements after the closing brace always execute.

```java
int val = 10;
if (val > 8) {
    System.out.println("only executes when val is greater than 8");
}
System.out.println("this code executes even if val <= 8");
```

### 2. `if-else`

Executes the `if` block when true, or the `else` block when false.

```java
int val = 7;
if (val > 8) {
    System.out.println("executes when val > 8");
} else {
    System.out.println("executes when val <= 8");
}
System.out.println("executes regardless of condition");
```

### 3. `if-else-if` Ladder

Evaluates conditions sequentially from top to bottom. As soon as a condition evaluates to `true`, its block runs and the rest of the ladder is skipped; if none match, the final `else` runs.

```java
int val = 13;
if (val == 1) {
    System.out.println("val is 1");
} else if (val == 2) {
    System.out.println("val is 2");
} else if (val == 3) {
    System.out.println("val is 3");
} else {
    System.out.println("val is: " + val); // Prints "val is: 13"
}
```

### 4. Nested `if`

Places an inner `if-else` inside an outer `if` or `else` branch:

```java
int val = 13;
if (val > 8) {
    System.out.println("value is greater than 8");
    if (val < 15) {
        System.out.println("value is greater than 8 but less than 15");
    } else {
        System.out.println("value is greater than 15");
    }
} else {
    System.out.println("value is less than or equal to 8");
}
```

---

## 2. Traditional `switch` Statement

A `switch` statement selects one execution path out of multiple constant `case` alternatives based on an expression's value.

```java
int a = 1, b = 2;
switch (a + b) {
    case 1:
        System.out.println("a+b is 1");
        break;
    case 2:
        System.out.println("a+b is 2");
        break;
    case 3:
        System.out.println("a+b is 3");
        break;
    default:
        System.out.println(a + b); // break is optional ONLY when default is last
}
```

### Fall-Through Behavior & `default` Placement

* **Top-to-Bottom Case Matching:** Java evaluates all `case` labels from top to bottom **before** falling back to `default`, even if `default` is written earlier in the block.
* **Missing `break` Causes Fall-Through:** Once a branch enters execution (`case` or `default`), control continues into all subsequent statements below it until a `break;` or closing `}` is reached.
* **`break` in `default` Rule:** `break;` inside `default` is optional only when `default` is at the very end of the `switch`. When `default` is placed in the middle, omitting `break;` causes execution to fall into the `case` labels written below `default`.

![Animated Switch Trace: Fall-Through and default Placement](diagrams/02_switch_fallthrough_and_rules_animated.svg)

```java
// Trap 1: a=1, b=2 -> case 3 matches (default above case 2 is NOT executed),
// but omitting break in case 3 causes fall-through into case 4:
// Output: "a+b is 3" then "a+b is 4"
switch (a + b) {
    case 1: System.out.println("a+b is 1"); break;
    default: System.out.println(a + b);
    case 2: System.out.println("a+b is 2"); break;
    case 3: System.out.println("a+b is 3");
    case 4: System.out.println("a+b is 4");
}

// Trap 2: a=1, b=9 -> sum=10 matches NO case -> enters default in middle ->
// lacks break -> falls through into case 2 and stops at case 2's break!
// Output: "10" then "a+b is 2"
```

### Multiple Case Labels Grouped Together

Empty stacked cases share the same action block, or Java 14+ allows comma-separated labels:

```java
String month = "March";

// Classic stacked fall-through grouping
switch (month) {
    case "January":
    case "February":
    case "March":
        System.out.println("month value is in Q1");
        break;
    case "April":
    case "May":
    case "June":
        System.out.println("month value is in Q2");
        break;
    default:
        System.out.println("month value is in Q3 or Q4");
}

// Comma-separated equivalent (Java 14+)
switch (month) {
    case "January", "February", "March":
        System.out.println("month value is in Q1");
        break;
    case "April", "May", "June":
        System.out.println("month value is in Q2");
        break;
    default:
        System.out.println("month value is in Q3 or Q4");
}
```

### Mandatory `switch` Rules & Supported Data Types

1. **Unique Case Labels:** No two `case` labels may hold duplicate constant values.
2. **Type Compatibility:** All `case` constant values must match or widen cleanly to the `switch` expression type.
3. **Compile-Time Literals or `final` Constants Only:** Case labels cannot use mutable local variables:
   ```java
   final int value = 1; // Without `final`, `case value:` fails to compile
   switch (2 + 1 - 2) {
       case value:
           System.out.println("Matched compile-time constant");
           break;
       default:
           System.out.println("Default branch");
   }
   ```
4. **Optional Exhaustiveness in Statement Form:** A classic `switch` statement does **not** require handling all enum constants or providing a `default` branch (unmatched inputs like `Day.FRIDAY` simply skip the `switch`).
5. **Nested `switch` Supported:** A `switch` block can be placed inside a `case` branch of another `switch` (e.g., outer `Day` enum switching on inner `outputValue`).
6. **10 Supported Data Types:**
   * **4 Primitives:** `byte`, `short`, `char`, `int`
   * **4 Wrappers:** `Byte`, `Short`, `Character`, `Integer`
   * **`enum`** types
   * **`String`**
   *(Floating-point types `float`/`double`, `long`, and `boolean` are rejected in standard value `switch` blocks.)*

---

## 3. Modern `switch` Expressions (Java 12 Preview / Java 14+ Standard)

Notice that a `return` statement inside a `switch` case exits the enclosing method—it **cannot** return a value back to a variable assignment inside a `switch` expression. Java 14+ solves this cleanly with two forms:

![Modern Java Switch Expressions: Arrow Syntax vs yield](diagrams/03_switch_expression_arrow_vs_yield.svg)

### Form 1: Arrow Syntax (`case N -> value;`)

Returns the right-hand expression automatically without fall-through or `break;`:

```java
int val = 1;
String outputVal = switch (val) {
    case 1  -> "One";
    case 2  -> "Two";
    default -> "None";
}; // Semicolon required at end of switch expression
System.out.println(outputVal); // Prints "One"
```

### Form 2: Multi-Statement Block with `yield`

Use `{ ... yield value; }` whenever a branch needs intermediate statements before producing its value:

```java
int val = 1;
String outputVal = switch (val) {
    case 1 -> {
        // Additional logic before returning value from switch
        yield "One";
    }
    case 2 -> {
        yield "Two";
    }
    default -> "None"; // Single expression can still use arrow directly
};
```

> [!IMPORTANT]
> **Exhaustiveness Requirement in `switch` Expressions:**
> Unlike traditional `switch` statements, any `switch` expression returning a value **must cover every possible input value** (for example, by including a `default` branch for `int`/`String`, or handling every `enum` constant). Omitting `default` on an `int` expression produces a compile error: `'switch' expression does not cover all possible input values`.

---

## 4. Iterative Statements (Loops)

![Iterative Statements Overview: for, while, do-while, and for-each](diagrams/04_loops_comparison_and_dowhile_flow.svg)

### 1. `for` Loop & Nested `for` Loop

Best when iteration bounds and updates fit cleanly in one header (`for (init; condition; update)`):

```java
// Prints 1 to 10
for (int val = 1; val <= 10; val++) {
    System.out.println(val);
}

// Nested for loop: prints x=1:y=1 through x=3:y=3 (9 lines)
for (int x = 1; x <= 3; x++) {
    for (int y = 1; y <= 3; y++) {
        System.out.println("x=" + x + " : y=" + y);
    }
}
```

### 2. `while` Loop

Entry-controlled loop that checks the boolean condition **before** each iteration:

```java
int val = 1;
while (val <= 5) {
    System.out.println(val);
    val++;
}
```

### 3. `do-while` Loop

Exit-controlled loop that executes its body **at least once** before evaluating the condition. Note the mandatory trailing semicolon after `while (...)`:

```java
int val = 1;
do {
    System.out.println(val);
    val++;
} while (val <= 5);
```

### 4. Enhanced `for-each` Loop

Iterates cleanly over every element in an array or `Collection` without managing manual index variables:

```java
int[] valArray = {1, 2, 3, 4, 5};
for (int val : valArray) {
    System.out.println(val);
}
```

---

## 5. Branching Statements: `break` vs `continue`

![Animated Branching Dry Run: break vs continue](diagrams/05_break_vs_continue_dry_run_animated.svg)

### 1. `break` Statement

Immediately exits the **innermost enclosing loop** (or `switch`), transferring control to the statement immediately following that loop:

```java
// Single loop: prints 1, 2 (terminates loop at val == 3)
for (int val = 1; val <= 10; val++) {
    if (val == 3) {
        break;
    }
    System.out.println(val);
}

// Nested loop: break exits ONLY the inner loop; outer loop keeps running!
// Output: 1,1  2,1  3,1  4,1  5,1
for (int outerLoop = 1; outerLoop <= 5; outerLoop++) {
    for (int innerLoop = 1; innerLoop <= 5; innerLoop++) {
        if (innerLoop == 2) {
            break; // Leaves inner loop only
        }
        System.out.println(outerLoop + "," + innerLoop);
    }
}
```

### 2. `continue` Statement

Skips all remaining statements inside the current loop body and jumps directly to the next iteration step (`val++`):

```java
// Prints 1, 2, 4, 5, 6, 7, 8, 9, 10 (skips printing 3)
for (int val = 1; val <= 10; val++) {
    if (val == 3) {
        continue;
    }
    System.out.println(val);
}
```
