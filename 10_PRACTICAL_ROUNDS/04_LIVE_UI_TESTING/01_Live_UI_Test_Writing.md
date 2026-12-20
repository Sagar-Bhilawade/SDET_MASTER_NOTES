# Live UI Test Writing: Drills

Set a 20-minute timer per drill. Say the "Say first" part aloud, write the test in TypeScript, then in Java, then compare with the solution below. The apps in drills 1-3 and 5 are placeholders (TODO(verify): swap in a real practice site and fix the locators to match). Drill 4 uses the Playwright TodoMVC demo.

Setup assumed: `baseURL` is set in `playwright.config.ts` (`use: { baseURL: 'http://localhost:3000' }`), credentials come from env vars, Java uses TestNG + Selenium 4.

## The 6-step approach

1. Clarify the feature: inputs, success state, failure state, who can use it.
2. Say the scenario list aloud before typing (happy, boundary, negative, state).
3. Prioritize: name what you automate now and what you skip or leave manual.
4. Pick the level: validation rules at API level, one thin UI test for the wiring.
5. Write the smallest happy-path test first, with a real assertion.
6. Add negatives; each one asserts the bad thing did not happen, not only that an error showed.

## Java base class used in every drill

```java
import java.time.Duration;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.WebDriverWait;
import org.testng.annotations.AfterMethod;
import org.testng.annotations.BeforeMethod;

public abstract class BaseTest {
    protected WebDriver driver;
    protected WebDriverWait wait;
    protected final String baseUrl = System.getProperty("baseUrl", "http://localhost:3000");

    @BeforeMethod
    public void setUp() {
        driver = new ChromeDriver();            // Selenium Manager finds the driver binary (Selenium 4.6+)
        wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    }

    @AfterMethod(alwaysRun = true)
    public void tearDown() {
        if (driver != null) driver.quit();
    }
}
```

**Does:** starts a fresh browser per test, one explicit wait object, always quits even if the test fails. **You see:** nothing on its own; each drill class extends it. One fresh driver per test means tests share no state and can run in parallel.

---

## Drills

### Drill 1: Login form

**Task:** "Here is a login page (email, password, Sign in). Write tests for it."

**Say first:**
- Happy: valid credentials land on `/dashboard`, heading shows a welcome.
- Negative: wrong password shows "Invalid credentials" and the URL stays `/login`.
- Boundary: empty email and empty password each show a required message, no request sent to the dashboard.
- Security basics: password field is masked (`type=password`).
- State: already logged in and opening `/login` redirects to the dashboard (medium priority).
- Level: field validation rules I would cover at API level; here I keep one thin UI test per message.
- Skip: SQL-injection style input in UI automation (note it, security test separately).

**TypeScript (Playwright):**

```typescript
import { test, expect } from '@playwright/test';

const email = process.env.APP_EMAIL ?? 'user@example.com';
const password = process.env.APP_PASSWORD ?? 'change-me';

test.describe('login', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/login');
  });

  test('valid credentials land on the dashboard', async ({ page }) => {
    await page.getByLabel('Email').fill(email);
    await page.getByLabel('Password').fill(password);
    await page.getByRole('button', { name: 'Sign in' }).click();

    await expect(page).toHaveURL(/\/dashboard/);
    await expect(page.getByRole('heading', { name: /welcome/i })).toBeVisible();
  });

  test('wrong password shows an error and stays on login', async ({ page }) => {
    await page.getByLabel('Email').fill(email);
    await page.getByLabel('Password').fill('wrong-password');
    await page.getByRole('button', { name: 'Sign in' }).click();

    await expect(page.getByRole('alert')).toContainText('Invalid credentials');
    await expect(page).toHaveURL(/\/login/);
  });

  test('empty form shows required messages', async ({ page }) => {
    await page.getByRole('button', { name: 'Sign in' }).click();

    await expect(page.getByText('Email is required')).toBeVisible();      // TODO(verify): real message text
    await expect(page.getByText('Password is required')).toBeVisible();   // TODO(verify): real message text
    await expect(page).toHaveURL(/\/login/);
  });

  test('password field is masked', async ({ page }) => {
    await expect(page.getByLabel('Password')).toHaveAttribute('type', 'password');
  });
});
```

