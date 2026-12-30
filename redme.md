 # 1.Math.abs()
`Math.abs()` in Java returns the **absolute value** of a number (removes the negative sign).

Examples:

```java
Math.abs(5);    // 5
Math.abs(-5);   // 5
Math.abs(0);    // 0
```

**In your 3Sum Closest problem:**

Suppose:

- `target = 10`
- `sum = 12`
- `closest = 7`

Then:

```java
Math.abs(target - sum);      // 2
Math.abs(target - closest);  // 3
```

Since `2 < 3`, `sum` is closer to the target.

So we update:

```java
closest = sum;
```

**Remember:** `Math.abs()` helps calculate the distance between two numbers, regardless of whether the difference is positive or negative.

`StringBuilder` in Java is a **class used to create and modify strings without creating new String objects every time.**

Simply put, it allows you to change a string efficiently.

# 2 .StringBuilder
## **1. Why do we need StringBuilder?**

In Java, `String` is **immutable**, meaning once created, its value cannot be changed.

Example:

```java
String s = "Hello";
s = s + " World";
```

Java creates a new String object instead of modifying the existing one.

`StringBuilder` solves this problem by modifying the same object.

## **2. Basic example**

```java
StringBuilder sb = new StringBuilder("Hello");

sb.append(" World");

System.out.println(sb);
```

**Output:**

```plaintext
Hello World
```

Here, `append()` adds text to the existing StringBuilder.

## **3. Important StringBuilder methods**

| Method       | What it does                   | Example                   |
| ------------ | ------------------------------ | ------------------------- |
| `append()`   | Adds characters at the end     | `sb.append("Hi")`         |
| `insert()`   | Inserts characters at an index | `sb.insert(0, "Hi")`      |
| `delete()`   | Deletes characters             | `sb.delete(0, 2)`         |
| `reverse()`  | Reverses the string            | `sb.reverse()`            |
| `replace()`  | Replaces characters            | `sb.replace(0, 2, "Hey")` |
| `charAt()`   | Gets character at index        | `sb.charAt(0)`            |
| `length()`   | Returns length                 | `sb.length()`             |
| `toString()` | Converts to String             | `sb.toString()`           |

## **4. String vs StringBuilder**

| Feature                                | String    | StringBuilder |
| -------------------------------------- | --------- | ------------- |
| Mutable?                               | No        | Yes           |
| Can modify existing object?            | No        | Yes           |
| Performance for repeated modifications | Slower    | Faster        |
| Thread-safe?                           | Immutable | No            |

## **5. Important for LeetCode (DSA)**

You will frequently use `StringBuilder` in string problems.

**Example: Reverse a String**

```java
class Solution {
    public String reverseString(String s) {

        StringBuilder sb = new StringBuilder(s);

        return sb.reverse().toString();
    }
}
```

**Output:**

Input: `"hello"`

Output: `"olleh"`

### **Remember these two things**

- `StringBuilder` → Use when you need to modify strings frequently.
- `toString()` → Use when you need to convert StringBuilder back into a String.



DSA tip

&#x20;In LeetCode string problems, get comfortable with `append()`, `reverse()`, `charAt()`, and `toString()`.
