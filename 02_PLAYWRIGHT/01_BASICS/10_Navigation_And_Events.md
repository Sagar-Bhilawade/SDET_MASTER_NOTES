# Navigation And Events

## What it is

Navigation is moving the page to a new URL or document state. Events are browser/page
signals such as popup, download, dialog, request, response, console, and worker events.

## Why it matters

Many flaky Playwright tests come from waiting for navigation or events incorrectly.
Interviewers often ask popup/download/API-call patterns because they reveal practical
experience.

- **Weak answer:** "I use `waitForTimeout` or `networkidle` after navigation."
- **Strong SDET answer adds:** pre-waiting for popup/download/response, `on` vs `once` vs `waitForEvent`, and SPA behaviour of load states.

## Topic breakdown

### How it works, in plain words

Navigation means the page loads a new document or changes URL. Events are things the browser tells Playwright about: a popup opened, a file downloaded, a dialog appeared, a request was sent, a response came back, a console message was printed. Two tools cover them. `waitForEvent` / `waitForResponse` return a promise you await and assert on, so use them when the test needs that one event. `page.on` registers a listener that runs on every matching event in the background, so use it to observe (collect console errors, log requests). The rule that prevents most flakiness: create the wait before the action that causes the event, because the event can fire immediately.

### Main subtopics, terms and exact wording

| Surface                 | Syntax                            | Use                                   |
| ----------------------- | --------------------------------- | ------------------------------------- |
| Navigate                | `page.goto('/path')`            | Open a URL                            |
| URL assertion           | `expect(page).toHaveURL()`      | Verify navigation result              |
| Load state              | `page.waitForLoadState()`       | Wait for document/load state          |
| Popup                   | `page.waitForEvent('popup')`    | New tab/window                        |
| Any new page in context | `context.waitForEvent('page')`  | `target="_blank"` or unknown opener |
| Download                | `page.waitForEvent('download')` | Export/download                       |
| Dialog                  | `page.once('dialog')`           | Alert/confirm/prompt                  |
| Request                 | `page.waitForRequest()`         | Verify request fired                  |
| Response                | `page.waitForResponse()`        | Verify API response                   |
| Listener                | `page.on()` / `page.off()`    | Observe ongoing events                |

#### `waitForLoadState` in depth

Signature: `await page.waitForLoadState(state?, { timeout? })`. It waits until the page
reaches a **document-loading milestone**, then resolves. If that milestone was already
reached, it resolves immediately.

| State                  | Resolves when                                                         | Notes                                                                   |
| ---------------------- | --------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `'load'` (default)   | The `load` event fired: HTML, stylesheets, images, scripts finished | What you get if you pass nothing                                        |
| `'domcontentloaded'` | HTML parsed and the DOM built; images/styles may still be loading     | Earliest and fastest of the three                                       |
| `'networkidle'`      | No network connections for at least 500 ms                            | Playwright docs discourage it for tests; see the trade-off in the Automation angle |

Things that make it less useful than it looks:

- `page.goto()` **already waits for `load`**, so calling `waitForLoadState()` right after
  it is usually redundant. The same `waitUntil` choices exist on `goto` itself
  (`'load' | 'domcontentloaded' | 'networkidle' | 'commit'`; `'commit'` exists only there).
- Actions that trigger a navigation (a `click` on a link) wait for that navigation, so you
  rarely need it after them.
- **SPAs:** route changes use `pushState`, no new document loads, so no `load` event fires.
  Waiting for a load state tells you nothing. Use `expect(page).toHaveURL()` plus an
  assertion on a visible element.
- **"Loaded" is not "ready":** `load` can fire before API data renders. Assert the
  specific element or response you need, not the load state.
- Where it genuinely helps: a freshly opened popup / new tab (`newPage.waitForLoadState()`),
  or a non-SPA page you want settled before reading something from the document.

Rule of thumb: `domcontentloaded` or `load` occasionally; `networkidle` almost never;
web-first assertions most of the time.

#### Listeners: `page.on`, `page.once`, `page.off` in depth

A listener is a callback the browser calls **every time** an event fires, in the
background, while your test keeps running.

| Method                        | Behaviour                                                                                                                    |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `page.on(event, handler)`   | Stays registered; runs on every matching event                                                                               |
| `page.once(event, handler)` | Runs on the first event, then removes itself                                                                                 |
| `page.off(event, handler)`  | Removes a listener. Needs the **same function reference** you registered, so an inline arrow function can't be removed |

```typescript
const errors: string[] = [];
const onConsole = (msg: ConsoleMessage) => {
  if (msg.type() === 'error') errors.push(msg.text());
};
page.on('console', onConsole);

await page.goto('/dashboard');
// ... test steps ...

page.off('console', onConsole);          // stop listening
expect(errors).toEqual([]);              // assert in the test body
```

