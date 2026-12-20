# Project Setup, Commands and package.json Scripts

## What it is

This is the practical command layer of a Playwright TypeScript framework: creating a project, installing browsers, running tests (all, one file, one title, by tag, by project), debugging, opening reports and traces, and keeping the common commands as `package.json` scripts.

It solves "everyone runs the suite differently". It sits between the config file (which defines behaviour) and CI (which runs the same commands).

## Why it matters

Commands show whether you have actually used the tool. Interviewers ask: create a project, run only smoke tests, run headed, debug one test, what scripts you keep, `npm install` versus `npm ci`, what `package-lock.json` is for.

- **Weak answer:** "I click run in the IDE."
- **Strong SDET answer adds:** a confident daily command set, tags with `--grep`, `--project`, `--repeat-each` for flakiness, scripts as the team contract, `npm ci` in CI, `npx playwright install --with-deps` on Linux agents, and no secrets in scripts.

## Topic breakdown

### How it works, in plain words

`npm init playwright@latest` runs a setup wizard. It adds `@playwright/test`, a `playwright.config.ts`, an example test folder, and optionally downloads browsers and a GitHub Actions workflow. After that, `npx playwright test` finds spec files, runs them according to the config, and prints a report. `npx` runs the project's local copy of Playwright, so everyone uses the version in `package.json`. The `scripts` section of `package.json` gives short names to long commands, so `npm test` or `npm run test:smoke` works the same on every machine and in CI. `package-lock.json` pins exact dependency versions so installs are repeatable. [docs: intro]

### Main subtopics, terms and exact wording

#### Setup commands

| Command | Purpose |
|---|---|
| `npm init playwright@latest` | Create a project: choose TypeScript, test folder, optional GitHub Actions, browser install |
| `npx playwright install` | Download browsers |
| `npx playwright install --with-deps` | Browsers plus Linux system dependencies (CI agents) |
| `npx playwright install chromium` | Only one browser |
| `npm install` | Local install; may update the lockfile |
| `npm ci` | Clean, repeatable install from the lockfile; fails if lockfile and `package.json` disagree |

[docs: intro] [docs: browsers]

#### Run commands

| Command | Meaning |
|---|---|
| `npx playwright test` | Run the suite per the config |
| `npx playwright test tests/login.spec.ts` | One file |
| `npx playwright test -g "user can login"` | Tests whose title matches |
| `npx playwright test --grep @smoke` | Tests with the tag in the title |
| `npx playwright test --grep-invert @slow` | Exclude a tag |
| `npx playwright test --project=chromium` | One configured project |
| `npx playwright test --headed` | Visible browser |
| `npx playwright test --debug` | Inspector, step through |
| `npx playwright test --ui` | UI mode |
| `npx playwright test --repeat-each=20 --workers=4` | Repeat each test to expose flakiness |
| `npx playwright test --last-failed` | Re-run only tests that failed last time |
| `npx playwright show-report` | Open the last HTML report |
| `npx playwright show-trace trace.zip` | Open a trace |
| `npx playwright codegen <url>` | Record a draft |

[docs: test-cli] TODO(verify): `--last-failed` exists in recent versions; check against the installed version with `npx playwright test --help`.

#### npm, npx, package.json, package-lock.json

| Item | What it is |
|---|---|
| `npm` | Node package manager: installs dependencies and runs scripts |
| `npx` | Runs a package's command (here the local Playwright) |
| `package.json` | Dependencies and `scripts` |
| `package-lock.json` | Exact resolved versions; same dependency tree for everyone |

#### Playwright installed globally?

Normally no. Keep it as a project dependency and run it through `npx` or scripts, so the version matches the project. TODO(verify): the old note warned against `npm install -g @playwright/cli` as the main setup answer. A separate "Playwright CLI" package may exist for AI-agent workflows (the resume mentions Playwright CLI workflows); confirm what it is on playwright.dev before describing it, and keep it apart from the normal `@playwright/test` setup.

### When to use it, when not, trade-offs

**Use:** scripts for every command the team repeats; `npm ci` in CI; tags for suites you run often (smoke, regression); `--project` to narrow runs.

**Do not:** rely on long manual commands; install Playwright globally; commit secrets in scripts or config; use tags as a replacement for independent, fast tests.

