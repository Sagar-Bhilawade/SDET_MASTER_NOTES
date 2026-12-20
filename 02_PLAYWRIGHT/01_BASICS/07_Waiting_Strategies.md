# Waiting Strategies

## What it is

Waiting strategy is how a test waits for the application to reach the expected state.
Playwright has auto-waiting for actions and web-first assertions, but some waits still
need explicit event, navigation, response, or polling logic.

## Why it matters

"Playwright auto-waits" is a common shallow answer. Strong answer explains where
auto-waiting helps and where it stops.

- **Weak answer:** "Playwright auto-waits, so I never need waits."
- **Strong SDET answer adds:** exactly where auto-waiting stops, event pre-waits, `expect.poll`, and the timeout trade-off.

## Topic breakdown

### How it works, in plain words

Waiting in Playwright happens in two built-in places. Before an action it waits until the element is actionable (exactly one match, visible, stable, enabled, not covered, not inert, editable if typing). In a web-first assertion it keeps re-checking until the expected state shows up or 5 s pass. Nothing else waits automatically: a finished API call, a saved record, a download or a new tab are business events, so you wait for them with a URL assertion, a response or event promise, or `expect.poll`. The common trap is waiting for time (`waitForTimeout`) instead of waiting for a state, because a time is either too short (flaky) or too long (slow).

### Main subtopics, terms and exact wording

#### Actionability checks

Before many actions, Playwright checks:

- visible,
- stable,
- receives events,
- enabled,
- editable where relevant,
- not inert (not inside an `inert` subtree),
- and the locator must resolve to exactly one element.

#### Actionability matrix

| Action | Visible | Stable | Receives Events | Enabled | Editable | Not Inert |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| `click`, `dblclick`, `check`, `uncheck`, `setChecked`, `tap` | Yes | Yes | Yes | Yes | - | Yes |
| `hover`, `dragTo` | Yes | Yes | Yes | - | - | - |
| `screenshot` | Yes | Yes | - | - | - | - |
| `fill`, `clear` | Yes | - | - | Yes | Yes | Yes |
| `selectOption` | Yes | - | - | Yes | - | Yes |
| `selectText` | Yes | - | - | - | - | - |
| `scrollIntoViewIfNeeded` | - | Yes | - | - | - | - |
| `blur`, `dispatchEvent`, `focus`, `press`, `pressSequentially`, `setInputFiles` | - | - | - | - | - | - |

This is the follow-up point: Playwright auto-waits, but **not every action waits for the
same things**.

#### Wait types

| Wait | Syntax | Use |
|---|---|---|
| Action auto-wait | `locator.click()` | Waits for actionability |
| Web assertion | `expect(locator).toBeVisible()` | Waits for UI state |
| URL wait | `expect(page).toHaveURL()` | Navigation result |
| Event wait | `page.waitForEvent()` | Popup/download/dialog |
| Request/response wait | `page.waitForRequest/Response()` | API side effect |
| Polling | `expect.poll()` | Eventually consistent state |
| Function wait | `page.waitForFunction()` | Custom browser condition |
| Hard wait | `page.waitForTimeout()` | Avoid except temporary debugging |

### When to use it, when not, trade-offs

**Use:** actionability for actions, web-first assertions for UI state, event or response promises for side effects, `expect.poll` for eventual consistency, `waitForFunction` for browser-only conditions.

**Do not:** use `waitForTimeout` outside quick debugging (the official docs say tests that wait for time are inherently flaky), `networkidle` as a default (docs mark it DISCOURAGED), or raise timeouts to hide slow data.

**Trade-off:** long timeouts hide slowness and slow CI; short ones give false failures. Keep defaults and add targeted waits.

### Worked examples and exact surface to remember

```typescript
await expect(locator).toBeVisible();
await expect(locator).toHaveText('Ready');
await expect(page).toHaveURL(/dashboard/);
await page.waitForLoadState('networkidle');
await page.waitForFunction(() => window.appReady === true);
```

**Does:** examples of waiting for UI state, a URL, load state and a browser condition. **You see:** each returns as soon as the condition is true; assertions fail when the 5 s assertion timeout ends [docs: test-assertions, test-timeouts, actionability].

```typescript
const popupPromise = page.waitForEvent('popup');
await page.getByRole('link', { name: 'Open report' }).click();
const popup = await popupPromise;
```