**Does:** `beforeEach` opens `/login` (relative to `baseURL`). Test 1 fills by label, clicks the role-named button, then waits via `toHaveURL` and `toBeVisible` (both retry up to the timeout). Test 2 asserts the error appears and the URL did not change. Test 3 submits empty and expects both messages. Test 4 reads the `type` attribute. **You see:** four passing tests if the labels and messages match the page. If `getByLabel('Password')` matches two elements (for example a "Show password" toggle with a label), strict mode throws; fix with `{ exact: true }`.

**Java (Selenium):**

```java
import static org.testng.Assert.assertEquals;
import static org.testng.Assert.assertTrue;

import org.openqa.selenium.By;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.testng.annotations.Test;

public class LoginTest extends BaseTest {
    private static final String EMAIL = System.getenv().getOrDefault("APP_EMAIL", "user@example.com");
    private static final String PASSWORD = System.getenv().getOrDefault("APP_PASSWORD", "change-me");

    private void login(String email, String password) {
        driver.get(baseUrl + "/login");
        driver.findElement(By.id("email")).sendKeys(email);           // TODO(verify): real locators
        driver.findElement(By.id("password")).sendKeys(password);
        driver.findElement(By.cssSelector("button[type='submit']")).click();
    }

    @Test
    public void validLoginLandsOnDashboard() {
        login(EMAIL, PASSWORD);

        wait.until(ExpectedConditions.urlContains("/dashboard"));
        WebElement heading = wait.until(ExpectedConditions.visibilityOfElementLocated(By.tagName("h1")));
        assertTrue(heading.getText().contains("Welcome"), "heading was: " + heading.getText());
    }

    @Test
    public void wrongPasswordShowsErrorAndStaysOnLogin() {
        login(EMAIL, "wrong-password");

        WebElement alert = wait.until(
            ExpectedConditions.visibilityOfElementLocated(By.cssSelector("[role='alert']")));
        assertTrue(alert.getText().contains("Invalid credentials"));
        assertTrue(driver.getCurrentUrl().contains("/login"), "navigated away: " + driver.getCurrentUrl());
    }

    @Test
    public void passwordFieldIsMasked() {
        driver.get(baseUrl + "/login");
        assertEquals(driver.findElement(By.id("password")).getAttribute("type"), "password");
    }
}
```

**Does:** `login()` is the one place that knows the locators. Valid test waits for the URL, then waits for the heading to be visible, then asserts its text. Wrong-password test waits for the alert before reading it, then checks the URL. TestNG `assertEquals(actual, expected)` takes actual first. **You see:** three passing tests when the ids match. If you read `getText()` without the wait, it throws `NoSuchElementException` because the page has not rendered yet.

**What they check:**
- You list scenarios before coding and name a skip.
- Role/label locators, web-first assertions, no sleeps.
- The negative test proves nothing else happened (still on `/login`).
- Credentials not hardcoded in the test body.

**Common mistakes:**
- Typing code before saying the scenario list.
- Asserting only the error text, not the unchanged URL.
- `Thread.sleep` or mixing implicit and explicit waits in Java.
- `expect(...)` calls without `await`, so the test passes without checking.
- Reading `getText()` right after `click()` with no wait.

---

### Drill 2: Sign-up form with validation

**Task:** "Sign-up page: email, password (minimum 8 characters), Create account. Write tests."

**Say first:**
- Happy: unique email and a valid password creates the account and moves to `/welcome`.
- Boundary: password of 7 characters rejected, 8 accepted.
- Negative: invalid emails (`plainaddress`, `a@`, `@b.com`) each rejected, URL stays `/signup`.
- State: duplicate email shows an "already registered" message.
- Data: every test makes its own unique email so tests run in parallel without collisions.
- Level: the full matrix of invalid emails is API-level work; in the UI I keep a short loop for the wiring.

