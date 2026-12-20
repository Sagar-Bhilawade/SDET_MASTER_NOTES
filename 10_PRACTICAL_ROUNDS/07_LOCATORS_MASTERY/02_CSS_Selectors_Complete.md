# CSS Selectors: Drills

How to use: read the HTML and the task, write the selector yourself in 1 minute, then compare. The selector works the same in Playwright (`page.locator('...')`) and Selenium (`By.cssSelector("...")`; in Java, double quotes inside the string need escaping, so keep single quotes in the selector). Strategy: [01](01_Locator_Strategy.md). Text matching and upward traversal are [XPath](03_XPath_Complete.md) territory.

## Drills

### Drill 1: classes (tag + several classes)

**HTML**
```html
<form id="login-form" class="card">
  <input class="form-control error" name="email">
  <button class="btn btn-primary active">Sign in</button>
</form>
```

**Task**: Locate the Sign in button using two of its classes.

**Locator**: `button.btn.active`

**Does / You see**: Matches the `<button>`: its class list is the tokens `btn`, `btn-primary`, `active`, and `.btn.active` requires both tokens (no space between the dots).

**Why not the alternative**: `[class='btn active']` compares the whole attribute string `btn btn-primary active`, so it matches nothing. Also, `.btn-primary` is styling; a designer rename breaks it.

**What they check**: You know `.a.b` means both classes on one element, and `.a .b` (with a space) means descendant.

### Drill 2: attribute selectors, the test id

**HTML**
```html
<input name="email" type="text" data-testid="login-email">
<input name="phone" type="text">
<button type="submit" disabled>Pay</button>
```

**Task**: Locate the email input, then the disabled button.

**Locator**: `[data-testid='login-email']` (or `input[name='email']`); `button[disabled]`

**Does / You see**: The first matches only the first `<input>`. `[disabled]` matches any element that has the attribute, whatever its value, so it matches the Pay button.

**Why not the alternative**: `input[type='text']` matches both inputs, so it is not unique.

**What they check**: You use attribute selectors, not just `#id` and `.class`, and know a test id is the cleanest hook.

### Drill 3: dynamic ids, starts-with / ends-with / contains

**HTML**
```html
<input id="user-4f9a2-input" name="email">
<input id="user-77b1c-input" name="phone">
<input id="pwd-1" name="password">
```

**Task**: Locate the phone input although the middle of its id changes on every load.

**Locator**: `[id^='user-'][name='phone']` (alternatives: `[id$='-input']`, `[id*='user']`)

**Does / You see**: `^=` is starts-with, `$=` ends-with, `*=` contains. `[id^='user-']` matches the first two inputs; adding `[name='phone']` narrows to the second. `[id^='user-'][id$='-input']` alone would still match both.

**Why not the alternative**: `#user-77b1c-input` breaks on the next load.

**What they check**: The standard answer to "how do you handle dynamic ids".

### Drill 4: word match `~=`, language match `|=`, and the `*=` trap

**HTML**
```html
<li class="tab active">Home</li>
<li class="tab inactive">Docs</li>
<li class="tab-active-x">Misc</li>
<p lang="en-GB">Hi</p>
<p lang="english">Hello</p>
```

**Task**: Locate only the active tab, and only the British English paragraph.

**Locator**: `li[class~='active']`; `p[lang|='en']`

**Does / You see**: `~=` matches a whole space-separated word: only "Home" has the token `active`. `[class*='active']` would also match "Docs" (because `inactive` contains `active`) and "Misc". `|=` matches the value `en` or `en-` plus anything, so it matches `en-GB` but not `english`.

**Why not the alternative**: `li.active` also works here; `*=` is the one that over-matches.

**What they check**: You know the substring operator is greedy and `~=` is token-exact.

### Drill 5: descendant vs direct child

**HTML**
```html
<ul class="menu">
  <li>Home</li>
  <li>Products
    <ul class="sub"><li>Phones</li></ul>
  </li>
</ul>
```

**Task**: Locate only the top-level menu items.

**Locator**: `.menu > li`

**Does / You see**: `>` is direct child: matches "Home" and "Products" (2 elements). `.menu li` (descendant) matches 3, including "Phones".

**Why not the alternative**: The space combinator reaches any depth, so the nested item sneaks in.

**What they check**: `>` vs space.

### Drill 6: sibling combinators

**HTML**
```html
<label for="email">Email</label>
<input id="email">
<small>Required</small>
<input id="phone">
```

**Task**: Locate the input immediately after the Email label.

**Locator**: `label[for='email'] + input`

**Does / You see**: `+` matches the element directly after: `#email`. `label ~ input` (general sibling) matches both inputs. `label + small` matches nothing, because `<input>` sits between them.

**Why not the alternative**: `~` over-matches; a plain `input` matches both inputs.

**What they check**: Adjacent (`+`) vs general (`~`) sibling.

### Drill 7: `:nth-child` vs `:nth-of-type`

**HTML**
```html
<div class="box"><p>A</p><span>B</span><p>C</p></div>
```

**Task**: Locate the second paragraph.

**Locator**: `.box p:nth-of-type(2)`

**Does / You see**: Matches `<p>C</p>` (second `p` among its siblings). `.box p:nth-child(2)` matches nothing: child 2 is the `<span>`, and it is not a `p`. `.box p:nth-child(3)` also matches C.

**Why not the alternative**: `nth-child` counts all siblings regardless of tag; `nth-of-type` counts only that tag.

**What they check**: The classic confusion. Also say position-based selectors are brittle: order changes break them.

### Drill 8: second data row of a table

**HTML**
```html
<table>
  <thead><tr><th>Name</th><th></th></tr></thead>
  <tbody>
    <tr><td>Ann</td><td><button class="save">Save</button></td></tr>
    <tr><td>Bob</td><td><button class="save">Save</button></td></tr>
  </tbody>
</table>
```

