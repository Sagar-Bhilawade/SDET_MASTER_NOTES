# API Auth Token Management

## What it is

API auth token management is how a test framework gets, stores, reuses, refreshes and protects the credentials used for API requests. The common pattern: log in once through an auth endpoint, keep the token in memory for the run, attach it as `Authorization: Bearer <token>`, refresh it when it expires, and keep real credentials in environment variables or CI secrets, never in code.

It solves slow, noisy tests (login per test) and leaked secrets. It sits in the fixture and setup layer, below every API call.

## Why it matters

The interviewer is checking whether you separate UI authentication from API authentication, and whether you handle expiry and secrets properly.

- **Weak answer:** "I log in at the start of every test" or "I paste the token in the header."
- **Strong SDET answer adds:** storage state for browser sessions versus a bearer-token header for API calls, `page.request` as the bridge, a worker-scoped fixture to log in once, expiry handling with a margin, secrets from the environment, and separate explicit auth tests (because reuse means most tests never test login).

## Topic breakdown

### How it works, in plain words

There are two ways a server recognises a caller. A **browser session** uses cookies (and sometimes localStorage); Playwright saves these with **storage state** so a new browser context starts logged in. An **API** usually reads a token in the `Authorization` header, which a client must send on each call. In Playwright an APIRequestContext can carry default headers (`extraHTTPHeaders`), so you log in once, create a context with the bearer token, and every call through it is authenticated. A fixture owns this: it logs in, builds the context, hands it to tests, and disposes it. If the token can expire during the run, you either track its expiry (with a margin) or refresh when a 401 clearly means expiry. [docs: auth, api-testing]

### Main subtopics, terms and exact wording

#### UI auth versus API auth

| | Browser session | API token |
|---|---|---|
| Carrier | Cookies / localStorage | `Authorization` header |
| Playwright tool | `storageState` | `extraHTTPHeaders` on a request context |
| Bridge | `page.request` shares the browser cookies | A context built with the token |
| Typical lifetime | Session | Token expiry (short) |

Storage state is not limited to the UI: a cookie-based API can also be reached with `playwright.request.newContext({ storageState })`, and an API login can save state for a browser (`requestContext.storageState({ path })`). [docs: api-testing, auth] Bearer-token APIs simply use the header.

#### Scopes of a fixture

| Scope | Logs in | Use |
|---|---|---|
| `test` (default) | Once per test | Isolation, but slow and noisy on the auth endpoint |
| `worker` | Once per worker process | Reuse a token across the tests in that worker |

#### Where credentials live

| Place | OK? |
|---|---|
| Environment variables / CI secret store | Yes |
| `.env` file listed in `.gitignore` | Yes, for local runs |
| In the test or config file, committed | Never |
| Printed in logs, traces, reports | Avoid; check what is recorded |

#### Auth cases to test explicitly

| Case | Expect |
|---|---|
| No token | 401 |
| Invalid token | 401 |
| Expired token | 401 |
| Valid token, wrong role | 403 |
| Valid token, another user's data | 403 or 404, per API design |

### When to use it, when not, trade-offs

**Use:** a worker-scoped token fixture for pure API tests and for API setup calls; `page.request` for calls as the logged-in browser user.

**Do not:** cache a token forever, share one token that gets rotated mid-run, or let tests depend on each other's tokens.

**Trade-offs:**
- One token per worker is fast, but if tests change the user's state (password, role) they can affect other tests on that worker; use a separate account for those.
- Refresh-on-401 is simple but can hide real permission errors; distinguish expiry from wrong credentials or role.
- Reuse means most tests never test login, so keep dedicated auth tests.
- Tokens can end up in traces and reports; check what you record before sharing artifacts.

### Worked examples and exact surface to remember

**1. A worker-scoped authenticated API context.**

```typescript
import { test as base, expect } from '@playwright/test';
import type { APIRequestContext } from '@playwright/test';

type WorkerFixtures = { authApi: APIRequestContext };

export const test = base.extend<{}, WorkerFixtures>({
  authApi: [async ({ playwright }, use) => {
    const login = await playwright.request.newContext({ baseURL: process.env.API_URL });
    const loginResponse = await login.post('/auth/login', {
      data: { username: process.env.API_USERNAME, password: process.env.API_PASSWORD },
    });
    expect(loginResponse.ok()).toBeTruthy();
    const { accessToken } = await loginResponse.json();

    const authApi = await playwright.request.newContext({
      baseURL: process.env.API_URL,
      extraHTTPHeaders: { Authorization: `Bearer ${accessToken}` },
    });

    await use(authApi);

    await authApi.dispose();
    await login.dispose();
  }, { scope: 'worker' }],
});
```

