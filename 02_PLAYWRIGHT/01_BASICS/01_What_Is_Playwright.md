# What Is Playwright

## What it is

Playwright is a modern web automation and test framework. For a Playwright-first SDET track, it
means Playwright Test with TypeScript: UI E2E automation, API-assisted setup/cleanup,
fixtures, assertions, reports, traces, and CI execution in one stack.

It is not only a Selenium replacement. It is a complete testing toolchain: browser
automation, test runner, fixtures, projects, web-first assertions, API client, and
debugging artifacts.

## Why it matters

Interviewers ask this to check whether you know why Playwright fits the project, not just
whether you can write `page.click()`.

Strong answer:

- Explain browser/context/page.
- Explain locators and auto-waiting.
- Explain web-first assertions.
- Explain trace debugging.
- Compare honestly with Selenium/Cypress.
- Connect it to BASES_PLAYWRIGHT and CI speed.

- **Weak answer:** "It is Selenium with newer syntax."
- **Strong SDET answer adds:** one toolchain (runner, fixtures, assertions, API client, traces), honest limits (no native mobile, no load testing, no magic against bad data), and a test-level decision: API vs UI vs manual.

## Topic breakdown

### How it works, in plain words

Your test file runs in Node.js. Playwright Test starts worker processes; each worker launches a browser, and every test gets its own fresh context and page through fixtures (the browser itself is shared across tests to save resources). Your code sends commands such as click or fill to the browser, and before it acts Playwright waits until the element is ready. When a test fails it can leave artifacts (trace, screenshot, video, HTML report) so the failure can be replayed later. That is why it is a toolchain and not only a driver: the runner, the waiting, the assertions and the evidence all come in one package.

### Main subtopics, terms and exact wording

| Area | Playwright gives | Interview signal |
|---|---|---|
| Browser support | Chromium, Firefox, WebKit | Cross-browser testing from one API |
| Test runner | `test`, fixtures, hooks, projects | Framework-level design |
| Isolation | Browser contexts | Parallel and multi-user testing |
| Locators | Role, label, text, test id, CSS/XPath | Stable element strategy |
| Auto-waiting | Actionability checks before actions | Less timing code |
| Assertions | Auto-retrying web assertions | Stable validation |
| Debugging | Trace, video, screenshots, UI mode | CI failures are explainable |
| API support | `request`, `page.request` | API setup/cleanup with UI tests |
| CI support | reporters, artifacts, sharding | Faster feedback loop |

#### Best fit

- Dynamic modern web apps.
- Critical E2E journeys.
- Regression smoke suites.
- Multi-browser checks.
- Multi-user role flows.
- UI tests that need API data setup.

#### Not the best fit

- Mobile native testing.
- Heavy load/performance testing.
- Dedicated Java-only API suites where RestAssured is already the standard.
- Pure unit tests owned by developers.

### When to use it, when not, trade-offs

**Use it for:** critical user journeys, regression smoke, cross-browser checks, multi-user role flows, UI tests that need API data setup (see Best fit above).

**Do not use it for:** native mobile apps, load testing, a Java-only API suite already on RestAssured, developer unit tests (see Not the best fit above).

**Trade-off:** UI E2E is slower and more fragile than API or unit tests. Playwright reduces timing flakiness; it does not remove data, environment or weak-assertion problems.

### Worked examples and exact surface to remember

```typescript
import { test, expect } from '@playwright/test';

test('dashboard opens', async ({ page }) => {
  await page.goto('/dashboard');
  await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
});
```

**Does:** opens `/dashboard` and waits until a heading named Dashboard is visible. **You see:** a passing result line. If the heading never appears, the assertion keeps retrying and fails when the 5 s assertion timeout ends [docs: test-assertions, test-timeouts]. TODO(verify): the exact failure text.

```bash
npm init playwright@latest
npx playwright test
npx playwright test --headed
npx playwright test --debug
npx playwright show-report
npx playwright show-trace trace.zip
```

**Does:** scaffolds a project, runs tests, opens the report and a trace. **You see:** `npm init playwright@latest` asks a few questions (language, tests folder, GitHub Actions file, install browsers); `npx playwright test` prints one line per test (the `list` reporter is the local default, `dot` on CI); `show-report` serves the HTML report in a browser (default port 9323) [docs: test-cli].

Key terms:

- Browser = browser process.
- Context = isolated browser profile/session.
- Page = tab inside a context.
- Locator = lazy element query.
- Web-first assertion = assertion that auto-retries.

### Broken -> fixed

**Trap: a relative URL with no `baseURL`.**

```typescript
// playwright.config.ts has no baseURL
await page.goto('/dashboard');
```

**Does:** tries to open a path with no host. **You see:** a navigation error, because a bare path has no host. The docs say `baseURL` is what allows navigating with just the path, for example `page.goto('/settings')` [docs: test-use-options]. TODO(verify): the exact error text.

**Fixed:** set the base once in the config, then relative paths work.

```typescript
export default defineConfig({
  use: { baseURL: 'https://app.example.com' },
});
```

