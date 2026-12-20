# CI/CD - GitHub Actions with Playwright

## What it is

GitHub Actions is GitHub's built-in CI service. A **workflow** is a YAML file in `.github/workflows/` that starts on an event (push, pull request, schedule), runs **jobs** on a runner machine, and each job runs **steps**. For Playwright, the workflow checks out the code, installs Node and the browsers, runs the tests, and uploads the report.

It solves "the suite only runs on my laptop". It sits at the end of the testing lifecycle: every change is tested automatically and the evidence is kept.

## Why it matters

Interviewers ask this to see whether your automation is operational or only a set of local scripts.

- **Weak answer:** "I run `npx playwright test` in a pipeline."
- **Strong SDET answer adds:** the full step order, why `--with-deps` is needed, why the report upload must run even when tests fail, sharding with merged blob reports, secrets handling, and the cost trade-off of sharding versus faster alternatives.

## Topic breakdown

### How it works, in plain words

GitHub starts a fresh virtual machine (the runner) for every job. Nothing is installed from your last run, so the workflow has to install Node, your npm packages and the Playwright browsers every time. When the job ends, the machine is thrown away, so anything you want to keep, such as the HTML report or traces, must be uploaded as an **artifact**. A step that follows a failed step is skipped by default, which is why the upload step needs a condition that lets it run after test failures. GitHub also sets the `CI` environment variable to `true`, which your Playwright config can read to turn on retries and `forbidOnly`.

### Main subtopics, terms and exact wording

#### Workflow vocabulary

| Term | Meaning |
|---|---|
| `on:` | Trigger: `push`, `pull_request`, `schedule` (cron), `workflow_dispatch` (manual) |
| `jobs.<id>.runs-on` | Runner image, for example `ubuntu-latest` |
| `steps` | Ordered list; each is `uses:` (an action) or `run:` (a shell command) |
| `strategy.matrix` | Runs the same job several times with different values (shards, browsers) |
| `needs:` | Makes a job wait for other jobs |
| `if:` | Condition on a job or step; `${{ !cancelled() }}` runs it after a failure too |
| `secrets.NAME` | Encrypted value stored in repository settings |
| artifact | A file or folder uploaded from a job and kept for some days |

#### The steps that matter

| Step | Why |
|---|---|
| `actions/checkout` | Gets the code |
| `actions/setup-node` | Installs Node; `cache: 'npm'` caches npm downloads |
| `npm ci` | Clean, lockfile-exact install |
| `npx playwright install --with-deps` | Browsers plus the OS libraries they need |
| `npx playwright test` | The run; reads `CI=true` |
| `actions/upload-artifact` with `if: ${{ !cancelled() }}` | Keeps the report even when tests fail |

### When to use it, when not, trade-offs

**Use:** the code is on GitHub and you want tests on every pull request and on a schedule.

**Not the first choice:** when the organisation's pipelines already live in another system (for example Azure DevOps); the ideas carry over but the syntax differs.

**Trade-offs:**
- Sharding cuts wall-clock time but costs more runner minutes: four runners for 10 minutes is roughly the compute of one runner for 40.
- Caching browsers: the Playwright docs say it is not recommended, because restoring the cache takes about as long as downloading, and the Linux OS libraries cannot be cached [docs: ci]. Cache npm instead with `setup-node`.
- Tiered triggers (smoke on pull requests, full run on merge, nightly cross-browser) often give faster feedback than adding runners.
- Reports and traces can contain tokens or source; upload them only to trusted places [docs: ci-intro].

### Worked examples and exact surface to remember

**1. Baseline workflow (shape from the official page).**

```yaml
name: Playwright Tests
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: lts/*
          cache: 'npm'
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npx playwright test
        env:
          BASE_URL: ${{ secrets.BASE_URL }}
      - uses: actions/upload-artifact@v5
        if: ${{ !cancelled() }}
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 30
```

**Does:** on every push or pull request to `main`, installs everything, runs the suite and uploads the HTML report even if tests failed [docs: ci-intro]. **You see:** a run in the Actions tab; under the run summary an artifact named `playwright-report` you can download and open with `npx playwright show-report <folder>`. Action versions move; check the official page for the current ones. The `timeout-minutes` line is an addition for safety, the docs page itself uses `globalTimeout` in the config instead.

