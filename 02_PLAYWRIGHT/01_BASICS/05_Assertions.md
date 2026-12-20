# Assertions

## What it is

Assertions verify expected behavior. In Playwright, `expect` has web-first assertions
that auto-retry for UI state, plus normal generic assertions for values, objects, arrays,
and API response data.

Actions make something happen. Assertions prove the expected result happened.

## Why it matters

Assertions decide whether tests catch real bugs or only perform steps. Interviewers often
probe exact matcher differences, auto-retry behavior, soft assertions, API assertions,
and weak assertion traps.

- **Weak answer:** "I assert the element is visible."
- **Strong SDET answer adds:** web-first vs generic assertions, `expect.poll` for non-UI state, and asserting behaviour that proves the requirement.

## Topic breakdown

### How it works, in plain words

`expect` has two families. Web-first assertions (`toBeVisible`, `toHaveText`, `toHaveURL`, `toHaveCount`) take a locator or page, and they retry: Playwright re-checks the page over and over until the condition is true or the assertion timeout (5 s by default) runs out. Generic assertions (`toBe`, `toEqual`, `toMatchObject`) check a plain value once, with no waiting. So use web-first for anything on the screen, and generic only for values you already captured, such as an API response body. For things that are not a locator (a job status from an API) use `expect.poll` or `expect.toPass`, which retry a function.

### Main subtopics, terms and exact wording

#### Auto-retrying locator assertions

| Assertion | Checks |
|---|---|
| `toBeVisible()` | Element is visible |
| `toBeHidden()` | Element is hidden or not visible |
| `toBeAttached()` | Element exists in DOM |
| `toBeChecked()` | Checkbox/radio is checked |
| `toBeDisabled()` | Element is disabled |
| `toBeEnabled()` | Element is enabled |
| `toBeEditable()` | Element can be edited |
| `toBeEmpty()` | Element/input has no content |
| `toBeFocused()` | Element has focus |
| `toBeInViewport()` | Element intersects viewport |
| `toHaveText()` | Exact/full text match |
| `toContainText()` | Partial text match |
| `toHaveValue()` | Input value |
| `toHaveValues()` | Selected values in multi-select |
| `toHaveCount()` | Locator resolves to exact count |
| `toHaveAttribute()` | Attribute value |
| `toHaveClass()` | Class list/string |
| `toContainClass()` | Contains class without exact full match |
| `toHaveCSS()` | Computed CSS property |
| `toHaveId()` | Element id |
| `toHaveJSProperty()` | JS property |
| `toHaveRole()` | ARIA role |
| `toHaveAccessibleName()` | Accessible name |
| `toHaveAccessibleDescription()` | Accessible description |
| `toHaveScreenshot()` | Element screenshot baseline |
| `toMatchAriaSnapshot()` | ARIA tree snapshot |

#### Page and response assertions

| Assertion | Checks |
|---|---|
| `expect(page).toHaveURL()` | Current URL |
| `expect(page).toHaveTitle()` | Page title |
| `expect(page).toHaveScreenshot()` | Page screenshot baseline |
| `expect(page).toMatchAriaSnapshot()` | Page ARIA snapshot |
| `expect(response).toBeOK()` | API response status is OK |

#### Generic non-retrying assertions

Use these for values already captured, not for waiting on UI:

- `toBe`, `toEqual`, `toStrictEqual`, `toMatchObject`
- `toContain`, `toContainEqual`, `toHaveLength`, `toHaveProperty`, `toMatch`
- `toBeTruthy`, `toBeFalsy`, `toBeDefined`, `toBeUndefined`, `toBeNull`, `toBeNaN`
- `toBeGreaterThan`, `toBeGreaterThanOrEqual`, `toBeLessThan`, `toBeLessThanOrEqual`
- `toBeCloseTo`, `toBeInstanceOf`, `toThrow`

#### Assertion control

