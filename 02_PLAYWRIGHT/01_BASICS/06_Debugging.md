# Debugging

## What it is

Debugging is the process of classifying and proving why a Playwright test failed:
application bug, locator issue, wait/timing issue, data issue, environment issue,
assertion issue, or CI-only problem.

## Why it matters

At 4+ years, "I rerun it" is not enough. Interviewers expect a systematic debugging
workflow using trace, screenshot, video, console/network evidence, and local reproduction.

- **Weak answer:** "I rerun it, or increase the timeout."
- **Strong SDET answer adds:** classify first, trace as the main artifact, local reproduction with the CI command, and root cause over symptom.

## Topic breakdown

### How it works, in plain words

Debugging a Playwright failure means turning a red test into a named cause. The error message tells you the family (strict mode, timeout, assertion, closed page, auth). The call log under it shows what Playwright was waiting for. The trace goes further: it records every action with before/after DOM snapshots, network calls, console output and screenshots, and you can replay it after the run, even from CI. The evidence has to be switched on in config, and the setting matters: `on-first-retry` only records when a test is retried, so it needs `retries` above 0.

### Main subtopics, terms and exact wording

| Tool                 | Use                                                          |
| -------------------- | ------------------------------------------------------------ |
| Trace viewer         | Replay actions, DOM snapshots, network, console, screenshots |
| HTML report          | See failed tests, retries, attachments                       |
| Video                | Watch visible browser behavior                               |
| Screenshot           | Capture final/failed state                                   |
| UI mode              | Explore and debug locally                                    |
| Inspector/debug mode | Step through test                                            |
| Console/network logs | Separate frontend/API/environment problems                   |
| Error message        | Classify failure family                                      |

Debug order:

1. Read error message.
2. Open trace/report.
3. Check locator/action/assertion line.
4. Check app state, data, network, console.
5. Reproduce locally with same command/config.
6. Fix the cause, not only the symptom.

### When to use it, when not, trade-offs

**Use:** trace for CI failures, `--ui` or `--debug` locally, `page.pause()` to stop at one point, console/network listeners when the front end or API is suspect.

**Do not:** rerun until green, raise a timeout without reading the call log, or debug from a screenshot when a trace exists.

**Trade-off:** traces and videos on every test cost storage and time. Record on failure or on retry only.

### Worked examples and exact surface to remember

```bash
npx playwright test --debug
npx playwright test tests/login.spec.ts --headed
npx playwright test --ui
npx playwright show-report
npx playwright show-trace trace.zip
```

**Does:** the debug-related commands. **You see:** `--debug` opens the Inspector in a headed browser, one worker, no timeout; `--headed` shows the browser; `--ui` opens UI mode; `show-report` serves the HTML report; `show-trace` opens a trace file.

```typescript
await page.pause();
page.on('console', msg => console.log(msg.text()));
page.on('requestfailed', request => console.log(request.url(), request.failure()));
```

**Does:** stops the test at that line and opens the Inspector; the two listeners print console messages and failed requests. **You see:** the Inspector with Resume and Step buttons, and log lines in the terminal.

### Broken -> fixed

**Trap: `on-first-retry` with no retries.**

```typescript
export default defineConfig({
  retries: 0,
  use: { trace: 'on-first-retry' },
});
```

**Does:** records a trace only when a test runs again after a failure, but with `retries: 0` there is no second run. **You see:** no trace for a first-run failure. The docs say `on-first-retry` records a trace only when a test is retried for the first time, and that `retain-on-failure` is the option when you do not enable retries [docs: trace-viewer, trace-viewer-intro].

**Fixed:** either retry on CI, or keep failed traces without retries.

```typescript
export default defineConfig({
  retries: process.env.CI ? 2 : 0,
  use: { trace: process.env.CI ? 'on-first-retry' : 'retain-on-failure' },
});
```

**Does:** retries twice on CI and traces the first retry; locally keeps a trace for any failure. **You see:** a `trace.zip` for a failing test in both places: `retain-on-failure` records every test and removes the trace from passing runs [docs: trace-viewer].

### Commands to run

