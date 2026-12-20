# Locator Strategy: Drill

How to use: read each question, say the answer out loud in about a minute, then compare. Syntax drills live in the sibling files: [CSS](02_CSS_Selectors_Complete.md), [XPath](03_XPath_Complete.md), [Playwright](04_Playwright_Locators.md), [Selenium](05_Selenium_Locators.md), [debugging](06_Finding_And_Debugging_Locators.md). The Playwright API itself is in [Locators basics](../../02_PLAYWRIGHT/01_BASICS/03_Locators.md); this file only decides which locator to pick.

## Priority order

Pick the highest row that gives one stable, readable match. Rule of thumb: locate by what the element is to a user (role, label, text), not by where it sits in the DOM.

| # | Playwright | Selenium (Java) equivalent | Use when | Trade-off |
|---|---|---|---|---|
| 1 | `getByRole('button', { name: 'Save' })` | No built-in role locator in `By`. Closest: `By.cssSelector("button[aria-label='Save']")` or `By.xpath("//button[normalize-space()='Save']")`. TODO(verify): no by-role locator in the Selenium 4 `By` class | Buttons, links, headings, checkboxes, dialogs | Needs accessible markup (a missing name is an accessibility bug too) |
| 2 | `getByLabel('Email')` | `By.xpath("//label[normalize-space()='Email']/following-sibling::input")` or `By.id` read from the label's `for` | Form fields with a visible label | Breaks if label text is reworded or localised |
| 3 | `getByPlaceholder('name@example.com')` | `By.cssSelector("input[placeholder='name@example.com']")` | Inputs with no label | Placeholder is not an accessible name; copy changes break it |
| 4 | `getByText('Order placed')` | `By.xpath("//*[normalize-space()='Order placed']")`; `By.linkText` for anchors only | Non-interactive text, messages | Wording and language changes break it |
| 5 | `getByTestId('login-button')` | `By.cssSelector("[data-testid='login-button']")` | No good role/text hook, dynamic or duplicated text | Markup that exists only for tests; needs dev agreement |
| 6 | `locator('#email')` | `By.id("email")`, `By.name("email")` | Stable, meaningful id or name | Generated ids (`user-4f9a2`) are not stable |
| 7 | `locator('.modal button.confirm')` | `By.cssSelector(".modal button.confirm")` | Scoping, attribute patterns, structure | Tied to classes and DOM shape |
| 8 | `locator('//tr[td[.="John"]]/td[3]')` | `By.xpath("//tr[td[.='John']]/td[3]")` | Upward or sideways traversal, text match where nothing else works | Most powerful, most brittle; never absolute `/html/body/...` |

## Decision drill

### Q1. When do you add `data-testid`?

**Answer**
When no role, label or text hook is unique and stable: icon-only buttons, repeated cards, dynamic or localised text. Agree it with developers as a contract, so it changes only on purpose. Trade-off: markup that exists only for tests, which some teams resist.

### Q2. CSS or XPath?

**Answer**
CSS by default: shorter, readable, the common case. XPath only for the two things CSS cannot do: match by text content and walk up or sideways (`parent::`, `ancestor::`, `following-sibling::`). Newer CSS has `:has()` for parent-style selection, and Playwright has `filter({ hasText })`, which removes most XPath need there. In Selenium, XPath is still the fallback for text.

### Q3. How do you handle dynamic ids?

**Answer**
Do not match the whole id. Match the stable part: CSS `[id^='user-']`, `[id$='-input']`, `[id*='user']`, or XPath `starts-with(@id,'user-')`. Better: a role, label or test id that does not depend on the id at all. XPath 1.0 in browsers has no `ends-with`, see [XPath drill 6](03_XPath_Complete.md).

### Q4. The same "Edit" button appears in every row. How do you click one?

**Answer**
Find the row by its content, then the button inside it: Playwright `getByRole('row').filter({ hasText: 'John' }).getByRole('button', { name: 'Edit' })`; XPath `//tr[td[normalize-space()='John']]//button`. Never `tr[4]`: row order changes.

### Q5. A locator matches several elements. Is `.first()` fine?

**Answer**
Not as the first fix. Playwright throws a strict mode violation on purpose; Selenium `findElement` silently takes the first match, which hides the bug. Narrow the locator: scope to the row, card or dialog, add `exact: true`, or add a test id. Use `first()` or `nth()` only when position is the requirement (note: `nth()` is 0-based in Playwright, XPath `[n]` is 1-based).
