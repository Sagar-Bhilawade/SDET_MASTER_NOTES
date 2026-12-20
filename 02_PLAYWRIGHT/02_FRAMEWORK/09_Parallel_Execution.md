# Parallel Execution and Sharding

## What it is

Parallel execution means running several tests at the same time. Playwright Test does it with **workers**: separate
processes on one machine, each running tests with its own browser. **Sharding** splits the suite across several
machines or CI jobs, and each machine then runs its share with its own workers.

It solves long run times as a suite grows. It sits in the execution layer, between the config and CI.

## Why it matters

Interviewers ask this to see whether you can keep feedback fast without making tests flaky. Speed is easy to add and
hard to add safely.

- **Weak answer:** "Playwright runs tests in parallel by default."
- **Strong SDET answer adds:** the unit of parallelism (files, unless `fullyParallel`), workers versus shards, what isolation Playwright gives and what it does not (data is yours to isolate), when to use serial mode, how to merge reports from shards, and how many workers are sensible on CI.

## Topic breakdown

### How it works, in plain words

Playwright starts several worker processes. By default each test **file** is given to one worker, and the tests inside that file run in order; different files run at the same time in different workers. Each test gets its own fresh browser context, so cookies and local storage are not shared. But the application's data, the database and any shared account are shared by every worker, so two tests that touch the same record can collide. With `fullyParallel`, individual tests, not just files, are spread across workers. Sharding is one step up: you tell each CI job `--shard=n/total`, and it runs only its slice of the tests.

### Main subtopics, terms and exact wording

#### Workers, files and tests

| Setting | Effect |
|---|---|
| `workers` (or `--workers`) | How many worker processes run at once; a number or a percentage like `'50%'` |
| default workers | About half the logical CPU cores |
| `fullyParallel: true` | Tests in the same file also run in parallel |
| `test.describe.configure({ mode: 'parallel' })` | Parallel tests inside one describe block |
| `test.describe.configure({ mode: 'serial' })` | Tests in the block run in order and stop at the first failure |
| `testInfo.workerIndex` / `testInfo.parallelIndex` | Identify the worker, useful for per-worker accounts or ports |

#### Workers versus shards

| | Workers | Shards |
|---|---|---|
| Where | One machine | Several machines or CI jobs |
| Flag | `--workers=N` | `--shard=n/total` |
| Limit | CPU and memory of that machine | Number of CI agents |
| Reports | One report | One per shard, which must be merged |

#### What is and is not isolated

| Isolated by Playwright | Your responsibility |
|---|---|
| Browser context per test | Shared database rows and accounts |
| Cookies and local storage | Unique test data (names, emails) |
| Page state | External services, files on disk, ports |

### When to use it, when not, trade-offs

**Use:** parallel by default; add workers while the machine has spare CPU; shard when one machine is still too slow.

**Do not:** run tests that must share state in parallel (put them in a serial block, or remove the shared state), and do not add workers beyond what the machine and the app under test can handle.

**Trade-offs:**
- More workers means faster runs, until CPU, memory or the test environment saturates, then tests get slower and flakier.
- Serial mode is simple but slow, and one failure stops the rest of the block, so use it sparingly.
- Sharding needs a way to merge reports and consumes more CI agents.
- Tests that mutate shared data need unique data or one account per worker.

### Worked examples and exact surface to remember

**1. Choose workers in the config.**

```typescript
// playwright.config.ts
export default defineConfig({
  fullyParallel: true,
  workers: process.env.CI ? 2 : undefined, // undefined = the default
});
```

**Does:** runs tests in parallel, with two workers on CI and the default locally [docs: test-parallel]. **You see:** the console shows `Running N tests using 2 workers` on CI.

**2. Unique data per test.**

```typescript
import { randomUUID } from 'crypto';

test('creates a project', async ({ page }) => {
  const name = `project-${randomUUID()}`;
  await page.goto('/projects');
  await page.getByRole('button', { name: 'New project' }).click();
  await page.getByLabel('Name').fill(name);
  await page.getByRole('button', { name: 'Save' }).click();
  await expect(page.getByRole('row', { name })).toBeVisible();
});
```

**Does:** gives every run a unique project name, so parallel tests never collide on the same record. **You see:** the row with that exact name, regardless of what other workers created.

**3. Serial mode for a dependent group.**

```typescript
test.describe.configure({ mode: 'serial' });

test('step 1: create the order', async ({ page }) => { /* ... */ });
test('step 2: pay for the order', async ({ page }) => { /* ... */ });
```

**Does:** runs the two tests in order in one worker; if step 1 fails, step 2 is skipped [docs: test-parallel]. **You see:** `step 2` marked as skipped after a failure in `step 1`. Prefer independent tests, and use this only for a real dependent flow.

**4. One account per worker.**

```typescript
// fixtures: a worker-scoped account
export const test = base.extend<{}, { workerAccount: { email: string } }>({
  workerAccount: [async ({}, use, workerInfo) => {
    const email = `user-${workerInfo.workerIndex}@example.com`;
    await use({ email });
  }, { scope: 'worker' }],
});
```

**Does:** gives each worker its own account name from its index, so workers do not share one login [docs: test-parallel]. **You see:** the same email within one worker and a different one in each other worker.

**5. Sharding on CI.**

```yaml
# azure-pipelines.yml (shape only)
strategy:
  matrix:
    shard1: { SHARD: '1/4' }
    shard2: { SHARD: '2/4' }
    shard3: { SHARD: '3/4' }
    shard4: { SHARD: '4/4' }
steps:
  - script: npx playwright test --shard=$(SHARD) --reporter=blob
```

