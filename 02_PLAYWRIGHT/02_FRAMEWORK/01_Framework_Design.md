# Framework Design

## What it is

Framework design is how you structure a Playwright codebase so tests stay readable, reusable and
cheap to change as the suite grows. It is the layer around the tests: folders, page objects,
fixtures, helpers, config and data.

It solves one problem: without structure, every test repeats setup and selectors, so one UI
change breaks dozens of files. It sits between writing single tests and running them in CI.

## Why it matters

Interviewers use "walk me through your framework" to see whether you think like an owner of a
suite or like a script writer. It is the most common Playwright round-two question.

- **Weak answer:** "I have a tests folder and a pages folder."
- **Strong SDET answer adds:** the reason for each layer (what changes together, lives together), where setup lives (fixtures, not copy-pasted steps), how data and config are kept central, and the trade-off (structure costs time up front).

## Topic breakdown

### How it works, in plain words

A framework is a set of rules about **where things live**, based on one idea: put code that
changes for the same reason in the same place. Selectors change when the UI changes, so they
live in page objects. Setup changes when the product flow changes, so it lives in fixtures.
Environment details change per environment, so they live in config. The test file then only says
what behaviour to check. If you follow that, a UI change touches one page object, not every test.
The usual failure is the opposite: every test logs in by hand, so one login change means editing
every file.

### Main subtopics, terms and exact wording

#### Layers of a typical Playwright framework

| Layer | Holds | Changes when |
|---|---|---|
| `tests/` | Specs, grouped by feature | A feature's behaviour changes |
| `pages/` | Page objects: locators + actions per page or component | The UI changes |
| `fixtures/` | `test.extend` setup and teardown (login, API data, DB) | The setup flow changes |
| `utils/` | Helpers: API calls, data builders, DB queries | A service contract changes |
| `config/` | `playwright.config.ts`, constants, environment values | The environment changes |
| `data/` | Test data (JSON, factories) | Test scenarios change |

#### Folder layout

```
tests/
  auth/            login.spec.ts, logout.spec.ts
  dashboard/       widgets.spec.ts
pages/             LoginPage.ts, DashboardPage.ts, BasePage.ts
fixtures/          auth.fixture.ts, data.fixture.ts
utils/             apiHelpers.ts, dataBuilders.ts
config/            constants.ts
data/              users.json
playwright.config.ts
```

**Does:** groups tests by feature, not by type. **You see:** a new teammate working on the dashboard opens `tests/dashboard/` and finds everything about it in one place.

#### Design principles

| Principle | What it means | Why it matters |
|---|---|---|
| DRY | Write setup once, reuse it | One change, one edit |
| Separation of concerns | Tests say what, pages say how | A UI change does not touch test logic |
| Reusability | Fixtures, helpers, page objects | The suite grows without copy-paste |
| Maintainability | Clear folders and naming | Anyone can find and change code |
| Scalability | Adding tests needs no new structure | Cost per test stays flat |

### When to use it, when not, trade-offs

**Use:** a suite that will grow past a few dozen tests, or be maintained by more than one person.

**Do not:** over-build for a tiny suite. A page object for a one-page demo, or five layers for ten tests, is cost without benefit.

**Trade-offs:**
- Structure costs time up front, and pays back only as the suite grows.
- Page objects add indirection; keep them thin (locators and actions), with no assertions hidden inside.
- Feature folders mean a cross-cutting suite such as smoke needs tags or a project, not a separate folder tree [docs: test-annotations].

### Worked examples and exact surface to remember

**1. The test says what; the page object says how.**

```typescript
// pages/LoginPage.ts
import { Page } from '@playwright/test';

export class LoginPage {
  constructor(private readonly page: Page) {}

  async goto() {
    await this.page.goto('/login');
  }

  async login(email: string, password: string) {
    await this.page.getByLabel('Email').fill(email);
    await this.page.getByLabel('Password').fill(password);
    await this.page.getByRole('button', { name: 'Log in' }).click();
  }
}
```

**Does:** hides the selectors and steps of the login page behind two methods. **You see:** if the email field's label changes, you edit this one file and every test using `login()` adapts.

**2. A fixture owns setup, so tests start ready.**

```typescript
// fixtures/auth.fixture.ts
import { test as base, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

type Fixtures = { loggedInPage: import('@playwright/test').Page };

export const test = base.extend<Fixtures>({
  loggedInPage: async ({ page }, use) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login('user@example.com', 'password123');
    await expect(page).toHaveURL(/dashboard/);
    await use(page); // the test runs here
  },
});
export { expect };

// tests/profile/edit-profile.spec.ts
import { test, expect } from '../../fixtures/auth.fixture';

test('user edits their profile', async ({ loggedInPage }) => {
  await loggedInPage.getByRole('link', { name: 'Profile' }).click();
  await expect(loggedInPage.getByRole('heading', { name: 'Profile' })).toBeVisible();
});
```

**Does:** the fixture logs in before the test and hands over a ready page [docs: test-fixtures]. **You see:** the test body starts at the feature, with no login lines. Everything after `await use(page)` in the fixture runs as teardown.

**3. A helper that uses API setup, not UI clicks.**

```typescript
// utils/apiHelpers.ts
import { APIRequestContext } from '@playwright/test';

export async function createUserViaApi(request: APIRequestContext, email: string, password: string) {
  const response = await request.post('/api/users', { data: { email, password } });
  if (!response.ok()) throw new Error(`Create user failed: ${response.status()}`);
  return response.json();
}
```

**Does:** creates test data through the API, which is faster and less flaky than clicking through the UI. **You see:** a created user object, or a clear error with the status code if the call fails [docs: api-testing].

