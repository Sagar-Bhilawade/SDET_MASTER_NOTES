# Authentication and Storage State

## What it is

Storage state is a JSON snapshot of a browser context's cookies and `localStorage`, saved to a file. Authentication
reuse means logging in once, saving that snapshot, and starting every test with it already loaded, so the tests begin
logged in without repeating the login steps.

It solves slow, flaky and repeated logins. It sits between the framework setup (a setup project or fixture) and the
tests, and it is one of the most common Playwright framework topics.

## Why it matters

Auth handling shows whether you can make a suite fast and stable. A login through the UI before every test costs time on
every test and adds one more thing that can fail.

- **Weak answer:** "I log in at the start of each test."
- **Strong SDET answer adds:** a setup project that logs in once and saves state, how projects load it with `storageState`, one file per role, keeping the file out of git, how to test the login page itself, and what to do when a session expires or tests change the account.

## Topic breakdown

### How it works, in plain words

A browser stays logged in because of cookies and local storage. Playwright can read those out of a context after a
login (`context.storageState({ path })`) and put them back into a fresh context (the `storageState` option). So you
log in once in a **setup** test, save the file, and tell the real tests to start from it. Each test still gets its own
fresh browser context, so tests stay isolated, but each context begins with the saved session. The setup test runs first
because the project that needs it declares a `dependencies` link to the setup project.

### Main subtopics, terms and exact wording

#### Pieces of the pattern

| Piece | Role |
|---|---|
| Setup project | A project whose only job is to log in and save state; matched by `testMatch` |
| `dependencies: ['setup']` | Makes the main project wait for the setup project to pass |
| `use: { storageState: 'path' }` | Starts every test context with the saved session |
| `context.storageState({ path })` | Writes cookies and local storage to a file |
| `request.storageState({ path })` | Does the same after an API login (no browser) |
| State file | Secret: contains session cookies |

#### What is saved

| Saved | Not saved by default |
|---|---|
| Cookies | `sessionStorage` (handle with an init script if the app needs it) |
| `localStorage` per origin | Anything created after the snapshot |
| IndexedDB (only with `indexedDB: true` in newer versions) | Server-side session changes |

#### Choices for several users or roles

| Need | Approach |
|---|---|
| Different roles | One state file per role, each loaded by a project or `test.use` |
| Test the login page | Override state to empty for that test |
| Tests that change the account | One account per worker, or API-created users per test |
| Session expires mid-run | Setup runs again each run; use shorter tests or re-auth in a fixture |

### When to use it, when not, trade-offs

**Use:** any suite where most tests need a logged-in user.

**Do not:** reuse one shared account for tests that change that account's data in parallel, and do not commit the state file.

**Trade-offs:**
- Reusing state is fast, but if tests modify the shared account they can interfere with each other.
- It does not test the login flow itself; keep a few separate login tests.
- State can go stale (expired token), so it is regenerated each run, not kept for weeks.

### Worked examples and exact surface to remember

**1. The setup test.**

```typescript
// tests/auth.setup.ts
import { test as setup, expect } from '@playwright/test';
import path from 'path';

const authFile = path.join(__dirname, '../playwright/.auth/user.json');

setup('authenticate', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill(process.env.TEST_USER_EMAIL!);
  await page.getByLabel('Password').fill(process.env.TEST_USER_PASSWORD!);
  await page.getByRole('button', { name: 'Log in' }).click();
  await expect(page).toHaveURL(/dashboard/);
  await page.context().storageState({ path: authFile });
});
```

**Does:** logs in through the UI once and writes the session to `playwright/.auth/user.json` [docs: auth]. **You see:** the JSON file appears with `cookies` and `origins` entries after the setup test passes. Credentials come from environment variables, never from the test file.

**2. The config that wires it up.**

```typescript
// playwright.config.ts
projects: [
  { name: 'setup', testMatch: /auth\.setup\.ts/ },
  {
    name: 'chromium',
    use: { ...devices['Desktop Chrome'], storageState: 'playwright/.auth/user.json' },
    dependencies: ['setup'],
  },
],
```

**Does:** runs `setup` first and loads its file into every chromium test [docs: auth]. **You see:** the `setup` test runs before everything else, and the other tests open already logged in.

**3. Keep the file out of git.**

```
# .gitignore
playwright/.auth/
```

**Does:** stops the session file from being committed. **You see:** `git status` does not list the state file.

**4. One role per file, and a test without login.**

```typescript
// a test file that needs the admin role
test.use({ storageState: 'playwright/.auth/admin.json' });

// a test file that must start logged out
test.use({ storageState: { cookies: [], origins: [] } });
```

**Does:** overrides the project's state for one file; the second form starts with an empty session [docs: auth]. **You see:** the admin file opens as admin, and the logged-out file lands on the login page.

**5. Logging in by API instead of the UI.**

```typescript
setup('authenticate via API', async ({ request }) => {
  await request.post('/api/login', {
    data: { email: process.env.TEST_USER_EMAIL, password: process.env.TEST_USER_PASSWORD },
  });
  await request.storageState({ path: 'playwright/.auth/user.json' });
});
```