**TypeScript (Playwright):**

```typescript
import { test, expect, type Page } from '@playwright/test';

const validPassword = 'Str0ng-pass!';

const uniqueEmail = () =>
  `alex+${Date.now()}-${Math.floor(Math.random() * 1_000_000)}@example.com`;

async function signUp(page: Page, email: string, password: string) {
  await page.goto('/signup');
  await page.getByLabel('Email').fill(email);
  await page.getByLabel('Password', { exact: true }).fill(password);
  await page.getByRole('button', { name: 'Create account' }).click();
}

test('valid details create the account', async ({ page }) => {
  await signUp(page, uniqueEmail(), validPassword);
  await expect(page).toHaveURL(/\/welcome/);
});

for (const bad of ['plainaddress', 'a@', '@b.com']) {
  test(`rejects invalid email "${bad}"`, async ({ page }) => {
    await signUp(page, bad, validPassword);
    await expect(page.getByText(/valid email/i)).toBeVisible();   // TODO(verify): real message
    await expect(page).toHaveURL(/\/signup/);
  });
}

test('password boundary: 7 rejected, 8 accepted', async ({ page }) => {
  await signUp(page, uniqueEmail(), 'a1b2c3d');                    // 7 characters
  await expect(page.getByText(/at least 8 characters/i)).toBeVisible();
  await expect(page).toHaveURL(/\/signup/);

  await page.getByLabel('Password', { exact: true }).fill('a1b2c3d4');  // 8 characters
  await page.getByRole('button', { name: 'Create account' }).click();
  await expect(page).toHaveURL(/\/welcome/);
});

test('duplicate email is rejected', async ({ page }) => {
  const email = uniqueEmail();
  await signUp(page, email, validPassword);
  await expect(page).toHaveURL(/\/welcome/);

  await signUp(page, email, validPassword);   // TODO(verify): may redirect while logged in; use a new context if so
  await expect(page.getByText(/already (registered|exists)/i)).toBeVisible();
});
```

**Does:** a helper does the repeated steps. The `for` loop registers three separate tests at file load, one per bad email. The boundary test reuses the same page: after the 7-character rejection the email field keeps its value, so only the password is refilled. `exact: true` stops "Password" from also matching a "Confirm password" label. **You see:** 1 + 3 + 1 + 1 = 6 tests. If the form clears the email on error, the boundary test fails at the second submit; refill the email in that case.

**Java (Selenium):**

```java
import static org.testng.Assert.assertTrue;

import java.util.concurrent.ThreadLocalRandom;
import org.openqa.selenium.By;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.testng.annotations.DataProvider;
import org.testng.annotations.Test;

public class SignUpTest extends BaseTest {
    private static final String VALID_PASSWORD = "Str0ng-pass!";

    private static String uniqueEmail() {
        return "alex+" + System.currentTimeMillis() + "-"
            + ThreadLocalRandom.current().nextInt(1_000_000) + "@example.com";
    }

    private void signUp(String email, String password) {
        driver.get(baseUrl + "/signup");
        driver.findElement(By.id("email")).sendKeys(email);           // TODO(verify): real locators
        driver.findElement(By.id("password")).sendKeys(password);
        driver.findElement(By.cssSelector("button[type='submit']")).click();
    }

    @DataProvider(name = "badEmails")
    public Object[][] badEmails() {
        return new Object[][] { {"plainaddress"}, {"a@"}, {"@b.com"} };
    }

    @Test
    public void validDetailsCreateAccount() {
        signUp(uniqueEmail(), VALID_PASSWORD);
        wait.until(ExpectedConditions.urlContains("/welcome"));
    }

    @Test(dataProvider = "badEmails")
    public void rejectsInvalidEmail(String bad) {
        signUp(bad, VALID_PASSWORD);

        WebElement error = wait.until(
            ExpectedConditions.visibilityOfElementLocated(By.cssSelector("[role='alert']")));
        assertTrue(error.getText().toLowerCase().contains("valid email"));
        assertTrue(driver.getCurrentUrl().contains("/signup"));
    }

    @Test
    public void sevenCharacterPasswordIsRejected() {
        signUp(uniqueEmail(), "a1b2c3d");

        WebElement error = wait.until(
            ExpectedConditions.visibilityOfElementLocated(By.cssSelector("[role='alert']")));
        assertTrue(error.getText().contains("at least 8"));
        assertTrue(driver.getCurrentUrl().contains("/signup"));
    }

    @Test
    public void eightCharacterPasswordIsAccepted() {
        signUp(uniqueEmail(), "a1b2c3d4");
        wait.until(ExpectedConditions.urlContains("/welcome"));
    }
}
```

