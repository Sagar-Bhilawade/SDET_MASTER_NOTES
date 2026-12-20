# Browser, Context, And Page

## What it is

Browser, context, and page are Playwright's core runtime objects.

- Browser = actual browser process.
- Browser context = isolated browser profile/session.
- Page = tab inside a context.

One browser can have many contexts. One context can have many pages.

## Why it matters

This is the architecture question. Interviewers use it to test whether you understand
isolation, parallelism, storage state, and multi-user testing.

- **Weak answer:** "Page and context are basically the same."
- **Strong SDET answer adds:** context is the isolation boundary, how two roles run in one test, and the memory/time cost of extra contexts.

## Topic breakdown

### How it works, in plain words

A browser is one running browser process. Inside it you can open many contexts, and a context is like a brand-new incognito profile: its own cookies, local storage, permissions, viewport and login state, shared with nothing else. A page is one tab inside a context. Playwright Test gives every test its own fresh context and page, so one test's login or leftover data cannot leak into the next, and tests can run in parallel safely. The `browser` fixture is shared across tests to save resources; the isolation comes from the context, not from a new browser each time.

### Main subtopics, terms and exact wording

| Object | Meaning | Common use |
|---|---|---|
| `browser` | Browser process | Create extra contexts |
| `context` | Isolated session/profile | Cookies, storage, permissions, viewport |
| `page` | Tab | Navigate, locate, act, assert |

#### Browser

Normally provided by Playwright Test.

```typescript
test('manual context', async ({ browser }) => {
  const context = await browser.newContext();
  const page = await context.newPage();
  await context.close();
});
```

**Does:** creates a context and a page by hand, then closes the context. **You see:** nothing printed; the test passes. Closing the context closes its pages.

#### Context

Context owns session-level state:

- cookies,
- local storage/session storage,
- storage state,
- permissions,
- geolocation,
- viewport,
- locale/timezone,
- extra headers.

#### Page

Page is where most test actions happen:

```typescript
await page.goto('/dashboard');
await page.getByRole('button', { name: 'Create' }).click();
await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
```

**Does:** the usual page actions: open a URL, click, assert a heading. **You see:** pass, or the standard assertion error after 5 s if the heading is missing.

### When to use it, when not, trade-offs

**Use extra contexts for:** two users in one test (admin and user), a clean logged-out session, checking that permissions do not leak.

**Do not:** create contexts for ordinary single-user tests (the built-in `page` already has one), share one page across tests, or use one context for two roles.

**Trade-off:** each extra context costs memory and time. Close contexts you create by hand.

### Worked examples and exact surface to remember

```typescript
const context = await browser.newContext();
const page = await context.newPage();
await context.close();
```

**Does:** the three lines you must know: create context, create page, close context. **You see:** no output; this is the lifecycle.

```typescript
test.use({ storageState: '.auth/user.json' });
```

**Does:** gives every test in the file a logged-in state loaded from a saved file. **You see:** tests start already logged in, with no login steps (the file must exist first).

```typescript
await context.storageState({ path: '.auth/admin.json' });
```

**Does:** saves the current context's cookies and local storage to a file. **You see:** a JSON file at `.auth/admin.json` that `storageState` can load later.

Built-in fixtures:

- `page`
- `context`
- `browser`
- `browserName`

### Broken -> fixed

**Trap: two roles in one context.**

```typescript
test('admin approves user request', async ({ page }) => {
  await page.goto('/login');            // log in as user
  await page.goto('/login');            // log in as admin ... in the SAME context
});
```

**Does:** the second login overwrites the first session's cookies. **You see:** the first user is silently logged out, so later steps run as the wrong person and fail with confusing permission errors.

**Fixed:** one context per role.

```typescript
test('admin approves user request', async ({ browser }) => {
  const user = await browser.newContext({ storageState: '.auth/user.json' });
  const admin = await browser.newContext({ storageState: '.auth/admin.json' });
  const userPage = await user.newPage();
  const adminPage = await admin.newPage();
  // ... act as each role independently ...
  await user.close();
  await admin.close();
});
```

**Does:** gives each role its own cookies and storage. **You see:** both sessions stay logged in side by side.

### Commands to run

