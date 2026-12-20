# TypeScript / JS Idioms & Gotchas — Drill Sheet

Cover everything under each "Question", answer it aloud, then check the answer and the broken -> fixed pair. Finish with the idioms table until you can type each line without looking. All "You see" lines are hand-traced, not run.

## Gotchas

### 1. The forgotten `await`

**Question:** What is wrong with `page.click('#submit');` followed by `await expect(page).toHaveURL(/dashboard/);`?

**Answer:** Every Playwright action returns a promise. Without `await`, the test moves on before the click finishes, so it races, and a failed click becomes an unhandled rejection. Turn on the `@typescript-eslint/no-floating-promises` lint rule and narrate each `await` in a live round.

```typescript
import { Page, expect } from '@playwright/test';

// broken
async function login(page: Page) {
  page.click('#submit');                        // floating promise
  await expect(page).toHaveURL(/dashboard/);
}

// fixed
async function loginFixed(page: Page) {
  await page.click('#submit');
  await expect(page).toHaveURL(/dashboard/);
}
```
**Does:** clicks submit, then asserts the URL. **You see:** broken starts the click without waiting, so the assertion can begin before the click completes (order-dependent flake); fixed finishes the click first.

**What they check:** async correctness is the first thing a Playwright interviewer reads in your code. See [Async/Await](../../02_PLAYWRIGHT/04_TYPESCRIPT/04_Async_Await.md).

### 2. `forEach` with `async`

**Question:** Why does `items.forEach(async i => await work(i))` not wait?

**Answer:** `forEach` ignores the promises its callback returns, so code after it runs while the work is still pending. Use `for...of` with `await` (sequential) or `await Promise.all(items.map(...))` (parallel).

```typescript
const sleep = (ms: number) => new Promise<void>((r) => setTimeout(r, ms));
const log: number[] = [];
async function work(i: number) {
  await sleep(10);
  log.push(i);
}

async function demo() {
  // broken
  [1, 2].forEach(async (i) => await work(i));
  console.log(log.length);                // before any work finished

  // fixed
  for (const i of [3, 4]) await work(i);  // or: await Promise.all([3, 4].map(work));
  console.log(log.length);
}
```
**Does:** runs async work over an array. **You see:** the first `console.log` prints `0` (both callbacks are still waiting on `sleep`); after the fixed loop the second prints `4` (the loop awaited items 3 and 4, and the two earlier timers had fired by then).

**What they check:** you know `forEach` does not await and can name both fixes and the sequential vs parallel trade-off.

### 3. `==` vs `===`

**Question:** What do `0 == ''`, `'0' == false` and `null == undefined` give?

**Answer:** All `true` — `==` coerces types by rule. `===` does not coerce, so `0 === ''` is `false`. Always use `===`; the one defensible `==` is `x == null` for "null or undefined", and being explicit is clearer.

```typescript
// broken
const a = 0 == '';          // true
const b = '0' == false;     // true

// fixed
const a2 = 0 === '';        // false
const x: unknown = undefined;
const empty = x === null || x === undefined;   // explicit, true here
```
**Does:** compares across types. **You see:** broken gives `true`, `true` in plain JS (TypeScript itself rejects these two literal comparisons as "no overlap", which is another reason to type your data); fixed gives `false`.

**What they check:** you know coercion exists and avoid it by default.

### 4. `??` vs `||`

**Question:** `const count = input || 10` — what is `count` when `input` is `0`?

**Answer:** `10`. `||` falls back on any falsy value (`0`, `''`, `false`, `NaN`); `??` falls back only on `null`/`undefined`. In test data, 0 and empty string are often valid.

```typescript
const input = 0;

// broken
const count = input || 10;      // 10

// fixed
const count2 = input ?? 10;     // 0
```
**Does:** applies a default. **You see:** broken `10`; fixed `0`.

**What they check:** a real, quiet bug source in config and test-data defaults.