- `.not`
- `expect.soft`
- custom assertion message
- `expect.configure`
- `expect.poll`
- `expect.toPass`
- `expect.extend`
- asymmetric matchers: `expect.any`, `expect.anything`, `expect.objectContaining`,
  `expect.arrayContaining`, `expect.stringContaining`, `expect.stringMatching`

### When to use it, when not, trade-offs

**Use:** web-first assertions for UI state; generic ones for captured values; `expect.poll` for eventually consistent backend state; `expect.soft` to collect several independent checks.

**Do not:** read a value once and assert it (`expect(await locator.textContent()).toBe(...)`), use soft assertions when later steps depend on the earlier check, or treat screenshot assertions as functional proof.

**Trade-off:** too few assertions make a green test meaningless; too many low-value ones make it noisy and brittle.

### Worked examples and exact surface to remember

```typescript
await expect(locator).toBeVisible();
await expect(locator).toBeHidden();
await expect(locator).toHaveText('Submitted');
await expect(locator).toContainText('Submit');
await expect(locator).toHaveCount(3);
await expect(locator).toHaveValue('user@example.com');
await expect(locator).toBeChecked();
await expect(locator).toBeEnabled();
await expect(locator).toBeDisabled();
await expect(locator).toHaveAttribute('href', '/dashboard');
```