**Does:** the `@DataProvider` runs `rejectsInvalidEmail` once per row. The 7 and 8 character cases are separate tests, so each has its own fresh browser and a failure points at one boundary. `urlContains` waits up to 10 seconds and throws `TimeoutException` if never true. **You see:** 6 test executions (3 from the provider). A failing `/welcome` wait shows a `TimeoutException` naming the expected URL fragment.

**What they check:**
- Boundary thinking: exactly 7 and 8, not just "short" and "long".
- Unique test data so tests do not collide.
- Data-driven structure instead of copy-pasted tests.
- You push the full invalid-email matrix to the API level.

**Common mistakes:**
- A fixed email (`test@example.com`): the second run fails with "already registered".
- Testing only one bad email and calling it "validation covered".
- Putting 7 and 8 into one Java test, so a failure hides which side broke.
- Using `getByLabel('Password')` without `exact` when a confirm field exists.

---

### Drill 3: Search and results list

**Task:** "A product page has a search box and a results list. Write tests."

**Say first:**
- Happy: searching `laptop` shows only results whose titles contain "laptop".
- Negative: a term with no match shows the empty state ("No results"), not a blank page.
- Boundary: empty search, leading/trailing spaces, mixed case (`LAPTOP`).
- State: clearing the search brings back the full list.
- Security: `<script>` as the term is rendered as text, nothing executes (one test).
- Level: ranking and filtering logic at API level; the UI test checks the wiring and the empty state.

**TypeScript (Playwright):**

```typescript
import { test, expect } from '@playwright/test';

test.describe('product search', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/products');
  });

  test('a matching term returns only matching results', async ({ page }) => {
    const search = page.getByRole('searchbox', { name: 'Search' });
    await search.fill('laptop');
    await search.press('Enter');

    // wait for the NEW results first, then read them
    await expect(page.getByText(/results for "laptop"/i)).toBeVisible();   // TODO(verify): real summary text
    const titles = await page.getByTestId('result-title').allTextContents();

    expect(titles.length).toBeGreaterThan(0);
    for (const title of titles) {
      expect(title.toLowerCase()).toContain('laptop');
    }
  });

  test('no match shows the empty state', async ({ page }) => {
    const search = page.getByRole('searchbox', { name: 'Search' });
    await search.fill('zzzz-no-such-item');
    await search.press('Enter');

    await expect(page.getByText('No results')).toBeVisible();              // TODO(verify): real text
    await expect(page.getByTestId('result-title')).toHaveCount(0);
  });

  test('clearing the search restores the full list', async ({ page }) => {
    const titles = page.getByTestId('result-title');
    await expect(titles.first()).toBeVisible();
    const fullCount = await titles.count();

    const search = page.getByRole('searchbox', { name: 'Search' });
    await search.fill('laptop');
    await search.press('Enter');
    await expect(page.getByText(/results for "laptop"/i)).toBeVisible();

    await search.clear();
    await search.press('Enter');
    await expect(titles).toHaveCount(fullCount);
  });
});
```

