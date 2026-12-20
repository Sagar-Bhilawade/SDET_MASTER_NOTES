# Live Coding: Approach and the 5-Step Method

Method note for any live-coding problem. Read it once, then run the five steps on every problem in the sibling files ([strings](02_String_Problems.md), [arrays](03_Array_And_Collection_Problems.md), [counting/maps](04_Counting_And_Map_Problems.md)). Practice by covering the answer, solving aloud in 5-10 minutes, then comparing.

## The 5-step method

### 1. Restate
Say the task back in one sentence and confirm it.
> "So I return the first character that appears exactly once, and I return null if none does. Right?"

### 2. Ask about inputs
Ask before typing. Empty or null input, case, whitespace, duplicates, negatives, size, and what to return when there is no answer.
> "Is 'A' the same as 'a'? What should I return for an empty string?"

### 3. State the approach and complexity
Name the data structure, the passes, and the Big-O before writing code.
> "One pass to count with a map, one pass to find the first count of 1. O(n) time, O(k) space."

### 4. Code while narrating
Say what each block does as you write it. If stuck, say the brute force and the bottleneck aloud.
> "Now the counting loop: merge adds one to the existing count, or starts at one."

### 5. Test by hand
Trace one small real input line by line, then run your edge-case list against the code.
> "For 'swiss': s=3, w=1, i=1. Second pass hits 'w' first, so it returns 'w'. Empty string returns null."

## Say-it-aloud script

Use this as a skeleton and swap in the problem:

1. "Let me restate it: I take X and return Y. Correct?"
2. "A few questions: can the input be empty or null? Is it case sensitive? What do I return when there is no answer?"
3. "My first idea is the brute force: nested loops, O(n squared). The bottleneck is the repeated search."
4. "I can fix that with a map/set so each lookup is O(1). That gives O(n) time and O(n) space."
5. "I'll write it now. First the setup, then the loop, then the return."
6. "Let me trace [small example]. After step one the state is ... and the result is ..."
7. "Edge cases: empty returns ..., single item returns ..., duplicates return ... "
8. "If I had more time I would add tests for those cases, and I could cut space with two pointers if the input is sorted."

## Complexity cheat lines

| Pattern | Say |
|---------|-----|
| Single loop | "O(n) time, O(1) space" |
| Loop plus map or set | "O(n) time, O(k) space where k is distinct items" |
| Nested loops | "O(n squared) time, fine as a starting point" |
| Sort first | "O(n log n) for the sort, dominates the rest" |
| Two pointers on sorted data | "O(n) time, O(1) extra space" |
| Binary search on sorted data | "O(log n)" |
| String `+=` in a loop (Java) | "O(n squared) because each step copies; use StringBuilder for O(n)" |
| Map get/put | "O(1) average" |

## Common mistakes

- Coding in silence. The narration is part of what is graded.
- Skipping the input questions and the final hand trace.
- Saying "done" when the code compiles, without tracing a small input.
- Returning a sentinel such as `Integer.MIN_VALUE` or `-1` that can also be a valid answer; ask what to return instead.
- Using a plain `HashMap` or `HashSet` when order matters; use `LinkedHashMap`/`LinkedHashSet` (JS `Map`/`Set` already keep insertion order).
- Comparing boxed Java values with `==` instead of `.equals()`.
- Over-engineering. Clean and correct beats clever.
- Panic-editing when a bug shows up. Say "let me trace where it diverges" and walk the input.
- Practicing only in an IDE. Use a plain editor, no autocomplete, to match the round.

## Drill order

1. Run all 5 steps aloud on "first non-repeating character" ([strings](02_String_Problems.md) #4).
2. Run them on Two Sum ([arrays](03_Array_And_Collection_Problems.md) #1), stating brute force then the map.
3. Run them on Group Anagrams ([counting/maps](04_Counting_And_Map_Problems.md) #8) and finish with the edge-case list.
