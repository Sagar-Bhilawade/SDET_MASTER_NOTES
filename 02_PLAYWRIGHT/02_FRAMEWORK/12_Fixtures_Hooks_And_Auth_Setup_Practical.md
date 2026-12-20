# Fixtures, Hooks and Auth Setup: Practical Guide

## What it is

**Fixtures** hand a test the things it needs, already prepared and cleaned up afterwards. Playwright ships built-in ones (`page`, `context`, `browser`, `request`, `browserName`), and you add your own with `base.extend()`: a created user, an admin page, an API client, a test project.

**Hooks** run at fixed points around tests: `beforeAll` and `afterAll` (around a group of tests), `beforeEach` and `afterEach` (around every test in scope).

**Auth setup** is how tests get a logged-in state without logging in through the UI every time: log in once in a setup project, save the **storage state** to a file, and load it in the tests.

Together they solve repeated setup, forgotten cleanup and slow logins. They sit at the centre of a Playwright framework.

For the deeper fixture mechanics (scopes, options, `auto`) see `03_Fixtures.md`; this note is the practical guide to using fixtures, hooks and auth together.

## Why it matters

These questions show framework maturity. Anyone can write `test('login', async ({ page }) => { await page.goto('/login'); })`. A framework answer covers how all tests get authenticated state cheaply, how data is created and cleaned safely, how duplicated `beforeEach` login code is avoided, how tests stay isolated in parallel, and how UI storage state differs from API tokens.

- **Weak answer:** "Fixtures are like beforeEach, and I log in at the start of every test."
- **Strong SDET answer adds:** setup and teardown live together around `use()`, only requested fixtures run, scope follows mutability, hooks are for file-level lifecycle, storage state gives fast UI auth but skips the login journey, and API auth is a separate mechanism.

## Topic breakdown

### How it works, in plain words

A fixture is an async function with a `use` callback: code before `await use(value)` is setup, the value is what the test receives, and code after it is teardown. Playwright runs a fixture only when a test (or another fixture) names it, and still runs teardown if the test failed. Hooks are different: they are registered on a file or describe block and run for every test in scope, whether or not that test needs what the hook does. For auth, Playwright can save a logged-in browser's cookies and local storage to a JSON file with `context.storageState({ path })`, and any later test or context can start from that file with the `storageState` option, so no login steps run again. [docs: test-fixtures, auth]

### Main subtopics, terms and exact wording

#### Fixtures versus hooks

| | Hooks | Fixtures |
|---|---|---|
| Rule of thumb | File-level lifecycle | Reusable dependency |
| Setup and teardown | Two separate calls | One function around `await use()` |
| Runs for | Every test in scope | Only tests that ask for it |
| Reuse across files | Copy or helper function | Define once, import `test` |
| `beforeAll` / `afterAll` | Run once per **worker process** (and again in a new worker if the worker restarts after a failure) | Worker-scoped fixtures behave similarly |

[docs: class-test]

#### Layers of setup

| Layer | Examples | Notes |
|---|---|---|
| Built-in fixtures | `page`, `context`, `browser`, `request` | `page` is fresh per test inside an isolated context |
| Custom fixtures | `customUser1`, `apiClient`, `adminPage` | `base.extend<T>({...})` |
| Hooks | `afterEach` diagnostics, a temporary route for a describe block | Not for reusable business setup |
| Setup project | Logs in once, writes storage state | A config feature (`projects`, `dependencies`), not a fixture scope |

#### Auth building blocks

| Item | Detail |
|---|---|
| Save state | `await page.context().storageState({ path: 'playwright/.auth/user.json' })` |
| Load in config | `use: { storageState: 'playwright/.auth/user.json' }` |
| Load per block | `test.use({ storageState: 'playwright/.auth/admin.json' })` |
| No auth for one file | `test.use({ storageState: { cookies: [], origins: [] } })` |
| Run login first | Setup project plus `dependencies: ['setup']` on the browser project |
| API login | `request.post(...)`, then `request.storageState({ path })` or build a context with `extraHTTPHeaders` |
| Keep out of git | Add `playwright/.auth` to `.gitignore`; the state file can contain sensitive cookies and headers |
| Expiry | Delete or regenerate the file (it can be written under `outputDir`, which is cleared each run); in UI mode the setup project does not run by default |