**Does:** the first test waits for a text that only exists after the search finished, then reads every title once and asserts each one. The no-match test uses `toHaveCount(0)`, which retries until the list is empty. The last test records the initial count after the first item is visible, searches, clears, then waits for the count to return. **You see:** three passing tests. Without the summary-text wait, `allTextContents()` could return the old list, because it does not auto-wait: the test then passes or fails by timing.

**Java (Selenium):**

```java
import static org.testng.Assert.assertEquals;
import static org.testng.Assert.assertFalse;
import static org.testng.Assert.assertTrue;

import java.util.List;
import java.util.stream.Collectors;
import org.openqa.selenium.By;
import org.openqa.selenium.Keys;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.testng.annotations.BeforeMethod;
import org.testng.annotations.Test;

public class SearchTest extends BaseTest {
    private final By searchBox = By.cssSelector("input[type='search']");          // TODO(verify)
    private final By resultTitle = By.cssSelector("[data-testid='result-title']");
    private final By summary = By.id("results-summary");

    @BeforeMethod
    public void openProducts() {
        driver.get(baseUrl + "/products");
    }

    private void search(String term) {
        WebElement box = driver.findElement(searchBox);
        box.clear();
        box.sendKeys(term, Keys.ENTER);
    }

    private List<String> titles() {
        return driver.findElements(resultTitle).stream()
            .map(WebElement::getText)
            .collect(Collectors.toList());
    }

    @Test
    public void matchingTermReturnsOnlyMatchingResults() {
        search("laptop");
        wait.until(ExpectedConditions.textToBePresentInElementLocated(summary, "laptop"));

        List<String> titles = titles();
        assertFalse(titles.isEmpty(), "no results for laptop");
        for (String title : titles) {
            assertTrue(title.toLowerCase().contains("laptop"), "unexpected result: " + title);
        }
    }

    @Test
    public void noMatchShowsEmptyState() {
        search("zzzz-no-such-item");

        wait.until(ExpectedConditions.textToBePresentInElementLocated(By.tagName("main"), "No results"));
        assertEquals(driver.findElements(resultTitle).size(), 0);
    }
}
```

**Does:** `search()` clears first (otherwise old text is appended), then types and presses Enter in one call. The match test waits for the summary to mention the term before reading the titles, so it never reads the old list. `findElements` returns an empty list instead of throwing, which makes it the right call for "nothing is there". **You see:** two passing tests. TestNG runs a superclass `@BeforeMethod` (`setUp`) before the subclass one (`openProducts`), so `driver` exists by then; if the base class forgot to create it you would see a `NullPointerException` in `openProducts`.

**What they check:**
- You know `allTextContents()` / `getText()` snapshots do not wait, and you wait for the new state first.
- You test the empty state, not only results.
- You assert on every result, not just the first.

**Common mistakes:**
- Reading titles right after pressing Enter (race against the old list).
- Asserting `count() > 0` and calling it done, without checking content.
- Forgetting `clear()` in Selenium so the second search appends to the first.
- Using an index-based CSS locator (`li:nth-child(3)`) for results.

---

### Drill 4: To-do list (CRUD in the UI)

**Task:** "Test the TodoMVC app: add, complete, filter, delete." Practice site: `https://demo.playwright.dev/todomvc`.

**Say first:**
- Happy: add an item, it appears in the list and the input clears.
- Boundary: whitespace-only text is not added.
- State: completing one item updates the "items left" counter; the Active filter shows only the open one.
- Delete: hovering an item reveals Delete; deleting removes it.
- Persistence: reload keeps the items (the app stores them in the browser).
- Level: all UI here, there is no API to push down to; each test starts from an empty list because each test gets a fresh browser context.

**TypeScript (Playwright):**

