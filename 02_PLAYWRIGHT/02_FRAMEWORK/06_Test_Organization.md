# Test Organization

## What it is

Test organization is how you arrange test files, folders, names, groups and tags so that anyone can find a
test, add one, and run the right subset. It covers folder layout, file and test naming, `test.describe` grouping,
tags, and how Playwright finds your tests.

It solves "where do I put this, and how do I run only these?" It sits between framework structure (which folders exist)
and execution (which tests run, and in which order).

## Why it matters

Interviewers ask this to see whether you can keep a suite navigable at 500 tests, not 50. It also shows whether you
know how Playwright actually picks tests and runs them in parallel.

- **Weak answer:** "I put tests in folders by feature."
- **Strong SDET answer adds:** a naming convention and why, tags for smoke and regression subsets, grouping with `describe`, that files are the unit of parallelism, and when feature folders need tags to cut across them.

## Topic breakdown

### How it works, in plain words

Playwright searches `testDir` for files matching `testMatch` (by default `*.spec.ts`, `*.test.ts` and similar), loads
each one, and collects the `test(...)` calls inside. Files are the unit of work given to workers: different files run
in parallel, while tests inside one file run in order in one worker unless you set `fullyParallel`. So organization
affects both findability and speed. Folders give people a map, titles and tags give you filters, and `describe`
blocks give shared hooks and a readable report.

### Main subtopics, terms and exact wording

#### Feature-based layout, not type-based

| Type-based (avoid) | Feature-based (prefer) |
|---|---|
| `positive/`, `negative/`, `smoke/` folders | `auth/`, `dashboard/`, `payments/` folders |
| Login tests scattered across three folders | All login tests in `tests/auth/` |
| Adding a login test: guess a folder | Adding a login test: open `tests/auth/` |

Cross-cutting sets, like smoke or regression, are tags, not folders.

#### Naming conventions

| Thing | Convention | Example |
|---|---|---|
| Test file | feature-or-action, kebab-case, `.spec.ts` | `login.spec.ts`, `password-reset.spec.ts` |
| Test title | a sentence about behaviour | `'shows an error for a wrong password'` |
| Page object | PascalCase class and file | `LoginPage.ts` |
| Helper | camelCase | `apiHelpers.ts` |
| Fixture file | name plus `.fixture.ts` | `auth.fixture.ts` |
| Data file | descriptive name | `users.json` |

#### Grouping, tags and selection

| Tool | What it does |
|---|---|
| `test.describe('login', () => {...})` | Groups tests, scopes hooks, titles the report |
| `test('title', { tag: '@smoke' }, ...)` | Adds a tag you can filter on |
| `--grep @smoke` / `--grep-invert @slow` | Runs or skips by title or tag |
| `test.skip`, `test.fixme`, `test.fail` | Marks known gaps explicitly |
| `projects` with `testMatch` | Runs different folders with different settings |

### When to use it, when not, trade-offs

**Use:** feature folders plus tags from the start of a suite that will grow.

**Do not:** create a file per scenario, or a single giant file per feature. Neither helps; the first makes hundreds of tiny files, the second hides tests and slows parallelism.

**Trade-offs:**
- Smaller files give more parallelism but more navigation; larger files are the reverse.
- Tags need discipline: an untagged test silently drops out of the smoke run.
- Deep folder nesting makes paths long and hard to remember.

### Worked examples and exact surface to remember

**1. A feature layout.**

```
tests/
  auth/
    login.spec.ts
    password-reset.spec.ts
  dashboard/
    widgets.spec.ts
pages/        LoginPage.ts
fixtures/     auth.fixture.ts
utils/        apiHelpers.ts
data/         users.json
playwright.config.ts
```

**Does:** puts every test for a feature in one folder. **You see:** `npx playwright test tests/auth` runs exactly the authentication tests.

**2. Grouping and tagging.**

```typescript
import { test, expect } from '@playwright/test';

test.describe('login', () => {
  test('logs in with valid credentials', { tag: '@smoke' }, async ({ page }) => {
    // ...
  });

  test('shows an error for a wrong password', async ({ page }) => {
    // ...
  });
});
```

**Does:** groups two tests under `login` and tags one as smoke [docs: test-annotations]. **You see:** in the report the titles read "login > logs in with valid credentials", and `--grep @smoke` selects only the tagged test.

**3. Selecting by tag and by path.**

```bash
npx playwright test --grep @smoke              # only smoke-tagged tests
npx playwright test --grep-invert @slow        # everything except @slow
npx playwright test tests/auth/login.spec.ts   # one file
npx playwright test tests/auth -g "wrong password"   # a folder, filtered by title
```

**Does:** runs a subset by tag, by file, by folder or by title [docs: running-tests]. **You see:** only the matching tests listed and run.

**4. Marking a known gap.**

```typescript
test.fixme('refund flow shows a receipt', async ({ page }) => {
  // known bug, tracked elsewhere
});
```

**Does:** records a test that should exist but is skipped on purpose [docs: test-annotations]. **You see:** it shows as skipped in the report, so the gap is visible instead of lost.