[docs: auth, test-global-setup-teardown]

### When to use it, when not, trade-offs

**Use fixtures** for repeated setup (users, data, API clients, page objects) and anything that needs guaranteed cleanup. **Use hooks** when behaviour belongs to a whole file or block (attach diagnostics after each test, set a temporary route for a group). **Use storage state** for any suite where most UI tests need a logged-in user.

**Do not:** put reusable login or data creation in `beforeEach` across many files; share one mutable user across parallel tests; hide feature assertions inside a fixture; depend on UI storage state for API tests.

**Trade-offs:**
- Storage state is fast but skips the login journey, so keep separate login and logout tests with an empty state.
- Worker scope is faster but shares state; choose scope by mutability, not only by cost.
- Setup projects add a config concept to learn; the docs call project dependencies the recommended approach over `globalSetup` because they appear in the report, record traces and support fixtures.
- A saved state file can expire; the suite needs a way to regenerate it.

### Worked examples and exact surface to remember

**1. Built-in fixture.**

```typescript
import { test, expect } from '@playwright/test';

test('dashboard loads for authenticated user', async ({ page }) => {
  await page.goto('/dashboard');
  await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
});
```

**Does:** `page` is created fresh for this test inside its own context [docs: test-fixtures]. **You see:** a pass if the user is already logged in through storage state, otherwise a redirect to login.

**2. Custom fixture with setup and teardown.**

```typescript
// fixtures/users.fixture.ts
import { test as base, expect } from '@playwright/test';
import { randomUUID } from 'crypto';

type TestUser = { id: string; email: string };

export const test = base.extend<{ customUser1: TestUser }>({
  customUser1: async ({ request }, use) => {
    const response = await request.post('/api/test-users', {
      data: { name: `user-${randomUUID()}`, role: 'standard' },
    });
    expect(response.status()).toBe(201);
    const user = await response.json();

    await use(user);                                   // the test runs here

    await request.delete(`/api/test-users/${user.id}`); // teardown
  },
});
export { expect };
```

**Does:** creates a user through the API before the test and deletes it after, even if the test fails [docs: test-fixtures]. **You see:** the test receives `customUser1`; a failed create (status not 201) fails the test before its body runs. The endpoint is an example; it needs `baseURL` set in config.

**3. Using the fixture.**

```typescript
import { test, expect } from '../fixtures/users.fixture';

test('user can see own profile', async ({ page, customUser1 }) => {
  await page.goto(`/users/${customUser1.id}`);
  await expect(page.getByText(customUser1.email)).toBeVisible();
});
```

**Does:** asks for the fixture by name; only this test pays for the user creation. **You see:** a unique user per test run, so parallel tests do not collide.

**4. Test scope versus worker scope.**

```typescript
export const test = base.extend<{ testUser: User }, { referenceData: ReferenceData }>({
  testUser: async ({ request }, use) => {
    const user = await createUser(request);
    await use(user);
    await deleteUser(request, user.id);
  },

  referenceData: [async ({ request }, use) => {
    await use(await loadReferenceData(request));
  }, { scope: 'worker' }],
});
```

**Does:** `testUser` is made per test (mutable data needs isolation); `referenceData` is loaded once per worker (read-only and expensive) [docs: test-fixtures]. **You see:** the user created and deleted for every test, the reference data loaded once per worker process. `createUser`, `deleteUser` and `loadReferenceData` are your own helpers.

**5. Setup project that saves storage state.**

```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  use: { baseURL: process.env.BASE_URL },
  projects: [
    { name: 'setup', testMatch: /auth\.setup\.ts/ },
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'], storageState: 'playwright/.auth/user.json' },
      dependencies: ['setup'],
    },
  ],
});
```

```typescript
// tests/auth.setup.ts
import { test as setup, expect } from '@playwright/test';

setup('log in as the standard user', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill(process.env.TEST_USER_EMAIL!);
  await page.getByLabel('Password').fill(process.env.TEST_USER_PASSWORD!);
  await page.getByRole('button', { name: 'Log in' }).click();
  await expect(page).toHaveURL(/dashboard/);
  await page.context().storageState({ path: 'playwright/.auth/user.json' });
});
```