```typescript
import { test, expect, type Page } from '@playwright/test';

async function addTodo(page: Page, text: string) {
  const input = page.getByPlaceholder('What needs to be done?');
  await input.fill(text);
  await input.press('Enter');
}

test.beforeEach(async ({ page }) => {
  await page.goto('https://demo.playwright.dev/todomvc');
});

test('adds an item and clears the input', async ({ page }) => {
  await addTodo(page, 'buy milk');

  await expect(page.getByTestId('todo-title')).toHaveText(['buy milk']);
  await expect(page.getByPlaceholder('What needs to be done?')).toBeEmpty();
});

test('whitespace-only text is not added', async ({ page }) => {
  await addTodo(page, '   ');
  await expect(page.getByTestId('todo-item')).toHaveCount(0);
});

test('completing an item updates the counter and the Active filter', async ({ page }) => {
  await addTodo(page, 'buy milk');
  await addTodo(page, 'walk dog');

  await page.getByTestId('todo-item').first().getByRole('checkbox').check();

  await expect(page.getByTestId('todo-count')).toContainText('1 item left');   // TODO(verify): exact text
  await page.getByRole('link', { name: 'Active' }).click();
  await expect(page.getByTestId('todo-title')).toHaveText(['walk dog']);
});

test('deleting removes the item', async ({ page }) => {
  await addTodo(page, 'buy milk');

  await page.getByTestId('todo-item').hover();
  await page.getByRole('button', { name: 'Delete' }).click();               // TODO(verify): button name

  await expect(page.getByTestId('todo-item')).toHaveCount(0);
});

test('items survive a reload', async ({ page }) => {
  await addTodo(page, 'buy milk');
  await page.reload();
  await expect(page.getByTestId('todo-title')).toHaveText(['buy milk']);
});
```

**Does:** `addTodo` fills and presses Enter. `toHaveText([...])` on a multi-element locator compares the whole list in order and retries. `check()` ticks the checkbox and verifies it became checked. The delete button only appears on hover, so `hover()` runs first. Each test gets a new context, so local storage starts empty. **You see:** five passing tests. If the delete button name differs, the click fails with a strict-mode or not-found timeout error, and the trace would show the real name.

**Java (Selenium):**

```java
import static org.testng.Assert.assertEquals;

import java.util.List;
import org.openqa.selenium.By;
import org.openqa.selenium.Keys;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.interactions.Actions;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.testng.annotations.Test;

public class TodoTest extends BaseTest {
    private static final String URL = "https://demo.playwright.dev/todomvc";
    private final By items = By.cssSelector(".todo-list li");                 // TODO(verify): class names

    private void open() {
        driver.get(URL);
    }

    private void add(String text) {
        driver.findElement(By.cssSelector(".new-todo")).sendKeys(text, Keys.ENTER);
    }

    @Test
    public void addsAnItem() {
        open();
        add("buy milk");

        List<WebElement> rows = wait.until(ExpectedConditions.numberOfElementsToBe(items, 1));
        assertEquals(rows.get(0).getText(), "buy milk");
        assertEquals(driver.findElement(By.cssSelector(".new-todo")).getAttribute("value"), "");
    }

    @Test
    public void completingAnItemUpdatesCounter() {
        open();
        add("buy milk");
        add("walk dog");
        wait.until(ExpectedConditions.numberOfElementsToBe(items, 2));

        driver.findElements(items).get(0).findElement(By.cssSelector(".toggle")).click();

        wait.until(ExpectedConditions.textToBePresentInElementLocated(
            By.cssSelector(".todo-count"), "1 item left"));
    }

    @Test
    public void deletingRemovesTheItem() {
        open();
        add("buy milk");
        WebElement row = wait.until(ExpectedConditions.numberOfElementsToBe(items, 1)).get(0);

        new Actions(driver).moveToElement(row).perform();
        row.findElement(By.cssSelector(".destroy")).click();

        wait.until(ExpectedConditions.numberOfElementsToBe(items, 0));
    }
}
```

