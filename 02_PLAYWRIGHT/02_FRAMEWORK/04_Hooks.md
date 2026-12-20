# Hooks

## What it is

Hooks are functions that Playwright Test runs at fixed points around tests: `test.beforeAll`,
`test.beforeEach`, `test.afterEach` and `test.afterAll`. They are declared at the top of a file or inside a
`test.describe` block, and they apply to the tests in that scope only.

They solve shared setup and cleanup within one file. They sit next to fixtures, which are the preferred tool for
reusable setup across files.

## Why it matters

"When do you use hooks and when fixtures?" is a standard follow-up to the fixtures question. It tests whether you
understand lifecycle, scope and cleanup, not just the names.

- **Weak answer:** "beforeEach runs before each test."
- **Strong SDET answer adds:** the four hooks and where they run (per test or per worker), that they are scoped to a file or `describe`, that `afterEach` still runs after a failure, what happens when `beforeAll` fails, and why reusable setup belongs in fixtures.

## Topic breakdown

### How it works, in plain words

The four hooks differ in how often they run. `beforeEach` and `afterEach` wrap every test in their scope, so they
get the per-test fixtures such as `page`. `beforeAll` and `afterAll` run once per worker process for the tests in
their scope, so they cannot use `page`, only worker-level fixtures such as `browser`. The hook names are on the `test`
object: `test.beforeEach(...)`, not a bare `beforeEach(...)`. Hooks are plain functions tied to a place in one file,
which is why they are good for simple local setup and poor for logic shared across the suite.

### Main subtopics, terms and exact wording

#### The four hooks

| Hook | Runs | Gets | Typical use |
|---|---|---|---|
| `test.beforeAll` | Once per worker, before the first test in scope | Worker fixtures (`browser`), `testInfo` | Seed data once, set up shared state |
| `test.beforeEach` | Before every test in scope | Test fixtures (`page`, `request`), `testInfo` | Navigate to a start page |
| `test.afterEach` | After every test in scope, even on failure | Test fixtures, `testInfo` | Per-test cleanup, attach debug data |
| `test.afterAll` | Once per worker, after the last test in scope | Worker fixtures, `testInfo` | Remove shared data |

#### Execution order

```
file starts
  beforeAll            (once per worker)
    test 1:  beforeEach -> test body -> afterEach
    test 2:  beforeEach -> test body -> afterEach
  afterAll             (once per worker)
file ends
```

Hooks inside `test.describe` run only for tests in that block. Top-level hooks apply to the whole file [docs: test-hooks].

#### Hooks versus fixtures

| | Hooks | Fixtures |
|---|---|---|
| Reuse | One file or `describe` | Across files |
| Runs | For every test in scope | Only when requested |
| Setup and teardown | Separate hooks | Together, around `use` |
| Dependencies | Manual ordering | Resolved automatically |

### When to use it, when not, trade-offs

**Use:** simple setup used by one file (go to a start page, seed one record), or a quick `afterEach` that attaches extra debug data.

**Do not:** copy the same login or data setup into many files' hooks. Move it to a fixture. For starting an app or dev server, use the `webServer` option in `playwright.config.ts`, and for one-time global preparation, use a setup project or `globalSetup`, not `beforeAll` [docs: test-webserver, test-global-setup-teardown].

**Trade-offs:**
- `beforeAll` runs again in each worker, and again after a worker restarts (for example after a failure), so it is not "once per run".
- If `beforeAll` fails, the tests in its scope are not run, so a flaky `beforeAll` hides many tests.
- Setup and cleanup in separate hooks can drift apart; a fixture keeps them together.

### Worked examples and exact surface to remember

**1. `beforeEach` for a common start point.**

```typescript
import { test, expect } from '@playwright/test';

test.beforeEach(async ({ page }) => {
  await page.goto('/dashboard');
});

test('shows the welcome heading', async ({ page }) => {
  await expect(page.getByRole('heading', { name: 'Welcome' })).toBeVisible();
});
```

**Does:** opens the dashboard before each test in the file [docs: test-hooks]. **You see:** every test starts on the dashboard without repeating `goto`.

**2. `afterEach` that uses `testInfo`.**

```typescript
test.afterEach(async ({ page }, testInfo) => {
  if (testInfo.status !== testInfo.expectedStatus) {
    await testInfo.attach('page-url', { body: page.url(), contentType: 'text/plain' });
  }
});
```

**Does:** attaches the page URL to the report when a test did not end as expected [docs: test-hooks]. **You see:** the extra attachment in the HTML report only for failing tests. `afterEach` runs after a failed test too.

**3. `beforeAll` and `afterAll` for shared data.**

```typescript
test.describe('orders', () => {
  let orderId: string;

  test.beforeAll(async ({ request }) => {
    // worker-level work; no `page` here
    const response = await request.post('/api/orders', { data: { item: 'book' } });
    orderId = (await response.json()).id;
  });

  test.afterAll(async ({ request }) => {
    await request.delete(`/api/orders/${orderId}`);
  });

  test('order is listed', async ({ page }) => {
    await page.goto(`/orders/${orderId}`);
  });
});
```

**Does:** creates one order before the group and deletes it afterwards. **You see:** one create call per worker, not one per test. Note that `request` is available in `beforeAll` here only if your Playwright version provides it as a worker-level fixture; if not, create an API context from `playwright.request` [docs: test-hooks].

### Broken -> fixed

**Trap: a bare hook name and a `page` in `beforeAll`.**

