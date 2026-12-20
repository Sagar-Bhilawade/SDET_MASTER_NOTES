# Selenium Locators (Java, Selenium 4): Drills

How to use: read the HTML and the task, write the Java `By` yourself in 1 minute, then compare. All forms are Selenium 4 style: `driver.findElement(By...)`, `Duration` in waits. The old `driver.findElementByXPath(...)` / `findElementById(...)` family was deprecated in 3.x and removed in 4; do not write it. Strategy: [01](01_Locator_Strategy.md). Selector syntax: [CSS](02_CSS_Selectors_Complete.md), [XPath](03_XPath_Complete.md). Playwright contrast: [04](04_Playwright_Locators.md). Docs: [selenium.dev locators](https://www.selenium.dev/documentation/webdriver/elements/locators/).

## Drills

### Drill 1: id and name

**HTML**
```html
<input id="email" name="email">
<input name="phone">
```

**Task**: Locate the first input by id, and the second by name.

**Locator**: `driver.findElement(By.id("email"))`; `driver.findElement(By.name("phone"))`

**Does / You see**: One `WebElement` each (the first, and the second input). `By.id("email")` returns the first element, even though the second has no id.

**Why not the alternative**: `By.tagName("input")` returns the first input only, and is not unique.

**What they check**: Priority in Selenium: id, name, cssSelector, xpath.

### Drill 2: `By.className` takes one class only

**HTML**
```html
<button class="btn btn-primary active">Save</button>
```

**Task**: Locate the button using the classes `btn` and `active`.

**Locator**: `driver.findElement(By.cssSelector("button.btn.active"))`

**Does / You see**: Matches the button. `By.className("btn active")` throws `InvalidSelectorException` (compound class names not permitted), because a space would mean two classes. `By.className("active")` alone works. TODO(verify): exact exception message text.

**Why not the alternative**: `By.className("btn-primary")` works but ties the test to a styling class.

**What they check**: The single-class gotcha and the CSS fallback.

### Drill 3: link text and partial link text

**HTML**
```html
<a href="/forgot">Forgot password?</a>
<a href="/user">Forgot username</a>
<button>Forgot</button>
```

**Task**: Locate the password link, then the first link whose text starts with Forgot.

**Locator**: `By.linkText("Forgot password?")`; `By.partialLinkText("Forgot")`

**Does / You see**: `linkText` is an exact match on anchor text: the first anchor. `partialLinkText("Forgot")` matches both anchors; `findElement` returns the first (password link); the `<button>` is never considered, because both strategies apply to `<a>` only. `By.linkText("Forgot")` throws `NoSuchElementException` (exact, no match).

**Why not the alternative**: For a button, use `By.xpath("//button[normalize-space()='Forgot']")`; CSS has no text selector.

**What they check**: Anchors only, exact vs partial.

### Drill 4: tagName and a list

**HTML**
```html
<ul>
  <li class="item">A</li>
  <li class="item">B</li>
  <li class="item">C</li>
</ul>
```

**Task**: Get all items and count them.

**Locator**: `List<WebElement> items = driver.findElements(By.cssSelector("ul > li.item"));` then `items.size()`

**Does / You see**: A list of 3 elements. `By.tagName("li")` also returns 3 here but is too broad on a real page.

**Why not the alternative**: `findElement` returns only the first.

**What they check**: `findElements` for collections.

### Drill 5: presence check without try/catch

**HTML**
```html
<div id="banner">Promo</div>
```

**Task**: Check whether an element with id `error` exists, without failing the test.

**Locator**: `boolean exists = !driver.findElements(By.id("error")).isEmpty();`

**Does / You see**: `findElements` returns an empty list (it never throws), so `exists` is `false` here. `findElement(By.id("error"))` would throw `NoSuchElementException`. For "not there yet" cases wait explicitly instead of polling this.

**Why not the alternative**: try/catch around `findElement` works, but uses an exception for control flow.

**What they check**: findElement vs findElements, and the presence pattern.

### Drill 6: scoping in a row; the `.//` gotcha

**HTML**
```html
<tr id="r1"><td>John</td><td><button>Edit</button></td></tr>
<tr id="r2"><td>Jane</td><td><button>Edit</button></td></tr>
```

**Task**: Click Edit inside row `r2`.

**Locator**:
```java
WebElement row = driver.findElement(By.id("r2"));
row.findElement(By.xpath(".//button[normalize-space()='Edit']")).click();
```

**Does / You see**: `.//button` searches inside `r2` only: Jane's Edit. `row.findElement(By.xpath("//button"))` still searches from the document root, so it returns John's button, which is a silent wrong click.

**Why not the alternative**: `row.findElement(By.tagName("button"))` or `By.cssSelector("button")` also scopes correctly; only the leading `//` is a trap.

**What they check**: XPath leading `//` is absolute even from an element.

### Drill 7: chaining and any-of

**HTML**
```html
<div id="page"><button class="confirm">Confirm</button></div>
<div id="modal"><button class="confirm">Confirm</button></div>
```

**Task**: Locate the Confirm button inside `#modal` with a single `By`.

**Locator**: `new ByChained(By.id("modal"), By.cssSelector(".confirm"))` (from `org.openqa.selenium.support.pagefactory`). The CSS one-liner is `By.cssSelector("#modal .confirm")`.

**Does / You see**: `ByChained` finds `#modal`, then searches inside it: the modal's button. `new ByAll(By.id("a"), By.id("b"))` is an OR: elements matching any of the locators.

**Why not the alternative**: The single CSS selector is shorter; `ByChained` helps when the two parts need different strategies (id then xpath).

**What they check**: Composite locators exist.

### Drill 8: stale element

**HTML**
```html
<table id="grid"><tr id="row-1"><td>John</td></tr></table>
<!-- after clicking Refresh, the whole table is re-rendered by AJAX -->
```

**Task**: Click a row after the grid has refreshed, without a `StaleElementReferenceException`.

**Locator**:
```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
wait.until(ExpectedConditions.elementToBeClickable(By.id("row-1"))).click();
```

**Does / You see**: `elementToBeClickable(By)` re-finds the element on each poll, so it gets the new node. A `WebElement row = driver.findElement(By.id("row-1"))` stored before the refresh points to a node that is gone; `row.click()` throws `StaleElementReferenceException`. Alternatives: re-find after the change, or `ExpectedConditions.refreshed(ExpectedConditions.elementToBeClickable(By.id("row-1")))`; `ExpectedConditions.stalenessOf(oldRow)` waits for the old node to go away first.

**Why not the alternative**: `Thread.sleep` + the old reference still fails; and `elementToBeClickable(WebElement)` re-uses the stale reference.

**What they check**: Cause (a reference to a re-rendered node) and the fix. Contrast: Playwright locators are lazy and re-resolve each action.

### Drill 9: Selenium 4 relative locators

**HTML** (laid out top to bottom: the label, then the email input, then the phone input)
```html
<label id="email-lbl">Email</label>
<input id="email">
<input id="phone">
```

**Task**: Locate the input directly below the Email label.

**Locator**:
```java
import static org.openqa.selenium.support.locators.RelativeLocator.with;
driver.findElement(with(By.tagName("input")).below(By.id("email-lbl")));
```

**Does / You see**: Both inputs are below the label; Selenium orders matches by proximity to the anchor, so the closest (`#email`) is returned by `findElement`. TODO(verify): the proximity ordering. Other methods: `above`, `toLeftOf`, `toRightOf`, `near` (default 50 px).

**Why not the alternative**: It depends on the rendered layout, so a responsive reflow breaks it; prefer a stable id or label XPath.

**What they check**: Selenium 4 currency, and knowing it is position-based and brittle.

### Drill 10: PageFactory

**HTML**
```html
<input id="email">
<button class="login">Login</button>
```

**Task**: Declare both elements in a page object.

**Locator**:
```java
public class LoginPage {
    @FindBy(id = "email")          private WebElement email;
    @FindBy(css = "button.login")  private WebElement loginBtn;
    public LoginPage(WebDriver driver) { PageFactory.initElements(driver, this); }
}
```

**Does / You see**: Each field is a lazy proxy: the element is located when first used, and each call re-locates it, unless you add `@CacheLookup` (which brings stale-element risk back). `@FindBys` is AND-chain (like `ByChained`), `@FindAll` is OR (like `ByAll`).

**Why not the alternative**: Plain `By` constants in the page class are more explicit and easier to debug; the proxies hide what is happening.

**What they check**: `@FindBy` is lazy, and you know its trade-off.

### Drill 11: text, no CSS option

**HTML**
```html
<button>Submit</button>
<button> Submit form </button>
```

**Task**: Locate the exact "Submit" button.

**Locator**: `By.xpath("//button[normalize-space()='Submit']")`

**Does / You see**: Matches only the first button (`normalize-space()` trims the second button's text to "Submit form", which does not equal "Submit"). `By.cssSelector` has no text matching.

**Why not the alternative**: `By.xpath("//button[contains(.,'Submit')]")` matches both.

**What they check**: Text lookup is XPath in Selenium (see [03](03_XPath_Complete.md)).

## Cheat table

| Need | Java |
|---|---|
| id / name | `By.id("x")` / `By.name("x")` |
| single class | `By.className("x")` (one class only) |
| tag | `By.tagName("input")` |
| link | `By.linkText("Exact")` / `By.partialLinkText("Part")` (anchors only) |
| CSS / XPath | `By.cssSelector("...")` / `By.xpath("...")` |
| one / many | `findElement` (throws `NoSuchElementException`) / `findElements` (empty list) |
| scope inside element | `el.findElement(By.xpath(".//x"))` (leading `.`) |
| composite | `new ByChained(a, b)` (inside), `new ByAll(a, b)` (any) |
| relative | `with(By.tagName("input")).below(By.id("x"))`; `above`, `toLeftOf`, `toRightOf`, `near` |
| explicit wait | `new WebDriverWait(driver, Duration.ofSeconds(10))` + `ExpectedConditions` |
| stale | re-find, `refreshed(...)`, `stalenessOf(el)` |
| frames / shadow | see [06](06_Finding_And_Debugging_Locators.md) |
| outdated, do not write | `findElementByXPath`, `findElementById` (removed in 4); `new WebDriverWait(driver, 10)` with a plain number (deprecated in 4, use `Duration`) |
