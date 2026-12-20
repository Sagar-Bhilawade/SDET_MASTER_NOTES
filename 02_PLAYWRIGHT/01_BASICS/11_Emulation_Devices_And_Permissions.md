# Emulation, Devices, And Permissions

## What it is

Emulation means running tests with controlled browser/device conditions: viewport, mobile
device profile, touch, user agent, geolocation, permissions, locale, timezone, color
scheme, and browser channel.

## Why it matters

This connects Playwright to compatibility and responsive testing. Interviewers may ask
how you test mobile width, multiple browsers, location permissions, or timezone/date
behavior.

- **Weak answer:** "I test mobile by resizing the browser."
- **Strong SDET answer adds:** projects for the matrix, `test.use` for overrides, permissions with geolocation, and a cost-aware matrix strategy.

## Topic breakdown

### How it works, in plain words

Emulation makes the browser pretend to be something else without changing your app: a phone-sized viewport with touch, a different user agent, another language, timezone or colour scheme, location, permissions. These are options of the browser context (`use` options in the config, or `test.use` in a file), so each test starts with them already applied. A device preset such as `devices['Pixel 7']` bundles viewport, user agent, scale factor, touch and mobile flags, and it also names a default browser (TODO(verify): iPhone presets use WebKit, Pixel presets use Chromium). You group presets into projects, so one command can run the same tests on several setups.

### Main subtopics, terms and exact wording

| Area            | Config/use option                        |
| --------------- | ---------------------------------------- |
| Device profile  | `...devices['iPhone 13']`              |
| Viewport        | `viewport: { width, height }`          |
| Touch/mobile    | `isMobile`, `hasTouch` via device    |
| Locale          | `locale: 'en-GB'`                      |
| Timezone        | `timezoneId: 'Asia/Kolkata'`           |
| Permissions     | `permissions: ['geolocation']`         |
| Geolocation     | `geolocation: { latitude, longitude }` |
| Color scheme    | `colorScheme: 'dark'`                  |
| Browser channel | `channel: 'chrome'`                    |

### When to use it, when not, trade-offs

**Use:** projects for the browser/device matrix; `test.use` for one file's override; `grantPermissions` + `setGeolocation` for location features.

**Do not:** call emulation real-device testing, run the full suite on every device each commit, or set geolocation without granting the permission.

**Trade-off:** realism versus cost. Keep a small cross-browser and mobile smoke set in the main pipeline and run wider regression nightly or before release.

