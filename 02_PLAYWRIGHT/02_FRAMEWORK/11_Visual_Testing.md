# Visual Testing: Screenshot Comparison

## What it is

Visual testing compares a screenshot taken now with an approved **baseline** image and fails when they differ. In Playwright Test it is `expect(page).toHaveScreenshot()` (or the same call on a locator). It catches layout and rendering changes that functional assertions cannot see: a button pushed off-screen, a broken style, a chart that renders wrongly.

It sits in the regression layer, next to functional assertions, never instead of them. The real interview topic is **when it is worth it**: it is the technique most likely to become a maintenance burden.

## Why it matters

Visual testing is a judgement question. Interviewers want to hear that you know how it fails, not only the API.

- **Weak answer:** "Screenshot every page and catch all visual bugs."
- **Strong SDET answer adds:** baselines depend on browser and operating system so they must be generated in the CI environment, dynamic content must be masked, tolerance starts strict, baseline updates are reviewed like code, and visual checks cover components and critical layouts rather than everything.

## Topic breakdown

### How it works, in plain words

The first time `toHaveScreenshot` runs with no baseline, Playwright has nothing to compare with: it reports that the snapshot does not exist, writes the actual screenshot as the new baseline (it takes repeated screenshots until two consecutive ones match, and saves the last), and you commit that file. [docs: test-snapshots] On later runs it again waits for two matching screenshots, then compares the last one with the baseline pixel by pixel using a colour threshold. If they differ beyond the allowed tolerance, the test fails and the report shows the expected, actual and diff images. Baseline file names include the browser and the platform, because rendering (fonts, anti-aliasing) differs between them, so each combination needs its own baseline.

### Main subtopics, terms and exact wording

#### Where baselines live and how they are named

| Item | Detail |
|---|---|
| Folder | `<testfile>-snapshots`, for example `example.spec.ts-snapshots` |
| File name | `landing-chromium-linux.png`: your name (or an auto name), the project/browser, the platform |
| Format | PNG by default; a `.webp` name stores lossless WebP |
| Path template | `snapshotPathTemplate` in config changes name and location |
| Commit them? | Yes, and review them like code |

#### `toHaveScreenshot` options

| Option | Default | Purpose |
|---|---|---|
| `mask: [locator, ...]` | none | Paint over dynamic regions (pink by default) before comparing |
| `maskColor` | `#FF00FF` | Colour of the mask box |
| `animations` | `"disabled"` | CSS animations and transitions are stopped; `"allow"` lets them run |
| `caret` | `"hide"` | Hides the text cursor |
| `fullPage` | `false` | Capture the whole scrollable page |
| `clip` | none | Capture only a rectangle |
| `threshold` | `0.2` | Per-pixel colour difference allowed, 0 (strict) to 1 (lax) |
| `maxDiffPixels` | from config | Number of pixels allowed to differ |
| `maxDiffPixelRatio` | from config | Ratio (0 to 1) of pixels allowed to differ |
| `stylePath` | none | Stylesheet applied during capture (for example hide an iframe) |
| `scale` | `"css"` | CSS pixels or device pixels |
| `timeout` | from config | How long the assertion retries |

Defaults for `maxDiffPixels` and `maxDiffPixelRatio` come from `expect.toHaveScreenshot` in the config; the docs list no built-in value. [docs: api/class-pageassertions, test-snapshots]

#### Related surface

| Item | Detail |
|---|---|
| `expect(locator).toHaveScreenshot()` | Screenshot of one element |
| `expect(value).toMatchSnapshot(name)` | Compare text or binary data, not only images |
| `-u` / `--update-snapshots [mode]` | Modes `all`, `changed`, `missing`, `none`; with the flag and no value the default is `changed`; without the flag it is `default` |
| Config | `expect: { toHaveScreenshot: { maxDiffPixels: 100 } }` sets a project-wide tolerance |

### When to use it, when not, trade-offs

**Worth it:**
- Design-system components in isolation (small, stable, a regression affects everything downstream).
- Critical layouts where a broken layout costs money (checkout, dashboard).
- Charts and canvas, where there is no DOM to assert on.

**Not worth it:**
- Full pages full of dynamic content (constant false positives).
- Pages under active redesign (baseline churn every week).
- "Everything, indiscriminately."

**Trade-offs:**
- Baselines are environment-specific, so they must come from the same OS and browser build as CI.
- Loose tolerance silences failures but also hides real changes.
- Every baseline is a file someone has to review when it changes.
- A screenshot tells you pixels changed, not whether behaviour is correct.

