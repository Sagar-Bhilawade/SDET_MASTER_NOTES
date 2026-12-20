# Handling Complex UI

## What it is

Complex UI means browser behaviors beyond simple click/fill/assert: iframes, dialogs,
new tabs/popups, file upload/download, shadow DOM, drag-drop, keyboard shortcuts, and
dynamic overlays.

## Why it matters

These are practical-round favorites because they prove real Playwright experience. A
candidate who only knows basic clicks gets stuck here.

- **Weak answer:** "I click it with force or use a sleep."
- **Strong SDET answer adds:** the specific API per behaviour, the pre-wait pattern, and a maintenance-cost trade-off.

## Topic breakdown

### How it works, in plain words

Some page features are not elements you click; they are browser events that happen around your click. A new tab, a download and a JavaScript dialog (alert, confirm, prompt) each fire an event on the page, and iframes are separate documents inside the page. Playwright has a specific API for each: you start listening for the event before the action that causes it, do the action, then await the event. Dialogs are the strictest: they block the page until handled, and with no listener Playwright auto-dismisses them, while a listener that does not accept or dismiss makes the action hang. Iframes need no switching; you scope through them with `frameLocator`.

### Main subtopics, terms and exact wording

| UI case | Playwright surface |
|---|---|
| iframe | `frameLocator()` |
| alert/confirm/prompt | `page.on('dialog')` or `page.once('dialog')` |
| new tab/popup | `page.waitForEvent('popup')` |
| download | `page.waitForEvent('download')` |
| upload | `locator.setInputFiles()` |
| shadow DOM | normal locators pierce open shadow roots |
| drag-drop | `locator.dragTo()` |
| keyboard | `locator.press()`, `page.keyboard` |
| overlay/modal | role locators + actionability/assertions |

### When to use it, when not, trade-offs

**Use:** `frameLocator` for iframes, `page.once('dialog')` for dialogs, `waitForEvent('popup')` for new tabs, `waitForEvent('download')` for exports, `setInputFiles` for uploads.

**Do not:** start the event wait after the click, use Selenium-style frame switching, use XPath into shadow DOM, or force clicks to get past a modal.

**Trade-off:** these flows cost more to maintain. Automate the critical ones and leave rare edge cases to manual checks.

### Worked examples and exact surface to remember

Iframe:

```typescript
const frame = page.frameLocator('#report-frame');
await frame.getByRole('button', { name: 'Run' }).click();
```

**Does:** finds a button inside the iframe and clicks it, with no switching. **You see:** the click happens inside the frame; you do not switch context first [docs: frames].

Dialog:

```typescript
page.once('dialog', async dialog => {
  expect(dialog.message()).toContain('Delete');
  await dialog.accept();
});
await page.getByRole('button', { name: 'Delete' }).click();
```

**Does:** registers a one-time dialog handler, then clicks Delete. **You see:** the dialog is accepted and the page continues; the listener must handle the dialog, or the action stalls [docs: dialogs].

Popup:

```typescript
const popupPromise = page.waitForEvent('popup');
await page.getByRole('link', { name: 'Open report' }).click();
const popup = await popupPromise;
await expect(popup).toHaveURL(/report/);
```

