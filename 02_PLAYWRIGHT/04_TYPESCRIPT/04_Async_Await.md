# Async/Await: Promises in Playwright

## What it is

JavaScript runs one piece of code at a time, so anything that takes time (a page load, a click, an HTTP call) returns a **Promise**: an object that stands for a result that has not arrived yet. `await` pauses the current `async` function until the Promise settles and gives you the result (or throws if it failed).

Almost every Playwright call returns a Promise. This topic solves one question: when must you wait, and what goes wrong when you do not. It runs through every layer of the framework: tests, page objects, fixtures and API helpers.

## Why it matters

Interviewers ask this because one specific mistake, the forgotten `await`, causes a large share of confusing Playwright failures, and naming it quickly shows you have debugged real suites.

- **Weak answer:** "I add await before Playwright commands."
- **Strong SDET answer adds:** what happens without `await` (the step starts but the test does not wait; intermittent failures, or an assertion that does not protect the test), the `no-floating-promises` lint rule as the systematic fix, that locators are lazy and need no `await`, the `waitForResponse` ordering trap, `forEach` with an async callback, and `Promise.all` versus `Promise.allSettled`.

## Topic breakdown

### How it works, in plain words

Calling `page.click()` does not click and then return; it **starts** the click and immediately hands back a Promise. If you write `await` in front of it, your function stops there until the click finished. If you leave `await` off, your function keeps running while the click is still in progress. The test may then move on to the next step too early, or finish before the action completes. TypeScript does not stop you, because ignoring a Promise is legal code. That is why a lint rule is needed. Locators are different: `page.getByTestId('x')` only builds a description of how to find an element, and nothing touches the page until you act on it or assert on it.

### Main subtopics, terms and exact wording

#### Promise vocabulary

| Term | Meaning |
|---|---|
| Promise | A value that will arrive later; states: pending, fulfilled, rejected |
| `async function` | A function that always returns a Promise |
| `await` | Pause until the Promise settles; gives the value or throws the rejection |
| Floating promise | A Promise that is created and not awaited, returned or caught |
| `Promise.all([...])` | Wait for all; rejects as soon as one fails |
| `Promise.allSettled([...])` | Wait for all; returns each outcome, never rejects |
| `Promise.race([...])` | Settles with whichever finishes first |
| Event loop | The single thread that runs your code between waits |

#### What needs `await` in Playwright

| Needs `await` | Does not need `await` |
|---|---|
| `page.goto`, `locator.click`, `locator.fill`, `locator.textContent` | `page.getByRole(...)`, `page.getByTestId(...)`, `page.locator(...)` (lazy locators) |
| `expect(locator).toBeVisible()` (web-first assertions) | `expect(value).toBe(...)` on a plain value (it is synchronous) |
| `request.get`, `response.json()` | Reading `response.status()` or `response.ok()` (synchronous) |
| `page.waitForResponse(...)` when you use its result | Creating a promise to await later (deliberately) |

`expect(locator).toBeVisible()` and other web-first assertions retry until they pass or time out, and they return a Promise, so they need `await` [docs: playwright.dev test-assertions]. Plain value assertions like `expect(2).toBe(2)` are synchronous. When unsure, await it.

#### Tooling that catches missing `await`

| Tool | What it does |
|---|---|
| `@typescript-eslint/no-floating-promises` | Lint error when a Promise is not awaited, returned or handled; needs type-aware linting [docs: typescript-eslint rules] |
| `eslint-plugin-playwright` `missing-playwright-await` | Playwright-specific version of the check (TODO(verify): exact rule name and whether the project uses the plugin) |

This is a **lint** error, not a compile error: `tsc` will not report it.

### When to use it, when not, trade-offs

**Use:** `await` on every action and web-first assertion; `Promise.all` for independent setup calls; `allSettled` for cleanup where one failure must not skip the rest; lint rules to enforce it.