**Does:** starts waiting for the popup first, then clicks, then gets the new page. **You see:** a `Page` object for the new tab, the popup, once it opens [docs: pages#handling-popups].

### Broken -> fixed

**Trap: waiting for time.**

```typescript
await page.getByRole('button', { name: 'Start' }).click();
await page.waitForTimeout(5000);
expect(await page.locator('#finish').textContent()).toBe('Hello World!');
```

**Does:** always sleeps 5 s, then reads the text once. **You see:** a slow test that goes red the day the app takes 6 s. The docs say tests that wait for time are inherently flaky and `waitForTimeout` is for debugging only [docs: api/class-page, waitForTimeout].

**Fixed:** wait for the state, not the clock.

```typescript
await page.getByRole('button', { name: 'Start' }).click();
await expect(page.locator('#finish')).toHaveText('Hello World!');
```

**Does:** re-checks until the text appears. **You see:** it finishes as soon as the text appears, within the 5 s assertion timeout; pass a longer `timeout` option if the app is slower [docs: test-assertions, test-timeouts].

### Commands to run

```bash
npx playwright test --timeout=60000          # test timeout (default 30 s)
npx playwright test --global-timeout=600000  # cap the whole run
npx playwright test --repeat-each=10 -g "search"   # run one test 10 times to see timing flakiness
npx playwright test --retries=2
```

**Does:** control timeouts and expose timing problems. **You see:** failures name the timeout that ran out: the test timeout is 30 s by default (`Test timeout of 30000ms exceeded`), the assertion timeout 5 s, and the action and navigation timeouts have no default, so a stuck click ends at the test timeout [docs: test-timeouts].

### Manual angle

Manual testers wait based on meaningful states: spinner gone, result visible, file
downloaded, status changed. Automation should wait for those same signals, not arbitrary
seconds.

### Automation angle

Prefer state-based waits:

```typescript
await expect(page.getByRole('status')).toHaveText('Completed');
```

**Does:** waits for the status element to read Completed. **You see:** passes the moment the text changes.

Use event pre-wait:

```typescript
const responsePromise = page.waitForResponse('**/api/search');
await page.getByRole('button', { name: 'Search' }).click();
const response = await responsePromise;
```

**Does:** registers the wait for the response before the click, then awaits it. **You see:** the `Response` object, from which you can read `status()` [docs: network, api/class-page#page-wait-for-response].

Avoid:

```typescript
await page.waitForTimeout(5000);
```

**Does:** sleeps five fixed seconds. **You see:** a test that always takes five extra seconds and still fails if the app needs six.

### Quick revision points

- Auto-waiting is not magic.
- Different actions have different actionability checks.
- Wait for state, not seconds.
- Web-first assertions retry.
- Event waits start before action.
- Hard waits are temporary debugging only.

### Try it (10 minutes)

1. Open https://the-internet.herokuapp.com/dynamic_loading/1. Write a test that clicks Start and asserts `#finish` has text `Hello World!` with a web-first assertion.
2. Replace the assertion with `waitForTimeout(1000)` and read the text once. **You see:** it fails or passes depending on the day. That is a flaky test.
3. Add `page.waitForResponse('**/*')` before a click on any page and print `response.status()`.
4. Run with `--repeat-each=5` and compare the two versions.

## Project example

**REAL (resume, CIP_LEGACY, Selenium):** replaced hard sleeps with dynamic Fluent Waits and reduced flaky tests to under 2% across 300+ automated scenarios. That is the honest "wait for a condition, not time" story.

**Playwright side (standard practice):** web-first assertions and event/response waits instead of hard waits, so tests wait for real app state.

TODO(verify): the old note linked removing hard waits in BASES_PLAYWRIGHT to a CI speed-up. That cause is not in the resume, so do not say it.
TODO(practice-project): replace the Playwright side with the real practice project.

## Answer (say this)

> Playwright auto-waits, but only for actionability before an action and for retrying web-first assertions. It does not know your business state, such as a saved record or a finished API call. So I wait for the right signal: an assertion on visible state, a URL assertion, or an event or response promise started before the click. For eventually consistent state I use expect.poll. Hard waits are either too short and flaky or too long and slow, because they wait for time, not a condition. In my Selenium work, replacing hard sleeps with Fluent Waits got flakiness under 2 percent. I fix the state being waited on, not the timeout.


## Common interview Q&A

### Q: If Playwright auto-waits, why tests still fail?

Auto-waiting waits for actionability and assertions, not wrong data, failed API, bad
requirements, environment down, or custom business state.

### Q: Which actionability checks does click perform?

Click waits for one matching element that is visible, stable, receives events, enabled, and not inert. It
does not wait for business state like "data saved".

### Q: Does `press()` wait like `click()`?

No. Keyboard-style actions such as `press()` do not perform the full click actionability
matrix. If the element/state must be visible or ready, assert that separately.

### Q: Why is hard wait bad?

It is either too short and flaky or too long and slow. It waits for time, not condition.

### Q: When use `waitForFunction`?

When the state exists in the browser but is not easily represented by a locator or URL.

### Q: Why start event wait before action?

If the event happens immediately, starting the wait after the action can miss it.

## Weak areas to watch

- Saying auto-waiting covers API response or custom business state.
- Using hard waits as normal strategy.
- Waiting for `networkidle` for every page without reason.
- Starting event wait after the click.
- Reading text once and using generic assertion.
- Increasing timeout instead of fixing data/state.

## Key takeaway

> **Wait for a state, not for seconds: auto-waiting covers actionability and web-first assertions only, and event waits start before the action.**
