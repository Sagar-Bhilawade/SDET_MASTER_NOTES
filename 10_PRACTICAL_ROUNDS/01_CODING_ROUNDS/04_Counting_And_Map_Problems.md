# Counting and Map Problems

Practical-round drill for "count with a map, then answer from the counts" questions. Cover the answer, solve it aloud in 5-10 minutes using the [5-step method](01_Approach_And_Meta_Skill.md), then compare with the code below. Trigger words: how many times, most/least frequent, duplicate, unique, group by.

## Problems

### 1. Frequency of each element

**Task:** "Return how many times each element appears. `[a, b, a, c, a]` returns `a: 3, b: 1, c: 1`."

**Say first:** "What type are the elements, and does output order matter? One pass with a map: put 1 or add 1. O(n) time, O(k) space for k distinct items. An insertion-ordered map keeps the output predictable."

**TypeScript:**
```typescript
function frequency<T>(items: T[]): Map<T, number> {
  const freq = new Map<T, number>();
  for (const item of items) freq.set(item, (freq.get(item) ?? 0) + 1);
  return freq;
}
```
**Does:** increments the count for each item, starting from 0. **You see:** `["a", "b", "a", "c", "a"]` returns a map `a: 3, b: 1, c: 1` in first-seen order. `[]` returns an empty map.

**Java:**
```java
static <T> Map<T, Integer> frequency(List<T> items) {
    Map<T, Integer> freq = new LinkedHashMap<>();
    for (T item : items) freq.merge(item, 1, Integer::sum);
    return freq;
}
```
**Does:** `merge` puts 1 for a new key or adds 1 to the existing value. **You see:** `[a, b, a, c, a]` returns `{a=3, b=1, c=1}`; an empty list returns `{}`.

**Edge cases:** empty, single item, all same, null elements (Java `HashMap` allows a null key; `TreeMap` does not).

**What they check / common mistakes:** knowing `merge` (or `getOrDefault`) instead of a verbose `containsKey` branch; using `HashMap` and getting scrambled output order.

### 2. Most and least frequent

**Task:** "Return the most frequent element, or the least frequent. `[4, 1, 4, 2, 4, 1]`: most is `4`, least is `2`."

**Say first:** "On a tie, which one? I'll count, then scan the counts once keeping the best; on a tie the first seen wins. O(n) time, O(k) space."

**TypeScript:**
```typescript
function pickByCount<T>(items: T[], most: boolean): T | null {
  const freq = new Map<T, number>();
  for (const x of items) freq.set(x, (freq.get(x) ?? 0) + 1);
  let best: T | null = null;
  let bestCount = 0;
  let first = true;
  for (const [x, n] of freq) {
    if (first || (most ? n > bestCount : n < bestCount)) {
      best = x;
      bestCount = n;
      first = false;
    }
  }
  return best;
}
```
**Does:** counts, then keeps the item with the highest (or lowest) count, using strict comparison so the first seen wins ties. **You see:** `[4, 1, 4, 2, 4, 1]` counts `4:3, 1:2, 2:1`; with `most = true` returns `4`; with `most = false` returns `2`. `[]` returns `null`.

**Java:**
```java
static <T> T pickByCount(List<T> items, boolean most) {
    Map<T, Integer> freq = new LinkedHashMap<>();
    for (T x : items) freq.merge(x, 1, Integer::sum);
    T best = null;
    int bestCount = 0;
    boolean first = true;
    for (Map.Entry<T, Integer> e : freq.entrySet()) {
        int n = e.getValue();
        if (first || (most ? n > bestCount : n < bestCount)) {
            best = e.getKey();
            bestCount = n;
            first = false;
        }
    }
    return best;
}
```
**Does:** same with a `LinkedHashMap` for deterministic ties. **You see:** `[4, 1, 4, 2, 4, 1]` returns `4` for most and `2` for least; `[7, 8]` ties and returns `7` either way; an empty list returns `null`.

**Edge cases:** ties, empty input, single item, null elements.

**What they check / common mistakes:** asking about ties; `Collections.max` on a map without a comparator; forgetting that an empty input has no answer.

### 3. First non-repeating element

**Task:** "Return the first element that appears exactly once. `[4, 5, 4, 6, 5, 7]` returns `6`."

**Say first:** "What if none is unique? Count with an insertion-ordered map, then return the first entry with count 1. First-seen order equals the order of the unique elements. O(n) time, O(k) space."

