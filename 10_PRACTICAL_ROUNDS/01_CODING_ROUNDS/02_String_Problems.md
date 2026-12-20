# String Problems

Practical-round drill for string questions. Cover the answer, solve it aloud in 5-10 minutes using the [5-step method](01_Approach_And_Meta_Skill.md), then compare with the code below.

## Problems

### 1. Reverse a string

**Task:** "Write a function that reverses a string. `"abcd"` returns `"dcba"`."

**Say first:** "Can it be empty? Does it contain unicode? I'll swap characters from both ends with two pointers, O(n) time, O(n) space for the char array. The built-in is a one-liner but I'll show the loop."

**TypeScript:**
```typescript
function reverseString(s: string): string {
  const chars = [...s]; // spread splits by code point, safe for emoji
  let i = 0, j = chars.length - 1;
  while (i < j) {
    [chars[i], chars[j]] = [chars[j], chars[i]];
    i++;
    j--;
  }
  return chars.join("");
}
```
**Does:** swaps the two ends and moves both pointers inward until they meet. **You see:** for `"abcd"`: swap (0,3) gives `dbca`, swap (1,2) gives `dcba`, returns `"dcba"`. For `"abc"`: swap (0,2) gives `cba`, pointers meet at 1, returns `"cba"`.

**Java:**
```java
static String reverseString(String s) {
    char[] c = s.toCharArray();
    int i = 0, j = c.length - 1;
    while (i < j) {
        char t = c[i];
        c[i] = c[j];
        c[j] = t;
        i++;
        j--;
    }
    return new String(c);
}
// one-liner: new StringBuilder(s).reverse().toString()
```
**Does:** same two-pointer swap with a temp variable. **You see:** for `"abcd"`: i=0,j=3 swap gives `dbca`; i=1,j=2 swap gives `dcba`; returns `"dcba"`. For `""` the loop never runs and it returns `""`.

**Edge cases:** empty string, single char, unicode (Java `char` is a UTF-16 unit, so the loop breaks surrogate pairs while `StringBuilder.reverse()` handles them; TS `split("")` breaks them, spread does not), null input (ask).

**What they check / common mistakes:** a correct swap (the classic bug is overwriting without a temp), pointer movement, naming the built-in as the practical choice.

### 2. Reverse words in a sentence

**Task:** "Reverse the order of words. `"the sky is blue"` returns `"blue is sky the"`."

**Say first:** "Should I trim and collapse extra spaces? I'll trim, split on runs of whitespace, then reverse the list and join with one space. O(n) time and space."

**TypeScript:**
```typescript
function reverseWords(s: string): string {
  const t = s.trim();
  if (t === "") return "";
  return t.split(/\s+/).reverse().join(" ");
}
```
**Does:** trims, splits on whitespace runs, reverses the array, joins with one space. **You see:** `"  the sky  is blue "` trims to `"the sky  is blue"`, splits to `[the, sky, is, blue]`, returns `"blue is sky the"`. `"   "` returns `""`.

**Java:**
```java
static String reverseWords(String s) {
    String t = s.trim();
    if (t.isEmpty()) return "";
    String[] w = t.split("\\s+");
    StringBuilder sb = new StringBuilder();
    for (int i = w.length - 1; i >= 0; i--) {
        sb.append(w[i]);
        if (i > 0) sb.append(' ');
    }
    return sb.toString();
}
```
**Does:** walks the word array from the end and appends words with single spaces. **You see:** `"the sky is blue"` gives words `[the, sky, is, blue]`; appends blue, is, sky, the; returns `"blue is sky the"`.

**Edge cases:** multiple spaces between words, leading/trailing whitespace, empty string, single word.

**What they check / common mistakes:** forgetting `trim()` (leading space makes an empty first token), using `split(" ")` instead of `\s+` so multiple spaces create empty words.

### 3. Palindrome check

