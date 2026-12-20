# Array and Collection Problems

Practical-round drill for array and list questions. Cover the answer, solve it aloud in 5-10 minutes using the [5-step method](01_Approach_And_Meta_Skill.md), then compare with the code below. For most of these, say the brute force first, then improve it with a map, set or two pointers.

## Problems

### 1. Two Sum

**Task:** "Given an array and a target, return the indices of the two numbers that add up to the target. `[2, 7, 11, 15]`, target `9` returns `[0, 1]`."

**Say first:** "Exactly one answer? Can I use the same element twice? Brute force is nested loops, O(n squared). Better: one pass with a map of value to index, checking if `target - x` was already seen. O(n) time, O(n) space."

**TypeScript:**
```typescript
function twoSum(nums: number[], target: number): [number, number] {
  const seen = new Map<number, number>(); // value -> index
  for (let i = 0; i < nums.length; i++) {
    const need = target - nums[i];
    const j = seen.get(need);
    if (j !== undefined) return [j, i];
    seen.set(nums[i], i);
  }
  return [-1, -1];
}
```
**Does:** for each number, checks whether its complement was seen earlier, else records it. **You see:** `[2, 7, 11, 15]`, target 9: i=0 need 7 not seen, store 2; i=1 need 2 found at 0, returns `[0, 1]`. `[3, 3]`, target 6 returns `[0, 1]`. `[1, 2]`, target 10 returns `[-1, -1]`.

**Java:**
```java
static int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> seen = new HashMap<>(); // value -> index
    for (int i = 0; i < nums.length; i++) {
        int need = target - nums[i];
        if (seen.containsKey(need)) return new int[]{seen.get(need), i};
        seen.put(nums[i], i);
    }
    return new int[]{-1, -1};
}
```
**Does:** same single pass. **You see:** `[2, 7, 11, 15]`, 9 returns `[0, 1]`; `[3, 2, 4]`, 6: i=0 stores 3, i=1 need 4 not seen, stores 2, i=2 need 2 found at 1, returns `[1, 2]`.

**Edge cases:** no pair, duplicates (`[3, 3]`), negatives, empty or one element (returns the not-found value), the same element used twice (the check happens before the insert, so it cannot).

**What they check / common mistakes:** stating the brute force then the improvement; inserting before checking (lets an element pair with itself); a sentinel return value that you should agree on with the interviewer.

### 2. Find duplicates in an array

**Task:** "Return the values that appear more than once. `[1, 2, 3, 2, 1, 4]` returns the values 1 and 2 (any order)."

**Say first:** "Return each duplicate once? Order? One pass with two sets: `seen` and `dupes`. O(n) time, O(n) space."

**TypeScript:**
```typescript
function duplicates(a: number[]): number[] {
  const seen = new Set<number>();
  const dupes = new Set<number>();
  for (const x of a) {
    if (seen.has(x)) dupes.add(x);
    else seen.add(x);
  }
  return [...dupes];
}
```
**Does:** a value already in `seen` goes into `dupes`. **You see:** `[1, 2, 3, 2, 1, 4]`: the second `2` and second `1` are added in that order, returns `[2, 1]` (order of the second sighting). `[1, 2, 3]` returns `[]`.

**Java:**
```java
static Set<Integer> duplicates(int[] a) {
    Set<Integer> seen = new HashSet<>();
    Set<Integer> dupes = new LinkedHashSet<>();
    for (int x : a) {
        if (!seen.add(x)) dupes.add(x); // add() is false when already present
    }
    return dupes;
}
```
**Does:** `Set.add` returns false for a repeat, which marks it as a duplicate. **You see:** `[1, 2, 3, 2, 1, 4]` returns `[2, 1]`; `[5, 5, 5]` returns `[5]`.

**Edge cases:** no duplicates, all same, empty, a value appearing three or more times (still reported once).

**What they check / common mistakes:** reporting a value many times (using a list instead of a set); asking whether the order matters, since the order here is by second sighting, not first.

### 3. Remove duplicates, preserve order

**Task:** "Remove duplicates but keep the first occurrence order. `[3, 1, 3, 2, 1]` returns `[3, 1, 2]`."

**Say first:** "Keep first occurrence? I'll use an insertion-ordered set. O(n) time, O(n) space. A plain `HashSet` would lose the order."

**TypeScript:**
```typescript
function removeDuplicates(a: number[]): number[] {
  return [...new Set(a)];
}
```
**Does:** a JS `Set` keeps insertion order and ignores repeats. **You see:** `[3, 1, 3, 2, 1]` returns `[3, 1, 2]`; `[]` returns `[]`.

