# Fixtures

## What it is

A fixture is a named piece of setup that Playwright builds for a test, hands to it, and cleans up
afterwards. A test asks for a fixture by naming it in its parameters, such as `{ page }` or `{ loginPage }`.
Playwright's built-in `page`, `context`, `browser` and `request` are fixtures too.

Fixtures solve repeated setup and forgotten cleanup. They sit at the centre of a Playwright framework, between
the tests and everything the tests need.

## Why it matters

"Fixtures versus hooks" is one of the most common Playwright framework questions, because it separates people who
write tests from people who design a suite.

- **Weak answer:** "Fixtures are like beforeEach."
- **Strong SDET answer adds:** setup and teardown live together in one function, only the fixtures a test asks for run, scope controls cost (test or worker), fixtures can depend on each other, and failure still triggers teardown.

## Topic breakdown

### How it works, in plain words

A fixture is an async function with a `use` callback. Everything before `await use(value)` is setup, the
value you pass to `use` is what the test receives, and everything after it is teardown. Playwright runs a fixture
only when a test (or another fixture) asks for it, runs teardown after the test even if the test failed, and
builds fixtures in dependency order. You create your own fixtures with `base.extend({...})`, which returns a new
`test` function that carries them. Because setup and cleanup sit side by side in one function, you cannot add one
without seeing the other.

### Main subtopics, terms and exact wording

#### Fixtures versus hooks

| | `beforeEach` / `afterEach` | Fixtures |
|---|---|---|
| Setup and teardown | Written in two separate places | Together, around `await use()` |
| Runs | For every test in scope | Only for tests that ask for it |
| Reuse | Copied or shared in a describe block | Defined once, imported anywhere |
| Dependencies | Manual ordering | Playwright resolves them |
| Parameters | Not available | Can be options set in config |

#### Scope

| Scope | Runs | Use for |
|---|---|---|
| `test` (default) | Once per test | Fresh state: a new user, a logged-in page |
| `worker` | Once per worker process | Expensive shared setup: a DB connection, a server |

A worker-scoped fixture cannot depend on a test-scoped one. A test-scoped fixture can use a worker-scoped one [docs: test-fixtures].

#### Fixture options

| Option | What it does |
|---|---|
| `{ scope: 'worker' }` | Share across tests in a worker |
| `{ auto: true }` | Run for every test even if not requested (automatic fixture) |
| `{ option: true }` | Let a value be set in `playwright.config.ts` per project |
| `{ timeout: ... }` | Give a slow fixture its own timeout |
| `{ box: true }` | Hide the fixture's internal steps in reports |

Project dependencies (a `setup` project that runs first) are a config feature, not a fixture scope.

### When to use it, when not, trade-offs

**Use:** repeated setup (login, test data, API clients, page objects), anything needing guaranteed cleanup.

**Do not:** put one-off logic used by a single test into a shared fixture, or build one giant fixture that does everything. Keep fixtures small and single-purpose, and compose them.

**Trade-offs:**
- A hidden automatic fixture (`auto: true`) can surprise readers, so use it sparingly.
- Worker scope is faster but shares state; tests must not mutate it in ways that affect each other.
- Fixtures add a learning curve for people used to hooks.

### Worked examples and exact surface to remember

**1. A custom fixture with setup and teardown.**

```typescript
// fixtures/api.fixture.ts
import { test as base } from '@playwright/test';

type Fixtures = { createdUser: { id: string; email: string } };

export const test = base.extend<Fixtures>({
  createdUser: async ({ request }, use) => {
    const response = await request.post('/api/users', { data: { email: 'user@example.com' } });
    const user = await response.json();     // setup
    await use(user);                        // the test runs here
    await request.delete(`/api/users/${user.id}`); // teardown
  },
});
export { expect } from '@playwright/test';
```

**Does:** creates a user through the API before the test and deletes it afterwards [docs: test-fixtures]. **You see:** the test receives `createdUser` ready to use, and the delete runs after the test, whether it passed or failed.

**2. A fixture that hands over a logged-in page object.**

```typescript
import { test as base, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

export const test = base.extend<{ loginPage: LoginPage }>({
  loginPage: async ({ page }, use) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login('user@example.com', 'password123');
    await use(loginPage);
  },
});

test('user sees dashboard', async ({ loginPage, page }) => {
  await expect(page).toHaveURL(/dashboard/);
});
```

**Does:** this fixture depends on the built-in `page` fixture, and the test uses it by name. **You see:** the test starts already logged in, with no setup lines.

**3. A worker-scoped fixture.**

```typescript
export const test = base.extend<{}, { sharedDb: DatabaseClient }>({
  sharedDb: [async ({}, use) => {
    const db = await connectDatabase();
    await use(db);
    await db.close();
  }, { scope: 'worker' }],
});
```

**Does:** connects once per worker and closes after the worker's last test; the second type argument declares worker fixtures [docs: test-fixtures]. **You see:** the connection is opened once per worker, not once per test.

**4. Combining fixtures from several files.**

```typescript
import { mergeTests } from '@playwright/test';
import { test as apiTest } from './api.fixture';
import { test as authTest } from './auth.fixture';

export const test = mergeTests(apiTest, authTest);
```

**Does:** merges two `test` objects so a test can use fixtures from both [docs: test-fixtures]. **You see:** one `test` you import everywhere.

**5. An option fixture set per project.**

```typescript
// fixture file
export const test = base.extend<{ role: string }>({
  role: ['user', { option: true }],
});
// playwright.config.ts
projects: [{ name: 'admin', use: { role: 'admin' } }]
```