**4. One place for environment values.**

```typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  use: { baseURL: process.env.BASE_URL ?? 'http://localhost:3000' },
});
```

**Does:** sets the tests folder and a base URL from an environment variable. **You see:** `page.goto('/login')` resolves against `baseURL`, so the same tests run against any environment [docs: test-configuration].

### Broken -> fixed

**Trap: every test logs in by hand.**

```typescript
test('user creates project', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill('user@example.com');
  await page.getByLabel('Password').fill('password123');
  await page.getByRole('button', { name: 'Log in' }).click();
  await page.getByRole('button', { name: 'Create project' }).click();
});
// ...and the same five lines again in every other test
```

**Does:** repeats the login in every test. **You see:** when the login page changes, every test file needs the same edit, and a missed one fails for the wrong reason.

**Fixed:** move login into a fixture (example 2 above), so the test is only the feature steps. If the login page changes, you edit `LoginPage` once.

### Commands to run

```bash
npx playwright test                       # run all tests
npx playwright test tests/auth            # run one feature folder
npx playwright test --list                # list tests without running them
npx playwright test --project=chromium    # run one project from the config
npx playwright test -g "profile"          # run tests whose title matches
```

**Does:** run the whole suite, one feature, or a filtered set [docs: running-tests]. **You see:** the feature-based layout lets you run exactly one area with a folder path, and `--list` shows the structure without executing anything.

### Manual angle

Manual testers already group test cases by feature or module in a test plan. The framework folders
follow the same grouping, so a manual case maps to a spec file you can find.

### Automation angle

What to automate: critical user journeys through the UI, with data setup through the API. What
stays out of the UI layer: anything an API or unit test can check faster. Best level: keep UI tests few
and meaningful, push the rest down.

### Checklist for a solid framework

- Feature-based folders.
- Page objects for pages and shared components.
- Fixtures for setup and teardown, not copy-pasted steps.
- Helpers for API, data and DB work.
- Central config and constants, no hard-coded URLs or timeouts.
- Tests that read as behaviour.
- A UI change touches one file.

### Quick revision points

- Group code by what changes together.
- Tests say what, page objects say how, fixtures say setup.
- Organise by feature, not by test type.
- Setup through the API, checks through the UI.
- Central config, no hard-coded values.

### Try it (10 minutes)

1. Create a small project with `npm init playwright@latest` and open the generated example test.
2. Move its locators into a `pages/ExamplePage.ts` class with two methods.
3. Move any repeated setup into a fixture with `test.extend`.
4. Run `npx playwright test --list`, then run a single feature folder by path.

**You see:** the test body shrinks to the behaviour, and running one folder runs only that feature.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): a Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps.

**How I would set this up (standard practice):** feature folders, thin page objects, fixtures for login and data, API helpers for setup, one config file for environments.

TODO(verify): the exact folder layout, page-object use and how many tests follow it in BASES_PLAYWRIGHT. The resume names reusable fixtures and API-assisted setup, but not the folder structure. The old note stated a 5-10 line test size, a "30 minutes to write a first test" onboarding claim and a 5-10 minute debug time; none are in the verified metrics, so they were removed.
TODO(practice-project): replace the standard-practice example with the real practice project.

## Answer (say this)

> I design a Playwright framework around separation of concerns: tests say what to verify, page objects own how to interact with the UI, and fixtures own setup and teardown. That keeps tests short, and a UI change is fixed in one place instead of fifty tests. I organise folders by feature, keep config and data central, keep assertions in the tests, and use API calls for setup and cleanup. In my Playwright and TypeScript work I built a UI end-to-end framework with API-assisted setup, reusable fixtures and meaningful assertions. The trade-off is structure up front, which pays off once the suite grows.

## Common interview Q&A

### Q: How do you keep tests maintainable as they grow?

Separate concerns: tests describe what to verify, page objects describe how to interact. Organise by
feature, use fixtures for setup and helpers for reusable logic, so nothing is duplicated.

### Q: A developer changes the login flow. What happens to your tests?

I update `LoginPage` once, and every test that uses it adapts. If login steps were copied into each
test, I would edit every one of them and risk missing some.

### Q: What is your folder structure?

Feature-based: `tests/auth`, `tests/dashboard` and so on, plus `pages/`, `fixtures/`, `utils/`,
`config/` and `data/`. Someone working on a feature finds all its tests in one folder.

### Q: Fixtures or `beforeEach`?

Fixtures: they are reusable across files, explicit in the test signature, run only when a test asks
for them and clean up after themselves. A `beforeEach` runs for every test in its scope whether
needed or not.

### Q: How do you scale from 100 to 1,000 tests?

If setup lives in fixtures and logic in helpers, new tests reuse what exists, so no structural change is
needed. Structure only changes when a new kind of thing appears, such as a new environment.

### Q: Do you put assertions inside page objects?

I keep page objects to locators and actions, and assertions in the tests, so the test shows what is
being verified. A small, clearly named check helper is acceptable if it removes real duplication.

## Weak areas to watch

- Describing the folders without saying why each layer exists.
- Putting all tests in one folder.
- Repeating login in every test instead of using a fixture.
- Mixing test logic with page interaction.
- Hard-coding URLs, timeouts or credentials instead of using config.
- Claiming exact numbers (test size, onboarding time, debug time) that are not in your verified metrics.
- Over-building structure for a small suite.

## Key takeaway

> **Put code that changes together in one place: tests say what, page objects say how, fixtures own setup, config owns environments, and a UI change touches one file.**
