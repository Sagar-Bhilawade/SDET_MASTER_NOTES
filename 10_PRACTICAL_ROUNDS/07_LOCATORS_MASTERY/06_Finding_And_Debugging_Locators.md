# Finding and Debugging Locators: Drills

How to use: read the symptom, name the cause and the fix yourself in 1 minute, then compare. Strategy: [01](01_Locator_Strategy.md). Syntax: [CSS](02_CSS_Selectors_Complete.md), [XPath](03_XPath_Complete.md), [Playwright](04_Playwright_Locators.md), [Selenium](05_Selenium_Locators.md). Waiting problems: [Waiting strategies](../../02_PLAYWRIGHT/01_BASICS/07_Waiting_Strategies.md), [Selenium waits](../../03_SELENIUM_JAVA/01_SELENIUM_UI/03_Waits_And_Synchronization.md).

## Debug drills

### Drill 1: the locator matches 3 elements

**Symptom**: Playwright throws `strict mode violation: ... resolved to 3 elements`. In Selenium nothing fails: `findElement` returns the first match, and the test clicks the wrong element.

**Cause**: The locator is not unique (repeated rows, a hidden duplicate, a menu in the header and the footer).

**Fix**:
```typescript
// scope first, then locate inside
const row = page.getByRole('row').filter({ hasText: 'John' });
await row.getByRole('button', { name: 'Edit' }).click();
```
```java
// Selenium: verify the count before trusting findElement
List<WebElement> hits = driver.findElements(By.cssSelector(".row .edit"));
assertEquals(1, hits.size());
```
Check the count in DevTools with `$$('.row .edit').length`. Use `first()` or `nth()` only when the position is the requirement.

### Drill 2: zero matches, but the element is on screen

**Symptom**: `TimeoutError` / `NoSuchElementException` although you can see the element.

**Cause**: Run down this list in order: (1) the selector is wrong (check in the console), (2) the element is inside an iframe, (3) it is inside a shadow root, (4) it has not loaded yet, (5) text differs by case or whitespace, (6) you are on the wrong page or tab.

**Fix**: Verify first:
```javascript
$$('button.save')                          // CSS: array of matches
$x("//button[normalize-space()='Save']")   // XPath: array of matches
```
Zero here means the selector is wrong. Non-zero here but zero in the test means frame, shadow, timing or page. Do not rewrite the selector before this check.

### Drill 3: works locally, fails in CI

**Symptom**: Green on your machine, red in the pipeline with "element not found", "not visible" or "intercepts pointer events".

**Cause**: Common differences: a smaller headless viewport (the desktop menu collapses into a hamburger menu), different locale (text language and date formats), different test data, slower machine (timing), fonts or animations.

**Fix**: Pin the environment and capture evidence:
```typescript
// playwright.config.ts
use: { viewport: { width: 1280, height: 720 }, locale: 'en-US', trace: 'on-first-retry' }
```
```java
ChromeOptions o = new ChromeOptions();
o.addArguments("--window-size=1920,1080");   // headless default size is small
```
Open the trace (`npx playwright show-trace trace.zip`) to see the DOM at the failing step, and prefer test ids over copy-dependent text where the locale can change. [docs: trace-viewer, test-use-options]

### Drill 4: element inside an iframe

**Symptom**: The element is visible and the selector works in the page console, but the test cannot find it.

**HTML**
```html
<iframe id="pay-frame" src="/pay"></iframe>   <!-- the button is inside this document -->
```

**Cause**: An iframe is a separate document; locators on `page` / `driver` do not cross the boundary.

**Fix**:
```typescript
await page.frameLocator('#pay-frame').getByRole('button', { name: 'Pay' }).click();
```
```java
driver.switchTo().frame("pay-frame");            // id, name, index or WebElement
driver.findElement(By.cssSelector("button.pay")).click();
driver.switchTo().defaultContent();              // back to the top page; forgetting this breaks the next step
```
For nested frames chain `frameLocator` calls; in Selenium `switchTo().parentFrame()` goes up one level. [docs: playwright frames, selenium frames]

### Drill 5: element inside shadow DOM

**Symptom**: CSS works in the DevTools Elements panel but the test finds nothing, only for a web component.

**HTML**
```html
<my-card><!-- #shadow-root (open) --> <button class="buy">Buy</button> </my-card>
```

**Cause**: Content in a shadow root is encapsulated. Playwright CSS and `getBy*` locators pierce open shadow roots by default. Playwright XPath does not pierce shadow roots. Selenium needs the shadow root explicitly.