**Java:**
```java
static List<Integer> removeDuplicates(List<Integer> list) {
    return new ArrayList<>(new LinkedHashSet<>(list));
}
```
**Does:** `LinkedHashSet` drops repeats and keeps insertion order. **You see:** `[3, 1, 3, 2, 1]` returns `[3, 1, 2]`; `[7]` returns `[7]`.

**Edge cases:** empty, all same, already unique, null elements (Java `LinkedHashSet` allows one null).

**What they check / common mistakes:** `HashSet` instead of `LinkedHashSet`; if the interviewer wants in-place on a sorted array, ask and switch to a two-pointer write index.

### 4. Find the missing number (1..n)

**Task:** "An array holds the numbers 1 to n with one missing. Find it. `[1, 2, 4, 5]`, n = 5 returns `3`."

**Say first:** "Exactly one missing, no duplicates, values in range? The expected sum is n(n+1)/2; subtract the actual sum. O(n) time, O(1) space. I'll use a `long` for the sum to avoid overflow."

**TypeScript:**
```typescript
function missingNumber(a: number[], n: number): number {
  const expected = (n * (n + 1)) / 2;
  let actual = 0;
  for (const x of a) actual += x;
  return expected - actual;
}
```
**Does:** the full sum minus the array sum is the missing value. **You see:** `[1, 2, 4, 5]`, n = 5: expected 15, actual 12, returns `3`. `[2]`, n = 2 returns `1`.

**Java:**
```java
static int missingNumber(int[] a, int n) {
    long expected = (long) n * (n + 1) / 2;
    long actual = 0;
    for (int x : a) actual += x;
    return (int) (expected - actual);
}
```
**Does:** same with `long` arithmetic. **You see:** `[1, 2, 4, 5]`, n = 5 returns `3`; `[1, 2, 3]`, n = 4 returns `4`. With n = 100000 the `int` product `n * (n + 1)` would overflow, the `long` does not.

**Edge cases:** missing the first (1) or last (n), n = 1 with empty array (returns `1`), large n, input that does not follow the promise (duplicates, out of range).

**What they check / common mistakes:** `Arrays.stream(a).sum()` returns `int` and can overflow; mention the XOR alternative (XOR 1..n with all array values) which has no overflow.

### 5. Second largest (and max/min)

**Task:** "Return the second largest distinct value. `[3, 1, 2]` returns `2`."

**Say first:** "Distinct or not, and what if there is no second value? One pass tracking max and second, no sort. O(n) time, O(1) space. Max or min alone is the same loop with one tracked value."

**TypeScript:**
```typescript
function secondLargest(a: number[]): number | null {
  let max: number | null = null;
  let second: number | null = null;
  for (const x of a) {
    if (max === null || x > max) {
      second = max;
      max = x;
    } else if (x !== max && (second === null || x > second)) {
      second = x;
    }
  }
  return second;
}
```
**Does:** tracks the two best distinct values using `null` as "not yet set". **You see:** `[3, 1, 2]`: max 3; 1 becomes second; 2 beats 1, returns `2`. `[5, 5]` returns `null`. `[-1, -2]` returns `-2`.

**Java:**
```java
static Integer secondLargest(int[] a) {
    Integer max = null, second = null;
    for (int x : a) {
        if (max == null || x > max) {
            second = max;
            max = x;
        } else if (x != max && (second == null || x > second)) {
            second = x;
        }
    }
    return second;
}
```
**Does:** same logic with boxed `Integer` so "not set" is `null`. **You see:** `[3, 1, 2]` returns `2`; `[1, 2, 3]` returns `2`; `[5, 5]` returns `null`; `[7]` returns `null`.

**Edge cases:** fewer than 2 elements, all equal, negatives, the value `Integer.MIN_VALUE` (a `MIN_VALUE` sentinel would give a wrong answer, which is why this uses `null`).

**What they check / common mistakes:** the `x != max` guard for duplicates of the max; using `Integer.MIN_VALUE` as the "unset" sentinel; sorting when one pass is enough (say sorting is O(n log n)).

### 6. Move zeros to the end (in place)

**Task:** "Move all zeros to the end, keeping the order of the other numbers, in place. `[0, 1, 0, 3, 12]` becomes `[1, 3, 12, 0, 0]`."

**Say first:** "In place, so no new array. I'll keep a write index for non-zeros, copy them forward, then fill the rest with zeros. O(n) time, O(1) space."

**TypeScript:**
```typescript
function moveZeros(a: number[]): void {
  let pos = 0;
  for (let i = 0; i < a.length; i++) {
    if (a[i] !== 0) {
      a[pos] = a[i];
      pos++;
    }
  }
  while (pos < a.length) {
    a[pos] = 0;
    pos++;
  }
}
```
**Does:** compacts non-zeros to the front, then zero-fills the tail. **You see:** `[0, 1, 0, 3, 12]`: writes 1, 3, 12 at positions 0-2, pos is 3, positions 3 and 4 become 0, array is `[1, 3, 12, 0, 0]`. `[0, 0]` becomes `[0, 0]`.