### Worked examples and exact surface to remember

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'Mobile Safari', use: { ...devices['iPhone 13'] } }
  ]
});
```

**Does:** two projects: desktop Chrome and an iPhone 13 profile (named `Mobile Safari` in the official example). **You see:** the same tests run once per project, with the project name in brackets in the list reporter; projects are the documented way to run on several setups [docs: emulation, test-projects]. TODO(verify): that the iPhone profile defaults to WebKit and so needs WebKit installed.

```typescript
test.use({
  viewport: { width: 390, height: 844 },
  locale: 'en-GB',
  timezoneId: 'Asia/Kolkata',
  colorScheme: 'dark'
});
```

**Does:** overrides viewport, locale, timezone and colour scheme for tests in this file. **You see:** the page behaves as if it ran with that viewport, locale, timezone and colour scheme. These affect the browser only, not the test runner's timezone and locale [docs: emulation].

```typescript
await context.grantPermissions(['geolocation']);
await context.setGeolocation({ latitude: 18.5204, longitude: 73.8567 });
await context.clearPermissions();
```

**Does:** grants the geolocation permission, sets the position, and clears it afterwards. **You see:** the page's location lookups return the coordinates you set. The docs say to grant the `geolocation` permission and set the geolocation together [docs: emulation#geolocation]; without the grant the page should not get the position. TODO(verify): the exact error the page receives.

### Broken -> fixed

**Trap 1: a device preset inside a `describe`.**

```typescript
test.describe('mobile', () => {
  test.use({ ...devices['iPhone 13'] });
  test('opens menu', async ({ page }) => { /* ... */ });
});
```

**Does:** the preset sets `defaultBrowserType`, which needs a new worker. **You see:** an error saying the option cannot be used inside a describe group because it forces a new worker, and that it must be top-level or in the configuration file. TODO(verify): this is not on a docs page I read; check the exact message and that the device preset sets `defaultBrowserType`.

**Fixed:** top level of the file, or better a project in the config.

```typescript
projects: [{ name: 'Mobile Safari', use: { ...devices['iPhone 13'] } }],
```

**Does:** defines the device once. **You see:** `npx playwright test --project="Mobile Safari"` runs there.

**Trap 2: geolocation without permission** (see the third example above): `setGeolocation` alone still gives `User denied Geolocation`; add `grantPermissions(['geolocation'])`.

### Commands to run

```bash
npx playwright install webkit                       # install the WebKit browser (needed if a project runs on it)
npx playwright test --project="Mobile Safari"
npx playwright test --project=chromium --project="Pixel 7"
npx playwright codegen --device="iPhone 13" https://demo.playwright.dev/todomvc
npx playwright codegen --viewport-size="800,600" https://demo.playwright.dev/todomvc
```

**Does:** run or record under emulation. **You see:** `npx playwright install webkit` downloads that browser [docs: test-cli]; a project whose browser is not installed fails to launch until you install it. `codegen --device` opens the recorder with that device's viewport and user agent [docs: codegen].

### Manual angle

Manual compatibility testing checks real risk: supported browser matrix, mobile layout,
timezone/date formats, language/locale, permissions, and responsive tables/modals.
Playwright can automate the repeatable slice.

### Automation angle

Use projects for repeated device/browser matrix and `test.use` for a focused override.

Trade-off: running every test across every device/browser is expensive. Run core smoke
widely, full regression selectively.

### Quick revision points

- Emulation = controlled browser conditions.
- Use projects for matrix.
- Use `test.use` for scoped override.
- Geolocation needs permission.
- Do not run everything everywhere.

### Try it (10 minutes)

1. In your config add `{ name: 'Pixel 7', use: { ...devices['Pixel 7'], locale: 'en-GB' } }` as a project (TODO(verify): that the Pixel 7 preset runs on Chromium, so no extra browser to install).
2. Write a test that prints `await page.evaluate(() => [navigator.language, Intl.DateTimeFormat().resolvedOptions().timeZone])` and run `npx playwright test --project="Pixel 7"`. **You see:** `en-GB` and the timezone you configured [docs: emulation#locale--timezone]. TODO(verify): the exact timezone string the browser prints.
3. Run `npx playwright codegen --device="iPhone 13" playwright.dev` and look at the page at phone width.
4. Add the geolocation snippet and prove it fails without `grantPermissions`.

## Project example

**How I would set this up (standard practice):** keep the main browser in the merge pipeline and run selected critical flows across other browser/device projects nightly or before release, instead of every regression test on every viewport.

TODO(practice-project): replace with the real practice project (projects matrix in `playwright.config.ts`).
Not claimed from BASES_PLAYWRIGHT: the resume has no cross-browser or device matrix, and mobile is manual only (LambdaTest, no Appium).

## Answer (say this)

> Playwright can emulate device and browser conditions through config projects or test.use: viewport, device profiles, locale, timezone, permissions, geolocation, colour scheme and browser channel. I use projects for the browser and device matrix, and test.use for a focused override on one block. Geolocation needs the permission granted as well as the coordinates. The trade-off is realism and cost: emulation is not real-device testing, and running every test on every browser on every commit is expensive. So I keep a small cross-browser and mobile smoke set in the main pipeline, run wider regression nightly or before release, and use real devices for device-specific issues.


## Common interview Q&A

### Q: How do you test mobile viewport?

Use device projects such as `devices['iPhone 13']` or set `viewport` with `test.use`.

### Q: Is emulation equal to real device testing?

No. It simulates browser/device conditions, but final confidence for device-specific
issues may still need real devices.

### Q: How test geolocation?

Grant geolocation permission and set latitude/longitude on context or config.

### Q: How handle browser matrix?

Use Playwright projects and run selected smoke/regression based on risk and CI cost.

## Weak areas to watch

- Calling device emulation the same as real-device testing.
- Running the full suite on every browser/device every commit.
- Forgetting device presets include user agent and viewport.
- Setting geolocation without granting permission.
- Confusing browser timezone with test runner timezone.
- Ignoring responsive tables/modals.

## Key takeaway

> **Emulation is controlled browser conditions, not real devices: use projects for the matrix, `test.use` for overrides, and do not run everything everywhere.**
