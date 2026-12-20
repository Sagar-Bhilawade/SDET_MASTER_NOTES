# Test Runner Features: Tags, Steps, Annotations and Soft Assertions

## What it is

These are the Playwright Test runner features that sit around the test body: **tags** (labels you filter on), **`test.step`** (named phases inside a test), **annotations** (`skip`, `fixme`, `fail`, `slow`, `only`, plus custom metadata), **soft assertions** (`expect.soft`), and scoped config with `test.describe` and `test.use`.

They solve two problems of a growing suite: finding and selecting the right tests, and reading a failure without opening the code. They sit in the execution and reporting layer, between the test files and CI.

## Why it matters

Interviewers use this topic to see whether you have worked on a suite big enough to need organisation, and whether you think about the next person reading the report.

- **Weak answer:** "I use `test()` and `describe()`, and I comment out broken tests."
- **Strong SDET answer adds:** tags with `--grep` for tiered runs, `test.step` so the report names the failing phase, `fixme` instead of commenting out (the debt stays visible), `test.fail` to notice a fixed bug, soft assertions only for independent checks, and serial mode only when truly needed.

## Topic breakdown

### How it works, in plain words

The runner reads your test files, collects every test, then filters and labels them before running. A **tag** is just text on the test (`@smoke`); `--grep` is a regular expression matched against the test title plus its tags, so selecting a tier is a filter, not a different suite. An **annotation** changes what the runner does with one test: do not run it (`skip`, `fixme`), run it and expect failure (`fail`), or give it more time (`slow`). A **step** wraps a block of actions in a named node, and the report and trace show that node, so a failure reads "failed in step X". A **soft assertion** records its failure and lets the test continue, then fails the test at the end. [docs: test-annotations, test-assertions]

### Main subtopics, terms and exact wording

#### Tags and filtering

| Item | Exact form | Notes |
|---|---|---|
| Tag on a test | `test('title', { tag: '@smoke' }, async ({ page }) => {})` | Array for several: `tag: ['@smoke', '@critical']` |
| Tag in the title | `test('full report @slow', ...)` | Tags must start with `@` |
| Tag on a group | `test.describe('Admin', { tag: '@admin' }, () => {})` | Applies to every test in the group |
| Run only matching | `--grep @smoke` (`-g`) | `--grep` is a regular expression |
| Run all except | `--grep-invert @slow` (`-G`) | |
| OR | `--grep "@smoke\|@critical"` | In PowerShell or cmd the quoting differs; see the docs |
| AND | `--grep "(?=.*@fast)(?=.*@slow)"` | Lookahead pattern from the docs |
| In config | `grep` on the config or on a project | Filter without a CLI flag |

The docs describe `--grep` and `--grep-invert`; they document no `--tag` flag. [docs: test-annotations, test-cli]

#### Annotations: does it run, what the report shows

| Annotation | Runs? | Meaning | Use |
|---|---|---|---|
| `test.skip()` | No | Not applicable here; Playwright never intends to run it | Browser or environment does not apply |
| `test.fixme()` | No | Known broken, you intend to fix it | Debt marker that stays visible |
| `test.fail()` | **Yes** | Expect it to fail; Playwright reports an error if it passes | Known bug; the suite tells you when it is fixed |
| `test.slow()` | Yes | Triples the timeout of this test | One legitimately slow test |
| `test.only()` | Only this | Everything else is not run | Local debugging; never commit it |

`test.step` is **not** an annotation. It is a reporting structure inside a test. Custom metadata is separate again: `{ annotation: { type: 'issue', description: 'JIRA-123' } }` is shown in the HTML report and does not change how the test runs; annotation types that start with `_` are hidden. [docs: test-annotations, class-test]

Conditional forms (for `skip`, `fixme`, `fail`, `slow`): `test.skip(browserName === 'firefox', 'reason')` inside a test or `beforeEach`, and `test.skip(({ browserName }) => browserName !== 'chromium', 'reason')` in a describe block. Declared (title plus body) `fixme` is not run; called at runtime, `fixme` runs the test but aborts at that call.

#### `test.step`