**TypeScript:**
```typescript
function firstUnique(a: number[]): number | null {
  const f = new Map<number, number>();
  for (const x of a) f.set(x, (f.get(x) ?? 0) + 1);
  for (const [x, n] of f) if (n === 1) return x;
  return null;
}
```
**Does:** counts, then walks the map in insertion order for the first count of 1. **You see:** `[4, 5, 4, 6, 5, 7]` counts `4:2, 5:2, 6:1, 7:1`; returns `6`. `[1, 1]` returns `null`.

**Java:**
```java
static Integer firstUnique(int[] a) {
    Map<Integer, Integer> f = new LinkedHashMap<>();
    for (int x : a) f.merge(x, 1, Integer::sum);
    for (Map.Entry<Integer, Integer> e : f.entrySet()) {
        if (e.getValue() == 1) return e.getKey();
    }
    return null;
}
```
**Does:** same with a `LinkedHashMap`; `getValue() == 1` unboxes to compare the number. **You see:** `[4, 5, 4, 6, 5, 7]` returns `6`; `[2, 2]` returns `null`; `[9]` returns `9`.

**Edge cases:** none unique, empty, all unique (first element), negatives.

**What they check / common mistakes:** a plain `HashMap` loses order; return type `Integer` (not `int`) so null can mean "none".

### 4. Elements appearing exactly k times

**Task:** "Return the elements that appear exactly k times. `[1, 2, 2, 3, 3, 3]`, k = 2 returns `[2]`."

**Say first:** "Distinct values in first-seen order? Count, then filter the map for count equal to k. O(n) time, O(k) space."

**TypeScript:**
```typescript
function exactlyK(a: number[], k: number): number[] {
  const f = new Map<number, number>();
  for (const x of a) f.set(x, (f.get(x) ?? 0) + 1);
  const out: number[] = [];
  for (const [x, n] of f) if (n === k) out.push(x);
  return out;
}
```
**Does:** counts, then collects keys whose count equals k. **You see:** `[1, 2, 2, 3, 3, 3]`, k = 2 returns `[2]`; k = 1 returns `[1]`; k = 5 returns `[]`.

**Java:**
```java
static List<Integer> exactlyK(int[] a, int k) {
    Map<Integer, Integer> f = new LinkedHashMap<>();
    for (int x : a) f.merge(x, 1, Integer::sum);
    List<Integer> out = new ArrayList<>();
    for (Map.Entry<Integer, Integer> e : f.entrySet()) {
        if (e.getValue() == k) out.add(e.getKey());
    }
    return out;
}
```
**Does:** same filter; `k` is a primitive `int`, so `==` unboxes the value. **You see:** `[1, 2, 2, 3, 3, 3]`, k = 2 returns `[2]`; `[]` returns `[]`.

**Edge cases:** no element matches, k = 0 (always empty), k larger than the length, empty input.

**What they check / common mistakes:** if `k` were an `Integer`, `==` would compare references and break for values above 127, so keep it `int` or use `.equals`.

### 5. Are two strings anagrams (general characters)

**Task:** "Check if two strings contain the same characters with the same counts, exact match. `"listen"`, `"silent"` returns `true`."

**Say first:** "Case sensitive, any characters? A fixed `int[26]` only works for lowercase a-z, so I use a map. Different lengths fail fast. Count one up and the other down. O(n) time, O(k) space."

**TypeScript:**
```typescript
function isAnagram(a: string, b: string): boolean {
  if (a.length !== b.length) return false;
  const count = new Map<string, number>();
  for (const c of a) count.set(c, (count.get(c) ?? 0) + 1);
  for (const c of b) {
    const n = count.get(c) ?? 0;
    if (n === 0) return false;
    count.set(c, n - 1);
  }
  return true;
}
```
**Does:** counts the first string, then spends each count with the second; running out means a mismatch. **You see:** `"listen"`, `"silent"` returns `true`; `"aab"`, `"abb"`: counts `a:2, b:1`; scanning `"abb"` spends `a` (1 left), `b` (0 left), then the second `b` finds count 0, returns `false`. `"Ab"`, `"ab"` returns `false` (case sensitive).

**Java:**
```java
static boolean isAnagram(String a, String b) {
    if (a.length() != b.length()) return false;
    Map<Character, Integer> count = new HashMap<>();
    for (char c : a.toCharArray()) count.merge(c, 1, Integer::sum);
    for (char c : b.toCharArray()) {
        Integer n = count.get(c);
        if (n == null || n == 0) return false;
        count.put(c, n - 1);
    }
    return true;
}
```
**Does:** same count-and-spend logic. **You see:** `"listen"`, `"silent"` returns `true`; `"rat"`, `"car"` fails on `c` (not in the map), returns `false`; `"a"`, `"ab"` returns `false` by length.