**Task:** "Is the string a palindrome, ignoring case and non-alphanumeric characters? `"A man, a plan, a canal: Panama"` returns `true`."

**Say first:** "Do I ignore case and punctuation? Empty counts as true? I'll use two pointers that skip non-alphanumerics and compare lowercased characters. O(n) time, O(1) extra space."

**TypeScript:**
```typescript
function isPalindrome(s: string): boolean {
  const isAlnum = (ch: string) => /[\p{L}\p{N}]/u.test(ch);
  let i = 0, j = s.length - 1;
  while (i < j) {
    while (i < j && !isAlnum(s[i])) i++;
    while (i < j && !isAlnum(s[j])) j--;
    if (s[i].toLowerCase() !== s[j].toLowerCase()) return false;
    i++;
    j--;
  }
  return true;
}
```
**Does:** moves both pointers past punctuation, compares lowercased letters, and fails fast on a mismatch. **You see:** `"race a car"`: r=r, a=a, c=c, then `e` vs `a` (the space is skipped), returns `false`. `"A man, a plan, a canal: Panama"` returns `true`. `""` returns `true`.

**Java:**
```java
static boolean isPalindrome(String s) {
    int i = 0, j = s.length() - 1;
    while (i < j) {
        while (i < j && !Character.isLetterOrDigit(s.charAt(i))) i++;
        while (i < j && !Character.isLetterOrDigit(s.charAt(j))) j--;
        if (Character.toLowerCase(s.charAt(i)) != Character.toLowerCase(s.charAt(j))) return false;
        i++;
        j--;
    }
    return true;
}
```
**Does:** same skip-and-compare loop. **You see:** `"race a car"` returns `false` at `e` vs `a`; `"Racecar"` returns `true`; `"!!"` returns `true` (pointers skip until they meet, then compare a character with itself).

**Edge cases:** mixed case, punctuation, empty, single char, only punctuation, digits.

**What they check / common mistakes:** the `replaceAll` version is simple but uses O(n) extra space, so say that if you use it; forgetting `i < j` inside the inner skip loops (index out of bounds).

### 4. First non-repeating character

**Task:** "Return the first character that appears exactly once. `"swiss"` returns `'w'`. Return null if none."

**Say first:** "Case sensitive? What do I return if none? Two passes: count with a map, then scan the original string in order for the first count of 1. O(n) time, O(k) space for k distinct characters."

**TypeScript:**
```typescript
function firstUnique(s: string): string | null {
  const f = new Map<string, number>();
  for (const c of s) f.set(c, (f.get(c) ?? 0) + 1);
  for (const c of s) if (f.get(c) === 1) return c;
  return null;
}
```
**Does:** counts every character, then scans the string (not the map) for the first with count 1. **You see:** `"swiss"` counts s=3, w=1, i=1; second pass: `s` has 3, `w` has 1, returns `"w"`. `"aabb"` returns `null`.

**Java:**
```java
static Character firstUnique(String s) {
    Map<Character, Integer> f = new HashMap<>();
    for (char c : s.toCharArray()) f.merge(c, 1, Integer::sum);
    for (char c : s.toCharArray()) if (f.get(c) == 1) return c;
    return null;
}
```
**Does:** same two passes; `merge` adds one to the existing count or starts at one. **You see:** `"swiss"` returns `'w'`; `""` returns `null`; `"aabb"` returns `null`.

**Edge cases:** none unique, empty, all unique (returns first char), case (`"aA"`: ask), spaces.

**What they check / common mistakes:** scanning the string in the second pass to keep order, returning `Character` (boxed) not `char` so null is possible, deciding what "none" returns.

### 5. Most frequent character

**Task:** "Return the character that appears most often. `"aabbb"` returns `'b'`."

**Say first:** "What about ties, and are spaces counted? I'll count into an insertion-ordered map, then take the highest count; on a tie the first character seen wins. O(n) time, O(k) space."

