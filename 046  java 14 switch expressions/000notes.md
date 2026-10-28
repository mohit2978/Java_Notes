# Java 14: Switch Enhancements



We have already covered the Switch statement (control flow statements, selection: switch statement and switch expression).

## Classic way of writing a Switch Statement

```java
enum Days {
    MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY;
}
```


```java
// number of characters
Days day = Days.FRIDAY;

switch (day) {
    case MONDAY:
    case FRIDAY:
    case SUNDAY:
        System.out.println(6);
        break;
    case TUESDAY:
        System.out.println(7);
        break;
    case THURSDAY:
    case SATURDAY:
        System.out.println(8);
        break;
    case WEDNESDAY:
        System.out.println(9);
        break;
}
```

![old switch - case stacking](images/old-case-stacking.png)

OR

![old switch - separate cases](images/old-separate-cases.png)

There are many problems with the old Switch statement. Let's see them one by one, and how the Java 14 Switch features resolved them.

---

## 1st: Multiple lines of Case Stacking

- **Old Switch statement:** each case needs its own line.
- **Java 14 Switch:** comma separated case grouping.

![old switch - case stacking](images/old-case-stacking.png)

![old switch - separate cases](images/old-separate-cases.png)

Java 14:

![comma separated cases](images/old-comma-cases.png)

---

## 2nd: Fall through by default

**Old Switch statement** - a missed `break`:

![missed break](images/fall-through-missing-break.png)

Output:

![fall through output](images/fall-through-output.png)

Because of the missing `break`, it falls through to the next case and executes that also.

**Java 14 Switch:**

- New form of Switch label, i.e. `case L ->`, tells that only the code to the right of the label needs to be executed if the label is matched.
- No need to add `break` for each case now.

![arrow switch statement](images/arrow-switch-statement.png)

---

## 3rd: No Value Return

**Old Switch statement:**

![old switch - count](images/old-switch-count.png)

**Java 14 Switch:**

- Can be used as an **expression**.so at end put a semicolon.

![switch expression](images/switch-expression-value.png)

- If there is a block, we can use `yield`.yield returns a value.

![switch expression with yield](images/switch-expression-yield.png)

- If there is only 1 statement, just write it after `->` (as above).else need a block of `{}`.

---

## 4th: No exhaustiveness check

**Old Switch statement:** the compiler doesn't force us to cover all values.

![old switch - no exhaustiveness](images/old-no-exhaustiveness.png)

If you run the above code, you will see output `0`, as `Days.FRIDAY` is not matched with any case.

**Java 14 Switch:** when we use Switch as an expression, the compiler will force us to cover all the cases.

![expression not covering all cases](images/expression-missing-cases.png)

![compile error - not exhaustive](images/error-not-exhaustive.png)

So we should cover all possible cases; use `default` if we are not sure what all cases can come.

![expression with default](images/expression-default.png)

OR

![expression with default throwing exception](images/expression-default-throw.png)

---

## 5th: All Case blocks share the same scope

**Old Switch statement:** all cases share one scope, so the same variable name can't be declared again.

![old switch - shared scope](images/old-shared-scope.png)

![compile error - variable already defined](images/error-already-defined.png)

To resolve this, we have to explicitly use blocks:

![old switch - colon with braces](images/old-colon-with-braces.png)

**Java 14 Switch:** each `case` with `->` is treated as an independent scope.

![arrow cases have independent scope](images/arrow-independent-scope.png)

---

## Old Style `case L:` with the new feature

- Before Java 14, colon cases could not return values. Now they can, via `yield`.
- We still need `break` if it's just a statement switch (not returning a value), else it will fall through.

  > **Explanation:**
  > In Java, there are two kinds of switch constructs:
  >
  > | Type | Purpose | Needs `break`? |
  > |------|---------|----------------|
  > | **Switch Expression** | Returns a value (used with `->` or `yield`) | ❌ No — each arm is isolated |
  > | **Switch Statement** | Executes side-effects (no returned value) | ✅ Yes — or it falls through |
  >
  > **Fall-through** means: if you omit `break`, execution continues into the next `case` block automatically, even if that case's label doesn't match.
  >
  > ```java
  > // Statement switch — needs break!
  > switch (day) {
  >     case MONDAY:
  >         System.out.println("Monday");
  >         // ⚠️ No break here → falls through to TUESDAY!
  >     case TUESDAY:
  >         System.out.println("Tuesday"); // also prints if day == MONDAY
  >         break;
  > }
  >
  > // Expression switch (Java 14+) — no break needed
  > String result = switch (day) {
  >     case MONDAY -> "Monday";   // isolated, no fall-through
  >     case TUESDAY -> "Tuesday";
  > };
  > ```
  >
  > So when using **old-style colon `case L:`** syntax (even with the new `yield` feature), you must still add `break` to prevent unintended fall-through if the case is not returning a value.

![colon cases with yield](images/colon-with-yield.png)

`:` colon is always fallthrough ,so always need a break statement but `->` is not fallthrough so never need break.