**Does:** `numberOfElementsToBe` polls until the list has exactly N rows and returns them, which avoids a separate "wait then find" step. `Actions.moveToElement` hovers so the hidden `.destroy` button becomes clickable. The counter is checked with a text wait, not by reading once. **You see:** three passing tests. If you click `.destroy` without hovering, Selenium throws `ElementNotInteractableException`.

**What they check:**
- You can assert a list in order, not one element at a time.
- You handle hover-only controls.
- You know a fresh browser context gives clean state, so no cleanup step is needed.
- You notice the whitespace boundary.

**Common mistakes:**
- `page.locator('.todo-list li').nth(0)` chains where `getByTestId` or `getByRole` read better and survive refactors.
- Asserting the count with `expect(await locator.count()).toBe(1)`: no retry, so it is timing dependent. Use `toHaveCount(1)`.
- Java: calling `findElements(items).get(0)` before the item exists, which throws `IndexOutOfBoundsException`.
- Sharing one browser across tests so items from test 1 leak into test 2.

---

### Drill 5: Delete with a confirmation dialog

**Task:** "Each row has a Delete button. It asks for confirmation, then shows a toast. Write tests."

**Say first:**
- Happy: Delete then Confirm removes the row and shows a "deleted" toast.
- Negative: Cancel keeps the row and closes the dialog.
- State: Escape closes the dialog and keeps the row.
- Variation: if it is a native `confirm()`, the dialog must be handled by code, not by a click.
- Level: whether the record is really gone is an API check; I would add a one-line API read-back after the UI delete.

**TypeScript (Playwright):**

```typescript
import { test, expect } from '@playwright/test';

test.describe('delete with confirmation', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/items');
  });

  test('confirming removes the row and shows a toast', async ({ page }) => {
    const rows = page.getByRole('row');
    await expect(rows.nth(1)).toBeVisible();          // row 0 is the header row
    const before = await rows.count();

    await page.getByRole('button', { name: 'Delete' }).first().click();
    const dialog = page.getByRole('dialog');
    await expect(dialog).toContainText('Delete this item?');           // TODO(verify): real text
    await dialog.getByRole('button', { name: 'Confirm' }).click();

    await expect(dialog).toBeHidden();
    await expect(rows).toHaveCount(before - 1);
    await expect(page.getByRole('status')).toContainText('deleted');   // TODO(verify): toast role
  });

  test('cancel keeps the row', async ({ page }) => {
    const rows = page.getByRole('row');
    await expect(rows.nth(1)).toBeVisible();
    const before = await rows.count();

    await page.getByRole('button', { name: 'Delete' }).first().click();
    await page.getByRole('dialog').getByRole('button', { name: 'Cancel' }).click();

    await expect(page.getByRole('dialog')).toBeHidden();
    await expect(rows).toHaveCount(before);
  });

  test('native confirm dialog is accepted by a handler', async ({ page }) => {
    page.once('dialog', dialog => dialog.accept());     // register BEFORE the click
    const rows = page.getByRole('row');
    await expect(rows.nth(1)).toBeVisible();
    const before = await rows.count();

    await page.getByRole('button', { name: 'Delete' }).first().click();
    await expect(rows).toHaveCount(before - 1);
  });
});
```

**Does:** the row count is read only after the first data row is visible. `getByRole('dialog')` finds a custom modal; `toBeHidden()` waits until it disappears. In the third test the `dialog` listener is registered before the click: Playwright auto-dismisses unhandled dialogs, so a late listener misses it and the delete never happens. **You see:** three passing tests when the page matches (the third applies only to an app that uses `confirm()`; TODO(verify) which kind your practice app uses, and drop the other test).

**Java (Selenium):**

