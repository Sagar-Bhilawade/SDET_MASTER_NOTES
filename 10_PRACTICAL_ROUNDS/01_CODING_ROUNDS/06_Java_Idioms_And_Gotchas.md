# Java Idioms & Gotchas — Drill Sheet

Cover everything under each "Question", answer it aloud, then check the answer and the broken -> fixed pair. Finish with the idioms table until you can type each line without looking. All "You see" lines are hand-traced, not run.

## Gotchas

### 1. `==` on strings

**Question:** What does `new String("hi") == new String("hi")` give, and what does `"hi" == "hi"` give?

**Answer:** The first is `false` (two objects, `==` compares references). The second is `true` only because literals share one pooled object. Use `.equals()` for value; put the literal first to be null-safe.

```java
// broken
String a = new String("hi"), b = new String("hi");
boolean same = (a == b);

// fixed
boolean same = a.equals(b);          // or Objects.equals(a, b) when a may be null
```
**Does:** compares references (broken) vs contents (fixed). **You see:** broken gives `false`; fixed gives `true`.

**What they check:** reference vs value equality, and that you do not rely on the string pool.

### 2. The `Integer` cache

**Question:** What does `Integer a = 127, b = 127; a == b` give — and `Integer p = 128, q = 128; p == q`?

**Answer:** `true`, then `false`. Autoboxing calls `Integer.valueOf`, which caches -128..127; above that each box is a new object. (`new Integer(127) == new Integer(127)` is also `false`; that constructor is deprecated.) Compare boxed values with `.equals()` or unbox.

```java
// broken
Integer p = 128, q = 128;
boolean eq = (p == q);

// fixed
boolean eq = p.equals(q);            // or p.intValue() == q.intValue()
```
**Does:** reference compare vs value compare. **You see:** broken gives `false`; fixed gives `true`.

**What they check:** you know why small values "work" and that this is a bug waiting for bigger data.

### 3. Unboxing a null

**Question:** What happens at `int v = map.get("missing");` on a `Map<String,Integer>`?

**Answer:** `NullPointerException` — `get` returns `null` and unboxing it to `int` throws. Use `getOrDefault`.

```java
// broken
Map<String, Integer> m = new HashMap<>();
int v = m.get("missing");

// fixed
int v = m.getOrDefault("missing", 0);
```
**Does:** reads a possibly absent key. **You see:** broken throws `NullPointerException`; fixed gives `0`.

**What they check:** you know where autoboxing hides a null.

### 4. Integer division

**Question:** What do `5 / 2`, `(double) (5 / 2)` and `(double) 5 / 2` give?

**Answer:** `2`, `2.0`, `2.5`. The cast binds tighter than `/`, so cast an operand, not the result.

```java
// broken: average of 5 and 4 truncated
int avg1 = (5 + 4) / 2;                 // 4
double wrong = (double) ((5 + 4) / 2);  // 4.0

// fixed
double avg = (5 + 4) / 2.0;             // 4.5
```
**Does:** averages two ints. **You see:** broken `4` and `4.0`; fixed `4.5`.

**What they check:** averages and percentages in test-data code.

### 5. Modulo of negatives

**Question:** What is `-7 % 3` in Java, and how do you get a non-negative result?

**Answer:** `-1` (the sign follows the dividend). `Math.floorMod(-7, 3)` gives `2`.

```java
// broken: index wrap-around goes negative
int idx = -1 % 5;                    // -1 -> ArrayIndexOutOfBounds if used

// fixed
int idx = Math.floorMod(-1, 5);      // 4
```
**Does:** wraps an index. **You see:** broken `-1`; fixed `4`.

**What they check:** you know `%` is a remainder, not a mathematical modulo.

### 6. `Arrays.asList` surprises

**Question:** What does `Arrays.asList(new int[]{1,2,3}).size()` return, and can you `add` to the result?

**Answer:** `1` — a primitive `int[]` is one object, so you get a `List<int[]>`. And the list from `Arrays.asList` is fixed-size: `add` throws `UnsupportedOperationException`. Box the elements and copy into a real list.