**Does:** the setup project runs first, logs in once and writes the state file; the browser project loads it for every test [docs: auth, test-global-setup-teardown]. **You see:** a `setup` project in the report with its own trace, then tests that open already signed in. `baseURL` is in the top-level `use` so the setup project can also call `page.goto('/login')`.

**6. Different roles with `test.use`.**

```typescript
test.describe('admin flows', () => {
  test.use({ storageState: 'playwright/.auth/admin.json' });

  test('admin can open user management', async ({ page }) => {
    await page.goto('/admin/users');
    await expect(page.getByRole('heading', { name: 'User Management' })).toBeVisible();
  });
});
```

**Does:** this block starts with the admin's saved state [docs: auth]. **You see:** the admin page opens without a login step. The setup project must also write `admin.json`.

**7. API auth fixture.**

```typescript
import { test as base, expect, APIRequestContext } from '@playwright/test';

export const test = base.extend<{ apiClient: APIRequestContext }>({
  apiClient: async ({ playwright }, use) => {
    const baseURL = process.env.BASE_URL!;
    const loginContext = await playwright.request.newContext({ baseURL });
    const loginResponse = await loginContext.post('/api/auth/login', {
      data: { username: process.env.API_USER!, password: process.env.API_PASSWORD! },
    });
    expect(loginResponse.status()).toBe(200);
    const { token } = await loginResponse.json();

    const apiClient = await playwright.request.newContext({
      baseURL,
      extraHTTPHeaders: { Authorization: `Bearer ${token}` },
    });

    await use(apiClient);

    await apiClient.dispose();
    await loginContext.dispose();
  },
});
```

**Does:** logs in over the API, builds a request context that sends the bearer token, and disposes both contexts afterwards [docs: api/class-apirequest]. **You see:** tests using `apiClient` make authenticated API calls; the login endpoint and token field are examples. UI storage state does not do this for you.

**8. A hook for file-level diagnostics.**

```typescript
test.afterEach(async ({ page }, testInfo) => {
  if (testInfo.status !== testInfo.expectedStatus) {
    await testInfo.attach('page-url', { body: page.url(), contentType: 'text/plain' });
  }
});
```

**Does:** after each test, attaches the page URL if the test did not end as expected [docs: class-testinfo]. **You see:** a `page-url` attachment in the report for failed tests only.

### Broken -> fixed

**Trap: login in `beforeEach` in every file, with one shared mutable user.**

```typescript
test.beforeEach(async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill('user@example.com');
  await page.getByLabel('Password').fill('secret');
  await page.getByRole('button', { name: 'Log in' }).click();
});
```

**Does:** logs in through the UI before every test, in every file, using the same account. **You see:** a slow suite, duplicated code, and in parallel runs collisions on the shared account's data.

**Fixed:** one setup project that logs in once and saves storage state; tests load it from config or `test.use`; per-test data comes from a fixture with unique values; a separate login test file uses an empty `storageState` to cover the login journey itself.

### Commands to run

```bash
npx playwright test                              # setup project runs first, then the rest
npx playwright test --project=setup              # run only the auth setup
npx playwright test --project=chromium           # runs setup first, because of dependencies
npx playwright test --workers=1                  # rule out parallel data collisions
npx playwright test --repeat-each=3              # stress a fixture's setup and teardown
npx playwright show-report                       # see setup and fixture steps, traces
```

**Does:** run the whole flow, only the setup, or a stressed version [docs: test-cli]. **You see:** the setup project listed first in the report; a failure that appears only with more workers points at shared state. In UI mode the setup project does not run by default, so run it manually.

### Manual angle

A manual tester signs in once per session and keeps testing, and has separate test accounts for separate roles. Storage state and role-specific state files are the automated equivalent. The login journey itself still needs its own checks.

### Automation angle

Create data through the API in fixtures, log in once per role through a setup project, keep tests independent, and keep feature assertions in the test body. Best level: API for data and token setup, UI only for the journey under test.

### Checklist

- Reusable setup is a small, single-purpose fixture, not `beforeEach`.
- Teardown sits next to setup around `use()`.
- Scope chosen by mutability (test for mutable data, worker for read-only and expensive).
- Setup project plus storage state for UI auth; one file per role.
- State files git-ignored; regeneration path known.
- Separate login and logout tests with an empty state.
- API tests have their own auth fixture.
- No business assertions hidden inside fixtures.

