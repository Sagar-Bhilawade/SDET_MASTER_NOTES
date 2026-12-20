# Clock And Time-Dependent Testing

## What it is

Clock testing controls browser time so tests can validate time-dependent behavior without
waiting in real time. It helps with timers, countdowns, date filters, expiry, scheduled
UI behavior, and time-based validation.

## Why it matters

This is a deeper Playwright topic. It shows you know how to avoid slow/flaky tests when
the feature depends on time.

- **Weak answer:** "I add a wait until the timer finishes."
- **Strong SDET answer adds:** browser time vs server time, and the realism trade-off of mocked time.

## Topic breakdown

### How it works, in plain words

`page.clock` replaces the page's time functions (`Date`, `setTimeout`, `setInterval`, `requestAnimationFrame`, `performance` and a few more) with fake ones you control, so a test can jump forward an hour without waiting an hour. There are two approaches. `setFixedTime` freezes `Date.now()` at a value while timers keep running; it is the one the official docs recommend first. `install` fakes all timers; after it you can `fastForward` (jump ahead; due timers fire at most once), `runFor` (advance and fire every timer in order), `pauseAt` and `resume`. It only controls browser time; a server that decides expiry never sees it.

### Main subtopics, terms and exact wording

Time-dependent examples:

- token/session expiry UI,
- countdown timer,
- scheduled banner,
- date filter defaulting to today,
- SLA/status changing after time,
- retry/backoff UI,
- debounce/throttle behavior.

Playwright can mock browser clock behavior, install a fixed time, and move time forward.
Use it when the app behavior depends on browser-side time.

### When to use it, when not, trade-offs

**Use:** browser-side time: countdowns, client-side expiry, date defaults, debounce, scheduled banners.

**Do not:** use it to prove server-side expiry or scheduled jobs, call `install` after the page has already started its own timers (the docs say `install` must come before other clock calls), or wait real minutes.

**Trade-off:** fast and deterministic, but it can hide integration bugs if the real system depends on server time. Timezone and locale still change how a date displays.

### Worked examples and exact surface to remember

Common pattern:

```typescript
await page.clock.install({ time: new Date('2026-09-10T09:00:00') });
await page.goto('/offers');
await expect(page.getByText('Offer active')).toBeVisible();

await page.clock.fastForward('01:00:00');
await expect(page.getByText('Offer expired')).toBeVisible();
```

**Does:** starts the fake clock at 09:00, loads the page, then jumps one hour and checks the UI changed. **You see:** the page's time jumps forward by one hour at once; `fastForward` is like the user closing the laptop lid and reopening it later, and it fires due timers at most once [docs: api/class-clock#clock-fast-forward].

For simple date default:

```typescript
await page.clock.setFixedTime(new Date('2026-09-10T00:00:00'));
await page.goto('/reports');
await expect(page.getByLabel('Date')).toHaveValue('2026-09-10');
```

