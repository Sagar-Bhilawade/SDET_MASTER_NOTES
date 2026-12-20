# Page Object Model

## What it is

The Page Object Model (POM) is a design pattern where each page, or reusable part of a page, gets a
class. The class holds that page's locators and the actions a user can take on it. Tests call the
actions and never touch selectors directly.

It solves one problem: the same selector copied into many tests, so one UI change breaks many files.
It sits in the framework layer between the tests and Playwright's `page` API.

## Why it matters

POM is the standard answer to "how do you keep UI tests maintainable". Interviewers want to see that
you understand why it exists and where it can go wrong, not only that you have a `pages/` folder.

- **Weak answer:** "I make a class per page with the locators in it."
- **Strong SDET answer adds:** the change-in-one-place reason, what belongs inside a page object (locators and actions) and what does not (assertions, business decisions), how fixtures hand page objects to tests, and when POM is overkill.

## Topic breakdown

### How it works, in plain words

A page object is a small class that wraps a `Page`. Its constructor receives the `page` and builds the
locators for that screen. Its methods are the things a user does there: `login()`, `search(term)`,
`deleteItem(name)`. A test creates the object, calls the methods, and asserts the result. When the UI
changes, you edit the locator inside the class, and every test that calls its methods keeps working.
The pattern is only as good as its boundary: keep the class to locators and actions, and keep the
decision of what to verify in the test.

### Main subtopics, terms and exact wording

#### Parts of a page object

| Part | What it is | Rule |
|---|---|---|
| Locators | Properties built in the constructor | Private or read-only, not used directly by tests |
| Actions | Methods like `login`, `search` | Named after user intent, not after clicks |
| Composite actions | One method for a multi-step action | Add only when the steps always go together |
| Components | Smaller classes for repeated pieces (header, table) | Pages compose them |
| Base class | Shared helpers such as `goto` | Keep it small; deep inheritance gets painful |

#### POM versus no POM

| Aspect | Without POM | With POM |
|---|---|---|
| Selector change | Edit every test that uses it | Edit one class |
| Test readability | Selectors and steps mixed in | Reads as user intent |
| Duplication | Selectors and flows repeated | Written once |
| Cost | None up front | A class and indirection per page |

### When to use it, when not, trade-offs

**Use:** a UI suite with repeated pages and several people maintaining it.

**Do not:** build it for a handful of tests or a throwaway script. It adds a class per page for no payoff there. Also avoid giant "god" page objects that cover a whole app.

**Trade-offs:**
- Indirection: a reader must open the page object to see the actual steps.
- Hidden assertions inside page objects make tests hard to read, so keep assertions in the tests.
- Playwright's own locators already resolve fresh on each use, so you do not need page objects to avoid stale elements. Their value is organisation, not element handling [docs: pom].

### Worked examples and exact surface to remember

**1. A page object with locators built in the constructor.**

```typescript
// pages/LoginPage.ts
import { type Locator, type Page } from '@playwright/test';

export class LoginPage {
  private readonly email: Locator;
  private readonly password: Locator;
  private readonly submit: Locator;

  constructor(private readonly page: Page) {
    this.email = page.getByLabel('Email');
    this.password = page.getByLabel('Password');
    this.submit = page.getByRole('button', { name: 'Log in' });
  }

  async goto() {
    await this.page.goto('/login');
  }

  async login(email: string, password: string) {
    await this.email.fill(email);
    await this.password.fill(password);
    await this.submit.click();
  }
}
```

**Does:** wraps the login screen behind `goto()` and `login()` [docs: pom]. **You see:** if the label of the email field changes, you edit one line here and no test file.

**2. A test that uses it and keeps the assertion.**

```typescript
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

test('user logs in with valid credentials', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login('user@example.com', 'password123');
  await expect(page).toHaveURL(/dashboard/);
});
```

**Does:** the test says what to verify; the page object does the interaction. **You see:** the test reads as behaviour, and the check stays visible in the test.

**3. Reading data from the page through a method.**

```typescript
// in LoginPage
errorMessage() {
  return this.page.getByRole('alert');
}

// in the test
await expect(loginPage.errorMessage()).toHaveText('Invalid credentials');
```

**Does:** exposes a locator through a method so the test can use a web-first assertion on it. **You see:** the assertion retries until the message appears, instead of reading text once with `textContent()`.

**4. Composing page objects from a fixture.**

```typescript
// fixtures/pages.fixture.ts
import { test as base } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

export const test = base.extend<{ loginPage: LoginPage }>({
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },
});
```

**Does:** gives every test a ready `loginPage` instead of `new LoginPage(page)` in each test [docs: test-fixtures]. **You see:** tests ask for `{ loginPage }` in their signature and start straight at the action.

### Broken -> fixed

**Trap: locators built as class fields from a constructor parameter property.**

```typescript
export class LoginPage {
  constructor(private page: Page) {}
  private email = this.page.getByLabel('Email'); // may fail
}
```

