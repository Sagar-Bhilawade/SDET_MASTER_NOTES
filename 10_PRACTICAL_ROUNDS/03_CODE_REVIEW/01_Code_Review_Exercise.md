# Code Review Exercise — Worked Examples

Cover the code under each "Task", list what is wrong in priority order out loud, then compare with the numbered list and practise the spoken version. The first two examples are Playwright/TypeScript, the last two Selenium/Java.

## The review checklist (run it in order)

1. **Correctness** — does it test what it claims? Can the assertion ever fail ("can this go red?")
2. **Flakiness** — hard sleeps, races, shared state, order dependence.
3. **Isolation** — creates its own data and cleans up? Depends on another test?
4. **Waits** — sleeps vs proper waits; implicit + explicit mixed (Selenium).
5. **Assertions** — is there one, is it specific, is it web-first (Playwright) or a one-shot read?
6. **Readability / maintenance** — magic values, duplication, unclear names, hardcoded config and secrets.
7. **Async correctness** (TS) — every promise awaited?

Then: lead with the highest-impact issue, say its cost, suggest the fix, separate blockers from follow-ups. Style comes last.

### Example 1

**Task:** Review this test, say what is wrong.

```typescript
test('user can log in', async ({ page }) => {
  await page.goto('http://localhost:3000/login');
  await page.fill('#user', 'admin');
  await page.fill('#pass', 'admin123');
  page.click('#submit');
  await page.waitForTimeout(3000);
  expect(await page.url()).toContain('/dashboard');
});
```

**What is wrong**
1. **Missing `await` on `page.click`** (line 5) — a floating promise; the test races ahead, and a failed click becomes an unhandled rejection. The 3-second sleep hides it on a good day.
2. **`waitForTimeout(3000)`** — a hard sleep: flaky when CI is slow, and wastes 3 seconds when the page is ready in 200 ms.
3. **`expect(await page.url())`** — reads the URL once, no retry (and `page.url()` is synchronous, so the `await` is pointless). The web-first `toHaveURL` polls until it matches or times out.
4. **Hardcoded URL, username and password** — credentials in source are a leak and a maintenance cost; the URL belongs in `baseURL`. Follow-up, not a blocker.
5. **Weak assertion** — only the URL; consider also asserting something the user sees on the dashboard.

**Fixed version**
```typescript
import { test, expect } from '@playwright/test';

test('user can log in and lands on the dashboard', async ({ page }) => {
  const user = process.env.E2E_USER;
  const pass = process.env.E2E_PASS;
  if (!user || !pass) throw new Error('Set E2E_USER and E2E_PASS');

  await page.goto('/login');                       // baseURL lives in playwright.config.ts
  await page.getByLabel('Username').fill(user);
  await page.getByLabel('Password').fill(pass);
  await page.getByRole('button', { name: 'Log in' }).click();

  await expect(page).toHaveURL(/\/dashboard/);
  await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
});
```

**How to say it aloud:** "The one that will bite first is the missing `await` on the click — the test can race ahead of it, and the fixed 3-second sleep is covering for that. I'd drop the sleep and assert with `toHaveURL`, which retries, so it is both faster and steadier. Separately, the credentials and URL should come from config; that is a follow-up, not a blocker."

**What they check:** you find the missing `await` first, you name the cost of the sleep, you know web-first assertions, and you separate blockers from follow-ups.

### Example 2

**Task:** Review this test, say what is wrong.

```typescript
test('search shows results', async ({ page }) => {
  await page.goto('/search?q=laptop');
  const items = page.locator('.result');
  expect(await items.count()).toBeGreaterThan(0);
  expect(await page.locator('.spinner').isVisible()).toBe(false);
  const text = await items.first().textContent();
  expect(text).toContain('Laptop');
});
```

**What is wrong**
1. **`await items.count()` is a one-shot read** — if results render a moment after navigation, count is 0 and the test fails for the wrong reason (flaky). `count()` does not wait for results to appear.
2. **`isVisible()` returns immediately** — it does not wait. If the spinner has not appeared yet, this passes while the page is still loading, so the check can pass when the app is broken (a test that cannot fail).
3. **`textContent()` then `expect(text)`** — reads once with no retry, and `toContain('Laptop')` is case-sensitive.
4. **CSS class selectors** (`.result`, `.spinner`) — tied to styling; prefer `getByTestId` or role-based locators.

**Fixed version**
```typescript
import { test, expect } from '@playwright/test';

test('search shows results for the query', async ({ page }) => {
  await page.goto('/search?q=laptop');

  const results = page.getByTestId('result');
  await expect(results.first()).toBeVisible();
  await expect(page.getByTestId('spinner')).toBeHidden();
  await expect(results.first()).toContainText(/laptop/i);
});
```

**How to say it aloud:** "Every check here is a one-time read, so it either flakes when results render late or, for the spinner check, passes before the spinner ever shows up. I'd switch all three to web-first assertions that retry, which is the fix for both problems. The class selectors I'd move to test ids as a follow-up."