**TypeScript:**
```typescript
function mostFrequent(s: string): string | null {
  if (s.length === 0) return null;
  const f = new Map<string, number>();
  for (const c of s) f.set(c, (f.get(c) ?? 0) + 1);
  let best = "";
  let bestCount = 0;
  for (const [c, n] of f) {
    if (n > bestCount) {
      best = c;
      bestCount = n;
    }
  }
  return best;
}
```
**Does:** counts, then picks the strictly greater count so ties keep the earlier character. **You see:** `"aabbb"` counts a=2, b=3; best becomes `a` then `b`; returns `"b"`. `"abab"` ties at 2, returns `"a"`. `""` returns `null`.

**Java:**
```java
static Character mostFrequent(String s) {
    if (s.isEmpty()) return null;
    Map<Character, Integer> f = new LinkedHashMap<>();
    for (char c : s.toCharArray()) f.merge(c, 1, Integer::sum);
    char best = 0;
    int bestCount = 0;
    for (Map.Entry<Character, Integer> e : f.entrySet()) {
        if (e.getValue() > bestCount) {
            best = e.getKey();
            bestCount = e.getValue();
        }
    }
    return best;
}
```
**Does:** same idea with a `LinkedHashMap` so tie-breaking is deterministic. **You see:** `"aabbb"` returns `'b'`; `"abab"` returns `'a'`; `""` returns `null`.

**Edge cases:** ties, empty, spaces and case (ask), single char.

**What they check / common mistakes:** asking about ties; using `HashMap`, which makes the tie winner arbitrary; calling `reduce` on an empty array (throws in JS) without a guard.

### 6. Anagram check

**Task:** "Are two strings anagrams? `"listen"` and `"silent"` returns `true`."

**Say first:** "Ignore case and spaces? Assume letters a-z? I'll normalize both, compare lengths, then count up for one string and down for the other. O(n) beats sorting at O(n log n)."

**TypeScript:**
```typescript
function isAnagram(a: string, b: string): boolean {
  const clean = (s: string) => s.toLowerCase().replace(/[^a-z]/g, "");
  const x = clean(a);
  const y = clean(b);
  if (x.length !== y.length) return false;
  const count = new Map<string, number>();
  for (const c of x) count.set(c, (count.get(c) ?? 0) + 1);
  for (const c of y) {
    const n = count.get(c) ?? 0;
    if (n === 0) return false;
    count.set(c, n - 1);
  }
  return true;
}
```
**Does:** normalizes, counts letters of the first, and consumes them with the second; any missing letter fails. **You see:** `"Listen"` and `"Silent"` clean to `listen`/`silent`, all six counts reach zero, returns `true`. `"rat"` and `"car"` fails at `c` (count 0), returns `false`.

**Java:**
```java
static boolean isAnagram(String a, String b) {
    String x = a.toLowerCase().replaceAll("[^a-z]", "");
    String y = b.toLowerCase().replaceAll("[^a-z]", "");
    if (x.length() != y.length()) return false;
    int[] count = new int[26];
    for (int i = 0; i < x.length(); i++) {
        count[x.charAt(i) - 'a']++;
        count[y.charAt(i) - 'a']--;
    }
    for (int n : count) if (n != 0) return false;
    return true;
}
```
**Does:** counts up for `x` and down for `y` in one loop, then checks all zeros. **You see:** `"rat"`, `"car"`: r gets +1 then -1 from `y`'s `r` at the last step, c ends -1, t ends +1, returns `false`. `"listen"`, `"silent"` returns `true`.

**Edge cases:** different lengths (early return), case, spaces, empty strings (true), non-letters.

**What they check / common mistakes:** the `int[26]` trick throws `ArrayIndexOutOfBounds` for uppercase, spaces or digits unless you normalize first; say the trade-off (array is fast but assumes a-z, a map handles any characters).

### 7. Count occurrences of each word

**Task:** "Count how many times each word appears. `"to be or not to be"` returns `to=2, be=2, or=1, not=1`."