**Trade-offs:**
- Tags in titles are simple but loose; Playwright also supports a `tag` option on tests (TODO(verify): version and syntax from [docs: test-annotations]).
- `npm ci` is stricter and slower to adapt (it will not update the lockfile) but is deterministic.
- `--with-deps` needs permission to install system packages on the agent.
- Many scripts become noise; keep a small set.

### Worked examples and exact surface to remember

**1. Create the project.**

```bash
npm init playwright@latest
```

**Does:** runs the wizard; pick TypeScript, a `tests` folder, a GitHub Actions workflow only if wanted, and browser install [docs: intro]. **You see:** `playwright.config.ts`, a `tests/` folder with an example spec, `package.json`, and downloaded browsers.

**2. Install browsers, including on a Linux CI agent.**

```bash
npx playwright install
npx playwright install --with-deps
```

**Does:** downloads browsers; the second also installs Linux system dependencies [docs: browsers]. **You see:** download progress per browser; if missing, a test run fails with a message to run `npx playwright install`.

**3. Run subsets.**

```bash
npx playwright test tests/login.spec.ts
npx playwright test -g "user can login"
npx playwright test --grep @smoke
npx playwright test --project=chromium
```

**Does:** runs one file, tests matching a title, tests tagged `@smoke`, or one browser project [docs: test-cli]. **You see:** `Running N tests using M workers` with N matching the filter.

**4. A tagged test.**

```typescript
import { test, expect } from '@playwright/test';

test('user can login @smoke', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill('user@example.com');
  await page.getByLabel('Password').fill(process.env.TEST_PASSWORD ?? '');
  await page.getByRole('button', { name: 'Sign in' }).click();
  await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
});
```

**Does:** a login test whose title carries `@smoke`, with the password read from an environment variable, never hard-coded. **You see:** it runs under `--grep @smoke`; with an empty password it fails at the assertion.

**5. Scripts in package.json.**

```json
{
  "scripts": {
    "test": "playwright test",
    "test:ui": "playwright test --ui",
    "test:headed": "playwright test --headed",
    "test:debug": "playwright test --debug",
    "test:smoke": "playwright test --grep @smoke",
    "test:regression": "playwright test --grep @regression",
    "test:chromium": "playwright test --project=chromium",
    "report": "playwright show-report"
  }
}
```

**Does:** gives short names to the daily commands; npm finds the local `playwright` binary, so `npx` is not needed inside scripts. **You see:** `npm run test:smoke` behaves like `npx playwright test --grep @smoke`.

| Script | Use |
|---|---|
| `npm test` | Full suite |
| `npm run test:ui` | Local authoring and debugging |
| `npm run test:headed` | Watch the browser |
| `npm run test:debug` | Inspector step-through |
| `npm run test:smoke` | Fast confidence suite |
| `npm run test:regression` | Broader release suite |
| `npm run report` | Open the HTML report |

**6. A CI command sequence.**

```bash
npm ci
npx playwright install --with-deps
npm test
```

**Does:** repeatable install, browsers with dependencies, then the suite [docs: ci-intro]. **You see:** a clean install log, browser downloads, then the test run; a lockfile mismatch makes `npm ci` fail early.

**7. Reproduce flakiness.**

```bash
npx playwright test tests/payment.spec.ts --repeat-each=20 --workers=4
```

**Does:** runs each test in that file 20 times across four workers [docs: test-cli]. **You see:** a list of results where an intermittent failure shows up as some failed repeats; a test passing once does not prove it is stable.

### Broken -> fixed

**Trap: browsers missing or stale on the CI agent, and `npm install` drifting.**

```bash
# broken CI steps
npm install
npm test
```

**Does:** installs without browsers and may update dependency versions. **You see:** a failure such as "Executable doesn't exist" for the browser, or a run that passes on one build and fails on another after a dependency drift.

**Fixed:**

```bash
npm ci
npx playwright install --with-deps
npm test
```

**Does:** pins versions from the lockfile and installs browsers and their system dependencies. **You see:** the same dependency tree and browsers on every run.

### Commands to run

```bash
npm init playwright@latest
npx playwright test
npx playwright test --ui
npx playwright test tests/login.spec.ts --debug
npx playwright test --grep @smoke
npx playwright show-report
npx playwright show-trace trace.zip
npx playwright codegen https://example.com
```

**Does:** the daily set: create, run, author, debug, filter, report, replay, record [docs: test-cli]. **You see:** the corresponding tool, report or recorder opens.

### Manual angle

Smoke and regression tags mirror how manual suites are split. A tester's "smoke checklist" becomes the `@smoke` tag, so the same naming is understood by both sides.

