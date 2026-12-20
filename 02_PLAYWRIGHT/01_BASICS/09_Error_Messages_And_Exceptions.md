# Error Messages And Exceptions

## What it is

Playwright errors are diagnostic signals. The goal is not memorizing every stack trace;
the goal is hearing the error family and knowing where to investigate.

## Why it matters

Interviewers ask errors to check whether you debug systematically. Strong SDETs classify
the failure before increasing timeout or adding `force`.

- **Weak answer:** "It timed out, so I added a wait or `force`."
- **Strong SDET answer adds:** error family -> first check, 401 vs 403, and why silencing an error can hide a real defect.

## Topic breakdown

### How it works, in plain words

A Playwright error has three parts that you read in order: the first line (the family: `strict mode violation`, `Timeout ... exceeded`, `expect(...) failed`), the call log under it (what Playwright was waiting for and what it saw, line by line), and the code frame (which line). The family tells you where to look; the call log tells you why. Two timeouts are easy to mix up: the test timeout (30 s default) and the assertion timeout (5 s default); actions have no timeout of their own by default, so a stuck click usually ends as `Test timeout of 30000ms exceeded`, and the call log shows what it was waiting for.

### Main subtopics, terms and exact wording

| Error family | Meaning | First check |
|---|---|---|
| Strict mode violation | Locator matched multiple elements | Scope/filter locator |
| Timeout | Expected state/action did not complete | App state, data, wait type |
| Actionability | Element not ready for action | Visible/stable/enabled/receives events |
| Assertion failure | Expected result not met | Requirement, data, assertion |
| Page/context/browser closed | Test acted after cleanup/close | Missing await, teardown, popup handling |
| 401 | Not authenticated | Token/session/request mode |
| 403 | Authenticated but not authorized | Role/permission |
| Browser missing | Browsers not installed | `npx playwright install` |
| No tests found | Pattern/project mismatch | `testDir`, `testMatch`, command |
| `test.only` blocked | Focused test in CI | `forbidOnly: !!process.env.CI` (explained in `02_FRAMEWORK/05_Config_Files`) |

### When to use it, when not, trade-offs

**Use:** the family table below as a first-check list; open the trace when the log is not enough.

**Do not:** answer a timeout with a longer timeout, a strict mode error with `first()`, or an actionability error with `force`.

**Trade-off:** silencing an error can hide a real defect (an ambiguous UI, a covered button, a missing permission).

### Worked examples and exact surface to remember

Common wording:

```text
strict mode violation
Timeout 30000ms exceeded
locator.click: Target page, context or browser has been closed
element is not visible
element is outside of the viewport
subtree intercepts pointer events
browserType.launch: Executable doesn't exist
Error: No tests found
```

