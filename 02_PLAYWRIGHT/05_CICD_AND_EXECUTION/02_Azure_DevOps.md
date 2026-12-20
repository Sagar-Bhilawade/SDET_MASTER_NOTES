# CI/CD - Azure DevOps Pipelines with Playwright

## What it is

Azure Pipelines (part of Azure DevOps) is Microsoft's CI/CD service. A pipeline is a YAML file (commonly `azure-pipelines.yml`) with a trigger, a pool (the machine image) and **steps**, each either a `script:` or a `task:`. For Playwright, it installs Node and the browsers, runs the tests and publishes the results and the report.

It solves running the suite automatically and showing results to the whole team. It sits at the end of the testing lifecycle, after a code change. This is the CI platform named in the resume for the Playwright project.

## Why it matters

Interviewers ask this to see whether "CI-ready execution on Azure DevOps" in your project line is real, so they probe the YAML, the artifacts and the test results.

- **Weak answer:** "The tests run in the Azure pipeline."
- **Strong SDET answer adds:** the step order, the `CI` variable, the condition that publishes results after failures, JUnit publishing into the Tests tab, secrets via variable groups, and how parallel jobs and matrix sharding work.

## Topic breakdown

### How it works, in plain words

Azure Pipelines starts a fresh agent machine from the pool image (for example `ubuntu-latest`), runs your steps in order, then discards it. Tools are not kept between runs, so you install Node and the browsers each time. Playwright changes behaviour when the `CI` environment variable is set: retries, `forbidOnly` and the HTML reporter's auto-open usually key off it in the config. The official Playwright Azure example sets `CI: 'true'` in the step's `env` [docs: ci], so set it explicitly rather than relying on the agent. Test results become visible in Azure's Tests tab only if you publish a result file such as JUnit XML with a task.

### Main subtopics, terms and exact wording

#### Pipeline vocabulary

| Term | Meaning |
|---|---|
| `trigger` | Branches that start the pipeline |
| `pool.vmImage` | Microsoft-hosted agent image, for example `ubuntu-latest` |
| `steps` | Sequence of `script:` (shell) and `task:` (packaged task) |
| `job` | A group of steps on one agent; jobs with no dependency can run in parallel |
| `strategy.matrix` | Runs a job several times with different variables |
| `condition: succeededOrFailed()` | Step still runs after an earlier step failed |
| `variables` / variable group | Pipeline values; groups can be linked to Azure Key Vault |
| secret variable | Masked in logs; not exposed as an environment variable unless you map it |

#### Tasks used for Playwright

| Task | Use |
|---|---|
| `UseNode@1` | Installs a Node version (the official example uses `version: '22'`) |
| `PublishTestResults@2` | Reads JUnit (or other) XML into the Tests tab |
| `PublishPipelineArtifact@1` | Publishes a folder such as `playwright-report` as a pipeline artifact |
| `PublishBuildArtifacts@1` | Older artifact task; still works, check which one your org uses |

### When to use it, when not, trade-offs

**Use:** the company already runs work items, repos or releases in Azure DevOps, or needs the built-in Tests tab and trends.

**Not the first choice:** an open-source project on GitHub, where GitHub Actions is simpler.

**Trade-offs:**
- Task syntax is more verbose than GitHub's `uses:` actions; the test results view is built in.
- Microsoft-hosted agents are clean every run (slow installs); self-hosted agents are faster to reuse but you maintain them.
- Parallel jobs depend on your organisation's parallel job allowance; extra jobs may queue.
- Workers on CI: the Playwright docs recommend `workers: process.env.CI ? 1 : undefined` for stability, and more only on a strong machine [docs: ci].

### Worked examples and exact surface to remember

**1. Baseline pipeline (shape from the official Azure example).**

