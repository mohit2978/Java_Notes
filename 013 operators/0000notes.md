

## 1. Core Definitions & Categories of Operators

- **What is an Operator?** Indicates **what action** to perform (e.g., addition `+`, subtraction `-`, comparison `==`).
- **What is an Operand?** Indicates the **items** on which the action is applied.
- **What is an Expression?** Consists of **1 or more Operands** and **0 or more Operators**.

![Expression Anatomy and 9 Categories of Java Operators](01_operator_categories.svg)

---

## 2. Arithmetic, Relational, Logical, Unary & Assignment Operators

![Core Operators Reference Table](02_arithmetic_relational_logical_unary.svg)

### A. Arithmetic Operators (`+`, `-`, `*`, `/`, `%`)

```java
public class Main {
    public static void main(String[] args) {
        int division = 5 / 2;
        System.out.println(division);   // 2

        int mod = 5 % 2;
        System.out.println(mod);        // 1

        int sum = 3 + 4;
        System.out.println(sum);        // 7

        int subtract = 4 - 3;
        System.out.println(subtract);   // 1

        int multiply = 3 * 4;
        System.out.println(multiply);   // 12
    }
}
```

- **Negative Modulus Tip (Circular Wrap):** In Java, `%` can return a negative remainder when the dividend is negative. If `ans = var % k` and `ans < 0`, add `k` (`ans += k`) to wrap it back into `[0, k - 1]`.

### B. Relational Operators (`==`, `!=`, `>`, `<`, `>=`, `<=`)
Compares the relation between **two operands** and always returns a `boolean` (`true` or `false`):

```java
public class Main {
    public static void main(String[] args) {
        int a = 4;
        int b = 7;

        System.out.println(a == b);  // false
        System.out.println(a != b);  // true
        System.out.println(a > b);   // false
        System.out.println(a < b);   // true
        System.out.println(a >= b);  // false
        System.out.println(a <= b);  // true
    }
}
```

### C. Logical Operators (`&&`, `||`)
Combines two or more conditions to form logic and returns `true` or `false` *(Logical NOT `!` is covered under Unary operators)*:

```java
public class Main {
    public static void main(String[] args) {
        int a = 4;
        int b = 7;

        // AND operator
        System.out.println(a < 3 && a != b);   // false
        System.out.println(a > 3 && a != b);   // true

        // OR operator
        System.out.println(a < 3 || a != b);   // true
        System.out.println(a > 3 || a != b);   // true
    }
}
```

### D. Unary Operators (`++`, `--`, `!`, `-`, `+`)
Requires **only a single operand**:

```java
public class Main {
    public static void main(String[] args) {
        int a = 5;
        boolean flag = true;

        // Increment operator
        System.out.println(a++);    // 5 -> first prints 5, then increments (a becomes 6)
        System.out.println(++a);    // 7 -> first increments (a becomes 7), then prints 7

        // Decrement operator
        System.out.println(a--);    // 7 -> first prints 7, then decrements (a becomes 6)
        System.out.println(--a);    // 5 -> first decrements (a becomes 5), then prints 5

        // Logical NOT operator
        System.out.println(!flag);  // false

        // Unary Minus & Unary Plus
        System.out.println(-a);     // -5 -> negates sign (+ve to -ve, or -ve to +ve)
        System.out.println(+a);     // 5  -> preserves numeric sign/value
    }
}
```

### E. Assignment Operators (`=`, `+=`, `-=`, `*=`, `/=`, `%=`)
Assigns a new value to the left-side variable using the right-side value:

```java
public class Main {
    public static void main(String[] args) {
        int a = 5;
        int variable;

        variable = a;
        System.out.println(variable);   // 5

        variable = 0;
        variable += a;                  // variable = variable + a
        System.out.println(variable);   // 5

        variable -= 3;
        System.out.println(variable);   // 2

        variable *= a;
        System.out.println(variable);   // 10

        variable /= a;
        System.out.println(variable);   // 2
    }
}
```

---

## 3. Bitwise Operators & 2's Complement Internals (`~`)

Bitwise operators work directly at the **bit level (`1` and `0`)** and are **very fast**.

![Bitwise Truth Tables and Bit-by-Bit Calculation](03_bitwise_truth_tables.svg)

```java
public class Main {
    public static void main(String[] args) {
        int a = 4;   // 0100
        int b = 6;   // 0110

        // Bitwise AND: any 0 leads to 0
        System.out.println(a & b);  // 4 (0100)

        // Bitwise OR: any 1 gives 1
        System.out.println(a | b);  // 6 (0110)

        // Bitwise XOR: modulo-2 addition ((a + b) % 2)
        System.out.println(a ^ b);  // 2 (0010)

        // Bitwise NOT: complement of any integer n is -(n + 1)
        System.out.println(~a);     // -5
    }
}
```

### How Does Bitwise NOT (`~a`) Work Internally?

![Animated Trace of Bitwise NOT and 2's Complement](04_bitwise_not_twos_complement_animated.svg)

- In Java, **nothing is unsigned — everything is signed** (unlike C++ which has `unsigned int`). The **Most Significant Bit (MSB)** tells whether a number is positive (`0`) or negative (`1`).
- For `int a = 4` (`0100` in 4-bit signed view):
  - Applying `~` flips all bits: `~0100` = `1011`.
  - Evaluating `1011` in signed 2's complement: `(-1 × 2³) + (0 × 2²) + (1 × 2¹) + (1 × 2⁰) = -8 + 0 + 2 + 1 = -5`.
  - Formula: **`~n = -(n + 1)`** → `-(4 + 1) = -5`.
- **Confirming `-5` is `1011` using 2's Complement (`~n + 1`):**
  1. `5 = 0101`
  2. **1's Complement** (flip bits): `1010`
  3. **2's Complement** (add `1` to 1's complement): `1010 + 1 = 1011`
  - **Quick Shortcut:** Read from **right to left**, keep all bits identical up to and including the **first `1`**, then flip every bit after it (`0101` → keep rightmost `1`, flip `010` → `1011`).