| Item | Detail |
|---|---|
| Signature | `await test.step(title, async () => { ... }, options?)` |
| Return value | Whatever the callback returns |
| `box: true` | Errors inside the step point to the step call site (useful inside helpers) |
| `timeout` | Default 0 (none); on expiry throws `TimeoutError` |
| Where shown | HTML report and trace viewer, as collapsible sections |

#### Soft assertions

| Item | Detail |
|---|---|
| `expect.soft(locator).toHaveText(...)` | A failure marks the test failed but execution continues |
| Custom message | `expect.soft(value, 'my message').toBe(56)` |
| Bail out early | `expect(test.info().errors).toHaveLength(0)` |
| Make a whole instance soft | `const softExpect = expect.configure({ soft: true })` |

#### Scoped config

| Item | Detail |
|---|---|
| `test.use({ ... })` | Overrides fixtures/options (storage state, viewport, locale) for a file or describe block; an error inside `beforeEach`/`beforeAll` |
| `test.describe.configure({ mode })` | `default`, `parallel` or `serial` for the enclosing scope |
| Serial | Later tests are skipped after a failure; the whole group is retried together |

### When to use it, when not, trade-offs

**Use:** tags as soon as you need more than one run tier; steps in any test longer than a few actions; `fixme` for every known-broken test; soft assertions for several independent checks on one page.

**Do not:** use soft assertions in a sequential flow (a later step depends on an earlier one, so continuing gives a cascade of meaningless errors); comment tests out; use `skip` for something broken; commit `test.only`; use serial mode as a shortcut for dependent tests.

**Trade-offs:**
- Tags only help while the team keeps the vocabulary consistent. A tag nobody maintains gives a false sense of coverage in the smoke tier.
- `test.fail()` is useful but surprises people: a fixed bug makes the suite fail until someone removes the annotation.
- Serial mode is simple but slow, and a failure skips the rest of the group. The docs say serial is not recommended and suggest isolated tests instead. [docs: test-parallel]
- Too many steps add noise; a step per meaningful phase is enough.

### Worked examples and exact surface to remember

**1. Tag a test and run a tier.**

```typescript
import { test, expect } from '@playwright/test';

test('User completes checkout', { tag: ['@smoke', '@critical'] }, async ({ page }) => {
  await page.goto('/cart');
  await page.getByRole('button', { name: 'Checkout' }).click();
  await expect(page.getByText('Order confirmed')).toBeVisible();
});
```

**Does:** labels the test with two tags [docs: test-annotations]. **You see:** `npx playwright test --grep @smoke` runs this test and skips tests without that tag.

**2. Steps in a long test.**

```typescript
test('Complete purchase flow', async ({ page }) => {
  await test.step('Add item to cart', async () => {
    await page.getByRole('button', { name: 'Add to cart' }).click();
    await expect(page.getByTestId('cart-count')).toHaveText('1');
  });

  await test.step('Enter shipping details', async () => {
    await page.getByLabel('Address').fill('1 Example Street');
    await page.getByRole('button', { name: 'Continue' }).click();
  });

  await test.step('Complete payment', async () => {
    await page.getByRole('button', { name: 'Pay' }).click();
    await expect(page.getByText('Order confirmed')).toBeVisible();
  });
});
```

**Does:** groups the actions into three named phases [docs: class-test]. **You see:** the HTML report and trace list the three steps; if payment fails, the error sits under the "Complete payment" step instead of only a line number.

**3. Steps inside a page-object method.**

```typescript
async login(email: string, password: string) {
  await test.step('Log in', async () => {
    await this.page.getByLabel('Email').fill(email);
    await this.page.getByLabel('Password').fill(password);
    await this.page.getByRole('button', { name: 'Sign in' }).click();
  }, { box: true });
}
```

**Does:** shows "Log in" as one step in the trace, and `box: true` points an error at the caller's line [docs: class-test]. **You see:** one collapsible step per call in the report.

**4. Annotations.**

```typescript
test.skip('Desktop-only layout', async ({ page }) => { /* ... */ });
test.fixme('Broken by API change, JIRA-123', async ({ page }) => { /* ... */ });

test('Known bug: total rounds wrong', async ({ page }) => {
  test.fail();                 // expect this to fail
  // ...
});

test('Large export', async ({ page }) => {
  test.slow();                 // triple the timeout for this test
  // ...
});
```

