# Reporting and Artifacts

> Related notes: `03_SELENIUM_JAVA/06_FRAMEWORK_AND_BUILD/04_Reporting_ExtentReports.md` (Java side) and `05_PROCESS_AND_TOOLING/05_Allure_Reporting.md` (Allure, which has adapters for both stacks and adds history and trends the built-in reporters do not have).

## What it is

Reporting is how test results reach people: the console while a run is live, an HTML report for debugging, XML or JSON for CI dashboards and tooling. **Artifacts** are the evidence a run leaves behind: traces, screenshots, videos and the report folder itself.

It solves the "CI is red and nobody can tell why" problem. It sits at the end of the execution layer: config decides what is recorded, the pipeline decides what is kept and published.

## Why it matters

The interviewer is checking whether you think about who consumes the output, and whether a CI failure is debuggable without re-running it on your laptop.

- **Weak answer:** "I use the HTML report."
- **Strong SDET answer adds:** several reporters for different audiences, the trace-on-first-retry trade-off (cost versus detail), artifact upload that still runs when tests fail, `open: 'never'` in CI, blob reports for shards, retention to control storage, and notifications that do not cause alert fatigue.

## Topic breakdown

### How it works, in plain words

Playwright Test runs your tests and sends every event (test started, step finished, test failed) to one or more **reporters**. Each reporter turns those events into its own output: the `list` reporter prints lines, `html` builds a folder you open in a browser, `junit` writes XML that CI tools understand. You can use several at once. Separately, the `use` options (`trace`, `screenshot`, `video`) tell Playwright which **artifacts** to record while tests run; they are written under `test-results/`. None of this survives the CI agent by itself: the pipeline must publish the folders, and it must do so even when the test step failed. [docs: test-reporters]

### Main subtopics, terms and exact wording

#### Built-in reporters

| Reporter | Output | Audience / note |
|---|---|---|
| `list` | One line per test, live | Default locally |
| `line` | Single updating line | Quiet console, still shows failures |
| `dot` | One character per test | Default on CI |
| `html` | Folder with `index.html` | Debugging a failure; traces are viewable in it |
| `json` | JSON file | Custom metrics tooling |
| `junit` | XML file | CI dashboards (Azure DevOps, Jenkins) |
| `blob` | Zip in `blob-report/` | Sharded runs, merged later |
| `github` | Annotations in the GitHub Actions log | Inline failure markers on GitHub |
| `failures` | Only failing tests' details | Short console output |
| `perfetto` | Trace-style timing output | Run timing analysis (TODO(verify): when to mention; rarely asked) |

Third-party reporters such as Allure and Extent are separate tools, not built in. Allure adapters exist for Playwright (see the Allure note). The resume lists both Allure and Extent Reports under tools; do not describe what was built with them beyond that. [docs: test-reporters]

#### HTML reporter options

| Option | Values | Notes |
|---|---|---|
| `outputFolder` | path, default `playwright-report` | Folder the report is written to |
| `open` | `'always'`, `'never'`, `'on-failure'` (default) | Set `'never'` in CI so nothing tries to serve and open a browser |
| env var | `PLAYWRIGHT_HTML_OPEN` | Overrides the open behaviour without editing config |

#### JUnit reporter options

| Option | Effect |
|---|---|
| `outputFile` | Path of the XML file; without it the XML prints to stdout |
| `onlyFailures` | Include only unexpected, flaky and interrupted tests |
| `includeProjectInTestName` | Prefix each test name with its project |
| `addFileAttribute` | Add a `file` attribute to each test case |
| `stripANSIControlSequences` | Remove colour codes from the text |

Each has a `PLAYWRIGHT_JUNIT_*` environment variable. [docs: test-reporters]

#### Artifact settings (the `use` block)

| Setting | Values | Typical choice | Why |
|---|---|---|---|
| `trace` | `'off'`, `'on'`, `'retain-on-failure'`, `'on-first-retry'`, `'on-all-retries'`, `'retain-on-first-failure'` | `'on-first-retry'` | Full detail, paid only when something failed |
| `screenshot` | `'off'`, `'on'`, `'only-on-failure'` | `'only-on-failure'` | Cheap quick glance |
| `video` | `'off'`, `'on'`, `'retain-on-failure'`, `'on-first-retry'` | `'retain-on-failure'` | Visual context, deleted on pass |

`'on-first-retry'` records only when retries are enabled and a test fails; with `retries: 0` it never records a trace. [docs: test-use-options] [docs: trace-viewer]

#### What a trace contains

Every action, a DOM snapshot before and after each step, network requests and responses, console messages, and timing. It is a zip, opened with the trace viewer (or from the HTML report). [docs: trace-viewer]

### When to use it, when not, trade-offs

**Use:** several reporters on CI (`list`/`dot` for the console, `html` for debugging, `junit` for the dashboard); `trace: 'on-first-retry'` with at least one retry on CI; always upload artifacts.

**Do not:** use only the HTML reporter (no dashboard, no trends); set `trace: 'on'` for every test routinely (slow, large); leave HTML `open` at its default in CI; notify on every run.

