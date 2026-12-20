# Network Mocking

## What it is

Network mocking is intercepting the requests a page makes and answering them yourself, changing them, or blocking them,
instead of letting them reach the real server. In Playwright you do it with `page.route()` (or `context.route()`), and
the route handler calls `route.fulfill()`, `route.abort()`, `route.continue()`, `route.fallback()` or `route.fetch()`.

It solves tests that depend on slow, flaky or hard-to-trigger responses: a third-party outage, an error code, an empty
list, a slow endpoint. It sits at the browser boundary of a UI test.

## Why it matters

Interviewers ask this to see whether you can test states the real backend rarely gives you, and whether you know where
mocking stops being useful.

- **Weak answer:** "I mock APIs to make tests faster."
- **Strong SDET answer adds:** the methods (`fulfill`, `abort`, `continue`, `fallback`, `fetch`), when to mock and when to hit the real service, that route mocking only affects requests made by the browser (not server-to-server calls), the risk of mocks drifting from the real contract, and HAR replay.

## Topic breakdown

### How it works, in plain words

The browser makes requests while the page runs. `page.route(urlPattern, handler)` tells Playwright to pause any matching
request and call your handler instead. Inside the handler you decide: answer with fake data (`fulfill`), fail the request
(`abort`), let it through unchanged (`continue`), pass it to the next matching handler (`fallback`), or fetch the real
response, change it, and return it (`fetch` then `fulfill`). Routes must be registered **before** the request happens, so
you set them before `page.goto` or before the action that triggers the call. Because the interception happens in the
browser, only requests the browser sends are affected; a backend calling another service is not.

### Main subtopics, terms and exact wording

#### Route methods

| Method | What it does | Use for |
|---|---|---|
| `route.fulfill({ ... })` | Returns a response you define | Stub data, error codes, empty states |
| `route.abort(code?)` | Fails the request (for example `'failed'`) | Network-error handling |
| `route.continue({ ... })` | Sends the request on, optionally changed | Logging, adding a header |
| `route.fallback()` | Hands the request to the next matching route | Layering mocks |
| `route.fetch()` | Makes the real request and gives you the response | Modify a real response |

#### Scope and cleanup

| Tool | Scope |
|---|---|
| `page.route` | One page |
| `context.route` | Every page in the context |
| `page.unroute` / `context.unroute` | Remove a route |
| `page.routeFromHAR` | Serve responses recorded in a HAR file |
| `page.waitForResponse` | Wait for a real response and inspect it (no mocking) |

#### What to mock and what not

| Mock | Do not mock |
|---|---|
| Third-party services you do not control | Your own backend in an end-to-end test |
| Rare states: 500, 404, empty list, timeout | The response you are trying to verify |
| Slow or costly endpoints | Everything (the test becomes a stub of itself) |

### When to use it, when not, trade-offs

**Use:** to reach states the real system rarely produces, to isolate the UI from a flaky dependency, to keep a test deterministic.

**Do not:** replace the real backend in an end-to-end test, because then nothing proves the system works together. Do not expect it to stub calls your server makes to another service.

**Trade-offs:**
- Mocks can drift: when the real API changes, the mock keeps passing. Keep a few real end-to-end tests, and consider contract checks.
- Faster and more stable, but less realistic.
- A HAR file freezes data; it must be re-recorded when the API changes.

### Worked examples and exact surface to remember

**1. Fulfil a request with fake data.**

```typescript
import { test, expect } from '@playwright/test';

test('shows a mocked profile', async ({ page }) => {
  await page.route('**/api/profile', route =>
    route.fulfill({ json: { name: 'Alex Rivera', email: 'alex@example.com' } }),
  );
  await page.goto('/profile');
  await expect(page.getByText('Alex Rivera')).toBeVisible();
});
```

**Does:** answers `GET /api/profile` with the given JSON instead of the real server [docs: mock]. **You see:** the page shows "Alex Rivera" even if the real API is down. The route is registered before `goto`.

**2. Simulate an error state.**

```typescript
await page.route('**/api/orders', route =>
  route.fulfill({ status: 500, json: { message: 'Server error' } }),
);
await page.goto('/orders');
await expect(page.getByRole('alert')).toHaveText(/something went wrong/i);
```

**Does:** forces a 500 so you can check the UI's error handling [docs: mock]. **You see:** the error banner, a state that is hard to produce with the real backend.

**3. Abort a request.**

```typescript
await page.route('**/analytics/**', route => route.abort());
```

**Does:** blocks matching requests, such as analytics calls, so they do not slow or disturb the test. **You see:** the page loads without those calls, and none reach the network.

**4. Change a real response.**

```typescript
await page.route('**/api/items', async route => {
  const response = await route.fetch();
  const body = await response.json();
  body.push({ id: 999, name: 'Extra item' });
  await route.fulfill({ response, json: body });
});
```

**Does:** calls the real API, adds one item, and returns the changed result [docs: mock]. **You see:** the real list plus "Extra item" in the page.

**5. Replay recorded traffic.**

```typescript
await page.routeFromHAR('tests/data/api.har', { url: '**/api/**', update: false });
```

**Does:** serves matching requests from a recorded HAR file [docs: mock]. **You see:** the page loads with the recorded responses and no live API calls. Use `update: true` once to record the file.