### Worked examples and exact surface to remember

**1. Basic page and element comparison.**

```typescript
import { test, expect } from '@playwright/test';

test('dashboard looks right', async ({ page }) => {
  await page.goto('/dashboard');
  await expect(page).toHaveScreenshot('dashboard.png');
  await expect(page.getByTestId('chart')).toHaveScreenshot('chart.png');
});
```

**Does:** compares the page and the chart element with stored baselines [docs: test-snapshots]. **You see:** on the first run with no baseline, a failure saying the snapshot does not exist and the actual image written as the new baseline; after that, a pass, or a failure with expected, actual and diff images.

**2. Dynamic content and tolerance.**

```typescript
await expect(page).toHaveScreenshot('dashboard.png', {
  mask: [page.getByTestId('timestamp'), page.getByTestId('user-avatar')],
  maxDiffPixelRatio: 0.01,
});
```

**Does:** paints over the timestamp and avatar before comparing and allows up to 1 percent of pixels to differ [docs: api/class-pageassertions]. **You see:** pink boxes where the masked regions are in the images, and a pass unless more than the allowed pixels differ. Animations are already disabled by default for this assertion.

**3. Config-level tolerance.**

```typescript
// playwright.config.ts
export default defineConfig({
  expect: {
    toHaveScreenshot: { maxDiffPixels: 100 },
  },
});
```

**Does:** sets the default pixel tolerance for every `toHaveScreenshot` in the project [docs: test-snapshots]. **You see:** tests tolerate up to 100 differing pixels unless a call overrides it. Start stricter and loosen per case.

**4. Move the mouse off hover effects.**

```typescript
await page.mouse.move(-1, -1);
await expect(page.getByRole('button', { name: 'Save' })).toHaveScreenshot('save-button.png');
```

**Does:** removes a hover state before the screenshot, because screenshots capture hover [docs: test-snapshots]. **You see:** a stable image of the button in its normal state.

**5. Generate baselines in the CI image.**

```bash
docker run --rm --init --ipc=host -v "$(pwd)":/work -w /work \
  mcr.microsoft.com/playwright:v1.xx.0-noble \
  npx playwright test --update-snapshots
```

**Does:** runs the tests inside the official Playwright image and writes Linux baselines [docs: docker]. **You see:** new or updated `-linux.png` baseline files in your snapshots folders. Replace `v1.xx.0` with the exact version in your `package.json`; the docs say a mismatch means Playwright cannot find its browsers. `--ipc=host` is recommended for Chromium so it does not run out of memory.

### Broken -> fixed

**Trap: baselines made on a laptop, tests run on CI.**

```bash
# on a Windows laptop
npx playwright test --update-snapshots
git add . && git commit -m "baselines"
```

**Does:** writes `...-chromium-win32.png` files. **You see:** on a Linux CI runner no matching baseline exists for `-linux`, so the first run fails with "snapshot doesn't exist", and where a baseline does exist from another machine, fonts and anti-aliasing differ and the diff fails. People conclude "visual testing does not work".

**Fixed:** generate and update the baselines in the same environment CI uses (the pinned Playwright Docker image, or a CI job that does the update), and commit those. The docs advise running in the environment where the baselines were generated. [docs: test-snapshots]

**Second trap: reflexive `-u`.** After twelve failures someone runs `--update-snapshots` without opening the diffs, and a real regression becomes the approved baseline. Review baseline changes in the pull request, with the images.

### Commands to run

```bash
npx playwright test                              # compare against baselines
npx playwright test --update-snapshots           # write new baselines (default mode: changed)
npx playwright test --update-snapshots=missing   # write only baselines that do not exist
npx playwright test --project=chromium           # one browser, one set of baselines
npx playwright show-report                       # view expected, actual and diff images
npx playwright test --ui                         # inspect failures interactively
```

**Does:** compare, create or refresh baselines and inspect the results [docs: test-cli]. **You see:** new or changed `.png` files in the snapshots folders after an update, and the three-image diff view in the report after a failure.

### Manual angle

Manual "eyeball" checks for layout, spacing and rendering across browsers are the human version. Visual tests automate the repeated part of that, but a person still has to judge whether a diff is a bug or an intended change.

### Automation angle

Automate stable components and a few critical layouts; keep functional assertions for behaviour. Best level: component or a single page state in CI, in the same container every time. Keep the visual suite only as big as someone can realistically review.

