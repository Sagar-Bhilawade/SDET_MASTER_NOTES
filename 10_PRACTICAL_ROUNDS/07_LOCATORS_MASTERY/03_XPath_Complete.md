# XPath: Drills

How to use: read the HTML and the task, write the XPath yourself in 1 minute, then compare. Browsers run XPath 1.0 (no `ends-with`, no `matches`). Playwright accepts it as `page.locator('xpath=...')` (a string starting with `//` is also treated as XPath); Selenium as `By.xpath("...")`, using single quotes inside the string. Strategy: [01](01_Locator_Strategy.md); CSS drills: [02](02_CSS_Selectors_Complete.md).

## Drills

### Drill 1: relative, never absolute

**HTML**
```html
<html><body>
  <div><form><input name="email"></form></div>
</body></html>
```

**Task**: Locate the email input.

**Locator**: `//input[@name='email']`

**Does / You see**: `//` means "anywhere in the document", so it finds the single input. `*` is the wildcard tag: `//*[@name='email']`.

**Why not the alternative**: `/html/body/div/form/input` matches today but breaks if any ancestor is added or moved.

**What they check**: You never write absolute paths.

### Drill 2: `text()` vs `.` vs `normalize-space()`

**HTML**
```html
<button id="a">Click <span>here</span></button>
<button id="b">  Save  </button>
```

**Task**: Locate button `a` by its full label "Click here", and button `b` by "Save".

**Locator**: `//button[.='Click here']`; `//button[normalize-space()='Save']`

**Does / You see**: `.` is the string value of the element including descendants: "Click " + "here" = "Click here", so it matches `a`. `text()` selects only direct text nodes; for `a` the first one is "Click " (with a trailing space), so `text()='Click here'` and even `text()='Click'` fail. `normalize-space()` trims and collapses whitespace: `b` becomes "Save".

**Why not the alternative**: `//button[text()='Save']` fails because the text node is `"  Save  "` with spaces.

**What they check**: A favourite pair: `text()` vs `.`, and why you wrap with `normalize-space()`.

### Drill 3: `contains(text(), ...)` only looks at the first text node

**HTML**
```html
<p id="p1">Hello <b>World</b> and more</p>
```

**Task**: Locate the paragraph containing "more".

**Locator**: `//p[contains(.,'more')]` (or `//p[text()[contains(.,'more')]]`)

**Does / You see**: `contains(.,'more')` tests the whole string "Hello World and more" and matches `p1`. `contains(text(),'more')` in XPath 1.0 converts the node-set to the string of its first node only ("Hello "), so it does not match.

**Why not the alternative**: `//p[contains(text(),'more')]` works only when the text is a single direct text node.

**What they check**: You know the first-node quirk behind "my contains(text()) is flaky".

### Drill 4: multi-class elements

**HTML**
```html
<button id="a" class="btn btn-primary active">Save</button>
<button id="b" class="btn inactive">Cancel</button>
```

**Task**: Locate the button that has the class `active`.

**Locator**: `//button[contains(concat(' ', normalize-space(@class), ' '), ' active ')]`

**Does / You see**: Padding the class string with spaces turns it into a token test: only `a` has the whole word `active`. `//button[@class='btn']` matches nothing (exact string comparison). `//button[contains(@class,'active')]` matches both, because `inactive` contains `active`.

**Why not the alternative**: Plain `contains(@class,...)` is shorter and fine when the substring is unambiguous; in CSS the same job is `.active`.

**What they check**: Exact `@class` vs `contains`, and the substring trap.

### Drill 5: dynamic id prefix and suffix

**HTML**
```html
<input id="user-4f9a2-input" name="email">
<input id="pwd-1">
```

**Task**: Locate the input whose id starts with `user-` and ends with `-input`.

**Locator**: `//input[starts-with(@id,'user-') and substring(@id, string-length(@id) - string-length('-input') + 1) = '-input']`

**Does / You see**: `starts-with` is XPath 1.0. There is no `ends-with` in browser XPath, so take the last 6 characters: the id has 16 characters, `16 - 6 + 1 = 11`, and `substring` from position 11 gives `-input`. Matches the first input only.

**Why not the alternative**: In CSS this is `[id^='user-'][id$='-input']`; prefer it when you can.

**What they check**: Dynamic-id handling and knowing XPath 1.0 limits.

### Drill 6: indexes, and `//tr[2]` vs `(//tr)[2]`

**HTML**
```html
<table id="a"><tr><td>1</td></tr><tr><td>2</td></tr></table>
<table id="b"><tr><td>3</td></tr><tr><td>4</td></tr></table>
```

**Task**: Locate the second row of table `b`, then the second row of the whole page.

**Locator**: `//table[@id='b']//tr[2]`; `(//tr)[2]`

**Does / You see**: The first returns the row "4". `(//tr)[2]` returns only the row "2" (second in document order). Plain `//tr[2]` returns two rows ("2" and "4"), because `[2]` applies per parent. XPath indexes start at 1, not 0.

**Why not the alternative**: `//tr[2]` looks like "second row on the page" but is not.

**What they check**: 1-based indexing and predicate-per-parent behaviour.

### Drill 7: table row lookup (the one they ask)

**HTML**
```html
<table id="orders"><tbody>
  <tr><td>John</td><td>Pune</td><td>$40</td></tr>
  <tr><td>Jane</td><td>Delhi</td><td>$55</td></tr>
</tbody></table>
```