**Does:** waits for a popup before the click, then asserts its URL. **You see:** a second `Page` for the new tab, whose URL you can assert [docs: pages#handling-popups].

Download:

```typescript
const downloadPromise = page.waitForEvent('download');
await page.getByRole('button', { name: 'Export' }).click();
const download = await downloadPromise;
await download.saveAs('downloads/report.csv');
```

**Does:** waits for a download before the click, then saves it. **You see:** a file saved to `downloads/report.csv`; `download.suggestedFilename()` gives the name the page suggested [docs: downloads].

Upload:

```typescript
await page.getByLabel('Upload file').setInputFiles('fixtures/input.csv');
```

**Does:** attaches a file to the upload input. **You see:** the file is selected on the input, as if the user had chosen it; the locator must point at an `input` of type `file` [docs: input#upload-files].

Shadow DOM:

```typescript
await page.getByText('Details').click();
```

**Does:** clicks text inside an open shadow root with a normal locator. **You see:** it works with no special code: locators work in shadow DOM by default, except XPath and closed-mode shadow roots [docs: locators#locate-in-shadow-dom].

### Broken -> fixed

**Trap: a dialog listener that never answers.**

```typescript
page.on('dialog', () => {});                         // listener registered, but does nothing
await page.getByRole('button', { name: 'Delete' }).click();   // opens a confirm()
```

**Does:** the dialog is open and nobody accepts or dismisses it, so the page is frozen. **You see:** the click never returns and the test ends at the test timeout. The docs: a dialog listener must handle the dialog, otherwise the action stalls, because dialogs are modal and block the page until handled [docs: dialogs].

**Fixed:** register before the action, and answer.

```typescript
page.once('dialog', dialog => dialog.accept());
await page.getByRole('button', { name: 'Delete' }).click();
```

**Does:** accepts the dialog once. **You see:** the click completes and the page continues. With no listener at all, dialogs are auto-dismissed, except `beforeunload` dialogs, which are auto-accepted [docs: dialogs].

### Commands to run

```bash
npx playwright codegen https://demo.playwright.dev/todomvc   # records popups, dialogs, frames too
npx playwright test --headed -g "download"
npx playwright test --debug
```

**Does:** record or watch these flows. **You see:** `codegen` writes the `waitForEvent('popup')`-style lines when you click a link that opens a tab, so you can compare with the pattern above.

### Manual angle

Manual testers naturally validate these flows because users hit them directly: upload a
file, export report, open a new tab, accept a confirmation, work inside embedded content,
or use keyboard behavior.

### Automation angle

Use Playwright's specific API for each browser behavior instead of forcing clicks.

Important trade-off: complex UI tests are often higher maintenance, so automate critical
flows and keep edge cases focused.

### Quick revision points

- Use the specific API.
- Event wait before action.
- `frameLocator`, not switchTo frame.
- Upload uses `setInputFiles`.
- Open shadow DOM works with locators.

### Try it (10 minutes)

A self-contained test, no third-party site:

```typescript
test('complex UI', async ({ page, context }) => {
  await context.route('https://demo.test/**', r => r.fulfill({
    contentType: 'text/html',
    body: r.request().url().endsWith('/report') ? '<h1>Report</h1>' : '<h1>Home</h1>' }));
  await page.setContent(`<a href="https://demo.test/report" target="_blank">Open report</a>
    <button onclick="document.title=confirm('Delete?')">Delete</button>
    <iframe srcdoc="<button>Run</button>" id="f"></iframe>`);
  const popupPromise = page.waitForEvent('popup');
  await page.getByRole('link', { name: 'Open report' }).click();
  await expect(await popupPromise).toHaveURL(/report/);
  page.once('dialog', d => d.accept());
  await page.getByRole('button', { name: 'Delete' }).click();
  await expect(page).toHaveTitle('true');
  await page.frameLocator('#f').getByRole('button', { name: 'Run' }).click();
});
```

**Does:** a fake site via `context.route`, then popup, dialog and iframe in one test. **You see:** a pass if the steps behave as the docs describe. Now remove `page.once('dialog'...)`: with no listener the dialog is auto-dismissed [docs: dialogs], so the page should get `false` from `confirm()` and the title becomes `false`. TODO(verify): run it and tell me if it does not hold.

## Project example

**How I would set this up (standard practice):** for an export/download or a modal confirmation, start the event wait before the user action, then assert the downloaded file or popup behaviour; for iframes use `frameLocator` instead of switching driver context as in Selenium.

TODO(practice-project): replace with the real practice project (export download, iframe, dialog).
TODO(verify): which of these flows exist in BASES_PLAYWRIGHT.

## Answer (say this)

> For complex UI I use the Playwright API built for each behaviour instead of forcing clicks. Iframes use frameLocator, with no driver context switching like Selenium. Dialogs use page.once dialog, registered before the action. New tabs use waitForEvent popup, downloads use waitForEvent download, and uploads use setInputFiles. Open shadow DOM works with normal locators, though XPath does not pierce it. The key pattern is pre-wait: create the event promise first, perform the action, then await it. These tests cost more to maintain and break more easily, so I automate only the critical flows, keep selectors and events precise, and leave rare edge cases to manual checks.


## Common interview Q&A

### Q: How do you handle iframe?

Use `frameLocator('#frame').getByRole(...).click()`. In Playwright, you do not switch
driver context like Selenium.

### Q: How do you handle alert?

Register `page.once('dialog', handler)` before the action that opens it.

### Q: How do you handle download?

Start `page.waitForEvent('download')`, click export, then await the download.

### Q: Does Playwright support shadow DOM?

Open shadow DOM works with normal locators. XPath does not pierce shadow roots, and closed
shadow roots are not supported.

## Weak areas to watch

- Starting popup/download wait after clicking.
- Using Selenium-style frame switching language.
- Handling dialog after the action.
- Assuming XPath pierces shadow DOM.
- Testing upload by typing into hidden input manually.
- Using `force` instead of waiting for modal/overlay state.

## Key takeaway

> **Use the specific API for each browser behaviour, and always create the event wait before the action.**