**Edge cases:** different lengths, empty strings (true), case, spaces, repeated letters.

**What they check / common mistakes:** the length pre-check; indexing `int[26]` with characters outside a-z; stating the array-versus-map trade-off.

### 6. Find all duplicates

**Task:** "Return every value that appears more than once. `[1, 2, 3, 2, 1, 4]` returns `[1, 2]`."

**Say first:** "Each duplicate listed once, in first-seen order? Count, then keep keys with count above 1. O(n) time, O(k) space."

**TypeScript:**
```typescript
function findDuplicates(a: number[]): number[] {
  const f = new Map<number, number>();
  for (const x of a) f.set(x, (f.get(x) ?? 0) + 1);
  const out: number[] = [];
  for (const [x, n] of f) if (n > 1) out.push(x);
  return out;
}
```
**Does:** counts, then collects keys with count greater than 1. **You see:** `[1, 2, 3, 2, 1, 4]` counts `1:2, 2:2, 3:1, 4:1`, returns `[1, 2]`. `[1, 2, 3]` returns `[]`.

**Java:**
```java
static List<Integer> findDuplicates(int[] a) {
    Map<Integer, Integer> f = new LinkedHashMap<>();
    for (int x : a) f.merge(x, 1, Integer::sum);
    List<Integer> out = new ArrayList<>();
    for (Map.Entry<Integer, Integer> e : f.entrySet()) {
        if (e.getValue() > 1) out.add(e.getKey());
    }
    return out;
}
```
**Does:** same filter. **You see:** `[1, 2, 3, 2, 1, 4]` returns `[1, 2]`; `[5, 5, 5]` returns `[5]`; `[]` returns `[]`.

**Edge cases:** no duplicates, all duplicates, empty, a value repeated many times (listed once).

**What they check / common mistakes:** listing a value once per extra occurrence; mentioning the one-pass two-set version from the [array problems](03_Array_And_Collection_Problems.md) as an alternative.

### 7. Check if all elements are unique

**Task:** "Return true if no value repeats. `[1, 2, 3]` returns `true`, `[1, 2, 1]` returns `false`."

**Say first:** "A set can answer this with early exit: if `add` fails, there is a repeat. O(n) time, O(n) space. Without extra space I could sort first, O(n log n)."

**TypeScript:**
```typescript
function allUnique(a: number[]): boolean {
  const seen = new Set<number>();
  for (const x of a) {
    if (seen.has(x)) return false;
    seen.add(x);
  }
  return true;
}
```
**Does:** returns false at the first repeat, true if the loop finishes. **You see:** `[1, 2, 1]` returns `false` when it reaches the second `1`; `[1, 2, 3]` returns `true`; `[]` returns `true`.

**Java:**
```java
static boolean allUnique(int[] a) {
    Set<Integer> seen = new HashSet<>();
    for (int x : a) {
        if (!seen.add(x)) return false;
    }
    return true;
}
```
**Does:** `add` returns false when the value is already present. **You see:** `[1, 2, 1]` returns `false`; `[1, 2, 3]` returns `true`; `[7]` returns `true`.

**Edge cases:** empty and single element (true), all same, negatives.

**What they check / common mistakes:** the stream version `distinct().count() == length` works but has no early exit; say both.

### 8. Group anagrams together

**Task:** "Group words that are anagrams of each other. `["eat", "tea", "tan", "ate"]` returns `[["eat", "tea", "ate"], ["tan"]]`."

**Say first:** "Order of groups and words? Anagrams share the same sorted letters, so the sorted word is the map key and the value is a list. O(n * k log k) for n words of length k, O(n * k) space."

**TypeScript:**
```typescript
function groupAnagrams(words: string[]): string[][] {
  const groups = new Map<string, string[]>();
  for (const w of words) {
    const key = [...w].sort().join("");
    const list = groups.get(key);
    if (list) list.push(w);
    else groups.set(key, [w]);
  }
  return [...groups.values()];
}
```
**Does:** builds a sorted-letters key per word and appends the word to that key's list. **You see:** `eat`, `tea`, `ate` all produce key `aet`; `tan` produces `ant`; returns `[["eat", "tea", "ate"], ["tan"]]`. `[]` returns `[]`.