**2. Sharded run with merged report.**

```yaml
jobs:
  playwright-tests:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        shardIndex: [1, 2, 3, 4]
        shardTotal: [4]
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: lts/*
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npx playwright test --shard=${{ matrix.shardIndex }}/${{ matrix.shardTotal }}
      - uses: actions/upload-artifact@v5
        if: ${{ !cancelled() }}
        with:
          name: blob-report-${{ matrix.shardIndex }}
          path: blob-report
          retention-days: 1

  merge-reports:
    if: ${{ !cancelled() }}
    needs: [playwright-tests]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: lts/*
      - run: npm ci
      - uses: actions/download-artifact@v5
        with:
          path: all-blob-reports
          pattern: blob-report-*
          merge-multiple: true
      - run: npx playwright merge-reports --reporter html ./all-blob-reports
      - uses: actions/upload-artifact@v5
        with:
          name: html-report--attempt-${{ github.run_attempt }}
          path: playwright-report
          retention-days: 14
```

**Does:** runs four shard jobs in parallel, each uploading a blob report, then a merge job downloads them all and builds one HTML report [docs: test-sharding]. **You see:** four shard jobs plus a `merge-reports` job, and one artifact `html-report--attempt-1` that lists tests from all shards.

**3. Config for blob reports on CI.**

```typescript
// playwright.config.ts
export default defineConfig({
  reporter: process.env.CI ? 'blob' : 'html',
});
```

**Does:** writes a blob report to `blob-report/` on CI and an HTML report locally [docs: test-sharding]. **You see:** a `blob-report` folder after a CI run, `playwright-report` after a local run.

**4. Tiered triggers.**

```yaml
on:
  pull_request:            # smoke only, fast
  push:
    branches: [ main ]     # full regression
  schedule:
    - cron: '0 2 * * *'    # nightly
```

```yaml
- run: npx playwright test --grep @smoke
```

**Does:** starts the workflow on three kinds of event; the second block runs only tests tagged `@smoke`. **You see:** a short run on pull requests and a nightly run listed with the `schedule` event. You would use an `if: github.event_name == 'pull_request'` condition (or separate workflow files) to choose which command runs when.

### Broken -> fixed

**Trap: the report upload is skipped when tests fail.**

```yaml
- run: npx playwright test
- uses: actions/upload-artifact@v5
  with:
    name: playwright-report
    path: playwright-report/
```

**Does:** uploads the report only if the test step succeeded. **You see:** a red run with no artifact, the moment you need one.

**Fixed:** add `if: ${{ !cancelled() }}` (the official docs form) or `if: always()` to the upload step. `!cancelled()` still skips the upload when someone cancels the run, `always()` runs even then.

**Second trap:** a shard matrix without `fail-fast: false` cancels the other shards when one fails, so you only see part of the results. **Third trap:** skipping `--with-deps` gives browser launch errors on a clean runner.

### Commands to run

```bash
npm ci                                          # clean install from the lockfile
npx playwright install --with-deps              # browsers plus OS libraries (Linux)
npx playwright test --shard=1/4                 # run the first quarter
npx playwright test --reporter=blob             # write a blob report
npx playwright merge-reports --reporter html ./all-blob-reports   # merge shard reports
npx playwright show-report playwright-report    # serve a downloaded HTML report
```

**Does:** the commands the workflow runs, usable locally too [docs: ci-intro, test-sharding]. **You see:** the install logs, the `Running N tests using M workers` line, and the report opening in the browser for `show-report`.

### Manual angle

A manual tester does a smoke check before release by hand. A pipeline does the same check on every pull request, so a manual tester spends time on exploratory work instead.

### Automation angle

Run a fast smoke tier on pull requests, a full run on merge, and a nightly run for slow or cross-browser suites. Keep tests independent so they can be sharded. Best level: CI is the execution layer; fix slow tests (UI login, setup) at the API or fixture level before buying more runners.

### Checklist