**Trade-offs:**
- More reporters mean more files to publish, but each serves a different reader.
- Trace on first retry costs a retry (extra run time) on a failing test, in exchange for low overhead on passing tests. A test that fails with `retries: 0` has no trace.
- Videos and traces are large: retention days trade debugging history against storage cost.
- Retries that hide flakiness are a risk; the report marks a test that passed on retry as flaky, so watch that list.

### Worked examples and exact surface to remember

**1. Multiple reporters in the config.**

```typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  retries: process.env.CI ? 2 : 0,
  reporter: [
    ['list'],
    ['html', { outputFolder: 'playwright-report', open: 'never' }],
    ['junit', { outputFile: 'test-results/junit.xml' }],
    ['json', { outputFile: 'test-results/results.json' }],
  ],
});
```

**Does:** prints a live list, and writes an HTML report, a JUnit XML file and a JSON file after the run [docs: test-reporters]. **You see:** live test lines in the console, then `playwright-report/index.html`, `test-results/junit.xml` and `test-results/results.json` on disk; the HTML report is not auto-opened.

**2. Artifact settings.**

```typescript
export default defineConfig({
  use: {
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },
});
```

**Does:** records a trace only when a failed test is retried, and keeps a screenshot and a video only for failures [docs: test-use-options]. **You see:** files under `test-results/<test-folder>/` only for failing tests (`trace.zip`, a screenshot, a video).

**3. Replay a trace.**

```bash
npx playwright show-trace test-results/some-test-folder/trace.zip
```

**Does:** opens the trace viewer on that file [docs: trace-viewer]. **You see:** a timeline of actions with DOM snapshots, network and console panels. Comparing a passing trace with a failing one shows where they diverge.

**4. Upload artifacts even on failure (GitHub Actions).**

```yaml
- uses: actions/upload-artifact@v4
  if: ${{ !cancelled() }}
  with:
    name: playwright-report
    path: playwright-report/
    retention-days: 30
```

**Does:** uploads the report folder whether the test step passed or failed [docs: ci-intro]. **You see:** a `playwright-report` artifact on the workflow run; without the `if`, a failed test step skips this step and nothing is uploaded.

**5. Publish results in Azure DevOps (shape only).**

```yaml
- script: npx playwright test
  displayName: Run Playwright tests
- task: PublishTestResults@2
  condition: succeededOrFailed()
  inputs:
    testResultsFormat: JUnit
    testResultsFiles: test-results/junit.xml
- task: PublishPipelineArtifact@1
  condition: succeededOrFailed()
  inputs:
    targetPath: playwright-report
    artifact: playwright-report
```

**Does:** feeds the JUnit file to the Tests tab and publishes the HTML report as a pipeline artifact, both even after a failed run. **You see:** the run's Tests tab with pass/fail counts, and a downloadable `playwright-report` artifact. TODO(verify): task names and inputs against the Azure DevOps docs; this is standard-practice shape, not copied from the resume project.

**6. Sharded runs: blob reports merged into one HTML report.**

```bash
npx playwright test --shard=1/4 --reporter=blob
npx playwright merge-reports --reporter html ./all-blob-reports
```

**Does:** each shard writes a blob zip; `merge-reports` combines the collected blobs into one HTML report [docs: test-sharding]. **You see:** one report containing the tests of every shard.

### Broken -> fixed

**Trap: the artifact upload step is skipped exactly when tests fail.**

```yaml
# broken
- script: npx playwright test
- uses: actions/upload-artifact@v4
  with:
    name: playwright-report
    path: playwright-report/
```

**Does:** uploads only if every earlier step succeeded. **You see:** a red run with no report to download, so you re-run locally and guess.

**Fixed:** add `if: ${{ !cancelled() }}` (or `if: always()`) on GitHub Actions, or `condition: succeededOrFailed()` on Azure DevOps.

**Second trap:** the HTML reporter left at `open: 'on-failure'` in CI can try to serve the report and block the job; set `open: 'never'`. **Third trap:** `trace: 'on-first-retry'` with `retries: 0` records nothing.

### Commands to run

```bash
npx playwright test --reporter=html          # choose a reporter from the CLI
npx playwright test --reporter=list,junit    # several reporters (junit needs an output path in config or env)
npx playwright show-report                   # open the last HTML report
npx playwright show-report ./playwright-report
npx playwright show-trace path/to/trace.zip  # replay a trace
npx playwright test --trace on               # force traces for this run
npx playwright test --shard=2/4 --reporter=blob
npx playwright merge-reports --reporter html ./all-blob-reports
```

**Does:** pick reporters, open reports and traces, force tracing, and handle sharded blob reports [docs: test-reporters] [docs: test-cli]. **You see:** a browser tab with the report or trace viewer, or report files on disk. TODO(verify): the exact way to pass a JUnit output path with `--reporter=list,junit` (the docs describe a `PLAYWRIGHT_JUNIT_OUTPUT_FILE` environment variable; the CLI combination is not confirmed here).

### Manual angle