### 5. Default `.sort()`

**Question:** What does `[10, 2, 1].sort()` return?

**Answer:** `[1, 10, 2]` — the default sort converts elements to strings and compares them lexically. Pass a comparator for numbers. Note `sort` also mutates the array.

```typescript
// broken
const bad = [10, 2, 1].sort();

// fixed
const ok = [10, 2, 1].sort((a, b) => a - b);
```
**Does:** sorts numbers. **You see:** broken `[1, 10, 2]`; fixed `[1, 2, 10]`.

**What they check:** you do not trust defaults and know `sort` is in place.

### 6. `for...in` vs `for...of`

**Question:** What does `for (const i in [10, 20, 30])` give you?

**Answer:** The keys as strings: `"0"`, `"1"`, `"2"`. `for...of` gives the values. Use `for...in` only for object keys.

```typescript
const arr = [10, 20, 30];

// broken
for (const i in arr) console.log(i);     // "0", "1", "2"

// fixed
for (const v of arr) console.log(v);     // 10, 20, 30
```
**Does:** loops an array. **You see:** broken prints the strings `0 1 2`; fixed prints `10 20 30`.

**What they check:** basic iteration semantics.

### 7. Shallow copy

**Question:** After `const copy = { ...orig }; copy.inner.n = 2;` what is `orig.inner.n`?

**Answer:** `2`. Spread copies one level; nested objects are still shared. Use `structuredClone(orig)` (Node 17+) for a deep copy.

```typescript
const orig = { inner: { n: 1 } };

// broken
const copy = { ...orig };
copy.inner.n = 2;                 // orig.inner.n is now 2

// fixed
const deep = structuredClone(orig);
deep.inner.n = 3;                 // orig.inner.n stays 2
```
**Does:** copies then mutates a nested value. **You see:** after broken, `orig.inner.n` is `2`; after fixed, changing `deep` leaves `orig.inner.n` at `2`.

**What they check:** reference vs value, and tests that corrupt shared fixture data.

### 8. `as T` is not validation

**Question:** Does `const user = data as User` check that `data` is a `User`?

**Answer:** No. It is a compile-time assertion with zero runtime check; a wrong payload crashes later. For external data, narrow with a type guard or a schema.

```typescript
interface User { id: number; name: string }

function isUser(x: unknown): x is User {
  if (typeof x !== 'object' || x === null) return false;
  const o = x as Record<string, unknown>;
  return typeof o.id === 'number' && typeof o.name === 'string';
}

const data: unknown = JSON.parse('{"id":1}');

// broken
const bad = data as User;
bad.name.toUpperCase();           // TypeError: name is undefined

// fixed
if (!isUser(data)) throw new Error('unexpected user payload');
data.name.toUpperCase();
```
**Does:** reads an API-style payload missing `name`. **You see:** broken throws `TypeError` at runtime although it compiled; fixed throws the clear `unexpected user payload` error before touching `name`.

**What they check:** the type system vanishes at runtime; senior engineers validate at the boundary.

### 9. `any` vs `unknown`

**Question:** Why prefer `unknown` to `any`?

**Answer:** `any` switches checking off; `unknown` forces you to narrow before use.

```typescript
// broken
const a: any = 'text';
a.toFixed();                       // compiles, crashes at runtime

// fixed
const u: unknown = 'text';
if (typeof u === 'number') u.toFixed();   // only compiles inside the narrowed branch
```
**Does:** calls a number method on a string. **You see:** broken compiles and throws `TypeError` at runtime; fixed does not run `toFixed` and `u.toFixed()` outside the `if` would be a compile error.

**What they check:** you treat type escapes as debt.

### 10. A plain object as a counter

**Question:** What can go wrong with `counts[w] = (counts[w] || 0) + 1` on `const counts: Record<string, number> = {}`?