**Do not:** `await` a locator definition (harmless but a sign of confusion), run independent API calls one after another, run page actions on the same page in parallel with `Promise.all`, or use `forEach` with an async callback.

**Trade-offs:**
- `Promise.all` is faster, but it rejects on the first failure and the other calls keep running in the background.
- `Promise.allSettled` attempts everything, but you must inspect the results yourself.
- Sequential `await` is simple and ordered, but slow for independent calls.
- A lint rule needs type-aware ESLint configuration, which is slower than plain linting.

### Worked examples and exact surface to remember

**1. The basics.**

```typescript
import { test, expect } from '@playwright/test';

test('Alex logs in', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill('user@example.com');
  await expect(page.getByTestId('welcome')).toBeVisible();
});
```

**Does:** every action and the web-first assertion are awaited, so steps run in order [docs: playwright.dev writing-tests]. **You see:** the test passes when the welcome element appears, and fails with a timeout message from `toBeVisible` if it does not.

**2. The forgotten `await` on an action.**

```typescript
test('logs in', async ({ page }) => {
  await page.goto('/login');
  page.getByLabel('Email').fill('user@example.com');       // no await
  await page.getByRole('button', { name: 'Log in' }).click();
  await expect(page).toHaveURL('/dashboard');
});
```

**Does:** starts the fill but does not wait for it; the click follows immediately. **You see:** intermittent behaviour: sometimes the fill completes first and the test passes, sometimes the click submits an empty form and the URL check fails. It looks like flakiness but is a missing keyword.

**3. The forgotten `await` on an assertion.**

```typescript
expect(page.getByTestId('total')).toHaveText('$99');   // no await
```

**Does:** starts the assertion but the test does not wait for its result. **You see:** the test can finish before the assertion completes, so a failing assertion may not fail the test where you expect (TODO(verify): the exact Playwright behaviour, such as an unhandled rejection or a later error, depends on version and timing; do not claim it "never runs"). Treat an un-awaited assertion as one that does not protect you.

**4. Locators are lazy.**

```typescript
const emailInput = page.getByTestId('email');   // no await: just a description
await emailInput.fill('user@example.com');      // the action runs and waits here
```

**Does:** builds a locator and then acts on it [docs: playwright.dev locators]. **You see:** nothing happens on the page at the first line, and the lookup happens at the second. That is why page objects can create locators in the constructor.

**5. Independent calls in parallel.**

```typescript
// sequential: each call waits for the previous one
const users    = await api.get<User[]>('/api/users');
const projects = await api.get<Project[]>('/api/projects');

// parallel: both start now
const [users2, projects2] = await Promise.all([
  api.get<User[]>('/api/users'),
  api.get<Project[]>('/api/projects'),
]);
```

**Does:** the second form starts both calls together and waits for both, so total time is about the slower call rather than the sum [docs: MDN Promise.all]. **You see:** the destructured results keep the right types. `Promise.all` rejects as soon as one call fails.

**6. `allSettled` for cleanup.**

```typescript
const results = await Promise.allSettled(ids.map(id => api.delete(`/api/items/${id}`)));
const failed = results.filter(r => r.status === 'rejected');
if (failed.length) console.warn(`${failed.length} deletions failed`);
```

**Does:** attempts every deletion even if some fail, then reports the failures. **You see:** a warning with the count of failed deletes instead of the first failure hiding the rest.

**7. Listen first, then act (`waitForResponse`).**

```typescript
// racy: the response may arrive before we start listening
await page.getByRole('button', { name: 'Save' }).click();
await page.waitForResponse('**/api/save');

// correct: start listening first, act, then await
const responsePromise = page.waitForResponse('**/api/save');
await page.getByRole('button', { name: 'Save' }).click();
const response = await responsePromise;

// equivalent, written as one expression
const [saveResponse] = await Promise.all([
  page.waitForResponse('**/api/save'),
  page.getByRole('button', { name: 'Save' }).click(),
]);
```