**Say first:** "Case sensitive? Split on any whitespace? One pass with a map, O(n) time, O(k) space. Same loop works for characters."

**TypeScript:**
```typescript
function countWords(sentence: string): Map<string, number> {
  const counts = new Map<string, number>();
  const t = sentence.trim();
  if (t === "") return counts;
  for (const w of t.split(/\s+/)) counts.set(w, (counts.get(w) ?? 0) + 1);
  return counts;
}
```
**Does:** trims, splits on whitespace runs, increments a count per word. **You see:** `"to be or not to be"` returns a map `{to: 2, be: 2, or: 1, not: 1}` in first-seen order. `""` returns an empty map.

**Java:**
```java
static Map<String, Integer> countWords(String sentence) {
    Map<String, Integer> counts = new LinkedHashMap<>();
    String t = sentence.trim();
    if (t.isEmpty()) return counts;
    for (String w : t.split("\\s+")) counts.merge(w, 1, Integer::sum);
    return counts;
}
```
**Does:** same loop with `merge`. **You see:** `"to be or not to be"` returns `{to=2, be=2, or=1, not=1}`; `"  "` returns `{}`.

**Edge cases:** empty, leading/trailing spaces, mixed case (`"The the"`: ask), punctuation.

**What they check / common mistakes:** skipping `trim()` (a leading space gives an empty-string key), not asking about case, using a `HashMap` and then complaining the output order is random.

### 8. Remove duplicate characters (keep order)

**Task:** "Remove repeated characters, keeping the first occurrence. `"programming"` returns `"progamin"`."

**Say first:** "Keep first occurrence, case sensitive? I'll track seen characters in a set and build the result in order. O(n) time, O(k) space."

**TypeScript:**
```typescript
function removeDuplicates(s: string): string {
  return [...new Set(s)].join("");
}
```
**Does:** a `Set` keeps unique items in insertion order. **You see:** `"programming"` gives p, r, o, g, a, m, i, n, returns `"progamin"`. `""` returns `""`.

**Java:**
```java
static String removeDuplicates(String s) {
    StringBuilder sb = new StringBuilder();
    Set<Character> seen = new HashSet<>();
    for (char c : s.toCharArray()) {
        if (seen.add(c)) sb.append(c);
    }
    return sb.toString();
}
```
**Does:** `add` returns false when the character was already present, so only first occurrences are appended. **You see:** `"programming"`: p,r,o,g added; second `r` skipped; a, m added; second `m` skipped; i, n added; last `g` skipped; returns `"progamin"`.

**Edge cases:** empty, all same (`"aaa"` returns `"a"`), case (`"aA"` keeps both), spaces.

**What they check / common mistakes:** order preservation (a bare `HashSet` loop that then iterates the set loses order); relying on `Set.add` return value.

### 9. Check if two strings are rotations

**Task:** "Is `b` a rotation of `a`? `"waterbottle"` and `"erbottlewat"` returns `true`."

**Say first:** "Lengths must match. A rotation is always a substring of the string doubled, so I check `(a + a)` contains `b`. O(n) time with a good contains, O(n) space."

**TypeScript:**
```typescript
function isRotation(a: string, b: string): boolean {
  return a.length === b.length && (a + a).includes(b);
}
```
**Does:** checks equal length, then looks for `b` in `a + a`. **You see:** `a="waterbottle"`, doubled is `waterbottlewaterbottle`, which contains `erbottlewat`, returns `true`. `"abc"` and `"acb"`: doubled `abcabc` has no `acb`, returns `false`.

**Java:**
```java
static boolean isRotation(String a, String b) {
    return a.length() == b.length() && (a + a).contains(b);
}
```
**Does:** same check. **You see:** `"waterbottle"`, `"erbottlewat"` returns `true`; `"abc"`, `"abcd"` returns `false` (length differs); `""`, `""` returns `true`.