**Does:** freezes the clock at a fixed date, loads the page, checks the default date. **You see:** `Date.now()` and `new Date()` in the page return the fixed time while timers keep running [docs: clock#test-with-predefined-time].

### Broken -> fixed

**Trap: waiting real time.**

```typescript
await page.waitForTimeout(60 * 60 * 1000);        // wait an hour for the offer to expire
await expect(page.getByText('Offer expired')).toBeVisible();
```

**Does:** sleeps a real hour (and the test timeout kills it at 30 s anyway). **You see:** the test timeout error, because the default test timeout is 30 s [docs: test-timeouts].

**Fixed:** control the browser's clock.

```typescript
await page.clock.install({ time: new Date('2026-09-10T09:00:00') });
await page.goto('/offers');
await page.clock.fastForward('01:00:00');
await expect(page.getByText('Offer expired')).toBeVisible();
```

**Does:** installs the fake clock, then advances one hour instantly. **You see:** the expiry message in milliseconds. Valid string formats for `fastForward` are `"08"` (seconds), `"01:00"` (minutes) and `"02:34:10"` (hours, minutes, seconds) [docs: api/class-clock].

### Commands to run

```bash
npx playwright test -g "offer"
npx playwright test -g "offer" --repeat-each=5     # a clock test should pass every time
```

**Does:** run a clock test repeatedly. **You see:** `--repeat-each=5` runs the test five times [docs: test-cli]; a deterministic clock test should pass every time, while real-time waits show up as flakiness.

There is no special CLI for the clock; it is all in the test code.

### Manual angle

Manual testing of time-based behavior is slow and error-prone if you wait for real time
or keep changing system clock. Before automation, decide whether the behavior is browser
time, server time, database time, or scheduled backend behavior.

### Automation angle

Use clock control for browser-side time. Do not pretend it proves server-side schedulers,
database jobs, or real token expiry unless the test also validates those layers.

Trade-off: mocked time makes tests fast, but it can hide integration bugs if the real
system depends on server time.

### Quick revision points

- Time tests should not sleep.
- Ask browser time or server time.
- Clock control is for browser-side behavior.
- Server expiry needs API/backend validation.
- Timezone/locale matter for date display.

### Try it (10 minutes)

Self-contained, no site needed:

```typescript
test('fast forward one hour', async ({ page }) => {
  await page.clock.install({ time: new Date('2026-09-10T09:00:00') });
  await page.setContent('<p>hi</p>');
  const t0 = await page.evaluate(() => Date.now());
  await page.clock.fastForward('01:00:00');
  const t1 = await page.evaluate(() => Date.now());
  expect(t1 - t0).toBeGreaterThanOrEqual(3_600_000);
});
```

**Does:** advances the fake clock one hour. **You see:** a pass without waiting a real hour, because the fake clock jumps ahead [docs: clock].
2. Replace `install` with `setFixedTime(new Date('2026-09-10T00:00:00'))` and print `new Date().getDate()` in the page. **You see:** 10, the day you fixed [docs: clock#test-with-predefined-time].
3. Add `timezoneId: 'Asia/Kolkata'` in `test.use` and print `new Date().toISOString()`: same instant, different local display.

## Project example

**How I would set this up (standard practice):** for a date filter or expiry message, first ask whether the logic uses browser time or server time; if browser-side, control the clock; if server-side, use API/test data setup rather than pretending the browser clock proves the backend.

TODO(practice-project): replace with the real practice project.
Not claimed from BASES_PLAYWRIGHT: the resume does not mention clock control.

## Answer (say this)

> For time-dependent UI I never wait in real time. First I ask where time comes from. If the browser calculates it, such as a countdown, a date default or client-side expiry, I use Playwright's clock: install or set a fixed time, then fast forward and assert the UI. If the server decides expiry or a scheduler changes status, a mocked browser clock proves nothing, so I use API or test data setup instead. The trade-off is realism: clock control makes tests fast and stable but can hide integration bugs, and timezone, locale and test data still affect how dates display.


## Common interview Q&A

### Q: Why not use `waitForTimeout` for timer tests?

It slows the suite and can still be flaky. Control time or test the logic at a better
level.

### Q: Can browser clock prove token expiry?

Only if the expiry behavior is browser-side. Real token expiry often involves server
validation, so API/auth tests may be needed.

### Q: What else affects date UI?

Timezone, locale, server time, browser time, and test data.

### Q: When is clock mocking risky?

When it hides real integration behavior or when the app gets time from the server.

## Weak areas to watch

- Waiting real minutes in a test.
- Mocking browser time when behavior depends on server time.
- Changing system clock manually.
- Using clock control without understanding when app reads time.
- Combining clock mocks with unrelated assertions.
- Forgetting that timezone/locale can also affect displayed dates.

## Key takeaway

> **Ask browser time or server time first; clock control fixes browser-side time only, never server-side expiry.**