### Broken -> fixed

**Trap 1: registering the route after the request.**

```typescript
await page.goto('/profile');                 // the request already left
await page.route('**/api/profile', route => route.fulfill({ json: {} })); // too late
```

**Does:** the real request has already been made. **You see:** the real data on the page, as if the mock were ignored.

**Fixed:** call `page.route` before `goto` or before the action that sends the request.

**Trap 2: "mocking the external payment API" with `page.route` when the backend calls it.** A browser route cannot affect a call that your server sends to the payment provider. For that, use a test double in the environment, a sandbox account, or mock at the server side. Use `page.route` only for requests the browser makes.

### Commands to run

```bash
npx playwright test tests/orders.spec.ts            # run a spec that uses route mocks
npx playwright test --debug                         # step through and see which routes fire
npx playwright test --trace on                      # trace shows each request and whether it was mocked
npx playwright show-trace test-results/<run>/trace.zip   # open the trace and inspect the Network tab
```

**Does:** run mocked tests and inspect the network afterwards [docs: trace-viewer]. **You see:** in the trace's Network tab, which requests were fulfilled by a route and which went out for real.

### Manual angle

A manual tester forces odd states with browser developer tools (offline mode, throttling) or special test data. Route mocking
is the repeatable form of the same idea: make the server answer in a specific way, every time.

### Automation angle

Mock to test UI behaviour for states that are hard to reach (errors, empty lists, slow responses), and to isolate third-party
calls made from the browser. Keep real end-to-end tests for the main flows. Best level: API correctness is tested at the API
level, not by mocking in a UI test.

### Checklist

- Register routes before the action.
- Mock third-party or rare states, not your own backend.
- Clean up with `unroute`, or rely on the per-test page.
- Keep a few real end-to-end tests.
- Remember browser routes do not affect server-to-server calls.
- Re-record HAR files when the API changes.

### Quick revision points

- `fulfill`, `abort`, `continue`, `fallback`, `fetch`.
- Routes first, then `goto` or the action.
- Browser-only: server-to-server calls are not intercepted.
- Mocks drift; keep real tests too.
- `routeFromHAR` replays recorded traffic.
- Use `page.waitForResponse` when you only need to observe a real call.

### Try it (10 minutes)

1. Pick any demo site that loads a list from an API (see the Network tab to find the URL).
2. Write a test that routes that URL with `route.fulfill({ json: [] })` and assert the empty-state message.
3. Change it to status 500 and assert the error message.
4. Move the `page.route` after `page.goto` and see the mock stop working.

**You see:** an empty state, an error state, and a mock that is ignored when registered too late.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): a Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps.

**How I would set this up (standard practice):** mock only third-party browser requests and rare error states, keep the main flows against the real backend, and put reusable mocks in a fixture.

TODO(verify): whether BASES_PLAYWRIGHT uses network mocking at all. The resume mentions API-assisted setup and cleanup, which is real API use, not mocking. The old note said "at NielsenIQ we mock Stripe and analytics" and "tests run 10x faster"; neither is on the resume, so they were removed. It also described a browser route mocking a server-to-server payment call, which cannot work.
TODO(practice-project): replace the standard-practice example with the real practice project.

## Answer (say this)

> Network mocking means intercepting browser requests with `page.route` and fulfilling, aborting, continuing or modifying them. I use it to reach states the real backend rarely gives me, like a 500, an empty list or a timeout, and to cut out flaky third-party calls the browser makes. I register routes before the action, and I do not mock my own backend in end-to-end tests, because then nothing proves the system works together. Browser routes cannot touch server-to-server calls. In my Playwright framework I rely on real API-assisted setup. The trade-off is that mocks can drift from the real API, so I keep a few real tests.

## Common interview Q&A

### Q: What can a route handler do?

Fulfil with your own response, abort, continue (optionally changed), fall back to the next route, or fetch the real
response and modify it.

### Q: Should you mock your own backend?

Not in an end-to-end test. Mock third-party calls or rare error states; keep the main flows against the real backend.

### Q: Why did my mock not apply?

Usually it was registered after the request, or the URL pattern did not match, or the request came from the server and not the browser.

### Q: How do you test an error state?

Fulfil the request with a 500 or 404 and assert what the UI shows.

### Q: What is a HAR file used for?

Recording real traffic once and replaying it with `routeFromHAR`, for stable, offline-friendly tests. It needs re-recording
when the API changes.

### Q: How do you avoid mocks hiding real problems?

Keep real end-to-end tests for the main flows, and test the API itself at API level, with contract checks where
possible.

### Q: Difference between `continue` and `fallback`?

`continue` sends the request to the network. `fallback` passes it to the next matching route first.

## Weak areas to watch

- Mocking your own backend in an end-to-end test.
- Registering the route after `goto`.
- Believing browser routes can mock server-to-server calls.
- Mocks that drift from the real API.
- Quoting speed-ups ("10x faster") you cannot show.
- Mocking everything until the test proves nothing.

## Key takeaway

> **Route mocking controls what the browser sees: use it for third-party calls and rare states, register routes first, and keep real end-to-end tests so mocks do not hide problems.**