**Does:** `skip` and `fixme` are not run; `fail` runs and expects failure; `slow` triples the timeout [docs: test-annotations]. **You see:** skipped entries in the report for the first two, and an error for the `fail` test the day the bug is fixed and the test passes.

**5. Conditional skip, and custom metadata.**

```typescript
test.skip(({ browserName }) => browserName === 'webkit', 'Known Safari rendering bug');

test('Invoice total', { annotation: { type: 'issue', description: 'JIRA-4521' } }, async ({ page }) => {
  // ...
});
```

**Does:** skips the tests in this file on WebKit, and attaches an issue annotation to one test [docs: test-annotations]. **You see:** skipped tests with the reason on WebKit runs, and the issue note on the test in the HTML report.

**6. Soft assertions.**

```typescript
await expect.soft(page.getByTestId('title')).toHaveText('Dashboard');
await expect.soft(page.getByTestId('user')).toHaveText('Alex');
await expect.soft(page.getByTestId('count')).toHaveText('5');
```

**Does:** checks three independent things without stopping at the first failure [docs: test-assertions]. **You see:** the test marked failed, with every failing check listed, not only the first.

**7. Scoped config and serial mode.**

```typescript
test.describe('Admin features', () => {
  test.use({ storageState: 'playwright/.auth/admin.json' });

  test('Can delete users', async ({ page }) => { /* ... */ });
  test('Can view audit log', async ({ page }) => { /* ... */ });
});

test.describe('Order lifecycle', () => {
  test.describe.configure({ mode: 'serial' });
  test('create the order', async ({ page }) => { /* ... */ });
  test('pay for the order', async ({ page }) => { /* ... */ });
});
```

**Does:** the first block runs with an admin login state; the second runs in order and skips later tests after a failure [docs: test-parallel, class-test]. **You see:** if "create the order" fails, "pay for the order" is shown as skipped.

### Broken -> fixed

**Trap: commenting out a broken test.**

```typescript
// test('Applies discount code', async ({ page }) => { ... });   // broken, will fix later
```

**Does:** removes the test from the run and from the report. **You see:** a green board, and nobody remembers the lost coverage.

**Fixed:**

```typescript
test.fixme('Applies discount code, JIRA-123', async ({ page }) => { /* ... */ });
```

**Does:** the test is not run, but it is listed in the report as skipped. **You see:** the debt stays visible and searchable by its title.

**Second trap: soft assertions in a flow.** If step 2 depends on step 1, a failed soft check in step 1 lets step 2 run against bad state and report unrelated errors. Use a normal `expect`, or bail with `expect(test.info().errors).toHaveLength(0)`.

### Commands to run

```bash
npx playwright test --grep @smoke             # run only tests tagged @smoke
npx playwright test --grep-invert @slow       # everything except @slow
npx playwright test --grep "@smoke|@critical" # either tag
npx playwright test --list                    # list tests without running them
npx playwright test --forbid-only             # fail if a test.only is present
npx playwright test --last-failed             # re-run only the last failures
npx playwright show-report                    # open the HTML report to see steps and annotations
```

**Does:** selects, lists and checks tests from the command line [docs: test-cli]. **You see:** a changed test count in the `Running N tests` line, and steps and annotations in the opened report. In config, `forbidOnly: !!process.env.CI` makes a committed `test.only` fail the CI run.

### Manual angle

The same ideas exist in manual testing: a smoke checklist before a full regression, a "known issue" list with ticket numbers instead of silently dropped cases, and a clear failing step in a bug report. Tags and `fixme` are the automated versions of those habits.

### Automation angle

Tag by purpose and cost (`@smoke`, `@critical`, `@slow`), run the small tier on pull requests and the larger tiers on merge or on a schedule, and keep `fixme` and `fail` annotations as the visible known-issue list. Best level: this is a CI and reporting concern; tests stay UI or API as before.

### Checklist

- Agreed tag vocabulary (`@smoke`, `@critical`, `@slow`).
- CI jobs select tests by tag.
- Long tests use `test.step`.
- `fixme` instead of commented-out tests; `skip` only for "not applicable".
- `test.fail()` on known bugs so a fix is noticed.
- Soft assertions only for independent checks.
- Serial mode only for a genuinely sequential flow.
- `forbidOnly` set for CI.