**Does:** runs four jobs, each with a quarter of the tests, and writes a `blob` report from each [docs: test-sharding]. **You see:** four parallel jobs, each with a smaller test count.

**6. Merge the shard reports.**

```bash
npx playwright merge-reports --reporter html ./all-blob-reports
```

**Does:** combines the shards' blob reports into one HTML report [docs: test-sharding]. **You see:** one report listing all tests from every shard.

### Broken -> fixed

**Trap: parallel tests that share one record.**

```typescript
test('create user', async () => { await db.createUser('user@example.com'); });
test('delete user', async () => { await db.deleteUser('user@example.com'); });
```

**Does:** both tests use the same email. **You see:** a test that passes alone but fails in the parallel run, depending on which worker is faster.

**Fixed:** give each test its own data (a unique email or id from a fixture), or an API-created record per test, so the tests do not depend on each other.

**Second trap: assuming sharded runs produce one report.** Each shard writes its own output. Use the `blob` reporter and `merge-reports`, or the pipeline publishes only one shard's results.

### Commands to run

```bash
npx playwright test --workers=1             # one worker, to rule out parallel interference
npx playwright test --workers=4             # four workers
npx playwright test --workers=50%           # half the CPU cores
npx playwright test --fully-parallel        # also parallelise tests inside files
npx playwright test --shard=1/3             # run the first third of the tests
npx playwright test --repeat-each=5 --workers=4   # stress a test in parallel to find flakiness
```

**Does:** control worker count, parallel mode and sharding from the command line [docs: test-cli]. **You see:** the console's `Running N tests using M workers` line; a test that fails only with more than one worker points to shared state.

### Manual angle

Several manual testers working at once on the same test environment can corrupt each other's data. Parallel automation has
the same risk, so each worker needs its own data, exactly as testers would get separate accounts.

### Automation angle

Make tests independent first, then raise workers and shard. Create data through the API per test, and keep UI tests short.
Best level: parallelism is a CI setting; the tests should not depend on running order or on shared records.

### Checklist

- Tests independent of order and of each other.
- Unique data per test, or one account per worker.
- `fullyParallel` if tests inside files are independent.
- Workers sized to the CI machine.
- `--shard` plus `blob` reports and `merge-reports` for multi-machine runs.
- Serial mode only for genuinely dependent steps.

### Quick revision points

- Workers are processes; files are the default unit.
- `fullyParallel` splits tests within a file.
- Contexts are isolated; your data is not.
- Shards need merged reports.
- `--workers=1` is the first debugging step for parallel failures.
- Serial mode skips the rest after a failure.

### Try it (10 minutes)

1. Create two spec files with two tests each, each test logging the `testInfo.workerIndex`.
2. Run `npx playwright test --workers=1`, then `--workers=3`, and compare the worker indexes in the output.
3. Add `--fully-parallel` and see how the tests spread.
4. Run `npx playwright test --shard=1/2`, then `--shard=2/2`, and note which tests each run picks.

**You see:** one worker index with `--workers=1`, several with more workers, and each shard running a different half of the tests.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): a Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps.

**How I would set this up (standard practice):** tests independent with API-created data, `fullyParallel`, a worker count matched to the CI agent, sharding if one machine is still too slow, and blob reports merged into one HTML report.

TODO(verify): the old note credited workers and sharding and showed Azure DevOps YAML and a "16x" table; none of that is in the verified metrics.
TODO(practice-project): replace the standard-practice example with the real practice project.

## Answer (say this)

> Playwright runs test files in parallel across worker processes, and with `fullyParallel` it spreads individual tests too. Each test gets its own browser context, so cookies and storage are isolated, but the data in the application is shared, so I make tests independent with unique or API-created data. When one machine is not enough I shard with `--shard`, using blob reports and `merge-reports` for one report. I use serial mode only for truly dependent steps. In my Playwright framework, CI-ready execution runs through Azure DevOps. The trade-off is that more workers speed things up until the machine or the app saturates.

## Common interview Q&A

### Q: What is the difference between workers and shards?

Workers are parallel processes on one machine. Shards split the suite across machines or CI jobs, and each shard runs its own
workers.

### Q: What is the unit of parallelism?

A test file by default. With `fullyParallel`, individual tests.

### Q: Does Playwright isolate parallel tests?

The browser context, yes. Application data, accounts and external systems, no. That isolation is the test author's job.

### Q: How many workers on CI?

Match the agent's CPU and what the app under test can take. Start low, measure, then raise it. The default CI template uses
one, and more workers help only until the machine saturates.

### Q: How do you merge reports from shards?

Run with the `blob` reporter, collect the blob reports, and run `npx playwright merge-reports`.

### Q: A test passes alone but fails in the full run. What do you check?

Shared data or state. Run with `--workers=1` to confirm, then give each test unique data or its own account.

### Q: When do you use serial mode?

Only for a genuinely dependent flow where later steps need earlier ones. Otherwise make tests independent.

## Weak areas to watch

- Assuming context isolation means data isolation.
- Hard-coded emails or ids shared by parallel tests.
- Using serial mode as a shortcut for dependent tests.
- Forgetting to merge reports from shards.
- Setting too many workers for the CI machine.
- Claiming a speed-up ("16x" or similar) you cannot show.

## Key takeaway

> **Parallel by file or test, isolated by context but not by data: make tests independent, size workers to the machine, shard when needed, and merge the reports.**
