# Take-Home Assignment: Scoping Drill

Set a 15-minute timer. Read the task, write your scope table and README outline from memory (what to build, what to skip, why), then compare with the answer below. The skill being drilled is judgment under a time limit, not typing speed.

## Drill: the typical prompt

**Task:** "Automate the main flows of this demo shop (login, search, add to cart, checkout) and one backend endpoint. Use any framework. We expect about 3 hours. Send us a repo link."

Questions to send before you start (two minutes, and it shows judgment):
- Which language and framework do you prefer, or is it my choice?
- Is the 3 hours a ceiling or a guide?
- Is there an API spec or Swagger, and are test credentials provided?
- How will you run it (their machine, CI)? Any browser or Node/Java version constraints?

## Scope it

| Part | Build | Skip (say so in the README) | Why |
|------|-------|-----------------------------|-----|
| Framework skeleton | Page objects, config via env, one fixture for login/test data | Custom reporters, plugin system | Structure is the signal, not extras |
| UI tests | 2-3 happy paths (login, search, add to cart), 2-3 negatives (bad login, empty cart checkout) | Every field and every browser | Range beats volume |
| API tests | Create + read-back + one negative + one schema check | Full CRUD matrix for every endpoint | Shows the pyramid: logic at API level |
| One "senior" test | Either a mocked external call (payment) or API-assisted setup for a UI test | Visual regression, performance | One thing done well |
| CI | One GitHub Actions workflow that runs the suite and uploads the report | Matrix across browsers, sharding | Proves it runs outside your laptop |
| README | Decisions, trade-offs, how to run, what was skipped | Marketing language | Reviewers read this first |
| Git history | A few meaningful commits | One "final" commit | Shows how you work |

## Folder structure

```
shop-tests/
├── README.md
├── package.json
├── playwright.config.ts          # baseURL, retries, reporter from env
├── .env.example                  # no real secrets, documents every variable
├── .github/workflows/tests.yml
├── pages/
│   ├── login.page.ts
│   ├── search.page.ts
│   └── cart.page.ts
├── fixtures/
│   └── test-fixtures.ts          # extends test with page objects + api client
├── api/
│   └── users.client.ts           # thin wrapper over request context
├── tests/
│   ├── ui/
│   │   ├── login.spec.ts
│   │   └── cart.spec.ts
│   └── api/
│       └── users.spec.ts
└── test-data/
    └── users.ts
```

If the stack is Java: same idea (`pages/`, `api/`, `tests/`, `resources/`, `pom.xml`, TestNG, config from system properties). Pick the stack they ask for; if free choice, Playwright with TypeScript.

Minimal CI file to copy (from the Playwright docs pattern):

```yaml
name: tests
on: [push, pull_request]
jobs:
  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npx playwright test
      - uses: actions/upload-artifact@v4
        if: ${{ !cancelled() }}
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 7
```

**Does:** checks out the repo, installs Node and dependencies, installs one browser plus its system libraries, runs the tests, and uploads the HTML report even when tests fail. **You see:** a green or red run on every push and a downloadable report. The `if: ${{ !cancelled() }}` is what makes the report upload after a failure. See [GitHub Actions](../../02_PLAYWRIGHT/05_CICD_AND_EXECUTION/01_GitHub_Actions.md).

## README must-haves

- [ ] **Run it in one command:** `npm ci && npx playwright install chromium && npx playwright test`, plus the env vars to set (point to `.env.example`).
- [ ] **What is covered** (a short list) and **what is deliberately not**, with the reason for each skip.
- [ ] **Architecture decisions, each with its cost:** for example "page objects: a locator change touches one file; cost: one more layer to read".
- [ ] **Test data and isolation:** how data is created, how tests avoid collisions, how cleanup works.
- [ ] **How API and UI tests relate** (where validation lives and why).
- [ ] **Known limitations / flaky risks** you saw, stated honestly.
- [ ] **With more time I would:** parallel tuning, visual checks, DB validation, more negatives, test reporting dashboard.
- [ ] **Time spent:** the real number, for example "about 3 hours".
- [ ] No secrets, no company or employer material anywhere in the repo.

## Time plan (a suggestion for a 3-hour brief)

| Part | Hours |
|------|:-----:|
| Read the brief, send questions, decide scope | 0.25 |
| Skeleton: config, page objects, fixture, env | 0.5 |
| UI tests: 3 happy + 2-3 negatives | 0.75 |
| API tests: create, read-back, negative, schema | 0.5 |
| One senior test (mock or API-assisted setup) | 0.25 |
| CI workflow, run it once on GitHub | 0.25 |
| README and final cleanup (run from a fresh clone) | 0.5 |
| **Total** | **3.0** |

If it runs over, cut tests, never the README or the fresh-clone check.

## What reviewers check

- Clone, install, run: does it work in about a minute with the README alone?
- Structure: page objects or API client, config outside the tests, no hardcoded URLs or credentials.
- Assertions: every test verifies an outcome, and negatives assert the bad thing did not happen.
- Test independence: any order, any one test alone, parallel safe.
- Locators and waits: role/label locators, web-first assertions, no fixed sleeps.
- Judgment: the README explains what was skipped and why.
- History: a handful of meaningful commits.
- Honesty: no claims the code does not back up.

## Common mistakes

- Over-building: 30 UI tests and no README signals poor prioritization.
- A flat script in one file, no structure.
- One-line README, or a README that only says "run npm test".
- Hardcoded base URL, user, or password in the tests.
- Tests that click through without asserting anything.
- Tests that depend on each other or on pre-existing data.
- One giant commit.
- Never running it from a fresh clone, so it fails on the reviewer's machine (missing `.env.example`, missing install step).
- Leaving the "walk me through your framework" call unprepared: have a reason for each folder (see [Framework Design](../../02_PLAYWRIGHT/02_FRAMEWORK/01_Framework_Design.md) and [Page Object Model](../../02_PLAYWRIGHT/02_FRAMEWORK/02_Page_Object_Model.md)).