**Task**: Get the third cell of the row whose first cell is John.

**Locator**: `//table[@id='orders']//tr[td[normalize-space()='John']]/td[3]`
Playwright equivalent: `page.getByRole('row').filter({ hasText: 'John' }).getByRole('cell').nth(2)` (0-based)

**Does / You see**: `tr[td[...='John']]` reads "a `tr` that has a `td` with text John"; `/td[3]` then takes that row's third cell: `$40`. To insist on the first column use `//tr[td[1]='John']/td[3]`.

**Why not the alternative**: `//tr[2]/td[3]` depends on row order and breaks when the data changes.

**What they check**: The predicate-on-child pattern, explained out loud.

### Drill 8: button next to a name (following-sibling, parent)

**HTML**
```html
<tr><td>John</td><td><button>Edit</button></td></tr>
<tr><td>Jane</td><td><button>Edit</button></td></tr>
```

**Task**: Click Edit for Jane without using the row index.

**Locator**: `//td[normalize-space()='Jane']/following-sibling::td//button[normalize-space()='Edit']`
(alternative: `//td[.='Jane']/parent::tr//button`)

**Does / You see**: Start at Jane's cell, move to the sibling cell after it, then down to its button. `parent::tr` (or `..`) climbs to the row first. Both return the second row's button.

**Why not the alternative**: `(//button)[2]` is a guess based on order.

**What they check**: Axes: the reason XPath still exists.

### Drill 9: label to input

**HTML**
```html
<div><label for="pw">Password</label><input id="pw" type="password"></div>
<div><label for="em">Email</label><input id="em"></div>
```

**Task**: Locate the input of the Password label.

**Locator**: `//label[normalize-space()='Password']/following-sibling::input` or `//input[@id=//label[normalize-space()='Password']/@for]`

**Does / You see**: Both return `#pw`. The first walks to the sibling; the second works even when the input is not next to its label, because it reads the label's `for` and matches the id.

**Why not the alternative**: In Playwright just use `getByLabel('Password')`.

**What they check**: `following-sibling` and attribute-to-attribute matching.

### Drill 10: the leading `.` inside a predicate

**HTML**
```html
<div class="card"><h3>Product A</h3><button>Buy</button></div>
<div class="card"><h3>Product B</h3><button>Buy</button></div>
```

**Task**: Locate Buy in the Product A card.

**Locator**: `//div[@class='card'][.//h3[normalize-space()='Product A']]//button[normalize-space()='Buy']`

**Does / You see**: `.//h3` searches only inside the current card, so only the first card passes the filter. Result: the first Buy button.

**Why not the alternative**: `//div[@class='card'][//h3[.='Product A']]//button` starts the inner path from the document root, so every card passes (a Product A heading exists somewhere), and you match both buttons.

**What they check**: You know the missing `.` bug.

### Drill 11: ancestor and preceding axes

**HTML**
```html
<div class="card" id="c1"><h3>Pro</h3><span class="price">$9</span></div>
```

**Task**: From the price, locate the card, then its heading.

**Locator**: `//span[@class='price']/ancestor::div[@class='card']`; `//span[@class='price']/preceding-sibling::h3`

**Does / You see**: `ancestor::` climbs any number of levels and returns `#c1`; `preceding-sibling::h3` returns the `<h3>Pro</h3>` before the span.

**Why not the alternative**: `..` goes up exactly one level, which here is also the card, but breaks the day a wrapper div is added.

**What they check**: `ancestor` vs `parent`.

### Drill 12: negation and combined conditions

**HTML**
```html
<input id="a" disabled>
<input id="b">
<a href="/logout">Sign out</a>
<div class="modal open">M</div>
```

**Task**: Locate the enabled input, the logout link, and the open modal.

**Locator**: `//input[not(@disabled)]`; `//a[contains(@href,'/logout')]`; `//div[contains(@class,'modal') and contains(@class,'open')]`

**Does / You see**: `#b`; the anchor; the modal div. Note `@enabled` is not an HTML attribute: `//button[@enabled]` matches nothing. Test for the absence of `disabled` instead.

**Why not the alternative**: `//input[@disabled='false']` is wrong: the attribute's mere presence disables the input.

**What they check**: `not()`, `and`/`or`, partial attribute match.

## Cheat table

| Need | XPath |
|---|---|
| anywhere / any tag | `//input`, `//*` |
| attribute exact | `//input[@name='email']` |
| attribute contains / starts | `contains(@id,'x')` / `starts-with(@id,'x')` (no `ends-with` in 1.0; use `substring`) |
| exact direct text | `//a[text()='Login']` (fragile on whitespace) |
| whole string value | `//a[.='Login']`, `contains(.,'Log')` |
| trim whitespace | `normalize-space()` / `normalize-space(@title)` |
| index (1-based) | `(//tr)[2]`, `//tr[last()]`, `//tr[position()<=3]` |
| boolean | `and`, `or`, `not(...)` |
| child with condition | `//tr[td[.='John']]` |
| up | `..`, `parent::`, `ancestor::x` |
| sideways | `following-sibling::`, `preceding-sibling::` |
| document order | `following::`, `preceding::` |
| inside current node | `.//button` (never `//button` when scoping) |
| union | `//a \| //button` |
| count | `count(//tr)` (returns a number, not an element) |