**Java:**
```java
static void moveZeros(int[] a) {
    int pos = 0;
    for (int i = 0; i < a.length; i++) {
        if (a[i] != 0) {
            a[pos] = a[i];
            pos++;
        }
    }
    while (pos < a.length) {
        a[pos] = 0;
        pos++;
    }
}
```
**Does:** same two phases. **You see:** `[0, 1, 0, 3, 12]` becomes `[1, 3, 12, 0, 0]`; `[1, 2]` is unchanged; `[]` does nothing.

**Edge cases:** empty, no zeros, all zeros, zeros already at the end.

**What they check / common mistakes:** returning a new array when "in place" was asked; breaking the relative order of the non-zeros; `pos` never exceeds `i`, so writes never clobber unread values (say this).

### 7. Merge two sorted arrays

**Task:** "Merge two sorted arrays into one sorted array. `[1, 3, 5]` and `[2, 4]` returns `[1, 2, 3, 4, 5]`."

**Say first:** "Ascending, duplicates allowed? Two pointers, always taking the smaller head, then copy the leftovers. O(n + m) time, O(n + m) space for the result."

**TypeScript:**
```typescript
function mergeSorted(a: number[], b: number[]): number[] {
  const r: number[] = [];
  let i = 0, j = 0;
  while (i < a.length && j < b.length) {
    if (a[i] <= b[j]) r.push(a[i++]);
    else r.push(b[j++]);
  }
  while (i < a.length) r.push(a[i++]);
  while (j < b.length) r.push(b[j++]);
  return r;
}
```
**Does:** compares the two heads, pushes the smaller, then drains the remainder. **You see:** `[1, 3, 5]`, `[2, 4]`: takes 1, 2, 3, 4, then drains 5, returns `[1, 2, 3, 4, 5]`. `[]`, `[1]` returns `[1]`.

**Java:**
```java
static int[] mergeSorted(int[] a, int[] b) {
    int[] r = new int[a.length + b.length];
    int i = 0, j = 0, k = 0;
    while (i < a.length && j < b.length) {
        if (a[i] <= b[j]) r[k++] = a[i++];
        else r[k++] = b[j++];
    }
    while (i < a.length) r[k++] = a[i++];
    while (j < b.length) r[k++] = b[j++];
    return r;
}
```
**Does:** same merge into a preallocated array. **You see:** `[1, 3, 5]`, `[2, 4]` returns `[1, 2, 3, 4, 5]`; `[1, 1]`, `[1]` returns `[1, 1, 1]`.

**Edge cases:** one or both empty, different lengths, duplicates across arrays, all of one array smaller than the other.

**What they check / common mistakes:** forgetting the leftover loops; using `<` instead of `<=` (still correct but not stable); sorting the concatenation (O(n log n)) when the inputs are already sorted.

### 8. Group items by a property

**Task:** "Group orders by status. `[{id 1, PASS}, {id 2, FAIL}, {id 3, PASS}]` returns PASS: [1, 3], FAIL: [2]."

**Say first:** "Group into lists keyed by status, keep the original order inside each group. One pass with a map from key to list. O(n) time, O(n) space."

**TypeScript:**
```typescript
type Order = { id: number; status: string };

function groupByStatus(orders: Order[]): Map<string, Order[]> {
  const groups = new Map<string, Order[]>();
  for (const o of orders) {
    const list = groups.get(o.status);
    if (list) list.push(o);
    else groups.set(o.status, [o]);
  }
  return groups;
}
```
**Does:** appends each order to the list for its status, creating the list on first use. **You see:** the three orders give a map with `PASS` holding ids 1 and 3 and `FAIL` holding id 2, in first-seen key order. `[]` gives an empty map.

**Java:**
```java
record Order(int id, String status) {}

static Map<String, List<Order>> groupByStatus(List<Order> orders) {
    return orders.stream().collect(
        Collectors.groupingBy(Order::status, LinkedHashMap::new, Collectors.toList()));
}
```
**Does:** `groupingBy` builds the key-to-list map; the `LinkedHashMap` supplier keeps key order stable. **You see:** the same three orders return `{PASS=[Order[id=1, status=PASS], Order[id=3, status=PASS]], FAIL=[Order[id=2, status=FAIL]]}`. TODO(verify): `record` needs Java 16 or newer; if the round editor is older, use a plain class with a `getStatus()` method and `Order::getStatus`.

**Edge cases:** empty list, a single group, a null status key (`groupingBy` throws on a null key; ask), keys with different case.

**What they check / common mistakes:** knowing `groupingBy` and `computeIfAbsent`; a default `HashMap` gives an unspecified key order; mutating a list while iterating.