**Does:** logs in with an API call and saves the cookies [docs: auth]. **You see:** a faster setup that does not open a browser.

### Broken -> fixed

**Trap: one state file path for every browser project.**

```typescript
// setup always saves '.auth/chromium.json', but the firefox project loads '.auth/firefox.json'
```

**Does:** the file the project loads is never created. **You see:** firefox tests fail with a missing file error or start logged out.

**Fixed:** save and load the same file. With one setup project and one file, load it from every browser project; with a file per browser or role, have the setup create each one.

**Second trap: logging in before every test "to be safe".** It adds time and a failure point to every test. Log in once in setup, and keep only a few dedicated tests for the login page.

### Commands to run

```bash
npx playwright test                         # setup runs first, then the dependent project
npx playwright test --project=setup         # run only the setup project
npx playwright test --project=chromium      # also runs setup, because of dependencies
npx playwright codegen --save-storage=auth.json   # record a login and save its state
npx playwright codegen --load-storage=auth.json   # start recording already logged in
```

**Does:** run setup alone or with the tests, and use codegen to create or reuse a state file [docs: codegen]. **You see:** the state file is created or refreshed on each full run.

### Manual angle

A manual tester logs in once, then works through many cases in the same session, and logs out only to test login or
logout. Storage state gives automated tests the same "already logged in" starting point.

### Automation angle

Log in through the API where possible, because it is faster and avoids the UI. Keep a few UI tests for login, logout and
error messages. Best level: auth setup in a setup project, role files for permissions tests, API-created data for tests
that change the account.

### Checklist

- A setup project and `dependencies` in the config.
- The state file path in `.gitignore`.
- Credentials from environment variables, never in code.
- One state file per role.
- Separate tests for login and logout.
- A plan for sessions that expire or accounts that tests change.

### Quick revision points

- Log in once, save `storageState`, load it per project.
- `dependencies` makes setup run first.
- The state file holds secrets: gitignore it.
- Override with `test.use({ storageState: ... })`.
- `sessionStorage` is not saved by default.
- Keep UI tests for the login page itself.

### Try it (10 minutes)

1. Pick any demo site with a login. Write `auth.setup.ts` that logs in and saves `playwright/.auth/user.json`.
2. Add the `setup` project and `dependencies` to the config.
3. Write one test that opens a page which needs login, and check it starts logged in.
4. Add `playwright/.auth/` to `.gitignore`, then run `git status`.

**You see:** the state file after the run, a test that starts logged in, and no state file in `git status`.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): a Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps.

**How I would set this up (standard practice):** a setup project that logs in by API, a state file per role, the file in `.gitignore`, credentials from pipeline secrets, and a few UI tests for login itself.

TODO(verify): whether BASES_PLAYWRIGHT uses storage state, and how. The resume mentions API-assisted setup and reusable fixtures, not storage state. The old note said "at NielsenIQ the whole suite uses one login", "300 tests load the session in 30 ms" and "30x faster"; none are on the resume, so they were removed.
TODO(verify): whether `sessionStorage` and `indexedDB` handling in storage state matches your Playwright version.
TODO(practice-project): replace the standard-practice example with the real practice project.

## Answer (say this)

> I log in once in a setup project and save the browser's storage state, so every test starts already authenticated. The main project depends on the setup project and loads the file through the `storageState` option, and each test still gets its own fresh context. I use one file per role, keep the file out of git, take credentials from environment variables, and log in by API where I can. I keep a few separate UI tests for login itself. The trade-off is shared accounts: tests that change the account need their own user, or they can interfere with each other.

## Common interview Q&A

### Q: What does storage state contain?

Cookies and `localStorage` per origin. `sessionStorage` is not saved by default.

### Q: How do you handle several roles?

One state file per role, loaded per project or with `test.use({ storageState })`.

### Q: How do you test the login page when state is loaded everywhere?

Override the state for those tests with an empty one, `{ cookies: [], origins: [] }`.

### Q: What if the session expires?

The setup project runs at the start of each run and writes a fresh file, so the state matches the current run. For very long runs,
re-authenticate in a fixture.

### Q: Should the state file be committed?

No. It holds session cookies. Put it in `.gitignore` and generate it on each run.

### Q: What if tests change the shared account?

Give each parallel worker its own account, or create a user through the API for each test, so tests do not interfere.

### Q: Why log in by API in setup?

It is faster than the UI, needs no browser, and does not add UI flakiness to every run. The UI login is still tested by its own tests.

## Weak areas to watch

- Logging in through the UI in every test.
- Committing the state file or credentials.
- Saving state under one name and loading another.
- Using one shared account for tests that change its data in parallel.
- Having no UI test left for login and logout.
- Quoting exact speed-ups from your project that you cannot show.

## Key takeaway

> **Log in once in a setup project, save `storageState`, let the main project load it per role, and keep the file and credentials out of git.**
