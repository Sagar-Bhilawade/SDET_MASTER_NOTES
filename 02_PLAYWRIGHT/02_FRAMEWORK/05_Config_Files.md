# Playwright Config (playwright.config.ts)

## What it is

`playwright.config.ts` is the single file that controls how Playwright Test runs: where the tests are, which
browsers (projects) to use, timeouts, retries, parallelism, reporters, and what to capture on failure. You export it
with `defineConfig`.

It solves "everyone runs the tests differently". It is the contract between the tests and the machine that runs
them, locally and in CI.

## Why it matters

Config questions test whether you think about CI and flakiness, not just writing tests. A good answer shows you set
behaviour per environment on purpose.

- **Weak answer:** "It has the browsers and the base URL."
- **Strong SDET answer adds:** CI-aware settings (`retries`, `forbidOnly`, `workers`), what a retry does and does not hide, the trace and report settings that make CI failures debuggable, and where timeouts apply (test, expect, action, navigation).

## Topic breakdown

### How it works, in plain words

Playwright loads the config file before running anything. Top-level options apply to the whole run; `use` holds
options that apply to each test's browser context and page, such as `baseURL` and `trace`; `projects` repeat the
tests with different settings, such as a browser or an environment. Settings are plain values, so you can read
`process.env` to change them between local and CI. A project can override anything in `use`. One config file means the
same tests behave the same way for everyone, and the only differences are the ones you wrote down.

### Main subtopics, terms and exact wording

#### Core options

| Option | Level | What it does | Default |
|---|---|---|---|
| `testDir` | top | Folder searched for tests | config file's folder |
| `projects` | top | Run tests under several setups (browsers, envs) | one default project |
| `retries` | top | Re-run a failed test this many times | 0 |
| `forbidOnly` | top | Fail the run if `test.only` is present | false |
| `workers` | top | Parallel worker processes | about half the CPU cores |
| `fullyParallel` | top | Run tests inside a file in parallel too | false |
| `timeout` | top | Per-test timeout | 30 seconds |
| `expect.timeout` | top (`expect`) | Per web-first assertion timeout | 5 seconds |
| `reporter` | top | Output format(s) | `list` locally, `dot` on CI |
| `webServer` | top | Start the app before tests | none |
| `baseURL` | `use` | Prefix for `page.goto('/path')` | none |
| `trace` | `use` | When to record a trace | off |
| `screenshot` | `use` | When to take screenshots | off |
| `video` | `use` | When to record video | off |
| `actionTimeout` | `use` | Per action (`click`, `fill`) | none (waits up to test timeout) |
| `navigationTimeout` | `use` | Per navigation (`goto`) | none |

Defaults above are from the official docs; confirm any you quote for your version [docs: test-configuration, test-use-options].

#### Trace, screenshot and video values

| Option | Common values |
|---|---|
| `trace` | `'on-first-retry'` (a good CI default), `'retain-on-failure'`, `'on'`, `'off'` |
| `screenshot` | `'only-on-failure'`, `'on'`, `'off'` |
| `video` | `'retain-on-failure'`, `'on-first-retry'`, `'on'`, `'off'` |

#### Reporters

| Reporter | Use |
|---|---|
| `html` | Browsable report for people |
| `junit` | XML that Jenkins and Azure DevOps understand |
| `json` | Machine-readable results |
| `list` / `dot` / `line` | Console output |
| `github` | Annotations in GitHub Actions |

### When to use it, when not, trade-offs

**Use:** one config for everything, with CI differences driven by `process.env.CI`.

**Do not:** scatter command-line flags across scripts, or create several near-identical config files. Use projects instead.

**Trade-offs:**
- Retries make a suite green but can hide real flakiness. A test that fails and then passes on retry is reported as **flaky**, not passed, so watch that number instead of ignoring it.
- `workers: 1` on CI is safe but slow; more workers are faster but need an environment that can handle them.
- Recording trace and video costs disk and time; `on-first-retry` or `retain-on-failure` keeps the cost low.

### Worked examples and exact surface to remember