### 9. Intersection and union of two lists

**Task:** "Return the values common to both lists, and the values in either. `[1, 2, 2, 3]` and `[2, 3, 4]` gives intersection `[2, 3]`, union `[1, 2, 3, 4]`."

**Say first:** "Duplicates in the result? Order? I put one list in a set so each lookup is O(1), giving O(n + m) instead of O(n times m). Results are distinct, in order of first appearance."

**TypeScript:**
```typescript
function intersection(a: number[], b: number[]): number[] {
  const bSet = new Set(b); // build once, outside the loop
  return [...new Set(a.filter((x) => bSet.has(x)))];
}

function union(a: number[], b: number[]): number[] {
  return [...new Set([...a, ...b])];
}
```
**Does:** intersection filters `a` by membership in `bSet`, then dedupes; union dedupes the concatenation. **You see:** `[1, 2, 2, 3]`, `[2, 3, 4]`: intersection filters to `[2, 2, 3]`, dedupes to `[2, 3]`; union gives `[1, 2, 3, 4]`. With `[]` as either input, intersection returns `[]`.

**Java:**
```java
static List<Integer> intersection(List<Integer> a, List<Integer> b) {
    Set<Integer> bSet = new HashSet<>(b);
    return a.stream().filter(bSet::contains).distinct().collect(Collectors.toList());
}

static List<Integer> union(List<Integer> a, List<Integer> b) {
    return Stream.concat(a.stream(), b.stream()).distinct().collect(Collectors.toList());
}
```
**Does:** same logic with streams; `distinct()` keeps first occurrences in order. **You see:** `[1, 2, 2, 3]`, `[2, 3, 4]`: intersection returns `[2, 3]`, union returns `[1, 2, 3, 4]`.

**Edge cases:** no overlap, one list empty, duplicates (ask whether to keep counts: that needs a frequency map), identical lists.

**What they check / common mistakes:** building the set inside the filter callback (O(n times m)); not clarifying duplicates; using `List.contains` on the second list.

### 10. Rotate an array by k

**Task:** "Rotate the array to the right by k steps, in place. `[1, 2, 3, 4, 5, 6, 7]`, k = 3 becomes `[5, 6, 7, 1, 2, 3, 4]`."

**Say first:** "Right or left? k larger than the length? In place? Three reversals: reverse all, reverse the first k, reverse the rest. O(n) time, O(1) space. The simple way is a new array and index math, O(n) space."

**TypeScript:**
```typescript
function rotate(a: number[], k: number): void {
  const n = a.length;
  if (n === 0) return;
  k = ((k % n) + n) % n; // handles k > n and negative k
  reverse(a, 0, n - 1);
  reverse(a, 0, k - 1);
  reverse(a, k, n - 1);
}

function reverse(a: number[], i: number, j: number): void {
  while (i < j) {
    [a[i], a[j]] = [a[j], a[i]];
    i++;
    j--;
  }
}
```
**Does:** normalizes k, then three in-place reversals. **You see:** `[1..7]`, k = 3: reverse all gives `[7, 6, 5, 4, 3, 2, 1]`; reverse first 3 gives `[5, 6, 7, 4, 3, 2, 1]`; reverse the last 4 gives `[5, 6, 7, 1, 2, 3, 4]`. k = 0 reverses all, skips the empty range, reverses all again, leaving the array unchanged.

**Java:**
```java
static void rotate(int[] a, int k) {
    int n = a.length;
    if (n == 0) return;
    k = ((k % n) + n) % n; // handles k > n and negative k
    reverse(a, 0, n - 1);
    reverse(a, 0, k - 1);
    reverse(a, k, n - 1);
}

static void reverse(int[] a, int i, int j) {
    while (i < j) {
        int t = a[i];
        a[i] = a[j];
        a[j] = t;
        i++;
        j--;
    }
}
```
**Does:** same three reversals; the `n == 0` guard avoids a divide-by-zero in `k % n`. **You see:** `[1, 2, 3]`, k = 4 normalizes to 1: reverse all `[3, 2, 1]`, reverse first 1 `[3, 2, 1]`, reverse last 2 `[3, 1, 2]`, which is the right rotation by one. `[]` returns immediately.

**Edge cases:** empty array (division by zero), k = 0, k equal to n, k greater than n, negative k, single element.

**What they check / common mistakes:** `k % a.length` on an empty array throws in Java; wrong direction (left vs right); not normalizing k; the naive extra-array approach is fine if you say its space cost.

## Drill order

1. Two Sum (#1): state brute force, then the map, and explain why check-before-insert matters.
2. Move zeros (#6): the standard in-place write-index pattern.
3. Merge two sorted arrays (#7): two pointers and the leftover loops.