**What they check:** you know which Playwright calls wait (`expect(locator)`) and which return immediately (`isVisible`, `count`, `textContent`), and you spot the assertion that cannot fail.

### Example 3

**Task:** Review this test, say what is wrong.

```java
@Test
public void testCheckout() {
    driver.findElement(By.id("addToCart")).click();
    Thread.sleep(2000);
    driver.findElement(By.id("checkout")).click();
    driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    wait.until(ExpectedConditions.visibilityOfElementLocated(By.id("confirm")));
    driver.findElement(By.id("confirm")).click();
}
```

**What is wrong**
1. **No assertion** — the test clicks through a flow and never checks the outcome. It passes as long as nothing throws, so it cannot fail on a wrong result: green and worthless. Lead with this.
2. **`Thread.sleep(2000)`** — a hard sleep (flaky and slow), and it does not even compile as written: `sleep` throws the checked `InterruptedException` and the method has no `throws`.
3. **Implicit and explicit waits mixed** (lines 5 and 6-7) — the timeouts can combine unpredictably and give erratic waits; use explicit waits only. Configuration also belongs in setup, not mid-test. See [Waits & Synchronization](../../03_SELENIUM_JAVA/01_SELENIUM_UI/03_Waits_And_Synchronization.md).
4. **`visibilityOfElementLocated` then a separate `findElement().click()`** — visible is not the same as clickable, and the second lookup can go stale; wait for `elementToBeClickable` and click what it returns.

**Fixed version**
```java
private WebDriverWait wait;

@BeforeMethod
public void setUpWait() {
    wait = new WebDriverWait(driver, Duration.ofSeconds(10));   // no implicit wait anywhere
}

@Test
public void checkoutShowsOrderConfirmation() {
    wait.until(ExpectedConditions.elementToBeClickable(By.id("addToCart"))).click();
    wait.until(ExpectedConditions.elementToBeClickable(By.id("checkout"))).click();
    wait.until(ExpectedConditions.elementToBeClickable(By.id("confirm"))).click();

    WebElement banner = wait.until(
        ExpectedConditions.visibilityOfElementLocated(By.id("orderConfirmation"))); // TODO(verify): real locator for the confirmation element
    assertEquals(banner.getText(), "Order placed");   // TODO(verify): real confirmation text
}
```

**How to say it aloud:** "My blocker is that there is no assertion — this test can only fail by throwing, so a broken checkout would still show green. Next, the sleep and the mixed implicit and explicit waits make it slow and unpredictable; I'd keep explicit waits only and wait for clickable before each click. Once an assertion is in, I'd approve."

**What they check:** you rank the assertion above the sleep, you know why mixing waits is harmful, and you can say "would you approve this?" with conditions.

### Example 4

**Task:** Review this test, say what is wrong.

```java
public class OrderTests {
    static String orderId;   // shared across tests

    @Test(priority = 1)
    public void createOrder() {
        orderId = api.createOrder();
        assertNotNull(orderId);
    }

    @Test(priority = 2)
    public void cancelOrder() {
        api.cancel(orderId);   // depends on createOrder having run
        assertEquals(api.status(orderId), "CANCELLED");
    }
}
```

**What is wrong**
1. **Order dependence through shared static state** — `cancelOrder` only works if `createOrder` ran first and set the field. Run one test alone, filter, or reorder, and `orderId` is `null`. It passes today, which is why it is dangerous.
2. **A `static` field under parallel execution** — a data race; two threads or classes can overwrite each other's `orderId`. See [Parallel Execution & ThreadLocal](../../03_SELENIUM_JAVA/02_TESTNG/03_Parallel_Execution_And_ThreadLocal.md).
3. **`priority` used as a dependency mechanism** — it hides coupling instead of removing it.
4. **No cleanup** — orders created by the test are left behind.

**Fixed version**
```java
public class OrderTests {

    @Test
    public void createOrderReturnsId() {
        String orderId = api.createOrder();
        try {
            assertNotNull(orderId);
        } finally {
            if (orderId != null) api.cancel(orderId);   // TODO(verify): confirm cancel is the right cleanup call for this API
        }
    }

    @Test
    public void cancelOrderSetsStatusCancelled() {
        String orderId = api.createOrder();             // own data, no dependency on another test
        api.cancel(orderId);
        assertEquals(api.status(orderId), "CANCELLED");
    }
}
```

**How to say it aloud:** "Nothing here fails today, but `cancelOrder` only works because `createOrder` happened to run first and wrote a static field. The moment someone runs it alone or turns on parallel execution it breaks, and that is hard to debug. I'd have each test create its own order so they are independent; the extra setup is worth the isolation."

**What they check:** you catch latent bugs that pass today, you connect shared static state to parallel execution, and you offer isolation as the fix with its cost named.
