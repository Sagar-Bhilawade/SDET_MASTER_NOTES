# APIRequestContext: Built-in API Testing

## What it is

APIRequestContext is Playwright's built-in HTTP client. It sends API requests (GET, POST, PUT, PATCH, DELETE) straight from a test, with no separate library such as Axios, Supertest or RestAssured. In `@playwright/test` it arrives as the `request` fixture. [docs: api-testing]

It solves two problems: testing an API without a browser, and preparing or cleaning data through the API so UI tests stay short. It sits between the UI layer and the backend, and fits in the test lifecycle as setup/teardown, as pure API tests, and as backend checks after a UI action.

## Why it matters

The interviewer is checking three things: do you know Playwright can test APIs at all, do you understand the two request modes (isolated versus browser-sharing), and do you use API calls strategically instead of driving everything through the browser.

- **Weak answer:** "Playwright is for UI. For API I would use Postman or RestAssured."
- **Strong SDET answer adds:** the isolated `request` versus `page.request` difference and the 401 it explains, central `baseURL` and headers in config, API calls for data setup and cleanup, backend checks after UI writes, and an honest comparison with RestAssured (a tool on the resume, CIP_LEGACY_AUTOMATION).

## Topic breakdown

### How it works, in plain words

Every APIRequestContext is an HTTP client with its own cookie storage, base URL and default headers. The `request` fixture creates a fresh one per test, using the `use` options from `playwright.config.ts` (`baseURL`, `extraHTTPHeaders`, proxy). It knows nothing about any browser. `page.request` (and `context.request`) is different: it is attached to the browser context, so it sends the browser's cookies in the `Cookie` header and writes any `Set-Cookie` from a response back into the browser. [docs: api-testing] So the same URL can answer 200 through `page.request` and 401 through `request`, only because one carries the logged-in session and the other does not. Responses are objects you inspect (`status()`, `ok()`, `json()`, `headers()`); by default Playwright does not throw for 4xx or 5xx.

### Main subtopics, terms and exact wording

#### The two request modes

| | `request` fixture | `page.request` / `context.request` |
|---|---|---|
| Cookies | Own isolated storage | Shares the browser context's cookies, both ways |
| Auth state | None unless you set a header or cookie | Inherits the browser session |
| Created by | Test runner, per test, from config `use` | The page / context |
| Use for | Pure API tests, data setup and cleanup | Calls as the logged-in user, backend check after a UI action |
| Common mistake | Expecting it to be logged in | Forgetting it also changes browser cookies |

TODO(verify): whether the `request` fixture also picks up `storageState` from config `use`. The docs page read for this note names `baseURL`, `extraHTTPHeaders` and proxy only. Do not claim it in an interview until you have tried it.

#### Request methods and options

| Item | Detail |
|---|---|
| Methods | `get`, `post`, `put`, `patch`, `delete`, `head`, `fetch` (any method) [docs: class-apirequestcontext] |
| `data` | Object is sent as JSON; string or Buffer sent as-is |
| `form` | `application/x-www-form-urlencoded` |
| `multipart` | `multipart/form-data` (file uploads) |
| `params` | Query string |
| `headers` | Extra headers for this request |
| `timeout` | Milliseconds, default 30000; `0` disables |
| `failOnStatusCode` | Unset by default (any status is returned); `true` throws on non-2xx/3xx |
| `maxRedirects` | Default 20; `0` stops following redirects |
| `maxRetries` | Default 0; retries only `ECONNRESET` network errors |
| `ignoreHTTPSErrors` | Default false |

#### Response object (APIResponse)

| Member | Meaning |
|---|---|
| `status()` / `statusText()` | Numeric code and text |
| `ok()` | True for 200-299 |
| `json()` / `text()` / `body()` | Parsed body, string, bytes |
| `headers()` | Lower-cased header object |
| `url()` | Final URL after redirects |

#### Creating a context yourself

| Way | When |
|---|---|
| `request` fixture | Default for tests |
| `playwright.request.newContext({...})` | A different base URL, different auth, or setup in `beforeAll` |
| `request.newContext()` (import from `@playwright/test`) | Standalone script |
| Always `await ctx.dispose()` | Contexts you create yourself must be released |

### When to use it, when not, trade-offs

**Use:** data setup and cleanup, pure API tests (validation, permissions, calculations, no UI dependency), backend verification after a UI action.

**Do not:** use it to prove that a screen renders or an interaction works (that needs a browser), and do not use it as a load-testing tool (use JMeter or similar; see the non-functional note).

**Trade-offs:**
- One framework, one report, one fixture set, and UI plus API in one test, versus a less fluent API than RestAssured's given/when/then syntax.
- For an API-only suite in a Java shop, RestAssured can still be the natural choice.
- API-created data is fast but can bypass UI validation, so keep a few UI tests that create data through the screen.