```java
import static org.testng.Assert.assertEquals;
import static org.testng.Assert.assertTrue;

import org.openqa.selenium.By;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.testng.annotations.Test;

public class DeleteConfirmTest extends BaseTest {
    private final By rows = By.cssSelector("tbody tr");
    private final By deleteButton = By.cssSelector("tbody tr button.delete");   // TODO(verify)
    private final By dialog = By.cssSelector("[role='dialog']");

    private int rowCount() {
        wait.until(ExpectedConditions.presenceOfElementLocated(rows));
        return driver.findElements(rows).size();
    }

    @Test
    public void confirmRemovesTheRow() {
        driver.get(baseUrl + "/items");
        int before = rowCount();

        driver.findElements(deleteButton).get(0).click();
        WebElement modal = wait.until(ExpectedConditions.visibilityOfElementLocated(dialog));
        assertTrue(modal.getText().contains("Delete this item?"));
        modal.findElement(By.xpath(".//button[normalize-space()='Confirm']")).click();

        wait.until(ExpectedConditions.invisibilityOfElementLocated(dialog));
        wait.until(ExpectedConditions.numberOfElementsToBe(rows, before - 1));
    }

    @Test
    public void cancelKeepsTheRow() {
        driver.get(baseUrl + "/items");
        int before = rowCount();

        driver.findElements(deleteButton).get(0).click();
        WebElement modal = wait.until(ExpectedConditions.visibilityOfElementLocated(dialog));
        modal.findElement(By.xpath(".//button[normalize-space()='Cancel']")).click();

        wait.until(ExpectedConditions.invisibilityOfElementLocated(dialog));
        assertEquals(driver.findElements(rows).size(), before);
    }

    @Test
    public void nativeConfirmIsAccepted() {
        driver.get(baseUrl + "/items");
        int before = rowCount();

        driver.findElements(deleteButton).get(0).click();
        wait.until(ExpectedConditions.alertIsPresent()).accept();

        wait.until(ExpectedConditions.numberOfElementsToBe(rows, before - 1));
    }
}
```

**Does:** `rowCount()` waits for presence before counting. The modal is found once and the Confirm/Cancel buttons are searched inside it (the `.//` makes the XPath relative to the modal). `alertIsPresent()` returns the `Alert` object, so `.accept()` chains on it. **You see:** three tests (drop whichever kind of dialog your app does not use). Calling `driver.switchTo().alert()` before the alert opens throws `NoAlertPresentException`; the wait avoids that.

**What they check:**
- Cancel path tested, not just confirm.
- Dialog handling: custom modal versus native dialog, and the listener-before-click rule.
- Count compared before and after, not a hardcoded number.

**Common mistakes:**
- Registering `page.on('dialog')` after the click.
- Hardcoding "5 rows" so the test breaks when seed data changes.
- Asserting only the toast and not that the row is gone.
- XPath without `.//` that searches the whole page and clicks the wrong Confirm.

---

## If they ask you to level up

- **Page object:** move `login()` / `signUp()` and the locators into one class, tests call methods. See [Page Object Model](../../02_PLAYWRIGHT/02_FRAMEWORK/02_Page_Object_Model.md).
- **Fixture:** hand each test a ready page object or a logged-in page instead of repeating `beforeEach`. See [Fixtures](../../02_PLAYWRIGHT/02_FRAMEWORK/03_Fixtures.md) and [Authentication State](../../02_PLAYWRIGHT/02_FRAMEWORK/07_Authentication_State.md).
- **Test data:** unique per test (`uniqueEmail()`), created through an API call, cleaned up in a fixture teardown. See [Fixtures, Hooks and Auth Setup](../../02_PLAYWRIGHT/02_FRAMEWORK/12_Fixtures_Hooks_And_Auth_Setup_Practical.md).
- **Mock the outside world:** stub a payment or third-party call with `route.fulfill`. See [Network Mocking](../../02_PLAYWRIGHT/02_FRAMEWORK/08_Network_Mocking.md).
- **Locators and waits:** see [Locators](../../02_PLAYWRIGHT/01_BASICS/03_Locators.md), [Assertions](../../02_PLAYWRIGHT/01_BASICS/05_Assertions.md) and [Waiting Strategies](../../02_PLAYWRIGHT/01_BASICS/07_Waiting_Strategies.md).