**Does:** tries to use `this.page` while the field initialiser runs. **You see:** TypeScript error 2729 ("Property 'page' is used before its initialization") or `page` undefined at runtime, depending on your `tsconfig` target and class-field settings.

**Fixed:** build locators inside the constructor body (example 1), where `page` is already assigned. This is also the pattern the official docs use.

**Second trap: chaining async methods.** `await login.fillEmail('a').fillPassword('b')` does not work, because `fillEmail` returns a `Promise`, which has no `fillPassword`. Either `await` each call or give the page object one composite method such as `login(email, password)`.

### Commands to run

```bash
npx playwright test tests/auth             # run only the auth feature
npx playwright test --list                 # list tests, check they are found
npx tsc --noEmit                           # type-check page objects without running
```

**Does:** run one feature, list tests, and type-check the TypeScript. **You see:** `tsc --noEmit` reports errors like 2729 before any test runs; this command is a plain TypeScript compiler call, not a Playwright one.

### Manual angle

A page object is the written-down form of how a manual tester describes a screen: "on the login page
I can enter email, enter password and press Log in". The methods are those same user actions.

### Automation angle

Automate through the user's actions, not through selectors. Keep UI interaction in page objects, and put data setup in fixtures or API helpers so a test does not click through a long setup. Best level: page objects are for UI tests; do not model an API with them.

### Checklist

- One class per page or reusable component.
- Locators built in the constructor, private or read-only.
- Methods named by user intent.
- Assertions in the tests, not inside page objects.
- Composite methods only for steps that always go together.
- Shared parts split into small component classes.

### Quick revision points

- Page object = locators + actions for one screen.
- A UI change means editing one class.
- Build locators in the constructor.
- Assertions stay in the test.
- Do not chain async methods.
- Skip POM for tiny suites.

### Try it (10 minutes)

1. Take any two tests that share a login. Create `pages/LoginPage.ts` with a constructor that builds locators and a `login()` method.
2. Replace the login steps in both tests with `loginPage.login(...)`.
3. Change one label in the page object on purpose and re-run `npx playwright test --list`, then run one test.
4. Try the class-field version from "Broken" and note the TypeScript error.

**You see:** both tests change from one edit in the page object, and the class-field version fails type-check.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): a Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps.

**How I would set this up (standard practice):** one page object per screen, small component classes for repeated parts, locators built in the constructor, composite methods only where steps always go together, assertions in tests, page objects handed to tests by a fixture.

TODO(verify): whether BASES_PLAYWRIGHT uses page objects, and which pages. The resume names reusable fixtures but not page objects. The old note listed LoginPage, DashboardPage, PaymentPage and SettingsPage, "10-15 methods per page" and "50+ tests adapt"; none are in the resume, so they were removed.
TODO(practice-project): replace the standard-practice example with the real practice project.

## Answer (say this)

> A page object is a class that wraps one screen: its locators and the actions a user takes there. Tests call the actions and keep the assertions, so when the UI changes I edit one class instead of every test. I build locators in the constructor, name methods by user intent, and keep page objects thin, with no business decisions or hidden assertions. A fixture hands the page object to each test. In my Playwright and TypeScript framework I rely on reusable fixtures and API-assisted setup. The trade-off is extra indirection, so I skip the pattern for very small suites.

## Common interview Q&A

### Q: Why encapsulate locators instead of using `page` directly in tests?

So there is one place to update when the UI changes. If tests use selectors directly, the same selector is
repeated across files and a change means many edits.

### Q: Should every action be its own method?

No. Make methods by user intent. `login(email, password)` is better than three tiny methods the test must
call in order. Add composite methods only when the steps always go together.

### Q: Do assertions belong in page objects?

I keep them in the tests, so the test shows what is verified. A small named check method is fine when it
removes real duplication, but I avoid hiding the verification.

### Q: How do you handle a list of items, each with a delete button?

A method such as `deleteItem(name)` that finds the row by name, then the button inside it, so the test does
not carry selector logic. See the locator note for scoping inside a row.

### Q: Can you chain page-object methods?

Not with async methods that return a `Promise`, since the promise has no next method. Either `await` each
call or use one composite method.

### Q: How do you stop a page object growing too large?

Split repeated parts into component classes (header, sidebar, table) that the page composes, so each class
stays focused.

### Q: Do you still need POM with Playwright?

Playwright's locators already re-resolve, so POM is not about stale elements. It is about organisation:
change in one place, readable tests. For a tiny suite, a few helper functions may be enough.

## Weak areas to watch

- Exposing `page` or raw selectors to tests, so a change no longer stays in one class.
- Hidden assertions inside page objects.
- One huge page object for a complex page.
- Building locators as class fields from a constructor parameter property.
- Chaining async methods.
- Claiming exact counts (number of pages, methods, tests that adapt) not in your verified metrics.
- Over-building page objects for a small suite.

## Key takeaway

> **A page object holds one screen's locators and actions so a UI change is one edit, while the test keeps the assertions.**