```yaml
trigger:
- main
pool:
  vmImage: ubuntu-latest
steps:
- task: UseNode@1
  inputs:
    version: '22'
  displayName: 'Install Node.js'
- script: npm ci
  displayName: 'npm ci'
- script: npx playwright install --with-deps
  displayName: 'Install Playwright browsers'
- script: npx playwright test
  displayName: 'Run Playwright tests'
  env:
    CI: 'true'
    BASE_URL: $(BASE_URL)
    API_TOKEN: $(API_TOKEN)
- task: PublishTestResults@2
  condition: succeededOrFailed()
  inputs:
    testResultsFormat: 'JUnit'
    testResultsFiles: 'test-results/junit.xml'
    testRunTitle: 'Playwright Tests'
- task: PublishPipelineArtifact@1
  condition: succeededOrFailed()
  inputs:
    targetPath: 'playwright-report'
    artifact: 'playwright-report'
```

**Does:** installs Node, dependencies and browsers, runs the tests with `CI` set, then publishes the JUnit result and the HTML report even if tests failed [docs: ci]. **You see:** the run with a Tests tab showing pass and fail counts, and an artifact `playwright-report`. `BASE_URL` and `API_TOKEN` are pipeline variables you define; the `env:` mapping is what hands a secret to the process.

**2. Reporters that feed it.**

```typescript
// playwright.config.ts
reporter: [
  ['html', { outputFolder: 'playwright-report', open: 'never' }],
  ['junit', { outputFile: 'test-results/junit.xml' }],
  ['list'],
],
```

**Does:** writes an HTML report that never auto-opens, a JUnit XML file for `PublishTestResults@2`, and console lines [docs: test-reporters]. **You see:** `test-results/junit.xml` and `playwright-report/` after the run.

**3. Parallel jobs per browser.**

```yaml
jobs:
- job: Chromium
  pool: { vmImage: ubuntu-latest }
  steps:
  - script: npx playwright test --project=chromium
- job: Firefox
  pool: { vmImage: ubuntu-latest }
  steps:
  - script: npx playwright test --project=firefox
```

**Does:** defines two jobs with no dependency between them, so Azure can run them at the same time if parallel capacity is available [docs: learn.microsoft.com, jobs]. **You see:** two jobs starting together in the run view. Install steps are omitted here; each job needs them. TODO(verify): confirm the default job parallelism wording on learn.microsoft.com for your org's tier. Writing `dependsOn: []` is explicit and harmless.

**4. Matrix sharding.**

```yaml
strategy:
  matrix:
    shard1: { SHARD: '1/4' }
    shard2: { SHARD: '2/4' }
    shard3: { SHARD: '3/4' }
    shard4: { SHARD: '4/4' }
steps:
- script: npx playwright test --shard=$(SHARD) --reporter=blob
  env:
    CI: 'true'
```

**Does:** runs the job four times with a different slice each [docs: test-sharding]. **You see:** four job legs, each with fewer tests. To get one report, publish each leg's `blob-report` and merge with `npx playwright merge-reports`.

**5. Secrets.** Put them in a variable group (optionally linked to Azure Key Vault), mark them secret, reference as `$(NAME)` and map them in `env:`. They never appear in the YAML.

### Broken -> fixed

**Trap: publish steps skipped after a failure.**

```yaml
- script: npx playwright test
- task: PublishTestResults@2
  inputs:
    testResultsFiles: 'test-results/junit.xml'
```

**Does:** the publish task runs only if the test step succeeded. **You see:** a red pipeline with an empty Tests tab, the moment you need it.

**Fixed:** add `condition: succeededOrFailed()` to every publish step.

**Second trap: `CI` not set.** Without it, the config's `process.env.CI` checks are false: `retries` becomes 0, `forbidOnly` is off so a committed `test.only` would run one test and pass, and the HTML reporter's default can try to serve the report after a failed run and keep the job waiting. Set `CI: 'true'` explicitly and use `open: 'never'`.

### Commands to run

```bash
npx playwright install --with-deps              # browsers plus OS libraries on the agent
npx playwright test --project=chromium          # one browser project
npx playwright test --shard=2/4 --reporter=blob # one shard, blob report
npx playwright merge-reports --reporter html ./all-blob-reports
```

**Does:** the commands the pipeline scripts call, also usable locally [docs: ci, test-cli]. **You see:** the test summary in the log; for the merge command, an HTML report folder.

### Manual angle

Where a manual tester reads a checklist and ticks results, the Tests tab shows the same pass and fail view for the automated run.

### Automation angle

