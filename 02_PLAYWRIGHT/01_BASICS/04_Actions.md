# Actions

## What it is

Actions are Playwright operations that interact with the page: click, fill, check, press,
select, upload, drag, hover, and keyboard/mouse operations.

Actions are not raw DOM commands. Before many actions, Playwright checks actionability so
it does not click an element that is hidden, moving, disabled, or covered.

## Why it matters

Interviewers ask actions to check if you understand real user interaction, auto-waiting,
and when low-level actions are risky.

- **Weak answer:** "Playwright auto-waits for everything before every action."
- **Strong SDET answer adds:** different actions wait for different checks, event waits start before the action, and `force` is a smell.

## Topic breakdown

### How it works, in plain words

An action is Playwright doing what a user would do, but only when the user could. Before a click it waits until the element exists once, is visible, has stopped moving, is enabled, is not covered by something else, and is not inert; if all that does not become true within the timeout, the action fails and the call log says which condition was missing. Different actions need different checks: a click needs all of them, but `fill` only needs the field to be visible, enabled and editable, and `press` or `setInputFiles` check nothing. Events such as a download or a popup are separate: you start listening for them before the click, because they can fire instantly.

### Main subtopics, terms and exact wording

| Action | Syntax | Use |
|---|---|---|
| Click | `locator.click()` | Buttons, links, menu items |
| Double-click | `locator.dblclick()` | Grid/table interactions |
| Right-click | `locator.click({ button: 'right' })` | Context menus |
| Fill | `locator.fill('text')` | Clear and set input value |
| Type/press sequentially | `locator.pressSequentially('text')` | Keyboard-event-heavy fields |
| Press key | `locator.press('Enter')` | Keyboard shortcuts/forms |
| Check/uncheck | `locator.check()`, `locator.uncheck()` | Checkbox/radio |
| Select option | `locator.selectOption('IN')` | Select dropdowns |
| Hover | `locator.hover()` | Menus/tooltips |
| Upload | `locator.setInputFiles(path)` | File inputs |
| Drag | `locator.dragTo(target)` | Drag-drop UI |
| Focus/blur | `locator.focus()`, `locator.blur()` | Focus behavior |

#### Which actions wait for which checks

Playwright actionability is not the same for every action. Memorize the pattern, not only
the word "auto-wait".

| Action | Visible | Stable | Receives Events | Enabled | Editable | Not Inert |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| `locator.click()` | Yes | Yes | Yes | Yes | - | Yes |
| `locator.dblclick()` | Yes | Yes | Yes | Yes | - | Yes |
| `locator.check()` | Yes | Yes | Yes | Yes | - | Yes |
| `locator.uncheck()` | Yes | Yes | Yes | Yes | - | Yes |
| `locator.setChecked()` | Yes | Yes | Yes | Yes | - | Yes |
| `locator.tap()` | Yes | Yes | Yes | Yes | - | Yes |
| `locator.hover()` | Yes | Yes | Yes | - | - | - |
| `locator.dragTo()` | Yes | Yes | Yes | - | - | - |
| `locator.screenshot()` | Yes | Yes | - | - | - | - |
| `locator.fill()` | Yes | - | - | Yes | Yes | Yes |
| `locator.clear()` | Yes | - | - | Yes | Yes | Yes |
| `locator.selectOption()` | Yes | - | - | Yes | - | Yes |
| `locator.selectText()` | Yes | - | - | - | - | - |
| `locator.scrollIntoViewIfNeeded()` | - | Yes | - | - | - | - |
| `locator.blur()`, `dispatchEvent()`, `focus()`, `press()`, `pressSequentially()`, `setInputFiles()` | - | - | - | - | - | - |

Important interpretation:

- Click-like actions need visible, stable, receives events, enabled and not inert (and the locator must match exactly one element).
- Text-entry actions like `fill` need visible, enabled, and editable, but not stable or
  receives events.
- Keyboard/focus/dispatch/file-input actions do not wait for the full user-click checks.
- If the action does not wait for the state you need, add the right assertion/wait before
  or after it.
- The official list has six checks: visible, stable, receives events, enabled, editable, not inert (an `inert` subtree cannot be clicked or focused).

### When to use it, when not, trade-offs

**Use:** high-level locator actions (`click`, `fill`, `check`, `selectOption`, `setInputFiles`) for normal behaviour; keyboard and mouse APIs only when the feature depends on key or mouse events.

**Do not:** use `force: true` as a routine fix, or type character by character when `fill` is enough (`locator.type` is deprecated; use `fill`, or `pressSequentially` when key events matter).

**Trade-off:** forcing or bypassing actionability can make a test green while a real user is blocked by an overlay.

### Worked examples and exact surface to remember

```typescript
await page.getByRole('button', { name: 'Submit' }).click();
await page.getByLabel('Email').fill('user@example.com');
await page.getByLabel('Country').selectOption('IN');
await page.getByRole('checkbox', { name: 'Accept' }).check();
await page.getByRole('button', { name: 'Save' }).press('Enter');
await page.getByLabel('Upload').setInputFiles('fixtures/report.pdf');
```

**Does:** the six everyday actions: click, fill, select, check, press Enter, upload. **You see:** each runs once the element is ready; a not-ready element ends in a timeout with a call log.

