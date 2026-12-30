# DSA in Java: Complete Notes

Topic order follows the [W3Schools DSA tutorial](https://www.w3schools.com/dsa/index.php). The explanations and Java code are written for these notes. W3Schools shows its examples mainly in Python (the site says Python, C and Java).

> **Legend:** ⚠️ marks a trap that often catches intermediate coders.

## Contents

1. [Overview](#1-overview)
2. [Java prerequisites and syntax](#2-java-prerequisites-and-syntax)
3. [Complexity](#3-time-and-space-complexity)
4. [Arrays](#4-arrays)
5. [Sorting](#5-sorting)
6. [Searching](#6-searching)
7. [Problem-solving patterns](#7-problem-solving-patterns)
8. [Linked lists](#8-linked-lists)
9. [Stacks and queues](#9-stacks-and-queues)
10. [Hash tables, sets, maps](#10-hash-tables-sets-and-maps)
11. [Trees](#11-trees)
12. [Graphs](#12-graphs)
13. [Shortest path](#13-shortest-path)
14. [Minimum spanning tree](#14-minimum-spanning-tree)
15. [Maximum flow](#15-maximum-flow)
16. [Recursion, DP, greedy and reference algorithms](#16-recursion-dp-greedy-and-reference-algorithms)
17. [Choosing a pattern](#17-choosing-a-pattern)
18. [Brute force to optimal](#18-brute-force-to-optimal)
19. [Problem-solving framework](#19-problem-solving-framework)
20. [LeetCode roadmap](#20-leetcode-roadmap)
21. [Master mistake list and debugging](#21-master-mistake-list-and-debugging)
22. [Practice exercises](#22-practice-exercises)
23. [Cheat sheet](#23-cheat-sheet)
24. [Self-assessment](#24-self-assessment)
25. [What to learn next](#25-what-to-learn-next)

**How to run the code:** the snippets are `static` methods and nested classes. Paste them inside one class, add `import java.util.*;`, and call them from `main`.

---

## 1. Overview

A **data structure** is a way to store data. An **algorithm** is a finite list of steps that solves a problem. The right pair turns a slow program into a fast one.

| Need | Structure |
|---|---|
| Access by position | Array, `ArrayList` |
| Add or remove at the ends | `ArrayDeque` |
| "Have I seen this?" | `HashSet` |
| Key to value | `HashMap` |
| Always take the smallest | `PriorityQueue` |
| Sorted order with updates | `TreeMap`, `TreeSet` |
| Relationships and networks | Graph |

First algorithm, Fibonacci. Each number is the sum of the previous two: 0, 1, 1, 2, 3, 5, 8.

```java
static long fibonacci(int n) {              // iterative: O(n) time, O(1) space
    if (n < 2) return n;
    long prev = 0, curr = 1;
    for (int i = 2; i <= n; i++) {
        long next = prev + curr;
        prev = curr;
        curr = next;
    }
    return curr;                            // long overflows after n = 92
}
```

Dry run for `fibonacci(5)`:

| i | prev | curr |
|---|---|---|
| start | 0 | 1 |
| 2 | 1 | 1 |
| 3 | 1 | 2 |
| 4 | 2 | 3 |
| 5 | 3 | 5 |

---

## 2. Java prerequisites and syntax

### 2.1 Types, arrays, strings

```java
int i = 10;                      // about ±2.1 billion
long big = 10_000_000_000L;      // needs the L suffix
double d = 7 / 2;                // 3.0, not 3.5 
double e = 7 / 2.0;              // 3.5 
char c = 'a';
int idx = c - 'a';               // 0..25 for lowercase letters

int[] a = new int[5];            // five zeros
int[] b = {7, 12, 9, 4, 11};     // valid indexes 0..4
int[][] grid = new int[3][4];    // 3 rows, 4 columns
int rows = grid.length, cols = grid[0].length;

String s = "hello";
s.length();                      // method for String
int n = b.length;                // field for arrays, no ()
s.charAt(0);
s.substring(1, 3);               // "el", end is exclusive

StringBuilder sb = new StringBuilder(); //StringBuilder in Java is a class used to create and modify strings without creating new String objects every time.
sb.append('x').append(42).reverse();
```

### 2.2 Collections

```java
List<Integer> list = new ArrayList<>();
list.add(5);  list.get(0);  list.set(0, 9);  list.size();

Deque<Integer> stack = new ArrayDeque<>();
stack.push(1);  stack.peek();  stack.pop();

Deque<Integer> queue = new ArrayDeque<>();
queue.offer(1);  queue.peek();  queue.poll();

Map<String, Integer> map = new HashMap<>();
map.put("a", 1);
map.merge("a", 1, Integer::sum);          // count
map.getOrDefault("z", 0);
map.computeIfAbsent("k", k -> 0);
for (Map.Entry<String, Integer> en : map.entrySet()) { en.getKey(); en.getValue(); }

Set<Integer> set = new HashSet<>();
boolean isNew = set.add(3);               // false if already present

PriorityQueue<Integer> min = new PriorityQueue<>();
PriorityQueue<Integer> max = new PriorityQueue<>(Collections.reverseOrder());

TreeMap<Integer, String> tree = new TreeMap<>();
tree.floorKey(10);  tree.ceilingKey(10);  // may return null

Arrays.sort(b);  Arrays.fill(a, -1);  Arrays.toString(b);
int[] copy = Arrays.copyOf(b, b.length);
Collections.sort(list);
```
****
### 2.3 Input and output

```java
BufferedReader in = new BufferedReader(new InputStreamReader(System.in)); // import java.io.*;
int n = Integer.parseInt(in.readLine().trim());
```

⚠️ With `Scanner`, `nextInt()` leaves the newline behind. The next `nextLine()` then returns an empty string.

### 2.4 Java traps that break correct algorithms

| Trap | What happens | Fix |
|---|---|---|
| `Integer == Integer` | `true` for 127, `false` for 128 (default JVM settings) | `.equals()` or unbox to `int` |
| `s1 == s2` for strings | Compares references | `s1.equals(s2)` |
| `(lo + hi) / 2` | Overflows to a negative number | `lo + (hi - lo) / 2` |
| `int sum` over large values | Silent wraparound | Use `long` |
| `(long) (a * b)` | Overflow happens before the cast | `(long) a * b` |
| `(a, b) -> a - b` | Overflows for extreme values | `Integer.compare(a, b)` |
| `list.remove(1)` | Removes **index** 1 | `list.remove(Integer.valueOf(1))` removes the value |
| `Arrays.asList(intArray)` | List with one element, the array | Loop, or `Arrays.stream(a).boxed().toList()` |
| `a.equals(b)` on arrays | Compares references | `Arrays.equals(a, b)` |
| `int[]` as a `HashSet` or `HashMap` key | Equal contents are not found | Use a `record` or `List<Integer>` |
| `int[] b = a;` | Both names share one array | `a.clone()` |
| `grid.clone()` | Rows are still shared | Clone each row |
| `String +=` in a loop | O(n²) total copying | `StringBuilder` |
| `-7 % 5` | Gives `-2` | `Math.floorMod(-7, 5)` gives `3` |
| `Math.abs(Integer.MIN_VALUE)` | Still negative | Convert to `long` first |
| `1 + 2 << 1` | Gives `6`: `+` runs before `<<` | Add parentheses |
| Removing inside a for-each | `ConcurrentModificationException` in typical cases | `removeIf` or an `Iterator` |

⚠️ Java passes everything by value. For objects, the value is a reference. `head = head.next` inside a method does **not** change the caller's `head`. Return the new head.

---

## 3. Time and space complexity

**Time complexity** describes how the number of steps grows with input size `n`. **Space complexity** describes how extra memory grows. Big-O gives an upper bound and drops constants: `3n + 5` is O(n).

| Class | Example | Why | n that usually fits in about 1 s |
|---|---|---|---|
| O(1) | `a[i]` | One step | any |
| O(log n) | Binary search | Halves each step | any |
| O(n) | One scan | Each item once | ~10^7 to 10^8 |
| O(n log n) | Merge sort | log n levels, n work each | ~10^6 |
| O(n²) | Two nested loops | n × n pairs | ~5,000 |
| O(2^n) | All subsets | Take or skip each item | ~25 |
| O(n!) | All permutations | n, then n-1, ... | ~11 |

The last column is a rough guide, not a guarantee.

```java
for (int i = 0; i < n; i++) { }                 // O(n)
for (int i = 1; i < n; i *= 2) { }              // O(log n)
for (int i = 0; i < n; i++)
    for (int j = i; j < n; j++) { }             // n(n+1)/2 steps: O(n²)
for (int i = 1; i < n; i++)
    for (int j = 0; j < n; j += i) { }          // n/1 + n/2 + ...: O(n log n)
```

⚠️ Traps:
- Nested loops are not always O(n²). In a sliding window each pointer moves at most n times, so it is O(n).
- A single loop is not always O(n). `list.contains`, `indexOf`, `substring`, and `ArrayList.remove(0)` are each O(n).
- The recursion stack counts as space.
- **Best, average, worst** are different inputs. Big-O is not another word for "worst case".
- **Amortized** O(1): `ArrayList.add` sometimes copies the array, but the average cost per add stays constant.

---

## 4. Arrays

An array stores same-type items in one block, at fixed length.

```text
index:   0    1    2    3    4
value: [ 7 ][ 12 ][ 9 ][ 4 ][ 11 ]
```

| Operation | Time | Why |
|---|---|---|
| Read or write by index | O(1) | Address is computed directly |
| Search (unsorted) | O(n) | May check every item |
| Insert or delete in the middle | O(n) | Items must shift |

```java
static int lowest(int[] a) {
    if (a == null || a.length == 0) throw new IllegalArgumentException("empty array");
    int min = a[0];                         // not 0: all values may be positive
    for (int i = 1; i < a.length; i++) min = Math.min(min, a[i]);
    return min;
}
```

Dry run on `[7, 12, 9, 4, 11]`: `min` goes 7, 7, 7, 4, 4. Result is `4`.

⚠️ Traps:
- `i <= a.length` throws `ArrayIndexOutOfBoundsException`. Use `i < a.length`.
- Starting with `int min = 0` gives a wrong answer for all-positive data.
- For-each gives copies of primitives. `for (int x : a) x = 0;` changes nothing.

---

## 5. Sorting

| Algorithm | Best | Average | Worst | Extra space | Stable | Use when |
|---|---|---|---|---|---|---|
| Bubble | O(n) | O(n²) | O(n²) | O(1) | Yes | Learning only |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | No | Writes are costly |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | Yes | Small or nearly sorted |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) average, O(n) worst | No | General in-memory |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes | Guaranteed speed, linked lists |
| Counting | O(n + k) | O(n + k) | O(n + k) | O(k) as written here | The version here rebuilds values | Small integer range `k` |
| Radix (LSD) | O(d(n + 10)) | same | same | O(n + 10) | Yes | Integers with few digits `d` |

**Stable** means equal keys keep their original order.

Every sort below needs this helper:

```java
static void swap(int[] a, int i, int j) {
    int t = a[i];
    a[i] = a[j];
    a[j] = t;
}
```

### 5.1 Bubble sort

Swap neighbours that are out of order. The largest item moves to the end each pass.

```text
[7, 3, 9, 2]
pass 1: [3, 7, 2, 9]
pass 2: [3, 2, 7, 9]
pass 3: [2, 3, 7, 9]
```

```java
static void bubbleSort(int[] a) {
    for (int i = 0; i < a.length - 1; i++) {
        boolean swapped = false;
        for (int j = 0; j < a.length - 1 - i; j++) {   // last i items are final
            if (a[j] > a[j + 1]) { swap(a, j, j + 1); swapped = true; }
        }
        if (!swapped) return;                          // already sorted
    }
}
```

⚠️ The inner limit is `length - 1 - i`. Going to `length` makes `a[j + 1]` out of bounds. Without the `swapped` flag, the best case is not O(n).

### 5.2 Selection sort

Find the smallest item in the unsorted part and swap it to the front.

```text
[7, 3, 9, 2] → [2, 3, 9, 7] → [2, 3, 9, 7] → [2, 3, 7, 9]
```

```java
static void selectionSort(int[] a) {
    for (int i = 0; i < a.length - 1; i++) {
        int min = i;                                   // store the INDEX
        for (int j = i + 1; j < a.length; j++)
            if (a[j] < a[min]) min = j;
        swap(a, i, min);
    }
}
```

⚠️ Saving the minimum **value** instead of its **index** loses the swap position. Long swaps also break stability.

### 5.3 Insertion sort

Take the next item and shift larger items right, like sorting cards in your hand.

```text
[7, 3, 9, 2] → [3, 7, 9, 2] → [3, 7, 9, 2] → [2, 3, 7, 9]
```

```java
static void insertionSort(int[] a) {
    for (int i = 1; i < a.length; i++) {
        int key = a[i];                                // save before shifting
        int j = i - 1;
        while (j >= 0 && a[j] > key) {                 // test j >= 0 first
            a[j + 1] = a[j];
            j--;
        }
        a[j + 1] = key;
    }
}
```

⚠️ `a[j] > key && j >= 0` crashes at `j = -1`. Using `>=` instead of `>` breaks stability.

### 5.4 Quicksort

Pick a **pivot**, put smaller items left and larger items right, then repeat on both sides. W3Schools uses the last element as the pivot and notes that this hits O(n²) on an already sorted array. The code below picks a random pivot to avoid that case.

```text
[11, 9, 12, 7, 3]  pivot 3   → [3, 9, 12, 7, 11]
right part         pivot 11  → [3, 9, 7, 11, 12]
left of 11         pivot 7   → [3, 7, 9, 11, 12]
```

(This trace uses the last element as pivot, so it is easy to follow.)

```java
static void quickSort(int[] a, int low, int high) {
    if (low >= high) return;
    int p = partition(a, low, high);
    quickSort(a, low, p - 1);                          // exclude the pivot
    quickSort(a, p + 1, high);
}

static int partition(int[] a, int low, int high) {
    int r = low + (int) (Math.random() * (high - low + 1));
    swap(a, r, high);                                  // random pivot
    int pivot = a[high];
    int i = low - 1;
    for (int j = low; j < high; j++)
        if (a[j] <= pivot) swap(a, ++i, j);
    swap(a, i + 1, high);
    return i + 1;
}
```

⚠️ Traps:
- Recursing on `(low, p)` includes the pivot again and can recurse forever.
- The base case must be `low >= high`. With `==`, an empty range slips through.
- Many **duplicate values** still cause O(n²) with this partition, even with a random pivot. Very large inputs like that can overflow the stack. Use three-way partitioning or `Arrays.sort`.

### 5.5 Counting sort

Count how often each value appears, then write the values back in order.

```text
input [2, 0, 2, 1]  →  count [1, 1, 2]  →  output [0, 1, 2, 2]
```

```java
static void countingSort(int[] a) {                    // non-negative values only
    int max = 0;
    for (int x : a) {
        if (x < 0) throw new IllegalArgumentException("negative value");
        max = Math.max(max, x);
    }
    int[] count = new int[max + 1];                    // +1 so index max exists
    for (int x : a) count[x]++;
    int k = 0;
    for (int v = 0; v <= max; v++)
        while (count[v]-- > 0) a[k++] = v;
}
```

⚠️ `new int[max]` is one slot short. Negative values need an offset (`count[x - min]`). A range such as 0 to 10^9 wastes huge memory.

### 5.6 Radix sort

Sort by the ones digit, then tens, then hundreds. Each pass must be **stable**.

```text
[170, 45, 75, 2]
ones:     [170, 2, 45, 75]
tens:     [2, 45, 170, 75]
hundreds: [2, 45, 75, 170]
```

```java
static void radixSort(int[] a) {                       // non-negative values only
    int max = 0;
    for (int x : a) max = Math.max(max, x);
    int[] out = new int[a.length];
    for (long exp = 1; max / exp > 0; exp *= 10) {     // long: exp can pass int range
        int[] count = new int[10];
        for (int x : a) count[(int) (x / exp % 10)]++;
        for (int d = 1; d < 10; d++) count[d] += count[d - 1];
        for (int i = a.length - 1; i >= 0; i--)        // backwards keeps it stable
            out[--count[(int) (a[i] / exp % 10)]] = a[i];
        System.arraycopy(out, 0, a, 0, a.length);
    }
}
```

⚠️ Filling the output from the front destroys earlier digit order. Negative numbers need separate handling.

### 5.7 Merge sort

Split in half, sort each half, then merge.

```text
        [38, 27, 43, 3]
      [38, 27]     [43, 3]
     [38] [27]    [43] [3]
      [27, 38]     [3, 43]
        [3, 27, 38, 43]
```

```java
static void mergeSort(int[] a) {
    if (a.length > 1) mergeSort(a, new int[a.length], 0, a.length - 1);
}

static void mergeSort(int[] a, int[] tmp, int lo, int hi) {
    if (lo >= hi) return;
    int mid = lo + (hi - lo) / 2;
    mergeSort(a, tmp, lo, mid);
    mergeSort(a, tmp, mid + 1, hi);
    System.arraycopy(a, lo, tmp, lo, hi - lo + 1);
    int i = lo, j = mid + 1;
    for (int k = lo; k <= hi; k++) {
        if (i > mid) a[k] = tmp[j++];                  // left used up
        else if (j > hi) a[k] = tmp[i++];              // right used up
        else if (tmp[j] < tmp[i]) a[k] = tmp[j++];
        else a[k] = tmp[i++];                          // ties take left: stable
    }
}
```

⚠️ Forgetting the leftover items. Using `mergeSort(a, lo, mid - 1)` drops the middle item. Allocating a new array in every merge is correct but slow.

### 5.8 Built-in sorting

```java
Arrays.sort(a);                                   // int[]: ascending, not stable (irrelevant for primitives)
Arrays.sort(words, Comparator.comparing(String::length).thenComparing(Comparator.naturalOrder()));
Arrays.sort(pairs, (x, y) -> Integer.compare(x[0], y[0]));
```

⚠️ `int[]` cannot take a comparator. For descending order, sort ascending and reverse, or use `Integer[]`.

---

## 6. Searching

| | Linear | Binary |
|---|---|---|
| Needs sorted data | No | Yes |
| Time | O(n) | O(log n) |

```java
static int linearSearch(int[] a, int target) {
    for (int i = 0; i < a.length; i++)
        if (a[i] == target) return i;
    return -1;                                         // only after the loop
}

static int binarySearch(int[] a, int target) {         // a must be sorted
    int lo = 0, hi = a.length - 1;
    while (lo <= hi) {                                 // <= checks the last item
        int mid = lo + (hi - lo) / 2;                  // no overflow
        if (a[mid] == target) return mid;
        if (a[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}

static int lowerBound(int[] a, int target) {           // first index with a[i] >= target
    int lo = 0, hi = a.length;                         // hi is exclusive
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] < target) lo = mid + 1;
        else hi = mid;
    }
    return lo;
}
```

Dry run, find 11 in `[2, 3, 7, 9, 11, 15]`:

| lo | hi | mid | a[mid] | action |
|---|---|---|---|---|
| 0 | 5 | 2 | 7 | go right |
| 3 | 5 | 4 | 11 | found |

| Style | `hi` starts | loop | move left with |
|---|---|---|---|
| Exact match | `length - 1` | `lo <= hi` | `hi = mid - 1` |
| First `>= x` | `length` | `lo < hi` | `hi = mid` |

⚠️ Traps:
- Mixing the two styles causes infinite loops or skipped items.
- `lo = mid` with a rounded-down `mid` can loop forever.
- `Arrays.binarySearch` returns `-(insertionPoint) - 1` when missing, not always `-1`. With duplicates it may return any match.
- **Binary search on the answer:** if "can we do it with x?" switches once from no to yes, search over `x`.

---

## 7. Problem-solving patterns

| Pattern | Clue | Time | Do not use when |
|---|---|---|---|
| Two pointers | Sorted array, pair or palindrome | O(n) | Data is unsorted and indexes matter |
| Sliding window | Contiguous subarray or substring | O(n) | Negatives break the shrink rule for sum targets |
| Prefix sum + map | Count subarrays with sum k | O(n) average | Only one range query is needed |
| Kadane | Largest subarray sum | O(n) | Items need not be contiguous |
| HashMap lookup | "Find partner", frequency | O(n) average | You need sorted order |

```java
static int[] pairSumSorted(int[] a, int target) {      // two pointers
    int l = 0, r = a.length - 1;
    while (l < r) {
        long sum = (long) a[l] + a[r];
        if (sum == target) return new int[]{l, r};
        if (sum < target) l++; else r--;
    }
    return new int[0];
}

static int maxWindowSum(int[] a, int k) {              // fixed sliding window
    if (k <= 0 || k > a.length) throw new IllegalArgumentException("bad k");
    int sum = 0;
    for (int i = 0; i < k; i++) sum += a[i];
    int best = sum;
    for (int i = k; i < a.length; i++) {
        sum += a[i] - a[i - k];
        best = Math.max(best, sum);
    }
    return best;
}

static int subarraysWithSum(int[] a, int k) {          // prefix sum + HashMap
    Map<Integer, Integer> seen = new HashMap<>();
    seen.put(0, 1);                                    // the empty prefix
    int prefix = 0, count = 0;
    for (int x : a) {
        prefix += x;
        count += seen.getOrDefault(prefix - k, 0);     // look up BEFORE adding
        seen.merge(prefix, 1, Integer::sum);
    }
    return count;
}

static int maxSubArray(int[] a) {                      // Kadane, non-empty input
    int current = a[0], best = a[0];
    for (int i = 1; i < a.length; i++) {
        current = Math.max(a[i], current + a[i]);
        best = Math.max(best, current);
    }
    return best;
}

static int[] twoSum(int[] a, int target) {
    Map<Integer, Integer> index = new HashMap<>();
    for (int i = 0; i < a.length; i++) {
        Integer j = index.get(target - a[i]);
        if (j != null) return new int[]{j, i};
        index.put(a[i], i);                            // add after checking
    }
    return new int[0];
}
```

Short dry runs:

- `pairSumSorted([1,2,4,7], 9)`: 1+7=8 (move left), 2+7=9 (answer `[1, 3]`).
- `maxWindowSum([2,1,5,1,3,2], 3)`: windows 8, 7, 9, 6. Answer `9`.
- `maxSubArray([-2,3,-1,4])`: current goes -2, 3, 2, 6. Answer `6`.

⚠️ Traps:
- Kadane starting at `best = 0` is wrong for all-negative arrays.
- Prefix sum without `seen.put(0, 1)` misses subarrays that start at index 0.
- In Two Sum, adding before checking can pair an element with itself.

---

## 8. Linked lists

Each **node** holds a value and a reference to the next node. Nodes can be anywhere in memory.

```text
head → [3|•] → [7|•] → [2|null]
```

| Type | Shape |
|---|---|
| Singly | `next` only |
| Doubly | `prev` and `next` |
| Circular | Last node points back to the first |

| Operation | Array | Linked list |
|---|---|---|
| Access index i | O(1) | O(n) |
| Insert at front | O(n) | O(1) |
| Insert after a known node | O(n) | O(1) |

A **dummy node** in front of the head removes special cases.

```java
static class ListNode {
    int val;
    ListNode next;
    ListNode(int val) { this.val = val; }
}

static ListNode insertAt(ListNode head, int pos, int val) {   // pos is 0-based
    if (pos < 0) throw new IndexOutOfBoundsException();
    ListNode dummy = new ListNode(0);
    dummy.next = head;
    ListNode prev = dummy;
    for (int i = 0; i < pos; i++) {
        prev = prev.next;
        if (prev == null) throw new IndexOutOfBoundsException();
    }
    ListNode node = new ListNode(val);
    node.next = prev.next;                             // 1. new node points forward
    prev.next = node;                                  // 2. then relink previous
    return dummy.next;
}

static ListNode delete(ListNode head, int val) {       // first match
    ListNode dummy = new ListNode(0);
    dummy.next = head;
    for (ListNode p = dummy; p.next != null; p = p.next) {
        if (p.next.val == val) { p.next = p.next.next; break; }
    }
    return dummy.next;                                 // head may have changed
}

static ListNode reverse(ListNode head) {
    ListNode prev = null;
    while (head != null) {
        ListNode next = head.next;                     // save
        head.next = prev;                              // flip
        prev = head;                                   // advance
        head = next;
    }
    return prev;
}

static ListNode middle(ListNode head) {                // second middle if even
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    return slow;
}

static boolean hasCycle(ListNode head) {               // Floyd
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;                 // compare after moving
    }
    return false;
}

static ListNode merge(ListNode a, ListNode b) {        // two sorted lists
    ListNode dummy = new ListNode(0), tail = dummy;
    while (a != null && b != null) {
        if (a.val <= b.val) { tail.next = a; a = a.next; }
        else { tail.next = b; b = b.next; }
        tail = tail.next;
    }
    tail.next = (a != null) ? a : b;                   // attach leftovers
    return dummy.next;
}
```

Reverse `1 → 2 → 3`:

| step | prev | head |
|---|---|---|
| start | null | 1 |
| 1 | 1 | 2 |
| 2 | 2→1 | 3 |
| 3 | 3→2→1 | null |

⚠️ Traps:
- Overwriting `head.next` before saving it loses the rest of the list.
- Write `fast != null && fast.next != null` in that order.
- Comparing `val` instead of node references in cycle detection fails on duplicates.
- Forgetting to return the new head.
- Java's `LinkedList.get(i)` is O(n). A loop using it is O(n²).
- A circular list needs a stop condition other than `null`.

---

## 9. Stacks and queues

**Stack:** last in, first out (LIFO). **Queue:** first in, first out (FIFO).

```text
Stack: push/pop at the top      Queue: in at rear, out at front
```

| Action | Stack | Queue |
|---|---|---|
| Add | `push` | `offer` |
| Remove | `pop` | `poll` |
| Look | `peek` | `peek` |

With `ArrayDeque`, add and remove are amortized O(1).

```java
static class ArrayStack {
    private int[] data = new int[4];
    private int size = 0;

    void push(int x) {
        if (size == data.length) data = Arrays.copyOf(data, size * 2);
        data[size++] = x;                              // write, then increase
    }
    int pop() {
        if (size == 0) throw new RuntimeException("stack empty");
        return data[--size];                           // decrease, then read
    }
    int peek() {
        if (size == 0) throw new RuntimeException("stack empty");
        return data[size - 1];
    }
    boolean isEmpty() { return size == 0; }
    int size() { return size; }
}

static class CircularQueue {
    private final int[] data;
    private int front = 0, size = 0;
    CircularQueue(int capacity) { data = new int[capacity]; }

    boolean enqueue(int x) {
        if (size == data.length) return false;
        data[(front + size) % data.length] = x;
        size++;
        return true;
    }
    int dequeue() {
        if (size == 0) throw new RuntimeException("queue empty");
        int x = data[front];
        front = (front + 1) % data.length;             // wrap around
        size--;
        return x;
    }
}

static boolean validParentheses(String s) {
    Deque<Character> stack = new ArrayDeque<>();
    for (char c : s.toCharArray()) {
        if (c == '(') stack.push(')');
        else if (c == '[') stack.push(']');
        else if (c == '{') stack.push('}');
        else if (stack.isEmpty() || stack.pop() != c) return false;
    }
    return stack.isEmpty();                            // leftovers mean invalid
}

static int[] nextGreater(int[] a) {                    // monotonic stack
    int[] result = new int[a.length];
    Arrays.fill(result, -1);
    Deque<Integer> stack = new ArrayDeque<>();         // holds indexes
    for (int i = 0; i < a.length; i++) {
        while (!stack.isEmpty() && a[i] > a[stack.peek()])
            result[stack.pop()] = a[i];
        stack.push(i);
    }
    return result;
}
```

`nextGreater([2, 1, 3])`: push index 0, push 1, then 3 pops both. Result `[3, 3, -1]`. Each index is pushed and popped at most once, so it is O(n).

⚠️ Traps:
- `pop()` on an empty `ArrayDeque` throws. `poll()` returns `null`.
- `int x = queue.poll();` on an empty queue throws `NullPointerException`.
- `ArrayDeque` rejects `null` elements.
- Prefer `ArrayDeque` to the legacy `Stack` class. `Stack` prints bottom to top, a deque used as a stack prints top first.
- Using `ArrayList.remove(0)` as a queue is O(n) per call.
- A circular queue without a `size` counter cannot tell full from empty by `front == rear` alone.

---

## 10. Hash tables, sets, and maps

A **hash function** turns a key into a bucket index. Two keys in one bucket is a **collision**. **Chaining** keeps a list in each bucket.

```text
0: []
1: ["Bob"] → ["Lisa"]     (collision)
2: ["Ann"]
```

| Structure | Stores | Average | Order |
|---|---|---|---|
| `HashSet` / `HashMap` | keys / key and value | O(1) | None |
| `LinkedHashMap` | key and value | O(1) | Insertion |
| `TreeMap` | key and value | O(log n) | Sorted |

With many collisions, operations slow down. It is not guaranteed O(1).

```java
static class MyHashSet {                               // chaining, fixed size
    private final List<List<String>> buckets = new ArrayList<>();
    MyHashSet(int n) { for (int i = 0; i < n; i++) buckets.add(new ArrayList<>()); }

    private List<String> bucket(String key) {
        return buckets.get(Math.floorMod(key.hashCode(), buckets.size()));
    }
    void add(String key) { if (!contains(key)) bucket(key).add(key); }
    boolean contains(String key) { return bucket(key).contains(key); }
    void remove(String key) { bucket(key).remove(key); }
}

record Point(int x, int y) {}                          // equals + hashCode generated
```

⚠️ Traps:
- `key.hashCode() % n` can be negative. Use `Math.floorMod`.
- If you override `equals`, you must override `hashCode`.
- Changing a key after inserting it makes it unfindable.
- `int x = map.get(k);` throws `NullPointerException` when `k` is missing.
- Do not rely on `HashMap` iteration order.

---

## 11. Trees

A tree is a hierarchy with one **root**, no cycles, and one parent for every other node. A **leaf** has no children. In a **binary** tree each node has at most two.

```text
         8
       /   \
      3     10
     / \      \
    1   6      14
```

### 11.1 Traversals

| Order | Visit | Result for the tree above | Typical use |
|---|---|---|---|
| Pre-order | Node, L, R | 8 3 1 6 10 14 | Copy a tree |
| In-order | L, Node, R | 1 3 6 8 10 14 | Sorted output from a BST |
| Post-order | L, R, Node | 1 6 3 14 10 8 | Delete, compute from children |
| Level-order | Row by row | 8 · 3 10 · 1 6 14 | Shortest depth |

```java
static class TreeNode {
    int val;
    TreeNode left, right;
    TreeNode(int val) { this.val = val; }
}

static void preorder(TreeNode r, List<Integer> out) {   // Node, Left, Right
    if (r == null) return;
    out.add(r.val); preorder(r.left, out); preorder(r.right, out);
}
static void inorder(TreeNode r, List<Integer> out) {    // Left, Node, Right
    if (r == null) return;
    inorder(r.left, out); out.add(r.val); inorder(r.right, out);
}
static void postorder(TreeNode r, List<Integer> out) {  // Left, Right, Node
    if (r == null) return;
    postorder(r.left, out); postorder(r.right, out); out.add(r.val);
}

static List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;                    // ArrayDeque rejects null
    Deque<TreeNode> q = new ArrayDeque<>();
    q.offer(root);
    while (!q.isEmpty()) {
        int n = q.size();                               // freeze the level size
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            TreeNode node = q.poll();
            level.add(node.val);
            if (node.left != null) q.offer(node.left);
            if (node.right != null) q.offer(node.right);
        }
        result.add(level);
    }
    return result;
}

static int height(TreeNode r) {                         // counted in nodes
    return r == null ? 0 : 1 + Math.max(height(r.left), height(r.right));
}
```

All traversals are O(n) time. Recursion uses O(h) stack space, where `h` is the height.

⚠️ Traps: missing the `null` base case; reading `q.size()` inside the loop condition while the queue changes; mixing up height counted in nodes and in edges.

### 11.2 Array representation

For a node at index `i`: left is `2i + 1`, right is `2i + 2`, parent is `(i - 1) / 2`.

```text
index: 0  1  2   3  4  5     6
value: 8  3  10  1  6  null  14
```

Use `Integer[]` so that gaps can be `null`. Check `i < length` and `!= null`. The root has no parent: `(0 - 1) / 2` gives `0` in Java. Sparse trees waste space.

### 11.3 Binary search tree (BST)

Everything in the left subtree is smaller. Everything in the right subtree is larger. This holds at **every** node.

```java
static TreeNode bstSearch(TreeNode r, int key) {
    while (r != null && r.val != key) r = key < r.val ? r.left : r.right;
    return r;
}

static TreeNode bstInsert(TreeNode r, int key) {        // ignores duplicates
    if (r == null) return new TreeNode(key);
    if (key < r.val) r.left = bstInsert(r.left, key);   // must assign the result
    else if (key > r.val) r.right = bstInsert(r.right, key);
    return r;
}

static TreeNode bstDelete(TreeNode r, int key) {
    if (r == null) return null;
    if (key < r.val) r.left = bstDelete(r.left, key);
    else if (key > r.val) r.right = bstDelete(r.right, key);
    else {
        if (r.left == null) return r.right;             // 0 or 1 child
        if (r.right == null) return r.left;
        TreeNode s = r.right;                           // inorder successor
        while (s.left != null) s = s.left;
        r.val = s.val;
        r.right = bstDelete(r.right, s.val);
    }
    return r;
}

static boolean isValidBST(TreeNode r, long min, long max) {
    if (r == null) return true;
    if (r.val <= min || r.val >= max) return false;
    return isValidBST(r.left, min, r.val) && isValidBST(r.right, r.val, max);
}
```

Call validation as `isValidBST(root, Long.MIN_VALUE, Long.MAX_VALUE)`.

| Case when deleting | Action |
|---|---|
| No child | Remove it |
| One child | Child takes its place |
| Two children | Copy the in-order successor, then delete the successor |

Operations are O(h): O(log n) when balanced, O(n) when the tree is a chain.

⚠️ Traps:
- Calling `bstInsert(r.left, key)` without assigning the result loses the node.
- Checking only direct children does not validate a BST.

### 11.4 AVL tree

A BST that keeps `height(left) - height(right)` within -1, 0, 1. This keeps operations O(log n).

| Case | Heavy side | Fix |
|---|---|---|
| LL | left, then left | rotate right |
| RR | right, then right | rotate left |
| LR | left, then right | rotate child left, node right |
| RL | right, then left | rotate child right, node left |

```text
    30            20
   /             /  \
  20     →     10    30
 /
10
```

```java
static class AVL {
    static class Node {
        int val, height = 1;
        Node left, right;
        Node(int val) { this.val = val; }
    }
    static int h(Node n) { return n == null ? 0 : n.height; }
    static void update(Node n) { n.height = 1 + Math.max(h(n.left), h(n.right)); }
    static int balance(Node n) { return h(n.left) - h(n.right); }

    static Node rotateRight(Node y) {
        Node x = y.left;
        y.left = x.right;
        x.right = y;
        update(y);                    // lower node first
        update(x);
        return x;
    }
    static Node rotateLeft(Node x) {
        Node y = x.right;
        x.right = y.left;
        y.left = x;
        update(x);
        update(y);
        return y;
    }
    static Node rebalance(Node n) {
        update(n);
        if (balance(n) > 1) {
            if (balance(n.left) < 0) n.left = rotateLeft(n.left);      // LR
            return rotateRight(n);                                     // LL
        }
        if (balance(n) < -1) {
            if (balance(n.right) > 0) n.right = rotateRight(n.right);  // RL
            return rotateLeft(n);                                      // RR
        }
        return n;
    }
    static Node insert(Node n, int val) {
        if (n == null) return new Node(val);
        if (val < n.val) n.left = insert(n.left, val);
        else if (val > n.val) n.right = insert(n.right, val);
        else return n;
        return rebalance(n);
    }
    static Node delete(Node n, int val) {
        if (n == null) return null;
        if (val < n.val) n.left = delete(n.left, val);
        else if (val > n.val) n.right = delete(n.right, val);
        else {
            if (n.left == null) return n.right;
            if (n.right == null) return n.left;
            Node s = n.right;
            while (s.left != null) s = s.left;
            n.val = s.val;
            n.right = delete(n.right, s.val);
        }
        return rebalance(n);
    }
}
```

⚠️ Update the lower node's height first. Assign the returned root: `root = AVL.insert(root, v);`. After deletion, more than one ancestor may need rotation, so rebalance on the whole way up. In production code use `TreeMap`.

---

## 12. Graphs

A graph has **vertices** joined by **edges**. Edges can be directed or undirected, weighted or unweighted.

```text
0 --- 1
|     |
2     3
```

| Representation | Space | "Is u-v an edge?" | List neighbours |
|---|---|---|---|
| Adjacency matrix | O(V²) | O(1) | O(V) |
| Adjacency list | O(V + E) | O(degree) | O(degree) |

W3Schools explains these topics with an adjacency matrix. The code here uses lists, which suit sparse graphs.

```java
static List<List<Integer>> buildGraph(int n, int[][] edges, boolean directed) {
    List<List<Integer>> g = new ArrayList<>();
    for (int i = 0; i < n; i++) g.add(new ArrayList<>());
    for (int[] e : edges) {
        g.get(e[0]).add(e[1]);
        if (!directed) g.get(e[1]).add(e[0]);
    }
    return g;
}

static void dfs(List<List<Integer>> g, int u, boolean[] seen, List<Integer> order) {
    seen[u] = true;
    order.add(u);
    for (int v : g.get(u))
        if (!seen[v]) dfs(g, v, seen, order);
}

static List<Integer> bfs(List<List<Integer>> g, int start) {
    List<Integer> order = new ArrayList<>();
    boolean[] seen = new boolean[g.size()];
    Deque<Integer> q = new ArrayDeque<>();
    q.offer(start);
    seen[start] = true;                       // mark when ADDING, not removing
    while (!q.isEmpty()) {
        int u = q.poll();
        order.add(u);
        for (int v : g.get(u))
            if (!seen[v]) { seen[v] = true; q.offer(v); }
    }
    return order;
}

// Undirected, simple graph (no parallel edges). Call for every unvisited vertex.
static boolean cycleUndirected(List<List<Integer>> g, int u, int parent, boolean[] seen) {
    seen[u] = true;
    for (int v : g.get(u)) {
        if (!seen[v]) {
            if (cycleUndirected(g, v, u, seen)) return true;
        } else if (v != parent) return true;
    }
    return false;
}

// Directed. state: 0 = new, 1 = on current path, 2 = finished
static boolean cycleDirected(List<List<Integer>> g, int u, int[] state) {
    state[u] = 1;
    for (int v : g.get(u)) {
        if (state[v] == 1) return true;
        if (state[v] == 0 && cycleDirected(g, v, state)) return true;
    }
    state[u] = 2;
    return false;
}
```

DFS goes deep first: `0 1 3 2`. BFS goes level by level: `0 1 2 3`. Both are O(V + E) with lists.

**Cycle detection:** undirected uses "visited neighbour that is not my parent". Directed needs "neighbour is on the current path". Union-Find (section 14) also works for undirected graphs only.

```java
boolean[] seen = new boolean[n];
for (int i = 0; i < n; i++)                    // graph may be disconnected
    if (!seen[i] && cycleUndirected(g, i, -1, seen)) return true;
```

⚠️ Traps:
- Starting only from vertex 0 misses other components.
- Adding both directions for a directed graph creates false cycles.
- Using one `visited` flag for directed cycle detection reports false cycles.
- Marking visited when removing from the BFS queue adds duplicates.
- Very deep recursive DFS can throw `StackOverflowError`.
- BFS finds shortest paths only when every edge costs the same.

---

## 13. Shortest path

| | BFS | Dijkstra | Bellman-Ford |
|---|---|---|---|
| Weights | Equal | Non-negative | Any |
| Time | O(V + E) | O((V + E) log E) as below | O(V × E) |
| Finds negative cycle | No | No | Yes |

**Relaxation:** if `dist[u] + w < dist[v]`, store the smaller value.

```text
0 --4--> 1
0 --1--> 2 --2--> 1      best distance to 1 is 3
```

```java
record Edge(int from, int to, int w) {}
static final long INF = Long.MAX_VALUE;

static long[] dijkstra(int n, List<Edge> edges, int src) {   // directed, weights >= 0
    List<List<Edge>> g = new ArrayList<>();
    for (int i = 0; i < n; i++) g.add(new ArrayList<>());
    for (Edge e : edges) g.get(e.from()).add(e);

    long[] dist = new long[n];
    Arrays.fill(dist, INF);
    dist[src] = 0;
    PriorityQueue<long[]> pq = new PriorityQueue<>((a, b) -> Long.compare(a[0], b[0]));
    pq.offer(new long[]{0, src});                            // {distance, vertex}
    while (!pq.isEmpty()) {
        long[] top = pq.poll();
        int u = (int) top[1];
        if (top[0] > dist[u]) continue;                      // stale entry
        for (Edge e : g.get(u)) {
            long nd = dist[u] + e.w();
            if (nd < dist[e.to()]) {
                dist[e.to()] = nd;
                pq.offer(new long[]{nd, e.to()});
            }
        }
    }
    return dist;
}

// Returns null if a negative cycle is reachable from src.
static long[] bellmanFord(int n, List<Edge> edges, int src) {
    long[] dist = new long[n];
    Arrays.fill(dist, INF);
    dist[src] = 0;
    for (int pass = 1; pass <= n; pass++) {                  // n-1 passes + 1 check
        boolean changed = false;
        for (Edge e : edges) {
            if (dist[e.from()] == INF) continue;             // INF + w overflows
            long nd = dist[e.from()] + e.w();
            if (nd < dist[e.to()]) { dist[e.to()] = nd; changed = true; }
        }
        if (!changed) return dist;
    }
    return null;
}
```

Keep only the parts you need. Vertices that stay at `INF` are unreachable.

⚠️ Traps:
- Dijkstra can give wrong answers with negative edges.
- Without the stale-entry check, work is repeated.
- `INF + w` overflows and looks like a very short path.
- A negative cycle in an undirected graph appears from any single negative edge.
- To print the path, store `prev[v] = u` on each improvement, then walk backwards.

---

## 14. Minimum spanning tree

A **spanning tree** connects all vertices with `V - 1` edges and no cycle. The **minimum** one has the smallest total weight. It applies to connected, undirected, weighted graphs.

| | Prim | Kruskal |
|---|---|---|
| Grows | One tree | A forest that merges |
| Uses | Priority queue | Sort + Union-Find |
| Time | O(E log E) as below | O(E log E) |

**Union-Find** tracks which group each vertex is in. With path compression and union by size, operations are nearly O(1) amortized.

```java
static class DSU {
    int[] parent, size;
    DSU(int n) {
        parent = new int[n];
        size = new int[n];
        for (int i = 0; i < n; i++) { parent[i] = i; size[i] = 1; }
    }
    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);   // path compression
        return parent[x];
    }
    boolean union(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return false;                        // would form a cycle
        if (size[ra] < size[rb]) { int t = ra; ra = rb; rb = t; }
        parent[rb] = ra;                                   // link ROOTS
        size[ra] += size[rb];
        return true;
    }
}
```

```java
static long kruskal(int n, List<Edge> edges) {               // -1 if disconnected
    List<Edge> sorted = new ArrayList<>(edges);
    sorted.sort(Comparator.comparingInt(Edge::w));
    DSU dsu = new DSU(n);
    long total = 0;
    int used = 0;
    for (Edge e : sorted) {
        if (dsu.union(e.from(), e.to())) {
            total += e.w();
            if (++used == n - 1) break;
        }
    }
    return used == n - 1 ? total : -1;
}

static long prim(int n, List<Edge> edges) {                  // -1 if disconnected
    List<List<int[]>> g = new ArrayList<>();
    for (int i = 0; i < n; i++) g.add(new ArrayList<>());
    for (Edge e : edges) {                                   // undirected
        g.get(e.from()).add(new int[]{e.w(), e.to()});
        g.get(e.to()).add(new int[]{e.w(), e.from()});
    }
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));
    pq.offer(new int[]{0, 0});                               // {edge weight, vertex}
    boolean[] in = new boolean[n];
    long total = 0;
    int count = 0;
    while (!pq.isEmpty() && count < n) {
        int[] top = pq.poll();
        if (in[top[1]]) continue;
        in[top[1]] = true;
        total += top[0];                                     // edge weight only
        count++;
        for (int[] next : g.get(top[1]))
            if (!in[next[1]]) pq.offer(next);
    }
    return count == n ? total : -1;
}
```

`Edge` comes from section 13.

⚠️ Traps: `parent[a] = b` instead of linking roots; adding the full path distance in Prim (that is Dijkstra); assuming the graph is connected; thinking an MST gives shortest paths. It does not.

---

## 15. Maximum flow

Send as much as possible from a **source** to a **sink** without exceeding edge capacities. Flow into each middle vertex equals flow out.

- **Residual capacity:** how much more can pass.
- **Augmenting path:** a source-to-sink path with spare residual capacity.
- **Reverse edge:** lets a later path undo earlier flow.

| Method | Finds paths with | Time |
|---|---|---|
| Ford-Fulkerson | Any search, often DFS | O(E × f) for integer capacities, `f` = max flow |
| Edmonds-Karp | BFS | O(V × E²) with lists, O(V³ × E) with the matrix below |

The **max-flow min-cut theorem** says the maximum flow equals the smallest total capacity that separates source from sink.

```java
static int maxFlow(int[][] capacity, int s, int t) {         // Edmonds-Karp, s != t
    int n = capacity.length, flow = 0;
    int[][] res = new int[n][];
    for (int i = 0; i < n; i++) res[i] = capacity[i].clone(); // deep copy rows
    int[] parent = new int[n];
    while (true) {
        Arrays.fill(parent, -1);
        parent[s] = s;
        Deque<Integer> q = new ArrayDeque<>();
        q.offer(s);
        while (!q.isEmpty() && parent[t] == -1) {
            int u = q.poll();
            for (int v = 0; v < n; v++)
                if (parent[v] == -1 && res[u][v] > 0) { parent[v] = u; q.offer(v); }
        }
        if (parent[t] == -1) return flow;                     // no augmenting path
        int push = Integer.MAX_VALUE;
        for (int v = t; v != s; v = parent[v]) push = Math.min(push, res[parent[v]][v]);
        for (int v = t; v != s; v = parent[v]) {
            res[parent[v]][v] -= push;
            res[v][parent[v]] += push;                        // reverse edge: allows undo
        }
        flow += push;
    }
}
```

```text
s → a (3), s → b (2), a → b (1), a → t (2), b → t (3)    max flow = 5
```

⚠️ Traps: no reverse edges; overwriting the caller's capacity matrix; forgetting to add parallel edge capacities (`cap[u][v] += c`); `s == t` loops incorrectly.

---

## 16. Recursion, DP, greedy and reference algorithms

### 16.1 Recursion

A method that calls itself. It needs a **base case** and each call must move toward it.

```text
fib(4)
├── fib(3)
│   ├── fib(2) → fib(1), fib(0)
│   └── fib(1)
└── fib(2) → fib(1), fib(0)      (repeated work)
```

### 16.2 Dynamic programming

Use DP when subproblems **repeat** and the best answer is built from best sub-answers (**optimal substructure**).

1. Define what `dp[x]` means in one sentence.
2. Write the transition.
3. Set base cases.
4. Choose the fill order.
5. Read the answer.

**Memoization** is recursion plus a cache (top-down). **Tabulation** fills a table with loops (bottom-up).

```java
static long fibMemo(int n, Long[] memo) {                    // top-down
    if (n < 2) return n;
    if (memo[n] != null) return memo[n];
    return memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
}

static long fibTab(int n) {                                  // bottom-up
    if (n < 2) return n;
    long[] dp = new long[n + 1];                             // size n+1, not n
    dp[1] = 1;
    for (int i = 2; i <= n; i++) dp[i] = dp[i - 1] + dp[i - 2];
    return dp[n];
}

static int knapsack(int[] wt, int[] value, int capacity) {   // 0/1
    int[] dp = new int[capacity + 1];
    for (int i = 0; i < wt.length; i++)
        for (int c = capacity; c >= wt[i]; c--)              // DOWNWARD: use once
            dp[c] = Math.max(dp[c], value[i] + dp[c - wt[i]]);
    return dp[capacity];
}

static int coinChange(int[] coins, int amount) {             // fewest coins, unlimited
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, amount + 1);                             // safe "infinity"
    dp[0] = 0;
    for (int a = 1; a <= amount; a++)
        for (int c : coins)
            if (c <= a) dp[a] = Math.min(dp[a], dp[a - c] + 1);
    return dp[amount] > amount ? -1 : dp[amount];
}

static int maxMeetings(int[][] intervals) {                  // greedy: earliest END
    int[][] s = intervals.clone();
    Arrays.sort(s, (a, b) -> Integer.compare(a[1], b[1]));   // no a[1]-b[1]
    int count = 0;
    long end = Long.MIN_VALUE;
    for (int[] in : s)
        if (in[0] >= end) { count++; end = in[1]; }
    return count;
}
```

Knapsack with weights `[1,3,4]`, values `[15,20,30]`, capacity 4: the best is items of weight 1 and 3, value 35.

⚠️ Traps:
- An upward capacity loop in 0/1 knapsack reuses an item.
- Using 0 or -1 as "not computed" when it is a valid answer.
- `Integer.MAX_VALUE + 1` wraps to negative.
- A memo key that misses part of the state.

### 16.3 Greedy

Take the best local choice and never go back. It is correct only for some problems, and you need a reason why.

Counterexample: coins `[1, 3, 4]`, amount 6. Greedy takes `4+1+1` (3 coins). DP finds `3+3` (2 coins). Greedy also fails for 0/1 knapsack, while it works for **fractional** knapsack.

`maxMeetings` above is a correct greedy: finishing earliest leaves the most room.

### 16.4 Euclidean algorithm, Huffman coding, travelling salesman

- **Euclid:** `gcd(a, b) = gcd(b, a % b)`. `gcd(48, 18)`: (48,18), (18,12), (12,6), (6,0), answer 6. Time O(log min(a, b)). For LCM use `a / gcd * b` in `long`.
- **Huffman:** frequent characters get shorter codes. Merge the two rarest nodes repeatedly. No code is a prefix of another. O(n + k log k), for text length `n` and `k` distinct characters.
- **Travelling salesman:** shortest tour visiting every city once. Brute force is O(n!). The DP below is O(n² × 2^n), practical only for about 20 cities or fewer. The nearest-neighbour greedy is fast but not optimal.

```java
static int gcd(int a, int b) {                               // Euclid
    while (b != 0) {
        int r = a % b;
        a = b;
        b = r;
    }
    return Math.abs(a);
}

static class HNode {
    final int freq; final char ch; final HNode left, right;
    HNode(int freq, char ch, HNode l, HNode r) { this.freq = freq; this.ch = ch; left = l; right = r; }
}

static Map<Character, String> huffman(String text) {
    Map<Character, Integer> freq = new HashMap<>();
    for (char c : text.toCharArray()) freq.merge(c, 1, Integer::sum);
    PriorityQueue<HNode> pq = new PriorityQueue<>((a, b) -> Integer.compare(a.freq, b.freq));
    freq.forEach((c, f) -> pq.offer(new HNode(f, c, null, null)));
    Map<Character, String> codes = new HashMap<>();
    if (pq.isEmpty()) return codes;
    while (pq.size() > 1) {
        HNode a = pq.poll(), b = pq.poll();                  // two SMALLEST
        pq.offer(new HNode(a.freq + b.freq, '\0', a, b));
    }
    assign(pq.poll(), "", codes);
    return codes;
}

static void assign(HNode n, String code, Map<Character, String> codes) {
    if (n.left == null) {                                    // leaf
        codes.put(n.ch, code.isEmpty() ? "0" : code);        // one-symbol text
        return;
    }
    assign(n.left, code + "0", codes);
    assign(n.right, code + "1", codes);
}

static int tsp(int[][] d) {                // bitmask DP, start and end at city 0
    int n = d.length, big = Integer.MAX_VALUE / 2;
    int[][] dp = new int[1 << n][n];       // dp[visited set][last city]
    for (int[] row : dp) Arrays.fill(row, big);
    dp[1][0] = 0;
    for (int mask = 1; mask < (1 << n); mask++)
        for (int u = 0; u < n; u++) {
            if (dp[mask][u] == big) continue;
            for (int v = 0; v < n; v++) {
                if ((mask & (1 << v)) != 0) continue;       // parentheses required
                int next = mask | (1 << v);
                dp[next][v] = Math.min(dp[next][v], dp[mask][u] + d[u][v]);
            }
        }
    int best = big;
    for (int u = 0; u < n; u++) best = Math.min(best, dp[(1 << n) - 1][u] + d[u][0]);
    return best;
}
```

⚠️ Traps: `mask & (1 << v) != 0` does not compile without parentheses. A one-character text needs a non-empty Huffman code. The `tsp` above assumes small non-negative distances and a complete graph.

---

## 17. Choosing a pattern

```text
Is the data sorted (or can sorting help without losing needed indexes)?
├── yes → binary search or two pointers
└── no
    ├── contiguous range? → sliding window (monotone rule) or prefix sum
    ├── "seen before" or counts? → HashSet or HashMap
    ├── next greater or smaller? → monotonic stack
    ├── top k or repeated minimum? → PriorityQueue
    ├── connections? → BFS, DFS, Union-Find
    └── best or count of ways?
        ├── local choice provably safe → greedy
        └── overlapping subproblems → DP
```

Keywords are clues, not guarantees. Check the constraints first: `n ≤ 20` allows bitmask or backtracking, while `n = 10^5` rules out O(n²).

| Compare | First | Second |
|---|---|---|
| Two pointers vs sliding window | Pointers often move inward | Both move forward, keeping a range |
| HashSet vs HashMap | Presence only | Presence plus data |
| Prefix sum vs window | Works with negatives | Needs a rule for shrinking |
| DFS vs BFS | Paths, cycles, components | Fewest edges |
| Heap vs TreeMap | Fast minimum | Any-key lookup and neighbours |
| In-place vs extra space | Saves memory, changes input | Simpler, keeps input |

---

## 18. Brute force to optimal

### 18.1 Two Sum

Brute force checks every pair, O(n²) time and O(1) space:

```java
for (int i = 0; i < a.length; i++)
    for (int j = i + 1; j < a.length; j++)
        if (a[i] + a[j] == target) return new int[]{i, j};
return new int[0];
```

Bottleneck: searching again for the partner. A map remembers past values: `twoSum` in section 7, O(n) average time, O(n) space.

### 18.2 Maximum subarray

| Approach | Idea | Time |
|---|---|---|
| Brute | Sum every range from scratch | O(n³) |
| Better | Extend a running sum from each start | O(n²) |
| Optimal | Kadane: drop a harmful prefix | O(n) |

```java
int best = Integer.MIN_VALUE;                 // the O(n²) version
for (int i = 0; i < a.length; i++) {
    int sum = 0;
    for (int j = i; j < a.length; j++) {
        sum += a[j];
        best = Math.max(best, sum);
    }
}
```

Insight: a negative running sum can never help what comes next.

---

## 19. Problem-solving framework

1. Read the problem twice.
2. Restate it in one sentence.
3. List inputs, outputs, constraints.
4. Solve a small example by hand.
5. Write the brute-force idea.
6. Find the repeated work.
7. Pick a structure or pattern.
8. Write plain-English steps.
9. Code it.
10. Dry run it.
11. Test empty, one item, duplicates, negatives, maximum size.
12. State time and space.
13. Compare one alternative.
14. Write the reusable insight in one line.

---

## 20. LeetCode roadmap

> These numbers, titles, and difficulties are from memory and were **not checked** against leetcode.com. Search by title if a link fails.

Try each for 20 to 30 minutes before reading a solution.

| # | Problem | Level | Pattern | Hint |
|---|---|---|---|---|
| 1 | [704. Binary Search](https://leetcode.com/problems/binary-search/) | Easy | Binary search | Keep the range inclusive |
| 2 | [283. Move Zeroes](https://leetcode.com/problems/move-zeroes/) | Easy | Two pointers | Track the write position |
| 3 | [217. Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) | Easy | Set | `add` returns boolean |
| 4 | [1. Two Sum](https://leetcode.com/problems/two-sum/) | Easy | Map | Store what you passed |
| 5 | [20. Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) | Easy | Stack | Push the expected closer |
| 6 | [206. Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) | Easy | Pointers | Save `next` |
| 7 | [141. Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) | Easy | Fast and slow | Two speeds |
| 8 | [21. Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) | Easy | Dummy node | Attach leftovers |
| 9 | [104. Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | Easy | DFS | Ask the children |
| 10 | [70. Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) | Easy | DP | Last step was 1 or 2 |
| 11 | [53. Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) | Medium | Kadane | Restart or extend |
| 12 | [560. Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) | Medium | Prefix + map | Count old prefixes |
| 13 | [739. Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) | Medium | Monotonic stack | Store indexes |
| 14 | [102. Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) | Medium | BFS | Freeze level size |
| 15 | [98. Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) | Medium | Bounds | Pass min and max down |
| 16 | [200. Number of Islands](https://leetcode.com/problems/number-of-islands/) | Medium | Grid DFS | Mark visited land |
| 17 | [207. Course Schedule](https://leetcode.com/problems/course-schedule/) | Medium | Directed cycle | Three states |
| 18 | [684. Redundant Connection](https://leetcode.com/problems/redundant-connection/) | Medium | Union-Find | Union fails |
| 19 | [743. Network Delay Time](https://leetcode.com/problems/network-delay-time/) | Medium | Dijkstra | Largest distance |
| 20 | [1584. Min Cost to Connect All Points](https://leetcode.com/problems/min-cost-to-connect-all-points/) | Medium | MST | Dense graph |
| 21 | [322. Coin Change](https://leetcode.com/problems/coin-change/) | Medium | DP | Fewest for each amount |
| 22 | [435. Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/) | Medium | Greedy | Sort by end |
| 23 | [42. Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) | Hard | Two pointers | Lower side decides |
| 24 | [23. Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) | Hard | Heap | One head per list |
| 25 | [124. Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/) | Hard | Tree DP | Return one branch only |

---

## 21. Master mistake list and debugging

| Symptom | Likely cause |
|---|---|
| `ArrayIndexOutOfBoundsException` | `<=` instead of `<`, or `i + 1` at the end |
| `NullPointerException` | Missing node check, unboxing a missing map value |
| `StackOverflowError` | No base case, no progress, or very deep recursion |
| Infinite loop | Pointer not advanced, wrong binary search update |
| Negative result from positive data | Integer overflow |
| Fails only on large values | `Integer ==`, overflow |
| Time limit exceeded | Hidden O(n) call inside a loop |
| Wrong on second test case | `static` state not reset |
| All answers in a list look the same | Added the same list object |

```java
result.add(path);                    // wrong: path keeps changing
result.add(new ArrayList<>(path));   // correct: store a copy
```

Backtracking template (choose, explore, undo):

```java
void subsets(int[] a, int start, List<Integer> path, List<List<Integer>> out) {
    out.add(new ArrayList<>(path));
    for (int i = start; i < a.length; i++) {
        path.add(a[i]);
        subsets(a, i + 1, path, out);
        path.remove(path.size() - 1);
    }
}
```

**Debugging steps:** shrink the failing input; print the loop variables; check the loop invariant; compare with a brute-force version on random inputs.

---

## 22. Practice exercises

These are original practice tasks, not LeetCode problems.

**1. Second smallest distinct value.** `[4,1,1,3]` gives `3`. Learn: one-pass state. Hint: keep two variables.
<details><summary>Solution idea</summary>If x is below first: second = first, first = x. Else if x is above first and below second: second = x. Define what to return when no second value exists.</details>

**2. Rotate an array right by k, in place.** `[1,2,3,4,5]`, k=2 gives `[4,5,1,2,3]`. Hint: reversals. Handle `k > n` and empty input.
<details><summary>Solution idea</summary>k %= n. Reverse all, reverse the first k, reverse the rest.</details>

**3. Remove the n-th node from the end.** `1→2→3→4`, n=2 gives `1→2→4`. Hint: two pointers with a gap, plus a dummy.
<details><summary>Solution idea</summary>Move fast n steps from the dummy, move both until fast is last, then skip slow.next.</details>

**4. Queue from two stacks.** Hint: move items only when the out-stack is empty.
<details><summary>Solution idea</summary>Push to `in`. To pop, refill `out` from `in` only if `out` is empty. Amortized O(1).</details>

**5. First non-repeating character.** `"swiss"` gives `'w'`. Hint: count, then scan again.
<details><summary>Solution idea</summary>Use int[26] for lowercase input, or a map.</details>

**6. k-th smallest in a BST.** Hint: in-order is sorted.
<details><summary>Solution idea</summary>Iterative in-order with a stack, stop at the k-th pop.</details>

**7. Count connected components.** Hint: count DFS starts, or count successful unions.
<details><summary>Solution idea</summary>Answer = V minus the number of unions that return true.</details>

---

## 23. Cheat sheet

```java
int mid = lo + (hi - lo) / 2;
int[][] dirs = {{1,0},{-1,0},{0,1},{0,-1}};
boolean inside = r >= 0 && r < R && c >= 0 && c < C;
freq[ch - 'a']++;
map.merge(key, 1, Integer::sum);
map.computeIfAbsent(key, k -> new ArrayList<>()).add(v);
PriorityQueue<int[]> pq = new PriorityQueue<>((x, y) -> Integer.compare(x[0], y[0]));
boolean odd = (x & 1) != 0;          // works for negatives too
boolean bit = (mask & (1 << i)) != 0;
final int MOD = 1_000_000_007;
long prod = (long) a * b % MOD;
```

| Structure | Access | Search | Insert | Delete |
|---|---|---|---|---|
| Array | O(1) | O(n) | O(n) | O(n) |
| Linked list | O(n) | O(n) | O(1)* | O(1)* |
| Stack / queue (ends) | O(1) | O(n) | O(1) | O(1) |
| Hash table (average) | n/a | O(1) | O(1) | O(1) |
| Balanced BST | O(log n) | O(log n) | O(log n) | O(log n) |
| Heap | O(1) min | O(n) | O(log n) | O(log n) min |

\* When you already hold the needed node or the previous node.

**Edge cases:** empty, `null`, one item, all equal, sorted, reverse sorted, negatives, `Integer.MIN_VALUE` and `MAX_VALUE`, disconnected graph, self-loop, `k = 0`, `k > n`.

⚠️ `PriorityQueue` printing or iteration is **not** sorted. Only `peek` and `poll` give the order.

---

## 24. Self-assessment

1. Why is binary search O(log n)?
2. What does `c == d` print for two `Integer` values of 128?
3. Trace `maxSubArray([-3,-1,-2])`.
4. Why does 0/1 knapsack loop capacity downward?
5. Which traversal of a BST is sorted?
6. Can Dijkstra handle negative edges?
7. You need the count of subarrays with sum k, with negatives. Which pattern?
8. What is the worst case of quicksort, and when?
9. Why mark BFS nodes visited on insert?
10. Write `lowerBound` from memory.

<details><summary>Answers</summary>

1. The range halves each step.
2. `false` with default JVM settings.
3. `-1`. Current goes -3, -1, -2 and best stays -1.
4. So each item is used at most once.
5. In-order.
6. No, not reliably. Use Bellman-Ford.
7. Prefix sum with a HashMap.
8. O(n²), when partitions are very uneven.
9. To avoid adding the same node twice.
10. See section 6.
</details>

---

## 25. What to learn next

1. **Heaps** in depth (top-k, running median). The W3Schools menu has no separate heap page.
2. **Backtracking** and **bit manipulation**.
3. **Tries** for prefix problems.
4. **Topological sort** for dependency order.
5. **Segment tree** and **Fenwick tree** for range queries with updates.
6. **String algorithms** such as KMP.