Publish JUnit so results are visible and trendable, publish the HTML report and traces as artifacts, set `CI`, keep secrets in variable groups. Best level: pipeline is the execution layer; keep tests independent so they can be split into jobs or shards.

### Checklist

- `CI: 'true'` set explicitly.
- `--with-deps` on browser install.
- `condition: succeededOrFailed()` on publish steps.
- JUnit reporter configured and published.
- HTML report published as an artifact, `open: 'never'`.
- Secrets in variable groups or Key Vault, mapped via `env:`.
- Blob reports merged for sharded runs.

### Quick revision points

- Pipeline: trigger, pool, steps; `script` and `task`.
- Set `CI` yourself; the official Azure example does.
- `succeededOrFailed()` is the Azure counterpart of a run-after-failure condition.
- JUnit plus `PublishTestResults@2` feeds the Tests tab.
- Secret variables need `env:` mapping.
- Docs recommend 1 worker on CI by default.

### Try it (10 minutes)

1. In a free Azure DevOps project, create a pipeline from example 1 with your demo repo.
2. Add the `junit` reporter to the config.
3. Run it, open the Tests tab.
4. Make one test fail and check the results still publish.

**You see:** (as the docs describe) results in the Tests tab after a failing run; remove the condition and they disappear.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps.

**How I would set this up (standard practice):** the baseline pipeline above, `CI` set explicitly, JUnit and the HTML report published after failures, secrets from a variable group, and sharding with blob reports merged only if one agent is too slow.

TODO(verify): the resume does not state pipeline details (VMs, parallel jobs, JUnit publishing, variable groups). Removed from the old note: "our pipeline orchestrates VMs in parallel" as the cause of the gain, the claim that Azure "doesn't set CI" as a certainty (the docs only show it set explicitly), and "dependsOn: [] or Azure serialises jobs".
TODO(practice-project): replace the standard-practice example with the real practice pipeline.

## Answer (say this)

> In Azure DevOps my Playwright pipeline installs Node, runs `npm ci`, installs browsers with `--with-deps`, runs the tests, then publishes JUnit results and the HTML report. Two details matter: I set `CI` explicitly so retries and `forbidOnly` behave, and I put `succeededOrFailed()` on the publish steps so results appear when tests fail. Secrets come from variable groups, not YAML. My Playwright framework has CI-ready execution on Azure DevOps. For more speed I would shard with blob reports, merged into one report, and keep workers low on each agent, because the official guidance is one worker on CI. The trade-off is agent cost: more shards finish sooner but use more jobs.

## Common interview Q&A

### Q: How do you run Playwright in Azure DevOps?

`UseNode`, `npm ci`, `npx playwright install --with-deps`, run the tests with `CI` set, then publish JUnit with `PublishTestResults@2` and the report as an artifact, both with `succeededOrFailed()`.

### Q: What is different from GitHub Actions?

Task syntax and secrets handling differ, and the Tests tab is built in. The official Azure example sets `CI: 'true'` explicitly, so I do too. In GitHub Actions the CI variable is already set.

### Q: How do results reach the Tests tab?

Add the JUnit reporter in the Playwright config and point `PublishTestResults@2` at the XML file.

### Q: How do you handle secrets?

Variable groups, optionally linked to Key Vault, marked secret and mapped into `env:` as `$(NAME)`. Never in the YAML, which is in source control.

### Q: How do you run browsers in parallel?

One job per project with no dependency between them, or a matrix; parallelism depends on the organisation's parallel job capacity.

### Q: Why does `CI` matter to Playwright?

Configs commonly key retries, `forbidOnly` and workers off it. Without it a committed `test.only` can run alone and pass.

### Q: How would you shard?

A matrix with `--shard=$(SHARD)` and the blob reporter, publish each blob report, merge them into one HTML report.

## Weak areas to watch

- Forgetting `CI` and `succeededOrFailed()`.
- Assuming secret variables are automatically environment variables.
- Claiming pipeline details the resume does not state.
- Crediting parallel jobs or sharding for a speed-up you cannot show.
- Asserting Azure's `CI` behaviour as fact without checking.

## Key takeaway

> **Set `CI` yourself, publish results after failures, and keep secrets out of YAML: that is what makes an Azure pipeline trustworthy.**