**1. A CI-aware config.**

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 2 : undefined,
  reporter: [['html'], ['junit', { outputFile: 'results/junit.xml' }]],
  use: {
    baseURL: process.env.BASE_URL ?? 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
  ],
});
```

**Does:** forbids `test.only` on CI, retries twice only on CI, writes an HTML and a JUnit report, records a trace on the first retry, and runs two browser projects [docs: test-configuration]. **You see:** on CI a committed `test.only` makes the run fail with an error, and a flaky test shows as "flaky" in the report with a trace attached.

**2. Starting the app with `webServer`.**

```typescript
webServer: {
  command: 'npm run dev',
  url: 'http://localhost:3000',
  reuseExistingServer: !process.env.CI,
},
```

**Does:** starts the dev server before tests and waits for the URL to respond [docs: test-webserver]. **You see:** tests run against a live app without a manual start; locally an already-running server is reused.

**3. Timeouts at four levels.**

```typescript
export default defineConfig({
  timeout: 30_000,              // whole test
  expect: { timeout: 5_000 },   // each web-first assertion
  use: { actionTimeout: 10_000, navigationTimeout: 30_000 },
});
// one test only:
test('slow report', async ({ page }) => {
  test.setTimeout(90_000);
});
```

**Does:** sets the test, assertion, action and navigation limits, and overrides the test limit for one test. **You see:** a timeout message that names which limit was hit.

**4. Per-project overrides.**

```typescript
projects: [
  { name: 'staging', use: { baseURL: 'https://staging.example.com' } },
  { name: 'mobile', use: { ...devices['Pixel 7'] } },
],
```

**Does:** runs the tests under different settings from one config. **You see:** each test appears once per project in the report.

### Broken -> fixed

**Trap: two `use` blocks in the same config.**

```typescript
export default defineConfig({
  use: { navigationTimeout: 30000, actionTimeout: 10000 },
  // ...
  use: { screenshot: 'only-on-failure', trace: 'on-first-retry' },  // replaces the first
});
```

**Does:** a repeated key in an object keeps only the last value. **You see:** the timeouts silently disappear, because the second `use` replaces the first.

**Fixed:** put everything in one `use` object.

**Second trap: relying on retries to hide a flaky test.** The report marks it flaky; fix the cause, such as the wrong wait, shared data or an environment issue, instead of raising `retries`.

### Commands to run

```bash
npx playwright test                              # run with the config
npx playwright test --project=chromium           # one project
npx playwright test --retries=0                  # override retries for a debugging run
npx playwright test --reporter=list              # override the reporter
npx playwright test --trace on                   # force traces for this run
npx playwright show-report                       # open the last HTML report
npx playwright test -c playwright.ci.config.ts  # use another config file
```

**Does:** override config values from the command line for one run [docs: test-cli]. **You see:** command-line flags win over the config for that run only.

### Manual angle

A manual tester follows a test plan that fixes the environment, browser and data first. The config is that plan written
as code, so every run starts from the same conditions.

### Automation angle

Keep one config, vary it with environment variables and projects, and make failures debuggable by default (trace on
first retry, report artifacts). Best level: config is part of CI; the pipeline should publish the HTML report and traces
as artifacts.

### Checklist

- One `use` block; no duplicate keys.
- `forbidOnly` and `retries` driven by `CI`.
- `baseURL` from an environment variable.
- Trace on first retry, screenshot on failure.
- `html` for people, `junit` for the CI system.
- `webServer` instead of a manual or hook-started server.

### Quick revision points

- `forbidOnly: !!process.env.CI` stops an accidental `test.only`.
- A retried-then-passed test is "flaky", not "passed".
- `use` is per test context; top level is per run.
- Test timeout 30 s and expect timeout 5 s are different things.
- `webServer` starts the app.
- CLI flags override the config for one run.

### Try it (10 minutes)

1. Run `npm init playwright@latest` and open the generated `playwright.config.ts`.
2. Add `forbidOnly: !!process.env.CI`, then add a `test.only` and run with `CI=true npx playwright test`.
3. Set `retries: 2`, make a test fail on its first attempt only (a counter outside the test), and open the HTML report.
4. Add `trace: 'on-first-retry'` and open the trace from the report.

**You see:** the run fails when `test.only` exists under `CI=true`, and a retried test is labelled flaky with a trace attached.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): a Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps.

**How I would set this up (standard practice):** one config, `forbidOnly` and `retries` tied to `CI`, `baseURL` from an environment variable, trace on first retry, HTML plus JUnit reports published as CI artifacts.

TODO(verify): the exact config values in BASES_PLAYWRIGHT (retries, workers, reporters). The resume says CI-ready execution on Azure DevOps, not the settings. The old note listed `retries: 2` on CI, `workers: 1`, JSON and JUnit reporters as "at NielsenIQ"; none are on the resume, so they were removed.
TODO(practice-project): replace the standard-practice example with the real practice project.

## Answer (say this)

> The Playwright config is one file that decides how tests run, and I make it CI-aware. `forbidOnly` fails the build if someone commits a `test.only`, and retries are on only in CI. A test that passes on retry is reported as flaky, so retries buy stability but I still fix the cause. I turn on traces for the first retry and publish the HTML and JUnit reports as artifacts, so failures are debuggable. Base URL comes from an environment variable, and different browsers or environments are projects. In my Playwright framework, CI-ready execution runs through Azure DevOps, which is why I keep the config CI-aware.

## Common interview Q&A

### Q: Why `forbidOnly` on CI?

A committed `test.only` would run a single test and let the pipeline look green. `forbidOnly: !!process.env.CI`
makes the run fail instead.

### Q: Why retries only on CI?

Locally you want a fast failure to debug. On CI, retries absorb occasional infrastructure noise, but a test that passes
on retry is marked flaky, so I track and fix it.

### Q: Trace or video?

A trace has the actions, DOM snapshots, network and console, and you can step through it. Video is just the recording.
I use trace on first retry as the default.

### Q: What timeouts exist?

Test timeout (30 s default), assertion timeout (5 s), and optional action and navigation timeouts. There is no default
action timeout, so a stuck action waits until the test timeout.

### Q: How do you run against several environments?

`baseURL` from an environment variable, or one project per environment, so the same tests run unchanged.

### Q: How does the app start in CI?

The `webServer` option starts it and waits for the URL, instead of a manual step or a hook.

### Q: Where do reports come from?

Reporters in the config: HTML for people, JUnit for the CI system, and they are published as pipeline artifacts.

## Weak areas to watch

- Duplicate `use` blocks, so the first silently disappears.
- Using retries to hide flakiness without tracking the flaky count.
- Hard-coded URLs in tests instead of `baseURL`.
- Not recording traces or reports in CI.
- Confusing the test timeout with the assertion timeout.
- Quoting exact CI settings you cannot show from your own project.

## Key takeaway

> **One config, driven by environment: `forbidOnly` and retries on CI, traces and reports for debugging, projects for browsers and environments.**