```java
// broken
int[] arr = {1, 2, 3};
List<int[]> bad = Arrays.asList(arr);          // size 1

// fixed
List<Integer> ok = Arrays.stream(arr).boxed().collect(Collectors.toList());
List<Integer> growable = new ArrayList<>(Arrays.asList(1, 2, 3));
```
**Does:** converts an array to a list. **You see:** broken `bad.size()` is `1`; fixed `ok.size()` is `3` and `growable.add(4)` works.

**What they check:** primitives vs objects, and that `asList` is a view over the array.

### 7. Removing while iterating

**Question:** What happens when you remove an element inside an enhanced `for` over a list?

**Answer:** `ConcurrentModificationException` on the next iteration (the list's modification count changed). Use `removeIf` or an `Iterator` and `it.remove()`.

```java
// broken
List<Integer> list = new ArrayList<>(List.of(1, 2, 3, 4));
for (Integer x : list) {
    if (x % 2 == 0) list.remove(x);
}

// fixed
list.removeIf(x -> x % 2 == 0);
```
**Does:** drops even numbers. **You see:** broken removes 2, then the next `next()` throws `ConcurrentModificationException`; fixed leaves `[1, 3]`.

**What they check:** fail-fast iterators. Note `list.remove(x)` on a `List<Integer>` removes by object here because `x` is an `Integer`; with an `int` it would remove by index.

### 8. String `+=` in a loop

**Question:** Why is `s += i` inside a 100,000-iteration loop a problem?

**Answer:** Strings are immutable; each `+=` copies the whole string so the loop is O(n^2). Use `StringBuilder`.

```java
// broken
String s = "";
for (int i = 0; i < 4; i++) s += i;

// fixed
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 4; i++) sb.append(i);
String s2 = sb.toString();
```
**Does:** builds a string from the digits. **You see:** both give `"0123"`; only the first does repeated copying.

**What they check:** you know the cost without a profiler.

### 9. `equals` without `hashCode`

**Question:** You override `equals` on `Point` but not `hashCode`. What does `set.contains(new Point(1,2))` give after adding another `new Point(1,2)` to a `HashSet`?

**Answer:** Usually `false`: the two equal objects hash to different buckets, so `equals` is never reached. Always override both together, or use a `record`.

```java
// broken: equals only
class Point {
    final int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
    @Override public boolean equals(Object o) {
        return o instanceof Point p && p.x == x && p.y == y;
    }
}

// fixed
record Point(int x, int y) {}        // equals + hashCode generated (Java 16+)
```
**Does:** defines value equality for use as a hash key. **You see:** broken `set.contains(new Point(1,2))` is usually `false`; fixed is `true`.

**What they check:** the equals/hashCode contract and why it matters for `HashMap` keys.

### 10. `split` takes a regex

**Question:** What does `"a.b".split(".")` return?

**Answer:** An empty array: `.` matches any character, every piece is empty, and trailing empty strings are dropped. Escape it.

```java
// broken
String[] bad = "a.b".split(".");

// fixed
String[] parts = "a.b".split("\\.");
```
**Does:** splits on a dot. **You see:** broken `bad.length` is `0`; fixed gives `["a", "b"]`.

**What they check:** regex awareness in a "simple" API (also `|` and `$`).

### 11. `char` arithmetic

**Question:** What do `'a' + 1` and `"" + ('a' + 1)` give, and how do you get `'b'`?

**Answer:** `98` (an `int`) and `"98"`. Cast back to `char`.

```java
// broken
char c = 'a';
String s = "" + (c + 1);

// fixed
String s2 = "" + (char) (c + 1);
```
**Does:** advances a letter by one. **You see:** broken `"98"`; fixed `"b"`.

**What they check:** numeric promotion, relevant to Caesar-cipher and anagram problems.

### 12. `Optional.get()`

**Question:** What is wrong with `optional.get()`?

**Answer:** On an empty `Optional` it throws `NoSuchElementException`, which defeats the point. Use `orElse`, `orElseThrow` with a message, or `map`.

```java
// broken
Optional<String> name = Optional.empty();
String n = name.get();

// fixed
String n2 = name.orElse("unknown");
String n3 = name.orElseThrow(() -> new IllegalStateException("name missing"));
```
**Does:** unwraps a value. **You see:** broken throws `NoSuchElementException`; fixed gives `"unknown"` (or the explicit exception for `n3`).

**What they check:** you use `Optional` as a contract, not as a null wrapper.

### 13. Reusing a stream

**Question:** What happens if you call two terminal operations on the same `Stream`?

**Answer:** The second throws `IllegalStateException: stream has already been operated upon or closed`. Streams are single-use; build a new one or collect to a list first.

```java
// broken
Stream<Integer> st = Stream.of(1, 2, 3);
long n = st.count();
int sum = st.mapToInt(Integer::intValue).sum();

// fixed
List<Integer> nums = List.of(1, 2, 3);
long n2 = nums.stream().count();
int sum2 = nums.stream().mapToInt(Integer::intValue).sum();
```
**Does:** counts then sums. **You see:** broken throws on the second line; fixed gives `3` and `6`.

**What they check:** streams are pipelines, not collections.

### 14. Check-then-act on a `ConcurrentHashMap`

**Question:** The map is a `ConcurrentHashMap` but counts are still lost across threads. Why?

**Answer:** `containsKey` + `put` are two separate steps, so two threads can interleave between them. Use the atomic `merge` (or `compute`).

```java
// broken
if (!counts.containsKey(key)) counts.put(key, 1);
else counts.put(key, counts.get(key) + 1);

// fixed
counts.merge(key, 1, Integer::sum);
```
**Does:** increments a per-key count. **You see:** broken can lose an update when two threads hit the same key at once; fixed does the read-modify-write as one atomic operation.

**What they check:** thread-safe collections do not make compound actions safe; `HashMap` itself is not safe for concurrent writes.

## Idioms to know cold

| Task | One line |
|------|----------|
| filter + map + collect | `people.stream().filter(p -> p.getAge() > 18).map(Person::getName).collect(Collectors.toList())` |
| count per group | `items.stream().collect(Collectors.groupingBy(Item::getType, Collectors.counting()))` |
| sum | `nums.stream().mapToInt(Integer::intValue).sum()` |
| average | `nums.stream().mapToInt(Integer::intValue).average().orElse(0)` |
| max by field | `orders.stream().max(Comparator.comparing(Order::getAmount))` (returns `Optional`) |
| join | `list.stream().collect(Collectors.joining(", "))` |
| distinct, sort, top 5 | `list.stream().distinct().sorted().limit(5).collect(Collectors.toList())` |
| sort by two keys | `list.sort(Comparator.comparing(P::getAge).thenComparing(P::getName))` |
| count in a map | `map.merge(key, 1, Integer::sum)` |
| safe read | `map.getOrDefault(key, 0)` |
| get-or-create list | `map.computeIfAbsent(key, k -> new ArrayList<>()).add(v)` |
| set once | `map.putIfAbsent(key, value)` |
| immutable list | `List.of(1, 2, 3)` |
| Optional chain | `Optional.ofNullable(x).map(String::trim).orElse("")` |
| local inference | `var list = new ArrayList<String>();` (Java 10+) |

Which collection:

| Type | Ordered | Duplicates | Use |
|------|---------|------------|-----|
| `ArrayList` | insertion | yes | default list, index access |
| `HashSet` | no | no | dedup, fast contains |
| `LinkedHashSet` | insertion | no | dedup and keep order |
| `TreeSet` | sorted | no | sorted unique |
| `HashMap` | no | unique keys | default map |
| `LinkedHashMap` | insertion | unique keys | order-preserving map |
| `TreeMap` | sorted keys | unique keys | sorted map |
| `ConcurrentHashMap` | no | unique keys | thread-safe shared state |

Streams vs loops: streams for readable transformations, a plain `for` when a hot path measures slow. Lambdas work for Selenium's `ExpectedCondition` because it is a functional interface — see [Java 8 Features](../../03_SELENIUM_JAVA/03_JAVA_FOR_SDET/03_Java_8_Features.md).