### Automation angle

Automate the whole command layer: scripts for developers, the same scripts in CI. Keep human: choosing which tests are smoke. Best level: `package.json` plus pipeline config. A new team member should run `npm test` or `npm run test:smoke` without reading the whole config. Use environment variables for secrets, never commit them.

### Checklist

- Project created with `npm init playwright@latest` (TypeScript).
- Scripts for test, ui, headed, debug, smoke, regression, report.
- `npm ci` and `npx playwright install --with-deps` in CI.
- Playwright is a project dependency, not global.
- Secrets in environment variables.
- `--repeat-each` used to check flakiness.

### Quick revision points

- Create: `npm init playwright@latest`.
- Run: `npx playwright test`; filter with file, `-g`, `--grep`, `--project`.
- UI mode for authoring, `--debug` for stepping, trace viewer for CI failures.
- `npm ci` in CI; `package-lock.json` pins versions.
- `--with-deps` on Linux agents.
- Scripts are the team contract.

### Try it (10 minutes)

1. In an empty folder run `npm init playwright@latest` and accept TypeScript.
2. Tag one example test `@smoke` in its title; add `test:smoke` and `report` scripts.
3. Run `npm run test:smoke`, then `npm run report`.
4. Run `npx playwright test --repeat-each=5` and note the count of tests run.

**You see:** (per the docs) only the tagged test under `test:smoke`, the HTML report opening, and five times the tests in step 4; tell Claude if it does not hold.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): a Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps.

**How I would set this up (standard practice):** `npm init playwright@latest`, a `package.json` with the scripts above, tags for smoke and regression, `npm ci` then `npx playwright install --with-deps` then the test script on the Azure DevOps agent, and secrets from pipeline variables.

TODO(verify): the resume does not state the project's actual scripts, tags, agent image. Removed from the old note: the framing of these scripts as the project's real setup.
TODO(practice-project): replace the standard-practice example with the real practice project.

## Answer (say this)

> I start a project with npm init playwright@latest, run it with npx playwright test, and keep the daily commands as npm scripts so everyone runs the suite the same way. Locally I use UI mode for authoring and the debug flag for stepping through one test. In CI I use npm ci for a repeatable install from the lockfile, then install browsers with their system dependencies, then run the tests. For failures I open the HTML report or replay the trace. My Playwright framework's CI-ready execution runs on Azure DevOps, so the same scripts run locally and in the pipeline. Scripts are the framework's contract.

## Common interview Q&A

### Q: How do you create a Playwright project?

`npm init playwright@latest`, choose TypeScript and a test folder, install browsers, then set `baseURL`, projects, retries, trace and reporters in `playwright.config.ts`.

### Q: How do you run one test?

By file path (`npx playwright test tests/login.spec.ts`) or by title with `-g`.

### Q: How do you run only smoke tests?

Put `@smoke` in the test titles and run `npx playwright test --grep @smoke`, usually behind a `test:smoke` script.

### Q: How do you debug a failing test?

Locally UI mode or `--debug`. For CI, download the trace and open it with `npx playwright show-trace`.

### Q: Why keep scripts in package.json?

Developers and CI use the same named commands, so nobody has to remember long flags.

### Q: Should Playwright be installed globally?

No. Keep it as a project dependency and run it with `npx` or scripts, so the version matches the project.

### Q: `npm install` versus `npm ci`?

`npm install` is for local work and can update the lockfile. `npm ci` installs exactly from the lockfile, fails if it is inconsistent, and is what I use in CI.

### Q: What is `package-lock.json` for?

It records exact resolved versions so team machines and CI install the same dependency tree.

### Q: Which command installs browsers?

`npx playwright install`; on Linux CI, `npx playwright install --with-deps`.

### Q: How do you check a test is not flaky?

Repeat it with `--repeat-each=20` and several workers. One green run proves little.

## Weak areas to watch

- Confusing UI mode (authoring) with the trace viewer (replay).
- Presenting codegen output as final framework code.
- Running only long manual commands, with no scripts.
- Forgetting `npm ci` and browser install in CI.
- Committing secrets in scripts or config.
- Claiming these scripts were the project's actual setup when the resume does not say so.

## Key takeaway

> **Config defines the behaviour; package.json scripts make it one consistent command for everyone: create with `npm init playwright@latest`, run with `npx playwright test`, and use `npm ci` in CI.**
