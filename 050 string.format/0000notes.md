# Java: `String.format()`

## `System.out.println()` vs `String.format()`

| | `System.out.println()` | `String.format()` |
|---|---|---|
| **Purpose** | Print directly to the console | Build/create a formatted String |
| **Returns** | Nothing (`void`) | A `String` object |
| **Stored?** | ❌ Cannot store the output | ✅ Can store in a variable |
| **Reusable?** | ❌ No | ✅ Yes — use it multiple times |
| **Use case** | Quick debug / display | Building messages, logs, files, APIs |

### Example — the difference clearly:

```java
int age = 25;
String name = "Alice";

// sout — prints immediately, cannot reuse
System.out.println("Name: " + name + ", Age: " + age);

// String.format — builds a String, can store and reuse
String message = String.format("Name: %s, Age: %d", name, age);
System.out.println(message);  // use it here
// ... can use `message` again anywhere
```

---

## Why Use `String.format()`?

- ✅ **Cleaner syntax** — no messy `+` concatenation.
- ✅ **Reusable** — store the formatted string and use it multiple times.
- ✅ **Precise control** — control width, decimal places, padding, alignment.
- ✅ **Readable** — the template and the values are clearly separated.
- ✅ **Useful beyond printing** — write to files, return from methods, pass to APIs.

```java
// messy with +
System.out.println("Id: " + id + ", Price: $" + price + ", Item: " + item);

// clean with String.format
String line = String.format("Id: %d, Price: $%.2f, Item: %s", id, price, item);
```

---

## Syntax

```java
String result = String.format(format_string, arg1, arg2, ...);
```

- **`format_string`** — a template with **format specifiers** (placeholders like `%d`, `%s`).
- **`arg1, arg2, ...`** — values substituted into the placeholders **in order**.

Each `%X` in the format string is replaced by the next argument:

```java
String.format("%s is %d years old", "Bob", 30);
// →  "Bob is 30 years old"
//      %s → "Bob"
//           %d → 30
```

---

## Format Specifiers

A format specifier follows the pattern:

```
% [flags] [width] [.precision] conversion
```

### Common Conversions

| Specifier | Type | Example | Output |
|-----------|------|---------|--------|
| `%d` | Integer (int, long) | `String.format("%d", 42)` | `42` |
| `%f` | Floating point (float, double) | `String.format("%f", 3.14)` | `3.140000` |
| `%.2f` | Float with 2 decimal places | `String.format("%.2f", 3.14159)` | `3.14` |
| `%s` | String | `String.format("%s", "hello")` | `hello` |
| `%S` | String (UPPERCASE) | `String.format("%S", "hello")` | `HELLO` |
| `%c` | Single character (char) | `String.format("%c", 'A')` | `A` |
| `%b` | Boolean | `String.format("%b", true)` | `true` |
| `%n` | Newline (platform-safe) | `String.format("a%nb")` | `a` + newline + `b` |
| `%t` | Date/Time | `String.format("%tD", new Date())` | `10/28/26` |
| `%%` | Literal `%` sign | `String.format("50%%")` | `50%` |

---

## Width and Alignment

**Width** = minimum number of characters. By default, right-aligned.

```java
String.format("%10d", 42);     // "        42"  (right-aligned, padded with spaces)
String.format("%-10d", 42);    // "42        "  (left-aligned, with - flag)
String.format("%010d", 42);    // "0000000042"  (zero-padded, with 0 flag)
```

---

## Precision (for floats and Strings)

```java
String.format("%.2f", 3.14159);   // "3.14"     → 2 decimal places
String.format("%.5f", 3.14);      // "3.14000"  → 5 decimal places
String.format("%.4s", "Hello");   // "Hell"     → truncate String to 4 chars
```

---

## Flags

| Flag | Meaning | Example | Output |
|------|---------|---------|--------|
| `-` | Left-align | `%-10d` with `42` | `"42        "` |
| `0` | Zero-pad | `%010d` with `42` | `"0000000042"` |
| `+` | Always show sign | `%+d` with `42` | `"+42"` |
| ` ` (space) | Space before positive | `"% d"` with `42` | `" 42"` |
| `,` | Grouping separator | `%,d` with `1000000` | `"1,000,000"` |
| `(` | Negative in parentheses | `%(d` with `-42` | `"(42)"` |

---

## All Specifiers — Practical Examples

### `%d` — Integer

```java
int score = 1500;
String s = String.format("Your score: %d", score);
// → "Your score: 1500"

String s2 = String.format("Score: %,d", 1000000);
// → "Score: 1,000,000"
```

### `%f` and `%.Nf` — Floating Point

```java
double price = 49.9;
String s = String.format("Price: %.2f", price);
// → "Price: 49.90"

String s2 = String.format("Pi = %.5f", Math.PI);
// → "Pi = 3.14159"
```

### `%s` — String

```java
String name = "Alice";
String s = String.format("Hello, %s!", name);
// → "Hello, Alice!"

String s2 = String.format("%S", "hello");   // uppercase
// → "HELLO"
```

### `%c` — Character

```java
char grade = 'A';
String s = String.format("Grade: %c", grade);
// → "Grade: A"

// can also pass an int — it prints the corresponding char
String s2 = String.format("%c", 65);
// → "A"  (ASCII 65 = 'A')
```

### `%b` — Boolean

```java
boolean isValid = true;
String s = String.format("Valid: %b", isValid);
// → "Valid: true"

// NOTE: %b on a non-null non-boolean always prints "true"
String s2 = String.format("%b", "anything");
// → "true"
```

### `%%` — Literal Percent Sign

```java
String s = String.format("Discount: %d%%", 20);
// → "Discount: 20%"
```

### `%n` — Newline

```java
String s = String.format("Line 1%nLine 2%nLine 3");
// → Line 1
//   Line 2
//   Line 3
```

> Prefer `%n` over `\n` inside `String.format()` — `%n` uses the platform's native line separator.

---

## Multiple Arguments

Arguments are matched to specifiers **left to right**, in order:

```java
String s = String.format(
    "Name: %s | Age: %d | GPA: %.2f | Pass: %b",
    "Bob", 20, 8.567, true
);
// → "Name: Bob | Age: 20 | GPA: 8.57 | Pass: true"
```

---

## `String.format()` vs `printf()`

`System.out.printf()` is a shortcut — it does `String.format()` + prints, but returns nothing (cannot store).

```java
// These two are equivalent in output:
System.out.println(String.format("Hello %s", "Alice"));
System.out.printf("Hello %s%n", "Alice");

// But only String.format() lets you store it:
String msg = String.format("Hello %s", "Alice");  // ✅ stored
```

---

## Quick Reference Card

```
%d   →  integer
%f   →  float/double  (use %.2f for 2 decimal places)
%s   →  String        (use %S for UPPERCASE)
%c   →  char
%b   →  boolean
%n   →  newline
%%   →  literal %
%10d →  right-align in width 10
%-10d→  left-align  in width 10
%010d→  zero-pad    to width 10
%,d  →  thousands separator  (e.g. 1,000,000)
```