**Does:** prefixes every `page.goto('/path')` with the base URL. **You see:** the same test now navigates to `https://app.example.com/dashboard` [docs: test-use-options].

### Commands to run

```bash
npm init playwright@latest          # scaffold project, config, example test
npx playwright install              # download browsers (add --with-deps on a fresh Linux CI box)
npx playwright test                 # run everything, headless
npx playwright test --headed        # watch the browser
npx playwright test --list          # list tests without running them
npx playwright test -g "dashboard"  # only tests whose title matches
npx playwright test --project=chromium
npx playwright test --ui            # interactive UI mode
npx playwright test --debug         # Inspector, headed, one worker, no timeout
npx playwright show-report          # open the HTML report
npx playwright codegen https://demo.playwright.dev/todomvc   # record a test
```

**Does:** the everyday command set; flags are from the official CLI page. **You see:** `--list` collects and reports the tests without running them; `--debug` is a shortcut for `PWDEBUG=1` plus `--timeout=0 --max-failures=1 --headed --workers=1`; `codegen` opens a browser and the Inspector while you click.

### Manual angle

Playwright does not replace manual QA thinking. Manual testing decides risk, scenarios,
data, exploratory areas, usability judgement, and release confidence. Playwright is the
automation layer for stable, repeatable checks.

### Automation angle

Use Playwright for repeated behavior that must be protected:

- login smoke,
- dashboard/load smoke,
- create/edit/delete critical flows,
- role-based access,
- cross-browser smoke,
- regression checks,
- API-assisted setup and cleanup before UI verification.

The trade-off is cost. UI E2E tests are slower and more fragile than API/unit tests, so
do not automate every manual case at UI level.

### Quick revision points

- Playwright = runner + browser automation + assertions + artifacts.
- Browser/context/page is the base architecture.
- Context isolation supports parallel and multi-user tests.
- Auto-waiting helps timing, not data/environment issues.
- Say UI E2E with API-assisted setup/cleanup.

### Try it (10 minutes)

1. Run `npm init playwright@latest` in an empty folder (accept the defaults).
2. Replace the example test with this one and run `npx playwright test --headed`:

```typescript
import { test, expect } from '@playwright/test';
test('add a todo', async ({ page }) => {
  await page.goto('https://demo.playwright.dev/todomvc');
  const box = page.getByPlaceholder('What needs to be done?');
  await box.fill('buy milk');
  await box.press('Enter');
  await expect(page.getByTestId('todo-title')).toHaveText('buy milk');
});
```

**Does:** adds one todo and asserts it appears. **You see:** a visible browser window (because of `--headed`), then a passing result line [docs: running-tests].
3. Run `npx playwright show-report`. Say aloud: browser, context, page, locator, web-first assertion, where each one appears in the test.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): Playwright + TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts and CI-ready execution on Azure DevOps.

**How I would set this up (standard practice):** UI tests for the critical journeys only, API calls for data setup and cleanup, fixtures for shared state, role/test-id locators, trace on failure, CI run through the pipeline.

TODO(verify): which of these (role/test-id locators, trace artifacts) are actually in BASES_PLAYWRIGHT; the old note claimed them but the resume does not.

## Answer (say this)

> Playwright is a complete web testing toolchain, not just a browser driver: it ships the test runner, fixtures, web-first assertions, an API request client and trace debugging in one package. I use it with TypeScript for UI end-to-end automation, with API calls handling setup and cleanup so the UI test covers only the journey. Against Selenium, the practical wins are browser contexts for isolation, auto-waiting before actions, auto-retrying assertions and trace viewer for CI failures. It does not remove flakiness caused by bad data or environments, and it is not for native mobile or load testing, so I still choose API, UI or manual by risk.


## Common interview Q&A

### Q: Why Playwright over Selenium?

Stronger auto-waiting, context isolation, modern locators, built-in trace debugging,
parallel execution, and API support. Selenium still has a large ecosystem and is valid
for legacy Java/grid setups.

### Q: Is Playwright only for UI?

No. It is mainly used for web UI E2E, but it also has `APIRequestContext`. In my project,
API calls help setup and cleanup data for UI tests.

### Q: Can Playwright remove all flaky tests?

No. It reduces timing flakiness, but failures can still come from data, environment,
network, bad selectors, unstable requirements, or weak assertions.

### Q: When would you not choose Playwright?

For mobile native apps, heavy load testing, or a dedicated Java-only API suite where
RestAssured is already mature.

## Weak areas to watch

- Saying Playwright is only Selenium with new syntax.
- Saying auto-waiting means no waits are ever needed.
- Treating UI automation as a replacement for API/unit/manual testing.
- Claiming Playwright removes all flakiness.
- Overclaiming mobile native or load testing.
- Saying Playwright MCP as project experience. Use: Playwright CLI workflows and GitHub
  Copilot Chat.

## Key takeaway

> **Playwright is runner + browser automation + assertions + artifacts in one toolchain; say "UI E2E with API-assisted setup/cleanup" and never claim it removes all flakiness.**