### Quick revision points

- Before `use()` = setup, after = teardown, and teardown runs even after a failure.
- Fixtures run only when requested; hooks run for everything in scope.
- `beforeAll` runs once per worker, not once per file overall.
- Storage state is for browser auth; API auth is separate.
- Project dependencies are a config feature, not a fixture scope.
- Fixture setup failing fails the test before its body.

### Try it (10 minutes)

1. On any demo site with a login, write `auth.setup.ts` that logs in and saves `playwright/.auth/user.json`, and add the setup project and `dependencies` in the config.
2. Run `npx playwright test` and open `npx playwright show-report`; find the setup project and a test that starts already logged in.
3. Write a custom fixture that logs a message before and after `await use(...)` and use it in two tests.
4. Add `test.use({ storageState: { cookies: [], origins: [] } })` to one file and confirm that test is logged out.

**You see:** the setup project in the report, tests starting signed in, the fixture's before and after messages per test, and the logged-out test hitting the login page.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): a Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps.

**How I would set this up (standard practice):** small fixtures with clear owners (an API-created user, an API client, page objects), a setup project that logs in once per role and writes git-ignored storage state, unique data per test, and hooks only for file-level lifecycle such as failure diagnostics.

TODO(verify): the resume says "API-assisted data setup/cleanup" and "reusable fixtures" but does not say how login is handled (storage state, setup projects, token fixtures). The old note's "Real project example" and its Playwright-track framing were removed as unsupported; do not describe your auth approach as fact until you can show it.
TODO(practice-project): replace the standard-practice example with the real practice project.
TODO(verify): the exact status of tests when `beforeAll` fails (the old note said "fail or be skipped"); read the hooks section of the current docs before answering in detail.

## Answer (say this)

> I use fixtures for reusable setup such as a created user, an API client or a page object, because setup and cleanup sit together around `await use()` and only tests that ask for a fixture pay for it. Hooks stay for file-level lifecycle. For UI authentication I log in once in a setup project, save storage state, and let tests start signed in; API tests get their own token fixture, since browser state does not authenticate API calls. The trade-off is that storage state skips the login journey, so I keep separate login tests. My Playwright framework uses reusable fixtures with API-assisted setup and cleanup.

## Common interview Q&A

### Q: What is a fixture?

A dependency Playwright prepares for a test. Built-in: `page`, `context`, `browser`, `request`. Custom ones come from `base.extend()`.

### Q: What does `await use(user)` mean?

It is the handoff. Setup before it, the test runs while it is active, teardown after it.

### Q: Test scope versus worker scope?

Test scope runs per test, for mutable data like users and orders. Worker scope runs once per worker process, for expensive read-only setup. Scope should follow mutability, not only cost.

### Q: When do you use hooks instead of fixtures?

When the behaviour belongs to a whole file or block, such as attaching diagnostics after each test. If several files need the same setup, make it a fixture.

### Q: Should login be in `beforeEach`?

Usually not: it is duplicated and slow. Use storage state from a setup project, and keep separate login tests.

### Q: How do you handle several roles?

One setup login per role, one state file per role, applied with `test.use({ storageState })` per block. For two roles in one test, two contexts.

### Q: What if the storage state expires?

Regenerate it in the setup project each run, or write it under `outputDir` which is cleared every run. For API tests, refresh the token in the API fixture.

### Q: What if fixture setup fails?

The test fails before its body, and the failure points at setup, not the product. Small fixtures with clear errors help.

### Q: Does UI storage state authenticate API calls?

Not by itself. API tests manage auth through headers or a request context, or build a request context from a login response.

### Q: What should not go in a fixture?

The feature's own assertions. Fixtures prepare; tests verify.

## Weak areas to watch

- Saying Playwright has a "project-scoped fixture": scopes are test and worker; projects are config.
- Putting all setup in `beforeEach`.
- One shared mutable user across parallel tests.
- Saying `beforeAll` runs once overall: it runs once per worker.
- Assuming storage state solves API auth.
- Committing state files, or setting `baseURL` only on the browser project so the setup project cannot use relative URLs.
- Claiming your project's auth design without the resume to back it.

## Key takeaway

> **Fixtures for reusable isolated setup, hooks for file lifecycle, storage state for fast UI auth, and a separate token fixture for API tests.**