A manual tester reports a defect with steps, screenshot, environment and expected versus actual. Artifacts are the automated equivalent: a trace, screenshot and video are the evidence attached to the failure.

### Automation angle

Automate: report generation, artifact upload, dashboard publishing, notification on main-branch failure. Keep human: reading the flaky list and deciding what to fix. Best level: CI pipeline plus config. Report to developers (your change broke this, here is the trace), to the team (first-attempt pass rate, run time trend, flaky list), and to management in terms they can act on (feedback speed, escapes, maintenance cost), not raw test counts. Notify on main-branch failures, not every run, or people mute the channel.

### Checklist

- Several reporters for different audiences.
- `open: 'never'` for HTML in CI.
- JUnit published to the CI dashboard.
- `trace: 'on-first-retry'` and `retries` of at least 1 on CI.
- `screenshot: 'only-on-failure'`, `video: 'retain-on-failure'`.
- Artifacts uploaded with an always-run condition.
- Retention set to control storage cost.
- Blob reports and `merge-reports` for shards.
- Notifications on main failures only.

### Quick revision points

- Reporters: list, line, dot, html, json, junit, blob, github.
- Default HTML `open` is `'on-failure'`; use `'never'` on CI.
- `'on-first-retry'` needs retries to be above zero.
- Upload step needs `!cancelled()` / `always()` / `succeededOrFailed()`.
- Blob reporter plus `merge-reports` for shards.
- Retries are a trace-capturing tool; a flaky pass is still a flag.

### Try it (10 minutes)

1. On any demo site, write one test with a wrong assertion. Set `retries: 1`, `trace: 'on-first-retry'` and the `html` and `junit` reporters.
2. Run `npx playwright test`, then `npx playwright show-report`.
3. Open the trace from the report and step through it; find the failing action.
4. Set `retries: 0`, run again, and check whether a trace exists.

**You see:** (per the docs) a trace on the retry in step 2, and none in step 4; confirm this yourself and tell Claude if it does not hold.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): a Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps. The resume also lists Allure and Extent Reports among tools.

**How I would set this up (standard practice):** `list` plus `html` (open `never`) plus `junit` reporters, `trace: 'on-first-retry'` with retries on CI, failure-only screenshots and video, JUnit published to the pipeline's Tests tab, the report folder published as an artifact with an always-run condition, and blob reports merged if the suite is sharded.

TODO(verify): the resume does not state which reporters, trace settings or dashboards BASES_PLAYWRIGHT uses. Removed from the old note: "at NielsenIQ we ..." claims about debugging economics, the "changed our debugging economics" story, and the cause attributed to the trace workflow.
TODO(practice-project): replace the standard-practice example with the real practice project.

## Answer (say this)

> I run several reporters at once, because each audience needs something different: HTML to debug a failure, JUnit XML so the CI dashboard shows results over time, and a console reporter for live feedback. The artifact settings matter just as much: a trace on first retry, with screenshots and video kept only on failure, uploaded with an always-run condition so they survive a red build. Without that, a CI failure is guesswork. My Playwright framework's CI-ready execution runs on Azure DevOps, so artifacts must be published there too. For sharded runs I use blob reports and merge them into one.

## Common interview Q&A

### Q: What reporters do you use?

Several at once. HTML for debugging, JUnit XML so the CI dashboard gets results and trends, a console reporter for live output, and JSON when I need to compute something like first-attempt pass rate.

### Q: Why `trace: 'on-first-retry'` and not always on?

Cost. Traces are slow to produce and large to store. On first retry, I pay only when a test failed. It needs retries enabled, otherwise nothing is recorded.

### Q: How do you make a CI failure debuggable?

Record a trace, screenshot and video on failure and upload them with an always-run condition. Then a failure is a replay of the run, not a guess.

### Q: Why is `open: 'never'` needed on CI?

The HTML reporter's default is `'on-failure'`, which can try to serve and open the report. On a headless agent that can hang the job.

### Q: How do you handle reports from sharded runs?

Use the `blob` reporter on each shard, collect the blob zips, and run `npx playwright merge-reports --reporter html`.

### Q: How do you report to management?

In terms they can act on: feedback speed, escapes prevented, maintenance cost. Not test counts, which mean little outside QA.

### Q: How do you avoid alert fatigue?

Notify on main-branch failures only. PR comments suit per-change feedback because developers are already looking there.

### Q: Have you used Allure or Extent?

They are on my resume as tools. Allure adds history and trends the built-in reporters lack. I would describe only what I can show hands-on. TODO(verify): which one was used where.

## Weak areas to watch

- Forgetting the always-run condition on the upload step.
- Using only the HTML reporter (no dashboard or trend).
- Setting `trace: 'on'` for everything.
- Expecting traces from `on-first-retry` with `retries: 0`.
- Leaving HTML `open` at the default in CI.
- Treating a pass-on-retry as green and ignoring flaky tests.
- Claiming the trace workflow made CI faster; the resume does not say that.

## Key takeaway

> **Several reporters for several readers, a trace on first retry, and artifacts uploaded even when the run is red: a failure you cannot replay is a failure you will retry until it passes.**