**Does:** the wording you will meet. **You see:** these strings in the first line or call log. In the docs: `strict mode violation` [docs: locators#strictness], `Test timeout of 30000ms exceeded` [docs: test-timeouts], `No tests found` (named in the release notes for sharded runs) [docs: release-notes]. TODO(verify): the exact wording of `element is not visible`, `element is outside of the viewport`, `intercepts pointer events`, `Target page, context or browser has been closed` and `Executable doesn't exist`; they are not on a docs page I read.

Useful commands:

```bash
npx playwright test --debug
npx playwright show-trace trace.zip
npx playwright install --with-deps
```

**Does:** the commands that fix the errors above. **You see:** `--debug` opens the Inspector; `show-trace` replays a failure; `install --with-deps` downloads browsers and installs their system dependencies (needed on a fresh CI machine) [docs: test-cli].

### Broken -> fixed

**Trap: answering a timeout with a longer timeout.**

```typescript
test.setTimeout(120000);
await page.getByText('Save').click();
```

**Does:** gives the test more time but not a better locator. **You see:** the same failure, only later: the test timeout error, now with the new limit (the default is 30 s [docs: test-timeouts]). The call log still shows the locator it was waiting for.

**Fixed:** read the call log. a call log that only says it is waiting for the locator, and never says it found an element, means the locator never matched. TODO(verify): the exact call-log wording.

```typescript
await page.getByRole('button', { name: 'Save' }).click();
```

**Does:** targets the button by role and name. **You see:** a click in milliseconds, or, if it still fails, a log that shows which actionability check is not passing [docs: actionability].

### Commands to run

```bash
npx playwright install --with-deps      # missing browser: "Executable doesn't exist"
npx playwright test --list              # "No tests found"? see what Playwright actually collected
npx playwright test --forbid-only       # fail if a test.only is left in
npx playwright test --debug
npx playwright show-trace trace.zip
```

**Does:** fix the common setup errors. **You see:** with a leftover `test.only`, `--forbid-only` fails the run if `test.only` is called, which is useful on CI [docs: test-cli]. A `-g` pattern that matches nothing should end with a "No tests found" error. TODO(verify): the exact message. In config, `forbidOnly: !!process.env.CI` does the same on CI [docs: test-configuration].

### Manual angle

Manual QA also classifies before reporting: product issue, data issue, environment issue,
or misunderstood requirement. Playwright debugging should follow the same discipline.

### Automation angle

Do not fix errors blindly:

- strict mode -> improve locator,
- timeout -> wait for correct state,
- actionability -> inspect UI state,
- assertion -> verify expected behavior,
- 401/403 -> check auth/session/role,
- closed page/context -> check async and cleanup.

### Quick revision points

- Classify error family.
- Strict mode = ambiguity.
- Timeout = state did not happen.
- Actionability = user-like interaction blocked.
- 401 auth, 403 permission.

### Try it (10 minutes)

Make each error on purpose (self-contained):

1. `await page.setContent('<button>Save</button><button>Save draft</button>')` then `getByRole('button', { name: 'Save' }).click()`. **You see:** a strict mode violation, because two buttons match [docs: locators#strictness].
2. `await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible()` on that page. **You see:** after the 5 s assertion timeout, a failure for the assertion, with a call log [docs: test-timeouts#expect-timeout].
3. Add `<button disabled>Off</button>` and click it with `{ timeout: 1500 }`. **You see:** a `TimeoutError`, because the click waits for the button to be enabled until the timeout [docs: actionability].
4. Run `npx playwright test -g nomatch`. **You see:** a "No tests found" error (TODO(verify): exact wording; `--pass-with-no-tests` makes such a run succeed [docs: test-cli]).
Write next to each one what you would check first.

## Project example

**How I would set this up (standard practice):** on a strict mode failure, check why the locator is ambiguous instead of adding `first()`; on a 401, check whether the test used isolated `request`, `page.request`, or a bearer-token API fixture.

TODO(practice-project): replace with the real practice project.
TODO(verify): the API auth setup actually used in BASES_PLAYWRIGHT (the resume says API-assisted setup/cleanup, not how it authenticates).

## Answer (say this)

> I classify a Playwright error before touching the test. Strict mode violation means the locator is ambiguous, so I scope it rather than add first. Timeout means the expected state or action never completed, so I check what was waiting. Actionability errors mean the element was hidden, disabled, moving or covered, and the trace shows which. Closed page or context points to a missing await or cleanup order. A 401 means not authenticated, and a 403 means authenticated but not permitted. Each error can be exposing a real defect, so silencing it with force, first or a longer timeout is the wrong fix.


## Common interview Q&A

### Q: What is strict mode violation?

The locator matched more than one element for an action that expects one. Fix by scoping,
filtering, or using better locator.

### Q: What do you do when click times out?

Open trace and check visibility, stability, enabled state, overlay, viewport, locator
target, and app/data state.

### Q: Difference between 401 and 403?

401 means not authenticated. 403 means authenticated but not authorized.

### Q: Why no stale element like Selenium?

Playwright locators re-resolve elements at action/assertion time instead of keeping an
old WebElement reference.

## Weak areas to watch

- Treating every timeout as slow app.
- Adding hard wait without checking state.
- Using `force` for actionability failures.
- Adding `first()` to hide strict mode.
- Confusing 401 and 403.
- Not checking missing browser install in fresh CI.

## Key takeaway

> **Classify the error family first: strict mode = ambiguity, timeout = state did not happen, 401 = auth, 403 = permission.**