**Java:**
```java
static List<List<String>> groupAnagrams(String[] words) {
    Map<String, List<String>> groups = new LinkedHashMap<>();
    for (String w : words) {
        char[] c = w.toCharArray();
        Arrays.sort(c);
        groups.computeIfAbsent(new String(c), k -> new ArrayList<>()).add(w);
    }
    return new ArrayList<>(groups.values());
}
```
**Does:** `computeIfAbsent` returns the existing list or creates one, then the word is added. **You see:** `["eat", "tea", "tan", "ate"]` returns `[[eat, tea, ate], [tan]]`; `[""]` returns `[[""]]`.

**Edge cases:** empty array, empty string, no anagrams (every word alone), case (ask), duplicate words.

**What they check / common mistakes:** the sorted-signature idea; `computeIfAbsent` instead of get/put branching; array equality as a key (arrays compare by reference, so convert to a `String`).

### 9. Pair with a given sum

**Task:** "Is there a pair of numbers that adds up to the target? `[8, 3, 5, 1]`, target `8` returns `true` (3 + 5)."

**Say first:** "Values or indices? Can one element pair with itself? I remember the values seen so far and check for `target - x` before adding `x`. O(n) time, O(n) space. This is the Two Sum pattern from the [array problems](03_Array_And_Collection_Problems.md)."

**TypeScript:**
```typescript
function hasPairWithSum(a: number[], target: number): boolean {
  const seen = new Set<number>();
  for (const x of a) {
    if (seen.has(target - x)) return true;
    seen.add(x);
  }
  return false;
}
```
**Does:** for each number, checks whether its complement already appeared. **You see:** `[8, 3, 5, 1]`, target 8: 8 needs 0 no; 3 needs 5 no; 5 needs 3 yes, returns `true`. `[4]`, target 8 returns `false` (4 cannot pair with itself). `[4, 4]`, target 8 returns `true`.

**Java:**
```java
static boolean hasPairWithSum(int[] a, int target) {
    Set<Integer> seen = new HashSet<>();
    for (int x : a) {
        if (seen.contains(target - x)) return true;
        seen.add(x);
    }
    return false;
}
```
**Does:** same single pass. **You see:** `[8, 3, 5, 1]`, 8 returns `true`; `[1, 2, 3]`, 10 returns `false`; `[]` returns `false`.

**Edge cases:** empty, one element, duplicates (`[4, 4]`), negatives, zero target.

**What they check / common mistakes:** adding to the set before checking (lets an element pair with itself); possible overflow in `target - x` for extreme ints (mention it).

### 10. Count log lines by level

**Task:** "Given log lines, count how many are INFO, WARN, ERROR. `["INFO start", "ERROR db down", "INFO ok", "WARN slow", "ERROR timeout"]` returns `INFO: 2, ERROR: 2, WARN: 1`."

**Say first:** "Is the level always the first token? Case sensitive? Skip blank lines? Take the first word of each line and count it in a map. O(n) time. Counting words in a sentence is the same loop with the words as keys."

**TypeScript:**
```typescript
function countByLevel(lines: string[]): Map<string, number> {
  const counts = new Map<string, number>();
  for (const line of lines) {
    const t = line.trim();
    if (t === "") continue;
    const level = t.split(/\s+/)[0].toUpperCase();
    counts.set(level, (counts.get(level) ?? 0) + 1);
  }
  return counts;
}
```
**Does:** trims each line, takes its first token as the level, counts it. **You see:** the five lines return `INFO: 2, ERROR: 2, WARN: 1` in first-seen order; `["", "  "]` returns an empty map.

**Java:**
```java
static Map<String, Integer> countByLevel(List<String> lines) {
    Map<String, Integer> counts = new LinkedHashMap<>();
    for (String line : lines) {
        String t = line.trim();
        if (t.isEmpty()) continue;
        String level = t.split("\\s+")[0].toUpperCase();
        counts.merge(level, 1, Integer::sum);
    }
    return counts;
}
```
**Does:** same loop with `merge`. **You see:** the five lines return `{INFO=2, ERROR=2, WARN=1}`; an empty list returns `{}`.

**Edge cases:** blank lines, mixed case (`"info"` and `"INFO"` merge because of `toUpperCase`), lines with only the level, missing level, empty list.

**What they check / common mistakes:** a leading space making an empty first token (hence `trim`); not asking where the level sits in the line.

## Drill order

1. Group anagrams (#8): derived key plus `computeIfAbsent`, the senior version of the pattern.
2. First non-repeating element (#3): shows why map order matters.
3. Most and least frequent (#2): counting plus a tie-breaking decision you must raise yourself.