**Does:** registers the wait before the click so the response cannot be missed [docs: playwright.dev network, waiting for a response]. **You see:** the first form can time out on a fast API with a message like `Timeout ... exceeded while waiting for response`; the other two get the response every time. This promise is stored and awaited later on purpose, so it is not a floating promise.

**8. Loops.**

```typescript
// wrong: forEach ignores the async callback's Promise
items.forEach(async (item) => { await api.delete(`/api/items/${item.id}`); });

// in order
for (const item of items) { await api.delete(`/api/items/${item.id}`); }

// all at once, when order does not matter
await Promise.all(items.map(item => api.delete(`/api/items/${item.id}`)));
```

**Does:** the first line starts all deletions and returns immediately; the other two wait. **You see:** with `forEach`, the code after the loop runs before any deletion finished, which shows up as cleanup that did not happen.

**9. Enforce it with lint.**

```javascript
// eslint.config.mjs (flat config shape; check the typescript-eslint docs for your version)
import tseslint from 'typescript-eslint';

export default tseslint.config(
  ...tseslint.configs.recommendedTypeChecked,
  {
    languageOptions: { parserOptions: { projectService: true, tsconfigRootDir: import.meta.dirname } },
    rules: { '@typescript-eslint/no-floating-promises': 'error' },
  },
);
```

**Does:** turns on type-aware linting and makes an un-awaited Promise an error [docs: typescript-eslint no-floating-promises]. **You see:** `npx eslint .` reports `Promises must be awaited, end with a call to .catch, or end with a call to .then with a rejection handler` (TODO(verify): wording and config shape by plugin version).

### Broken -> fixed

**Trap: a missing `await` that looks like flakiness.**

```typescript
page.getByLabel('Email').fill('user@example.com');
await page.getByRole('button', { name: 'Log in' }).click();
```

**Does:** the click races the fill. **You see:** a login test that passes on some runs and fails on others, and raising timeouts does not help.

**Fixed:** `await page.getByLabel('Email').fill('user@example.com');`, and the `no-floating-promises` rule on, so the editor and CI flag the next one.

**Second trap:** `waitForResponse` after the click. Create the promise before the click and await it afterwards (example 7).

### Commands to run

```bash
npx eslint .                                   # find floating promises (with the rule on)
npx tsc --noEmit                               # types only; will NOT report a missing await
npx playwright test --repeat-each=10 login.spec.ts   # repeat a test to expose a race
npx playwright test --workers=1                # rule out parallel interference
npx playwright test --debug                    # step through with the Inspector
npx playwright test --trace on                 # record a trace to see step order
npx playwright show-trace trace.zip            # open a trace
```

**Does:** `eslint` finds the bug statically; repeating a test and the trace expose it dynamically [docs: playwright.dev test-cli, trace-viewer]. **You see:** lint lists the file and line of each un-awaited Promise; `--repeat-each=10` shows a mix of passes and failures for a racy test; the trace shows the actions in the order they actually ran.

### Manual angle

This is a pure language topic with no manual equivalent.

### Automation angle

Put the rule in the toolchain: `no-floating-promises` in lint, `tsc --noEmit` and lint as CI steps before the test run, and code review for the cases lint cannot see. Use `Promise.all` in API-assisted setup and `allSettled` in cleanup. Best level: framework helpers and fixtures, so individual tests stay simple.

### Checklist

- `@typescript-eslint/no-floating-promises` enabled as an error, type-aware.
- Every action and web-first assertion awaited.
- Locators not awaited (they are lazy).
- `waitForResponse` created before the triggering action.
- `for...of` or `Promise.all` instead of async `forEach`.
- Independent API calls combined with `Promise.all`.
- `allSettled` for cleanup.
- No parallel actions on one `page`.

### Quick revision points