### Quick revision points

- Tags filter with `--grep` and `--grep-invert` (regular expressions).
- `skip` = not applicable, `fixme` = broken (both not run), `fail` = runs and expects failure, `slow` = triple timeout.
- `test.step` is a reporting structure, not an annotation.
- Soft assertions mark the test failed but continue.
- Serial skips the rest of the group after a failure and retries the whole group together.
- `test.use` scopes options to a file or describe block.

### Try it (10 minutes)

1. On any demo site, write three tests and tag one `@smoke`, one `@slow`, one with both.
2. Run `npx playwright test --grep @smoke`, then `--grep-invert @slow`, then `--list`, and compare the lists.
3. Wrap a test's actions in three `test.step` blocks, make one assertion fail on purpose, and open `npx playwright show-report` to see which step is named.
4. Add `test.fixme(...)` to one test and `expect.soft` to two checks, and compare how the report shows them.

**You see:** different test counts per filter, a named failing step, and the `fixme` test listed as skipped.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): a Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps.

**How I would set this up (standard practice):** agree a small tag vocabulary, run the `@smoke` tier on pull requests and the full suite after merge, use `test.step` for the phases of long flows, mark every known-broken test `fixme` with a ticket id, and keep soft assertions for independent page checks only.

TODO(verify): the resume does not say whether BASES_PLAYWRIGHT uses tags, steps, `fixme` or serial mode. The old note claimed "at NielsenIQ I tag tests `@smoke` and run only those on PRs" and a `beforeAll`/`afterAll` serial pattern; both were removed as unsupported. Do not claim any of this as your own project work until it is true.
TODO(practice-project): replace the standard-practice example with the real practice project.
TODO(verify): check against the current Playwright release notes which version added the `tag` option (the docs page does not say); the old note did not name one.

## Answer (say this)

> Playwright's runner gives me tags, `test.step`, annotations and soft assertions to keep a big suite selectable and readable. I tag tests like `@smoke` and filter with `--grep`, so a pull request can run a small tier while the full suite runs later. I wrap phases in `test.step`, so the report names the failing phase, and I use `test.fixme` instead of commenting a test out, so the gap stays visible. Soft assertions suit independent checks on one page, not dependent flows. My Playwright framework runs CI-ready on Azure DevOps. The trade-off is that tags only help while the team keeps them consistent.

## Common interview Q&A

### Q: How do you decide which tests run when?

Tags plus `--grep`. A small smoke tier on pull requests for fast feedback, the full suite on merge, slow or cross-browser runs on a schedule. It costs nothing extra, unlike adding machines.

### Q: What is `test.step` for?

It names phases inside a long test, so the report and trace show which phase failed instead of only a line number. It helps most the person who did not write the test.

### Q: Difference between `skip` and `fixme`?

Both stop the test running. `skip` means not applicable here; `fixme` means known broken and needs fixing. Use `fixme` rather than commenting out, because it stays in the report.

### Q: What does `test.fail()` do?

It runs the test and expects it to fail; Playwright reports an error if it passes. So when a known bug is fixed, the suite tells you.

### Q: When would you use soft assertions?

For several independent checks on one page, to see all failures in one run. Not in a sequential flow, because later steps would report errors caused by the first failure.

### Q: Is `test.step` an annotation?

No. It is a reporting structure inside a test. Annotations decide whether or how a test runs.

### Q: Would you use serial mode?

Rarely. The docs say it is not recommended. After a failure the rest of the group is skipped, and the group retries together. Usually the tests should create their own preconditions instead.

### Q: How do you stop a committed `test.only` reaching CI?

`forbidOnly: !!process.env.CI` in config, or `--forbid-only`; the run fails if one is present.

## Weak areas to watch

- Commenting tests out instead of `fixme`.
- Using `skip` for known-broken tests (it says "not applicable", not "debt").
- Soft assertions in dependent flows.
- Calling `test.step` an annotation.
- Reaching for serial mode; and saying it "breaks sharding" without checking: the docs do not say so, so TODO(verify) before claiming it.
- Claiming tags or tiered CI at your current job without the resume to back it.

## Key takeaway

> **Tags select, steps explain, `fixme` keeps debt visible, `test.fail` notices a fix, and soft assertions are for independent checks only.**
