# Playwright Locators: Drills

How to use: read the HTML and the task, write the locator yourself in 1 minute, then compare. Concepts (lazy, strict, priority order) are in [Locators basics](../../02_PLAYWRIGHT/01_BASICS/03_Locators.md); this file is only the drills. Strategy: [01](01_Locator_Strategy.md). Raw selectors: [CSS](02_CSS_Selectors_Complete.md), [XPath](03_XPath_Complete.md). Docs: [locators](https://playwright.dev/docs/locators).

## Drills

### Drill 1: role + name, and why `exact` matters

**HTML**
```html
<button>Save</button>
<button>Save draft</button>
```

**Task**: Click the Save button.

**Locator**: `page.getByRole('button', { name: 'Save', exact: true })`

**Does / You see**: `exact: true` matches only the button whose accessible name is exactly "Save": one element. Without it, `name: 'Save'` is a case-insensitive substring match and hits both buttons, so the click fails with a strict mode violation.

**Why not the alternative**: `getByRole('button', { name: 'Save' }).first()` hides the ambiguity and picks by order.

**What they check**: Name matching is substring by default; strict mode is a feature.

### Drill 2: label, placeholder, checkbox

**HTML**
```html
<label for="em">Email</label>
<input id="em" placeholder="name@example.com">
<label><input type="checkbox"> Remember me</label>
```

**Task**: Fill the email, then tick Remember me.

**Locator**: `page.getByLabel('Email')`; `page.getByRole('checkbox', { name: 'Remember me' })`

**Does / You see**: `getByLabel('Email')` resolves the `<input id="em">` through the `for` link. The checkbox's accessible name comes from its wrapping label: "Remember me". `page.getByPlaceholder('name@example.com')` also finds the first input.

**Why not the alternative**: `getByPlaceholder` is a fallback; placeholder text is not an accessible name and disappears while typing.

**What they check**: Form-field locators and the checkbox role.

### Drill 3: text locator over-matching

**HTML**
```html
<p>Order placed</p>
<button>Place order</button>
```

**Task**: Assert the confirmation message is visible.

**Locator**: `await expect(page.getByText('Order placed', { exact: true })).toBeVisible()`

**Does / You see**: Matches only the `<p>`. `getByText('order')` would match both elements (substring, case-insensitive), so using it with an action would be a strict mode violation.

**Why not the alternative**: `getByText('Place order')` for the button works, but `getByRole('button', { name: 'Place order' })` says what the element is.

**What they check**: Text is for non-interactive content; use role for controls.

### Drill 4: alt text and title

**HTML**
```html
<img src="logo.png" alt="Company logo">
<button title="Close">x</button>
```

**Task**: Locate the logo and the close button.

**Locator**: `page.getByAltText('Company logo')`; `page.getByTitle('Close')`

**Does / You see**: The image, then the button. `getByRole('button', { name: 'Close' })` would NOT find the button: its accessible name comes from its content ("x"), and `title` is only a fallback when there is no content.

**Why not the alternative**: Fix the markup with `aria-label="Close"`, then `getByRole` works.

**What they check**: You understand accessible-name computation, not just the API list.

### Drill 5: test id and custom attribute

**HTML**
```html
<button data-testid="login-button">Go</button>
<button data-pw="logout">Out</button>
```

**Task**: Locate both.

**Locator**: `page.getByTestId('login-button')`; for the second, set `use: { testIdAttribute: 'data-pw' }` in `playwright.config.ts`, then `page.getByTestId('logout')`

**Does / You see**: By default `getByTestId` reads `data-testid`; the config option changes the attribute for the whole run, so the first locator would then stop working.

**Why not the alternative**: `locator('[data-pw="logout"]')` works without config, but `getByTestId` states the contract.

**What they check**: The default attribute and how to change it.

### Drill 6: click a button in the row for John

**HTML**
```html
<table>
  <tr><th>Name</th><th></th></tr>
  <tr><td>John</td><td><button>Edit</button></td></tr>
  <tr><td>Jane</td><td><button>Edit</button></td></tr>
</table>
```

**Task**: Click Edit for John.

**Locator**: `page.getByRole('row').filter({ hasText: 'John' }).getByRole('button', { name: 'Edit' })`

**Does / You see**: `getByRole('row')` returns three rows (header included); `filter({ hasText: 'John' })` keeps the John row; the chained `getByRole('button')` finds its single Edit button. One click.

**Why not the alternative**: `getByRole('button', { name: 'Edit' }).first()` happens to work today and breaks when order changes. `hasText` is a substring match, so a "Johnny" row would also pass; to be exact use `filter({ has: page.getByRole('cell', { name: 'John', exact: true }) })`.

**What they check**: Scope by content, then locate inside. The Playwright answer to the XPath row pattern.

### Drill 7: the four filters

**HTML**
```html
<ul>
  <li><h3>Phone</h3> <span>In stock</span> <button>Buy</button></li>
  <li><h3>Tablet</h3> <span>Out of stock</span> <button>Buy</button></li>
  <li><h3>Watch</h3> <span>In stock</span> <button>Buy</button></li>
</ul>
```

**Task**: Click Buy on the Watch item; then list the items that are not out of stock.

**Locator**: `page.getByRole('listitem').filter({ has: page.getByRole('heading', { name: 'Watch' }) }).getByRole('button', { name: 'Buy' })`; `page.getByRole('listitem').filter({ hasNotText: 'Out of stock' })`

**Does / You see**: The first narrows to the Watch item (it has a Watch heading) and clicks its single Buy. The second leaves Phone and Watch (2 items), so acting on it directly would be a strict mode violation; add another filter or use `toHaveCount(2)`. The four filter keys are `hasText`, `hasNotText`, `has`, `hasNot`.

**Why not the alternative**: `filter({ hasText: 'In stock' })` is not a safe opposite: "Out of stock" contains "stock", and a loose `hasText: 'stock'` matches all three items.

**What they check**: `has`/`hasNot`/`hasText`/`hasNotText` and that filter chains narrow step by step.

### Drill 8: `and`, `or`

**HTML**
```html
<button title="Subscribe">Join</button>
<button title="Share">Share</button>
<div role="dialog">Confirm security settings</div>
```

**Task**: Locate the button that is both a button and titled Subscribe; assert that either the New button or the dialog appears.

**Locator**: `page.getByRole('button').and(page.getByTitle('Subscribe'))`; `await expect(newButton.or(dialog).first()).toBeVisible()`

**Does / You see**: `and` requires one element satisfying both: the first button. `or` matches either; if both exist at once the combined locator resolves to two elements, so add `.first()` or handle it deliberately.

**Why not the alternative**: Two sequential `isVisible()` checks race with page loading and do not wait.

**What they check**: Locator operators; `or` and strictness.

### Drill 9: first, last, nth (0-based)

**HTML**
```html
<ul><li>apple</li><li>banana</li><li>orange</li></ul>
```

**Task**: Click banana by position; then assert the full list.

**Locator**: `page.getByRole('listitem').nth(1)`; `await expect(page.getByRole('listitem')).toHaveText(['apple', 'banana', 'orange'])`

**Does / You see**: `nth(1)` is the second item, banana (0-based; XPath `[2]` is the same item). `toHaveText([...])` checks the whole list in order and retries until the assertion timeout. `toHaveCount(3)` checks the size.

**Why not the alternative**: `.first()` / `.nth()` are acceptable only when position is the requirement; to pick by content use `filter({ hasText: 'banana' })`, which survives reordering.

**What they check**: 0-based vs XPath 1-based, and list assertions.

### Drill 10: scope to a dialog

**HTML**
```html
<button>Delete</button>
<div role="dialog" aria-label="Confirm delete">
  <button>Delete</button>
  <button>Cancel</button>
</div>
```

**Task**: Click Delete inside the dialog.

**Locator**: `page.getByRole('dialog', { name: 'Confirm delete' }).getByRole('button', { name: 'Delete' })`

**Does / You see**: The dialog gets its accessible name from `aria-label`; chaining then finds one Delete button. `page.getByRole('button', { name: 'Delete' })` alone resolves to two elements and throws `strict mode violation: ... resolved to 2 elements`.

**Why not the alternative**: `.last()` depends on DOM order and breaks if the dialog is rendered first.

**What they check**: You fix strict mode violations by scoping.

### Drill 11: lazy locators, `count()` vs `toHaveCount`

**HTML**
```html
<ul id="results"></ul>
<!-- items are added 1 second after load -->
```

**Task**: Check that three results appear.

**Locator**: `await expect(page.locator('#results li')).toHaveCount(3)`

**Does / You see**: The locator is only a description, re-resolved on every check; the assertion retries until 3 items exist or the timeout hits. `expect(await locator.count()).toBe(3)` reads once: it can return 0 before the items render and fail.

**Why not the alternative**: `await locator.count()` is a snapshot, not a wait.

**What they check**: Lazy resolution, auto-retrying (web-first) assertions, and why there is no stale-element exception.

### Drill 12: role options (`level`, `checked`, hidden)

**HTML**
```html
<h1>Dashboard</h1>
<h2>Dashboard stats</h2>
<input type="checkbox" checked aria-label="Terms">
<button hidden>Secret</button>
```

**Task**: Locate the top-level heading, the checked Terms box, and the hidden button.

**Locator**: `page.getByRole('heading', { name: 'Dashboard', level: 1 })`; `page.getByRole('checkbox', { name: 'Terms', checked: true })`; `page.getByRole('button', { name: 'Secret', includeHidden: true })`

**Does / You see**: The `<h1>` only (the `<h2>` has level 2); the Terms checkbox; the hidden button. Without `includeHidden: true`, role queries skip elements hidden from the accessibility tree, so `getByRole('button', { name: 'Secret' })` finds nothing.

**Why not the alternative**: `getByText('Dashboard')` matches both headings.

**What they check**: `level`, `checked`, `includeHidden` options and that role queries ignore hidden elements by default.

### Drill 13: text matching variants

**HTML**
```html
<button>Submit</button>
<button>Submit form</button>
```

**Task**: Click the plain Submit button in three different ways.

**Locator**: `page.getByText('Submit', { exact: true })`; `page.getByText(/^Submit$/)`; `page.locator('button', { hasText: /^Submit$/ })`

**Does / You see**: All three match only the first button. `getByText('Submit')` (substring) matches both and fails on click. For case-insensitive regex add the flag: `/^submit$/i`.

**Why not the alternative**: `getByRole('button', { name: 'Submit', exact: true })` is the preferred form for a control.

**What they check**: exact, regex, and `locator(css, { hasText })`.

### Drill 14: CSS and XPath escape hatches

**HTML**
```html
<table><tbody>
  <tr><td>John</td><td><button>Edit</button></td></tr>
</tbody></table>
<div class="legacy-widget" data-x="1"></div>
```

**Task**: Locate the legacy widget and the Edit button with raw selectors.

**Locator**: `page.locator('div.legacy-widget[data-x="1"]')`; `page.locator("xpath=//td[normalize-space()='John']/following-sibling::td//button")`

**Does / You see**: The div; John's Edit button. CSS and `xpath=` engines are the fallback when no role, label, text or test id is available.

**Why not the alternative**: Reach for these last; `getByRole('row').filter(...)` does the second one more readably.

**What they check**: You know the fallback exists and that XPath does not pierce shadow roots (see [06](06_Finding_And_Debugging_Locators.md)).

## Cheat table

| Need | Playwright |
|---|---|
| role + name | `getByRole('button', { name: 'Save', exact: true })` |
| role options | `level`, `checked`, `pressed`, `expanded`, `selected`, `disabled`, `includeHidden` |
| label / placeholder | `getByLabel('Email')` / `getByPlaceholder('...')` |
| text | `getByText('x')` (substring, case-insensitive), `{ exact: true }`, `/regex/i` |
| alt / title / test id | `getByAltText` / `getByTitle` / `getByTestId` (`testIdAttribute` to change) |
| css / xpath | `locator('css=...')`, `locator('xpath=...')` or just `locator('...')` |
| chain | `parent.getByRole(...)`, `parent.locator(...)` |
| filter | `filter({ hasText, hasNotText, has, hasNot, visible })` |
| combine | `a.and(b)`, `a.or(b)` |
| position | `first()`, `last()`, `nth(0)` (0-based) |
| list asserts | `toHaveCount(n)`, `toHaveText([...])` |
| strict mode | action on several matches throws `strict mode violation ... resolved to N elements` |
| frame / shadow | `frameLocator(...)`; CSS and getBy* pierce open shadow DOM, see [06](06_Finding_And_Debugging_Locators.md) |