**Does:** collects console error messages into an array, stops listening with `off`, then asserts the array is empty in the test body. **You see:** if the page logged an error, `expect(errors).toEqual([])` fails and prints the collected messages. The `console` event fires when the page logs to the console, and `pageerror` fires on an uncaught exception in the page [docs: api/class-page, events].

Commonly used events:

| Event                      | Fires when                               | Typical use                      |
| -------------------------- | ---------------------------------------- | -------------------------------- |
| `console`                | Page logs to the console                 | Collect JS errors, debug         |
| `pageerror`              | Uncaught exception in the page           | Fail the test on real JS crashes |
| `request` / `response` | Any request is sent / response received  | Log or inspect traffic           |
| `requestfailed`          | A request fails (network error, blocked) | Spot failing calls               |
| `dialog`                 | alert/confirm/prompt opens               | Accept/dismiss                   |
| `popup`                  | The page opens a new tab/window          | Handle new page                  |
| `download`               | A download starts                        | Capture the file                 |
| `framenavigated`         | A frame navigates                        | Track navigation                 |
| `close` / `crash`      | The page closes or crashes               | Diagnose unexpected teardown     |

Also exists on the context: `context.on('page', ...)` catches **any** new page in that
browser context.

**`on` vs `waitForEvent`:**

- `waitForEvent` / `waitForResponse` give you a promise to `await` and assert on. Use them
  when your test **needs** that one event.
- `on` is for **ongoing observation or side effects**, such as collecting errors or
  logging. Don't use `on` as a way to wait; there is nothing to await.

**Pitfalls to remember:**

- **Dialog handlers must act.** If you register a `dialog` listener, you must call
  `accept()` or `dismiss()`, or the page hangs. With no listener, Playwright dismisses
  dialogs automatically.
- **Register before the action** that triggers the event, or you miss it.
- **Listeners belong to one page object.** A popup is a different page and needs its own
  listener, or use `context.on('page')`. Listeners are gone when the page closes.
- **Don't assert inside an async handler.** An error thrown there is not awaited by your
  test. Collect the data into an array, then assert in the test body (as above).
- **Don't let listeners pile up.** `on` inside a loop or a repeated step registers
  duplicates on the same page. Use `once` for one-time handling, or `off` when done.
- Put always-on diagnostics (console errors, page errors) in a fixture so every test gets
  them without repeating the setup.

### When to use it, when not, trade-offs

**Use:** `toHaveURL` or a visible-element assertion for navigation; pre-created `waitForEvent` / `waitForResponse` for popups, downloads and API side effects; `page.on` for diagnostics in a fixture; `page.once` for one-time events.

**Do not:** sleep after navigation, use `networkidle` by default, assert inside an async listener, or leave listeners piling up.

**Trade-off:** choosing the signal. `networkidle` can be slow or never settle in apps with background polling; a specific URL, element or response is more reliable.

### Worked examples and exact surface to remember

```typescript
await page.goto('/dashboard');
await expect(page).toHaveURL(/dashboard/);
await page.waitForLoadState('domcontentloaded');
```

**Does:** opens a page, asserts the URL, and waits for the document to be parsed. **You see:** a pass, or a failed URL assertion after the 5 s assertion timeout; `goto` itself already waits for `load` by default [docs: api/class-page, navigation `waitUntil`].

```typescript
const responsePromise = page.waitForResponse(resp =>
  resp.url().includes('/api/search') && resp.status() === 200
);
await page.getByRole('button', { name: 'Search' }).click();
const response = await responsePromise;
```

**Does:** registers the wait for the matching API response before clicking Search. **You see:** the `Response` once the matching call completes, so you can read its status or body [docs: network].

```typescript
page.on('console', msg => console.log(msg.text()));
page.once('dialog', dialog => dialog.accept());
```

**Does:** logs console messages and accepts the next dialog. **You see:** console text in the terminal; the dialog is accepted once.

### Broken -> fixed

**Trap: `networkidle` as the signal that the page is ready.**

```typescript
await page.goto('/dashboard');
await page.waitForLoadState('networkidle');
```

**Does:** waits until there is no network traffic for 500 ms. **You see:** a slow test, or a timeout when the app polls or streams in the background. The official docs mark `networkidle` DISCOURAGED and tell you to rely on web assertions instead.

**Fixed:** wait for the thing you actually need.

```typescript
await page.goto('/dashboard');
await expect(page).toHaveURL(/dashboard/);
await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
```

**Does:** asserts the URL and the visible content. **You see:** it returns as soon as the page is usable. (A second trap, a `waitForEvent` started after the click, can miss an event that fires instantly.)

### Commands to run

```bash
npx playwright test --trace on              # trace shows each navigation and request
npx playwright test --headed -g "popup"
npx playwright codegen https://demo.playwright.dev/todomvc
```

**Does:** inspect navigation and events. **You see:** in the Trace Viewer's Network tab every request/response in order, which settles "did the call fire before I started waiting?".