```bash
npx playwright test --headed           # watch contexts open as separate windows/tabs
npx playwright test --workers=1        # run tests one at a time (isolation is still per context)
npx playwright test --project=chromium
```

**Does:** control how many workers run tests. **You see:** with `--workers=1` tests run in order in one process; each test still gets a fresh context. Workers default to 50% of logical CPU cores [docs: test-cli].

### Manual angle

Manual testing naturally separates sessions: logged-in user, admin, clean browser, logged
out user, another tab. Playwright contexts model that cleanly.

### Automation angle

Use context isolation for independent tests and multi-user flows.

```typescript
test('admin sees user request', async ({ browser }) => {
  const userContext = await browser.newContext({ storageState: '.auth/user.json' });
  const adminContext = await browser.newContext({ storageState: '.auth/admin.json' });

  const userPage = await userContext.newPage();
  const adminPage = await adminContext.newPage();

  await userPage.goto('/requests');
  await adminPage.goto('/admin/requests');

  await userContext.close();
  await adminContext.close();
});
```

**Does:** two users in one test: user and admin each get their own context, then the contexts are closed. **You see:** two separate sessions; neither sees the other's cookies. Needs the two storage files to exist.

Trade-off: extra contexts/pages cost memory and time, so create them only when the
scenario needs them.

### Quick revision points

- Browser = process.
- Context = isolated session.
- Page = tab.
- Context is the isolation boundary.
- Use separate contexts for separate users.

### Try it (10 minutes)

1. Create two contexts and open the same demo site in both:

```typescript
test('contexts are isolated', async ({ browser }) => {
  const a = await browser.newContext();
  const b = await browser.newContext();
  const pa = await a.newPage();
  const pb = await b.newPage();
  await pa.goto('https://demo.playwright.dev/todomvc');
  await pb.goto('https://demo.playwright.dev/todomvc');
  await pa.getByPlaceholder('What needs to be done?').fill('only in A');
  await pa.getByPlaceholder('What needs to be done?').press('Enter');
  await expect(pa.getByTestId('todo-title')).toHaveCount(1);
  await expect(pb.getByTestId('todo-title')).toHaveCount(0);
  await a.close(); await b.close();
});
```

**Does:** adds a todo in context A only. **You see:** pass: context B still shows zero todos, because each context has its own cookies and local storage [docs: browser-contexts]. TODO(verify): that the demo app keeps its todos in local storage.
2. Change `b` to reuse context `a` (`a.newPage()`), rerun, and watch the second assertion fail. That is the leak, in one minute.

## Project example

**How I would set this up (standard practice):** most tests use the built-in `page` fixture with a storage state so login is not repeated; for role-based flows (admin and normal user) I create separate contexts so cookies and permissions do not leak.

TODO(practice-project): replace with the real practice project (admin + user contexts).
TODO(verify): whether BASES_PLAYWRIGHT uses storage state or multi-context flows. The resume lists fixtures and API-assisted setup, not this.

## Answer (say this)

> Browser, context and page are Playwright's isolation model. The browser is the process, a context is an isolated session like an incognito profile that owns cookies, storage, permissions and viewport, and a page is a tab inside it. Each test gets a fresh context and page, so tests stay independent and can run in parallel. For multi-user flows I create separate contexts with different storage state files, for example admin and normal user, so sessions never leak. The trade-off is cost: every extra context uses memory and time, so I create them only when a scenario needs a second session, and I close any I open manually.


## Common interview Q&A

### Q: Why context if we already have page?

Page is only a tab. Context owns the browser session state.

### Q: How do you test two users?

Create two contexts, usually with different `storageState` files, and then create pages
from them.

### Q: What can leak if context is shared?

Cookies, local storage, auth state, permissions, and sometimes feature/session data.

### Q: Does Playwright create a new browser for every test?

Not necessarily. It can reuse browser processes while keeping tests isolated through
fresh contexts/pages.

## Weak areas to watch

- Saying page and context are the same.
- Sharing one page across tests.
- Forgetting to close manually created contexts.
- Using one context for two roles.
- Thinking storage state also tests login.
- Ignoring resource cost of many contexts.

## Key takeaway

> **Context is the isolation boundary: one browser, many contexts, many pages; separate users get separate contexts.**