```bash
npx playwright test --trace on                 # force a trace for every test, once
npx playwright test --ui                       # UI mode: timeline, DOM snapshot, network
npx playwright test --debug                    # Inspector (PWDEBUG=1 + headed + 1 worker + no timeout)
npx playwright test tests/a.spec.ts:10 --debug # debug one test by line
npx playwright test --last-failed              # rerun only what failed last time
npx playwright test --repeat-each=10 -g "flaky one"   # expose flakiness
npx playwright show-report
npx playwright show-trace test-results/<test>/trace.zip
```

**Does:** the full debugging toolkit. **You see:** `--last-failed` reruns only the previous failures; `--repeat-each=10` runs each test ten times; `show-trace` opens the Trace Viewer on a file [docs: test-cli]. In a `--debug` run, `playwright.locator('...')` in the browser console tests a locator live.

### Manual angle

Manual evidence habits help automation debugging. A good defect/debug note includes
build, environment, data, role, steps, expected/actual, screenshot/trace, and impact.

### Automation angle

Configure artifacts so failures are debuggable:

```typescript
export default defineConfig({
  use: {
    trace: 'on-first-retry',
    video: 'retain-on-failure',
    screenshot: 'only-on-failure'
  }
});
```

**Does:** records a trace on the first retry, a video and a screenshot when a test fails. **You see:** a `trace.zip` only for a retried test; see the broken-to-fixed pair below.

Trade-off: traces/videos on every test create storage noise. Use targeted artifact policy.

### Quick revision points

- Classify before fixing.
- Trace is the main debugging artifact.
- CI artifacts must upload on failure.
- Timeout is a symptom, not always a wait issue.
- Fix root cause, not just rerun.

### Try it (10 minutes)

1. On the todomvc demo write a test that fails on purpose (assert `toHaveText('Saved')` on a todo).
2. Run `npx playwright test --trace on` then `npx playwright show-report`. Open the failed test and its trace; find the failing action, the DOM snapshot and the Network tab.
3. Run `npx playwright test --ui` and re-run the test from there.
4. Put `retries: 0` with `trace: 'on-first-retry'` in the config and confirm no `trace.zip` appears; switch to `retain-on-failure` and confirm it does.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): Playwright + TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts and CI-ready execution on Azure DevOps.

**How I would set this up (standard practice):** classify the error, open the trace and HTML report; a locator/actionability problem usually shows the overlay, wrong element or missing state in the trace; for API/data issues check network and request context before calling it a product bug.

TODO(practice-project): replace with the real practice project.
TODO(verify): trace/report artifact settings actually used in BASES_PLAYWRIGHT CI.

## Answer (say this)

> I debug a Playwright failure by classifying it first, not by rerunning. Strict mode, timeout, actionability, assertion mismatch, closed page and 401 or 403 each point to a different cause. Then I open the trace, which replays actions with DOM snapshots, network, console and screenshots, plus the HTML report. For CI-only failures I reproduce locally with the same command and browser project, then compare data, environment and viewport. I configure trace on first retry so artifacts exist without storing everything. Retries reveal flakiness; they do not fix it. The goal is the root cause, whether product, locator, wait, data or environment, never just a longer timeout.


## Common interview Q&A

### Q: Test passes locally but fails in CI. What do you do?

Compare browser/project, environment, data, viewport, timing, secrets, baseURL, and
artifacts. Open trace first, then reproduce with the CI command.

### Q: What is trace viewer?

A Playwright artifact that replays the test with actions, DOM snapshots, screenshots,
console, and network information.

### Q: Why trace on first retry?

It captures useful failure detail without creating trace noise for every passing test.

### Q: What if the test is flaky?

Classify root cause: data, environment, selector, wait, app race, network, or assertion.
Retries reveal flakiness; they do not fix it.

## Weak areas to watch

- Rerunning until green without root cause.
- Treating every timeout as "need more wait".
- Not uploading traces on CI failure.
- Ignoring data/environment differences.
- Debugging from screenshot only when trace is available.
- Fixing with `force: true` instead of understanding actionability.

## Key takeaway

> **Classify before fixing: trace is the main artifact, retries reveal flakiness but do not fix it, and a timeout is a symptom.**
