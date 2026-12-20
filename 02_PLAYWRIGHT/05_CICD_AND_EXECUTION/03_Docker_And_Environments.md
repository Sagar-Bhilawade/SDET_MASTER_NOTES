# CI/CD - Docker and Environment Consistency

## What it is

Docker packages an application and its operating system libraries into an **image**, and runs it as a **container**. Microsoft publishes official Playwright images that already contain the browsers and the OS libraries. Environment configuration is the second half: one test suite, many environments (local, staging, production), changed only through variables.

Both solve "works on my machine". They sit in the execution layer, between the test code and CI.

## Why it matters

Interviewers use this to follow up the classic question "passes locally, fails in CI".

- **Weak answer:** "I would just rerun it" or "I use Docker so it is the same everywhere".
- **Strong SDET answer adds:** what Docker fixes (fonts, OS libraries, browser versions) and what it does not (data, timing under load, network), the image tag matching the Playwright version, container flags, config via environment variables, failing fast on missing config, and read-only smoke against production.

## Topic breakdown

### How it works, in plain words

A Docker image is a frozen filesystem: Ubuntu, system libraries, fonts and the browsers at exact versions. Anyone who runs the same image gets the same environment, whatever their laptop or CI agent is. Playwright ties the library version to specific browser builds, so the image must be the one built for your Playwright version; otherwise the library cannot find the browsers it expects [docs: docker]. Separately, a test should not know which environment it runs in: the base URL and credentials come from environment variables, and tests use relative paths such as `page.goto('/login')`.

### Main subtopics, terms and exact wording

#### Docker terms

| Term | Meaning |
|---|---|
| image | Read-only template, for example `mcr.microsoft.com/playwright:v<version>-noble` |
| container | A running instance of an image |
| tag | Version label after the colon; the Playwright tag is `v<playwright-version>-<ubuntu-codename>` |
| `-v` / volume | Mounts a host folder into the container |
| `--ipc=host` | Shares the host's IPC namespace; recommended with Chromium to avoid out-of-memory crashes |
| `--init` | Runs an init process to avoid zombie processes |
| `WORKDIR`, `COPY`, `RUN`, `CMD` | Dockerfile instructions |

#### Image tags (from the official page)

| Tag shape | Base |
|---|---|
| `:v<version>` | Same as the noble tag |
| `:v<version>-noble` | Ubuntu 24.04 |
| `:v<version>-jammy` | Ubuntu 22.04 |

The page's own example version is newer than the one in the old note; use the version in your `package.json`. TODO(verify): re-check available tags (including newer Ubuntu codenames) on playwright.dev/docs/docker before the interview.

#### What Docker fixes

| Problem | Fixed by the image? |
|---|---|
| Font rendering differences | Yes |
| Missing OS libraries | Yes |
| Browser version drift | Yes |
| Reproducing CI locally | Yes |
| Data volume differences | No |
| Timing under runner load | No |
| Network conditions | No |

#### Environment configuration pieces

| Piece | Purpose |
|---|---|
| `use.baseURL` from `process.env.BASE_URL` | Same suite, any environment |
| relative paths in tests | `page.goto('/login')` resolves against `baseURL` |
| `required()` helper | Fail at startup on missing variables |
| `.env` (gitignored) and `.env.example` (committed) | Local values stay private; the names are documented |
| `grep` by environment | Only `@smoke` against production |

### When to use it, when not, trade-offs

**Use Docker:** for screenshot (visual) tests, for reproducing a CI failure locally, or when CI agents differ from developer machines.

**Not necessary:** when the pipeline agent is already a controlled image and tests are not visual; `--with-deps` on the agent may be enough.

**Trade-offs:**
- Images are large and add pull time.
- The default Playwright image runs as `root`, which disables the Chromium sandbox; the docs say that is fine for trusted sites such as your own tests, and for untrusted sites to use `--user pwuser` with a seccomp profile [docs: docker].
- Docker removes environmental variables, not the reality of a loaded shared runner.
- Running destructive regression against production is risky; limit it to read-only smoke.

### Worked examples and exact surface to remember

**1. Dockerfile on the official image.**

```dockerfile
# replace 1.XX.0 with the exact version in package.json
FROM mcr.microsoft.com/playwright:v1.XX.0-noble

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
CMD ["npx", "playwright", "test"]
```

**Does:** builds an image from the official Playwright image, installs your dependencies and runs the suite by default. **You see:** `docker build` pulling the base image, then a container that runs the tests when started. Browsers are already in the base image, so no `playwright install` step is needed.

**2. Run the suite in a container.**

```bash
docker run --rm --ipc=host --init -v "$(pwd)":/app -w /app \
  mcr.microsoft.com/playwright:v1.XX.0-noble \
  npx playwright test
```

**Does:** mounts the current folder, runs the tests inside the official image and removes the container afterwards; `--ipc=host` and `--init` follow the docs' recommendations [docs: docker]. **You see:** the normal `Running N tests` output. The `$(pwd)` form is for a POSIX shell; on PowerShell use `${PWD}`. You still run `npm ci` once inside, or mount an installed `node_modules` that matches the container OS.

**3. Environment from variables.**

```typescript
// playwright.config.ts
export default defineConfig({
  use: {
    baseURL: process.env.BASE_URL ?? 'http://localhost:3000',
  },
});
```

```bash
BASE_URL=https://staging.example.com npx playwright test
```

**Does:** the config reads the base URL from the environment and falls back to local; the command points the same suite at staging. **You see:** tests opening `https://staging.example.com/login` for `page.goto('/login')`. In PowerShell set `$env:BASE_URL` first.

**4. Fail fast on missing config.**

```typescript
function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing required env var: ${name}`);
  return value;
}