### Broken -> fixed

**Trap: type-based folders.**

```
tests/positive/login.spec.ts
tests/negative/login-error.spec.ts
tests/smoke/login.spec.ts
```

**Does:** splits one feature across three folders. **You see:** a person fixing the login page cannot see all its tests, and one change needs edits in three places.

**Fixed:** put all login tests in `tests/auth/` and mark which ones are smoke with `{ tag: '@smoke' }`.

**Second trap: one file per scenario.** Hundreds of tiny files make navigation worse. Group related scenarios in one file per feature area or user flow, and split a file only when it grows hard to read or needs different parallel settings.

### Commands to run

```bash
npx playwright test --list                       # show every test and its project
npx playwright test --list --grep @smoke        # show which tests a tag selects
npx playwright test --project=chromium tests/auth
npx playwright test --fully-parallel             # let tests in a file run in parallel
```

**Does:** list and filter the suite without running it, and change how tests are parallelised [docs: running-tests]. **You see:** `--list` shows the structure and tag selection, a quick check that a new tag or folder is picked up.

### Manual angle

Manual test cases are grouped by module in a test plan and tagged by type (smoke, regression). Feature folders mirror the
modules and tags mirror the types, so a manual case can be traced to its automated spec.

### Automation angle

Keep UI journeys in feature folders and tag cross-cutting sets. Run smoke on every pull request, the full regression on a
schedule or before release. Best level: the organisation should let CI choose a subset by tag or path without changing code.

### Checklist

- Feature folders, not positive/negative folders.
- Behaviour-style test titles.
- Tags for smoke, regression and slow tests.
- `describe` for hooks and readable reports.
- Pages, fixtures, utils and data outside `tests/`.
- Files sized for readability and parallelism.
- Skipped tests marked with `fixme`, not deleted.

### Quick revision points

- Feature folders, tags for cross-cutting sets.
- Files are the unit of parallelism.
- `--grep` filters by title and tag.
- `test.describe` scopes hooks and titles.
- `test.fixme` keeps a gap visible.
- `--list` shows what will run.

### Try it (10 minutes)

1. Create two spec files in two feature folders, each with two tests, and tag one test `{ tag: '@smoke' }`.
2. Run `npx playwright test --list` and read the output.
3. Run `npx playwright test --grep @smoke` and `npx playwright test tests/<one-folder>`.
4. Add `test.fixme` to one test and see it reported as skipped.

**You see:** the list shows both folders, `--grep` runs only the tagged test, and the fixme test appears as skipped.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): a Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps.

**How I would set this up (standard practice):** feature folders under `tests/`, one spec per feature area, behaviour-style titles, `@smoke` and `@regression` tags, and CI running smoke on pull requests.

TODO(verify): the real folder layout, naming and tag use in BASES_PLAYWRIGHT. The resume does not describe them. The old note's "at NielsenIQ" file tree, "5-10 tests per file", "new dev adds tests in 5 minutes" and "learnable in 1 hour" are not on the resume, so they were removed.
TODO(practice-project): replace the standard-practice example with the real practice project.

## Answer (say this)

> I organise tests by feature, not by test type, so everything about login lives in one folder and a new person knows where to add a test. Pages, fixtures, helpers and data sit outside the tests folder. Titles describe behaviour, and I use tags such as smoke and regression, so CI can pick a subset with a grep instead of separate folders. I group related tests with `describe` and keep files readable, remembering that files are the unit of parallelism, so tiny files and giant files both cost something. The trade-off is discipline: an untagged test silently drops out of the smoke run.

## Common interview Q&A

### Q: How do you organise tests as the suite grows?

Feature folders, with tags for cross-cutting sets like smoke. Not folders by positive or negative.

### Q: How do you run only smoke tests?

Tag them with `{ tag: '@smoke' }` and run `npx playwright test --grep @smoke`. You can skip some with `--grep-invert`.

### Q: How do you name tests?

A short behaviour sentence for the title, and a feature-style file name. The title is what shows in CI, so a failure should
read clearly without opening the file.

### Q: One file per scenario or one per feature?

One per feature area or flow. Files are what workers run in parallel, so tiny files and giant files both have costs.

### Q: Where do page objects, fixtures and data go?

In their own folders next to `tests/`, so tests describe what to verify and the rest holds how.

### Q: How do you track a known bug without losing the test?

`test.fixme`, so it is reported as skipped and stays visible.

### Q: How does Playwright find tests?

It searches `testDir` for files matching `testMatch`, then collects the `test` calls in each.

## Weak areas to watch

- Folders by positive and negative tests.
- One file per scenario, or one huge file per feature.
- Untagged tests that drop out of the smoke run.
- Titles that describe clicks instead of behaviour.
- Mixing pages, fixtures and data into `tests/`.
- Deleting skipped tests instead of using `fixme`.
- Claiming exact file sizes or onboarding times from your project without a source.

## Key takeaway

> **Organise by feature, filter with tags, name by behaviour, and remember files are the unit of parallelism.**