**Does:** gives `role` a default and lets a project override it. **You see:** the same test runs as `admin` under the `admin` project.

### Broken -> fixed

**Trap 1: passing a `test` object to `extend`.**

```typescript
export const authenticatedUser = base.extend({ /* fixtures */ });
const test = base.extend(authenticatedUser); // wrong
```

**Does:** `extend` takes an object of fixtures, but `authenticatedUser` is already a `test` function. **You see:** type errors or fixtures not found.

**Fixed:** export the extended `test` directly (`export const test = base.extend({...})`) and import that `test` in specs, or combine several with `mergeTests`.

**Trap 2: cleanup written in an `afterEach` hook.** If setup creates data in a fixture but cleanup lives in a separate hook, one can be changed without the other, and a failed setup may leave data behind. Put cleanup after `await use()` in the same fixture.

### Commands to run

```bash
npx playwright test                               # run all tests
npx playwright test tests/profile.spec.ts         # run one file
npx playwright test --workers=1                   # one worker, see worker fixture run once
npx playwright test --workers=4                   # several workers, worker fixtures run per worker
```

**Does:** control how many workers run, so you can see worker-scope behaviour [docs: running-tests]. **You see:** with more workers, a worker-scoped fixture's setup runs once for each worker.

### Manual angle

Manual testers prepare data and state before a test and clean up after. Fixtures are that same
preparation and cleanup made repeatable and guaranteed.

### Automation angle

Set up data through the API in fixtures, keep UI steps for the behaviour being tested, and let teardown remove
what the fixture created. Best level: fixtures wrap anything needed by many tests (auth, data, clients).

### Checklist

- Setup and teardown in one fixture.
- One fixture per concern; compose small ones.
- Right scope: test for fresh state, worker for expensive shared setup.
- Teardown after `await use()`.
- Use `mergeTests` to combine fixture files.
- Avoid `auto: true` unless every test truly needs it.

### Quick revision points

- Before `use` is setup, after `use` is teardown.
- Fixtures are lazy: only the ones a test asks for run.
- Teardown still runs when a test fails.
- Test scope by default, worker scope on request.
- Project dependencies are config, not a fixture scope.
- Worker fixtures cannot depend on test fixtures.

### Try it (10 minutes)

1. Write a fixture `createdUser` (or any simple data object) with setup, `await use(...)` and a teardown that logs a message.
2. Use it in one test and leave another test without it. Run both with `npx playwright test`.
3. Make the first test fail on purpose and check that the teardown message still appears.
4. Turn it into a worker fixture with `{ scope: 'worker' }` and run with `--workers=2`.

**You see:** the fixture runs only for the test that asks for it, teardown still runs on failure, and a worker fixture's setup runs once per worker.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): a Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps.

**How I would set this up (standard practice):** a data fixture that creates records through the API and deletes them in teardown, a login fixture handing over a page object, worker scope only for expensive shared setup.

TODO(verify): the exact fixtures used in BASES_PLAYWRIGHT. The resume says reusable fixtures and API-assisted setup/cleanup, but not their names or scopes. The old note said "50+ tests use the same login fixture" and showed DatabaseClient fixtures; neither is on the resume, so they were removed.
TODO(practice-project): replace the standard-practice example with the real practice project.

## Answer (say this)

> A fixture is setup and teardown in one function: code before `await use()` prepares something, the test receives it by name, and code after cleans up, even when the test fails. Fixtures are lazy, so only the ones a test asks for run, and scope decides the cost: test scope for fresh state, worker scope for expensive shared setup. I use them for API-created data, logged-in pages and page objects, instead of copying hooks into every file. In my Playwright framework, reusable fixtures and API-assisted setup keep tests short. The trade-off is a learning curve for people used to hooks.

## Common interview Q&A

### Q: Why fixtures instead of `beforeEach`?

Setup and teardown live together, fixtures are reusable across files, they only run when requested, and
dependencies are resolved for you. Hooks run for every test in scope and keep setup and cleanup apart.

### Q: What is the difference between test and worker scope?

Test scope builds the fixture per test, so state is fresh. Worker scope builds it once per worker process, which
saves time on expensive setup but means tests share it.

### Q: How does cleanup work?

Code after `await use()` runs after the test finishes, including when the test fails.

### Q: Can fixtures depend on other fixtures?

Yes. A fixture lists the fixtures it needs in its parameters, and Playwright builds them in order. A worker
fixture cannot depend on a test-scoped one.

### Q: What is an automatic fixture?

One declared with `{ auto: true }` that runs for every test without being requested, such as a fixture that
collects logs. I use it sparingly because it is invisible in the test.

### Q: How do you run the same test as different roles?

Either project config with per-project options or storage states per role, or a data-driven loop. One fixture
does not run twice by itself; the test definition or config creates the variations.

### Q: Where do fixtures go when there are many files?

In a fixtures folder, with one exported `test` per area and `mergeTests` to combine them into one.

## Weak areas to watch

- Saying "fixtures are like beforeEach" and stopping there.
- Passing a fixture-extended `test` to `extend` again instead of using `mergeTests`.
- One giant fixture doing auth, data and database together.
- Using worker scope for state that tests change.
- Putting cleanup in a separate hook instead of after `await use()`.
- Calling project dependencies a fixture scope.
- Claiming exact counts (tests per fixture) not in your verified metrics.

## Key takeaway

> **A fixture keeps setup and teardown together, runs only when asked for, and cleans up even on failure; choose test or worker scope for the cost you need.**