const apiToken = required('API_TOKEN');
```

**Does:** stops at startup with a clear message when a variable is missing. **You see:** `Error: Missing required env var: API_TOKEN` instead of a run full of 401 responses.

**5. Environment-specific behaviour.**

```typescript
const isProd = process.env.ENVIRONMENT === 'production';

export default defineConfig({
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  grep: isProd ? /@smoke/ : undefined,
});
```

**Does:** retries on CI, one worker on CI (the docs' default advice [docs: ci]), and only `@smoke` tests when the target is production. **You see:** a small run against production and the full run elsewhere. Make sure `@smoke` tests are read-only.

### Broken -> fixed

**Trap: image tag does not match the Playwright package.**

```dockerfile
FROM mcr.microsoft.com/playwright:v1.40.0-noble
# package.json has "@playwright/test": "1.49.0"
```

**Does:** the library expects browser builds that the image does not contain. **You see:** an error that Playwright cannot locate the browser executable [docs: docker].

**Fixed:** pin the image tag to the same version as `@playwright/test`, and add a check or a build argument that derives the tag from `package.json`.

**Second trap: Chromium crashing in a container.** Without `--ipc=host`, Chromium can run out of memory [docs: docker]; add the flag (and `--init`).

### Commands to run

```bash
docker pull mcr.microsoft.com/playwright:v1.XX.0-noble
docker run -it --rm --ipc=host --init mcr.microsoft.com/playwright:v1.XX.0-noble /bin/bash
docker build -t my-tests .
docker run --rm --ipc=host --init my-tests
npx playwright --version          # version to match the image tag
```

**Does:** pull the image, open a shell in it, build your own image, run it, and read the Playwright version [docs: docker]. **You see:** the version number from the last command, which must match the tag.

### Manual angle

A manual tester sees "different on my machine" through different browser versions and fonts. A fixed image removes that for the automated run.

### Automation angle

Run visual tests in the same image on every machine so screenshot baselines are portable; take config from variables so the same suite targets any environment. Best level: CI plus config; data and timing issues stay at test and fixture level.

### Checklist

- Image tag equals the `@playwright/test` version.
- Version match checked automatically.
- `--ipc=host` (and `--init`) when running Chromium in a container.
- `baseURL` from an environment variable; relative paths in tests.
- Required variables validated at startup.
- `.env` gitignored; `.env.example` committed.
- Production limited to read-only smoke.

### Quick revision points

- Image `mcr.microsoft.com/playwright`, tag `v<version>-<codename>`.
- Match tag to package version.
- Docker fixes fonts, libraries, browser versions; not data or timing.
- `--ipc=host`, `--init`.
- One suite, many environments, via variables.
- Fail fast on missing config.

### Try it (10 minutes)

1. Run `npx playwright --version`, then pull the image with that exact tag.
2. Run your tests inside the container with the command in example 2.
3. Run again with `BASE_URL` pointing elsewhere.
4. Remove a required variable and watch the startup error.

**You see:** (as the docs describe) the tests run in the container, and a clear startup error for the missing variable.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps. The resume lists Docker and Kubernetes in the skills line only; it does not describe a containerised test run.

**How I would set this up (standard practice):** the official Playwright image pinned to the package version, a CI check for the match, `baseURL` and credentials from variables or the pipeline's secret store, and read-only smoke tests against production.

TODO(verify): the resume does not state Docker use in the Playwright or Azure DevOps work, nor how environments or secrets are handled. Removed from the old note: "We run on Azure DevOps VMs" and the environment, baseline and secrets claims written as project facts. Do not claim Docker or Kubernetes depth beyond the skills line.
TODO(practice-project): replace the standard-practice example with a real containerised run in the practice project.

## Answer (say this)

> Running Playwright in the official Docker image gives identical browsers, fonts and system libraries everywhere, so I remove environment differences instead of debugging them one by one. The image tag must match the Playwright package version, or the library cannot find its browsers. Docker does not fix data, timing under load or network, so I still isolate data in tests. For environments, the base URL and credentials come from variables, so one suite runs against local, staging or production, with only smoke tests on production. I list Docker in my skills; I would set this up as standard practice in a practice project.

## Common interview Q&A

### Q: Why run Playwright in Docker?

Same browsers, fonts and libraries everywhere, so local-versus-CI differences shrink, and I can reproduce a CI failure locally. It matters most for screenshot tests.

### Q: What is the common Docker mistake?

An image tag that does not match the `@playwright/test` version; Playwright then cannot find the browser executables. I would pin the tag and check the match in CI.

### Q: Does Docker fix "passes locally, fails in CI"?

Only the environment part. Data, timing under load and network remain, so I still check those.

### Q: Which container flags do you use?

`--ipc=host` and `--init` as the Playwright docs recommend; Chromium can run out of memory without the first.

### Q: How do you manage config across environments?

Environment variables read in the config, relative paths in tests, required variables validated at startup, `.env.example` committed and `.env` ignored.

### Q: Would you run tests against production?

Only read-only smoke tests, filtered by tag in the config, never destructive regression.

### Q: Is it safe to run as root in the image?

For your own trusted tests, the docs treat it as acceptable; for untrusted sites they advise `--user pwuser` with a seccomp profile.

## Weak areas to watch

- Mismatched image tag and package version.
- Saying Docker removes every CI-only failure.
- Hard-coded URLs or credentials.
- Missing config failing silently as 401s.
- Overclaiming Docker or Kubernetes experience: the resume lists them as skills only.
- Presenting standard practice as something done in the project.

## Key takeaway

> **Pin the Playwright image to the package version and take everything environment-specific from variables: that removes variables instead of debugging them.**