```typescript
beforeAll(async ({ page }) => {   // two mistakes
  await page.goto('/seed');
});
```

**Does:** `beforeAll` is not a global function (it is `test.beforeAll`), and `page` is a per-test fixture, so it is not available in a worker-level hook. **You see:** a reference error, or an error that the fixture is not available in `beforeAll`.

**Fixed:** use `test.beforeEach` if you need `page` for every test, or do the one-time setup in `test.beforeAll` through an API call, which needs no browser page.

**Second trap: heavy per-test setup in `beforeEach` copied across files.** Move it to a fixture (see the Fixtures note) so it lives in one place and runs only for tests that ask for it.

### Commands to run

```bash
npx playwright test tests/orders.spec.ts      # run one file
npx playwright test --workers=1               # one worker: beforeAll runs once
npx playwright test --workers=3               # beforeAll runs once per worker that picks up the file
npx playwright test --repeat-each=2           # run each test twice to see hook order and counts
```

**Does:** change worker count and repetition so you can watch hook behaviour [docs: running-tests]. **You see:** with more workers, `beforeAll` (add a `console.log`) prints once per worker, not once overall.

### Manual angle

A manual tester prepares the starting state before each case (log in, open the page) and tidies up afterwards.
`beforeEach` and `afterEach` are that routine, automated.

### Automation angle

Keep hooks to simple, local steps. Put reusable setup, data creation and anything needing guaranteed cleanup into fixtures.
Create data through the API where possible. Best level: one-time environment setup belongs in config (`webServer`,
setup project), not in a test file.

### Checklist

- Use `test.beforeEach`, not bare `beforeEach`.
- `page` only in per-test hooks; use API calls in `beforeAll`.
- Cleanup in `afterEach` or `afterAll`, or better, in a fixture.
- Do not rely on `beforeAll` running once per run.
- Hooks are scoped by file or `describe`.
- Prefer fixtures for anything reused across files.

### Quick revision points

- Four hooks: `beforeAll`, `beforeEach`, `afterEach`, `afterAll`.
- `beforeAll` and `afterAll` run per worker, not per run.
- `afterEach` runs even after failure.
- A failing `beforeAll` blocks its tests.
- Reusable setup goes in fixtures.
- Dev server goes in `webServer`, not a hook.

### Try it (10 minutes)

1. Create a file with a `console.log('beforeAll')` in `test.beforeAll`, `console.log('beforeEach')` in `test.beforeEach`, and so on, plus two tests.
2. Run it with `npx playwright test --workers=1` and read the order of the logs.
3. Run it again with `--workers=2` and see whether `beforeAll` prints more than once.
4. Make one test fail on purpose and check that `afterEach` still prints.

**You see:** the order from the diagram above, `afterEach` after a failure, and `beforeAll` counted per worker.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): a Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps.

**How I would set this up (standard practice):** reusable setup in fixtures, small file-local hooks for a start page or a debug attachment, API calls for one-time data, and the dev server in the config.

TODO(verify): whether BASES_PLAYWRIGHT uses hooks at all, and for what. The resume mentions fixtures and API-assisted setup/cleanup, not hooks. The old note said "at NielsenIQ, hooks handle only suite-level concerns" and that setup was duplicated in "50+ test files"; neither is on the resume, so they were removed.
TODO(verify): whether `request` is available inside `test.beforeAll` in your Playwright version, and the timeout that applies to `beforeAll`.
TODO(practice-project): replace the standard-practice example with the real practice project.

## Answer (say this)

> Hooks are functions that run around tests: `beforeEach` and `afterEach` wrap every test in their scope, while `beforeAll` and `afterAll` run once per worker. They are scoped to a file or `describe`, `afterEach` still runs when a test fails, and `page` is available only in the per-test hooks. I use them for small local steps, like opening a start page, and put reusable setup and cleanup in fixtures, where they live together and run only when needed. The trade-off is that hooks run for every test in scope, so hooks copied from file to file quietly turn into duplication and slow the suite down.

## Common interview Q&A

### Q: Hooks or fixtures?

Fixtures for reusable setup and cleanup across files; hooks for small, local steps in one file.

### Q: What is the difference between `beforeEach` and `beforeAll`?

`beforeEach` runs before every test and can use `page`. `beforeAll` runs once per worker for its scope and cannot use
per-test fixtures.

### Q: Does `afterEach` run when a test fails?

Yes. Use `testInfo.status` and `testInfo.expectedStatus` if you need to do something different on failure.

### Q: What happens if `beforeAll` fails?

The tests in its scope are not run, so one failing `beforeAll` can fail or skip a whole group. Keep it simple and
reliable.

### Q: Does `beforeAll` run once per run?

No, once per worker. With several workers, or after a worker restarts following a failure, it runs again.

### Q: Where do you start the dev server?

In the `webServer` option of `playwright.config.ts`, not in a hook.

### Q: Can you use `page` in `beforeAll`?

No. `page` is a per-test fixture. Use `beforeEach`, or an API call in `beforeAll`.

## Weak areas to watch

- Writing bare `beforeEach` instead of `test.beforeEach`.
- Using `page` in `beforeAll`.
- Saying `beforeAll` runs once per run.
- Copying the same setup hooks across many files.
- Starting a server in a hook instead of `webServer`.
- Cleanup that is missing when a test fails.
- Claiming how many files or tests use your hooks without a source.

## Key takeaway

> **Hooks are small file-level steps around tests (`beforeAll` and `afterAll` per worker, `beforeEach` and `afterEach` per test); anything reusable belongs in a fixture.**