**Edge cases:** different lengths (without the length check, `a="abab"` and `b="ab"` would wrongly pass, since `"abababab"` contains `"ab"`), empty strings, identical strings (true).

**What they check / common mistakes:** the doubled-string insight and the length guard.

### 10. String compression (run-length)

**Task:** "Compress repeated characters. `"aaaabbc"` returns `"a4b2c1"`. If the result is not shorter, return the original."

**Say first:** "Is a count of 1 written as `c1`? Single pass counting the current run and flushing when the character changes or the string ends. O(n) time, O(n) space; I'll use a builder, not `+=`."

**TypeScript:**
```typescript
function compress(s: string): string {
  if (s.length === 0) return s;
  const parts: string[] = [];
  let count = 1;
  for (let i = 1; i <= s.length; i++) {
    if (i < s.length && s[i] === s[i - 1]) {
      count++;
    } else {
      parts.push(s[i - 1] + count);
      count = 1;
    }
  }
  const out = parts.join("");
  return out.length < s.length ? out : s;
}
```
**Does:** counts a run, and when the next character differs (or the string ends at `i === s.length`) pushes character plus count. **You see:** `"aaaabbc"`: run a=4, run b=2, run c=1, joined `"a4b2c1"` (6) is shorter than 7, returns `"a4b2c1"`. `"abc"` gives `a1b1c1` (6, not shorter), returns `"abc"`.

**Java:**
```java
static String compress(String s) {
    if (s.isEmpty()) return s;
    StringBuilder sb = new StringBuilder();
    int count = 1;
    for (int i = 1; i <= s.length(); i++) {
        if (i < s.length() && s.charAt(i) == s.charAt(i - 1)) {
            count++;
        } else {
            sb.append(s.charAt(i - 1)).append(count);
            count = 1;
        }
    }
    return sb.length() < s.length() ? sb.toString() : s;
}
```
**Does:** same loop with a `StringBuilder`. **You see:** `"aaaabbc"` returns `"a4b2c1"`; `"aabb"` builds `a2b2` (4, not shorter than 4) and returns `"aabb"`; `""` returns `""`.

**Edge cases:** empty, single char (`"a"` gives `a1`, longer, returns `"a"`), no repeats, runs over 9 (`a10`), strings containing digits (ambiguous to decode, ask).

**What they check / common mistakes:** the final run (forgetting to flush after the loop; the `i <= length` trick handles it), off-by-one at `i - 1`, `+=` in a Java loop (O(n squared)), a wrong example where the compressed length equals the original.

### 11. Count vowels

**Task:** "Count the vowels in a string. `"Hello World"` returns `3`."

**Say first:** "Is `y` a vowel? Case insensitive? Single pass, check each lowercased character against `aeiou`. O(n) time, O(1) space."

**TypeScript:**
```typescript
function countVowels(s: string): number {
  let n = 0;
  for (const c of s.toLowerCase()) {
    if ("aeiou".includes(c)) n++;
  }
  return n;
}
```
**Does:** lowercases, counts characters found in `"aeiou"`. **You see:** `"Hello World"` lowercases to `hello world`; e, o, o match; returns `3`. `""` returns `0`.

**Java:**
```java
static int countVowels(String s) {
    int n = 0;
    for (char c : s.toLowerCase().toCharArray()) {
        if ("aeiou".indexOf(c) >= 0) n++;
    }
    return n;
}
```
**Does:** same check with `indexOf`. **You see:** `"Hello World"` returns `3`; `"xyz"` returns `0`.

**Edge cases:** empty, uppercase, no vowels, spaces and digits.

**What they check / common mistakes:** forgetting case; `"aeiou".includes("")` is true in JS, so never call it with an empty string (here `c` is always one character).

## Drill order

1. Palindrome check (#3): the pointer-skipping loop is the most common live ask.
2. First non-repeating character (#4): the template for every counting problem.
3. Anagram check (#6): shows the O(n) versus O(n log n) trade-off and a normalization step.