- Playwright calls return Promises; `await` waits.
- Forgotten await on an action: intermittent failure that looks like flakiness.
- Forgotten await on an assertion: the test does not wait for it.
- Lint, not `tsc`, catches floating promises.
- Locators are lazy; actions and web-first assertions are awaited.
- Listen first, then click.
- `forEach(async ...)` does not wait.

### Try it (10 minutes)

1. Write a login test and remove the `await` from the `fill`; run it with `npx playwright test --repeat-each=10`.
2. Add `@typescript-eslint/no-floating-promises` as in example 9 and run `npx eslint .`.
3. Write a Save-button test that waits for a response, first click-then-wait, then listen-then-click.
4. Replace a `forEach(async ...)` delete loop with `for...of` and compare.

**You see:** a mixed pass/fail on the racy version, a lint error at the missing `await`, and a stable result once fixed. Tell Claude if one does not hold.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): a Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps.

**How I would set this up (standard practice):** `no-floating-promises` as an error in the lint step before the tests, API-assisted setup written with `Promise.all` for independent calls, cleanup with `allSettled`, and `waitForResponse` created before the click wherever a test checks a network call. Those are also good review-gate checks for AI-assisted drafts, which commonly miss an `await` (TODO(verify): do not claim this happened in the project).

TODO(verify): the resume does not state a lint setup or any async bug the team hit. The old note's "in our framework" framing, the "3 seconds versus 1 second" timings and the Java CompletableFuture comparison were removed.
TODO(practice-project): replace the standard-practice example with the real practice project.

## Answer (say this)

> Nearly every Playwright call returns a Promise, so actions and web-first assertions need await. The bug I look for first is a forgotten await: the step starts but the test does not wait for it, so it fails intermittently like a flaky test, or an assertion stops protecting the test. I prevent it with the no-floating-promises lint rule, so a floating promise is a lint error instead of a review comment. Locators are lazy and need no await. For a network check I create waitForResponse before the click and await it after, because the response can arrive before I listen.

## Common interview Q&A

### Q: What happens if you forget `await` in Playwright?

The step starts but the test does not wait for it. On an action that gives intermittent failures that look like flakiness. On an assertion the test may finish before it completes, so it can stop protecting you.

### Q: How do you prevent it?

The `@typescript-eslint/no-floating-promises` rule as an error, with type-aware linting, run in CI. `tsc` does not catch it. Review is the backup, not the main control.

### Q: Do locators need `await`?

No. A locator is a lazy description; the lookup happens when I act on it or assert on it. Actions like `click` and `fill` do need `await`.

### Q: How do you speed up several independent API calls in setup?

`Promise.all`, so they start together. I use `Promise.allSettled` in cleanup so every deletion is attempted even if one fails.

### Q: How do you verify an API call fires when a button is clicked?

Create `page.waitForResponse(...)` before the click, click, then await the stored promise. Waiting after the click can miss a fast response.

### Q: Why is `forEach(async ...)` a problem?

`forEach` ignores the Promises its callback returns, so the code after it runs before the work finishes. Use `for...of`, or `Promise.all` with `map`.

### Q: What is the difference between `Promise.all` and `Promise.allSettled`?

`all` rejects on the first failure; `allSettled` waits for everything and reports each outcome.

### Q: Can I run two actions on the same page with `Promise.all`?

I avoid it. Actions on one page are meant to run in order; parallelism belongs to independent API calls and to separate tests and workers.

## Weak areas to watch

- Answering "I just remember to await" instead of naming the lint rule.
- Awaiting locator definitions.
- Using `forEach` with async callbacks.
- Putting `waitForResponse` after the action.
- Saying `tsc` catches a missing await.
- Overclaiming exactly how an un-awaited assertion behaves.
- Presenting a standard-practice setup as a real project story.

## Key takeaway

> **A missing `await` does not fail where you expect: enforce `no-floating-promises` in lint, listen before you click, and never `forEach` an async callback.**
