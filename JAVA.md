# Java Full Course Notes (Simple English)

Topic order follows the [W3Schools Java Tutorial](https://www.w3schools.com/java/default.asp). Explanations and examples are written fresh for these notes.

**How to read the marks**

| Mark | Meaning |
|---|---|
| ⚠️ **TRAP** | A mistake many coders make |
| 💡 **TIP** | A good habit or shortcut |
| 🧠 **REMEMBER** | Must know by heart |
| ➕ **EXTRA** | Added by me, useful in real code and interviews |

**How to study:** type every example yourself. Change one thing. Guess the output. Then run it.

## Contents
1. [Basics](#1-basics)
2. [Variables and Data Types](#2-variables-and-data-types)
3. [Operators](#3-operators)
4. [Strings, Math, Booleans](#4-strings-math-booleans)
5. [Conditions and Switch](#5-conditions-and-switch)
6. [Loops](#6-loops)
7. [Arrays](#7-arrays)
8. [Methods, Scope, Recursion](#8-methods-scope-recursion)
9. [OOP: Classes and Objects](#9-oop-classes-and-objects)
10. [OOP: Inheritance, Polymorphism, Abstraction](#10-oop-inheritance-polymorphism-abstraction)
11. [Inner Classes, Enums, Records](#11-inner-classes-enums-records)
12. [User Input and Date](#12-user-input-and-date)
13. [Errors and Exceptions](#13-errors-and-exceptions)
14. [Files and I/O Streams](#14-files-and-io-streams)
15. [Collections](#15-collections)
16. [Advanced Java](#16-advanced-java)
17. [Problem Solving Patterns](#17-problem-solving-patterns)
18. [Revision Sheet](#18-revision-sheet)

---

## 1. Basics

### What is Java?
Java is an object-oriented language. You write code once and it runs on any system that has Java.

| Word | Meaning |
|---|---|
| **JDK** | Kit to write and compile code (install this) |
| **JRE** | Things needed to run Java programs |
| **JVM** | The machine that runs the bytecode |

Flow: `Main.java` → `javac` → `Main.class` (bytecode) → `java` (JVM runs it)

```bash
javac Main.java   # compile
java Main         # run (no .class here)
```

### First program

```java
public class Main {
  public static void main(String[] args) {
    System.out.println("Hello World");
  }
}
```

| Part | Meaning |
|---|---|
| `public class Main` | A class. All code lives inside a class |
| `public` | Anyone can call it |
| `static` | Runs without creating an object |
| `void` | Returns nothing |
| `String[] args` | Text given from the command line |
| `System.out.println` | Print and go to next line |

🧠 **REMEMBER**
- Java is **case-sensitive**: `name` and `Name` are different.
- Every statement ends with `;`.
- A `public` class must be in a file with the **same name**.
- Blocks use `{ }`.

➕ **EXTRA:** Java 25 and newer also allows a short form: `void main() { IO.println("Hi"); }`. Learn the long form first, because you will see it everywhere.

### Output

```java
System.out.print("A");          // stays on same line
System.out.println("B");        // prints, then new line
System.out.println(3 + 4);      // 7
System.out.println("3 + 4");    // 3 + 4
System.out.printf("%s is %d years, %.2f marks%n", "Ravi", 20, 91.456);
```

| Format | Use |
|---|---|
| `%d` | whole number |
| `%f`, `%.2f` | decimal, 2 places |
| `%s` | text |
| `%c` | one character |
| `%b` | boolean |
| `%n` | new line |

⚠️ **TRAP:** `+` works from left to right.
```java
System.out.println(1 + 2 + "a");   // 3a
System.out.println("a" + 1 + 2);   // a12
System.out.println("a" + (1 + 2)); // a3
```

### Comments

```java
// one line comment
/* many
   lines */
/** Javadoc: used to make documentation */
```

💡 **TIP:** Write *why* you did something, not *what* the line does.

---

## 2. Variables and Data Types

### Variables

```java
int age = 20;                 // type name = value
int x = 1, y = 2, z = 3;      // many at once
int a, b, c;
a = b = c = 50;               // same value to all
final double PI = 3.14159;    // constant, cannot change
System.out.println("Age: " + age + ", sum: " + (x + y + z) + ", " + a + " " + PI);
```

**Naming rules**
- Can use letters, digits, `_`, `$`. Cannot start with a digit.
- No spaces. No keywords (`class`, `int`, `for`).

| Thing | Style | Example |
|---|---|---|
| variable, method | camelCase | `totalMarks` |
| class | PascalCase | `BankAccount` |
| constant | UPPER_CASE | `MAX_SIZE` |

⚠️ **TRAP:** A local variable has **no default value**. Using it before giving a value is a compile error. Class fields do get defaults (`0`, `false`, `null`).

⚠️ **TRAP:** `final` locks the **variable**, not the object.
```java
final int[] nums = {1, 2};
nums[0] = 99;          // allowed
// nums = new int[5];  // ERROR
```

### Primitive types (8)

| Type | Size | Range / use | Example |
|---|---|---|---|
| `byte` | 1 byte | -128 to 127 | `byte b = 100;` |
| `short` | 2 bytes | -32,768 to 32,767 | `short s = 30000;` |
| `int` | 4 bytes | about ±2.1 billion | `int i = 100000;` |
| `long` | 8 bytes | very big | `long l = 9_000_000_000L;` |
| `float` | 4 bytes | about 6-7 digits | `float f = 5.75f;` |
| `double` | 8 bytes | about 15-16 digits | `double d = 19.99;` |
| `char` | 2 bytes | one character | `char c = 'A';` |
| `boolean` | JVM decides | `true` / `false` | `boolean ok = true;` |

**Non-primitive (reference) types:** `String`, arrays, classes, interfaces. They hold a **reference** (address) to an object and can be `null`.

⚠️ **TRAP:** `long` needs `L`, `float` needs `f`. `'A'` is a char, `"A"` is a String.

⚠️ **TRAP: overflow.** Java does not warn you.
```java
int max = Integer.MAX_VALUE;
System.out.println(max + 1);          // -2147483648
long wrong = 100000 * 100000;         // int math first, wrong
long right = 100000L * 100000;        // correct
System.out.println(wrong + " " + right);
```

⚠️ **TRAP: decimals are not exact.**
```java
System.out.println(0.1 + 0.2);                       // 0.30000000000000004
System.out.println(Math.abs(0.1 + 0.2 - 0.3) < 1e-9); // true (compare like this)
```
💡 **TIP:** For money use `BigDecimal`: `new BigDecimal("0.1")` (pass a String).

### `char` is also a number
```java
char c = 'A';
System.out.println(c);             // A
System.out.println(c + 1);         // 66
System.out.println((char)(c + 1)); // B
System.out.println('7' - '0');     // 7  (digit char to int)
```

### `var`
```java
var count = 10;        // int
var name = "Asha";     // String
// count = "ten";      // ERROR: type is fixed
System.out.println(count + name);
```
🧠 `var` works only for **local** variables, and needs a value on the same line.

### Type casting

**Widening (automatic):** `byte → short → int → long → float → double` (`char → int` too)

**Narrowing (manual):** you write `(type)`. Data can be lost.

```java
int i = 9;
double d = i;                    // 9.0
int back = (int) 9.99;           // 9 (cuts, does not round)
long r = Math.round(9.99);       // 10
byte small = (byte) 130;         // -126 (wraps around)
System.out.println(d + " " + back + " " + r + " " + small);
```

⚠️ **TRAP:** `byte`, `short`, `char` become `int` in math.
```java
byte a = 10, b = 20;
// byte c = a + b;        // ERROR
byte c = (byte) (a + b);
a += 5;                   // OK, += casts for you
System.out.println(c + " " + a);
```

---

## 3. Operators

### Arithmetic
`+  -  *  /  %  ++  --`

```java
System.out.println(7 / 2);     // 3   (int / int = int)
System.out.println(7 / 2.0);   // 3.5
System.out.println(7 % 2);     // 1   (remainder)
System.out.println(-7 % 3);    // -1  (sign follows left side)
```

⚠️ **TRAP:** `int / 0` crashes (`ArithmeticException`). `5.0 / 0` gives `Infinity`.

### `++x` and `x++`
```java
int x = 5;
System.out.println(x++);  // 5, then x = 6
System.out.println(++x);  // x = 7, prints 7
x = x++;                  // x stays 7 (surprise!)
System.out.println(x);
```

### Assignment, comparison, logical

| Group | Operators |
|---|---|
| Assignment | `=  +=  -=  *=  /=  %=  &=  \|=  ^=  <<=  >>=` |
| Comparison | `==  !=  >  <  >=  <=` |
| Logical | `&&` (and), `\|\|` (or), `!` (not) |
| ➕ Bitwise | `&  \|  ^  ~  <<  >>  >>>` |

🧠 **Short circuit:** in `a && b`, if `a` is false, `b` never runs. In `a || b`, if `a` is true, `b` never runs.
```java
String s = null;
if (s != null && s.length() > 0) System.out.println("has text");
else System.out.println("empty");   // safe, no crash
```

### Precedence (high to low)
`()` → `++ -- !` → `* / %` → `+ -` → `< > <= >=` → `== !=` → `&&` → `||` → `=`

💡 **TIP:** When unsure, use brackets.

➕ **EXTRA bit tricks**
```java
int n = 10;
System.out.println((n & 1) == 0);  // true -> even
System.out.println(n << 1);        // 20 (times 2)
System.out.println(n >> 1);        // 5  (divide by 2)
```

---

## 4. Strings, Math, Booleans

### String methods

```java
String s = "Hello Java";
System.out.println(s.length());             // 10
System.out.println(s.charAt(0));            // H
System.out.println(s.indexOf("Java"));      // 6  (-1 if not found)
System.out.println(s.substring(0, 5));      // Hello (end not included)
System.out.println(s.toUpperCase());        // HELLO JAVA
System.out.println(s.toLowerCase());        // hello java
System.out.println(s.contains("ell"));      // true
System.out.println(s.startsWith("He"));     // true
System.out.println(s.replace('a', 'o'));    // Hello Jovo
System.out.println("  hi  ".trim());        // hi   (strip() also works)
System.out.println(String.join("-", "a", "b"));  // a-b
System.out.println("x,y,z".split(",").length);   // 3
System.out.println("apple".compareTo("banana") < 0); // true
System.out.println("ab".repeat(3));         // ababab
System.out.println("".isEmpty() + " " + "  ".isBlank()); // true true
```

⚠️ **TRAP #1 (the most famous one): use `equals`, not `==`.**
```java
String a = "java";
String b = new String("java");
System.out.println(a == b);                 // false (different objects)
System.out.println(a.equals(b));            // true  (same text)
System.out.println("JAVA".equalsIgnoreCase(a)); // true
```

⚠️ **TRAP #2: Strings cannot change (immutable).**
```java
String s = "abc";
s.toUpperCase();                 // result is thrown away
System.out.println(s);           // abc
s = s.toUpperCase();             // save it
System.out.println(s);           // ABC
```

⚠️ **TRAP #3:** `length()` for String, `length` (no brackets) for array, `size()` for collections.

### Numbers and Strings
```java
System.out.println("10" + 20);                     // 1020
System.out.println(Integer.parseInt("10") + 20);   // 30
System.out.println(Double.parseDouble("2.5") * 2); // 5.0
System.out.println(String.valueOf(99).length());   // 2
```

### Special characters
| Code | Result |
|---|---|
| `\"` | `"` |
| `\'` | `'` |
| `\\` | `\` |
| `\n` | new line |
| `\t` | tab |

➕ **EXTRA: text block** (Java 15+)
```java
String json = """
    { "name": "Asha" }
    """;
System.out.print(json);
```

### StringBuilder (changeable text)
```java
StringBuilder sb = new StringBuilder("abc");
sb.append("def");        // abcdef
sb.insert(0, "X");       // Xabcdef
sb.deleteCharAt(0);      // abcdef
sb.setCharAt(0, 'A');    // Abcdef
sb.reverse();            // fedcbA
System.out.println(sb.toString());
```
💡 **TIP:** Joining text inside a loop? Use `StringBuilder`. `s += x` in a loop creates many new objects and is slow.

### Math
```java
System.out.println(Math.max(5, 10));     // 10
System.out.println(Math.min(5, 10));     // 5
System.out.println(Math.abs(-4));        // 4
System.out.println(Math.sqrt(64));       // 8.0
System.out.println(Math.pow(2, 10));     // 1024.0 (double!)
System.out.println(Math.ceil(4.1));      // 5.0
System.out.println(Math.floor(4.9));     // 4.0
System.out.println(Math.round(-2.5));    // -2

// random whole number from 1 to 6
int dice = (int) (Math.random() * 6) + 1;
System.out.println(dice >= 1 && dice <= 6);
```
⚠️ **TRAP:** `(int) Math.random() * 6` is always `0`. The cast runs first.

### Booleans
```java
int age = 20;
boolean adult = age >= 18;
System.out.println(adult);   // true
```
💡 Write `if (adult)`, not `if (adult == true)`.

---

## 5. Conditions and Switch

### if / else if / else
```java
int marks = 72;
if (marks >= 90) {
  System.out.println("A");
} else if (marks >= 60) {
  System.out.println("B");
} else {
  System.out.println("C");
}
```

⚠️ **TRAP:** Order matters. Put the strictest condition first.
⚠️ **TRAP:** `if (x > 0);` has an empty body. The block after it always runs.
💡 **TIP:** Always use `{ }`, even for one line.

### Ternary (short if)
```java
int n = 7;
String type = (n % 2 == 0) ? "even" : "odd";
System.out.println(type);
```

### Nested if and logical operators
```java
int age = 25;
boolean hasId = true, isBanned = false;
if (age >= 18) {
  if (hasId && !isBanned) System.out.println("Enter");
}
```

### Switch (old style)
```java
int day = 2;
switch (day) {
  case 1:
    System.out.println("Mon");
    break;
  case 2:
    System.out.println("Tue");
    break;
  default:
    System.out.println("Other");
}
```
⚠️ **TRAP:** Forget `break` and code **falls through** into the next case.

➕ **EXTRA: new switch** (Java 14+). No `break`, can return a value.
```java
int day = 6;
String kind = switch (day) {
  case 1, 2, 3, 4, 5 -> "Weekday";
  case 6, 7 -> "Weekend";
  default -> "Invalid";
};
System.out.println(kind);
```
🧠 Switch works with `byte, short, char, int`, their wrappers, `String`, `enum`. Java 21 adds type patterns. It does not take `long`, `float`, `double`, `boolean` as plain cases.

---

## 6. Loops

| Loop | Use when |
|---|---|
| `for` | you know the count |
| `while` | you do not know the count |
| `do...while` | must run at least once |
| for-each | read every item |

```java
int i = 0;
while (i < 3) {
  System.out.println(i);
  i++;                       // forget this = infinite loop
}

int j = 10;
do {
  System.out.println("runs once");
} while (j < 5);             // note the ;

for (int k = 0; k < 3; k++) System.out.println(k);

String[] cars = {"BMW", "Kia"};
for (String car : cars) System.out.println(car);
```

`for (start; condition; update)` → start runs once, condition is checked **before** each round, update runs **after** each round.

### Nested loops (patterns)
```java
for (int row = 1; row <= 3; row++) {
  for (int col = 1; col <= row; col++) System.out.print("*");
  System.out.println();
}
```

### break and continue
```java
for (int i = 0; i < 10; i++) {
  if (i == 2) continue;   // skip this round
  if (i == 5) break;      // stop the loop
  System.out.print(i);    // 0134
}
System.out.println();

outer:                    // ➕ label: leave both loops
for (int r = 0; r < 3; r++) {
  for (int c = 0; c < 3; c++) {
    if (c == 2) break outer;
    System.out.print(r + "" + c + " ");
  }
}
```

⚠️ **TRAP:** For-each cannot change array items. The loop variable is only a copy.
```java
int[] a = {1, 2, 3};
for (int v : a) v = v * 10;               // no effect
for (int i = 0; i < a.length; i++) a[i] *= 10;  // works
System.out.println(a[0]);                 // 10
```

---

## 7. Arrays

Fixed size, same type, index starts at **0**.

```java
int[] a = {10, 20, 30};
int[] b = new int[5];             // all 0
String[] s = new String[2];       // all null
a[0] = 99;
System.out.println(a.length);             // 3
System.out.println(a[a.length - 1]);      // last item: 30
System.out.println(b[0] + " " + s[0]);    // 0 null
```

⚠️ **TRAP:** `a[a.length]` throws `ArrayIndexOutOfBoundsException`.

### Loop, sum, max
```java
int[] a = {4, 9, 2};
int sum = 0, max = a[0];          // start max with first item, not 0
for (int v : a) {
  sum += v;
  if (v > max) max = v;
}
System.out.println(sum + " " + max + " " + (double) sum / a.length);
```

### Arrays helper class
```java
import java.util.Arrays;

public class Main {
  public static void main(String[] args) {
    int[] a = {5, 1, 4};
    Arrays.sort(a);
    System.out.println(Arrays.toString(a));             // [1, 4, 5]
    System.out.println(Arrays.binarySearch(a, 4));      // 1 (array must be sorted)
    int[] copy = Arrays.copyOf(a, a.length);
    System.out.println(Arrays.equals(a, copy));         // true
    System.out.println(a == copy);                      // false
    Arrays.fill(copy, 7);
    System.out.println(Arrays.toString(copy));          // [7, 7, 7]
  }
}
```

⚠️ **TRAP:** `System.out.println(array)` prints junk like `[I@1b6d3586`. Use `Arrays.toString`.

⚠️ **TRAP:** `int[] b = a;` does **not** copy. Both names point to the same array.

### 2D arrays
```java
int[][] m = { {1, 2, 3}, {4, 5} };    // rows can differ in length
System.out.println(m[1][0]);          // 4
for (int[] row : m) {
  for (int v : row) System.out.print(v + " ");
  System.out.println();
}
```

---

## 8. Methods, Scope, Recursion

### Method = named block of code
```java
public class Main {
  static void greet(String name) {          // parameter
    System.out.println("Hi " + name);
  }

  static int add(int a, int b) {            // returns int
    return a + b;
  }

  public static void main(String[] args) {
    greet("Ravi");                          // argument
    System.out.println(add(2, 3));          // 5
  }
}
```

### Java always passes by value
```java
public class Main {
  static void change(int x, int[] arr) {
    x = 100;              // only the copy changes
    arr[0] = 100;         // same object, so caller sees it
    arr = new int[]{-1};  // only the local reference changes
  }

  public static void main(String[] args) {
    int n = 1;
    int[] data = {1};
    change(n, data);
    System.out.println(n + " " + data[0]);   // 1 100
  }
}
```
🧠 For objects, Java copies the **reference**.

### Overloading (same name, different parameters)
```java
public class Main {
  static int sum(int a, int b) { return a + b; }
  static double sum(double a, double b) { return a + b; }
  static int sum(int... nums) {             // ➕ varargs: any count
    int t = 0;
    for (int v : nums) t += v;
    return t;
  }

  public static void main(String[] args) {
    System.out.println(sum(1, 2));        // 3
    System.out.println(sum(1.5, 2.0));    // 3.5
    System.out.println(sum(1, 2, 3, 4));  // 10
  }
}
```
⚠️ **TRAP:** Changing **only** the return type is not overloading. It is an error.

### Scope
A variable lives only inside the `{ }` where it was made.
```java
int x = 1;
{
  int y = 2;
  System.out.println(x + y);
}
// System.out.println(y);   // ERROR
for (int i = 0; i < 2; i++) { }
// i is gone here
```

### Recursion
A method that calls itself. It needs:
1. **Base case**: when to stop
2. **Smaller step**: move toward the base case

```java
public class Main {
  static long fact(int n) {
    if (n <= 1) return 1;          // base case
    return n * fact(n - 1);        // smaller step
  }

  static int fib(int n) {
    return n < 2 ? n : fib(n - 1) + fib(n - 2);
  }

  public static void main(String[] args) {
    System.out.println(fact(5));   // 120
    System.out.println(fib(10));   // 55
  }
}
```
⚠️ **TRAP:** No base case → `StackOverflowError`.
💡 Plain recursive `fib` is very slow for big `n`. Use a loop or save results (memoization).

---

## 9. OOP: Classes and Objects

**Class** = blueprint. **Object** = real thing made from it.

Four pillars: **Encapsulation, Inheritance, Polymorphism, Abstraction**.

### Fields, methods, constructor, `this`
```java
class Car {
  String model;              // field (attribute)
  int year;
  static int count = 0;      // shared by all objects

  Car() {                    // constructor
    this("Unknown", 2000);   // calls the other one (must be first)
  }

  Car(String model, int year) {
    this.model = model;      // this.model = field, model = parameter
    this.year = year;
    count++;
  }

  void show() {
    System.out.println(model + " " + year);
  }

  @Override
  public String toString() { // used when you print the object
    return "Car(" + model + ")";
  }
}

public class Main {
  public static void main(String[] args) {
    Car a = new Car("Swift", 2022);
    Car b = new Car();
    a.show();
    System.out.println(b);          // Car(Unknown)
    System.out.println(Car.count);  // 2
  }
}
```

🧠 **Constructor:** same name as class, **no return type**, runs on `new`.

⚠️ **TRAP:** If you write any constructor, Java no longer gives the free empty one.

⚠️ **TRAP:** `void Car() {}` is a normal method, not a constructor.

⚠️ **TRAP:** Writing `model = model;` in a constructor does nothing to the field. Use `this.model`.

⚠️ **TRAP:** A `static` method cannot use normal fields or `this` directly. It has no object.

### Access modifiers

| Modifier | Same class | Same package | Subclass (other package) | Everywhere |
|---|---|---|---|---|
| `private` | ✅ | ❌ | ❌ | ❌ |
| (no word) | ✅ | ✅ | ❌ | ❌ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ |

### Non-access modifiers

| Word | Meaning |
|---|---|
| `static` | belongs to the class |
| `final` | variable: no reassign. method: no override. class: no child |
| `abstract` | not complete, child must finish it |
| `synchronized` | one thread at a time |
| `volatile` | threads always see the latest value |
| `transient` | skip this field when saving the object |

### Encapsulation
Keep data `private`. Give safe access through methods.
```java
class Account {
  private double balance;

  public double getBalance() { return balance; }

  public void deposit(double amt) {
    if (amt <= 0) throw new IllegalArgumentException("Amount must be positive");
    balance += amt;
  }
}

public class Main {
  public static void main(String[] args) {
    Account acc = new Account();
    acc.deposit(500);
    System.out.println(acc.getBalance());  // 500.0
  }
}
```
💡 Do not add a setter for every field. Add one only if outside code really needs to change it.

### Packages
A package is a folder of related classes.
```java
import java.util.ArrayList;   // one class
import java.util.*;           // all classes in this package (not sub-packages)
```
Your own package: put `package com.myapp;` as the first line, inside folder `com/myapp/`.
`java.lang` (String, Math, System) is imported automatically.

---

## 10. OOP: Inheritance, Polymorphism, Abstraction

### Inheritance, `super`, override
```java
class Animal {
  protected String name;
  Animal(String name) { this.name = name; }
  void sound() { System.out.println("..."); }
}

class Dog extends Animal {
  Dog(String name) {
    super(name);               // parent constructor, must be first
  }

  @Override
  void sound() {
    super.sound();             // parent's version
    System.out.println(name + " says Woof");
  }

  void fetch() { System.out.println("fetching"); }
}

public class Main {
  public static void main(String[] args) {
    Animal a = new Dog("Rex");   // parent type, child object
    a.sound();                   // Dog version runs (polymorphism)
    // a.fetch();                // ERROR: Animal type has no fetch
    if (a instanceof Dog d) {    // ➕ check and cast together (Java 16+)
      d.fetch();
    }
  }
}
```

🧠 **REMEMBER**
- A class can `extend` only **one** class.
- Constructors are not inherited.
- `private` members are not directly visible in the child.
- Variable **type** decides what you *can call*. Real **object** decides which version *runs*.

| Overloading | Overriding |
|---|---|
| same class (or child) | parent and child |
| different parameters | same parameters |
| chosen at compile time | chosen at run time |

💡 **TIP:** Always write `@Override`. The compiler then catches spelling mistakes.

⚠️ **TRAP:** `static` methods and fields are **not** polymorphic. They follow the variable type.

### Abstract class
```java
abstract class Shape {
  abstract double area();                 // no body

  void describe() {                       // normal method allowed
    System.out.println("Area = " + area());
  }
}

class Square extends Shape {
  double side = 3;
  @Override
  double area() { return side * side; }
}

public class Main {
  public static void main(String[] args) {
    // new Shape();   // ERROR
    new Square().describe();   // Area = 9.0
  }
}
```

### Interface
A contract: "a class that signs this must have these methods".
```java
interface Flyer {
  int MAX = 100;                     // public static final
  void fly();                        // public abstract
  default void land() {              // ➕ has a body
    System.out.println("landing");
  }
}

interface Swimmer { void swim(); }

class Duck implements Flyer, Swimmer {   // many interfaces OK
  public void fly()  { System.out.println("flap"); }
  public void swim() { System.out.println("splash"); }
}

public class Main {
  public static void main(String[] args) {
    Duck d = new Duck();
    d.fly(); d.swim(); d.land();
  }
}
```
⚠️ **TRAP:** Implementing methods must be written `public`.

| | Abstract class | Interface |
|---|---|---|
| How many can you use | one | many |
| Fields | any | constants only |
| Constructor | yes | no |
| Use for | shared code and state | shared ability |

### ➕ EXTRA: `equals` and `hashCode`
```java
import java.util.*;

public class Main {
  static class Point {
    final int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }

    @Override public boolean equals(Object o) {
      return o instanceof Point p && p.x == x && p.y == y;
    }
    @Override public int hashCode() { return Objects.hash(x, y); }
  }

  public static void main(String[] args) {
    Set<Point> set = new HashSet<>();
    set.add(new Point(1, 2));
    System.out.println(set.contains(new Point(1, 2)));  // true
  }
}
```
⚠️ **TRAP:** Override `equals` but not `hashCode` → `HashSet` and `HashMap` behave wrongly.

---

## 11. Inner Classes, Enums, Records

### Inner and anonymous classes
```java
interface Greeter { void greet(); }

class Outer {
  int x = 10;

  class Inner {                       // needs an Outer object
    int get() { return x; }
  }

  static class Nested {               // does not need one
    int get() { return 5; }
  }
}

public class Main {
  public static void main(String[] args) {
    Outer o = new Outer();
    Outer.Inner in = o.new Inner();
    Outer.Nested n = new Outer.Nested();
    System.out.println(in.get() + n.get());   // 15

    Greeter g = new Greeter() {       // anonymous: class with no name
      public void greet() { System.out.println("Hello"); }
    };
    g.greet();
  }
}
```

### Enum (fixed list of constants)
```java
enum Level {
  LOW(1), MEDIUM(5), HIGH(10);

  private final int score;
  Level(int score) { this.score = score; }   // always private
  int getScore() { return score; }
}

public class Main {
  public static void main(String[] args) {
    Level l = Level.valueOf("HIGH");         // case must match
    System.out.println(l + " " + l.getScore() + " " + l.ordinal()); // HIGH 10 2

    for (Level v : Level.values()) System.out.println(v.name());

    switch (l) {
      case HIGH -> System.out.println("Be careful");
      default -> System.out.println("Fine");
    }
  }
}
```
💡 Compare enums with `==`. Do not save `ordinal()` to a database, it changes if you reorder.

### ➕ EXTRA: Record (Java 16+)
A short class for data only. You get constructor, getters, `equals`, `hashCode`, `toString`.
```java
record Student(String name, int marks) {}

public class Main {
  public static void main(String[] args) {
    Student s = new Student("Asha", 91);
    System.out.println(s.name() + " " + s.marks());  // not getName()
    System.out.println(s);   // Student[name=Asha, marks=91]
  }
}
```

---

## 12. User Input and Date

### Scanner
```java
import java.util.Scanner;

public class Main {
  public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);

    System.out.print("Age: ");
    int age = sc.nextInt();
    sc.nextLine();                    // eat the leftover Enter

    System.out.print("Name: ");
    String name = sc.nextLine();

    System.out.println(name + " is " + age);
  }
}
```

| Method | Reads |
|---|---|
| `nextLine()` | whole line |
| `next()` | one word |
| `nextInt()`, `nextLong()` | whole number |
| `nextDouble()` | decimal |
| `nextBoolean()` | true / false |
| `hasNextInt()` | checks before reading |

⚠️ **TRAP (very common):** `nextInt()` leaves the Enter key behind. The next `nextLine()` reads an empty line. Add one extra `nextLine()`.

⚠️ **TRAP:** Typing text for `nextInt()` throws `InputMismatchException`.

⚠️ **TRAP:** There is no `nextChar()`. Use `sc.next().charAt(0)`.

### Date and time (`java.time`)
```java
import java.time.*;
import java.time.format.DateTimeFormatter;

public class Main {
  public static void main(String[] args) {
    LocalDate today = LocalDate.now();
    LocalTime time = LocalTime.now();
    LocalDateTime both = LocalDateTime.now();

    LocalDate d = LocalDate.of(2026, 1, 31);
    System.out.println(d.plusMonths(1));        // 2026-02-28
    System.out.println(d.getDayOfWeek());       // SATURDAY
    System.out.println(d.isBefore(today));
    System.out.println(d.format(DateTimeFormatter.ofPattern("dd-MM-yyyy")));
    System.out.println(time.getHour() + " " + both.getYear());
  }
}
```
⚠️ **TRAP:** Date objects cannot change. `d.plusDays(1)` returns a **new** date.
⚠️ **TRAP:** In patterns, `MM` = month, `mm` = minutes. `yyyy` = year, `YYYY` = week-year (bug near New Year!).

---

## 13. Errors and Exceptions

| Kind | When | Example |
|---|---|---|
| Compile error | before running | missing `;`, wrong type |
| Runtime exception | while running | divide by zero |
| Logic error | runs but wrong answer | `<` instead of `<=` |

### Common exceptions

| Exception | Cause |
|---|---|
| `NullPointerException` | used a `null` object |
| `ArrayIndexOutOfBoundsException` | bad array index |
| `StringIndexOutOfBoundsException` | bad string index |
| `ArithmeticException` | int divide by 0 |
| `NumberFormatException` | `parseInt("abc")` |
| `ClassCastException` | wrong cast |
| `ConcurrentModificationException` | changed a list inside for-each |

### try / catch / finally
```java
try {
  int[] a = new int[2];
  a[5] = 1;
} catch (ArrayIndexOutOfBoundsException e) {
  System.out.println("Bad index: " + e.getMessage());
} catch (ArithmeticException | NumberFormatException e) {  // many in one
  System.out.println("Number problem");
} catch (Exception e) {                                    // general one LAST
  System.out.println("Something else");
} finally {
  System.out.println("always runs");
}
```

### throw, throws, custom exception
```java
public class Main {
  static class LowAgeException extends Exception {
    LowAgeException(String msg) { super(msg); }
  }

  static void check(int age) throws LowAgeException {   // warns the caller
    if (age < 18) throw new LowAgeException("Too young: " + age);
  }

  public static void main(String[] args) {
    try {
      check(15);
    } catch (LowAgeException e) {
      System.out.println(e.getMessage());
    }
  }
}
```

🧠 **Checked vs unchecked**
- **Checked** (`IOException`, your `extends Exception`): you **must** catch it or declare `throws`.
- **Unchecked** (`extends RuntimeException`): no force. Usually a coding bug.
- `throw` = throw one now. `throws` = this method may throw.

⚠️ **TRAP:** Empty `catch` block hides bugs.
⚠️ **TRAP:** `return` inside `finally` overrides everything. Never do it.

### try-with-resources
Closes files and streams for you.
```java
import java.io.*;

public class Main {
  public static void main(String[] args) {
    try (BufferedReader r = new BufferedReader(new StringReader("line one"))) {
      System.out.println(r.readLine());
    } catch (IOException e) {
      System.out.println(e.getMessage());
    }
  }
}
```

### Debugging steps
1. Read the **first** error message and the line number.
2. In a stack trace, find the first line that points to **your** file.
3. Print values before the crash line, or use the IDE debugger (breakpoint, step over).
4. Change one thing at a time.
5. Test small and odd inputs: empty, 0, negative, very big, duplicates.

---

## 14. Files and I/O Streams

### File basics: create, write, read, delete
```java
import java.io.*;
import java.util.Scanner;

public class Main {
  public static void main(String[] args) {
    File f = new File("notes_demo.txt");
    try {
      if (f.createNewFile()) System.out.println("created");

      try (FileWriter w = new FileWriter(f)) {          // overwrites
        w.write("first line\n");
      }
      try (FileWriter w = new FileWriter(f, true)) {    // true = append
        w.write("second line\n");
      }

      try (Scanner sc = new Scanner(f)) {
        while (sc.hasNextLine()) System.out.println(sc.nextLine());
      }

      System.out.println(f.getName() + " " + f.length() + " bytes");
      System.out.println("deleted: " + f.delete());
    } catch (IOException e) {
      System.out.println("Error: " + e.getMessage());
    }
  }
}
```
⚠️ **TRAP:** `new File("x.txt")` does **not** create a file. It only holds the path.
⚠️ **TRAP:** `new FileWriter(f)` wipes old content. Use `true` to append.
⚠️ **TRAP:** `delete()` is permanent. No recycle bin.

### Streams

| Class | For |
|---|---|
| `FileInputStream` / `FileOutputStream` | bytes (images, any file) |
| `FileReader` / `FileWriter` | text |
| `BufferedReader` / `BufferedWriter` | fast text, line by line |

```java
import java.io.*;

public class Main {
  public static void main(String[] args) throws IOException {
    try (BufferedWriter w = new BufferedWriter(new FileWriter("buf_demo.txt"))) {
      w.write("alpha");
      w.newLine();
      w.write("beta");
    }

    try (BufferedReader r = new BufferedReader(new FileReader("buf_demo.txt"))) {
      String line;
      while ((line = r.readLine()) != null) System.out.println(line);
    }

    // copy a file byte by byte, in blocks
    try (FileInputStream in = new FileInputStream("buf_demo.txt");
         FileOutputStream out = new FileOutputStream("copy_demo.txt")) {
      byte[] block = new byte[1024];
      int n;
      while ((n = in.read(block)) != -1) out.write(block, 0, n);
    }
  }
}
```

➕ **EXTRA: shortest way** (`java.nio.file`)
```java
import java.nio.file.*;
import java.util.List;

public class Main {
  public static void main(String[] args) throws Exception {
    Path p = Path.of("nio_demo.txt");
    Files.writeString(p, "one\ntwo\n");
    List<String> lines = Files.readAllLines(p);
    System.out.println(lines);      // [one, two]
  }
}
```

---

## 15. Collections

Growable containers from `java.util`.

| Need | Use |
|---|---|
| ordered list, fast read by index | `ArrayList` |
| add/remove at both ends | `ArrayDeque` or `LinkedList` |
| unique items | `HashSet` |
| unique + insert order | `LinkedHashSet` |
| unique + sorted | `TreeSet` |
| key → value | `HashMap` |
| key → value + insert order | `LinkedHashMap` |
| key → value + sorted keys | `TreeMap` |

⚠️ **TRAP:** Collections cannot hold primitives. Use `List<Integer>`, not `List<int>`.

### ArrayList
```java
import java.util.*;

public class Main {
  public static void main(String[] args) {
    List<String> list = new ArrayList<>();
    list.add("b");
    list.add("a");
    list.add(0, "z");              // insert at index
    list.set(0, "c");              // replace
    System.out.println(list.get(0) + " " + list.size());   // c 3
    System.out.println(list.contains("a") + " " + list.indexOf("a"));
    list.remove("c");
    Collections.sort(list);
    System.out.println(list);      // [a, b]

    List<Integer> nums = new ArrayList<>(List.of(10, 20, 30));
    nums.remove(1);                        // removes INDEX 1 (20)
    nums.remove(Integer.valueOf(30));      // removes VALUE 30
    System.out.println(nums);              // [10]
  }
}
```

⚠️ **TRAP:** `List.of(...)` cannot be changed. `Arrays.asList(...)` cannot grow or shrink. Wrap with `new ArrayList<>(...)`.

### LinkedList, Stack, Queue
```java
import java.util.*;

public class Main {
  public static void main(String[] args) {
    LinkedList<Integer> ll = new LinkedList<>();
    ll.add(2); ll.addFirst(1); ll.addLast(3);
    System.out.println(ll.getFirst() + " " + ll.getLast());   // 1 3

    Deque<Integer> stack = new ArrayDeque<>();   // ➕ last in, first out
    stack.push(1); stack.push(2);
    System.out.println(stack.pop());             // 2

    Queue<Integer> queue = new ArrayDeque<>();   // ➕ first in, first out
    queue.offer(1); queue.offer(2);
    System.out.println(queue.poll());            // 1

    PriorityQueue<Integer> pq = new PriorityQueue<>();  // ➕ smallest first
    pq.add(5); pq.add(1); pq.add(3);
    System.out.println(pq.poll());               // 1
  }
}
```
💡 For a stack, prefer `ArrayDeque` over the old `Stack` class.

### Sets
```java
import java.util.*;

public class Main {
  public static void main(String[] args) {
    List<Integer> data = List.of(30, 10, 20, 10);
    System.out.println(new HashSet<>(data).size());     // 3 (order not promised)
    System.out.println(new LinkedHashSet<>(data));      // [30, 10, 20]
    TreeSet<Integer> t = new TreeSet<>(data);
    System.out.println(t);                              // [10, 20, 30]
    System.out.println(t.first() + " " + t.higher(10) + " " + t.floor(25)); // 10 20 20
    System.out.println(t.add(10));                      // false (already there)
  }
}
```

### Maps
```java
import java.util.*;

public class Main {
  public static void main(String[] args) {
    Map<String, Integer> age = new HashMap<>();
    age.put("Asha", 21);
    age.put("Ravi", 25);
    age.put("Asha", 22);                       // same key: replaced

    System.out.println(age.get("Asha"));                  // 22
    System.out.println(age.get("Nobody"));                // null
    System.out.println(age.getOrDefault("Nobody", 0));    // 0
    System.out.println(age.containsKey("Ravi"));          // true

    for (Map.Entry<String, Integer> e : age.entrySet()) {
      System.out.println(e.getKey() + " = " + e.getValue());
    }

    // count letters: a very common pattern
    Map<Character, Integer> freq = new TreeMap<>();
    for (char c : "banana".toCharArray()) freq.merge(c, 1, Integer::sum);
    System.out.println(freq);                  // {a=3, b=1, n=2}
  }
}
```
⚠️ **TRAP:** `int x = age.get("Nobody");` throws `NullPointerException`.
🧠 `keySet()` = keys, `values()` = values, `entrySet()` = both.

### Iterator
```java
import java.util.*;

public class Main {
  public static void main(String[] args) {
    List<Integer> a = new ArrayList<>(List.of(1, 2, 3, 4));

    Iterator<Integer> it = a.iterator();
    while (it.hasNext()) {
      if (it.next() % 2 == 0) it.remove();    // safe remove
    }
    System.out.println(a);                    // [1, 3]

    a.removeIf(n -> n == 3);                  // ➕ shortest way
    System.out.println(a);                    // [1]
  }
}
```
⚠️ **TRAP:** Do not add or remove items inside a for-each loop over the same collection.

### Sorting and algorithms
```java
import java.util.*;

public class Main {
  record P(String name, int age) {}

  public static void main(String[] args) {
    List<Integer> n = new ArrayList<>(List.of(3, 1, 2));
    Collections.sort(n);                               // [1, 2, 3]
    System.out.println(Collections.binarySearch(n, 3)); // 2
    Collections.reverse(n);                            // [3, 2, 1]
    System.out.println(n + " " + Collections.max(n) + " " + Collections.min(n));
    Collections.shuffle(n);
    n.sort(Comparator.reverseOrder());
    System.out.println(n);                             // [3, 2, 1]

    List<P> people = new ArrayList<>(List.of(new P("Zed", 20), new P("Amy", 25), new P("Bob", 20)));
    people.sort(Comparator.comparingInt(P::age).thenComparing(P::name));
    System.out.println(people);                        // Bob, Zed, Amy
  }
}
```

| `Comparable` | `Comparator` |
|---|---|
| inside the class | separate |
| `compareTo(other)` | `compare(a, b)` |
| one natural order | many orders |

⚠️ **TRAP:** Do not write `(a, b) -> a - b` for big numbers. It can overflow. Use `Integer.compare(a, b)`.

---

## 16. Advanced Java

### Wrapper classes
`int → Integer`, `char → Character`, `double → Double`, `boolean → Boolean` (and so on).

```java
Integer boxed = 5;           // autoboxing
int plain = boxed;           // unboxing
System.out.println(Integer.toString(plain).length());

Integer a = 127, b = 127, c = 128, d = 128;
System.out.println(a == b);        // true  (cached)
System.out.println(c == d);        // false (different objects)
System.out.println(c.equals(d));   // true

System.out.println(Character.isDigit('7'));       // true
System.out.println(Character.isLetter('x'));      // true
System.out.println(Character.toUpperCase('x'));   // X
```
⚠️ **TRAP:** Compare wrappers with `equals`, not `==`. Unboxing a `null` wrapper crashes.

### Generics
Write once, use with many types. Errors are caught at compile time.
```java
public class Main {
  static class Box<T> {
    private T value;
    void set(T v) { value = v; }
    T get() { return value; }
  }

  static <T> void printAll(T[] arr) {
    for (T x : arr) System.out.println(x);
  }

  static <T extends Number> double sum(T a, T b) {   // bounded type
    return a.doubleValue() + b.doubleValue();
  }

  public static void main(String[] args) {
    Box<String> box = new Box<>();
    box.set("hi");
    System.out.println(box.get());
    printAll(new Integer[]{1, 2});
    System.out.println(sum(2, 3));     // 5.0
  }
}
```

### Annotations
Extra labels for the compiler and tools.

| Annotation | Meaning |
|---|---|
| `@Override` | this replaces a parent method |
| `@Deprecated` | old, do not use |
| `@SuppressWarnings` | hide warnings |
| `@FunctionalInterface` | exactly one abstract method |

### RegEx (text patterns)
```java
import java.util.regex.*;

public class Main {
  public static void main(String[] args) {
    Pattern p = Pattern.compile("java", Pattern.CASE_INSENSITIVE);
    Matcher m = p.matcher("I love Java");
    System.out.println(m.find());                        // true

    System.out.println("98765".matches("\\d{5}"));       // true
    System.out.println("a1b22".replaceAll("\\d+", "#")); // a#b#
    System.out.println("a  b   c".split("\\s+").length); // 3

    Matcher g = Pattern.compile("(\\d+)-(\\d+)").matcher("10-20");
    if (g.matches()) System.out.println(g.group(1) + " to " + g.group(2));
  }
}
```

| Symbol | Means |
|---|---|
| `\d` `\w` `\s` | digit, word char, space |
| `.` | any char |
| `+` `*` `?` | 1 or more, 0 or more, 0 or 1 |
| `[abc]` `[^abc]` | one of these, not these |
| `^` `$` | start, end |
| `{n,m}` | n to m times |

⚠️ **TRAP:** In Java strings write `\\d`, not `\d`. `split(".")` splits on *any* char; use `split("\\.")`.

### Threads
```java
public class Main {
  static int count = 0;

  static synchronized void add() { count++; }

  public static void main(String[] args) throws InterruptedException {
    Runnable job = () -> {
      for (int i = 0; i < 1000; i++) add();
    };
    Thread t1 = new Thread(job);
    Thread t2 = new Thread(job);
    t1.start(); t2.start();
    t1.join();  t2.join();           // wait for both
    System.out.println(count);       // 2000
  }
}
```
Two ways to make a thread: `extends Thread`, or (better) pass a `Runnable`.

⚠️ **TRAP:** `run()` runs on the **same** thread. `start()` makes a new thread.
⚠️ **TRAP:** Without `synchronized`, `count++` from two threads can lose updates (race condition).
➕ In real apps use `ExecutorService` instead of making threads by hand.

### Lambda
Short function: `(parameters) -> result`. Works where an interface has **one** abstract method.
```java
import java.util.function.*;
import java.util.List;

public class Main {
  interface MathOp { int run(int a, int b); }

  public static void main(String[] args) {
    MathOp add = (a, b) -> a + b;
    System.out.println(add.run(2, 3));                 // 5

    Function<Integer, Integer> square = x -> x * x;
    Predicate<Integer> isEven = x -> x % 2 == 0;
    Consumer<String> show = s -> System.out.println(s);
    Supplier<String> hi = () -> "hi";

    System.out.println(square.apply(4) + " " + isEven.test(4));
    show.accept(hi.get());
    List.of("a", "b").forEach(System.out::println);    // method reference
  }
}
```
⚠️ **TRAP:** A lambda can use outer local variables only if they never change.

### ➕ EXTRA: Streams
```java
import java.util.*;
import java.util.stream.*;

public class Main {
  public static void main(String[] args) {
    List<Integer> out = List.of(5, 2, 8, 1).stream()
        .filter(x -> x > 1)
        .map(x -> x * 10)
        .sorted()
        .collect(Collectors.toList());
    System.out.println(out);                                   // [20, 50, 80]
    System.out.println(IntStream.rangeClosed(1, 5).sum());     // 15
  }
}
```
🧠 A stream can be used only **once**. Nothing runs until a final step like `collect` or `sum`.

### Optional
A box that may or may not have a value. Helps avoid `null` crashes.
```java
import java.util.Optional;

public class Main {
  static Optional<String> find(int id) {
    return id == 1 ? Optional.of("Asha") : Optional.empty();
  }

  public static void main(String[] args) {
    System.out.println(find(1).orElse("none"));                 // Asha
    System.out.println(find(2).orElse("none"));                 // none
    System.out.println(find(1).map(String::toUpperCase).get()); // ASHA
    find(1).ifPresent(System.out::println);
    System.out.println(Optional.ofNullable(null).isPresent());  // false
  }
}
```
⚠️ **TRAP:** `get()` on empty throws. `Optional.of(null)` throws; use `ofNullable`.
⚠️ **TRAP:** `orElse(makeIt())` always runs `makeIt()`. `orElseGet(() -> makeIt())` runs it only when empty.

---

## 17. Problem Solving Patterns

**Steps:** read → write inputs and outputs → solve by hand → write steps → code → test edge cases.

```java
public class Main {
  static boolean isPrime(int n) {
    if (n < 2) return false;
    for (int i = 2; i <= n / i; i++)
      if (n % i == 0) return false;
    return true;
  }

  static int reverse(int n) {
    int r = 0;
    while (n != 0) { r = r * 10 + n % 10; n /= 10; }
    return r;
  }

  static int digitSum(int n) {
    int s = 0;
    for (n = Math.abs(n); n > 0; n /= 10) s += n % 10;
    return s;
  }

  static boolean isPalindrome(String s) {
    for (int i = 0, j = s.length() - 1; i < j; i++, j--)
      if (s.charAt(i) != s.charAt(j)) return false;
    return true;
  }

  static int gcd(int a, int b) { return b == 0 ? a : gcd(b, a % b); }

  static int countVowels(String s) {
    int c = 0;
    for (char ch : s.toLowerCase().toCharArray())
      if ("aeiou".indexOf(ch) >= 0) c++;
    return c;
  }

  public static void main(String[] args) {
    System.out.println(isPrime(29));            // true
    System.out.println(reverse(1234));          // 4321
    System.out.println(digitSum(987));          // 24
    System.out.println(isPalindrome("madam"));  // true
    System.out.println(gcd(48, 18));            // 6
    System.out.println(countVowels("Banana"));  // 3

    int a = 1, b = 2;                           // swap
    int t = a; a = b; b = t;
    System.out.println(a + " " + b);            // 2 1
  }
}
```

**Test cases to always try:** empty, one item, all same, negative, zero, very large.

**Mini projects to build (easy → hard):** calculator → number guessing game → student marks manager → bank account system → to-do list saved to a file.

---

## 18. Revision Sheet

### Top traps
1. Use `equals()` for Strings and wrappers.
2. `int / int` cuts the decimal part.
3. `int` overflow is silent.
4. `nextInt()` then `nextLine()` needs an extra `nextLine()`.
5. Arrays: `length`. Strings: `length()`. Collections: `size()`.
6. Strings and dates are immutable. Save the result.
7. `switch` old style needs `break`.
8. Do not remove from a list inside for-each.
9. Override `hashCode` with `equals`.
10. `start()` not `run()` for threads.

### Keywords by group
| Group | Words |
|---|---|
| Types | `byte short int long float double char boolean void var` |
| Flow | `if else switch case default for while do break continue return yield` |
| Class | `class interface enum record extends implements new this super instanceof` |
| Modifiers | `public private protected static final abstract synchronized volatile transient native strictfp` |
| Errors | `try catch finally throw throws assert` |
| Package | `package import` |
| Reserved, unused | `goto const` |

(`var`, `yield`, `record` are special words only in some places. `true`, `false`, `null` are literals.)

### What to learn next
DSA in Java → Git → SQL and JDBC → Maven or Gradle → [Spring Boot](https://www.w3schools.com/java/springboot/index.php).