- `--with-deps` on browser install.
- Upload step runs after failures (`!cancelled()` or `always()`).
- `fail-fast: false` on a shard matrix.
- Blob reporter plus a merge job for sharded runs.
- Secrets in GitHub Secrets, never in the file.
- Timeout set on the job or `globalTimeout` in the config.
- Trigger tiers decided before adding runners.

### Quick revision points

- Workflow, jobs, steps, runner, artifact.
- GitHub sets `CI=true`; Azure Pipelines examples set it explicitly.
- `--with-deps` installs OS libraries.
- Upload step needs a condition to run after failure.
- Sharding: matrix, `--shard`, blob, `merge-reports`.
- Docs advise against caching browsers; cache npm.

### Try it (10 minutes)

1. In any small repo with a Playwright test, create `.github/workflows/playwright.yml` from example 1.
2. Push it and open the Actions tab.
3. Make one test fail on purpose, push again, and check that the artifact is still uploaded.
4. Remove the `if:` line and push; compare.

**You see:** (as the docs describe) an artifact present after the failing run, and absent without the condition.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps. The resume lists GitHub Actions in the skills line; it does not describe a GitHub Actions pipeline in a project.

**How I would set this up (standard practice):** a workflow with checkout, Node, `npm ci`, `install --with-deps`, the test run, and a report upload that runs after failures; smoke on pull requests, full run on merge; sharding with blob reports only if one runner is still too slow.

TODO(verify): the resume does not state a GitHub Actions pipeline. Removed from the old note: "My day-to-day pipeline", the "at NielsenIQ" framing and the claim that tiered triggers or caching were used. Say the number only, not the cause.
TODO(practice-project): replace the standard-practice example with a real workflow in the practice project.

## Answer (say this)

> A Playwright workflow in GitHub Actions checks out the code, sets up Node, runs `npm ci`, installs browsers with `--with-deps`, runs the tests and uploads the report. The step people miss is the upload condition: without `!cancelled()` or `always()` the report is skipped exactly when tests fail. I would add a job timeout, keep secrets in GitHub Secrets, and shard with a matrix using blob reports and a merge job only when one runner is too slow, because sharding trades money for time. I would try smoke on pull requests first. My resume lists GitHub Actions in skills; my project CI runs on Azure DevOps.

## Common interview Q&A

### Q: Walk me through a Playwright workflow.

Checkout, setup-node, `npm ci`, `npx playwright install --with-deps`, run tests, upload the report with a condition that also runs after failures. `--with-deps` brings the OS libraries; without it browsers fail to launch on a clean runner.

### Q: How do you make CI failures debuggable?

Upload the HTML report and traces as artifacts after every run, and set `trace: 'on-first-retry'` in the config. A failure then becomes a trace replay instead of guessing from a stack trace.

### Q: How does sharding work here?

A matrix runs `--shard=i/n` per job with the blob reporter, each job uploads its blob report, and a merge job downloads them and runs `merge-reports`. Use `fail-fast: false` so all shards report.

### Q: Should you cache browsers?

The Playwright docs advise against it: restoring takes about as long as downloading and OS libraries cannot be cached. I would cache npm with `setup-node` and look elsewhere for speed.

### Q: How do you handle secrets?

GitHub Secrets, passed to the step through `env`, read in the config with `process.env`. Never in the repo or the workflow file.

### Q: The pipeline is too slow. What do you do?

First remove waste in the tests (UI login and setup replaced by API setup), then tier the triggers, then shard. Sharding costs money, so it comes last.

### Q: Does `if: always()` equal `!cancelled()`?

Nearly. `always()` runs even when the run is cancelled; `!cancelled()` does not. The official Playwright page uses `!cancelled()`.

## Weak areas to watch

- Omitting `--with-deps`.
- An upload step with no condition.
- Shard matrix without `fail-fast: false` or without a merge step.
- Copying old action versions from memory; check the docs.
- Claiming a GitHub Actions project that the resume does not state.
- Crediting a specific technique for a CI speed-up you cannot show.

## Key takeaway

> **A pipeline is only useful if a red build comes with a report: upload artifacts even when tests fail, and add runners only after the free fixes.**
