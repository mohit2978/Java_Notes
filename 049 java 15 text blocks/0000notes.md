# Java 15: Text Block

## The Problem

Following are the 2 common use-cases for using multiline strings in Java code:

```java
String query = "SELECT e.id, e.name\n"
             + "FROM employees e\n"
             + "WHERE e.salary > 6000\n"
             + "ORDER BY e.name ASC;";
```

```java
String jsonString = "{\n" +
                "    \"name\": \"Shrayansh Jain\",\n" +
                "    \"country\": \"India\",\n" +
                "    \"profession\": \"Software Engineer\"\n" +
                "}";
```

Disadvantages of the above multi-line Strings:

- Difficult to read due to too many special characters:
  - `\n` : newline character
  - `\\` : escape character
  - `+` : string concatenation
- Error prone.
- Hard to maintain, as a small change requires editing multiple lines carefully.
- Not good for copy-paste, as we cannot directly copy the SQL from our IDE to a DB tool or JSON validator without cleanup.

Example: I intentionally removed the `,` below, but it's very difficult to identify.

```java
String jsonString = "{\n" +
                "    \"name\": \"Shrayansh Jain\"\n" +
                "    \"country\": \"India\",\n" +
                "    \"profession\": \"Software Engineer\"\n" +
                "}";
```

## Solution: Text Block

- It is **finalized in Java 15**.
- It's a multi-line string literal used to make writing and reading multi-line text easier.
- It starts and ends with three double quotes (`"""`).

```java
String text = """
              This is a multiline text block.
              Which is easy to read and write.
              """;
```

Now let's see the same 2 examples with Text Block:

```java
String query = """
    SELECT e.id, e.name
    FROM employees e
    WHERE e.salary > 6000
    ORDER BY e.name ASC;
    """;
```

```java
String jsonString = """
    {
        "name": "Shrayansh Jain",
        "country": "India",
        "profession": "Software Engineer"
    }
    """;
```

![text block json](images/text-block-json-method.png)

## How it works internally

Internally, a text block (`"""`) is compiled into a regular `String` object only.

.class file:

![compiled json string](images/compiled-json-string.png)

But during compilation it follows certain rules:

### 1. Opening delimiter

After the opening delimiter (`"""`), text or content is **not allowed on the same line**.

![valid opening delimiter](images/opening-delimiter-valid.png)

![illegal text block start](images/opening-delimiter-error.png)

**Why so?** Because the compiler tries to remove the indentation (the number of spaces before the text). This rule makes the compiler's job easy: it can clearly determine how many white spaces need to be removed.

Example:

Without the rule (compiler is confused now, how many front spaces to remove, 0 or 4):

![indentation without the rule](images/indent-without-rule.png)

With the rule (compiler can easily determine the number of whitespaces it needs to remove before the text; here 4 spaces on the content line vs 0 spaces):

![indentation with the rule](images/indent-with-rule.png)

### 2. Indentation (Leading Whitespaces)

All white spaces before the **leftmost** text or content are removed. Any white space after this leftmost content is preserved.

![leftmost content](images/leftmost-content.png)

**How it works:**

The compiler scans **every non-empty line** (including the closing `"""`) and finds the one with the **fewest leading spaces** — that is the *leftmost* line. The number of spaces on that line becomes the **strip amount**. That exact number of spaces is then removed from the front of **every** line.

```
Step 1: Find the line with the fewest leading spaces  →  that is the "leftmost" content
Step 2: Count its leading spaces                      →  this is the "strip amount"
Step 3: Remove that many spaces from ALL lines        →  uniform shift left
Step 4: Any extra spaces beyond the strip amount      →  kept as-is (preserved)
```

**Example:**

```java
String json = """
              {
                  "name": "Alice",
              }
              """;
```

| Line             | Leading Spaces                    |
|------------------|-----------------------------------|
| `{`              | 14  ← **leftmost (tied)**         |
| `"name": ...`    | 18                                |
| `}`              | 14  ← **leftmost (tied)**         |
| `"""` (closing)  | 14  ← **leftmost (tied)**         |

All three (`{`, `}`, closing `"""`) are **tied** as the leftmost — they all have 14 leading spaces.

Strip amount = **14** (the minimum across all lines). After stripping:

```
{
    "name": "Alice",
}
```

- `{`, `}`, `"""` → 14 − 14 = **0 spaces** (they were all at the leftmost position)
- `"name"` line → 18 − 14 = **4 spaces preserved** (relative indent kept)

> Think of it as **shifting the entire block left** until the leftmost line touches the wall. All other lines shift by the same amount, keeping their relative positions intact.

**The closing `"""` position controls the strip amount:**

| Closing `"""` position | Effect |
|---|---|
| Aligned with content (same indent) | Content lines get 0 leading spaces — cleanest output |
| More indented than content | Content's own indent becomes the strip amount |
| At column 0 (no indent) | Strip amount = 0 → all spaces in content are preserved |

**Best practice:** align the closing `"""` with the leftmost content line for clean, zero-indented output.

### 3. Trailing Whitespace

By default all trailing white spaces are removed, but if we want to keep them then we have to add `\s` at the end.

**Without `\s`:** trailing space is removed.

![trailing space without \s](images/trailing-space-removed.png)

![compiled - trailing space removed](images/trailing-space-removed-compiled.png)

**With `\s`:** trailing space is preserved.

![trailing space with \s](images/trailing-space-s-escape.png)

![compiled - trailing space preserved](images/trailing-space-s-escape-compiled.png)

### 4. Continuation character

- By default in a text block, for each new line, a new line char (`\n`) is added in the compiled string.

![no continuation char](images/no-continuation-char.png)

Compiled:

![compiled - newline per line](images/no-continuation-char-compiled.png)

- If we want a continuation, we need to use the continuation char (`\`) at the end of a line.

```java
String text = """
    This is a single line \
    even though it looks \
    like multiple lines.
    """;
```

Compiled (used continuation char):

![compiled - continuation char](images/continuation-char-compiled.png)

## Methods we can apply on Text Blocks

As mentioned earlier, it's compiled to a normal `String` only, so all methods applicable on `String` are also applicable on Text Blocks.

```java
String json = """
    {
        "name": "Shrayansh",
        "country": "India"
    }
    """.toUpperCase();
```

![toUpperCase on text block](images/method-touppercase.png)

Output:

![toUpperCase output](images/method-touppercase-output.png)

Like strings, all these methods are available:

![String methods available on text block](images/method-autocomplete.png)

`formatted()` example:

![formatted on text block](images/method-formatted.png)

Output:

![formatted output](images/method-formatted-output.png)