### Worked examples and exact surface to remember

**1. Minimal API test with the fixture.**

```typescript
import { test, expect } from '@playwright/test';

test('API returns a user', async ({ request }) => {
  const response = await request.get('/api/users/1');
  expect(response.ok()).toBeTruthy();
  expect(response.status()).toBe(200);
});
```

**Does:** sends a GET to `baseURL` + `/api/users/1` with no browser and checks the status [docs: api-testing]. **You see:** a pass, or a failure showing `Expected: 200 / Received: <actual code>`.

**2. Central base URL and headers.**

```typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  use: {
    baseURL: process.env.API_URL,
    extraHTTPHeaders: { Accept: 'application/json' },
  },
});
```

**Does:** every `request` call uses this base URL and header, so tests contain only paths [docs: api-testing]. **You see:** requests in the trace going to the full URL. Note: `baseURL` here also applies to `page.goto`, so a UI app and an API on different hosts need an explicit context (example 3).

**3. A separate context with its own auth.**

```typescript
import { test, expect } from '@playwright/test';
import type { APIRequestContext } from '@playwright/test';

let api: APIRequestContext;

test.beforeAll(async ({ playwright }) => {
  api = await playwright.request.newContext({
    baseURL: process.env.API_URL,
    extraHTTPHeaders: { Authorization: `Bearer ${process.env.API_TOKEN}` },
  });
});

test.afterAll(async () => {
  await api.dispose();
});

test('reads the profile', async () => {
  const response = await api.get('/api/me');
  expect(response.ok()).toBeTruthy();
});
```

**Does:** builds one context for the file with a bearer header read from an environment variable, and disposes it at the end [docs: api-testing]. **You see:** a pass if the token is valid; a 401 failure if `API_TOKEN` is missing or expired.

**4. Data setup through the API, then straight to the screen.**

```typescript
test('opens a project created by API', async ({ page, request }) => {
  const created = await request.post('/api/projects', {
    data: { name: `project-${Date.now()}` },
  });
  expect(created.ok()).toBeTruthy();
  const project = await created.json();

  await page.goto(`/projects/${project.id}`);
  await expect(page.getByRole('heading', { name: project.name })).toBeVisible();

  await request.delete(`/api/projects/${project.id}`);
});
```

**Does:** creates the record by API, reads its id from the parsed body (not from the response object), opens the page, then removes the record. **You see:** the heading with the project name; a failed create fails at the first `expect`, pointing at setup, not at the UI. (This example assumes the `request` call is authorised; see the auth note.)

**5. Backend check after a UI action.**

```typescript
await page.getByRole('button', { name: 'Save' }).click();
const response = await page.request.get(`/api/projects/${id}`);
expect((await response.json()).name).toBe('Updated name');
```

**Does:** after the click, asks the backend as the same logged-in user whether the value was saved [docs: api-testing]. **You see:** a failure if the UI showed success but the write did not persist.

**6. File upload.**

```typescript
await request.post('/api/upload', {
  multipart: {
    file: { name: 'data.csv', mimeType: 'text/csv', buffer: Buffer.from('a,b,c') },
  },
});
```

**Does:** sends a `multipart/form-data` upload with an in-memory file [docs: class-apirequestcontext]. **You see:** the upload response status; assert it explicitly.

### Broken -> fixed

**Trap: using the isolated `request` and expecting to be logged in.**

```typescript
test('shows my profile', async ({ page, request }) => {
  await page.goto('/login');
  // ... log in through the UI ...
  const response = await request.get('/api/me');  // isolated: no cookies
  expect(response.status()).toBe(200);
});
```

**Does:** logs in through the browser, then calls the API with a context that has no cookies. **You see:** `Expected: 200 / Received: 401`, which looks like an auth bug but is not.

**Fixed:** use `page.request.get('/api/me')` so the browser session cookies travel with the call, or give the isolated context a token header.

**Second trap (old note error): `project.id` on the response object.** `request.post` returns an APIResponse, not the JSON. Call `await response.json()` first, as in example 4.

### Commands to run

```bash
npx playwright test api/                       # run only the API specs in a folder
npx playwright test --grep @api                # run tests tagged @api
npx playwright test --trace on                 # record a trace (API calls show in it)
npx playwright show-report                     # open the HTML report
npx playwright show-trace test-results/<name>/trace.zip   # open one trace
```

**Does:** run API tests alone, trace them and read the result [docs: test-cli]. **You see:** the pass/fail list in the console; the trace's network section lists each request and response. TODO(verify): confirm in a real run that API-only tests (no page) show up in the trace viewer with their requests.

### Manual angle