Event-first pattern:

```typescript
const downloadPromise = page.waitForEvent('download');
await page.getByRole('button', { name: 'Export' }).click();
const download = await downloadPromise;
```

**Does:** starts listening for the download first, then clicks Export, then waits for the file event. **You see:** a `Download` object; `download.suggestedFilename()` gives the file name the page suggested [docs: downloads].

Force click:

```typescript
await locator.click({ force: true });
```

**Does:** clicks without the 'receives events' check. **You see:** the click is sent even if an overlay covers the button, because `force` skips the check that the target receives the click [docs: actionability#forcing-actions]. The test can go green while a real user is blocked.

Use `force` only when you intentionally bypass actionability, because it can hide real UI
bugs.

### Broken -> fixed

**Trap: clicking something that is covered.**

```typescript
await page.locator('#i').click();      // a full-page overlay sits on top
```

**Does:** waits for the click to land, but the overlay keeps taking the click. **You see:** a `TimeoutError` when the timeout ends. The docs say the action auto-waits for all checks to pass, and fails with `TimeoutError` if they do not pass within the timeout [docs: actionability]. A covered element fails the "receives events" check; a disabled button fails the "enabled" check. TODO(verify): the exact call-log wording.

**Fixed:** deal with the cause (close the overlay, wait for it to go), not the symptom.

```typescript
await expect(page.locator('#o')).toBeHidden();
await page.locator('#i').click();
```

**Does:** waits until the overlay is gone, then clicks. **You see:** a normal click. `{ force: true }` would "pass" but hide the bug.

### Commands to run

```bash
npx playwright codegen https://demo.playwright.dev/todomvc   # record clicks, fills, checks
npx playwright test --headed                                  # watch each action happen
npx playwright test --headed --workers=1 -g "add a todo"
```

**Does:** record or watch actions. **You see:** `codegen` writes the action lines as you perform them; `--headed` shows the real browser clicking.

### Manual angle

Manual testers know the difference between a user-visible action and an implementation
shortcut. Automation should model the user where behavior matters, especially for forms,
keyboard access, validation, and menus.

### Automation angle

Prefer high-level locator actions. Use low-level keyboard/mouse only when the behavior
depends on those events.

Examples:

- `fill()` for normal inputs because it clears and sets value.
- `press()` for Enter/search behavior.
- `hover()` for tooltip/menu behavior.
- `setInputFiles()` for upload controls.
- `force: true` only with clear reason, not as a normal fix.

### Quick revision points

- Actions do; assertions check.
- Prefer locator actions.
- `fill` for normal text fields.
- Different actions wait for different checks.
- Event waits must start before the action.
- Avoid `force` as a normal fix.

### Try it (10 minutes)

1. On https://demo.playwright.dev/todomvc add three todos with `fill` + `press('Enter')`.
2. Tick one with `check()` and assert `toHaveClass(/completed/)` on its row.
3. Add `await page.pause()` before the check and run `npx playwright test --headed`. **You see:** the Inspector opens; step with Resume or Step over and watch which action does what.
4. Open `https://playwright.dev/docs/actionability` and match the table to what you just did: which of your actions waited for what.

## Project example

**How I would set this up (standard practice):** high-level actions (`click`, `fill`, `selectOption`, upload and download event patterns); no `force` unless the test deliberately bypasses actionability, because otherwise it can hide overlay or layout defects.

TODO(practice-project): replace with the real practice project.
TODO(verify): upload/download coverage in BASES_PLAYWRIGHT.

## Answer (say this)

> Playwright actions behave like a user and wait for actionability before acting. Click needs the element visible, stable, enabled and able to receive events; fill needs visible, enabled and editable. Not every action waits for the same checks, so for keyboard, focus or file upload I add an assertion myself. I prefer high-level actions like click, fill, check and selectOption, and use fill rather than typing unless the feature depends on key events. For downloads and popups I start the event wait before the click. I avoid force true, because it bypasses actionability and can turn a real overlay bug into a green test.


## Common interview Q&A

### Q: Why `fill()` instead of typing?

`fill()` clears and sets value directly for normal inputs. Use keyboard-style input only
when the app behavior depends on key events.

### Q: What does `force: true` do?

It bypasses some actionability checks. Use it rarely because it can hide real UI issues.

### Q: How do you handle download after click?

Start `page.waitForEvent('download')` before the click, then await the promise after the
click.

### Q: Why can click time out?

The element may be hidden, disabled, moving, covered by overlay, outside viewport, or the
locator may point to the wrong element.

### Q: Do all actions wait for the same checks?

No. Click waits for visible, stable, receives events, enabled, and not inert. Fill waits for
visible, enabled, editable, and not inert. Press/focus/dispatch/file upload do not perform the full click-like
actionability checks, so add explicit assertions when the state matters.

## Weak areas to watch

- Using `type`/keyboard events for every input when `fill` is enough.
- Clicking before waiting for the correct event.
- Using `force: true` to silence real problems.
- Clicking CSS targets instead of user-facing controls.
- Not asserting the result after action.
- Forgetting upload/download flows need event handling.

## Key takeaway

> **Different actions wait for different checks; prefer high-level actions, start event waits before the action, and never use `force` as a normal fix.**