**Task**: Locate Save in the second data row.

**Locator**: `tbody tr:nth-child(2) button.save`

**Does / You see**: `tbody tr:nth-child(2)` is Bob's row (the header row lives in `thead`, a different parent). Result: Bob's Save button. Without `tbody` in the selector, `tr:nth-child(2)` still matches only Bob's row here, but only because `thead` has a single `tr`.

**Why not the alternative**: `button.save` matches both rows. Positional is a last resort; if the row has a name, use XPath `//tr[td[.='Bob']]//button` or Playwright `getByRole('row').filter({ hasText: 'Bob' })`.

**What they check**: You scope by section and know nth-child counts within one parent.

### Drill 9: state pseudo-classes and `:not`

**HTML**
```html
<input type="checkbox" id="a" checked>
<input type="checkbox" id="b">
<button disabled>Pay</button>
<button>Back</button>
```

**Task**: Locate the checked box, then the enabled button.

**Locator**: `input[type='checkbox']:checked`; `button:not([disabled])` (same result as `button:enabled`)

**Does / You see**: First: `#a`. Second: the Back button (Pay has `disabled`). `:checked` reflects the live state (after a user ticks `#b`, `#b` matches too), whereas `[checked]` only reflects the attribute in the markup.

**Why not the alternative**: `[checked]` reads the HTML attribute, not the current state.

**What they check**: `:checked` / `:enabled` / `:disabled` / `:not()`.

### Drill 10: `:has()`, the parent selector

**HTML**
```html
<div class="card"><h3>Pro</h3><span class="badge">Sale</span><button>Buy</button></div>
<div class="card"><h3>Free</h3><button>Buy</button></div>
```

**Task**: Locate Buy in the card that has a Sale badge.

**Locator**: `.card:has(.badge) button`
Playwright wrapper: `page.locator('.card', { has: page.locator('.badge') }).getByRole('button', { name: 'Buy' })`

**Does / You see**: `.card:has(.badge)` selects the first card (selected by its descendant); the trailing `button` picks its Buy. The second card's button is excluded.

**Why not the alternative**: Classic CSS cannot go up to a parent, and `:has()` support depends on the browser version, so for Selenium on older browsers fall back to XPath `//div[@class='card'][.//span[@class='badge']]//button`. TODO(verify): the minimum browser versions that ship `:has()`.

**What they check**: You know CSS now has a parent selector but do not rely on it blindly.

### Drill 11: CSS cannot select by text

**HTML** (same as drill 10)
```html
<div class="card"><h3>Pro</h3><span class="badge">Sale</span><button>Buy</button></div>
<div class="card"><h3>Free</h3><button>Buy</button></div>
```

**Task**: Locate Buy in the "Free" card.

**Locator**: Playwright `page.locator('.card').filter({ hasText: 'Free' }).getByRole('button', { name: 'Buy' })`; XPath `//div[@class='card'][h3='Free']//button`

**Does / You see**: Both return the second card's Buy button. Plain CSS has no text matching: `:contains()` is a jQuery extension, never part of CSS. (Playwright has its own `:has-text("Free")` extension that only works inside Playwright.)

**Why not the alternative**: `.card:nth-child(2) button` works by position only and breaks if cards reorder.

**What they check**: You state the limit and pivot instead of forcing a bad CSS selector.

### Drill 12: scoping a duplicate

**HTML**
```html
<button class="confirm">Confirm</button>
<div class="modal">
  <button class="confirm">Confirm</button>
  <button class="cancel">Cancel</button>
</div>
```

**Task**: Locate the Confirm button inside the modal.

**Locator**: `.modal .confirm`

**Does / You see**: Matches only the second Confirm (the one inside `.modal`). `.confirm` alone matches two.

**Why not the alternative**: `button.confirm:last-of-type` depends on order and element types around it.

**What they check**: Scoping with combinators makes a non-unique selector unique.

### Drill 13: ids that need escaping

**HTML**
```html
<input id="user:email">
<div id="2fa-box"></div>
```

**Task**: Locate each by id.

**Locator**: `#user\:email` (in Java: `"#user\\:email"`); `[id='2fa-box']`

**Does / You see**: `:` in an id must be escaped in the `#` form, and an id starting with a digit is not a valid `#` selector (`#2fa-box` is a syntax error; the escaped form is `#\32 fa-box`). The attribute form `[id='...']` avoids both problems.

**Why not the alternative**: `By.id("user:email")` also works in Selenium, no escaping needed.

**What they check**: You can explain a selector syntax error instead of guessing.

## Cheat table

| Need | Selector |
|---|---|
| tag / id / class | `button` / `#submit` / `.btn` |
| both classes | `.btn.active` |
| attribute present / exact | `[disabled]` / `[type='submit']` |
| starts / ends / contains | `[id^='a']` / `[id$='a']` / `[id*='a']` |
| class word / lang prefix | `[class~='active']` / `[lang\|='en']` |
| attribute, case-insensitive | `[type='SUBMIT' i]` |
| descendant / child | `A B` / `A > B` |
| adjacent / general sibling | `A + B` / `A ~ B` |
| first / last child | `li:first-child` / `li:last-child` |
| nth of all siblings / of that tag | `:nth-child(n)` / `:nth-of-type(n)` (1-based; `odd`, `even`, `2n`) |
| not | `input:not([disabled])` |
| state | `:checked` `:enabled` `:disabled` `:empty` |
| parent-by-child | `A:has(B)`, `A:has(> B)` |
| group (or) | `a, b` |
| text | not possible in CSS (use XPath or Playwright `getByText` / `filter`) |
| upward | not possible except `:has()` |