**Does:** logs in once per worker, builds a context that sends the bearer header on every call, and disposes both contexts at the end [docs: test-fixtures, api-testing]. **You see:** one login call per worker in the run, and a clear failure at the `expect` if the credentials are wrong. The response field name `accessToken` and the `/auth/login` path are examples; use your API's.

**2. Using the fixture.**

```typescript
test('gets current user', async ({ authApi }) => {
  const response = await authApi.get('/api/me');
  expect(response.status()).toBe(200);
});
```

**Does:** calls a protected endpoint with the reused token. **You see:** 200 with a valid token; 401 if it expired or is wrong.

**3. Track expiry with a margin.**

```typescript
const expiresAt = Date.now() + loginBody.expiresIn * 1000;   // if the API returns seconds
const shouldRefresh = Date.now() > expiresAt - 60_000;       // refresh 60 s early
```

**Does:** computes when the token ends and flags a refresh a minute early. **You see:** no output on its own; wire it to re-login before the next call. The field `expiresIn` and its unit depend on the API; check the response. Because a worker fixture is created once, a long run needs the refresh logic in a helper or a wrapper around the calls.

**4. Refresh once on a 401.**

```typescript
async function getWithRefresh(path: string) {
  let response = await api.get(path);
  if (response.status() === 401) {
    api = await loginAgain();      // your helper that builds a new context
    response = await api.get(path);
  }
  return response;
}
```

**Does:** retries one time with a fresh token after a 401. **You see:** a pass if expiry was the cause; a second 401 means credentials or permission, and it should fail visibly. Retry only once to avoid hiding a real problem.

**5. Explicit auth tests with no token.**

```typescript
test('refuses a missing token', async ({ playwright }) => {
  const anon = await playwright.request.newContext({ baseURL: process.env.API_URL });
  const response = await anon.get('/api/me');
  expect(response.status()).toBe(401);
  await anon.dispose();
});
```

**Does:** checks the endpoint refuses an unauthenticated call. **You see:** a pass on 401.

**6. Calls as the logged-in browser user.**

```typescript
test('loads orders as the page user', async ({ page }) => {
  await page.goto('/orders');            // session already present via storage state
  const response = await page.request.get('/api/orders');
  expect(response.ok()).toBeTruthy();
});
```

**Does:** uses `page.request`, which sends the browser's cookies [docs: api-testing]. **You see:** a 200 when the session is valid; this suits cookie-based sessions. If the app keeps a bearer token elsewhere (for example in localStorage), `page.request` does not add it by itself. TODO(verify): confirm this against the real app's auth type.

**7. Save API login state for the browser.**

```typescript
await requestContext.storageState({ path: 'state.json' });
// later: browser.newContext({ storageState: 'state.json' })
```

**Does:** saves cookies from an API login so a browser context can start logged in [docs: api-testing]. **You see:** a `state.json` file; keep it out of git, since it holds session cookies.

### Broken -> fixed

**Trap: log in inside every test, with credentials in the code.**

```typescript
test('gets user', async ({ request }) => {
  const login = await request.post('/auth/login', {
    data: { username: 'alex', password: 'hunter2' },   // committed secret
  });
  // ... then use the token
});
```

**Does:** hits the auth endpoint on every test and commits a password. **You see:** slow runs, possible rate-limiting on login, and a secret in version control history.

**Fixed:** a worker-scoped fixture (example 1) with credentials from `process.env`, supplied by CI secrets. Revoke any password that was ever committed.

**Second trap (old note error): a test-scoped fixture described as "reused".** The default fixture scope is per test, so the old example logged in for every test while claiming reuse. Add `{ scope: 'worker' }`, as in example 1. Also, the old import `request as playwrightRequest` is replaced here by the `playwright` fixture.

### Commands to run

```bash
npx playwright test api/                # run API specs (fixture logs in per worker)
npx playwright test --workers=1         # one login for the whole run
npx playwright test --trace on          # trace requests (check for secrets before sharing)
npx playwright show-report              # open the report
```

**Does:** run the authenticated API tests with one or more workers [docs: test-cli]. **You see:** the number of workers in the console (`Running N tests using M workers`); with a worker-scoped fixture, one login per worker. TODO(verify): confirm the one-login-per-worker behaviour by logging a counter in a real run.