### Manual angle

Manual testers wait for meaningful outcomes: new page loaded, export downloaded, popup
opened, API-backed result shown. Automation should wait for those same observable
signals.

### Automation angle

Use pre-wait for events that may happen immediately.

```typescript
const popupPromise = page.waitForEvent('popup');
await page.getByRole('link', { name: 'Open report' }).click();
const popup = await popupPromise;
```

**Does:** waits for the popup before the click, then returns the new page. **You see:** a second `Page` for the new tab [docs: pages#handling-popups].

When the new tab can be created anywhere inside the same browser context:

```typescript
const pagePromise = context.waitForEvent('page');
await page.getByText('open new tab').click();
const newPage = await pagePromise;
await newPage.waitForLoadState();
```

**Does:** waits for any new page in the context, then waits for its load. **You see:** the new `Page`; works even when you do not know which page opened it.

Trade-off: do not overuse `networkidle`. Modern apps may keep long polling or background
requests open.

### Quick revision points

- Wait for signal, not time.
- Event wait before action.
- `on` = ongoing, `once` = one-time, `off` needs the same function reference.
- A `dialog` listener must accept/dismiss; assert outside handlers, not inside.
- URL/content/response are better signals than sleep.
- `popup` is page-specific; `context.waitForEvent('page')` catches any new page in the
  context.
- Use `page.once` for one-time events.
- Be careful with `networkidle`.

### Try it (10 minutes)

1. On https://demo.playwright.dev/todomvc register `page.on('request', r => urls.push(r.url()))` before `goto`, then print `urls.length`. **You see:** the requests the page sent, starting with the page itself; the `request` event is emitted when a page issues a request [docs: api/class-page#page-event-request].
2. Register the same listener *after* `goto`. **You see:** the early requests should be missing, because a listener only sees events after it is registered. That is why you register before the action.
3. Replace a sleep after `goto` with `await expect(page).toHaveURL(...)`.
4. Use the self-contained popup test from the Complex UI note and add `page.on('popup', ...)` to log it.

## Project example

**How I would set this up (standard practice):** for export and search flows, start the event/response wait before clicking because the event can fire immediately, then assert the URL, response, popup or downloaded file instead of sleeping.

TODO(practice-project): replace with the real practice project.
TODO(verify): which export/search flows BASES_PLAYWRIGHT actually covers.

## Answer (say this)

> Navigation and events are where tests flake when the wait is wrong. For navigation I assert the URL or a visible element rather than sleeping, because goto already waits for load and single-page apps do not fire load on route change. For popups, downloads and API calls I create the promise before the action, perform it, then await the result, since an event started after the click can be missed. I use page.on for ongoing observation like console errors and page.once for one-time dialogs. I avoid networkidle, because background polling can stop it ever settling, and I prefer a specific URL, element or response as the signal.


## Common interview Q&A

### Q: Why create event promise before click?

Because the event may fire immediately. If the wait starts after the click, the test can
miss it.

### Q: When use `waitForResponse`?

When the UI action depends on a specific API response and you need to verify it happened
or inspect status/body.

### Q: What are the `waitForLoadState` states and when do you use it?

`load` (default), `domcontentloaded`, `networkidle` (no network for 500 ms, discouraged).
`goto` already waits for `load`, and SPAs don't fire it on route change, so I mostly use
web-first assertions. I use it for a new popup/tab, and only occasionally otherwise.

### Q: Is `waitForLoadState('networkidle')` always good?

No. Apps with background polling may never become idle or may make it slow. Prefer
specific state.

### Q: `page.on` vs `page.once` vs `page.waitForEvent`?

`on` stays registered and runs every time, for ongoing observation like collecting console
errors. `once` runs one time and removes itself, which suits dialogs. `waitForEvent` gives
a promise I await and assert on when the test needs that event. To remove a listener with
`off`, I need the original function reference.

### Q: What happens if you register a `dialog` listener and don't handle it?

The page hangs, because the dialog stays open. Once you add a listener you must call
`accept()` or `dismiss()`. With no listener, Playwright dismisses dialogs by itself.

### Q: How handle popup?

Start `page.waitForEvent('popup')`, click, then await the popup page and assert it.

### Q: `page.waitForEvent('popup')` vs `context.waitForEvent('page')`?

Use popup when the new page is opened by the current page. Use context page event when
you need to catch any new page created in that browser context.

## Weak areas to watch

- Starting event wait after the action.
- Using `waitForTimeout` after navigation.
- Using `networkidle` everywhere.
- Asserting URL with string when regex is more stable.
- Not checking response status/body after API-driven UI action.
- Leaving event listeners active longer than needed.

## Key takeaway

> **Wait for the real signal (URL, element, response, event) and start the event wait before the action; use `on` to observe, `once` for one-offs.**