### Checklist

- Baselines generated in the CI image, with the Playwright version pinned.
- Applied to components and critical layouts, not everything.
- Dynamic regions masked.
- Tolerance strict by default, loosened per case.
- Baseline changes reviewed with images in the pull request.
- Functional assertions still in place.
- Baselines committed; platform in the file name understood.

### Quick revision points

- `toHaveScreenshot` first run: no baseline, test fails, actual is written.
- File names carry the project and the platform.
- Animations are disabled by default; `mask`, `threshold` (0.2), `maxDiffPixels`, `maxDiffPixelRatio` tune it.
- `-u` alone means `changed` mode.
- Same environment for baselines and CI.
- Pixels are not behaviour.

### Try it (10 minutes)

1. Write a test that calls `expect(page.getByRole('heading').first()).toHaveScreenshot('heading.png')` on any demo page and run it twice.
2. Note the first-run failure and the new file in `<testfile>-snapshots`, then the pass on the second run.
3. Edit the page's text (or use a site with a changing region), run again, and open `npx playwright show-report` to read the expected, actual and diff images.
4. Add a `mask` over the changing element and run again.

**You see:** a first-run "snapshot doesn't exist" failure, a passing second run, a diff image after the change, and a pass again once the region is masked.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): a Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps.

**How I would set this up (standard practice):** visual checks only for a few stable components and one or two critical layouts, dynamic regions masked, baselines generated in the pinned Playwright Docker image that CI uses, and baseline changes reviewed in the pull request with the diff images.

TODO(verify): the resume does not state that BASES_PLAYWRIGHT uses visual testing at all. The old note's "Your Real Project Example (NielsenIQ)" was an opinion script presented as project work; it was removed.
TODO(practice-project): replace the standard-practice example with the real practice project.
TODO(verify): the `--update-snapshots=missing` form in Commands to run; the CLI page documents `--update-snapshots [mode]`, so confirm the exact syntax with `npx playwright test --help`.
TODO(verify): confirm in the current docs that `animations` is `"disabled"` by default for `toHaveScreenshot` on your installed version (the API page says so; the old note said you must set it).

## Answer (say this)

> Playwright compares screenshots with `toHaveScreenshot` against a stored baseline and fails with expected, actual and diff images. The catch is that baselines depend on browser and operating system, so I generate them in the same container image CI uses, not on a laptop. I use it narrowly, on stable components and critical layouts, mask dynamic regions, and keep tolerance tight. Baseline updates go through review like code, because a suite that fails often gets updated without looking, and then a real regression becomes the baseline. It never replaces functional assertions, because pixels are not behaviour. My Playwright framework has CI-ready execution on Azure DevOps.

## Common interview Q&A

### Q: How does visual testing work in Playwright?

`toHaveScreenshot` compares a capture with a stored baseline and shows expected, actual and diff images on failure. The first run with no baseline fails and writes the actual image as the baseline.

### Q: Why do screenshot tests pass locally and fail on CI?

Baselines depend on browser and platform; fonts and anti-aliasing differ, and the file name carries the platform. Generate them in the same environment as CI.

### Q: How do you handle dynamic content?

`mask` the regions that change (timestamps, names, ids), and keep a small tolerance with `maxDiffPixels` or `maxDiffPixelRatio`. Animations are disabled by default for this assertion.

### Q: Should you screenshot every page?

No. Full dynamic pages cause false positives and the suite loses credibility. Components, critical layouts and charts are the good targets.

### Q: What is the main risk?

Baseline rot: people update snapshots without reading the diffs and a real regression becomes the baseline. Review updates like code.

### Q: How do you update baselines?

`npx playwright test --update-snapshots` (with no value this is the `changed` mode), ideally inside the CI image, then review the changed images in the pull request.

### Q: Can it replace functional assertions?

No. A page can look right and post to the wrong endpoint. Visual tests cover layout and rendering, not behaviour.

## Weak areas to watch

- Generating baselines on a laptop for a CI that runs on a different OS.
- Screenshotting full dynamic pages.
- Updating snapshots without reviewing diffs.
- Loosening tolerance to silence failures.
- Treating it as a substitute for functional checks.
- Saying "you must set `animations: 'disabled'`" (it is the default here), or claiming visual testing in your project without a resume line behind it.

## Key takeaway

> **Visual testing is narrow and deliberate: baselines from the CI environment, dynamic regions masked, tolerance strict, and every baseline change reviewed like code.**