Manually this is Postman or curl work: send a request, read the status and body. The same checks (status, body, headers, error cases) are what you automate here, with the added step of reusing the logged-in browser session through `page.request`.

### Automation angle

Automate API tests for logic with no UI dependency; use the API to create and delete data around UI tests; keep UI tests for rendering and critical journeys. Best level: API for rules and permissions, API for data, UI for what only a browser can show.

### Checklist

- Know both request modes and when each applies.
- `baseURL` and shared headers set once in config, or an explicit context for a different host.
- Token read from environment, never typed into the test.
- API used for setup and cleanup, not only validation.
- Backend state checked after UI writes.
- Own contexts disposed.
- `await response.json()` before reading fields.

### Quick revision points

- Built in; no extra HTTP library.
- `request` is isolated; `page.request` shares browser cookies.
- A 401 from `request` often means "never logged in".
- `failOnStatusCode` is unset by default; 4xx and 5xx do not throw.
- `data` object means JSON; `multipart` means upload.
- Dispose contexts you create.

### Try it (10 minutes)

1. Pick a public demo REST API (for example a JSON placeholder service). Write one test with `request.get` and assert status and one field.
2. Put the base URL in `playwright.config.ts` and change the test to use only the path.
3. Add a `request.post` creating a record and read its id with `await response.json()`.
4. Run `npx playwright test --trace on` and open the trace.

**You see:** green tests, requests in the trace, and a failure message if you change the expected status.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps. Legacy track (CIP_LEGACY_AUTOMATION, Nov 2022 - Dec 2024): hybrid framework for legacy UI/API validation with Selenium Java, RestAssured, TestNG, Maven and Jenkins execution.

**How I would set this up (standard practice):** a config with `baseURL` and a token-aware API fixture, a small helper that creates and deletes the main records through the API, UI tests that call the helper in setup and cleanup, and a handful of pure API tests for rules and permissions.

TODO(verify): the resume states API-assisted setup/cleanup but not which endpoints, how many API tests. Removed from the old note: "that's one of the reasons we chose it", "a UI test costs about fifty times an API test", "~200ms versus ~10s", "fifteen seconds becomes under one". Say only what the resume says.
TODO(practice-project): replace the standard-practice example with the real practice project.

## Answer (say this)

> Playwright has a built-in HTTP client, the APIRequestContext, so one framework covers UI and API tests. The distinction is the isolated request fixture, which has its own cookies, versus page.request, which shares cookies with the browser context. I use the isolated one for pure API tests and for creating and cleaning test data, and page.request when a call must run as the logged-in user. A 401 from the isolated fixture means it was never logged in, not that auth is broken. In my Playwright framework, API-assisted data setup and cleanup keep UI tests short. Coming from RestAssured, the gain is one framework, one report and one set of fixtures.

## Common interview Q&A

### Q1: Can Playwright test APIs?

Yes. The built-in request context needs no separate HTTP client, so UI and API share one framework, one report and one set of fixtures.

### Q2: What is the difference between `request` and `page.request`?

Isolation. `request` has its own cookie storage and no browser session. `page.request` shares cookies with the browser context and updates them from `Set-Cookie`. I use the isolated one for pure API tests and setup, and `page.request` for calls as the logged-in user.

### Q3: A call returns 401 in a test but works in the browser. Why?

Most likely the isolated `request` fixture was used without a token or cookie. Switch to `page.request`, or add the Authorization header to the context.

### Q4: How does it compare with RestAssured?

RestAssured's given/when/then reads nicely and suits an API-only Java suite. Playwright's context is less fluent but lives in the same project as the UI tests, so fixtures, report and CI job are shared. I have used RestAssured on the legacy stack; I pick by where the team already is.

### Q5: Why not test everything through the UI?

UI tests are slower and more fragile. Rules, permissions and calculations need no browser, so they belong at API level; the UI keeps rendering and critical journeys.

### Q6: Does `request.get` throw on a 404?

No, not by default; `failOnStatusCode` is unset, so you get the response and assert on it. Set it to `true` only when you want a throw.

### Q7: How do you set a base URL and headers?

In `use` in the config (`baseURL`, `extraHTTPHeaders`), or in `playwright.request.newContext` when you need different auth or a different host.

## Weak areas to watch

- Saying Playwright needs a separate HTTP library.
- Mixing up the two request modes; this is the depth question.
- Reading `.id` from the response object instead of `await response.json()`.
- Forgetting to dispose a context you created.
- Quoting speed-up numbers or "we chose it because" stories the resume does not state.
- Dismissing RestAssured; you have used it, so be balanced.

## Key takeaway

> **The built-in request context gives one framework for UI and API; the isolated `request` knows no browser session, `page.request` shares it, and the best use in a UI suite is fast, reliable data setup.**