---

## 4. Bitwise Shift Operators (`<<`, `>>`, `>>>`)

![Animated Bitwise Shift Operators](05_bitwise_shift_animated.svg)

- **`<<` (Signed Left Shift):** Shifts bits left by `k` positions and fills **`0` at the LSB** (right side).
  - **Formula (VVI):** `x << k` = `x * 2^k`
- **`>>` (Signed Right Shift):** Shifts bits right by `k` positions and fills the **MSB (left side) with the original sign bit**:
  - `11000110 >> 1` → `11100011` *(MSB was `1`, so `1` is filled on the left)*
  - `01000110 >> 1` → `00100011` *(MSB was `0`, so `0` is filled on the left)*
  - **Formula (VVI):** `x >> k` = `x / 2^k`
- **`>>>` (Unsigned Right Shift — VVI):** Shifts bits right and **always fills the MSB with `0`**, ignoring the sign bit:
  - `11000110 >>> 1` → `01100011` *(fills `0` at MSB)*
  - `01000110 >>> 1` → `00100011` *(fills `0` at MSB)*
- **Why is there NO `<<<` (Unsigned Left Shift)?**
  - Left shift (`L → LSB`) fills **`0` at the LSB** (right side), not the MSB. So `<<` and `<<<` would produce the exact same result — Java does not need `<<<`.

```java
public class Main {
    public static void main(String[] args) {
        int a = 4;

        // Left shift
        System.out.println(a << 1);  // 8  (4 * 2^1)
        System.out.println(a << 2);  // 16 (4 * 2^2)

        // Right shift
        System.out.println(a >> 1);  // 2  (4 / 2^1)
        System.out.println(a >> 2);  // 1  (4 / 2^2)
    }
}
```

---

## 5. Ternary Operator (`? :`) & Type Comparison (`instanceof`)

![Ternary Operator and instanceof Comparison](06_ternary_and_instanceof.svg)

### Ternary Operator
Mimics an `if-else` condition in a single expression: `(condition) ? expression1 : expression2`.

```java
public class Main {
    public static void main(String[] args) {
        int a = 4;
        int b = 5;

        int maxValue = (a > b) ? a : b;   // if (a > b) a; else b;
        System.out.println(maxValue);     // 5
    }
}
```

### Type Comparison (`instanceof`) Operator
Used to perform runtime **type checks** — verifying whether an object is an instance of a particular class (or subclass/interface):

```java
public class ParentClass { }
public class ChildClass1 extends ParentClass { }
public class ChildClass2 extends ParentClass { }

public class Main {
    public static void main(String[] args) {
        ParentClass obj = new ChildClass2();
        System.out.println(obj instanceof ChildClass2);            // true
        System.out.println(obj instanceof ChildClass1);            // false

        ChildClass1 childObj = new ChildClass1();
        System.out.println(childObj instanceof ParentClass);       // true

        String val = "hello";
        System.out.println(val instanceof String);                 // true

        Object unknownObject = new RandomClass();
        System.out.println(unknownObject instanceof ChildClass2);  // false
    }
}
```

---

## 6. Operator Precedence, Associativity & Complex Dry Run

- **Precedence:** Determines which operator executes first when multiple operators appear in an expression.
- **Associativity:** If two operators have the **same precedence**, they are evaluated based on their **Associativity** (`Left to Right` or `Right to Left`).

![Operator Precedence and Associativity Table](07_operator_precedence_table.svg)

### Precedence vs Associativity Examples
1. **Different Priority (`5 + 2 * 3`):**
   - `*` has higher precedence than `+`, so `2 * 3 = 6` runs first → `5 + 6 = 11`.
2. **Same Priority (`5 * 2 / 2`):**
   - `*` and `/` share the same precedence (Multiplicative, **Left to Right** associativity) → `((5 * 2) / 2) = 10 / 2 = 5`.
3. **Right-to-Left (`a = b = c`):**
   - Assignment has **Right to Left** associativity → evaluated as `(a = (b = c))`.

### Complex Dry Run: `a = a + a++ + ++a * --a + a--;` (Initial `a = 4`)

![Animated Dry Run of Precedence and Pre/Post Increment](08_precedence_dry_run_animated.svg)

- **Step 1 — Replace operands left-to-right into values:**
  1. `a` → `4` (`a` is `4`)
  2. `a++` *(postfix: put value first, then increment)* → `4` (`a` becomes `5`)
  3. `++a` *(prefix: increment first, then put value)* → `6` (`a` becomes `6`)
  4. `--a` *(prefix: decrement first, then put value)* → `5` (`a` becomes `5`)
  5. `a--` *(postfix: put value first, then decrement)* → `5` (`a` becomes `4`)
  - Expression becomes: `a = 4 + 4 + 6 * 5 + 5`
- **Step 2 — Evaluate Expression using Precedence (`*` before `+`):**
  - `6 * 5 = 30`
  - `4 + 4 + 30 + 5 = 43`
  - Final result assigned: **`a = 43`**.