**Fix**:
```typescript
await page.locator('my-card').getByRole('button', { name: 'Buy' }).click();   // pierces open shadow
```
```java
SearchContext shadow = driver.findElement(By.cssSelector("my-card")).getShadowRoot();
shadow.findElement(By.cssSelector("button.buy")).click();   // CSS only inside the shadow root
```
Closed shadow roots are not reachable this way. TODO(verify): behaviour with closed shadow roots in Selenium 4. [docs: playwright locators#locate-in-shadow-dom, selenium shadow-root]

### Drill 6: the element is not there yet

**Symptom**: The locator is right in the console but fails right after a click or navigation; adding `sleep` "fixes" it.

**Cause**: A waiting problem, not a locator problem: the element renders after an API call.

**Fix**:
```typescript
await expect(page.getByRole('row', { name: /John/ })).toBeVisible();   // retries until the timeout
```
```java
new WebDriverWait(driver, Duration.ofSeconds(10))
    .until(ExpectedConditions.visibilityOfElementLocated(By.cssSelector("tr.john")));
```
Do not replace the wait with a retry loop around the find.

### Drill 7: text does not match (whitespace, case, nested tags)

**Symptom**: `//button[text()='Save']` or `getByText('save')` finds nothing or finds the wrong thing.

**HTML**
```html
<button>  Save <span>draft</span> </button>
```

**Cause**: Leading and trailing spaces and nested elements. `text()` only sees direct text nodes.

**Fix**: `//button[normalize-space()='Save draft']` (the whole string value, trimmed), or in Playwright `getByRole('button', { name: /save draft/i })`. Playwright `getByText` already normalises whitespace and is case-insensitive unless `exact: true`.

### Drill 8: hidden duplicate (desktop and mobile versions)

**Symptom**: The locator resolves to 2 elements, one of them invisible; clicks go to the hidden one or time out ("element is not visible").

**HTML**
```html
<nav class="desktop"><a href="/p">Products</a></nav>
<nav class="mobile" hidden><a href="/p">Products</a></nav>
```

**Cause**: Both versions are in the DOM; CSS hides one by viewport. Role queries skip hidden elements by default, but CSS and text locators do not.

**Fix**:
```typescript
await page.locator('a', { hasText: 'Products' }).filter({ visible: true }).click();
// or scope: page.locator('nav.desktop').getByRole('link', { name: 'Products' })
```
In Selenium filter with `isDisplayed()` over `findElements`, or scope with `nav.desktop a`.

### Drill 9: stale element (Selenium)

**Symptom**: `StaleElementReferenceException` after a refresh or AJAX update.

**Cause**: The stored `WebElement` points to a node that was removed and recreated.

**Fix**: Re-find after the change, or wait on a `By`: `wait.until(ExpectedConditions.elementToBeClickable(By.id("row-1")))`. Details: [05, drill 8](05_Selenium_Locators.md). Playwright has no equivalent because locators are re-resolved on every action.

### Drill 10: locator targets the wrong tab after a click

**Symptom**: After clicking a link that opens a new tab, the next locator times out.

**Cause**: `page` / `driver` still refers to the old tab.

**Fix**:
```typescript
const popupPromise = page.waitForEvent('popup');
await page.getByRole('link', { name: 'Terms' }).click();
const popup = await popupPromise;
await expect(popup.getByRole('heading', { name: 'Terms' })).toBeVisible();
```
```java
String original = driver.getWindowHandle();
// click, then:
for (String h : driver.getWindowHandles()) if (!h.equals(original)) driver.switchTo().window(h);
```

### Drill 11: dynamic id

**Symptom**: `#user-4f9a2-input` works once and never again.

**Cause**: The id is generated per load.

**Fix**: Stable part: `[id^='user-']` (CSS), `starts-with(@id,'user-')` (XPath); better a role, label or test id. See [02, drill 3](02_CSS_Selectors_Complete.md) and [03, drill 5](03_XPath_Complete.md).

## Tools

| Tool | What it gives you | How to use it |
|---|---|---|
| `npx playwright codegen <url>` | Records clicks and writes `getByRole` / `getByText` / `getByTestId` style locators; has a "Pick locator" button | Use to learn the suggested locator, then tidy it. [docs: codegen] |
| Playwright Inspector | Step through, pick a locator, see it highlighted | `npx playwright test --debug`, or `PWDEBUG=1`, or `await page.pause()` in a test. [docs: debug] |
| UI mode | Watch the DOM snapshot per step; pick a locator on the snapshot | `npx playwright test --ui`. [docs: test-ui-mode] |
| `locator.highlight()` | Highlights the matched elements in the page while you debug | `await page.getByRole('button').highlight();` [docs: api/class-locator] |
| `locator.count()` | Quick check of how many elements match | Snapshot only, does not wait |
| Trace viewer | DOM, network and locator actions after a failed run | `trace: 'on-first-retry'`, then `npx playwright show-trace`. [docs: trace-viewer] |
| Browser dev tools | `$$('css')`, `$x('xpath')` return all matches; `$0` is the selected node | Console tab (Chrome) |
| Elements panel search | `Ctrl+F` accepts CSS and XPath and shows "1 of N" | Fast uniqueness check |
| Console in debug mode | `playwright.locator('...')` and `playwright.selector($0)` in the browser console during an Inspector or `PWDEBUG=1` run | Try a Playwright locator live. TODO(verify): exact console API names in the current version |
| Selenium | Browser dev tools only (`$$`, `$x`), plus Selenium IDE to record | No built-in locator picker in the driver |