**Does:** the everyday locator assertions. **You see:** a pass, or, once the 5 s assertion timeout ends, a failure that shows the expected and received values and a call log [docs: test-timeouts#expect-timeout, test-assertions].

```typescript
await expect(page).toHaveURL(/.*dashboard/);
await expect(page).toHaveTitle(/Dashboard/);
await expect(response).toBeOK();
```

**Does:** asserts the URL, the title, and that an API response is OK. **You see:** on mismatch, a failure after the assertion timeout showing the expected pattern and the URL actually received. TODO(verify): the exact failure text.

```typescript
await expect.soft(locator).toHaveText('Success');
await expect(locator, 'success message should appear').toBeVisible();
const slowExpect = expect.configure({ timeout: 10000 });
await slowExpect(locator).toHaveText('Ready');
```

**Does:** a soft assertion records a failure but lets the test continue; the second line adds a custom message; `expect.configure` makes a slower copy of `expect`. **You see:** the test is marked failed at the end with every soft failure listed.

### Broken -> fixed

**Trap: asserting a value read once.**

```typescript
expect(await page.locator('#status').textContent()).toBe('Saved');
```

**Does:** takes the text at this exact moment and compares it, with no retry. **You see:** a failure straight away if the app is still saving, because nothing retries, even though one second later the text would have been right. The docs say to prefer auto-retrying assertions whenever possible [docs: test-assertions].

**Fixed:** hand the locator to a web-first assertion so Playwright waits.

```typescript
await expect(page.locator('#status')).toHaveText('Saved');
```

**Does:** re-reads the element until it matches or 5 s pass. **You see:** it passes as soon as the text changes.

### Commands to run

```bash
npx playwright test -g "assertions"          # run only matching tests
npx playwright test --reporter=line          # compact output while iterating
npx playwright test --update-snapshots       # accept new baselines for toHaveScreenshot / aria snapshots
npx playwright test --retries=2              # retry failures (reveals flakiness, does not fix it)
```

**Does:** run and tune assertion-heavy tests. **You see:** `--update-snapshots` updates the reference screenshots when the page has changed on purpose [docs: test-snapshots].

Timeouts to remember: assertion timeout 5 s by default (`expect: { timeout }` in config); test timeout 30 s; `expect.toPass` defaults to timeout 0 and does not use the expect timeout, so give it one.

### Manual angle

Manual testers ask: what proves this behavior? Automation assertions should mirror that.
Do not assert that a container exists if the real requirement is that the submitted
status, saved data, or permission behavior is correct.

### Automation angle

Prefer web-first assertions for UI state:

```typescript
await expect(page.getByRole('alert')).toContainText('Saved');
```

**Does:** waits for the alert to contain 'Saved'. **You see:** passes as soon as the text appears, not after a fixed delay.

Avoid pulling a value too early and asserting synchronously:

```typescript
expect(await locator.textContent()).toBe('Saved'); // can be flaky
```

**Does:** reads the text once, immediately. **You see:** whatever was on screen at that instant, so it fails if the text appears a moment later (flaky).

Use `expect.poll` for eventually consistent non-UI state:

```typescript
await expect.poll(async () => {
  const response = await page.request.get('/api/jobs/123');
  return response.status();
}).toBe(200);
```

**Does:** keeps calling the function until it returns 200 or the poll times out. **You see:** a pass once the function returns 200; otherwise the assertion fails when the poll timeout ends (5 s by default, configurable) [docs: test-assertions#expectpoll].

### Quick revision points

- Web-first assertions auto-retry.
- Generic assertions do not auto-retry.
- Assert behavior, not implementation.
- `toBeAttached` is DOM; `toBeVisible` is user-visible.
- Use `expect.poll` for eventually consistent non-UI checks.

### Try it (10 minutes)

1. On https://demo.playwright.dev/todomvc add three todos (one, two, three). Assert `toHaveCount(3)` on `getByTestId('todo-title')` and `toHaveText(['one', 'two', 'three'])`.
2. Assert `page.locator('.todo-count')` `toContainText('3 items left')`, tick 'one', then assert `toHaveText('2 items left')` 3. Break it on purpose: change the expected text to 'Saved'. **You see:** after the 5 s assertion timeout, a failure with expected and received values and a call log [docs: test-timeouts#expect-timeout]. Read it aloud; it is your debugging starting point.
4. Replace one web-first assertion with `expect(await ...textContent()).toBe(...)` and note the difference.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): Playwright + TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts and CI-ready execution on Azure DevOps.

The resume backs "meaningful assertions" in that framework.

**How I would set this up (standard practice):** after each meaningful action, assert the user-visible or API-backed outcome: status text, URL, row count, saved field value or response status.

TODO(verify): the exact assertion style used in BASES_PLAYWRIGHT beyond "meaningful assertions".

## Answer (say this)

> Playwright assertions come in two kinds. Web-first assertions on locators and pages, such as toBeVisible, toHaveText and toHaveURL, retry until they pass or time out, so they suit dynamic UI. Generic assertions like toEqual run once, so I use them only on values already captured, such as an API body. For eventually consistent backend state I use expect.poll. I assert behaviour that proves the requirement: saved value, status, URL, row count or response status, not just that a container exists. The trade-off is volume: too few assertions make a test meaningless, too many low-value ones make it noisy and brittle.


## Common interview Q&A

### Q: `toHaveText` vs `toContainText`?

`toHaveText` expects the complete text match. `toContainText` accepts partial text. Use
exact when the full value matters; use contains for dynamic or longer text.

### Q: `toBeVisible` vs `toBeAttached`?

Attached means present in DOM. Visible means user can see it. A hidden element can be
attached but not visible.

### Q: Why avoid `expect(await locator.textContent()).toBe()`?

It reads text once. Web-first assertions retry, so `await expect(locator).toHaveText()`
is safer for async UI.

### Q: When use soft assertions?

For collecting multiple independent checks in one flow, but not when later steps depend
on earlier checks passing.

### Q: When use `expect.poll`?

When the thing to retry is not a simple locator state, such as polling API/job status.

## Weak areas to watch

- Asserting only visibility when the real behavior is data correctness.
- Using generic assertions for async UI state.
- Forgetting `await` before web-first assertions.
- Using exact text for dynamic messages.
- Overusing soft assertions.
- Treating screenshot assertions as functional validation.
- Using `.not` without first proving the right state/change.

## Key takeaway

> **Web-first assertions retry, generic ones do not; assert behaviour that proves the requirement, not implementation.**