**Answer:** Inherited keys. For `w = 'constructor'`, `counts[w]` is already the `Object` function, so the "count" becomes a garbage string. Use a `Map` (or `Object.create(null)`).

```typescript
// broken
const counts: Record<string, number> = {};
counts['constructor'] = (counts['constructor'] || 0) + 1;

// fixed
const freq = new Map<string, number>();
freq.set('constructor', (freq.get('constructor') ?? 0) + 1);
```
**Does:** counts the word "constructor". **You see:** broken stores a string starting with `function Object`; fixed stores `1`.

**What they check:** frequency-count correctness on hostile input, and `Map` as the default counter.

### 11. Floating point

**Question:** What does `0.1 + 0.2 === 0.3` give?

**Answer:** `false`; the sum is `0.30000000000000004`. Compare with a tolerance, or keep money in integer units (paise/cents).

```typescript
// broken
const eq = 0.1 + 0.2 === 0.3;

// fixed
const close = Math.abs(0.1 + 0.2 - 0.3) < Number.EPSILON;
```
**Does:** compares two doubles. **You see:** broken `false`; fixed `true`.

**What they check:** you do not assert exact float equality in tests.

### 12. `map(parseInt)`

**Question:** What does `['1','2','3'].map(parseInt)` return?

**Answer:** `[1, NaN, NaN]`. `map` passes `(value, index)`, so `parseInt` gets the index as the radix: `parseInt('2', 1)` and `parseInt('3', 2)` are `NaN`. Pass `Number` or wrap it.

```typescript
// broken
const bad = ['1', '2', '3'].map(parseInt);

// fixed
const ok = ['1', '2', '3'].map(Number);
const ok2 = ['1', '2', '3'].map((s) => parseInt(s, 10));
```
**Does:** converts strings to numbers. **You see:** broken `[1, NaN, NaN]`; fixed `[1, 2, 3]`.

**What they check:** callback argument order: `map` passes (value, index, array), so point-free callbacks can misfire.

## Idioms to know cold

| Task | One line |
|------|----------|
| transform / keep / fold | `arr.map(x => x * 2)` · `arr.filter(x => x > 5)` · `arr.reduce((acc, x) => acc + x, 0)` |
| find / test | `arr.find(x => x.id === 3)` · `arr.some(...)` · `arr.every(...)` · `arr.includes(5)` |
| numeric sort | `arr.sort((a, b) => a - b)` |
| string sort | `arr.sort((a, b) => a.localeCompare(b))` |
| dedupe | `[...new Set(arr)]` |
| count with a Map | `for (const c of s) freq.set(c, (freq.get(c) ?? 0) + 1)` |
| group into lists | `(groups[key] ??= []).push(value)` |
| most frequent | `[...freq.entries()].reduce((a, b) => (b[1] > a[1] ? b : a))[0]` |
| object helpers | `Object.entries(obj)` · `Object.keys(obj)` · `Object.values(obj)` · `Object.fromEntries(pairs)` |
| safe access + default | `user?.address?.city ?? 'n/a'` |
| last element | `arr.at(-1)` |
| range 0..n-1 | `Array.from({ length: n }, (_, i) => i)` |
| parallel async | `const [x, y] = await Promise.all([fetchX(), fetchY()])` |
| sequential async | `for (const item of items) await work(item)` |
| click then wait for response | `await Promise.all([page.waitForResponse('**/api/orders'), page.click('#save')])` |
| generic helper | `function first<T>(arr: T[]): T \| undefined { return arr[0]; }` |
| derive types | `Partial<User>` (update payload) · `Pick<User, 'id'>` · `Omit<User, 'id'>` · `Record<string, number>` |
| data shape | `interface User { id: number; name: string }` |
| narrow before use | `if (typeof v === 'string') v.trim()` |

Rules of thumb: `===` always, `??` when 0 or `''` are valid, a comparator on every numeric `.sort()`, and `as T` is a cast, never a check.