For CI, secrets are set as pipeline variables or a secret store and passed as environment variables; the exact syntax depends on the CI tool (Azure DevOps, GitHub Actions, Jenkins are on the resume).

### Manual angle

In Postman, a login request stores the token in a variable and later requests send it as a Bearer header; the token expires and the tester logs in again. The automation is the same flow made repeatable, with credentials kept out of shared files.

### Automation angle

Automate login through a fixture, reuse the token per worker, handle expiry with a margin or a single refresh, and run a small dedicated set of auth tests (no, invalid, expired, wrong role). Best level: API for token and role checks; UI for the login screen itself.

### Checklist

- No tokens or passwords in code or git.
- Credentials from environment or a CI secret store.
- Login in a worker-scoped fixture, not per test.
- Token attached via `extraHTTPHeaders`.
- Expiry handled (margin or one refresh).
- 401 and 403 distinguished.
- Dedicated tests for missing, invalid, expired and wrong-role cases.
- Contexts disposed.
- Saved state files and traces kept out of git and shared artifacts.

### Quick revision points

- Storage state = browser session; bearer header = API auth.
- `page.request` bridges cookie sessions to API calls.
- Default fixture scope is per test; use `worker` to reuse.
- Never cache forever; track expiry or refresh once on 401.
- Token reuse means login itself needs its own tests.
- 401 not authenticated; 403 not allowed.

### Try it (10 minutes)

1. Use a practice API that issues a token (or a local mock). Write a worker-scoped fixture that logs in and builds a context with the header.
2. Run two spec files with `--workers=2` and add a `console.log` in the login step to count logins.
3. Break the password on purpose and read the failure at the login `expect`.
4. Add a no-token test that expects 401.

**You see:** one login per worker and a clear failure when the credentials are wrong.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps. The resume lists reusable fixtures and API-assisted setup/cleanup but does not describe the auth mechanism.

**How I would set this up (standard practice):** a worker-scoped `authApi` fixture reading credentials from environment variables, secrets stored in the CI pipeline's secret store, a helper for one refresh on 401, and a small auth-negative spec (no, invalid, expired token, wrong role).

TODO(verify): the resume does not state how the real framework authenticates API calls (token header, cookies, storage state) or how secrets are stored. Removed from the old note: "This came up in the FULL Creative interview" (not a resume fact). Do not describe the real project's auth until confirmed.
TODO(practice-project): replace the standard-practice example with the real practice project.

## Answer (say this)

> For API tests I do not hardcode tokens or log in for every test. A fixture logs in once per worker, builds a request context with the bearer token in the Authorization header, and disposes it afterwards, with credentials coming from environment variables or CI secrets. I handle expiry by tracking the expiry time with a margin, or by refreshing once on a 401 that clearly means expiry. For calls that must run as the logged-in browser user, I use page.request, which shares the page's cookies. Because reuse means most tests skip login, I keep separate tests for missing, expired, and wrong-role tokens.

## Common interview Q&A

### Q1: Where do you keep the API token?

In memory inside a fixture or request context for the run. Credentials come from environment variables or CI secrets, never from Git.

### Q2: How do you attach the token?

Through the `Authorization: Bearer <token>` header, set in `extraHTTPHeaders` on the request context.

### Q3: How do you know the token expired?

Best: track expiry from the login response with a safety margin. Otherwise a 401 on a valid request can trigger one refresh, but I must tell expiry apart from wrong credentials or permissions.

### Q4: Is storage state enough for API tests?

Not for bearer-token APIs; they need the header. Storage state carries cookies and localStorage, which works for cookie-based sessions, and `page.request` shares the browser session when a call must run as the page user.

### Q5: What gap does token reuse create?

Most tests never exercise login or authorization. So I add dedicated tests for valid, invalid, missing, expired and wrong-role cases.

### Q6: Why a worker-scoped fixture?

The default scope logs in per test. Worker scope logs in once per worker process, so the auth endpoint is hit less and tests stay fast.

### Q7: What is the difference between 401 and 403?

401 means the caller is not authenticated: no, invalid or expired token. 403 means authenticated but not allowed.

## Weak areas to watch

- Treating storage state and a bearer header as the same thing.
- Hardcoding tokens or committing passwords.
- Logging in for every API test.
- Caching a token forever.
- Calling a per-test fixture "reused".
- Treating 401 and 403 as one.
- Describing the real project's auth mechanism without checking.

## Key takeaway

> **For API tests, log in once through a fixture, send the bearer token in the header, handle expiry, keep secrets out of code, and test auth explicitly because reuse hides it.**
